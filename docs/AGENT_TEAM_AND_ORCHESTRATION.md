# Agent Team Structure & Orchestration

This document explains how engineering work was divided across specialized roles, what tools each role was actually permitted to use, how outputs were reviewed, and where human authority and environment boundaries applied.

---

## 1. Design Principle: Separation of Duties, Not One Unchecked Prompt

Instead of asking a single general-purpose session to design, write, test, and approve its own cloud infrastructure, the project used a structured **technical lead + coordinator + 6 specialized roles** model:

- **Human Technical Lead (sole owner of risk and credentials):** Sets objectives, approves scope and budgets, holds AWS/DNS credentials, reviews every plan touching live infrastructure, and makes final go/no-go calls.
- **Coordinator / Lead Architect:** Breaks approved objectives into concrete, non-overlapping tasks; tracks dependencies; runs cross-review rounds; resolves conflicting recommendations; and consolidates verified findings with explicit blockers and open decisions.
- **Specialized roles:** Divided into **read-only advisory/review roles** (preventing a builder from rubber-stamping its own work) and **local-write implementation/testing roles** (restricted to local code and validation — never live AWS deployments).

---

## 2. Actual Role Inventory & Tool Boundaries

| Role | Access Type | Actual Tool Scope | Core Responsibilities | Hard Limits |
| --- | --- | --- | --- | --- |
| **Business & Product Researcher** | Read-only | File reading, web research, messaging | Clarifies business objectives, user/client fit, acceptance criteria, out-of-scope boundaries, and open questions before coding | Cannot edit files or run shell commands |
| **AWS Cloud Architect** | Read-only | File reading, web research, messaging | Evaluates VPC/subnet topology, NAT vs. endpoints, ALB/TLS, ECS Fargate sizing, IAM/OIDC boundaries, rollback options, and ADRs | Cannot edit Terraform or deploy AWS resources |
| **DevOps & Terraform Engineer** | Local write | File read/edit, shell commands, web research | Writes modular Terraform, bootstrap IAM, GitHub Actions OIDC workflows, and ECR/CloudWatch configuration; runs local validation | No live AWS apply/destroy or pushes without approval |
| **Software Developer** | Local write | File read/edit, shell commands, web research | Inspects app code, configures `nginx.conf` and multi-stage `Dockerfile`, applies approved bug fixes, and maintains unit tests | No infrastructure or production deployment authority |
| **QA & Testing Engineer** | Local write | File read/edit, shell commands | Maps requirements to concrete checks; executes lint, typecheck, unit tests, container RO-FS smoke tests, and contract tests | Cannot waive failures or claim unrun checks passed |
| **Security & Cost Reviewer** | Read-only | File reading, web research, messaging | Independently audits IAM, OIDC trust, network exposure, container hardening, CVEs, secrets, supply-chain hygiene, and `us-west-1` cost drivers; issues gate verdicts (`PASS`, `PASS WITH CONDITIONS`, `BLOCK`) | Strictly read-only — cannot modify code it reviews |

---

## 3. Orchestration & Task Delegation Flow

```mermaid
flowchart TB
    LEAD["Human Technical Lead\n(Goals, Budgets, AWS Access, Final Approvals)"]
    COORD["Coordinator / Lead Architect\n(Task Scoping, Dependencies, Synthesis)"]

    LEAD -->|"Approved phase & constraints"| COORD

    subgraph R1["Round 1 — Independent Execution"]
        direction LR
        BIZ["Business &\nProduct"]
        ARCH["AWS Cloud\nArchitect"]
        DEV["Software\nDeveloper"]
        OPS["DevOps &\nTerraform"]
        QA["QA &\nTesting"]
        SEC["Security &\nCost Reviewer"]
    end

    COORD --> R1
    R1 --> R2["Round 2 — Cross-Review & Conflict Resolution\n(e.g., Security/Cost audits Architect & DevOps;\nQA verifies Developer & DevOps claims)"]
    R2 --> REPORT["Consolidated Report\n(Verified Evidence, Open Risks, Exact Plan)"]
    REPORT --> LEAD
    LEAD -->|"Approve / Revise / Reject"| COORD
```

