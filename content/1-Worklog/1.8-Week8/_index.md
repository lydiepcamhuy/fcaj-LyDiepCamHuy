---
title: "Week 8 Worklog"
date: 2026-11-24
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

- Validate ephemeral AWS infrastructure creation and teardown using Infrastructure as Code (`terraform apply` / `terraform destroy`).
- Verify private network connectivity between EC2 and Amazon RDS PostgreSQL 16 (`pgvector`).
- Confirm private object storage security settings for the Amazon S3 Knowledge Vault bucket.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                                                      | Start Date | Completion Date | Reference Material                        |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------- |
| 2   | - Review Terraform definitions for the VPC, EC2 instance profile IAM role, and private S3 Knowledge Vault bucket <br> - Verify S3 protections: AES-256 server-side encryption, Block Public Access, and `BucketOwnerEnforced`              | 24/11/2026 | 24/11/2026      | Terraform & Amazon S3 Docs                |
| 3   | - Check Amazon RDS PostgreSQL 16 configuration (`db.t4g.micro`): <br>&emsp; + Encrypted `gp3` storage <br>&emsp; + `publicly_accessible = false` <br>&emsp; + Port `5432` restricted strictly to the EC2 security group                   | 25/11/2026 | 25/11/2026      | Amazon RDS Docs                           |
| 4   | - **Practice:** <br>&emsp; + Run `terraform plan` and `terraform apply` in a test environment <br>&emsp; + Verify private API-to-RDS connectivity inside the VPC <br>&emsp; + Test sample document uploads and reads on S3                  | 27/11/2026 | 27/11/2026      | AWS CLI & Management Console              |
| 5   | - Validate end-to-end multi-agent streaming and failover scenarios against the running test stack <br> - Check container logs and startup health checks                                                                                  | 28/11/2026 | 28/11/2026      | Project V Integration Notes               |
| 6   | - Run `terraform destroy` after validation to bring idle spend back near `$0.00` <br> - Record approximate spin-up and tear-down timing (~5–8 minutes) for cost-control documentation                                                     | 29/11/2026 | 29/11/2026      | Cost Control Log                          |

### Week 8 Achievements:

- Validated the reusable Terraform blueprint for spinning up and tearing down the entire Project V AWS stack in ~5–8 minutes.
- Confirmed private VPC isolation between the EC2 application host and RDS PostgreSQL 16 (`pgvector`), keeping database port `5432` closed to the public internet.
- Verified that the S3 Knowledge Vault bucket enforces AES-256 encryption, `BucketOwnerEnforced` ownership, and full public-access blocking.
- Completed integration tests for multi-agent streaming, database connectivity, and S3 object storage while