# Reference Case Study: Containerized Web Application on AWS ECS Fargate

**Organization:** Provision Global *(internal reference architecture & engineering demonstration — **not** a paid client engagement)*  
**Demonstration Endpoint:** `https://app.provisionglobal.org` *(deployed, verified over HTTPS, and intentionally torn down to prevent ongoing AWS charges — **not currently running**)*  
**Environment:** AWS (`us-west-1`) · **IaC:** Terraform · **CI/CD:** GitHub Actions (OIDC)

---

## Executive Summary

This project demonstrates how an existing web application (`it-tools`, a browser-based suite of developer utilities) can be deployed onto a fresh AWS account using **Amazon ECS Fargate**, **Terraform**, and **passwordless GitHub Actions CI/CD** — **without interrupting an existing root business website (`provisionglobal.org`)** — and then cleanly torn down once validation is complete.

It is published as a transparent engineering reference showing both what was implemented and what would change before using the pattern for a client production workload.

---

## The Problem

Small businesses and growing engineering teams often run into the same hurdles when moving an application to AWS:

1. **Risk of breaking an existing website or domain** during cloud cutover.
2. **Manual, error-prone console setups** that no one can reproduce or audit six months later.
3. **Weak CI/CD security practices** — such as storing long-lived AWS administrator keys in GitHub secrets or pushing mutable `:latest` container tags.
4. **Unexpected cloud bills** caused by running always-on networking and compute without cost estimates, budget alerts, or teardown discipline.
5. **"Works on my laptop" failures** when hardened containers meet real cloud runtime behavior.

---

## The Solution

This project implemented a repeatable, Infrastructure-as-Code `dev` deployment isolated on a dedicated subdomain (`app.provisionglobal.org`):

- **Zero-disruption subdomain architecture:** Scoped the HTTPS certificate and DNS `CNAME` record strictly to `app.provisionglobal.org`, leaving the root business site (`provisionglobal.org`) and existing wildcard DNS untouched.
- **Repeatable Terraform modules:** Organized VPC networking, ECR container registry, ACM TLS, Application Load Balancer, ECS Fargate compute, and CloudWatch/SNS observability into modular Terraform code with encrypted remote S3 state and native locking.
- **Passwordless, least-privilege CI/CD:** Connected GitHub Actions to AWS via OpenID Connect (OIDC) using separated IAM roles (`tf-plan`, `tf-apply`, `ecr-push`, `ecs-deploy`, plus optional `tf-destroy`) pinned to immutable repository IDs — zero static AWS keys stored in GitHub.
- **Hardened container runtime:** Multi-stage Docker build on digest-pinned `nginx:1.28-alpine`, non-root user (`101:101`), read-only root filesystem, dropped Linux capabilities on the application container, strict HTTP security headers (HSTS, CSP, `X-Frame-Options`, `nosniff`), and proper `404` responses for missing assets.
- **Operational visibility & budget guardrails:** Five CloudWatch alarms (unhealthy targets, ALB 5xx, target 5xx, CPU >80%, memory >80%) wired to SNS email alerts, plus a `$90/month` AWS Budget alert (**alert-only, not a spending cap**).

---

## Architecture Overview (Deployed Topology Prior to Teardown)

```text
Browser ──HTTPS 443──► External DNS (app CNAME only; root A untouched)
                            │
                            ▼
                 Application Load Balancer (TLS 1.3, HTTP -> HTTPS 301)
                            │  port 8080 (ALB SG -> ECS SG only)
                            ▼
                 ECS Fargate Task (Private Subnets, 256 CPU / 512 MiB)
                   ├─ tmp-init (1s ephemeral setup, exits)
                   └─ nginx (non-root 101:101, read-only rootfs, cap-drop ALL)
                            │
                            ▼
                 CloudWatch Logs (7d) + 5 Alarms + $90 Budget ──► SNS Email
```

CI/CD ran through GitHub Actions → OIDC → Amazon ECR (immutable Git SHA image tags) → ECS Fargate rolling update with automatic deployment circuit breaker rollback.

---

## Implementation Highlights (Real Engineering Issues Solved)

During deployment to a brand-new AWS account, the engineering workflow caught and resolved several real-world issues rather than bypassing controls:

