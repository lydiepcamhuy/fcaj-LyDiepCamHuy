---
title: "Week 12 Worklog"
date: 2026-12-22
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

- Complete document-scoped RAG retrieval in the chat composer.
- Package the personal `fcaj-report` Hugo repository, merge shared Project V materials, and fix local image paths.
- Verify the local Hugo preview and push the final synchronized report to GitHub.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                                                     | Start Date | Completion Date | Reference Material                        |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------- |
| 2   | - Verify document ingestion on Amazon S3 <br> - Cross-check chunk embeddings and retrieval results against Amazon RDS PostgreSQL 16 (`pgvector`)                                                                                     | 23/12/2026 | 23/12/2026      | S3 & RDS Integration Notes                |
| 3   | - Add a specific document selector in the chat composer for scoped RAG retrieval <br> - Validate answer grounding and ensure queries stay restricted to the chosen source documents                                                     | 30/12/2026 | 30/12/2026      | Chat Composer & RAG Notes                 |
| 4   | - **Practice:** <br>&emsp; + Copy the clean template into `fcaj-report` without legacy `.git` history <br>&emsp; + Merge `project-v-shared-pack` (`2-Proposal`, `5-Workshop`, `static/files`, `static/images`) <br>&emsp; + Run local preview with `hugo.exe server -D` | 31/12/2026 | 31/12/2026      | `fcaj-report` Local Workspace             |
| 5   | - Fix proposal image paths from `/fcaj-LyDiepCamHuy/images/...` to `/fcaj-LyDiepCamHuy/images/...` to prevent 404s across local and published views <br> - Re-check `1-Worklog` (`1.5`–`1.12`), `6-Self-evaluation`, and `7-Feedback`            | 31/12/2026 | 31/12/2026      | `content/2-Proposal/_index.md`            |
| 6   | - Stage clean changes, commit, and push to `https://github.com/lydiepcamhuy/fcaj-LyDiepCamHuy` <br> - Confirm all images, PDFs, and markdown sections render on the final repository state                                            | 31/12/2026 | 31/12/2026      | GitHub Repository                         |

### Week 12 Achievements:

- Delivered document-scoped RAG selection in the chat composer backed by S3 storage and PostgreSQL `pgvector` retrieval.
- Packaged a clean `fcaj-report` Hugo workspace with merged shared materials and resolved image pathing so diagrams render properly.
- Completed all weekly worklogs from Week 5 through Week 12 and synchronized the final report to the personal GitHub repository.