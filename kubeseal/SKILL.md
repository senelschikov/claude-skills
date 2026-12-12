---
name: kubeseal
description: Encrypt (seal) or decrypt (unseal) values for Bitnami Sealed Secrets in the k8s-clusters repo (or any cluster with a sealed-secrets controller) and write the encrypted blobs into the right values/kustomization file. Use when the user says "seal", "kubeseal", "encrypt this secret", "decrypt this sealed value", "зашифруй/расшифруй", or gives plaintext/encrypted data plus a cluster and a target file/keys to fill.
---

# kubeseal

The user gives you three things — ask only for what's missing:

1. **Data** — plaintext to encrypt, or `AgB…` blobs to decrypt. Key names come with it (`password: xxx`) or from the target file.
2. **Cluster** — folder name under `live/` (= kube context), e.g. `nl-k8s-systools`, `gcp-k8s-login-prod`. Infer from the target file path if it's under `live/<cluster>/`.
3. **Target** — file and keys to fill with the encrypted values (encrypt), or nothing (decrypt: print the result).

Plus the **scope**:

- `namespace-wide` (default in k8s-clusters — 350+ uses). Needs the namespace: it's the folder name, `live/<cluster>/<namespace>/`.
- `cluster-wide` — only when the user says so; no namespace bound.
- `strict` — only if explicitly asked; also needs the secret `name`.

Cert URL: `https://sealed-secrets.<cluster>.srv.local/v1/cert.pem`

## Encrypt

Seal each value on its own with `--raw` and stdin, so plaintext never lands on disk or in shell history files:

```bash
CLUSTER=nl-k8s-systools
NS=dmarc-exporter
CERT="https://sealed-secrets.${CLUSTER}.srv.local/v1/cert.pem"

# namespace-wide
printf '%s' 'PLAINTEXT' | kubeseal --raw --scope namespace-wide --namespace "$NS" \
  --cert "$CERT" --from-file=/dev/stdin

# cluster-wide
printf '%s' 'PLAINTEXT' | kubeseal --raw --scope cluster-wide \
  --cert "$CERT" --from-file=/dev/stdin

# strict (add --name)
printf '%s' 'PLAINTEXT' | kubeseal --raw --scope strict --namespace "$NS" --name SECRET_NAME \
  --cert "$CERT" --from-file=/dev/stdin
```

Rules:
- `printf '%s'`, never `echo` — a trailing newline gets sealed into the secret.
- Multi-line / file content (JSON keys, certs): `--from-file=/path/to/file` instead of stdin.
- If the cert URL fails, fetch the cert through the kube API (see "Getting the sealing cert when the URL fails"). Never fall back to a different cluster's cert — blobs only decrypt on the cluster whose key sealed them.
- Never reuse a blob sealed for another namespace/cluster; re-seal.

### TLS cert + key from a .p12 / .pfx

When the user gives a PKCS#12 file (often with the password in a side file like `cert.txt` containing only the password) and asks to fill `tls.crt` / `tls.key`:

- Use Homebrew OpenSSL 3 (`/opt/homebrew/opt/openssl/bin/openssl`), not macOS `/usr/bin/openssl` (LibreSSL fails on modern p12 with a misleading `Mac verify error: invalid password?`).
- Pass the password as `-passin file:<pwfile>` — never print it or put it on the command line.
- Work in a `chmod 700` dir in the scratchpad and `rm -rf` it at the end, success or failure.
- `Mac verify error` with OpenSSL 3 means the password really is wrong — stop and ask; don't guess combinations.

