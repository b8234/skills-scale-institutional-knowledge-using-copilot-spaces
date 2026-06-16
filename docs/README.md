# OctoAcme Project Management Docs

This folder contains the process documentation for OctoAcme's project management lifecycle. Use this README as a quick-reference index and onboarding guide.

---

## Overview

OctoAcme follows a structured, lifecycle-based approach to project management that emphasizes customer value, iterative delivery, and clear ownership. The process spans five key phases: **Initiation**, **Planning**, **Execution**, **Release**, and **Closure with Retrospectives**.

During **Initiation**, teams validate business needs and create a lightweight Project One-pager that defines the problem, objectives, success metrics, stakeholders, and initial timeline. Once approved by the Product Lead and stakeholders, the project moves into **Planning**, where the work is broken into shippable increments with prioritized backlogs, acceptance criteria, and risk assessments. This foundation ensures alignment on scope, dependencies, and Definition of Done before development begins.

**Execution and tracking** are managed through a structured team rhythm that includes daily standups (15 minutes), weekly delivery syncs, and regular demos at sprint or milestone boundaries. Work is organized on project boards using columns like Backlog, Ready, In Progress, In Review, QA, and Done. Pull requests are kept small (≤400 lines when possible), include issue links and acceptance criteria, and require CI validation and at least one approval before merging. **Quality assurance** is built into every stage: unit tests for new logic, integration tests where applicable, end-to-end smoke tests for critical flows, and security scanning in the CI pipeline.

OctoAcme defines clear **roles** to drive accountability: **Project Managers** coordinate schedules, risks, and communications; **Product Managers** define outcomes and prioritize the backlog; **Developers** implement features and collaborate on design and testing; and **QA/Testing** validates quality and acceptance criteria. **Communication** is structured through weekly syncs between PM and Product Lead, twice-weekly standups for delivery teams, and monthly stakeholder updates. Risks are captured in a Risk Register reviewed weekly and escalated through a three-level path. After each sprint or milestone, teams run **retrospectives** to capture learnings and convert them into actionable improvements, ensuring continuous iteration and organizational learning.

---

## Process Documents

| Document | Description |
|---|---|
| [Project Management Overview](octoacme-project-management-overview.md) | High-level lifecycle overview, core workflows, and key artifacts |
| [Project Initiation](octoacme-project-initiation.md) | Intake, scoping, Project One-pager, and approval gates |
| [Project Planning](octoacme-project-planning.md) | Backlog creation, sprint planning, and Definition of Done |
| [Execution and Tracking](octoacme-execution-and-tracking.md) | Team ceremonies, board management, PR standards, and QA practices |
| [Release and Deployment](octoacme-release-and-deployment.md) | Release readiness, deployment checklists, and go/no-go criteria |
| [Retrospective and Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) | Retrospective formats, action item tracking, and learning loops |
| [Risks and Communication](octoacme-risks-and-communication.md) | Risk Register, escalation paths, and stakeholder communication strategy |
| [Roles and Personas](octoacme-roles-and-personas.md) | Responsibilities and expectations for each project role |

---

## Contributing

To propose updates to existing documents or request new process documentation, please open an issue using the [**Add/Update Content to Process Docs** template](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml).
