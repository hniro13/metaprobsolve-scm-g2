# Meta ProbSolve! System — Software Configuration Management (DEQ3093 Group 2)

## Project Overview
**Meta ProbSolve!** is a web-based collaborative problem-solving platform developed for students and staff of the **Faculty of Computing and Meta-Technology (FKMT), UPSI**. Group 2 operates as the newly appointed **Software Configuration Management (SCM) Team** to establish configuration identification, change control, automated CI/CD verification, and status accounting across the system lifecycle.

## System Library Architecture (Three-Tier)
- **`main` (Static Library):** Protected release branch storing frozen official baselines (`v1.0.0-req`, `v1.0.0-des`, `v1.0.0-prod`, and `v1.1.0-prod`).
- **`develop` (Controlled Library):** Integration and QA staging branch for regression and functional testing prior to release promotion.
- **`feature/*` & `hotfix/*` (Dynamic Library):** Isolated developer sandbox branches for implementing approved Change Requests (`CR-001` to `CR-003`).

## Group 2 SCM Team & Roles
| Role | Member | Primary Responsibility |
| :--- | :--- | :--- |
| **Project Manager (PM)** | Hadi | Project governance, milestone schedule, PM approvals, and CSA coordination |
| **Configuration Manager (CM)** | Hafiz | System library architecture, CI Register, baseline tagging, branch protection, and CSA reporting |
| **Lead Developer (LD)** | Shahid | Check-out/check-in branching, Pull Requests, merge conflict resolution, and GitHub Actions setup |
| **QA Lead (QA)** | Farysha | Controlled library testing, test cases, regression testing, and CI/CD pipeline verification |
| **System / Security Architect (SA)** | Aisyah | System architecture & design baselines, 4-dimension impact analysis, and CCB technical/security reviews |
