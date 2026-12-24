# Project Results, Lessons Learned & Roadmap

This document summarizes **verified outcomes** from the full lifecycle (design → deploy → debug → verify → tear down), honest engineering lessons learned, current limitations, and prioritized next technical steps.

---

## 1. Verified Project Outcomes

### Delivered & Proven
- **Clean, reproducible IaC platform:** Modular Terraform covering `vpc`, `ecr`, `acm`, `alb`, `ecs`, `observability`, `bootstrap`, and an optional `static_spa` alternative — validated offline (`fmt`, `validate`, `tflint`, `checkov`, `trivy config`, `gitleaks`).
- **Passwordless GitHub Actions CI/CD:** 5 SHA-pinned workflows (`ci`, `build-push`, `deploy`, `terraform`, `terraform-destroy`) using OIDC federation across separated roles pinned to immutable repository subject IDs (`tf-plan`, `tf-apply`, `ecr-push`, `ecs-deploy`, optional `tf-destroy`).
- **Hardened container runtime:** Multi-stage build (`node:22-alpine` → digest-pinned `nginx:1.28-alpine`), non-root `USER 101:101`, `readonlyRootFilesystem = true`, `capabilities.drop = ["ALL"]` on the application container, `tmp-init` ephemeral volume setup, stdout/stderr logs, `/health` silenced from access logs, CSP/HSTS/security headers, and `404` responses on missing `/assets/*`.
- **Live deployment verified end-to-end (prior to teardown):**
  - `GET https://app.provisionglobal.org/` → `HTTP/2 200` (TLS 1.3, `ssl_verify_result=0`, `server: nginx`)
  - `GET https://app.provisionglobal.org/health` → `HTTP/2 200`, `{"status":"ok"}`
  - `GET https://app.provisionglobal.org/assets/missing.js` → `HTTP 404`
  - `GET http://app.provisionglobal.org/` → `301` → `https://app.provisionglobal.org:443/`
  - `deploy.yml` rolling deployment + health verification passed in `1m12s`
- **Root domain protected throughout:** `provisionglobal.org` kept its original `A` record and remained healthy (`HTTP 302`, valid TLS) before, during, and after teardown.
- **Full clean teardown verified:**
  - ECR emptied (parent manifest list + 2 child digests removed cleanly)
  - `terraform-destroy.yml` destroyed **`52/52`** `dev` resources (`3m10s`, zero errors)
  - Direct AWS CLI checks confirmed **`0`** ALBs, **`0`** NAT GWs, **`0`** EIPs, **`0`** non-default VPCs, **`0`** ECS clusters, **`0`** ECR repos, **`0`** ACM certs, **`0`** log groups/alarms, **`0`** SNS topics, and **`None`** budgets in `us-west-1`
  - Bootstrap S3 state bucket emptied (`41` object versions/delete markers removed — verified verbatim) and bootstrap stack destroy reported completed by the operator *(final blank S3/OIDC/IAM CLI output not pasted into retained verification logs)*
- **Clean repository separation:** Standalone private repository (`provisionglobal-ecs-app`) created with a single clean commit, zero old screenshots/history, zero sensitive metadata, and original public repository restored byte-for-byte to its August 2026 commit and detached from the new AWS account.

*(No fabricated time-savings percentages or synthetic traffic metrics are claimed.)*

---

## 2. Key Lessons Learned

### Cloud Runtime & Security Lessons
1. **Local Docker does not fully mirror AWS Fargate:** `docker run --read-only --tmpfs /tmp` passed locally because `--tmpfs` mounts writable (`1777`). Fargate creates empty ephemeral volumes owned by `root:root` (`0755`), causing non-root `nginx` to exit `1` on `/tmp/client_temp`. Furthermore, Fargate rejects `capabilities.add: ["CHOWN"]` (only `SYS_PTRACE` is permitted in `capabilities.add`). Reusing the pinned image in a 1-second `tmp-init` container kept the main web container fully locked down.
2. **Verify live GitHub OIDC JWT claims *before* bootstrap:** This account emits immutable repository subject claims (`use_immutable_subject: true`) containing numeric owner/repo IDs — and adding `environment: dev` replaces `:ref:refs/heads/main` with `:environment:dev`. Querying `actions/oidc/customization/sub` first prevents failed role assumptions.
3. **Question permission errors before widening IAM:** `deploy.yml` failed with `ecr:GetAuthorizationToken` only because it called `amazon-ecr-login` to grab the registry hostname string. Removing that step and calling `aws sts get-caller-identity` fixed the workflow while keeping IAM strictly least-privilege.
4. **Fresh AWS accounts expose hidden bootstrap prerequisites:** Brand-new accounts lack `AWSServiceRoleForElasticLoadBalancing` and `AWSServiceRoleForECS` (created once via admin CLI rather than granting `iam:CreateServiceLinkedRole` to CI), and Terraform's AWS provider requires `sns:GetSubscriptionAttributes` / `sns:SetSubscriptionAttributes` and `budgets:TagResource` / `ListTagsForResource` / `UntagResource` across create/read/destroy lifecycles.
5. **ECR manifest lists and versioned S3 buckets require ordered teardown:** `ecr batch-delete-image` must remove the parent manifest list before child digests; versioned S3 buckets require deleting all object versions *and* delete markers (plus removing `prevent_destroy = true` intentionally) before bucket deletion succeeds.
6. **Cost hygiene requires full teardown, not scaling to zero:** Scaling ECS `desired_count` to `0` stops only compute billing (~$10/mo). The NAT Gateway, ALB, and 3 Public IPv4s (~$63–$66/mo combined in `us-west-1`) keep billing 24/7. AWS Budgets notify only — they never cap spend.

