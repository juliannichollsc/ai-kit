# Workflow Examples

Repository layout assumed: one directory per stack under `stacks/`, shared modules
under `modules/`. Each GitHub Environment (`development`, `staging`, `production`)
defines `vars.AWS_PLAN_ROLE_ARN`, `vars.AWS_APPLY_ROLE_ARN`, `vars.AWS_REGION`.

## `.github/workflows/terraform.yml` — caller

```yaml
name: terraform
on:
  pull_request:
    paths: ["stacks/**", "modules/**", ".github/workflows/terraform*.yml"]
  push:
    branches: [develop, staging, main]
    paths: ["stacks/**", "modules/**"]

permissions: { contents: read }

jobs:
  detect:
    runs-on: ubuntu-latest
    outputs:
      stacks: ${{ steps.matrix.outputs.stacks }}
      environment: ${{ steps.env.outputs.environment }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v3
        id: filter
        with:
          filters: |
            shared:     ['modules/**', '.github/workflows/terraform*.yml']
            networking: ['stacks/networking/**']
            orders:     ['stacks/orders/**']
            web:        ['stacks/web/**']
      - id: matrix
        env:
          CHANGES: ${{ steps.filter.outputs.changes }}   # JSON array of matched filter names
        run: |
          all='["networking","orders","web"]'
          if echo "$CHANGES" | jq -e 'index("shared")' >/dev/null; then stacks=$all
          else stacks=$(echo "$CHANGES" | jq -c '[.[] | select(. != "shared")]'); fi
          echo "stacks=$stacks" >> "$GITHUB_OUTPUT"
      - id: env
        run: |
          case "${{ github.base_ref || github.ref_name }}" in main) e=production ;; staging) e=staging ;; *) e=development ;; esac
          echo "environment=$e" >> "$GITHUB_OUTPUT"

  plan:
    needs: detect
    if: needs.detect.outputs.stacks != '[]'
    strategy:
      fail-fast: false
      matrix:
        stack: ${{ fromJson(needs.detect.outputs.stacks) }}
    uses: ./.github/workflows/terraform-run.yml
    with:
      environment: ${{ needs.detect.outputs.environment }}
      stack: ${{ matrix.stack }}
      action: plan
      comment: ${{ github.event_name == 'pull_request' }}
    secrets: inherit

  apply:
    needs: [detect, plan]
    if: github.event_name == 'push' && needs.detect.outputs.stacks != '[]'
    strategy:
      fail-fast: false
      max-parallel: 1          # respect stack ordering when outputs feed each other
      matrix:
        stack: ${{ fromJson(needs.detect.outputs.stacks) }}
    uses: ./.github/workflows/terraform-run.yml
    with:
      environment: ${{ needs.detect.outputs.environment }}
      stack: ${{ matrix.stack }}
      action: apply
    secrets: inherit
```

## `.github/workflows/terraform-run.yml` — reusable

```yaml
name: terraform-run
on:
  workflow_call:
    inputs:
      environment:       { type: string, required: true }
      stack:             { type: string, required: true }    # directory under stacks/
      action:            { type: string, required: true }    # plan | apply
      comment:           { type: boolean, default: false }

jobs:
  run:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}   # production approval gate lives here
    concurrency:
      group: tf-${{ inputs.stack }}-${{ inputs.environment }}
      cancel-in-progress: false
    permissions:
      id-token: write
      contents: read
      pull-requests: write
    defaults:
      run:
        working-directory: stacks/${{ inputs.stack }}
    env:
      TF_IN_AUTOMATION: "true"
      TF_INPUT: "false"
      ARTIFACT: tfplan-${{ inputs.stack }}-${{ inputs.environment }}
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with: { terraform_version: 1.10.5, terraform_wrapper: false }
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ inputs.action == 'apply' && vars.AWS_APPLY_ROLE_ARN || vars.AWS_PLAN_ROLE_ARN }}
          aws-region: ${{ vars.AWS_REGION }}

      - run: terraform init -lockfile=readonly
      - run: terraform workspace select -or-create ${{ inputs.environment }}

      - name: Plan
        if: inputs.action == 'plan'
        run: |
          terraform plan -out=tfplan -no-color | tee plan.txt
          terraform show -no-color tfplan > plan-full.txt
      - uses: actions/upload-artifact@v4
        if: inputs.action == 'plan'
        with:
          name: ${{ env.ARTIFACT }}
          path: stacks/${{ inputs.stack }}/tfplan
          retention-days: 5
      - name: Comment plan
        if: inputs.action == 'plan' && inputs.comment
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const body = fs.readFileSync(`${process.env.GITHUB_WORKSPACE}/stacks/${{ inputs.stack }}/plan.txt`, 'utf8');
            const trimmed = body.length > 60000 ? body.slice(-60000) : body;
            await github.rest.issues.createComment({
              ...context.repo, issue_number: context.issue.number,
              body: `### Plan \`${{ inputs.stack }}\` → ${{ inputs.environment }}\n\`\`\`\n${trimmed}\n\`\`\``,
            });

      - uses: actions/download-artifact@v4
        if: inputs.action == 'apply'
        with:
          name: ${{ env.ARTIFACT }}
          path: stacks/${{ inputs.stack }}
      - name: Apply saved plan
        if: inputs.action == 'apply'
        run: terraform apply tfplan
```

Notes:

- Artifacts are run-scoped: apply always downloads the plan made in the same run.
- PRs targeting `main` resolve to `production` and would hit its approval gate just to
  plan. If that is noisy, add a `production-plan` environment without reviewers that only
  exposes the read-only plan role.
- `terraform apply tfplan` fails with "Saved plan is stale" if state changed since the
  plan; that is the desired behavior — re-run the workflow.
- `-lockfile=readonly` fails if `.terraform.lock.hcl` is missing or outdated.
- Plans print non-`sensitive` values: mark secret variables/outputs `sensitive = true`.

## `.github/workflows/terraform-manual.yml` — dispatch

```yaml
name: terraform-manual
on:
  workflow_dispatch:
    inputs:
      stack:  { type: choice, options: [networking, orders, web] }
      action: { type: choice, default: plan, options: [plan, apply] }

jobs:
  env:
    runs-on: ubuntu-latest
    outputs: { environment: "${{ steps.e.outputs.environment }}" }
    steps:
      - id: e
        run: |   # same mapping as the caller workflow
          case "${{ github.ref_name }}" in main) e=production ;; staging) e=staging ;; *) e=development ;; esac
          echo "environment=$e" >> "$GITHUB_OUTPUT"
  plan:
    needs: env
    uses: ./.github/workflows/terraform-run.yml
    with: { environment: "${{ needs.env.outputs.environment }}", stack: "${{ inputs.stack }}", action: plan }
    secrets: inherit
  apply:
    needs: [env, plan]
    if: inputs.action == 'apply'
    uses: ./.github/workflows/terraform-run.yml
    with: { environment: "${{ needs.env.outputs.environment }}", stack: "${{ inputs.stack }}", action: apply }
    secrets: inherit
```

Keep choice options unique and in sync with `stacks/` (a CI check can diff them).
