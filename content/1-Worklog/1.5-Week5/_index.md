---
title: "Week 5 Worklog"
date: 2026-11-03
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

- Get familiar with the AWS Management Console, AWS CLI, and billing/security guardrails for the internship.
- Lock down the target AWS service boundaries for Project V and map the LangGraph execution state machine.
- Establish environment variable and secret-handling conventions before building core endpoints.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                                       | Start Date | Completion Date | Reference Material                        |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------- |
| 2   | - Sign in to the AWS Management Console <br> - Verify default region (`ap-southeast-1`) and check Free Tier/billing alerts <br> - **Practice:** <br>&emsp; + Configure `aws configure` locally <br>&emsp; + Verify CLI identity and active region | 03/11/2026 | 03/11/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 3   | - Review AWS service integration constraints for Project V: <br>&emsp; + Compute (`t3.micro` EC2) <br>&emsp; + Database (`db.t4g.micro` RDS PostgreSQL 16 + `pgvector`) <br>&emsp; + Storage (EBS `gp3`, private S3 bucket) <br>&emsp; + Networking (VPC isolation rules) | 04/11/2026 | 04/11/2026      | Project V Proposal                        |
| 4   | - Map the LangGraph execution state machine: <br>&emsp; + Orchestration states <br>&emsp; + Conditional branches <br>&emsp; + Termination criteria <br>&emsp; + Agent handoff transitions                                    | 04/11/2026 | 04/11/2026      | Project V Design Notes                    |
| 5   | - Standardize secrets and environment management: <br>&emsp; + Keep local `.env` files out of Git <br>&emsp; + Draft parameter naming under SSM Parameter Store (`/project-v/prod/*`) <br> - Review encryption requirements for BYOK credentials | 04/11/2026 | 05/11/2026      | AWS Systems Manager Docs                  |
| 6   | - Audit baseline IAM roles and users <br> - Confirm the full target stack (EC2, RDS, S3, SSM, CloudWatch Logs) <br> - Summarize weekly architecture decisions in the worklog                                                | 06/11/2026 | 06/11/2026      | <https://cloudjourney.awsstudygroup.com/> |

### Week 5 Achievements:

- Clarified the split between web Console inspection (quotas, billing, logs) and CLI/IaC workflows (repeatable provisioning).
- Confirmed the core AWS service stack for Project V:
  - Amazon EC2 (`t3.micro`, Ubuntu 24.04 LTS)
  - Amazon RDS (PostgreSQL 16, `db.t4g.micro` with `pgvector`)
  - Amazon S3 (private Knowledge Vault bucket)
  - AWS Systems Manager (Parameter Store)
  - Amazon CloudWatch Logs
- Configured AWS CLI locally with default region `ap-southeast-1` and verified basic read commands against the AWS account.
- Mapped the LangGraph execution state machine to guide backend routing and agent orchestration in upcoming weeks.
- Reduced credential-leak risks early by separating local runtime `.env` files from Git commits and drafting a consistent SSM Parameter Store naming scheme.