# Changelog

Notable changes to the skills and plugins in this repo, newest first.
Add new entries under "Unreleased" and move them under a dated heading when they land on main.

## Unreleased

### Added
- `terragrunt-project-aws`: how the `terraform-iac/aws` live repo differs from the house layout,
  SSO access grants, account/OU add and import, per-project AWS resources, and its gotchas.
- `ingress-with-domain`: publish a k8s service on a new public domain from an INFRASTRUCTURE
  ticket: MRs in hiera (nginx vhost), k8s-clusters (ingress), dns and cloudflare; VPN-only first
  if asked.
- `kubeseal`: seal/unseal values for sealed-secrets with the cluster's cert and fill them into
  values/kustomization files; TLS cert + key export from .p12, and a kube API fallback for the
  sealing cert when the ingress cert is expired.
- `review`: domain checklists for Terragrunt/OpenTofu units and k8s namespaces
  (`references/terragrunt.md`) and Puppet modules with Hiera data (`references/puppet-hiera.md`).

### Changed
- `comment-guard`: the short form goes into the system prompt via `prompt.compose` (once per
  load) instead of `classic.SessionStart`, where a managed plugin could skip the user tier.

## 2026-11-11

### Added
- `CHANGELOG.MD` to track changes.
- `review-mr`: batch review of several MRs with a summary table; subagent per MR from 4 up.
- `review-mr`: inline diff comments on post (`post-mr-inline.sh`).
- `review-mr`: "approve" adds the user as Reviewer and approves at the reviewed SHA (`approve-mr.sh`).

### Changed
- `review-mr`: `fetch-mr.sh` falls back to SSH when an https origin has no git credentials.

## 2026-11-05

### Added
- `comment-guard` plugin 0.2.0, with Windows support.

### Changed
- `review`: checks the change against its Jira ticket.

## 2026-10-29

### Added
- `terragrunt-project` skill.

### Changed
- `review-mr`: accepts a GitLab MR link.
- `review-mr`: API scripts support macOS and give a clear error when origin is unreachable.

## 2026-10-27

### Added
- `docs-confluence`, `review` and `review-mr` skills, copied from `~/.claude/skills`.
- `.gitignore` excluding `.idea/`.