### Workflow & Collaboration Lessons
- **Read-only separation of duties paid off:** Having an independent Security & Cost Reviewer and AWS Cloud Architect challenge implementation choices caught licensing risks, unpatched CVEs, and the ECS-vs-S3+CloudFront cost mismatch early.
- **Human oversight mattered most at boundaries:** Every irreversible step (IAM trust updates, DNS cutover, repo separation, metadata scrubbing, and full teardown) benefited from explicit plan review and direct verification from the Technical Lead's authenticated terminal.
- **Documentation drifts fast if unverified:** Inspecting the actual codebase revealed the original README still referenced an old domain, `:latest` tags, and outdated "deferred" lists — verifying claims against code and live output is essential.

---

## 3. Current Limitations (Honest Assessment)

1. **Known unpatched vulnerabilities in the demo app/image:** `DEPENDENCY_CVE_REPORT.md` documents `160` production npm advisories (`1` critical `crypto-js@4.1.1`) and `105` Alpine OS CVEs in the pinned `nginx:1.28-alpine` digest. Acceptable only for isolated demo/testing, **not** sensitive client data.
2. **Security scanners are not yet automated in `ci.yml`:** `tflint`, `checkov`, `hadolint`, `actionlint`, `gitleaks`, and `trivy` ran locally during prep, not as blocking GitHub Actions PR jobs.
3. **`tf-plan` missing one read-only permission:** `it-tools-github-tf-plan` needed `budgets:ListTagsForResource` to refresh the AWS Budget cleanly (remember to add that 1 line in `infra/bootstrap/main.tf` before the next redeploy).
4. **No high availability in `dev`:** Live `dev` ran 1 Fargate task and 1 NAT Gateway with WAF, ALB access logs, VPC Flow Logs, CMK KMS, Container Insights, deletion protection, and autoscaling disabled.
5. **Licensing still open:** `app/` is **GNU GPLv3** (`app/LICENSE`); no root `LICENSE` is activated pending legal scope review.
6. **External DNS & bootstrap state are manual:** DNS records live outside Terraform; `infra/bootstrap/` state ran locally rather than in a separate backend.
7. **Over-engineered for a purely static SPA:** ECS Fargate was chosen deliberately to validate a reusable container platform, whereas S3 + CloudFront (~$0–$2/mo) is the better economic fit for static-only frontends.

---

## 4. Prioritized Technical Roadmap

| Priority | Improvement | Purpose | Est. Cost Impact |
| --- | --- | --- | --- |
| **1** | **Add `tflint`, `checkov`, `hadolint`, `actionlint`, `gitleaks`, and `trivy` to `.github/workflows/ci.yml`** | Automate PR quality and security gates (currently local only) | `$0` (standard Actions minutes) |
| **2** | **Add `"budgets:ListTagsForResource"` to `tf_plan` in `infra/bootstrap/main.tf`** | Ensures read-only `Terraform Plan` passes cleanly on the next redeploy | `$0` |
| **3** | **Remediate npm & Alpine base image CVEs** (or pair the platform with a minimal permissively licensed dynamic API app) | Remove known critical/high findings and showcase real backend ECS workloads | `$0` |
| **4** | **Tighten `tf-apply` / `tf-destroy` wildcard IAM actions & add PR-level `terraform plan` visibility** | Reduce CI blast radius and show plan diffs before merging to `main` | `$0` |
| **5** | **Deploy `infra/examples/static-spa/` (S3 + CloudFront) & add synthetic uptime monitoring** | Compare static edge hosting vs. ECS Fargate directly and detect external DNS/TLS failures | `~$0.50–$2/mo` |
| **6** | **Optional Route 53 DNS automation & `prod` validation drill** | Fully automate ACM validation/records and test multi-AZ HA toggles (`nat_gateway_count = 2`, WAF, logs, KMS, autoscaling) | `~$0.50/mo` (zone) / `~$135–$160/mo` while `prod` runs |