- **Immutable OIDC identity enforcement:** Discovered the GitHub repository emits immutable numeric subject claims (`use_immutable_subject: true`) and updated all four AWS IAM trust policies in place to preserve that stronger protection.
- **Eliminated unnecessary IAM permissions:** When the ECS deploy workflow requested `ecr:GetAuthorizationToken`, root-cause analysis showed the step wasn't needed — removing `amazon-ecr-login` fixed deployment while keeping IAM strictly least-privilege.
- **Resolved Fargate read-only filesystem behavior:** Local Docker `--read-only` tests passed, but real Fargate tasks exited because empty ephemeral volumes are created as `root:root` (`0755`) and Fargate disallows adding `CHOWN`. Solved with a 1-second `tmp-init` container reusing the pinned image, keeping the running web container locked down.
- **Clean separation of infrastructure vs. app deployments:** Configured Terraform `ignore_changes` on task definition and desired count so routine infrastructure runs would not revert application releases.
- **Disciplined teardown:** After verification, emptied ECR images and ran `terraform-destroy.yml` (`52/52` resources removed), then emptied the versioned remote state bucket and ran local bootstrap teardown to prevent idle charges.

---

## Verified Results (Prior to & Including Teardown)

All checks below were executed directly during verification (no synthetic or projected metrics):

- **Application verified over HTTPS:** `https://app.provisionglobal.org/` returned `HTTP/2 200` with a valid AWS ACM TLS certificate and full security headers.
- **Health endpoint verified:** `https://app.provisionglobal.org/health` returned `HTTP/2 200` with `{"status":"ok"}`.
- **Static asset handling fixed:** Missing files under `/assets/*` returned `HTTP 404` instead of fallback HTML.
- **HTTP redirected to HTTPS:** `http://app.provisionglobal.org/` returned `301` to `https://app.provisionglobal.org:443/`.
- **Existing business website protected:** `provisionglobal.org` kept its original DNS `A` record and remained reachable (`HTTP 302`, valid TLS) before, during, and after teardown.
- **Automated deploy proven:** `Deploy to ECS` rolled out the updated task definition, waited for ECS service stability, and passed its health check in `1m12s`.
- **Monitoring confirmed:** SNS email subscription was confirmed for CloudWatch alarm and AWS Budget notifications.
- **Clean teardown verified:** `52/52` `dev` resources destroyed (`3m10s`); direct AWS CLI checks confirmed zero remaining project ALBs, NAT Gateways, Elastic IPs, non-default VPCs, ECS clusters, ECR repositories, ACM certificates, log groups/alarms, SNS topics, or budgets.

---

## How This Pattern Translates to Small-Business Migrations

| Common Business Concern | How This Approach Addresses It |
| --- | --- |
| *"Don't break my current website."* | Subdomain isolation (`app.<domain>`) + scoped TLS certificate + verified root DNS checks. |
| *"Avoid vendor lock-in or mystery console clicks."* | Cloud footprint defined in modular Terraform code the organization owns. |
| *"Don't leave admin passwords sitting around."* | Short-lived OIDC federation + role-scoped CI identities. |
| *"Tell me if it goes down or gets expensive."* | Automated CloudWatch health/error/resource alarms + budget threshold emails + clean teardown procedure. |
| *"Match the architecture to my budget."* | Container hosting (ECS Fargate) is compared against simpler static hosting (S3 + CloudFront) before recommending spend. |

### Honest Cost & Fit Reflection
When running 24/7 in `us-west-1`, this `dev` ECS Fargate topology costs roughly **`~$73–$77/month`** (driven primarily by the NAT Gateway and Application Load Balancer). For a **purely static web app** with no server-side API, **S3 + CloudFront (`~$0–$2/month` at low traffic)** is usually the smarter recommendation — and this repository includes an optional `infra/modules/static_spa/` module for that case. ECS Fargate is better suited when a client needs dynamic backend APIs, private VPC connectivity, custom server runtimes, or container portability.

---

## Scope Boundaries & What Extends for a Client Production Environment

This demonstration was intentionally scoped as a **cost-conscious `dev` environment** (`1` task, `1` NAT Gateway, WAF/Flow Logs/ALB access logs/CMK KMS/Container Insights/autoscaling off). It is **not** a production-ready client delivery as-is. Adapting it for a real client engagement would require:

- Enabling the pre-built multi-AZ production toggles in `infra/envs/prod.tfvars.example` (`nat_gateway_count = 2`, `desired_count >= 2`, autoscaling, WAF, ALB access logs, deletion protection, VPC Flow Logs, CMK KMS, Container Insights)
- Wiring automated security/IaC scanners into `.github/workflows/ci.yml`
- Remediating upstream npm and Alpine base-image CVEs (or replacing the GPLv3 demo app)
- Completing licensing review before redistributing code or assets
- Executing client-specific load testing, Route 53/DNS automation, and backup/uptime monitoring