```bash
O=/opt/homebrew/opt/openssl/bin/openssl
P12=cert.p12; PW=cert.txt
S=$SCRATCH/p12; mkdir -p $S; chmod 700 $S

$O pkcs12 -in $P12 -passin file:$PW -noout                       # password check
$O pkcs12 -in $P12 -passin file:$PW -clcerts -nokeys | $O x509 > $S/leaf.crt
$O pkcs12 -in $P12 -passin file:$PW -cacerts -nokeys > $S/ca.raw
$O pkcs12 -in $P12 -passin file:$PW -nocerts -nodes | $O pkey  > $S/tls.key

# tls.crt = leaf + intermediate(s), no root (the `| $O x509` / `pkey` pipes strip Bag Attributes)
$O crl2pkcs7 -nocrl -certfile $S/ca.raw | $O pkcs7 -print_certs -noout   # inspect chain
# extract the intermediate PEM (e.g. Xsolla "Private SSL SubCA") into $S/subca.crt, then:
cat $S/leaf.crt $S/subca.crt > $S/tls.crt

# sanity checks — all must pass before sealing
$O x509 -in $S/leaf.crt -noout -subject -enddate -ext subjectAltName   # right hosts, not expired
$O verify -partial_chain -CAfile $S/subca.crt $S/leaf.crt
[ "$($O x509 -in $S/leaf.crt -noout -pubkey | $O sha256)" = \
  "$($O pkey -in $S/tls.key -pubout | $O sha256)" ] && echo KEY_MATCHES

kubeseal --raw --scope <scope> [--namespace $NS] --cert "$CERT" --from-file=$S/tls.crt
kubeseal --raw --scope <scope> [--namespace $NS] --cert "$CERT" --from-file=$S/tls.key
rm -rf $S
```

Afterwards remind the user to delete the .p12 and password file (or delete them if asked) — they must not be committed.

### Getting the sealing cert when the URL fails

The cert URL is served through the cluster ingress, so it breaks exactly when the ingress cert you're replacing has expired (`x509: certificate has expired`). Don't use `curl -k`. Fetch it through the kube API instead:

```bash
kubeseal --context <kube-context> --controller-namespace kube-system \
  --controller-name sealed-secrets-controller --fetch-cert > $S/seal.pem
```

On-prem contexts are named `<user>-<cluster>` (e.g. `y.senelshchikov-sv-k8s-systools`) — check `kubectl config get-contexts`. If auth fails (expired refresh token, `ID Token is not a valid JWT`, broken CA file), ask the user to log in again; don't edit their kubeconfig unless they hand you the credential.

To confirm the scope of an existing secret, read the annotation on the live SealedSecret (`sealedsecrets.bitnami.com/cluster-wide` / `namespace-wide`). Values files for the `helm-system-templates` chart without `sealedType` may still render cluster-wide.

### Write the blobs into the target

Replace exactly the keys the user named; keep everything else untouched. Common shapes here:

**helm `ns-mgmt` values (chart `helm-system-templates`)** — `sealedType` must match the scope you sealed with:

```yaml
secrets:
  my-app:
    name: my-app-secrets
    kind: sealedSecret
    sealedType: namespace-wide     # or cluster-wide
    data:
      password: AgB...
```

**kustomize patch on a SealedSecret** (`kustomization.yaml`):

```yaml
patches:
  - patch: |-
      - op: replace
        path: ./spec/encryptedData/PASSWORD
        value: AgB...
    target:
      kind: SealedSecret
      name: my-secret.*
```

When the scope changes, also update the matching annotation/field (`sealedType`, or `sealedsecrets.bitnami.com/namespace-wide: "true"` / `cluster-wide: "true"` on a raw SealedSecret).

After editing, show the user which file/keys changed. Don't echo the plaintext back.

## Decrypt

kubeseal can't decrypt with the public cert — it needs the cluster. Two ways, prefer the first:

1. **Read the live Secret** the controller already unsealed (needs namespace + secret name):
   ```bash
   kubectl --context "$CLUSTER" -n "$NS" get secret SECRET_NAME -o json \
     | jq -r '.data | map_values(@base64d)'
   ```
   Note: this is the value currently deployed, which may differ from the blob in the repo if it was changed and not applied.

2. **Unseal the blob itself** with the controller's private key (needs read access to `kube-system` secrets). Keep the key in the scratchpad and delete it afterwards:
   ```bash
   KEY=$SCRATCH/sealed-key.yaml
   kubectl --context "$CLUSTER" -n kube-system get secret \
     -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml > "$KEY"
   # build a SealedSecret manifest around the blob(s) — namespace/name/scope
   # annotations must match how it was sealed — then:
   kubeseal --recovery-unseal --recovery-private-key "$KEY" -o yaml < sealed.yaml \
     | yq '.data | map_values(@base64d)'
   rm -f "$KEY"
   ```

The contexts in `~/.kube` are set by `scripts/switch_k8s_context.sh` / `scripts/fetch_gke_credentials.sh`; if `--context <cluster>` doesn't exist, say so rather than guessing another context.

Print decrypted values only to the user in chat; never write them into repo files.
