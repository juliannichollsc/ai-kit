# OIDC Trust Policies for GitHub Actions

## The `sub` claim

GitHub sets `sub` according to what triggered the job. The format decides what you can match.

| Trigger | `sub` value |
|---|---|
| Job with `environment: production` | `repo:acme/infrastructure:environment:production` |
| Push to a branch (no environment) | `repo:acme/infrastructure:ref:refs/heads/main` |
| Push of a tag | `repo:acme/infrastructure:ref:refs/tags/v1.2.0` |
| `pull_request` event | `repo:acme/infrastructure:pull_request` |

Important consequences:

- When a job declares `environment:`, the `sub` is the **environment form**, not the branch form. A trust policy that only allows `ref:refs/heads/main` will reject a job on `main` that also uses `environment: production`.
- `pull_request` tokens carry no branch information. Anything trusting `:pull_request` trusts every PR to that repo — only grant read-only/plan permissions to it.
- Repository and organization names are matched as strings. If a repo is renamed or transferred, the trust breaks (fail-closed). GitHub can customize the claim to include immutable `repository_id`; use that for high-value roles.

## Recommended shapes

**Production apply — environment-gated, exact match**

```hcl
condition {
  test     = "StringEquals"
  variable = "token.actions.githubusercontent.com:sub"
  values   = ["repo:acme/infrastructure:environment:production"]
}
```

Configure the `production` environment in GitHub with required reviewers and "Deployment branches: main only". Both controls must pass before GitHub will even issue the token for that job.

**Non-prod apply — several environments of one repo**

```hcl
condition {
  test     = "StringEquals"
  variable = "token.actions.githubusercontent.com:sub"
  values = [
    "repo:acme/infrastructure:environment:development",
    "repo:acme/infrastructure:environment:staging",
  ]
}
```

Better still: one role per environment, each in its own account, each trusting only its own environment.

**Plan on pull requests and main**

```hcl
condition {
  test     = "StringEquals"
  variable = "token.actions.githubusercontent.com:sub"
  values = [
    "repo:acme/infrastructure:pull_request",
    "repo:acme/infrastructure:ref:refs/heads/main",
  ]
}
```

**Service deploy role used by an application repo**

```hcl
condition {
  test     = "StringEquals"
  variable = "token.actions.githubusercontent.com:sub"
  values   = ["repo:acme/orders-api:environment:${terraform.workspace}"]
}
```

## Common mistakes

| Mistake | Effect | Fix |
|---|---|---|
| No `sub` condition at all | **Any** GitHub repository on the internet can assume the role | Always add `sub` |
| `StringLike` `repo:acme/*:*` | Every repo, branch, PR and environment in the org | Exact repo + environment |
| `StringLike` `repo:acme/*:ref:refs/heads/*` | Any contributor's feature branch in any repo | Restrict branch and repo |
| Only `aud` checked | Same as no `sub` | Check both |
| Same role trusted by dev and prod workflows | A dev pipeline can change prod | One role per environment |
| Role ARN stored as secret, access keys as fallback | Long-lived keys remain the weak point | Remove keys entirely |

## Reusable module interface

When wrapping this in a module, accept **explicit subjects**, not a free-form pattern:

```hcl
variable "github_subjects" {
  description = "Exact OIDC sub claims allowed to assume the role."
  type        = list(string)

  validation {
    condition = alltrue([
      for s in var.github_subjects :
      can(regex("^repo:[A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+:(environment:[A-Za-z0-9_.-]+|ref:refs/(heads|tags)/[A-Za-z0-9_./-]+|pull_request)$", s))
    ])
    error_message = "Subjects must name one repository (no wildcards) and an environment, ref, or pull_request."
  }
}
```

The validation makes the safe form the only form the module accepts — a wildcard in the repository segment fails at plan time.

## Verifying

```bash
# Who am I inside the workflow?
aws sts get-caller-identity

# Simulate whether a policy allows an action
aws iam simulate-principal-policy \
  --policy-source-arn "$ROLE_ARN" \
  --action-names ecs:UpdateService \
  --resource-arns "arn:aws:ecs:us-east-1:${ACCOUNT_ID}:service/app-cluster/orders-api"
```

Use IAM Access Analyzer policy validation (`aws accessanalyzer validate-policy`) in CI to catch overly broad trust or permissions before merge.
