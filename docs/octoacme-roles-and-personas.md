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

## Scrum Master / Delivery Lead

### Role Summary
The Scrum Master or Delivery Lead facilitates delivery ceremonies, improves team flow, removes impediments, and helps protect the team from avoidable interruptions.

### Responsibilities and Goals
- Facilitate sprint planning, standups, reviews, retrospectives, and other agreed ceremonies
- Identify delivery blockers and coordinate their removal
- Coach the team on process improvements and sustainable delivery practices
- Maintain visibility into capacity, cycle time, and delivery impediments
- Partner with the Project Manager to keep risks and commitments realistic

Goals include predictable flow, fast blocker resolution, and continuous improvement.

### Typical Interactions
- **Project Manager:** Shares capacity and delivery risks; aligns on plans, escalations, and cross-team dependencies.
- **Product Manager:** Helps ensure backlog items are ready and prioritized before commitment.
- **Developers:** Removes flow impediments and works with engineers on work-in-progress and handoffs.
- **QA/Testing:** Coordinates the timing of validation and feedback within each increment.
- **Stakeholders:** Communicates delivery constraints and process decisions through the agreed cadence.

### Artifacts, Handoff, and Accountability
The role contributes to sprint plans, retrospectives, risk updates, and action tracking. It also keeps focus on the Definition of Done and records unresolved delivery constraints. Escalate persistent capacity or cross-team blockers to the Project Manager, and escalate unresolved scope or priority conflicts to the Product Manager. The Delivery Lead may be named as the backup owner for facilitation and flow coordination when the Scrum Master is unavailable.

---

## UX Researcher / UX Designer

### Role Summary
The UX Researcher or UX Designer turns customer needs into understandable workflows, accessible interactions, and validated prototypes.

### Responsibilities and Goals
- Research customer needs, behaviors, and pain points
- Create workflows, prototypes, accessibility requirements, and usability guidance
- Validate problem and solution hypotheses with customers and stakeholders
- Incorporate usability findings into acceptance criteria and design decisions

Goals include usable, accessible solutions that solve validated customer problems.

### Typical Interactions
- **Product Manager:** Partners on discovery, problem framing, solution hypotheses, and success measures.
- **Developers:** Reviews feasibility and implementation details and resolves design trade-offs.
- **QA/Testing:** Defines usability and accessibility checks and supports acceptance validation.
- **Project Manager:** Flags discovery dependencies and review milestones in the delivery plan.
- **Stakeholders:** Presents evidence and prototypes for informed decisions.

### Artifacts, Handoff, and Accountability
The role owns or contributes to research plans, findings, prototypes, design specifications, and usability acceptance criteria. Handoff to Developers should include rationale, interaction expectations, and accessibility requirements. Escalate unresolved customer or policy trade-offs to the Product Manager, and escalate implementation constraints to the Project Manager and Developers. A named Product Manager or senior designer may serve as backup approver when the primary UX owner is unavailable.

---

## Security / Compliance Lead

### Role Summary
The Security / Compliance Lead defines security, privacy, and regulatory requirements and advises teams on secure delivery and release readiness.

### Responsibilities and Goals
- Identify applicable security, privacy, and compliance obligations
- Review designs, implementation, threats, and release risks
- Define security acceptance criteria and required mitigation evidence
- Advise on incident handling and secure delivery practices

Goals include reducing security and compliance risk while enabling timely, auditable delivery.

### Typical Interactions
- **Product Manager:** Clarifies risk trade-offs and compliance-driven scope.
- **Project Manager:** Adds release gates, evidence requests, and compliance dependencies to delivery plans.
- **Developers:** Advises on secure implementation and remediation.
- **QA/Testing:** Reviews security test coverage and validates release evidence.
- **Stakeholders:** Provides risk summaries and required approval context.

### Artifacts, Handoff, and Accountability
The role owns or contributes to threat assessments, compliance maps, security requirements, exception records, and release-gate decisions. Developers hand off implementation changes and unresolved findings for review; QA hands off validation evidence. Escalate accepted risk or release exceptions to the Product Manager and Sponsor or compliance authority according to policy. A designated security or compliance delegate is the backup owner when the primary lead is unavailable.

---

## DevOps / Site Reliability Engineer

### Role Summary
The DevOps / Site Reliability Engineer builds reliable delivery pipelines, observability, environments, and operational practices.

### Responsibilities and Goals
- Maintain CI/CD, environment provisioning, deployment automation, and rollback support
- Define observability, service-level indicators, alerts, and operational runbooks
- Improve release reliability and troubleshoot production issues
- Assess operational readiness and capacity for proposed changes

Goals include repeatable releases, early detection, rapid recovery, and sustainable operations.

### Typical Interactions
- **Developers:** Partners on build, deployment, instrumentation, and troubleshooting.
- **QA/Testing:** Supports test environments, release validation, and failure reproduction.
- **Project Manager:** Makes rollout dependencies and operational risks visible.
- **Product Manager:** Helps evaluate reliability, migration, and rollout trade-offs.
- **Stakeholders:** Provides operational status and recovery expectations during releases or incidents.

