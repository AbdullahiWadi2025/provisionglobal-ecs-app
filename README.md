# Provision Global — AWS ECS Fargate Deployment Project

> **Project Status:** **Completed & intentionally torn down** — deployed to AWS (`us-west-1`), verified live over HTTPS at `https://app.provisionglobal.org`, and cleanly destroyed to prevent recurring AWS charges. This environment is **not currently running** and is **not claimed as a production-ready template as-is**. The existing root website `provisionglobal.org` remained untouched throughout.

This is an end-to-end AWS ECS Fargate cloud engineering project covering infrastructure automation with Terraform, secure GitHub Actions CI/CD, container hardening, cloud operations, testing, security reviews, and human-directed AI agent collaboration.

I acted as the technical lead and retained responsibility for architecture, technical decisions, security boundaries, AWS access, cost control, deployment approval, validation, and teardown. Specialized AI agents supported research, architecture review, local implementation, testing, troubleshooting, and documentation under explicit read-only and approval constraints. The repository documents the complete engineering lifecycle — decisions, issues encountered, verification results, deployment, and teardown.

---

## Technical Project Overview

**In plain English:** This project takes an existing web application ([IT Tools](https://github.com/CorentinTh/it-tools), a Vue 3 + Vite utility suite), packages it into a locked-down Docker container, and runs it on AWS inside a private network behind an HTTPS load balancer — with automated builds, deployments, health monitoring, and billing alerts managed as code rather than manual console clicks. Once verified end-to-end, the entire environment was intentionally torn down so no recurring AWS charges continue.

**Technical architecture:**
- **Application & Container:** Vue 3 + Vite 4 + TypeScript frontend (`app/`, GNU GPLv3) built in a multi-stage `Dockerfile` (`node:22-alpine` builder → digest-pinned `nginx:1.28-alpine` runtime) running as non-root `UID 101:101` on port `8080`, with `readonlyRootFilesystem = true`, dropped Linux capabilities, stdout/stderr logs, security headers, and `404` handling for missing `/assets/*` files.
- **Networking & TLS:** Modular Terraform VPC (`10.0.0.0/16`) across two Availability Zones (`us-west-1a`, `us-west-1c`) with public and private subnets, one NAT Gateway, an S3 Gateway VPC Endpoint (`$0` gateway cost), an internet-facing Application Load Balancer (`HTTP -> HTTPS 301`, `ELBSecurityPolicy-TLS13-1-2-2021-06`, `drop_invalid_header_fields = true`), and a DNS-validated ACM certificate scoped strictly to `app.provisionglobal.org`.
- **Compute & Registry:** Amazon ECR (`image_tag_mutability = "IMMUTABLE"`, `scan_on_push = true`, lifecycle retention) feeding an Amazon ECS Fargate service (`256` CPU / `512` MiB, `desired_count = 1` in `dev`) with private-subnet-only task networking, a 1-second `tmp-init` container for Fargate's ephemeral `/tmp` volume, and a deployment circuit breaker with automatic rollback.
- **Observability & Cost Controls:** CloudWatch Logs (`7`-day retention, `/health` silenced from access logs), five CloudWatch metric alarms (unhealthy targets, ALB 5xx, target 5xx, CPU >80%, memory >80%), SNS email alerts, and a `$90/mo` AWS Budget alert (**alert-only — not a spending cap**).
- **CI/CD & Identity:** Five SHA-pinned GitHub Actions workflows (`ci`, `build-push`, `deploy`, `terraform`, `terraform-destroy`) using passwordless **GitHub OIDC** federation and separated least-privilege IAM roles (`tf-plan`, `tf-apply`, `ecr-push`, `ecs-deploy`, plus optional `tf-destroy`) pinned to immutable GitHub repository subject IDs (`use_immutable_subject: true`), with encrypted S3 Terraform remote state and native `use_lockfile = true` locking.

```mermaid
flowchart LR
    U["Users (Browser)"] --> DNS["External DNS (app CNAME)"]
    DNS --> ALB["Public ALB (HTTPS 443 / HTTP 301)"]
    ACM["ACM Cert (subdomain only)"] -. "TLS 1.3" .-> ALB
    ALB --> TG["Target Group (IP mode, :8080, /health)"]
    TG --> ECS["ECS Fargate Task (Private Subnets, 256/512)"]
    ECS --> INIT["tmp-init (1s, chown/chmod /tmp)"]
    INIT --> APP["nginx 1.28-alpine (UID 101, RO rootfs, cap-drop ALL)"]
    ECS --> CW["CloudWatch Logs (7d) & 5 Alarms"]
    CW --> SNS["SNS Email Alerts"]
    BUD["AWS Budgets ($90/mo alert only)"] --> SNS
    ECR["Amazon ECR (immutable SHA tags, scan_on_push)"] --> ECS
    S3E["S3 Gateway VPC Endpoint"] -. "Private S3 path" .-> ECS
    GHA["GitHub Actions (OIDC, 4+1 roles)"] --> ECR
    GHA --> ECS
    GHA --> S3S["S3 Remote State (use_lockfile)"]
```

*(Diagram illustrates the deployed and verified `dev` topology prior to teardown.)*

---

## Human-Directed AI Engineering Workflow

This project used a **human-directed, agent-assisted workflow** with explicit separation of duties — not an uncontrolled deployment. Read-only roles (`aws_cloud_architect`, `security_cost_reviewer`, `business_product_researcher`) had no write or command tools, and the remote environment had no AWS credentials.

| Role | Function |
| --- | --- |
| **Technical Lead (Me)** | Objectives, architecture trade-offs, security/cost decisions, AWS credentials, plan review, DNS changes, and go/no-go approvals |
| **Coordinator / Technical Architect** | Scoped tasks, tracked dependencies, coordinated cross-reviews, and consolidated verified evidence |
| **Product & Technical Research** | Requirements, scope boundaries, licensing context, and open questions (read-only) |
| **AWS Cloud Architect** | VPC/IAM/ECS/ALB/ECR design, Well-Architected trade-offs, and HA recommendations (read-only) |
| **Terraform & DevOps Implementation** | Modular Terraform, bootstrap IAM, Docker/ECR integration, and GitHub Actions OIDC workflows (local write only) |
| **Application Development** | Application fixes, `nginx.conf`, multi-stage `Dockerfile`, and unit tests (local write only) |
| **QA & Testing** | Lint/typecheck/unit test execution, container RO-FS smoke tests, and verification checklists |
| **Security & Cost Review** | Independent IAM/OIDC/network/CVE audits and `us-west-1` cost reviews (read-only) |

| Ownership Layer | Summary |
| --- | --- |
| **Work performed by AI agents** | Code/config inspection, drafting Terraform and workflow diffs, running local tests/scans, parallel review feedback, troubleshooting analysis, and drafting documentation |
| **Work reviewed or approved by me** | Scope phases, Terraform diffs and plans, CVE/licensing reports, targeted runtime fixes (`tmp-init`, `deploy.yml` ECR login removal), repository separation, and documentation accuracy |
| **Decisions & responsibilities retained by me** | Target region (`us-west-1`), `256/512` `dev` sizing, choosing ECS Fargate over S3 + CloudFront for this demo, keeping root `LICENSE` inactive pending legal review, and accepting `dev` limitations |
| **Actions requiring my AWS credentials / direct approval** | Local `infra/bootstrap/` applies, OIDC trust updates, one-time ELB/ECS service-linked role creation, targeted ACM request, external DNS `CNAME` edits, SNS confirmation, ECR image deletion, `terraform-destroy.yml`, and AWS CLI post-destroy verification |

Full role boundaries and cross-review details: [docs/AGENT_TEAM_AND_ORCHESTRATION.md](docs/AGENT_TEAM_AND_ORCHESTRATION.md).

---

## Intentional Teardown & Cost Control

After live verification succeeded (`HTTP/2 200` on `/` and `/health`, `TLS verify: 0`, `404` on `/assets/missing.js`, `301` HTTP → HTTPS redirect, and `deploy.yml` rolling update in `1m12s`), the environment was **intentionally destroyed** to prevent unnecessary recurring charges (~$73–$77/mo always-on in `us-west-1`). Treating teardown as a planned milestone demonstrates cost awareness, clean lifecycle management, and responsible cloud engineering.

**Verified teardown results:**
- **`52 of 52`** targeted `dev` resources destroyed via `terraform-destroy.yml` (`3m10s`, zero errors) after clearing ECR images.
- **Direct AWS CLI checks (`us-west-1`)** returned empty / `None` for project ALBs, NAT Gateways, Elastic IPs, non-default VPCs, ECS clusters, ECR repositories, ACM certificates, CloudWatch log groups, CloudWatch alarms, SNS topics, and AWS Budgets.
- **Remote state cleanup:** All **`41`** object versions and delete markers were deleted from the versioned Terraform state bucket (`Bucket is completely empty`), and bootstrap teardown was executed locally (temporarily removing `prevent_destroy = true`). *(Note: final post-bootstrap blank CLI output for S3/OIDC/IAM roles was not pasted into retained verification logs.)*
- **Root domain unaffected:** `provisionglobal.org` retained its original `A` record and responded `HTTP 302` (`TLS verify: 0`) before, during, and after teardown.

---

## Security & Quality Engineering

| Category | Checks & Controls |
| --- | --- |
| **1. Wired into GitHub Actions CI (`ci.yml` / `terraform.yml`)** | ESLint (`pnpm lint`), `vue-tsc` (`pnpm typecheck`), Vitest (`pnpm test:unit:run`), production Vite build, `terraform fmt -check -recursive`, `terraform init -backend=false`, `terraform validate`, plus credentialed `terraform plan` on pushes to `main` (redacted resource summary) and ECR `scan_on_push = true` (advisory only) |
| **2. Run locally or manually during engineering** | `tflint`, `checkov` (`Dockerfile` + `ecs/main.tf`), `hadolint`, `actionlint`, `trivy` (`config` & `image`), `gitleaks`, `pnpm audit --prod`, Docker `--read-only` / `--cap-drop ALL` / non-root `101:101` smoke tests, security header inspection (`HSTS`, `CSP`, `X-Frame-Options`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`), and `dig`/`curl`/AWS CLI verification |
| **3. Planned / not yet implemented** | Wiring `tflint`, `checkov`, `hadolint`, `actionlint`, `gitleaks`, and `trivy` directly into `.github/workflows/ci.yml` as automated PR gates; PR-level `terraform plan` comments; automated CVE remediation; Playwright e2e execution against a deployed environment; load testing; and synthetic external uptime checks |

Detailed verification evidence and approval gates: [docs/TESTING_AND_APPROVAL_CONTROLS.md](docs/TESTING_AND_APPROVAL_CONTROLS.md).

---

## Limitations & Engineering Tradeoffs

These are known tradeoffs of the cost-conscious `dev` scope and demo application — none are hidden or claimed as fixed:

- **Single-task, single-NAT `dev` topology:** Used `1` Fargate task and `1` NAT Gateway (`us-west-1a`) to keep dev spend lower; an AZ outage interrupts service or outbound access.
- **Production hardening toggles disabled in `dev`:** WAFv2, ALB access logs, ALB deletion protection, VPC Flow Logs, customer-managed KMS keys, Container Insights, and autoscaling are coded (`infra/envs/prod.tfvars.example`) but were turned off in `dev`.
- **Known dependency & base-image CVEs:** Upstream `it-tools` (`2024.10.22-7ca5933`) had `160` production npm advisories (`1` critical `crypto-js@4.1.1`) and the pinned `nginx:1.28-alpine` digest had `105` Alpine OS CVEs at audit time ([DEPENDENCY_CVE_REPORT.md](DEPENDENCY_CVE_REPORT.md)). Not approved for sensitive production data without remediation.
- **CI scanner integration gap:** Security/IaC linters ran locally only, not yet as automated blocking jobs in `.github/workflows/ci.yml`.
- **Minor IAM gap & manual DNS/bootstrap:** `tf-plan` lacked `budgets:ListTagsForResource` on the final post-cutover plan test (documented for the next bootstrap); external DNS lived outside Terraform; and `infra/bootstrap/` state ran locally prior to teardown.
- **Licensing boundary:** `app/` is derived from upstream `CorentinTh/it-tools` (**GNU GPLv3**, `app/LICENSE`). No root `LICENSE` is activated pending legal scope review ([LICENSES.md](LICENSES.md)).
- **Cost fit tradeoff:** ECS Fargate (~$73–$77/mo always-on `dev`) is heavier than **S3 + CloudFront (~$0–$2/mo)** for a purely static frontend. An optional `infra/modules/static_spa/` module is included for static-only workloads.

---

## Documentation Index

| Audience | Recommended Starting Path |
| --- | --- |
| **Recruiters & Engineering Managers** | This README → [Results & Lessons Learned](docs/RESULTS_AND_LESSONS_LEARNED.md) → [Agent Team & Orchestration](docs/AGENT_TEAM_AND_ORCHESTRATION.md) |
| **Technical Reviewers (Cloud / DevOps / Security)** | [Architecture](docs/ARCHITECTURE.md) → [Terraform, Docker & CI/CD](docs/TERRAFORM_AND_CICD.md) → [Security, Cost & Reliability](docs/SECURITY_COST_AND_RELIABILITY.md) → [Testing & Approval Controls](docs/TESTING_AND_APPROVAL_CONTROLS.md) → [Operations Runbook](docs/OPERATIONS_RUNBOOK.md) |
| **Potential Clients (Provision Global)** | [Provision Global Case Study](docs/PROVISION_GLOBAL_CASE_STUDY.md) *(internal reference architecture — not a paid client engagement)* → [AWS Cost Estimate](AWS_COST_ESTIMATE.md) |

Full document list under `docs/`:
- [docs/README.md](docs/README.md) — Navigation guide
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — AWS topology, request flow, networking, and component breakdown
- [docs/AGENT_TEAM_AND_ORCHESTRATION.md](docs/AGENT_TEAM_AND_ORCHESTRATION.md) — Role definitions, tool boundaries, cross-review, and ownership split
- [docs/ENGINEERING_WORKFLOW_AND_DISCOVERY.md](docs/ENGINEERING_WORKFLOW_AND_DISCOVERY.md) — Lifecycle phases, repo discovery, planning decisions, and worked example
- [docs/TERRAFORM_AND_CICD.md](docs/TERRAFORM_AND_CICD.md) — Modular Terraform, S3 native state locking, Docker hardening, and GitHub Actions OIDC
- [docs/SECURITY_COST_AND_RELIABILITY.md](docs/SECURITY_COST_AND_RELIABILITY.md) — IAM least privilege, network/TLS/container security, `us-west-1` costs, HA gaps, and roadmap
- [docs/TESTING_AND_APPROVAL_CONTROLS.md](docs/TESTING_AND_APPROVAL_CONTROLS.md) — CI vs. local vs. planned checks, live verification evidence, and human approval gates
- [docs/OPERATIONS_RUNBOOK.md](docs/OPERATIONS_RUNBOOK.md) — Health checks, CloudWatch logs, troubleshooting, rollback, and teardown commands
- [docs/RESULTS_AND_LESSONS_LEARNED.md](docs/RESULTS_AND_LESSONS_LEARNED.md) — Verified outcomes, engineering lessons, limitations, and prioritized roadmap
- [docs/PROVISION_GLOBAL_CASE_STUDY.md](docs/PROVISION_GLOBAL_CASE_STUDY.md) — Reference architecture overview framed for small-business migrations

Supporting reports preserved at root: [AWS_COST_ESTIMATE.md](AWS_COST_ESTIMATE.md) · [DEPENDENCY_CVE_REPORT.md](DEPENDENCY_CVE_REPORT.md) · [LICENSES.md](LICENSES.md) · [LICENSING_REPORT.md](LICENSING_REPORT.md) · [APACHE_2_0_LICENSING_PROPOSAL.md](APACHE_2_0_LICENSING_PROPOSAL.md)

---

## Local Offline Validation (No AWS Credentials Required)

```bash
docker build -t it-tools-frontend .
docker run --rm -p 8080:8080 --read-only --tmpfs /tmp:rw,mode=1777 it-tools-frontend
curl -fsS http://localhost:8080/health

terraform fmt -check -recursive infra/
terraform -chdir=infra init -backend=false -lockfile=readonly
terraform -chdir=infra validate

pnpm --dir app install --frozen-lockfile
pnpm --dir app lint && pnpm --dir app typecheck && pnpm --dir app test:unit:run
```