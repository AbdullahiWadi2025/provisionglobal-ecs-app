# Testing, Validation & Human Approval Controls

This document records **which checks actually ran**, what evidence supported each phase, and **where human engineering judgment and approval gates controlled progression**.

---

## 1. Validation & Testing Matrix

### What Executed Locally vs. in GitHub Actions

| Check / Tool | Scope | Ran in CI (`ci.yml`)? | Verified Result |
| --- | --- | --- | --- |
| `pnpm lint` (ESLint) | `app/` source | **Yes** | Passed (`0` errors; `3` pre-existing UnoCSS ordering warnings) |
| `pnpm typecheck` (`vue-tsc`) | `app/` TypeScript | **Yes** | Passed (exit `0`) |
| `pnpm test:unit:run` (Vitest) | `app/` unit tests | **Yes** | Passed (`35/35` files, `148/148` tests after hardening fixes) |
| `VITE_VERCEL_ENV=production pnpm build` | Production SPA bundle | **Yes** | Passed |
| `terraform fmt -check -recursive` | `infra/` | **Yes** | Passed |
| `terraform validate` | `infra/` + `infra/bootstrap/` | **Yes** (`infra/`) / Local (`bootstrap/`) | Passed (`Success! The configuration is valid.`) |
| `tflint` | `infra/` modules | Local only | Passed |
| `checkov` | `Dockerfile` & `infra/modules/ecs/main.tf` | Local only | `Dockerfile`: `48/48` passed · `ecs/main.tf`: `32/33` passed (`CKV_AWS_65` Container Insights intentionally off in `dev`) |
| `hadolint` | `Dockerfile` | Local only | Passed (exit `0`) |
| `actionlint` | `.github/workflows/*.yml` | Local only | Passed |
| `trivy config` | `Dockerfile` & `infra/` | Local only | `0` CRITICAL misconfigurations |
| `gitleaks` | Working tree & commit scan (`.gitleaks.toml`) | Local only | `no leaks found` (narrow allowlist for public JWT.io sample literal and gitignored minified `app/dist/` helpers) |
| Docker RO-FS smoke test | Built container (`--read-only`, `--cap-drop ALL`, `USER 101:101`) | Local only | `/health` `200`, `/assets/missing.js` `404` on stdout, `HEALTHCHECK` exit `0`, `STOPSIGNAL` clean exit `0` |
| `pnpm audit --prod` & `trivy image` | Dependencies & OS packages | Local audit only | **Blocked for prod/client use** — `160` npm advisories (`1` critical `crypto-js@4.1.1`) & `105` Alpine OS CVEs documented in [DEPENDENCY_CVE_REPORT.md](../DEPENDENCY_CVE_REPORT.md) |
| `infra/tests/contract.tftest.hcl` | Offline Terraform contract tests | Local | Present in repo for module contract validation |

### Live Cloud Verification (Executed While `dev` Was Deployed)

| Test | Verification Method | Actual Output |
| --- | --- | --- |
| **OIDC Role Assumption** | GitHub Actions (`terraform.yml`, `build-push.yml`, `deploy.yml`, `terraform-destroy.yml`) | All roles authenticated with immutable `sub` prefix; zero static keys |
| **HTTPS / TLS 1.3** | `curl -sS -D - https://app.provisionglobal.org/` | `HTTP/2 200`, `ssl_verify_result=0`, `server: nginx` (no version leak) |
| **Security Headers** | Response header inspection | `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, HSTS, CSP, `Cache-Control` verified |
| **Health Endpoint** | `curl -i https://app.provisionglobal.org/health` | `HTTP/2 200`, `{"status":"ok"}` |
| **Missing Asset Handling** | `curl -o /dev/null -w "%{http_code}" .../assets/missing.js` | `HTTP 404` (not SPA fallback `200 text/html`) |
| **HTTP → HTTPS Redirect** | `curl -o /dev/null -w "%{http_code} %{redirect_url}" http://...` | `301` → `https://app.provisionglobal.org:443/` |
| **Root Domain Isolation** | `dig +short A provisionglobal.org` & `curl https://provisionglobal.org/` | Original `A` record unchanged; `HTTP 302`, `ssl_verify_result=0` |
| **Circuit Breaker Rollback** | Observed during initial Fargate `/tmp` crash | ECS detected `EssentialContainerExited` (`1`) and rolled back cleanly instead of hanging |
| **Automated Deploy Rollout** | `deploy.yml` (`ecs wait services-stable` + health polling) | Passed in `1m12s` with live health check verification |
| **Full Teardown Verification** | `terraform-destroy.yml` + direct AWS CLI checks across 10+ services | `52/52` destroyed; all `dev` resource queries blank; `41` S3 state versions/markers emptied & bootstrap removed |

### Testing Honesty Note
- **End-to-end Playwright tests (`app/`):** Configured in `app/package.json` (`test:e2e`), **not** executed against the live cloud deployment.
- **Load / stress testing:** Not executed — `256/512` `dev` sizing was validated against idle/light SPA usage, not concurrent production traffic.
- **CI security enforcement:** Local scans passed/reported findings, **not** yet automated as blocking checks inside `.github/workflows/ci.yml`.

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
