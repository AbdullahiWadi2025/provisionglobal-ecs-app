# Provision Global — AWS ECS Fargate Deployment Platform

> **Project Status:** **Full lifecycle completed** — designed, deployed to AWS (`us-west-1`), verified live over HTTPS at `https://app.provisionglobal.org`, and **cleanly torn down** (52/52 `dev` resources and bootstrap state removed; currently offline to avoid ongoing charges). The existing root website `provisionglobal.org` was never modified and remained unaffected throughout.

An end-to-end cloud engineering project delivering a Terraform-managed **Amazon ECS Fargate** deployment of a containerized web application ([IT Tools](https://github.com/CorentinTh/it-tools), Vue 3 + Vite) using **passwordless GitHub Actions OIDC CI/CD**, **least-privilege IAM role separation**, **hardened non-root containers**, and **human-gated engineering approvals**.

The project was built under a structured, **human-directed, agent-assisted DevOps workflow**: I acted as the technical lead owning requirements, architecture decisions, security/cost trade-offs, AWS credentials, and go/no-go approvals, while delegating scoped research, implementation, testing, and independent review tasks across specialized subagents and automated verification tools.

---

## Executive Summary

Moving a web application onto AWS cleanly requires more than writing a Dockerfile and clicking through the console. Small teams routinely hit the same risks: disrupting an existing live domain, leaving static administrator keys in CI, shipping misconfigured containers that fail outside local Docker, or paying for idle cloud resources with no budget alerts.

This repository documents and implements a repeatable, auditable workflow that takes an existing web application from initial read-only discovery through hardened deployment, live HTTPS verification, and clean teardown:

- **Zero disruption to existing production DNS:** Subdomain-only TLS certificate and explicit `CNAME` override kept `provisionglobal.org` untouched.
- **No static AWS keys in CI/CD:** GitHub Actions authenticated via OIDC across four separated IAM roles pinned to immutable repository subject IDs.
- **Verified cloud lifecycle, not a tutorial:** Provisioned, debugged against real AWS runtime errors, verified live over HTTP/2 + TLS 1.3, and fully torn down back to zero billable `dev` and bootstrap resources.
- **Transparent limitations:** Explicitly documents known upstream npm/Alpine CVEs, GPLv3 licensing boundaries, local-vs-CI scanner gaps, and why **S3 + CloudFront (~$0–$2/mo)** is usually the better cost fit than **ECS Fargate (~$73–$77/mo)** for purely static frontends.

---

## Problem Statement & Objectives

**Problem:** Deliver a secure, reproducible AWS ECS Fargate deployment on a brand-new AWS account without breaking an existing root business website, storing long-lived credentials, losing track of costs, or relying on ad-hoc console changes.

**Objectives:**
1. Assess the application and dependencies from direct repository evidence before making changes.
2. Separate architecture, implementation, QA verification, and security/cost review using clear boundaries and written approval gates.
3. Build modular Terraform infrastructure and GitHub Actions OIDC pipelines with immutable container tags and automatic rollback.
4. Harden the container runtime (non-root, read-only root filesystem, dropped Linux capabilities, stdout/stderr logs, security headers).
5. Prove full lifecycle control: deploy, verify live HTTPS/health/error behavior, troubleshoot real AWS failures, and tear everything down cleanly when no longer needed.

---

## My Engineering Role & Contributions

I served as **Technical Lead and Project Owner**. Specialized agents accelerated drafting, static analysis, and parallel review, but **all technical direction, AWS account access, approval decisions, and live execution remained under my direct control**:

| Responsibility | What I Owned Directly |
| --- | --- |
| **Direction & Scope** | Defined project goals, selected the target `us-west-1` region and `256/512` dev sizing, approved phased scope boundaries (S0–S2, then S3, then dual-repo separation), and deliberately deferred unapproved licensing/production toggles. |
| **Architecture & Domain Safety** | Chose ECS Fargate as the container platform reference despite noting S3 + CloudFront is cheaper for static SPAs; mandated strict isolation of `provisionglobal.org` and separated the clean live repo from the original history and commercial starter kit. |
| **Workflow & Review Design** | Structured the specialized review roles with read-only separation of duties (`aws_cloud_architect`, `security_cost_reviewer`), required evidence-backed verification rather than claims, and resolved disagreements on IAM scoping and licensing. |
| **Live AWS & DNS Control** | Retained sole access to AWS credentials, ran local `terraform apply` for bootstrap/IAM/service-linked roles/ACM requests, reviewed every Terraform plan before approval, configured both external DNS `CNAME` records, confirmed SNS billing alerts, and verified resource deletion directly in AWS. |
| **Production Issue Oversight** | Evaluated and approved targeted fixes (refusing to widen IAM permissions for `ecr:GetAuthorizationToken` or `iam:CreateServiceLinkedRole`, preserving immutable OIDC subject claims, and approving the minimal `tmp-init` approach after reviewing Fargate constraints). |
| **Lifecycle & Cost Accountability** | Authorized the controlled full teardown (`52/52` `dev` resources + versioned S3 state bucket emptied of `41` versions/markers and removed) to bring runtime spend back to `$0`. |

---

## System Architecture

```mermaid
flowchart LR
    U["Users (Browser)"] --> DNS["External DNS (app CNAME)"]
    DNS --> ALB["Public ALB (HTTPS 443 / HTTP 301)"]
    ACM["ACM Public Cert (subdomain only)"] -. "TLS 1.3" .-> ALB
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

*(Architecture diagram reflects the deployed and verified `dev` topology prior to teardown.)*

---

## Team Organization & Workflow Lifecycle

To avoid single-pass blind generation, work was split into distinct engineering roles with explicit read-only vs. write boundaries (details in [docs/AGENT_TEAM_AND_ORCHESTRATION.md](docs/AGENT_TEAM_AND_ORCHESTRATION.md)):

| Role | Access Scope | Primary Responsibility |
| --- | --- | --- |
| **Technical Lead (Human)** | Sole AWS/DNS/Merge Authority | Objectives, trade-offs, plan reviews, credentials, live approvals |
| **Coordinator / Lead Architect** | Orchestration & synthesis | Task scoping, conflict resolution, dependency tracking, consolidated reports |
| **Business & Product Researcher** | Read-only | Requirements, commercial/client fit, open questions, scope boundaries |
| **AWS Cloud Architect** | Read-only | VPC/IAM/ECS/ALB/ECR design, ADRs, Well-Architected & HA trade-offs |
| **DevOps & Terraform Engineer** | Local write (no live deploy) | Terraform modules, bootstrap IAM, GitHub Actions OIDC, Docker/ECR config |
| **Software Developer** | Local write | Application fixes, `nginx.conf`, multi-stage Dockerfile, unit tests |
| **QA & Testing Engineer** | Local write / test execution | Test plans, lint/typecheck/unit tests, RO-FS container smoke tests, validation |
| **Security & Cost Reviewer** | Read-only (separation of duties) | IAM/OIDC/network/CVE review, `us-west-1` cost estimates, gate verdicts |

```mermaid
flowchart LR
    P1["1. Discovery &\nAssessment"] --> P2["2. Architecture &\nCost Planning"]
    P2 --> G1{"Human\nApproval"}
    G1 --> P3["3. Local Build,\nHardening & Tests"]
    P3 --> P4["4. Independent\nSecurity/Cost Review"]
    P4 --> G2{"Human Plan &\nAWS Approval"}
    G2 --> P5["5. Controlled Deploy\n& Live Verification"]
    P5 --> P6["6. Clean Teardown\n& Post-Check"]
```

**Example Real-World Workflow (Condensed):**
1. Inspected `app/` read-only → confirmed static Vue 3 + Vite SPA (GNU GPLv3), idle memory footprint (~5 MiB), and missing-asset `200 text/html` bug.
2. Designed modular Terraform (`vpc`, `ecr`, `acm`, `alb`, `ecs`, `observability`, `bootstrap`), evaluated `256/512` dev sizing, and compared ECS Fargate vs. S3 + CloudFront.
3. Hardened `Dockerfile` and `nginx.conf`, added `tmp-init` after hitting Fargate's `root:root 0755` `/tmp` volume behavior, removed unnecessary `amazon-ecr-login` in `deploy.yml`, and pinned all 4 IAM trust policies to GitHub's immutable OIDC subject prefix.
4. Verified live HTTPS (`HTTP/2 200`, TLS 1.3), `/health`, `/assets/missing.js` (`404`), `301` redirect, and root domain isolation — then executed full teardown via `terraform-destroy.yml` and emptied/removed bootstrap state.

---

## Technologies & Tools

| Layer | Technologies |
| --- | --- |
| **Application & Runtime** | Vue 3, Vite 4, TypeScript, Naive UI, `pnpm`, `node:22-alpine` (builder), digest-pinned `nginx:1.28-alpine` |
| **AWS Platform** | VPC (2 AZs), NAT Gateway, S3 Gateway Endpoint, ALB, ACM, ECR, ECS Fargate, IAM + OIDC, CloudWatch Logs/Alarms, SNS, AWS Budgets, S3 |
| **IaC & Automation** | Terraform `>= 1.10.0` (AWS Provider `6.55.0`), native S3 state locking (`use_lockfile`), GitHub Actions (SHA-pinned) |
| **Validation & Security Tools** | `terraform fmt/validate`, `tflint`, `checkov`, `hadolint`, `actionlint`, `trivy`, `gitleaks`, ESLint, `vue-tsc`, Vitest, Docker RO-FS smoke tests |

---

## Verified Results & Key Lessons

| Milestone | Verified Evidence |
| --- | --- |
| **Live Deployment** | `https://app.provisionglobal.org/` returned `HTTP/2 200` (TLS 1.3, `ssl_verify_result=0`, HSTS/CSP/XFO/nosniff), `/health` returned `{"status":"ok"}`, `/assets/missing.js` returned `404`, HTTP redirected `301` → HTTPS. |
| **Zero Root-Domain Impact** | Root `provisionglobal.org` kept its original `A` record and remained healthy (`HTTP 302`, valid TLS) throughout deployment and teardown. |
| **Automated CI/CD & Rollback** | Verified `CI`, `terraform.yml`, `build-push.yml`, `deploy.yml` (1m12s rollout with health check), and `terraform-destroy.yml` (3m10s). Deployment circuit breaker rolled back cleanly when the initial `/tmp` issue occurred. |
| **Full Clean Teardown** | `52/52` `dev` resources destroyed; AWS CLI checks confirmed `0` ALBs, `0` NAT GWs, `0` EIPs, `0` non-default VPCs, `0` ECS clusters, `0` ECR repos, `0` ACM certs, `0` log groups/alarms, `0` SNS topics, `None` budgets; S3 state bucket emptied (`41` versions/markers) and destroyed. |

**Top Engineering Lessons:**
- Local Docker `--tmpfs /tmp` behaves differently from AWS Fargate empty ephemeral volumes (`root:root 0755`), and Fargate permits only `SYS_PTRACE` in `capabilities.add`.
- GitHub immutable OIDC `sub` claims include numeric owner/repo IDs, and declaring `environment: <name>` replaces `:ref:refs/heads/...` with `:environment:<name>`.
- Removing an unnecessary workflow step (`amazon-ecr-login` in `deploy.yml`) is safer than widening IAM permissions.
- Scaling ECS to `0` stops compute billing only — NAT Gateways and ALBs continue charging 24/7 until destroyed, and AWS Budgets are **alerts, not spending caps**.

---

## Current Limitations & Future Roadmap

- **Not a production-ready template as-is:** Live `dev` used `1` Fargate task and `1` NAT Gateway with WAF, ALB access logs, VPC Flow Logs, CMK KMS, Container Insights, and autoscaling disabled to manage cost (production toggles exist in `infra/envs/prod.tfvars.example`).
- **Known dependency & image CVEs:** Upstream `it-tools` (`2024.10.22-7ca5933`) carries `160` prod npm advisories (`1` critical `crypto-js@4.1.1`) and the pinned `nginx:1.28-alpine` snapshot had `105` Alpine OS CVEs at audit time ([DEPENDENCY_CVE_REPORT.md](DEPENDENCY_CVE_REPORT.md)).
- **CI scanner gap:** `tflint`, `checkov`, `hadolint`, `actionlint`, `gitleaks`, and `trivy` ran locally during prep — wiring them directly into `.github/workflows/ci.yml` is Priority #1.
- **Licensing boundary:** `app/` is derived from upstream `CorentinTh/it-tools` (GNU GPLv3, `app/LICENSE`). No root `LICENSE` is activated pending legal scope review ([LICENSES.md](LICENSES.md)).
- **Next technical milestones:** CI security gates → dependency/base-image remediation → parallel S3 + CloudFront benchmark (`infra/examples/static-spa/`) → PR-level Terraform plan visibility + tighter `tf-apply` IAM → optional synthetic uptime monitoring.

---

## Documentation Navigation

Start with **[docs/README.md](docs/README.md)** for reading paths by audience, or jump directly to any document:

| Document | Focus |
| --- | --- |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System architecture, request flow, VPC/SG/ALB/ACM/ECR/ECS/IAM/CloudWatch design |
| [docs/AGENT_TEAM_AND_ORCHESTRATION.md](docs/AGENT_TEAM_AND_ORCHESTRATION.md) | Team structure, tool boundaries, delegation, cross-review, and real vs. local limits |
| [docs/ENGINEERING_WORKFLOW_AND_DISCOVERY.md](docs/ENGINEERING_WORKFLOW_AND_DISCOVERY.md) | End-to-end lifecycle, repo discovery, AWS planning, and worked example |
| [docs/TERRAFORM_AND_CICD.md](docs/TERRAFORM_AND_CICD.md) | Terraform modules, S3 state locking, Docker hardening, GitHub Actions OIDC pipelines |
| [docs/SECURITY_COST_AND_RELIABILITY.md](docs/SECURITY_COST_AND_RELIABILITY.md) | Least-privilege IAM, network/TLS/container security, CVE status, `us-west-1` costs, HA gaps |
| [docs/TESTING_AND_APPROVAL_CONTROLS.md](docs/TESTING_AND_APPROVAL_CONTROLS.md) | Quality/security checks, verification matrix, and human approval gates |
| [docs/OPERATIONS_RUNBOOK.md](docs/OPERATIONS_RUNBOOK.md) | Health checks, logs, real troubleshooting cases, rollback, and verified teardown |
| [docs/RESULTS_AND_LESSONS_LEARNED.md](docs/RESULTS_AND_LESSONS_LEARNED.md) | Full outcomes, lessons learned, limitations, and prioritized technical roadmap |
| [docs/PROVISION_GLOBAL_CASE_STUDY.md](docs/PROVISION_GLOBAL_CASE_STUDY.md) | Concise client-facing overview for Provision Global |

Supporting reports: [AWS_COST_ESTIMATE.md](AWS_COST_ESTIMATE.md) · [DEPENDENCY_CVE_REPORT.md](DEPENDENCY_CVE_REPORT.md) · [LICENSES.md](LICENSES.md) · [LICENSING_REPORT.md](LICENSING_REPORT.md)

---

## Quick Local Validation (Offline — No AWS Credentials Needed)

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