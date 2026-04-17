# 21: Add Terraform destroy-and-recreate workflow (excluding bootstrap state)

## Problem Statement
When the deployed environment becomes broken or heavily drifted, there is no safe way to tear it all down and start fresh without manually deleting resources or risking orphaning the Terraform state backend. The bootstrap module (`deploy/bootstrap/`) provisions the S3 bucket (`chai-s-romashkoi-tf-state`) and DynamoDB lock table (`chai-s-romashkoi-tf-lock`) using local state — these must never be destroyed. Everything else (Lambda functions, CloudFront, S3 frontend bucket, DynamoDB profiles table, Route53/ACM records, IAM execution role) should be destroyable and recreatable in one operation.

## Architecture Decision

The cleanest approach is to add a `workflow_dispatch`-only GitHub Actions workflow (`recreate.yml`) that:

1. Runs `terraform destroy -auto-approve` in `deploy/` — this destroys all application-layer resources (Lambda, CloudFront, S3 frontend bucket, DynamoDB profiles table, ACM cert, Route53 records, IAM execution role) while leaving the bootstrap state backend untouched because `deploy/bootstrap/` is a separate root module with its own local state file and is never referenced by the main `deploy/` module.
2. Immediately runs the full CD pipeline steps (build Lambdas → `terraform apply` → build frontend → S3 sync → CloudFront invalidation) to recreate everything from scratch.

No Terraform code changes are required. The bootstrap module is already structurally isolated. The destroy step naturally skips it.

The workflow should require explicit manual trigger (`workflow_dispatch`) only — never run on push — to prevent accidental destruction.

## Affected Files / Components

- `.github/workflows/recreate.yml` — new workflow (destroy + full redeploy)
- No Terraform source changes needed

## Implementation Tasks

- [ ] Create `.github/workflows/recreate.yml` as a `workflow_dispatch`-only workflow
  - Reuse all build steps from `cd.yml` (uv sync, build_lambdas.sh, Node build)
  - Add `terraform destroy -auto-approve` step before `terraform apply`
  - Clear stale state lock before destroy (same pattern as in `cd.yml`)
  - Complete the full redeploy (apply → S3 sync → CF invalidation) after destroy

## Open Questions

- Should the workflow gate on a confirmation input (e.g. `workflow_dispatch` input `confirm: "yes"`) to prevent accidental triggers? Recommended yes.
- Route53 / ACM cert recreation may take several minutes for DNS propagation — the workflow will simply wait, but this should be documented in the workflow description.
