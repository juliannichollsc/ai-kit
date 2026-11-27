# Leaked Secret Response

A secret is "leaked" the moment it reaches a shared place: a pushed commit (any
branch), a PR comment, a CI log, a ticket, a chat message, a screenshot. Deleting
it afterwards does not un-leak it — clones, forks, caches, and CI artifacts keep it.

## Order of operations

**1. Rotate first.** Purging history before rotating leaves a working credential in every existing clone.

| Kind | Rotate by |
|---|---|
| Terraform-generated (`random_password`) | `terraform apply -replace=random_password.<name>` then force new ECS deployment |
| RDS master password | `manage_master_user_password` rotation, or `modify-db-instance --master-user-password` |
| Cloud provider service-account key | Create new key, update secret store, **delete** the old key |
| Mobile push signing key | Revoke in the vendor portal, issue a new key, update GitHub environment secret, re-apply |
| SMTP / app password | Revoke in the mail provider, issue new, update parameter |
| AWS access key | Deactivate → delete; move the workload to roles/OIDC |
| SSH private key | Remove the public key from hosts; prefer SSM Session Manager |

**2. Verify the old value is dead.** Try it (from a safe context) or check the provider's key list. A rotation that left the old key active is not a rotation.

**3. Investigate use.** CloudTrail for AWS credentials; vendor audit logs for third-party keys. Note the exposure window (first commit/push time → revocation time).

**4. Remove from the code path.** Replace the value with the correct flow (`docs/secret-flows.md`) in a normal PR. The PR must not re-include the old value in the diff context.

**5. Purge history (optional, coordinated).** Only after rotation:

```bash
# On a fresh mirror clone
git clone --mirror git@github.com:acme/infrastructure.git
cd infrastructure.git
git filter-repo --replace-text ../replacements.txt   # or --path <file> --invert-paths
git push --force --mirror
```

- Coordinate with everyone who has a clone; they must re-clone.
- Ask the hosting provider to purge cached views and PR refs if needed.
- History rewriting is hygiene, not remediation — step 1 is the remediation.

**6. Prevent recurrence.** Add or tighten scanning (below) and add the file pattern to `.gitignore`.

## Scanning

### Pre-commit

```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.21.2
    hooks:
      - id: gitleaks
```

Or with `detect-secrets` and a reviewed baseline:

```yaml
  - repo: https://github.com/Yelp/detect-secrets
    rev: v1.5.0
    hooks:
      - id: detect-secrets
        args: ["--baseline", ".secrets.baseline"]
```

A baseline file that exists but whose hook is commented out gives a false sense of coverage. If you keep a baseline, the hook must run.

### CI (catches `--no-verify` and web edits)

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0
- uses: gitleaks/gitleaks-action@v2
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

Enable the hosting platform's native secret scanning and push protection where available — it blocks the push instead of reporting after the fact.

### Full-history audit of an existing repo

```bash
gitleaks detect --source . --log-opts="--all" --report-path gitleaks-report.json
```

Treat every finding as live until proven rotated.

## Terraform-specific leak surfaces

| Surface | Mitigation |
|---|---|
| `*.tfvars` committed | `.gitignore`, flow D |
| `default` values in `variables.tf` | Review rule: no credentials in defaults |
| Plan output in CI logs | `sensitive = true`; never `terraform show -json` into logs |
| Saved plan files uploaded as artifacts | Plans contain sensitive values in plaintext — short retention, restricted access, or don't upload |
| State file | Encrypted, versioned bucket with narrow access |
| `TF_LOG=DEBUG` in CI | Logs request bodies; only enable temporarily and never on apply jobs |

## Post-incident checklist

- [ ] Every exposed credential rotated and old value confirmed revoked
- [ ] Exposure window and access logs reviewed
- [ ] Code moved to a proper secret flow
- [ ] Scanning enforced in pre-commit **and** CI
- [ ] History purge done or consciously skipped (rotation already complete)
- [ ] Lessons captured as a generic rule, without reproducing the secret anywhere