### How Delegation Worked in Practice
1. **Concrete task briefs:** Every delegated task specified the target directory, read-only vs. write boundary, required evidence (exact file paths, line numbers, command outputs), and explicit prohibitions (no AWS deploys, no secret printing, no blind dependency bumps).
2. **Parallel independent execution where appropriate:** Discovery and review phases ran in separate isolated contexts concurrently so, for example, the Business Researcher and AWS Cloud Architect evaluated the repository independently without anchoring on each other's conclusions.
3. **Cross-review round (Round 2):** After Round 1 reports returned, findings that disagreed were explicitly surfaced and reconciled — for example:
   - *Architecture vs. Cost:* Flagging that ECS Fargate (~$73–$77/mo always-on `dev`) is heavier than S3 + CloudFront (~$0–$2/mo) for a purely static SPA, then presenting both options clearly for the Technical Lead's decision.
   - *Local test vs. Cloud runtime:* Distinguishing passing local Docker `--tmpfs` tests from real Fargate ephemeral volume permissions once live CloudWatch logs showed exit code `1`.
   - *Security vs. Speed:* Rejecting shortcuts like widening IAM permissions (`ecr:GetAuthorizationToken`, `iam:CreateServiceLinkedRole`) in favor of minimal workflow/CLI fixes.
4. **Evidence-based handoff:** Claims had to be backed by actual tool output (`terraform validate`, `vitest`, `gitleaks`, `checkov`, `dig`, `curl`, GitHub Actions run logs, or AWS CLI readbacks from the lead's terminal). Unrun checks were explicitly labeled unverified.

---

## 4. Real Execution vs. Environment Limitations (Honest Scope)

Clear boundaries matter when describing agent-assisted workflows:

- **What genuinely executed in parallel:** Read-only discovery, independent role reviews, and cross-review rounds ran in separate subagent contexts with distinct tool lists (read-only roles genuinely lacked file-write and command-execution tools).
- **What could NOT run inside the remote sandbox:**
  - The development VM had **no AWS CLI and no AWS credentials**. Every live AWS verification, `infra/bootstrap/` apply, one-time service-linked role creation, ACM targeted request, ECR image cleanup, S3 versioned-bucket emptying, and post-destroy AWS audit ran directly from the **Technical Lead's authenticated terminal**.
  - External DNS changes (`CNAME` records) and SNS email subscription confirmation were manual human actions outside the repository.
  - Repository visibility changes, pull-request approvals on major scope boundaries, and license activation decisions remained strictly human-owned.
- **What the workflow is NOT:** It is not an unattended system that discovers arbitrary apps, touches live AWS accounts, spends money, or merges risky changes on its own. Every phase crossing from local work to GitHub writes, AWS spend, or teardown required explicit Technical Lead direction.

---

## 5. Human vs. Agent Ownership Summary

| Category | Examples From This Project |
| --- | --- |
| **Work performed by AI agents** | Read-only repository discovery, Terraform/Dockerfile/`nginx.conf`/workflow drafting, local static checks and container smoke tests, parallel Round 1/Round 2 reviews, error-log diagnosis, and documentation drafting |
| **Work reviewed or approved by me** | Phased scope (S0–S2, S3, repo split), Terraform diffs and plans, CVE and licensing reports, minimal runtime fixes (`tmp-init`, `deploy.yml` ECR login removal), and documentation accuracy |
| **Decisions & responsibilities retained by me** | Target region (`us-west-1`), `256/512` `dev` sizing, ECS Fargate vs. S3 + CloudFront selection, holding root `LICENSE` inactive pending legal review, and accepting `dev` limitations |
| **Actions requiring my AWS credentials / direct approval** | Local `infra/bootstrap/` applies, OIDC trust-policy updates, one-time ELB/ECS service-linked role creation, targeted ACM request, external DNS `CNAME` edits, SNS email confirmation, ECR image deletion, `terraform-destroy.yml` authorization, direct AWS CLI verification, and bootstrap state emptying/teardown |
