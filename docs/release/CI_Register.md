# Configuration Item (CI) Register — Meta ProbSolve! System

## 1. CI Identification & Naming Convention (Section 2.2.1)
Every Configuration Item (CI) in the **Meta ProbSolve! System (FKMT Faculty Problem-Solving Platform)** follows a standardized naming convention for unique identification and traceability across all three System Library tiers:

* **CI ID Format:** `CI-[CATEGORY]-[NUMBER]`
  * `REQ` = Requirement Documents
  * `DEQ` = Design Documents & Diagrams
  * `SRC` = Source Code & Database Scripts
  * `CFG` = Configuration & CI/CD Pipeline Files
  * `TST` = Test Documents & Automated Test Suites
* **File Naming Format:** `MPS-DEQ-[CATEGORY]-[NNN].[ext]` (e.g., `MPS-DEQ-REQ-001.pdf`, `MPS-DEQ-DEQ-001.pdf`)

## 2. CI Versioning Convention (Section 2.2.2)
All CIs adhere to **Semantic Versioning (`MAJOR.MINOR.PATCH`)**:
* **`v1.0.0`**: Initial approved and frozen baseline versions (`v1.0.0-req`, `v1.0.0-des`, `v1.0.0-prod`).
* **`v1.0.x` (PATCH)**: Critical defect hotfixes (e.g., `CR-001` updates authentication module `v1.0.0` → `v1.0.1`).
* **`v1.x.0` (MINOR)**: Approved feature additions and database/performance optimizations (e.g., `CR-002` and `CR-003` update affected CIs to `v1.1.0`).

---

## 3. Master Configuration Item (CI) Listing (Section 2.2.3)

| CI ID | CI Name | Category | Repository File Path | Owner | Initial Version | Baseline Tag | Current Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CI-REQ-001** | Software Requirements Specification (`SRS Documentation G3.pdf`) | Requirement Document | `/docs/requirements/MPS-DEQ-REQ-001.pdf` | Hadi (PM) | `v1.0.0` | `v1.0.0-req` | Baselined (Frozen) |
| **CI-DEQ-001** | Use Case Diagrams (`UC001–UC007`), Class Diagram & RDBMS Schema | Design Document | `/docs/design/MPS-DEQ-DEQ-001.pdf` | Aisyah (SA) | `v1.0.0` | `v1.0.0-des` | Baselined (Frozen) |
| **CI-DEQ-002** | Behavioral Activity Diagrams & UI Wireframes (`Diagram 3.1–3.13`) | Design Document | `/docs/design/MPS-DEQ-DEQ-002.pdf` | Aisyah (SA) & Shahid (LD) | `v1.0.0` | `v1.0.0-des` | Baselined (Frozen) |
| **CI-SRC-001** | User & Admin Authentication & OTP Reset Module (`FR001–002`) | Source Code | `/src/auth/MPS-DEQ-SRC-001.py` | Shahid (LD) | `v1.0.0` | `v1.0.0-prod` | Baselined (`CR-001` target) |
| **CI-SRC-002** | Problem Submission, Search & Issue Tracking Module (`FR003`, `FR010–013`) | Source Code | `/src/issues/MPS-DEQ-SRC-002.py` | Shahid (LD) | `v1.0.0` | `v1.0.0-prod` | Baselined (`CR-003` target) |
| **CI-SRC-003** | Collaborative Workspace & Group Chatbox Module (`FR004–006`) | Source Code | `/src/workspace/MPS-DEQ-SRC-003.py` | Shahid (LD) | `v1.0.0` | `v1.0.0-prod` | Baselined (`CR-002` target) |
| **CI-SRC-004** | Problem Voting, Rating & Resource Repository Module (`FR007–009`) | Source Code | `/src/repo/MPS-DEQ-SRC-004.py` | Shahid (LD) | `v1.0.0` | `v1.0.0-prod` | Baselined (`CR-002` target) |
| **CI-SRC-005** | Event & News Management Module (`FR014–017`) | Source Code | `/src/events/MPS-DEQ-SRC-005.py` | Shahid (LD) | `v1.0.0` | `v1.0.0-prod` | Baselined (Frozen) |
| **CI-SRC-006** | MySQL Database Schema & FAQ/Solutions Seed Script | Source Code / DB | `/src/db/MPS-DEQ-SRC-006.sql` | Shahid (LD) | `v1.0.0` | `v1.0.0-prod` | Baselined (`CR-003` target) |
| **CI-CFG-001** | Application & Database Environment Configuration | Configuration File | `/config/MPS-DEQ-CFG-001.yml` | Shahid (LD) | `v1.0.0` | `v1.0.0-prod` | Baselined (Frozen) |
| **CI-CFG-002** | Project Dependencies & Package Manifest | Configuration File | `/config/MPS-DEQ-CFG-002.json` | Shahid (LD) | `v1.0.0` | `v1.0.0-prod` | Baselined (`CR-002`/`CR-003` target) |
| **CI-CFG-003** | GitHub Actions CI/CD Workflow Pipeline | Configuration File | `/.github/workflows/ci.yml` | Shahid (LD) & Farysha (QA) | `v1.0.0` | `v1.0.0-prod` | Active / Automated |
| **CI-TST-001** | Master QA Test Plan & Functional/Regression Test Cases | Test Document | `/docs/testing/MPS-DEQ-TST-001.md` | Farysha (QA) | `v1.0.0` | `v1.0.0-prod` | Baselined (Frozen) |
