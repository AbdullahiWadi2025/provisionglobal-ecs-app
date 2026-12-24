# Documentation Index

Choose the reading path that matches what you want to evaluate:

### Quick Overview (Business, Recruiting, or Client Evaluation — ~5 minutes)
1. [Main README](../README.md) — Executive summary, problem statement, my role, and verified outcomes
2. [Provision Global Case Study](PROVISION_GLOBAL_CASE_STUDY.md) — Client-facing overview of problem, solution, verified lifecycle, and cost fit
3. [Results & Lessons Learned](RESULTS_AND_LESSONS_LEARNED.md) — What actually ran, what broke, what was learned, limitations, and next steps

### Engineering Management & Delivery Process (~10 minutes)
1. [Agent Team & Orchestration](AGENT_TEAM_AND_ORCHESTRATION.md) — Role boundaries, separation of duties, delegation, and cross-review mechanics
2. [Engineering Workflow & Discovery](ENGINEERING_WORKFLOW_AND_DISCOVERY.md) — End-to-end delivery lifecycle, evidence-based discovery, and worked example
3. [Testing & Approval Controls](TESTING_AND_APPROVAL_CONTROLS.md) — Validation matrix and explicit human approval gates

### Deep Technical Review (Cloud, DevOps & Security Engineers — ~15 minutes)
1. [System Architecture](ARCHITECTURE.md) — VPC, security groups, ALB/ACM, ECR, ECS Fargate, IAM, CloudWatch/SNS/Budgets
2. [Terraform, Docker & CI/CD](TERRAFORM_AND_CICD.md) — Modular IaC, S3 native state locking, container hardening, GitHub Actions OIDC
3. [Security, Cost & Reliability](SECURITY_COST_AND_RELIABILITY.md) — Least-privilege IAM, CVE posture, `us-west-1` cost breakdown, HA trade-offs
4. [Operations Runbook](OPERATIONS_RUNBOOK.md) — Health checks, CloudWatch logs, real troubleshooting cases, rollback, and verified teardown

### Governance & Supporting Analysis
- [AWS Cost Estimate](../AWS_COST_ESTIMATE.md) — Detailed multi-scenario cost tables and S3 + CloudFront comparison
- [Dependency & Container CVE Report](../DEPENDENCY_CVE_REPORT.md) — Production npm and Alpine base image audit findings
- [Licenses](../LICENSES.md) · [Licensing Report](../LICENSING_REPORT.md) · [Apache-2.0 Proposal](../APACHE_2_0_LICENSING_PROPOSAL.md)
- [Sample OIDC Trust Policy](github-oidc-trust-policy.json)
