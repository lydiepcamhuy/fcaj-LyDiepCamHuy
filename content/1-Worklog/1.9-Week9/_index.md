---
title: "Week 9 Worklog"
date: 2026-12-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

- Aggregate live telemetry metrics and link workflow traces across execution steps.
- Configure log retention and query patterns in Amazon CloudWatch Logs Insights.
- Tighten least-privilege IAM permissions on the EC2 instance profile.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                                                    | Start Date | Completion Date | Reference Material                        |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------- |
| 2   | - Integrate live telemetry rollups and end-to-end workflow trace propagation <br> - Reconcile token counts, latency, and step transitions between UI and API <br> - Revisit and resolve earlier trace-rollup edge cases                | 02/12/2026 | 02/12/2026      | Observability & Tracing Notes             |
| 3   | - **Practice:** <br>&emsp; + Query sample events in Amazon CloudWatch Logs Insights (`/project-v/prod`) <br>&emsp; + Configure a 7-day retention policy to cap log storage costs <br>&emsp; + Verify structured JSON log parsing             | 03/12/2026 | 03/12/2026      | Amazon CloudWatch Console Docs            |
| 4   | - Audit the EC2 instance profile IAM policy: <br>&emsp; + Restrict read access to required SSM parameters only <br>&emsp; + Scope CloudWatch log-shipping permissions <br>&emsp; + Limit S3 actions to the target Knowledge Vault bucket   | 05/12/2026 | 05/12/2026      | AWS IAM Best Practices                    |
| 5   | - Capture telemetry, trace, and console screenshots for technical documentation <br> - Update task statuses and notes across the team board                                                                                                 | 07/12/2026 | 07/12/2026      | Project Board & Report Assets             |

### Week 9 Achievements:

- Delivered live telemetry rollups and workflow trace integration for clearer end-to-end visibility across agent runs.
- Configured a 7-day CloudWatch Logs retention policy and validated Logs Insights queries to keep observability affordable.
- Narrowed EC2 instance profile IAM permissions toward least privilege across SSM Parameter Store, CloudWatch Logs, and S3.
- Made latency bottlenecks and routing failures much easier to diagnose without opening SSH sessions on the host.