### Artifacts, Handoff, and Accountability
The role owns or contributes to pipelines, dashboards, runbooks, rollback plans, deployment evidence, and operational readiness checks. Developers hand off deployable changes and operational requirements; QA hands off environment needs and validation results. Escalate production risk to the incident owner or on-call lead, and escalate release dependencies or staffing constraints to the Project Manager. A designated SRE or platform engineer is the backup for operational ownership.

---

## Business Analyst / Technical Program Manager

### Role Summary
The Business Analyst or Technical Program Manager clarifies complex requirements, maps dependencies, and coordinates execution across teams.

### Responsibilities and Goals
- Translate business needs into clear requirements and measurable outcomes
- Maintain traceability from requirements and decisions to plans and releases
- Identify and coordinate cross-team dependencies, assumptions, and owners
- Facilitate trade-off discussions and requirement clarification

Goals include shared understanding, complete dependencies, and traceable decisions.

### Typical Interactions
- **Product Manager:** Partners on requirements, success metrics, prioritization, and scope trade-offs.
- **Project Manager:** Shares plans, dependency maps, milestones, and escalation signals.
- **Developers:** Clarifies requirements and tracks technical dependencies and integration points.
- **Stakeholders:** Coordinates approvals, decisions, and unresolved business constraints.
- **QA/Testing:** Ensures requirements and acceptance criteria are testable.

### Artifacts, Handoff, and Accountability
The role owns or contributes to requirements documents, decision logs, dependency maps, traceability records, and integrated plans. Handoff to delivery teams should include approved scope, constraints, and decision context. Escalate unresolved cross-team dependencies to the Project Manager and unresolved prioritization or funding decisions to the Product Manager or Sponsor. A delegated analyst or program manager is the backup owner for coordination.

---

## Customer Support / Operations Representative

### Role Summary
The Customer Support / Operations Representative provides frontline customer feedback, supports rollout readiness, and contributes to incident and support processes.

### Responsibilities and Goals
- Collect and summarize recurring issues, requests, and customer impact
- Review support readiness, documentation, escalation procedures, and release communications
- Help reproduce customer-reported issues and validate resolution impact
- Support incident communications and post-release feedback

Goals include faster issue resolution, informed rollout decisions, and improved customer readiness.

### Typical Interactions
- **Product Manager:** Provides recurring customer needs and impact evidence for prioritization.
- **Developers:** Supplies reproducible reports and validates fixes with customer-facing context.
- **QA/Testing:** Reviews release impact and support-related acceptance scenarios.
- **Project Manager:** Contributes readiness checks, communications, and operational dependencies.
- **Stakeholders:** Shares customer impact and support expectations.

### Artifacts, Handoff, and Accountability
The role owns or contributes to support briefs, known-issue lists, customer communications, escalation paths, and feedback summaries. Developers receive reproducible evidence and confirm fixes; QA receives release-impact scenarios. Escalate severe or widespread customer impact through incident procedures, with the Project Manager coordinating communications and the Product Manager supporting prioritization. A designated support or operations lead is the backup owner.

---

## Persona Interaction Matrix

Use the roles most relevant to the initiative; they do not need to be staffed for every project.

| Role | Primary responsibilities and deliverables | Closest collaborators | Decisions or approvals contributed | Typical handoffs | Escalation or backup owner |
| --- | --- | --- | --- | --- | --- |
| Scrum Master / Delivery Lead | Ceremonies, flow, impediment removal, improvement actions | Project Manager, Product Manager, Developers | Process improvements, sprint readiness, delivery constraints | Team commitments, blockers, retrospective actions | Project Manager; delivery deputy |
| UX Researcher / UX Designer | Research findings, prototypes, accessibility and usability requirements | Product Manager, Developers, QA/Testing | Usability, design, and accessibility direction | Validated workflows and acceptance guidance | Product Manager or senior designer |
| Security / Compliance Lead | Security reviews, compliance requirements, exception and release evidence | Product Manager, Project Manager, Developers, QA/Testing | Security risk acceptance and compliance release gates | Requirements, findings, remediation evidence | Designated security/compliance delegate |
| DevOps / Site Reliability Engineer | Pipelines, observability, environments, rollback and runbooks | Developers, QA/Testing, Project Manager | Operational readiness and release/rollback approach | Deployable configuration, dashboards, runbooks | SRE/platform backup or on-call lead |
| Business Analyst / Technical Program Manager | Requirements, dependency mapping, traceability, integrated coordination | Product Manager, Project Manager, Stakeholders | Scope clarification, dependency sequencing, decision records | Approved requirements and dependency maps | Product Manager, Project Manager, or delegated coordinator |
| Customer Support / Operations Representative | Customer feedback, support readiness, incident and release information | Product Manager, Developers, QA/Testing, Project Manager | Support readiness and customer-impact prioritization | Feedback, reproduction details, known issues | Support/operations lead; incident owner for severe impact |

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

