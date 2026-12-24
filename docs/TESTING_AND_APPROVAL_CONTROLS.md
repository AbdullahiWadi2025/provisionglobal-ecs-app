# Testing, Validation & Human Approval Controls

This document records **which checks actually ran**, what evidence supported each phase, and **where human engineering judgment and approval gates controlled progression**.

---

## 1. Validation & Testing Matrix

### 1.1 Checks Actually Wired Into GitHub Actions CI
| Check | Workflow | Result |
| --- | --- | --- |
| `pnpm lint` (ESLint) | `ci.yml` | Passed (`0` errors; `3` pre-existing UnoCSS ordering warnings) |
| `pnpm typecheck` (`vue-tsc`) | `ci.yml` | Passed (exit `0`) |
| `pnpm test:unit:run` (Vitest) | `ci.yml` | Passed (`35/35` files, `148/148` tests) |
| `VITE_VERCEL_ENV=production pnpm build` | `ci.yml` | Passed |
| `terraform fmt -check -recursive` | `ci.yml` / `terraform.yml` | Passed |
| `terraform init -backend=false` & `terraform validate` (`infra/`) | `ci.yml` / `terraform.yml` | Passed (`Success! The configuration is valid.`) |
| Credentialed `terraform plan -lock=false` (redacted summary) | `terraform.yml` (`push` to `main`) | Post-cutover test confirmed OIDC + S3 state access; failed only on missing `budgets:ListTagsForResource` on `tf-plan` |
| Amazon ECR `scan_on_push = true` | AWS ECR (post-push) | Configured in `infra/modules/ecr/main.tf` *(advisory only — does not block deployments)* |

### 1.2 Checks Run Locally or Manually
| Check / Tool | Scope | Verified Result |
| --- | --- | --- |
| `terraform validate` (`infra/bootstrap/`) | Bootstrap IAM/state stack | Passed locally |
| `tflint` | `infra/` modules | Passed locally |
| `checkov` | `Dockerfile` & `infra/modules/ecs/main.tf` | `Dockerfile`: `48/48` passed · `ecs/main.tf`: `32/33` passed (`CKV_AWS_65` Container Insights intentionally off in `dev`) |
| `hadolint` | `Dockerfile` | Passed locally (exit `0`) |
| `actionlint` | `.github/workflows/*.yml` | Passed locally |
| `trivy config` | `Dockerfile` & `infra/` | `0` CRITICAL misconfigurations |
| `gitleaks` | Working tree (`.gitleaks.toml`) | `no leaks found` (narrow allowlist for public JWT.io sample literal and gitignored minified `app/dist/` helpers) |
| `pnpm audit --prod` & `trivy image` | Dependencies & OS packages | **Blocked for prod/client use** — `160` npm advisories (`1` critical `crypto-js@4.1.1`) & `105` Alpine OS CVEs documented in [DEPENDENCY_CVE_REPORT.md](../DEPENDENCY_CVE_REPORT.md) |
| Docker RO-FS smoke test | Built container (`--read-only`, `--cap-drop ALL`, `USER 101:101`) | `/health` `200`, `/assets/missing.js` `404` on stdout, `HEALTHCHECK` exit `0`, `STOPSIGNAL` clean exit `0` |
| `infra/tests/contract.tftest.hcl` | Offline Terraform contract tests | Present in repo for module contract validation |

### 1.3 Checks Planned / Not Yet Implemented
- Wiring `tflint`, `checkov`, `hadolint`, `actionlint`, `gitleaks`, and `trivy` directly into `.github/workflows/ci.yml` as automated PR gates
- PR-level `terraform plan` comments before merge to `main`
- Blocking ECR/container CVE gate and automated dependency remediation
- Playwright end-to-end tests (`test:e2e` exists in `app/package.json` but was not run against a deployed AWS environment)
- Load / stress testing (`256/512` sizing was validated for idle/light SPA traffic only)
- Synthetic external uptime checks (Route 53 health check / canary)

### 1.4 Live Cloud Verification (Executed While `dev` Was Deployed)

