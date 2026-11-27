---
name: terraform-ci-github-actions
description: >
  CI/CD for Terraform with GitHub Actions: change detection per stack with a
  dynamic matrix, branch-to-environment mapping, OIDC authentication, plan on
  pull request, apply of the saved plan on merge, production approvals, reusable
  workflows, plus pre-commit, TFLint and secret scanning. Use when creating or
  reviewing Terraform pipelines, pre-commit hooks, .tflint.hcl or .gitignore.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Terraform CI/CD with GitHub Actions

Builds on `terraform-aws-foundations` (stacks, backends) and
`terraform-aws-iam-github-oidc` (the roles CI assumes).

## Reference docs

| Topic | Read |
|---|---|
| Complete YAML: detect changes, reusable plan/apply, manual dispatch | `docs/workflows.md` |
| `.pre-commit-config.yaml`, `.tflint.hcl`, `.gitignore`, secret scanning | `docs/pre-commit-and-tflint.md` |

## 1. Pipeline shape

```
pull_request ─► detect changed stacks ─► matrix: fmt/validate/tflint/plan ─► comment plan on PR
push to env branch ─► detect ─► matrix: plan -out ─► upload artifact ─► apply saved plan
                                                   (production: environment approval gate)
workflow_dispatch ─► chosen stack + action (plan|apply)
```

- **Plan on PR, apply on merge.** Nobody applies from a laptop to shared environments.
- **Apply the exact plan that was reviewed**: `terraform plan -out=tfplan`, upload it as
  an artifact, and `terraform apply tfplan` in the next job. Re-planning at apply time can
  apply something nobody reviewed.
- An apply job that is commented out is not a pipeline; it is drift waiting to happen.

## 2. Branch → environment mapping

| Branch | Environment / workspace | Gate |
|---|---|---|
| `develop` | `development` | none |
| `staging` | `staging` | optional reviewer |
| `main` | `production` | GitHub Environment with required reviewers |

Resolve this once in the first job and pass it down as an output. Store per-environment
values (role ARN, region) as **GitHub Environment variables**, not as a chain of
`a == 'x' && secrets.X || ...` expressions repeated in every job. Role ARNs and account
IDs are identifiers, not secrets — `vars` is the right place.

## 3. Authentication: OIDC only

```yaml
permissions:
  id-token: write
  contents: read
  pull-requests: write   # only on the job that comments the plan

- uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: ${{ vars.AWS_ROLE_ARN }}
    aws-region: ${{ vars.AWS_REGION }}
```

No `AWS_ACCESS_KEY_ID` secrets. Use separate roles: a read-only **plan** role trusted for
`pull_request`, and an **apply** role trusted only for the protected branch/environment.

## 4. Change detection with a dynamic matrix

`dorny/paths-filter` reports which stack directories changed; a small step turns that
into a JSON array for `strategy.matrix`. Changes to shared files (root modules, CI
config) should trigger all stacks. See `docs/workflows.md` for the full job.

```yaml
strategy:
  fail-fast: false
  matrix:
    stack: ${{ fromJson(needs.detect.outputs.stacks) }}
```

`fail-fast: false` keeps one failing stack from cancelling the others' plans.

## 5. Concurrency

```yaml
concurrency:
  group: tf-${{ matrix.stack }}-${{ needs.detect.outputs.environment }}
  cancel-in-progress: false
```

Never cancel a running apply: an interrupted apply leaves a held lock and partial state.
Scope the group per stack **and** environment so unrelated stacks run in parallel.
(`concurrency` at job level can use matrix values; at workflow level it cannot.)

## 6. Reusable workflow

Keep plan/apply steps in one `workflow_call` workflow (in the same repo or a central
CI repo) with inputs `environment`, `working-directory`, `action`. Callers only decide
*what* and *where*. Pin the reusable workflow to a tag or SHA, not `@main`.

Pass secrets with `secrets: inherit` or explicit names; prefer environment-scoped
`vars` for non-secret identifiers.

## 7. Variables that are secrets

Inputs marked `sensitive = true` are supplied as `TF_VAR_<name>` from GitHub
Environment secrets:

```yaml
env:
  TF_VAR_push_provider_credentials: ${{ secrets.PUSH_PROVIDER_CREDENTIALS }}
```

Never commit a `terraform.tfvars` holding keys or passwords to make CI work. Prefer
having Terraform create the secret container and loading the value out of band (see
`terraform-aws-secrets-management`).

## 8. Quality gates (pre-commit + CI)

Run the same hooks locally and in CI:

| Hook | Catches |
|---|---|
| `terraform_fmt` | Formatting drift |
| `terraform_validate` | Syntax, references, types |
| `terraform_tflint` | Naming, untyped/undocumented vars, missing tags, invalid instance types |
| `terraform_trivy` or `terraform_checkov` | Public buckets, open SGs, unencrypted stores |
| `gitleaks` / `detect-secrets` | Keys, passwords, private keys in commits |

Security hooks commented out "temporarily" are the usual reason secrets end up in history.

## 9. Self-hosted runners

If you use self-hosted runners, pin the runner label per job, install tools with
versioned setup actions (`hashicorp/setup-terraform@v3` with `terraform_version`), and
avoid ad-hoc `curl | python` bootstrap scripts inside workflows — bake tools into the
runner image instead.

## Checklist

- [ ] OIDC roles (plan read-only, apply restricted); no static AWS keys
- [ ] Plan on PR, posted as a comment; apply uses the saved plan artifact
- [ ] Production gated by a GitHub Environment with required reviewers
- [ ] Dynamic matrix per changed stack, `fail-fast: false`
- [ ] Concurrency per stack+env, `cancel-in-progress: false`
- [ ] Reusable workflow pinned to a tag/SHA
- [ ] fmt, validate, tflint, IaC scanner and secret scanner all enabled
- [ ] `.terraform.lock.hcl` committed; state, plans and secret tfvars ignored
