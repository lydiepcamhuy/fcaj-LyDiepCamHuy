---
title: "Week 11 Worklog"
date: 2026-12-15
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

- Align shared Project V documentation (`2-Proposal`, `5-Workshop`), architecture diagrams, and budget estimates.
- Validate zero-SSH deployment workflows using GitHub Actions OIDC and AWS Systems Manager Run Command.
- Prepare a structured walkthrough demo script covering authentication, BYOK setup, query execution, and telemetry inspection.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                                                     | Start Date | Completion Date | Reference Material                        |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------- |
| 2   | - Cross-check `project-v-shared-pack` content <br> - Verify consistency across architecture notes, AWS service lists, and budget estimates (`project-v-budget`)                                                                             | 15/12/2026 | 15/12/2026      | `2-Proposal`, `5-Workshop`                |
| 3   | - Verify GitHub Actions OIDC federation in the AWS Console and workflow files <br> - Confirm no static AWS access keys are stored in repository secrets                                                                                 | 17/12/2026 | 17/12/2026      | GitHub Actions OIDC Docs                  |
| 4   | - **Practice:** <br>&emsp; + Review container rollout steps via SSM Run Command <br>&emsp; + Check IMDSv2 enforcement and EC2 host readiness <br>&emsp; + Confirm Caddy TLS/reverse-proxy assumptions                                      | 18/12/2026 | 18/12/2026      | AWS Systems Manager Docs                  |
| 5   | - Prepare the walkthrough demo script: <br>&emsp; + Sign-in and BYOK API key submission <br>&emsp; + Multi-agent streaming and failover check <br>&emsp; + Telemetry and log review                                                        | 19/12/2026 | 19/12/2026      | Demo Checklist                            |
| 6   | - Update the architecture diagram asset (`project-v-architecture.png`) <br> - Verify attached reference files and image links across the report                                                                                               | 21/12/2026 | 21/12/2026      | `static/fcaj-LyDiepCamHuy/images/`                          |

### Week 11 Achievements:

- Aligned shared proposal/workshop documentation, AWS service specifications, and budget tables into a single consistent narrative.
- Verified keyless GitHub Actions OIDC deployments and SSM Run Command container updates so no long-lived AWS credentials sit in CI/CD secrets.
- Prepared a clear walkthrough demo checklist covering login, BYOK configuration, query execution, and telemetry checks.
- Refreshed the solution architecture diagram and verified supporting assets before final feature completion.