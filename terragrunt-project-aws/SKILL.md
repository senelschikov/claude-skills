---
name: terragrunt-project-aws
description: Work in the AWS Terragrunt live repo (gitlab.loc terraform-iac/aws, local ~/PycharmProjects/aws) - AWS Organization accounts and OUs, IAM Identity Center (SSO) users, groups, permission sets and account assignments, and per-project VPC, security groups, EC2/mac dedicated hosts, key pairs, S3, IAM users/groups, EKS, ALB, site-to-site VPN. Use when asked to grant/revoke someone AWS access ("дай доступ в AWS", "add X to AWS account Y", "read-only to the bucket"), add or import an AWS account or OU, create a permission set, add a project/VPC/VM/bucket in AWS, or when given an INFRASTRUCTURE/SYSADM ticket about AWS. For new terragrunt repos or other providers use terragrunt-project instead.
---

# terragrunt-project-aws

`terraform-iac/aws` (GitLab `gitlab.loc`, default branch `master`) is the oldest
terragrunt live repo. It does **not** follow the house layout in `terragrunt-project`:
read this before copying patterns from temporal/selectel/gcp into it, or from it into them.

| | house layout (`terragrunt-project`) | `aws` repo |
| --- | --- | --- |
| root config | `root.hcl` | `terragrunt.hcl` at repo root (`include "root" { path = find_in_parent_folders() }`) |
| unit | one object per unit, flat inputs | one unit holds a **map** of objects: `items = { key = {...} }` + `defaults` via upstream `//wrappers` modules |
| name | dir name = object name | name set in inputs; VM/dedicated-host units use `<role>-<index>` from the last two dirs |
| locals | read in `root.hcl` | extra `include "_locals" { expose = true }` → `include._locals.locals.env_vars.env` |
| modules | `terraform-modules/$NAME/$NAME-$OBJECT`, tag-pinned | mostly public registry `tfr:///terraform-aws-modules/...?version=` + a few `git@gitlab.loc:terraform-modules/aws-*.git` (unpinned) |
| lock files | committed | `.terraform.lock.hcl` is **gitignored** |
| credentials | env/sops | AWS SSO profile picked by `scripts/aws_sso_hook.sh` |

Keep new work consistent with *this* repo (wrappers + `items`), not the house layout,
unless the user asks to migrate.

## Layout

```
aws/
├── terragrunt.hcl                 # root: yaml cascade, GCS state, AWS profile, provider/versions generation
├── _global/
│   ├── _<object>.hcl              # terraform.source (+ defaults) per object type
│   ├── _locals.hcl                # global/env/project/region yaml as locals; include with expose = true
│   ├── _roles.hcl                 # AWS managed policy ARNs (aws_admin, ec2_*, s3_*)
│   └── policies/*.json            # inline policy docs for IAM groups
├── live/
│   ├── global.yaml                # state bucket project/location, encryption flags, team ssh_keys
│   ├── default.yaml               # fallback for missing cascade layers
│   ├── ssh-keys.tftpl             # ssh_keys map → key-pair items
│   ├── global/                    # org-wide, runs in the management account
│   │   ├── env.yaml               # gcs_state_bucket, aws_profile (management account SSO profile)
│   │   ├── aws_organization/{units,accounts}
│   │   └── identity_center/{user_groups,permission_sets,account_assignments}
│   ├── prod/  stage/              # env.yaml (env, gcs_state_bucket, kms key)
│   │   └── projects/<Project>/
│   │       ├── project.yaml       # vpc {name,cidr,azs}, ssh_keys, team
│   │       ├── common/{vpc,firewall}
│   │       └── regions/<region>/  # region.yaml: provider_region
│   │           ├── ec2-key  s3/<name>  iam/{iam-users,iam-group,iam-policies}
│   │           ├── vms/<role>/<NN>             # one EC2 per unit
│   │           └── dedicated-hosts/<role>/<NN> # one mac dedicated host per unit
│   └── examples/                  # reference units (alb, eip, eks, sg, site_to_site_vpn, ...) – never applied
└── scripts/aws_sso_hook.sh        # profile resolution + SSO login, used by root terragrunt.hcl
```

## How the root config works

- **Cascade**: `global.yaml < env.yaml < project.yaml < region.yaml < resource_vars.yaml`,
  merged and passed wholesale as `inputs`; missing layers fall back to `live/default.yaml`.
