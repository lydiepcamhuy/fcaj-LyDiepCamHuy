---
title: "Week 6 Worklog"
date: 2026-11-10
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

- Build the core Express API skeleton with authentication and centralized error handling.
- Prepare VPC networking, security group boundaries, and proxy assumptions for HTTPS traffic behind Caddy on EC2.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                                                  | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------- |
| 2   | - Implement the Express API spine and authentication layer: <br>&emsp; + Modular route structure <br>&emsp; + Auth middleware and token validation <br>&emsp; + Centralized error boundaries <br>&emsp; + Healthcheck endpoint             | 10/11/2026 | 10/11/2026      | Backend API notes                         |
| 3   | - Practice VPC networking in the AWS Management Console: <br>&emsp; + Inspect public/private subnets and route tables <br>&emsp; + Review security group rules (80/443 public, SSH port 22 closed by default)                               | 11/11/2026 | 11/11/2026      | AWS VPC & EC2 Docs                        |
| 4   | - Test authentication and session flows locally <br> - Verify CORS and security headers <br> - Check `trust proxy` behavior ahead of Caddy reverse-proxy routing                                                                       | 13/11/2026 | 13/11/2026      | Express & Caddy Notes                     |
| 5   | - Sync feature branches with the shared repository <br> - Write clear commit messages for the API spine <br> - Share local setup notes with teammates                                                                                      | 15/11/2026 | 15/11/2026      | GitHub PR History                         |

### Week 6 Achievements:

- Delivered a clean Express API spine with authentication middleware, centralized error handling, and healthcheck support.
- Verified VPC networking concepts and least-privilege ingress assumptions for hosting behind Caddy HTTPS on EC2.
- Confirmed local auth/session behavior and proxy header handling before integrating streaming and multi-agent routing.
- Kept Git branches aligned and documented the API setup for smooth collaboration across the team.