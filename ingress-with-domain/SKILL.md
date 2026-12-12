---
name: ingress-with-domain
description: Publish a k8s service on a new public domain (e.g. foo.xsolla.com), from a Jira ticket (INFRASTRUCTURE-NNNNN) through MRs in four repos - hiera nginx vhost on a web balancer, k8s-clusters ingress, dns record and cloudflare record - optionally VPN-only first, then public. Use when asked to "create/expose/publish a domain", "make X available at Y.xsolla.com", "add a public domain for a service", "open it to the internet", or when given an INFRASTRUCTURE ticket of that kind ("сделай домен", "опубликуй сервис").
---

# ingress-with-domain

A new public domain for a k8s service always touches **four repos** under `~/PycharmProjects`. Do all four, every time:

| # | Repo | What | Target branch |
|---|------|------|---------------|
| 1 | `k8s-clusters` | ingress for the public hostname | `master` |
| 2 | `hiera` | nginx vhost on a web balancer + register it in the balancer role | `production` |
| 3 | `dns` | A record in `zones/<zone>.yaml` | `master` |
| 4 | `cloudflare` | terragrunt A record | `master` |

Reference implementations: INFRASTRUCTURE-15933 (`ba-essentials.xsolla.com`, us-k8s-prod, helm namespace, VPN-only first) and INFRASTRUCTURE-15070 (`opportunity-hub*.xsolla.com`, gcp-k8s-xsolla-prod). `git log --all --grep=<ticket>` in each repo shows the exact diffs.

## 0. Read the ticket

Get it via the Atlassian MCP (`getJiraIssue` with `cloudId: xsolla.atlassian.net`, view `evidence`, plus `listJiraIssueComments`). Service-desk "Create" tickets often put the actual request **in the first comment**, not the description. Extract:

- **domain**, e.g. `ba-essentials.xsolla.com`
- **cluster + namespace + service**: the ticket usually gives the internal host `<app>.<cluster>.srv.local`
- **access**: VPN-only now / public now / VPN then public
- a "same pattern as X" reference, if any. Find X in hiera and copy its balancer, upstream and cert.

If the Atlassian MCP isn't connected, ask the user to run `/mcp` → "claude.ai Atlassian MCP". If that still fails, ask them to paste the ticket.

**Never** route the public domain to `<app>.<cluster>.srv.local` by overriding the Host header. Those hosts are temporary. The public hostname must have its own ingress (step 1).

## 1. Find the real service name

```bash
kubectl --context "$(kubectl config get-contexts -o name | grep -i <cluster> | head -1)" -n <ns> get svc,ingress
```
Use the stable `tcp-<app>-current` service on port 80, not a versioned `-vYYYYMMDD-N` one.

## 2. k8s-clusters: ingress

Branch `INFRASTRUCTURE-NNNNN` off `origin/master`. Look at `live/<cluster>/<ns>/`:

**Helm namespace** (`_ns.yaml` contains `provider: helm`): add `ingresses.yaml` and wire it into `terragrunt.hcl`:

```yaml
---
# https://xsolla.atlassian.net/browse/INFRASTRUCTURE-NNNNN
ingresses:
  <name_with_underscores>:            # e.g. ba_essentials_xsolla_com
    name: <domain>
    isExternal: true
    tls:
      - hosts:
          - "{{ .Values.ingresses.<name_with_underscores>.name }}"
    rules:
      - host: "{{ .Values.ingresses.<name_with_underscores>.name }}"
        paths:
          - path: /
            serviceName: tcp-<app>-current
            servicePortNumber: "80"
            pathType: Prefix
```
```hcl
inputs = {
  namespace_labels = ...            # keep as is
  releases = {
    ns-mgmt = {
      values = [
        "ingresses.yaml"
      ]
    }
  }
}
```
If `releases.ns-mgmt.values` already exists, append to it. On gcp-k8s-* clusters, opportunity-hub also adds an `isInternalProd: true` twin that reuses the tls and rules through YAML anchors. Follow what that cluster's neighbours do (`grep -h -o 'is[A-Z][A-Za-z]*: *true' live/<cluster>/*/ingresses.yaml | sort | uniq -c`).

**Kustomize namespace** (`kustomization.yaml`, e.g. `us-k8s-prod/gc-publisher-account`): add the `kustomize/roles/ingresses/external_self_hosted/default` resource and an `ingress-external.yaml` JSON6902 patch that sets host, tls host, `metadata.name: <domain>-external`, service name and port.

## 3. hiera: nginx vhost

The branch name **must be lowercase with underscores**: `infrastructure_nnnnn`, off `origin/production`.

**Pick the balancer.** Copy the reference service's balancer. Otherwise pick the one whose role (`data/services/web/project-*/balancer.yaml`) already has an upstream to the target cluster:
- us-k8s-prod → `web-igs-balancer` (role `project-igs`, upstream `us-k8s-failover`). Public IP is `sv-web-igs-balancer` = 185.30.22.51.
- gcp-k8s-xsolla-prod → `web-gcp-balancer` (role `project-gcp`, upstream e.g. `gcp-k8s-xsolla-prod-internal-prod-backup`). Public IP is `us-web-gcp-balancer` = 185.30.21.52.