- **State**: GCS, project `terraform-281807`, location `us`, bucket from `env.yaml`
  (`gcs_state_bucket`, or per-project override in `project.yaml`), prefix
  `iac_aws/<path_relative_to_include>`. `encrypt_gcs_state` (sops CSEK) and
  `encrypt_kms_gcs_state` are off.
- **Provider**: generated `provider "aws" { profile, region }`; region = `provider_region`
  from the cascade (default `us-east-1`); aws provider `>= 4.66, < 6`.
- **AWS profile** (`scripts/aws_sso_hook.sh`, run via `run_cmd` and as `before_hook` on
  init/plan/apply/destroy): `$AWS_PROFILE` > `aws_profile:` in the nearest yaml >
  a `~/.aws/config` profile matching `xsolla-<Project>` for units under
  `live/*/projects/<Project>/` > `default`. `live/global/env.yaml` pins the management
  account profile, so everything under `live/global` runs there. The hook verifies the
  SSO token and runs `aws sso login` when it is expired (opens a browser — the user must
  run it, e.g. `! cd <unit> && terragrunt plan`). `scripts/create-aws-profile.sh <account_id>`
  appends an SSO profile.

## How a unit is written

```hcl
include "root" {
  path = find_in_parent_folders()
}

include "_s3_bucket" {
  path = "${dirname(find_in_parent_folders())}/_global/_s3_bucket.hcl"
}

include "_locals" {
  path   = "${dirname(find_in_parent_folders())}/_global/_locals.hcl"
  expose = true
}

dependency "_vpc" {                       # only when outputs are really used
  config_path = "${get_terragrunt_dir()}/../../../../common/vpc"
}

inputs = {
  items = {
    my-bucket = {
      bucket = "${include._locals.locals.env_vars.env}-my-bucket"
      tags = {
        env       = include._locals.locals.env_vars.env
        Terraform = "true"
        team      = include._locals.locals.project_vars.team
      }
    }
  }
}
```

- Wrapper outputs are keyed by item: `dependency._iam_users.outputs.wrapper.<key>.iam_user_name`,
  `dependency._aws_organization_accounts.outputs.wrapper["<key>"].id[0]`.
- Tags on everything: `env`, `Terraform = "true"`, `team`.
- Use `include._roles.locals.<name>` for managed policy ARNs; add new ones to `_global/_roles.hcl`.
- `vpc` and `ec2` (non-wrapper modules) take flat inputs, one object per unit.

`_global` includes and their modules:

| include | module | shape |
| --- | --- | --- |
| `_vpc` | `terraform-aws-modules/vpc/aws` 5.13.0 | flat; no NAT GW by default |
| `_sg` | `gitlab.loc:terraform-modules/aws-security-group` | `items` |
| `_ec2` | `terraform-aws-modules/ec2-instance/aws` 5.8.0 | flat |
| `_ec2_host` | `gitlab.loc:terraform-modules/aws-ec2-host` | flat (mac dedicated host) |
| `_key` | `gitlab.loc:terraform-modules/aws-key-pair` | `items` from `ssh-keys.tftpl` |
| `_eip` | `gitlab.loc:terraform-modules/aws-eip` | `items` |
| `_s3_bucket` | `s3-bucket/aws//wrappers` 4.1.2 | `items`, `force_destroy = true` by default |
| `_iam_user` / `_iam_group` / `_iam_policy` | `iam/aws//wrappers/...` 5.44.0 | `items` |
| `_alb` / `_eks` / `_site_to_site_vpn` | registry (9.11.0 / 20.24.0 / cloudposse 1.3.0) | examples only |
| `_aws_organization_units` / `_aws_organization_accounts` | `gitlab.loc:terraform-modules/aws-organization` (`//wrapper` for accounts) | OU tree / `items` |
| `_iam_identity_center_*` | cloudposse `sso/aws` 1.2.0, `avlcloudtechnologies/identitystore/aws` 0.2.0 | lists/maps, see below |

## Tasks

### Grant a person AWS access (most tickets)

All under `live/global/identity_center/`, applied in the management account:

1. **`user_groups/terragrunt.hcl`** — add the user to `sso_users` (key and `user_name`
   = the email local part, `display_name`, `given_name`, `family_name`, `sso_groups`,
   `emails = [{ value = "<login>@xsolla.com", primary = true, type = "work" }]`).
   If the user exists, only extend `sso_groups`. Add a group to `sso_groups` if none fits.
2. **`permission_sets/terragrunt.hcl`** — only if no existing set fits
   (`AdministratorAccess`, `ReadOnlyAccess`, `CloudGamingAccess`, `XsollaCNAccess`,
   `AIexperiments`, `LauncherBucketsEdit`, ...). Narrow access → `inline_policy = jsonencode({...})`
   with resource lists in `locals` (see `LauncherBucketsEdit`); broad → `policy_attachments`.
   Every set has `session_duration = "PT12H"`.
