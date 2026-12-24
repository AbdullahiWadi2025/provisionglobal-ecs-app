# Engineering Workflow, Discovery & Deployment Planning

This document traces the actual delivery lifecycle used to take the `it-tools` application from an unassumed codebase through architecture planning, hardening, live AWS ECS Fargate deployment, verification, and full teardown.

---

## 1. End-to-End Delivery Lifecycle

| Phase | Purpose | Key Outputs | Gate Before Next Phase |
| --- | --- | --- | --- |
| **1. Discovery & Baseline** | Inspect code, dependencies, existing infra, and licenses read-only | Fact-based inventory, baseline test/lint/audit results, open questions | Technical Lead confirms scope & target architecture |
| **2. Architecture & Cost Planning** | Compare hosting options, size `dev` vs. `prod`, document IAM/OIDC & DNS safety | Terraform design plan, `us-west-1` cost estimate, approval gates | Technical Lead approves region, sizing, and budget |
| **3. Local Implementation & Hardening** | Modularize Terraform, harden `Dockerfile`/`nginx.conf`, fix app bugs, tighten CI workflows | Feature-branch diffs, local test & static scan results | Technical Lead reviews diffs/PRs |
| **4. Independent Review** | Security, cost, licensing, and QA review of actual diffs (read-only) | `DEPENDENCY_CVE_REPORT.md`, `LICENSES.md`, gate verdicts | Open risks acknowledged or deferred explicitly |
| **5. Controlled Live Rollout** | Bootstrap OIDC + S3 state, push immutable image, request ACM cert, add DNS, deploy full stack | Verified HTTPS endpoint, security headers, `/health`, alarms confirmed | Technical Lead executes AWS/DNS gates |
| **6. Runtime Stabilization** | Diagnose real cloud failures from logs, fix cleanly via PRs, re-verify live | `tmp-init` fix, `deploy.yml` least-privilege fix, green health check | Live checks verified directly |
| **7. Clean Teardown** | Empty ECR + remove `dev` stack via CI, verify AWS empty, empty & remove bootstrap state | `52/52` destroyed, blank AWS CLI check, root domain intact | Confirmed zero lingering `dev` resources |

---

## 2. Repository Discovery & Assessment (Worked Process)

Rather than assuming the application's stack, runtime behavior, or readiness, discovery started from direct read-only inspection of the repository:

1. **Application Classification:**
   - Verified `app/package.json`: `it-tools` (`2024.10.22-7ca5933`), Vue 3 + Vite 4 + TypeScript + Naive UI, `pnpm@9.11.0`, licensed under **GNU GPLv3** (`app/LICENSE`).
   - Confirmed runtime nature: **100% client-side static SPA** (no backend API, no database, no runtime secrets required).
2. **Baseline Quality & Security Audit (isolated working copy):**
   - Verified `pnpm typecheck` passed, `vitest` passed (`33/33` files / `138/138` tests at initial baseline; later expanded during hardening), and identified lint config error (`ENOENT: app/.gitignore`).
   - Identified nginx/runtime gaps: logs written to `/tmp/nginx_access.log` instead of `/dev/stdout`, missing `server_tokens off`, missing HTTP security headers, and `GET /assets/nonexistent.js` returning `200 text/html` instead of `404`.
   - Cataloged supply-chain posture without blind upgrades: `160` production npm advisories (`1` critical `crypto-js@4.1.1`) and `105` Alpine OS CVEs in the pinned runtime base image snapshot ([DEPENDENCY_CVE_REPORT.md](../DEPENDENCY_CVE_REPORT.md)).
   - Measured container memory usage locally (~5 MiB idle), confirming `256` CPU / `512` MiB was ample for `dev` sizing.
3. **DNS & Domain Safety Discovery:**
   - Queried authoritative DNS for `provisionglobal.org` read-only and detected an **existing wildcard `*` record** pointing to the live root website IP.
   - Verified that adding an explicit `CNAME` for `app` overrides the wildcard **only** for `app.provisionglobal.org`, leaving the root `A` record and `*` untouched.
   - Confirmed ACM module scopes strictly to `var.domain_name` (never root, never wildcard).
4. **Repository & Licensing Boundaries:**
   - Identified GNU GPLv3 obligations in `app/` and kept original infrastructure code separate from commercial starter-kit reuse in a different private repository.
   - Deferred root `LICENSE` / `NOTICE` activation pending formal legal scope review.

