# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Additional Personas

### Release Managers

### Role Summary
Release Managers coordinate release readiness, timing, and execution so production changes are safe and predictable.

### Responsibilities
- Own release windows, release checklists, and rollout plans
- Coordinate rollback planning and post-deployment verification
- Publish release notes and release communications

### Typical Interactions
- Partner with Project Managers on schedules and dependencies
- Align with Product Managers on scope and release priorities
- Coordinate with Developers, QA, and Platform teams on readiness

---

### Technical Program Managers (TPMs)

### Role Summary
TPMs drive cross-team technical initiatives by managing dependencies, milestones, and technical risk resolution.

### Responsibilities
- Track cross-team technical milestones and delivery risks
- Facilitate dependency resolution across engineering groups
- Support technical trade-off and sequencing decisions

### Typical Interactions
- Partner with Project and Product Managers on timeline alignment
- Coordinate with Engineering Managers and Architects on execution strategy
- Escalate unresolved cross-team blockers to decision owners

---

### SRE and Observability Leads (Platform Liaison)

### Role Summary
SRE and Observability Leads ensure reliability, monitoring, and incident readiness are built into delivery from planning through release.

### Responsibilities
- Define and track SLOs and SLIs for critical services
- Ensure monitoring, alerting, and runbooks are in place
- Guide capacity planning, rollout safety, and incident readiness

### Typical Interactions
- Work with Developers to instrument services and telemetry
- Support Release Managers on rollout and rollback strategy
- Coordinate with PM and Support during incidents and postmortems

---

### UX Researchers and Design Leads

### Role Summary
UX Researchers and Design Leads represent user needs through discovery, validation, and accessibility-focused design quality.

### Responsibilities
- Run user research and usability validation activities
- Define UX and accessibility acceptance criteria
- Support design quality and consistency through implementation

### Typical Interactions
- Partner with Product Managers on user outcomes and success criteria
- Collaborate with Developers on design fidelity
- Work with QA on UX and accessibility validation

---

### Security and Compliance Owners

### Role Summary
Security and Compliance Owners ensure product changes satisfy security, privacy, and regulatory requirements.

### Responsibilities
- Identify security and compliance requirements early in planning
- Lead threat modeling and security review checkpoints
- Track remediation priorities and required approvals

### Typical Interactions
- Work with Developers and Platform teams on remediation
- Align with PMs on risk prioritization and timelines
- Coordinate with organizational security and compliance stakeholders

---

### Data and Analytics Owners

### Role Summary
Data and Analytics Owners ensure teams can measure outcomes by defining metrics, instrumentation, and reporting paths.

### Responsibilities
- Define metric definitions and telemetry requirements
- Support instrumentation and data quality validation
- Maintain reporting inputs for dashboards and outcome reviews

### Typical Interactions
- Partner with Product Managers on outcome metrics
- Work with Developers on event tracking and telemetry
- Coordinate with analysts on reporting and interpretation

---

### QA and Delivery Leads

### Role Summary
QA and Delivery Leads coordinate testing strategy and release readiness validation across teams.

### Responsibilities
- Define and maintain test strategy and quality gates
- Validate acceptance criteria and release readiness
- Coordinate defect triage and stabilization during release windows

### Typical Interactions
- Work with Developers on coverage and testability
- Align with Product and Project Managers on acceptance and risk
- Partner with Release Managers on final go/no-go checks

---

### Stakeholder Representatives (Business Owners)

### Role Summary
Stakeholder Representatives provide business context, constraints, and final acceptance input for high-impact decisions.

### Responsibilities
- Clarify business priorities and constraints
- Provide business acceptance input for scope and release decisions
- Participate in key go/no-go and priority trade-off decisions

### Typical Interactions
- Align regularly with Project and Product Managers
- Join milestone reviews and acceptance checkpoints
- Provide escalation input when business impact is significant

---

## Responsibility and Interaction Map

| Persona | Primary Ownership | Primary Interactions |
| --- | --- | --- |
| Release Manager | Release coordination and rollout safety | PM, Product, QA, Developers, Platform |
| TPM | Cross-team technical dependencies and milestones | PM, Product, Engineering Managers, Architects |
| SRE and Observability Lead | Reliability targets, monitoring, incident readiness | Developers, Release Manager, PM, Support |
| UX Researcher and Design Lead | User research, usability, accessibility quality | Product, Developers, QA |
| Security and Compliance Owner | Security and regulatory readiness | Developers, Platform, PM, Security org |
| Data and Analytics Owner | Metrics, telemetry, reporting quality | Product, Developers, Analysts |
| QA and Delivery Lead | Test strategy and release quality gates | Developers, Product, PM, Release Manager |
| Stakeholder Representative | Business acceptance and prioritization alignment | PM, Product, sponsors/stakeholders |

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