3. **`account_assignments/terragrunt.hcl`** — append to `account_assignments`:
   ```hcl
   {
     account             = dependency._aws_organization_accounts.outputs.wrapper["<account-key>"].id[0]
     permission_set_arn  = dependency._iam_identity_center_premission_sets.outputs.permission_sets["<Set>"].arn
     permission_set_name = "<Set>"
     principal_type      = "GROUP"
     principal_name      = "<group display_name>"
   },
   ```
   Assign groups, not users (every existing assignment is `GROUP`).

Plan/apply order: `user_groups` and `permission_sets` → `account_assignments`.
Prefer an existing group + set over a new per-person one; ask when the ticket is vague
about which account or how much access.

### Add or import an account / OU

- OU: add to the `organization.units` tree in `aws_organization/units` (`name`, `key`,
  optional nested `units`, `tags`).
- New account: add an item in `aws_organization/accounts` (`name`, `email`,
  `parent_id = dependency._units.outputs.organizational_units["<ou-key>"].id`,
  `role_name = "OrganizationAccountAccessRole"`, `make_delegated_administrator = false`).
  The email must be unused in AWS; the house form is `aws_admins+<suffix>@xsolla.com`.
- Existing account (joined the org by invitation): add the item **without** `parent_id`
  unless it should move, then import:
  `terragrunt import 'module.wrapper["<key>"].aws_organizations_account.main[0]' <account_id>`
  and plan until clean (email and name must match AWS exactly).
- Then give `OrgAdmins` → `AdministratorAccess` and `OrgViewers` → `ReadOnlyAccess`
  assignments for the new account, as every other account has.

### Add a project or resources in a member account

1. `live/<env>/projects/<Project>/project.yaml`: `vpc {name, cidr, azs}`, `ssh_keys`, `team`.
2. Make sure an SSO profile named like `xsolla-<Project>` exists, or put `aws_profile:`
   in `project.yaml`.
3. `common/vpc` (flat inputs from `project_vars.vpc`, explicit subnets) and
   `common/firewall` (`_sg` items, `vpc_id = dependency._vpc.outputs.vpc_id`).
4. `regions/<region>/region.yaml` with `provider_region`, then units: `ec2-key`,
   `vms/<role>/<NN>`, `dedicated-hosts/<role>/<NN>`, `s3/<name>`, `iam/...`.
   Copy the closest sibling and change only the fields.

## Working with the repo

- Branch `INFRASTRUCTURE-NNNNN` (or `SYSADM-NNNNN`) from `master`; commit message
  `[INFRASTRUCTURE-NNNNN] - <lowercase what was done>`; MR into `master`.
- The repo has no `.gitlab-ci.yml` and units have no lock files in git: plan and apply locally in the unit dir (`terragrunt plan`, `terragrunt apply`).
  Show the plan to the user before any apply; never apply without being asked.
- `terragrunt hcl format` on touched files (the repo mixes 2- and 4-space indents; keep
  the file's own).
- Delete `.terragrunt-cache` in a unit after a module source/version change.

## Gotchas

- `principal_name` in assignments is the group's **display_name** (looked up by
  `DisplayName` in Identity Store), not its map key. Groups like `CloudGamingAdmins` have
  a different display name (`Cloud Gaming Admins`).
- Renaming an SSO group recreates it: remove its users first (comment in `user_groups`).
- `account_assignments` keys are `<account>-<G|U>-<principal>-<set>`; changing any part
  is destroy + create of that assignment (short access gap).
- Removing an `accounts` item would try to close/remove the account — never do it to
  revoke access; remove the assignments instead.
- `vms/*` units under `macos_runners` point their `dependency` paths at `../../vpc`,
  `../../sg`, `../../ec2-host` (which do not exist) and read
  `dependency._ec2-host.wrapper...` without `.outputs`: do not copy them; build paths
  from the real tree (`common/vpc`, `common/firewall`, `dedicated-hosts/...`).
- `_ec2.hcl` passes `metadata.ssh-keys` (a GCP idea) that the AWS module ignores; SSH
  access comes from `key_name` of an `ec2-key` item.
- `s3_bucket` defaults `force_destroy = true`: removing a bucket item deletes its data.
- Wrapper modules from `gitlab.loc` are unpinned (`master`), so a plan can change
  after an upstream push.
