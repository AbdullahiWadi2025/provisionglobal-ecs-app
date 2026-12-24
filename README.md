# Provision Global — AWS ECS Fargate Deployment

> **Status:** Completed `dev` deployment — verified live over HTTPS at `https://app.provisionglobal.org`, then **intentionally torn down** to avoid ongoing AWS costs. It is **not currently running** and is **not a production-ready template as-is**. The existing `provisionglobal.org` website was never touched.

I took an existing web app ([IT Tools](https://github.com/CorentinTh/it-tools)), packaged it into a locked-down container, and deployed it to AWS using Terraform and GitHub Actions. Once I verified the live site, deployments, and alerts, I tore everything down so I wouldn't keep paying for an idle environment.

I led the architecture, security and cost tradeoffs, AWS access, approvals, troubleshooting decisions, testing, and teardown. I also used a small set of specialized AI agents to help with research, drafting code and configs, running local checks, reviewing changes, and writing documentation — always under explicit review and approval gates.

## At a Glance

| | |
| --- | --- |
| **My Role** | Technical lead — architecture, decisions, AWS/DNS access, approvals, testing, and teardown |
| **Status** | Deployed to AWS (`us-west-1`), verified over HTTPS, then destroyed (checked `dev` resources removed; confirm final charges in AWS Cost Explorer) |
| **Main Tools** | AWS (ECS Fargate, ALB, ACM, ECR, VPC, CloudWatch, SNS, Budgets), Terraform, Docker, GitHub Actions, Vue 3 / Vite |
| **Key Approach** | Everything built as code, no long-lived AWS keys in GitHub, separate permissions per job, locked-down container, automatic rollback on failed deploys |
| **Deep Dives** | [Architecture](docs/ARCHITECTURE.md) · [Terraform & CI/CD](docs/TERRAFORM_AND_CICD.md) · [Security, Cost & Reliability](docs/SECURITY_COST_AND_RELIABILITY.md) · [Testing & Approvals](docs/TESTING_AND_APPROVAL_CONTROLS.md) · [Runbook](docs/OPERATIONS_RUNBOOK.md) · [Results & Lessons](docs/RESULTS_AND_LESSONS_LEARNED.md) |

## What I Accomplished

- **Working HTTPS deployment (before teardown):** Verified `https://app.provisionglobal.org` returned `HTTP 200`, valid HTTPS, HTTP-to-HTTPS redirect (`301`), `404` on missing asset files, security headers, and a `1m12s` automated deployment with a passing `/health` check.
- **Zero impact on the main website:** Certificates and DNS changes applied only to `app.provisionglobal.org`. The root site `provisionglobal.org` kept its original DNS record and stayed up throughout.
- **Solved real AWS issues cleanly instead of taking shortcuts:**
  - *GitHub login mismatch:* Tied AWS trust rules to this repository's exact GitHub ID so logins couldn't drift if a repo were renamed.
  - *Over-permission request in deploy job:* Removed an unnecessary ECR login step instead of granting extra AWS permissions.
  - *Startup folder error on Fargate:* Added a 1-second setup step for the temporary `/tmp` folder instead of loosening container permissions.
- **Full, clean teardown:** Deleted **`52 of 52`** `dev` resources (`3m10s`, no errors) after emptying ECR images, confirmed empty AWS checks across `us-west-1`, and cleared all **`41`** saved versions from the Terraform state bucket — avoiding roughly `$73–$77/mo` in always-on `dev` costs.

---

## How the System Works

The app runs inside a private AWS network with no direct internet exposure. Visitors hit an HTTPS load balancer, which checks the app's health and forwards traffic to the container. Builds, infrastructure updates, monitoring, and billing alerts are all managed in code.

- **App & Container:** A Vue 3 + Vite frontend (`app/`, GPLv3) built in two Docker stages so only the static files ship in the final image. It runs without root privileges on a read-only filesystem with basic security headers and stdout/stderr logging.
- **Network & HTTPS:** A private AWS network spanning two zones in `us-west-1`, a load balancer that redirects HTTP to HTTPS, and an AWS-managed certificate scoped only to `app.provisionglobal.org`.
- **Hosting & Registry:** Container images are stored in Amazon ECR (with fixed commit-SHA tags so old versions aren't overwritten) and run on AWS ECS Fargate. Failed rollouts automatically roll back.
- **Monitoring & Billing Alerts:** Seven days of logs in CloudWatch, five health/error/usage alarms sent to email via SNS, and a `$90/mo` AWS Budget email alert (**alert only — not a hard spending cap**).
- **Automated Delivery:** Five GitHub Actions workflows handle checks, image builds, deploys, Terraform plans, and teardown. GitHub signs into AWS with short-lived tokens instead of stored access keys, using separate roles for planning, applying, pushing images, deploying, and destroying.

```mermaid
flowchart LR
    U["Users"] --> DNS["DNS (app subdomain)"]
    DNS --> ALB["Load Balancer (HTTPS)"]
    ACM["TLS Certificate"] -.-> ALB
    ALB --> ECS["App Container (Private Network)"]
    ECS --> CW["Logs & Alarms"]
    CW --> SNS["Email Alerts"]
    BUD["Budget Alert ($90/mo)"] --> SNS
    ECR["Image Registry"] --> ECS
    GHA["GitHub Actions"] --> ECR
    GHA --> ECS
    GHA --> S3S["Terraform State (S3)"]
```

*(Shows the `dev` setup that was deployed and verified before teardown. Exact subnet, IAM, TLS, and Docker settings are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [docs/TERRAFORM_AND_CICD.md](docs/TERRAFORM_AND_CICD.md).)*

---

## How I Used AI Agents

I kept direct ownership of every decision, credential, and live AWS action. Agents worked inside defined boundaries — some could only read and review, others could edit local files and run tests, and none had AWS credentials.

| Role | What It Did |
| --- | --- |
| **Technical Lead (Me)** | Set goals, made architecture and cost calls, held AWS and DNS access, reviewed plans, and approved deploys and teardown |
| **Coordinator** | Broke work into steps, tracked dependencies, and gathered findings across reviews |
| **Research** | Mapped app requirements, scope boundaries, and licensing questions (read-only) |
| **Cloud Architecture** | Reviewed AWS network, hosting, and reliability tradeoffs (read-only) |
| **Terraform & DevOps** | Drafted Terraform modules, AWS roles, Docker setup, and GitHub workflows (local files only) |
| **App Development** | Made small app, Nginx, Dockerfile, and test updates (local files only) |
| **QA & Testing** | Ran lint, type checks, unit tests, and container smoke tests |
| **Security & Cost Review** | Checked permissions, network exposure, known vulnerabilities, and monthly costs (read-only) |

| Layer | Examples |
| --- | --- |
| **Done by agents** | Inspecting code, drafting Terraform/workflow edits, running local tests and scans, giving review feedback, helping diagnose logs, drafting docs |
| **Reviewed or approved by me** | Project phases, Terraform diffs and plans, vulnerability and license reports, runtime fixes, repo cleanup, final wording |
| **Decisions I kept** | Picking `us-west-1`, `dev` sizing, using ECS Fargate for this reference build, holding the root license inactive, and accepting `dev` tradeoffs |
| **Required my AWS access / approval** | Bootstrap setup, trust-policy updates, one-time AWS service roles, certificate request, DNS edits, email alert confirmation, deleting images, teardown, and AWS verification |

Full breakdown: [docs/AGENT_TEAM_AND_ORCHESTRATION.md](docs/AGENT_TEAM_AND_ORCHESTRATION.md).

---

## Teardown & Verification

After the live site and automated deploy passed, I tore the `dev` setup down as a planned final step to avoid paying ~$73–$77/mo for an idle environment.

- **Destroyed `52 of 52`** targeted `dev` resources (`3m10s`, no errors) through the teardown workflow after clearing container images.
- **Confirmed empty in AWS (`us-west-1`):** Direct AWS CLI checks returned nothing for project load balancers, NAT gateways, public IPs, custom VPCs, ECS clusters, ECR repos, certificates, log groups, alarms, SNS topics, or budgets.
- **Cleared saved state:** Removed all **`41`** object versions and delete markers from the S3 Terraform state bucket (`Bucket is completely empty`), then ran local bootstrap cleanup. *(The final empty post-bootstrap S3/OIDC/IAM CLI output was not saved in my notes.)*
- **Main site untouched:** `provisionglobal.org` kept its original DNS record and returned `HTTP 302` with valid HTTPS before, during, and after teardown.

---

## Testing & Security Checks

I split what is automated today from what I ran locally and what is still planned:

| Status | What Was Checked |
| --- | --- |
| **Automated in GitHub Actions** | App lint (`ESLint`), type check (`vue-tsc`), unit tests (`Vitest`), production build, Terraform formatting and validation, `terraform plan` on `main`, and ECR push scanning (advisory) |
| **Run locally or manually** | Terraform/Docker/workflow checks (`tflint`, `checkov`, `hadolint`, `actionlint`), vulnerability and secret scans (`trivy`, `gitleaks`, `pnpm audit`), read-only/non-root container smoke tests, security header checks, and live DNS/`curl`/AWS CLI checks |
| **Planned next** | Moving the local security/config scanners into GitHub Actions as required PR checks, PR-level Terraform plans, updating vulnerable dependencies, browser end-to-end tests, load tests, and uptime monitoring |

Details and evidence: [docs/TESTING_AND_APPROVAL_CONTROLS.md](docs/TESTING_AND_APPROVAL_CONTROLS.md).

---

## Known Limitations & Tradeoffs

This was built as a low-cost `dev` deployment to prove the workflow end-to-end, so there are clear tradeoffs I haven't hidden or fixed yet:

- **Single copy in `dev`:** One container task and one NAT gateway kept costs down, meaning a zone outage would interrupt the site.
- **Extra production protections left off:** WAF, access logs, deletion protection, VPC flow logs, custom encryption keys, Container Insights, and autoscaling are written into the Terraform code but were turned off in `dev`.
- **Known dependency & image advisories:** At audit time, the upstream app snapshot had `160` production npm advisories (`1` critical) and the base Nginx image had `105` OS advisories ([DEPENDENCY_CVE_REPORT.md](DEPENDENCY_CVE_REPORT.md)). I wouldn't use this for sensitive client data without upgrading those first.
- **Local-only security scanners:** Tools like `trivy`, `checkov`, and `gitleaks` ran on my side during engineering, not yet automatically on every PR.
- **Small IAM gap & manual steps:** On the final plan test after moving repos, the read-only plan role was missing one budget-tag permission (noted for the next bootstrap). External DNS lived outside Terraform, and bootstrap state stayed local.
- **Licensing note:** The `app/` code comes from upstream `CorentinTh/it-tools` (GPLv3), so I haven't activated a root repository license yet ([LICENSES.md](LICENSES.md)).
- **Cost fit:** For a static site alone, S3 + CloudFront (`~$0–$2/mo`) is much cheaper than ECS Fargate (`~$73–$77/mo` always-on `dev`). I included an optional static-hosting module for simpler sites.

---

## Documentation Index

| If You Are... | Start Here |
| --- | --- |
| **A recruiter or hiring manager** | This README → [Results & Lessons Learned](docs/RESULTS_AND_LESSONS_LEARNED.md) → [Agent Team & Orchestration](docs/AGENT_TEAM_AND_ORCHESTRATION.md) |
| **A cloud, DevOps, or security reviewer** | [Architecture](docs/ARCHITECTURE.md) → [Terraform, Docker & CI/CD](docs/TERRAFORM_AND_CICD.md) → [Security, Cost & Reliability](docs/SECURITY_COST_AND_RELIABILITY.md) → [Testing & Approvals](docs/TESTING_AND_APPROVAL_CONTROLS.md) → [Operations Runbook](docs/OPERATIONS_RUNBOOK.md) |
| **A potential client** | [Provision Global Case Study](docs/PROVISION_GLOBAL_CASE_STUDY.md) *(internal reference build — not a paid client project)* → [AWS Cost Estimate](AWS_COST_ESTIMATE.md) |

All docs under `docs/`:
- [docs/README.md](docs/README.md) — Reading guide
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — AWS setup, request flow, and networking details
- [docs/AGENT_TEAM_AND_ORCHESTRATION.md](docs/AGENT_TEAM_AND_ORCHESTRATION.md) — Roles, boundaries, review flow, and ownership
- [docs/ENGINEERING_WORKFLOW_AND_DISCOVERY.md](docs/ENGINEERING_WORKFLOW_AND_DISCOVERY.md) — Discovery steps, phases, and decisions
- [docs/TERRAFORM_AND_CICD.md](docs/TERRAFORM_AND_CICD.md) — Terraform modules, state, Docker setup, and GitHub Actions
- [docs/SECURITY_COST_AND_RELIABILITY.md](docs/SECURITY_COST_AND_RELIABILITY.md) — Permissions, security design, monthly costs, and roadmap
- [docs/TESTING_AND_APPROVAL_CONTROLS.md](docs/TESTING_AND_APPROVAL_CONTROLS.md) — Checks, live verification evidence, and approval gates
- [docs/OPERATIONS_RUNBOOK.md](docs/OPERATIONS_RUNBOOK.md) — Health checks, logs, troubleshooting, rollback, and teardown
- [docs/RESULTS_AND_LESSONS_LEARNED.md](docs/RESULTS_AND_LESSONS_LEARNED.md) — Outcomes, lessons, limitations, and next steps
- [docs/PROVISION_GLOBAL_CASE_STUDY.md](docs/PROVISION_GLOBAL_CASE_STUDY.md) — Reference overview for small-business migrations

Supporting reports: [AWS_COST_ESTIMATE.md](AWS_COST_ESTIMATE.md) · [DEPENDENCY_CVE_REPORT.md](DEPENDENCY_CVE_REPORT.md) · [LICENSES.md](LICENSES.md) · [LICENSING_REPORT.md](LICENSING_REPORT.md) · [APACHE_2_0_LICENSING_PROPOSAL.md](APACHE_2_0_LICENSING_PROPOSAL.md)

---

## Try It Locally (No AWS Account Needed)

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