Check `grep -n 'upstreams::config' -A30 <role>.yaml` for the upstream and `include_files::config` for `acl_xsolla`.

Create `data/common.d/nginx/zones/<zone>/<domain>/vhosts/<balancer>.yaml`:

```yaml
---
# https://xsolla.atlassian.net/browse/INFRASTRUCTURE-NNNNN
nginx_wrapper::vhosts::<domain_underscored>_80:          # dots/hyphens → _, e.g. ba_essentials_xsolla_com
  options:
    listen_port: 80
    server_name: &vhost
      - "<domain>"
  locations:
    - "%{alias('nginx_wrapper::vhosts::common_redirect_location')}"

nginx_wrapper::vhosts::<domain_underscored>_443:
  options:
    ssl: true
    http2: "on"
    ssl_cert: "ssl/wc.xsolla.com.crt"
    ssl_key: "ssl/wc.xsolla.com.key"
    listen_port: 443
    server_name: *vhost
    include_files:
      - "includes/otel.conf"                 # igs balancer; gcp balancer uses includes/security_headers.conf
    server_cfg_prepend:
      real_ip_header: "X-Forwarded-For"      # igs balancer only
  locations:
    - location: "/"
      proxy: "https://us-k8s-failover"
      proxy_next_upstream: "error timeout http_500 http_502 http_503 http_504"
      include:
        - "includes/proxy_params.conf"       # passes the public Host to the ingress
        - "includes/geoip_data_proxy.conf"
        # VPN-only; drop this line to open to the public internet
        - "includes/acl_xsolla.conf"
      proxy_pass_header: ["X-Client-IP"]
      location_cfg_append:
        proxy_intercept_errors: "on"
  custom_options:
    wallarm_enabled: true
    wallarm_options:
      wallarm_application: <ID>
      wallarm_mode: $wmode
```

- Leave out the `acl_xsolla.conf` line when the domain is public from day one.
- **Wallarm ID:** each domain gets a new one. `grep -rhoE 'wallarm_application: *[0-9]+' data | cut -d: -f2 | sort -n | tail -1` gives the current max. Using max+1 is a guess, so always flag it to the user as something to confirm or create in Wallarm.
- Register both vhosts in the role's `nginx_wrapper::vhosts::config`, next to related entries:
  ```yaml
  <domain_underscored>_80: "%{alias('nginx_wrapper::vhosts::<domain_underscored>_80')}"
  <domain_underscored>_443: "%{alias('nginx_wrapper::vhosts::<domain_underscored>_443')}"
  ```

## 4. dns repo

Branch `INFRASTRUCTURE-NNNNN` off `origin/master`. Append to the end of `zones/<zone>.yaml` (the file ends with a newline):

```yaml

  # https://xsolla.atlassian.net/browse/INFRASTRUCTURE-NNNNN
  "<sub>_a":
    rr: "<sub>"
    type: "A"
    answers:
      - answer: "<balancer public IP>"
```

## 5. cloudflare repo

Branch `INFRASTRUCTURE-NNNNN` off `origin/master`. Create `live/accounts/Xsolla/zones/<zone>/dns_records/<sub>/A/terragrunt.hcl`. Copy a sibling record and change only the `content` origin key, which comes from `live/global.yaml` → `origins:` (e.g. `sv-web-igs-balancer`, `us-web-gcp-balancer`). Copy the sibling's `.terraform.lock.hcl` as well. The record name is derived from the directory name, so don't hardcode it. The dns IP and the cloudflare origin must point at the same balancer.

## 6. Validate, commit, MRs

- Validate YAML with `ruby -ryaml -e 'ARGV.each{|f| YAML.load_file(f)}; puts :ok' <files>`. Python `yaml` isn't installed.
- Stage **only your files**. These repos often have unrelated untracked files (`.mcp.json`, `config.yaml`, `live/twilio`, `.DS_Store`, stray lock files).
- Commit message: `[INFRASTRUCTURE-NNNNN] - <what>`, with the Jira URL as the body.
- There's no `glab`. Open MRs with push options:
  ```bash
  git push -u origin HEAD -o merge_request.create -o merge_request.target=<master|production> \
    -o "merge_request.title=<commit title>" -o merge_request.remove_source_branch
  ```
- Report the four MR links. Recommended merge order: **k8s-clusters → hiera → dns + cloudflare**, so the name never resolves to something that can't serve it.
- Finish with the approval request, ready to paste, in exactly the user's format (plain text, one repo label + MR link per pair, in merge order):
  ```
  adding <domain> ingress
  k8s
  <k8s-clusters MR url>
  hiera
  <hiera MR url>
  dns
  <dns MR url>
  cloudflare
  <cloudflare MR url>
  ```
  **Never post it to Slack**, even when the user says "ask for approval": only show the message, ready to paste. The user posts it themselves in **#devops-review**, as a blockquote with every line prefixed `> `.
- Test plan for the user: `curl -sI https://<domain>/<path>` gives 200 from VPN and is blocked off VPN while VPN-only.

## Opening a VPN-only domain to the public later

That's a single hiera MR: remove the `includes/acl_xsolla.conf` line from the vhost, on the same lowercase branch naming, with the ticket link in the commit.
