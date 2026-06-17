# OctoAcme Project Management Docs

## Overview

OctoAcme uses a lightweight but structured project management approach that spans the full delivery lifecycle: initiation, planning, execution, release, and retrospective improvement. Work begins with a clear business need, stakeholder alignment, success metrics, an initial timeline, and an early risk list captured in a project one-pager. Once approved, the team moves into planning, where work is broken into shippable increments, prioritized into a backlog, estimated, and aligned to milestones, dependencies, and a release plan.

Roles are clearly defined to support cross-functional execution. Project Managers coordinate delivery, schedules, risks, dependencies, and stakeholder communication; Product Managers define goals, prioritize work, and measure outcomes; Developers build and test features while contributing to design and estimation; QA or testing contributors validate acceptance criteria and overall quality; and stakeholders provide input and approvals. This model encourages collaboration while maintaining clear accountability.

Execution is driven by a regular operating rhythm and visible workflows. Teams use project boards with stages such as Backlog, Ready, In Progress, In Review, QA, and Done to track work. Daily or twice-weekly standups surface progress, blockers, and dependencies, while weekly syncs and milestone demos help maintain alignment and provide opportunities to review delivery status. Communication practices include weekly status updates, stakeholder briefings, incident communications, and escalation paths to ensure risks and blockers are surfaced early.

Quality assurance is embedded throughout delivery rather than treated as a final step. Planning includes defining acceptance criteria, a Definition of Done, and an initial QA approach. During execution, teams are expected to keep pull requests small when possible, link them to issues and acceptance criteria, and run automated tests, linting, and security scans in CI before review. Quality practices include unit testing, integration testing where needed, end-to-end smoke tests for critical flows, manual QA when appropriate, and release readiness checks such as rollback plans and post-deployment verification.

## Docs index

- [Project Management Overview](./octoacme-project-management-overview.md) — high-level principles, roles, and lifecycle
- [Project Initiation Guide](./octoacme-project-initiation.md) — one-pager template and initiation checklist
- [Project Planning](./octoacme-project-planning.md) — backlog templates, planning checklist, and risk capture
- [Execution & Tracking](./octoacme-execution-and-tracking.md) — team rhythm, workflows, QA, and blocker escalation
- [Risk Management & Communication](./octoacme-risks-and-communication.md) — risk register format and communication templates
- [Release & Deployment Guide](./octoacme-release-and-deployment.md) — deployment checklist and rollback playbook
- [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) — retrospective structure and action tracking
- [Roles & Personas](./octoacme-roles-and-personas.md) — responsibilities and communication patterns

## How to use this README

- Use this file as the entry point for OctoAcme project management process documentation in `docs/`.
- Follow the links above to navigate to the canonical process documents for each stage of delivery.
- When proposing changes, open an issue using the **Add Content to Project Management Process Docs** template in `.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml`.
- Reference this README when onboarding new teammates or sharing standard ways of working.