---

## 3. AWS Architecture & Deployment Planning

Key decisions documented and approved by the Technical Lead *before* creating AWS resources:

| Decision | Options Evaluated | Selected Choice & Rationale |
| --- | --- | --- |
| **Hosting Platform** | S3 + CloudFront (~$0–$2/mo) vs. ECS Fargate (~$73–$77/mo `dev`) | **ECS Fargate** for the container platform reference implementation; S3 + CloudFront preserved as an optional module (`infra/modules/static_spa/`) and recommended for purely static client workloads. |
| **AWS Region** | `us-west-1` vs. `us-west-2` (~$5–$6/mo lower) / `us-east-1` | Stayed in **`us-west-1`** as directed by the Technical Lead. |
| **`dev` Task Sizing** | `512/1024` (original) vs. `256/512` | **`256` CPU / `512` MiB** (~$10/mo savings vs. `512/1024`), validated against actual static SPA footprint. |
| **CI/CD Auth** | Long-lived IAM user keys vs. GitHub Actions OIDC | **OIDC with 4 separated roles** (+ optional `tf-destroy` role) pinned to immutable repository IDs. |
| **State Locking** | S3 + DynamoDB table vs. S3 native lockfile | **S3 native `use_lockfile = true`** (Terraform `>= 1.10`), eliminating DynamoDB cost and setup. |
| **ACM Cutover** | Single blind `terraform apply` vs. targeted cert request first | Targeted `module.acm.aws_acm_certificate.main` first so exact DNS validation `CNAME` could be added **before** `aws_acm_certificate_validation` waited (avoiding a 20-minute CI timeout). |
| **Cost Guardrail** | Unmonitored spend vs. AWS Budget + SNS | **$90/mo AWS Budget** with 4 threshold alerts (explicitly documented as alert-only, not a hard spending cap). |
| **Repository Separation** | Continue in original public history vs. clean standalone repo | Moved live project into clean, single-commit private repo **`provisionglobal-ecs-app`** (zero old screenshots/history) and restored the original public repo to its August 2026 state. |

---

## 4. Worked Example: Real Deployment Sequence

The actual execution sequence proved the workflow end-to-end:

1. **Bootstrap IAM & State:** Applied `infra/bootstrap/` locally; verified GitHub's immutable `sub` claim via API and updated all 4 trust policies in place (`0 added, 4 changed, 0 destroyed`).
2. **ECR First, Then Image:** Dispatched `terraform.yml` with `bootstrap_ecr_only=true` → created `it-tools-dev-frontend` repo + lifecycle policy. Fixed `-dev-` default scoping on `ecr_repository_name`/`ecs_cluster_name`/`ecs_service_name` after `build-push.yml` caught a `403`, then pushed immutable `${GITHUB_SHA}` image.
3. **Subdomain ACM & DNS #1:** Targeted `module.acm.aws_acm_certificate.main`, added the exact validation `CNAME` in external DNS, verified propagation on both authoritative NS and default resolver (confirming root `A` unchanged).
4. **Full Stack & Brand-New Account Gaps:** Created ELB and ECS service-linked roles from admin CLI (keeping `iam:CreateServiceLinkedRole` out of CI), added 5 missing SNS/Budgets actions to `tf-apply`, then completed full `dev` apply.
5. **DNS #2 & Runtime Fix:** Pointed `CNAME app` → ALB. Verified valid TLS (`ssl_verify_result=0`) and `301` redirect, diagnosed `503` via CloudWatch logs (`mkdir() "/tmp/client_temp" failed (13: Permission denied)`), fixed Fargate's disallowed `CHOWN` capability with a 1-second `tmp-init` container, and removed unnecessary `amazon-ecr-login` from `deploy.yml`.
6. **Live Verification & Clean Teardown:** Confirmed `HTTP/2 200` on `/` and `/health`, `404` on `/assets/missing.js`, and root site unaffected. After completing verification and documentation, emptied ECR images, enabled the dedicated `tf-destroy` role, executed `terraform-destroy.yml` (`52/52` destroyed), verified empty AWS CLI readbacks, emptied `41` S3 state versions/markers, and removed the bootstrap stack.
