# Documentation Index

Choose the reading path that matches your goal:

### Recruiters & Engineering Managers (~5 minutes)
1. [Main README](../README.md) — Project overview, my role, human-directed workflow, verified results, and teardown rationale
2. [Results & Lessons Learned](RESULTS_AND_LESSONS_LEARNED.md) — Verified deployment/teardown outcomes, key lessons, limitations, and roadmap
3. [Agent Team & Orchestration](AGENT_TEAM_AND_ORCHESTRATION.md) — Role boundaries, separation of duties, and human vs. agent ownership

### Technical Reviewers — Cloud, DevOps & Security (~15 minutes)
1. [System Architecture](ARCHITECTURE.md) — VPC, subnets, NAT/S3 endpoint, security groups, ALB/ACM, ECR, ECS Fargate, CloudWatch/SNS/Budgets
2. [Engineering Workflow & Discovery](ENGINEERING_WORKFLOW_AND_DISCOVERY.md) — End-to-end delivery lifecycle, evidence-based discovery, and worked example
3. [Terraform, Docker & CI/CD](TERRAFORM_AND_CICD.md) — Modular IaC, S3 native state locking, container hardening, GitHub Actions OIDC
4. [Security, Cost & Reliability](SECURITY_COST_AND_RELIABILITY.md) — Least-privilege IAM, CVE posture, `us-west-1` cost breakdown, HA tradeoffs
5. [Testing & Approval Controls](TESTING_AND_APPROVAL_CONTROLS.md) — CI vs. local vs. planned checks, verification evidence, and approval gates
6. [Operations Runbook](OPERATIONS_RUNBOOK.md) — Health checks, CloudWatch logs, troubleshooting, rollback, and teardown commands

### Potential Clients (Reference Architecture Context)
1. [Provision Global Case Study](PROVISION_GLOBAL_CASE_STUDY.md) — Internal reference demonstration (not a paid client engagement) covering problem, solution, tradeoffs, and what extends for production
2. [AWS Cost Estimate](../AWS_COST_ESTIMATE.md) — Multi-scenario cost tables and S3 + CloudFront comparison

### Governance & Supporting Analysis
- [Dependency & Container CVE Report](../DEPENDENCY_CVE_REPORT.md) — Production npm and Alpine base image audit findings
- [Licenses](../LICENSES.md) · [Licensing Report](../LICENSING_REPORT.md) · [Apache-2.0 Proposal](../APACHE_2_0_LICENSING_PROPOSAL.md)
- [Sample OIDC Trust Policy](github-oidc-trust-policy.json)