| Test | Verification Method | Actual Output |
| --- | --- | --- |
| **OIDC Role Assumption** | GitHub Actions (`terraform.yml`, `build-push.yml`, `deploy.yml`, `terraform-destroy.yml`) | Roles authenticated with immutable `sub` prefix; zero static keys |
| **HTTPS / TLS 1.3** | `curl -sS -D - https://app.provisionglobal.org/` | `HTTP/2 200`, `ssl_verify_result=0`, `server: nginx` (no version leak) |
| **Security Headers** | Response header inspection | `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, HSTS, CSP, `Cache-Control` verified |
| **Health Endpoint** | `curl -i https://app.provisionglobal.org/health` | `HTTP/2 200`, `{"status":"ok"}` |
| **Missing Asset Handling** | `curl -o /dev/null -w "%{http_code}" .../assets/missing.js` | `HTTP 404` (not SPA fallback `200 text/html`) |
| **HTTP → HTTPS Redirect** | `curl -o /dev/null -w "%{http_code} %{redirect_url}" http://...` | `301` → `https://app.provisionglobal.org:443/` |
| **Root Domain Isolation** | `dig +short A provisionglobal.org` & `curl https://provisionglobal.org/` | Original `A` record unchanged; `HTTP 302`, `ssl_verify_result=0` |
| **Circuit Breaker Rollback** | Observed during initial Fargate `/tmp` crash | ECS detected `EssentialContainerExited` (`1`) and rolled back cleanly instead of hanging |
| **Automated Deploy Rollout** | `deploy.yml` (`ecs wait services-stable` + health polling) | Passed in `1m12s` with live health check verification |
| **`dev` Teardown Verification** | `terraform-destroy.yml` + direct AWS CLI checks across 10+ services | `52/52` destroyed; all `dev` resource queries returned blank / `None` |
| **Bootstrap State Cleanup** | Operator AWS CLI (`s3api list-object-versions` + `delete-objects`) | `41` versions/markers deleted (`Bucket is completely empty`); local `terraform destroy` confirmed completed by operator *(final blank S3/OIDC/IAM CLI output not pasted into retained logs)* |

---

## 2. Human Approval & Control Gates

No step crossing a cost, security, repository, DNS, or AWS boundary executed without explicit Technical Lead review and authorization:

| Gate | Decision Point | Human Action / Approval Exercised |
| --- | --- | --- |
| **Gate 0 — Scope & Discovery** | Read-only audit before editing | Approved read-only inspection first; prohibited live AWS changes or file edits until findings were reviewed |
| **Gate 1 — Architecture & Cost** | ECS Fargate vs. S3 + CloudFront, region, sizing | Selected **`us-west-1`**, **`256/512` `dev` sizing**, and ECS Fargate for the platform demo while keeping S3 + CloudFront as an optional module; deferred S3 production toggles initially |
| **Gate 2 — Licensing & CVEs** | Root `LICENSE`, GPLv3 boundary, dependency upgrades | Blocked blind npm/base-image upgrades; required CVE report first; split commercial starter kit into a separate private repo; kept root `LICENSE` unactivated pending legal review |
| **Gate 3 — Account & Identity** | Target AWS account & IAM setup | Supplied dedicated non-root IAM identity on a fresh account; kept credentials exclusively on the local admin terminal (never shared in chat or GitHub) |
| **Gate 4 — Bootstrap & OIDC Plans** | Applying IAM trust updates (`0 added, 4 changed, 0 destroyed`) | Reviewed every `terraform plan` output before approving `apply` for initial bootstrap, immutable `sub` fix, `-dev-` resource scoping, SNS/Budgets actions, new-repo OIDC cutover, and `tf-destroy` role enablement |
| **Gate 5 — DNS & Root Protection** | External DNS `CNAME` records & SNS alerts | Personally added only `app` and ACM validation `CNAME` records (never `@` or `*`) and confirmed the SNS alert email subscription |
| **Gate 6 — Repo Separation & Cleanup** | Public metadata & historical screenshots | Approved moving the live project into clean private `provisionglobal-ecs-app`, detaching/reverting the original public repo to its August 2026 commit, and keeping the repository strictly technical |
| **Gate 7 — Full Teardown** | Permanent infrastructure deletion | Explicitly approved ECR image deletion, `terraform-destroy.yml` (`confirm=DESTROY`), direct AWS CLI verification, and S3 versioned state emptying + bootstrap removal |

---

## 3. Why These Controls Mattered

- **No silent spend:** Always-on `dev` charges (~$73–$77/mo) were estimated up front, monitored with a `$90/mo` budget alert, and stopped via full teardown once verification finished.
- **No widened privileges under pressure:** Each IAM failure (`sts:AssumeRoleWithWebIdentity`, `ecr:GetAuthorizationToken`, `iam:CreateServiceLinkedRole`, `budgets:TagResource`, `sns:GetSubscriptionAttributes`) was paused, diagnosed, and solved minimally rather than switching to admin policies.
- **No false "green" claims:** Whenever a test failed, ran only locally, or couldn't execute in the remote sandbox, it was reported verbatim and resolved or recorded as an explicit limitation.
