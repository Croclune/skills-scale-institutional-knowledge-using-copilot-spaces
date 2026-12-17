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
Scrum Masters and Delivery Leads facilitate delivery ceremonies, help the team improve flow, and remove impediments that affect the ability to deliver reliably.

### Responsibilities
- Facilitate sprint planning, standups, reviews, and retrospectives
- Identify and remove delivery blockers and persistent dependencies
- Promote sustainable delivery practices and continuous improvement
- Help the team use project boards and working agreements consistently
- Coach teams on accountability, collaboration, and inspect-and-adapt behavior

### Goals
- Improve delivery flow and predictability
- Reduce avoidable blockers and recurring process waste
- Increase team self-management and transparency

### Typical Communication
- Daily team standups and delivery planning sessions
- Dependency and blocker reviews
- Retrospective facilitation and improvement follow-ups

### Interactions with Existing Roles
- Coordinates with Project Managers on schedules, risks, and cross-team dependencies.
- Partners with Product Managers on scope trade-offs and backlog readiness.
- Works with Developers to surface flow issues and technical impediments.
- Uses QA feedback to improve acceptance readiness and testing cadence.

---

## UX / Design Lead

### Role Summary
The UX / Design Lead represents customer needs in the product experience, from discovery and interaction design through implementation and validation.

### Responsibilities
- Plan and conduct user research and usability testing
- Define user flows, interaction patterns, prototypes, and accessibility requirements
- Translate validated insights into design acceptance criteria
- Review implementations to protect experience quality and consistency

### Goals
- Improve usability, accessibility, and customer satisfaction
- Reduce rework caused by unclear or late experience decisions
- Ensure user needs remain visible throughout delivery

### Typical Communication
- Design reviews and usability-readout sessions
- Prototypes, research findings, and annotated specifications
- Accessibility and acceptance-criteria reviews

### Interactions with Existing Roles
- Works with Product Managers to define customer problems and prioritize experience improvements.
- Collaborates with Developers on feasibility, interaction details, and implementation trade-offs.
- Defines usability expectations with QA and supports feature acceptance.
- Coordinates with Project Managers to account for research, design, and validation work in plans.

---

## Business Analyst

### Role Summary
The Business Analyst clarifies business needs, requirements, rules, and stakeholder expectations so the delivery team can implement the correct outcome.

### Responsibilities
- Elicit and document requirements, process flows, edge cases, and business rules
- Reconcile differing stakeholder needs and identify requirement gaps
- Maintain traceability between requirements, acceptance criteria, and delivered outcomes
- Support backlog refinement and scope decisions

### Goals
- Increase requirement completeness and shared understanding
- Reduce ambiguity and implementation rework
- Connect stakeholder needs to measurable product outcomes

### Typical Communication
- Stakeholder and requirement workshops
- Backlog refinement and process-model reviews
- Requirement clarifications and decision logs

### Interactions with Existing Roles
- Supports Product Managers with discovery, prioritization context, and success criteria.
- Gives Developers clear, testable requirements and raises edge cases early.
- Works with QA on requirement coverage and acceptance scenarios.
- Keeps Project Managers informed of unresolved decisions and requirement dependencies.

---

## Release Manager / Change Manager

### Role Summary
The Release Manager / Change Manager coordinates release readiness, approvals, change communications, and rollback planning for controlled deployments.

### Responsibilities
- Plan release windows and coordinate deployment participants
- Verify release evidence, approvals, support readiness, and rollback plans
- Communicate change details, schedules, and customer impact
- Track release issues and post-release actions

### Goals
- Deliver predictable, low-risk releases
- Ensure operational and stakeholder readiness
- Minimize deployment disruption and recovery time

### Typical Communication
- Release planning and go/no-go meetings
- Deployment checklists and change notices
- Release status updates and incident handoffs

### Interactions with Existing Roles
- Works with Project Managers on release schedules, dependencies, and stakeholder communications.
- Coordinates with Developers on deployment artifacts, known risks, and rollback steps.
- Partners with QA and Security / Compliance Leads on release evidence and validation.
- Coordinates with Operations / Support Leads to prepare monitoring and customer support.

---

## Operations / Support Lead

### Role Summary
The Operations / Support Lead represents operational readiness and customer support needs before, during, and after delivery.

### Responsibilities
- Assess support, monitoring, capacity, and runbook requirements
- Prepare support teams and escalation paths for releases
- Monitor customer impact and recurring operational issues
- Feed production learnings into backlog refinement and retrospectives

### Goals
- Improve operational readiness and customer support
- Reduce time to detect and resolve customer-impacting issues
- Convert production feedback into prioritized improvements

### Typical Communication
- Operational readiness reviews
- Support and incident handoffs
- Post-release health reviews and trend reports

### Interactions with Existing Roles
- Works with Developers to improve observability, diagnostics, and remediation.
- Coordinates release plans and support coverage with the Release Manager / Change Manager.
- Shares customer impact and recurring issues with Product Managers for prioritization.
- Provides operational evidence to Project Managers for risk and stakeholder reporting.

---

## Security / Compliance Lead

### Role Summary
The Security / Compliance Lead establishes applicable security and compliance expectations and helps teams design, validate, and release work within those constraints.

### Responsibilities
- Identify applicable controls, threats, privacy obligations, and compliance requirements
- Review architecture, implementation, and release evidence
- Coordinate risk assessments and remediation plans
- Partner on security testing, incident readiness, and audit evidence

### Goals
- Reduce security and compliance risk
- Integrate required controls without causing avoidable delivery delay
- Improve traceability of risks and mitigations

### Typical Communication
- Threat, privacy, and compliance reviews
- Security findings and remediation plans
- Release-readiness and incident escalations

### Interactions with Existing Roles
- Advises Product Managers on regulatory and privacy trade-offs.
- Partners with Developers on secure design and remediation.
- Works with QA to define security validation and acceptance evidence.
- Coordinates with Project Managers and Release Managers on risks, approvals, and release gates.

---

## Data / Analytics Lead

### Role Summary
The Data / Analytics Lead defines how project outcomes will be measured, validates data quality, and translates evidence into actionable decisions.

### Responsibilities
- Define metrics, instrumentation, baselines, and measurement plans
- Validate experiment design and reporting accuracy
- Build or guide dashboards and outcome analyses
- Communicate evidence, limitations, and recommended actions

### Goals
- Produce trustworthy, decision-ready evidence
- Measure customer and business outcomes
- Reduce decisions based on unverified assumptions

### Typical Communication
- Metrics planning and instrumentation reviews
- Dashboard demonstrations and experiment readouts
- Outcome updates for project and stakeholder reviews

### Interactions with Existing Roles
- Aligns success metrics and measurement plans with Product Managers.
- Works with Developers to define event schemas, data requirements, and instrumented behavior.
- Supports QA by clarifying data-quality tests and reporting acceptance criteria.
- Reports measured outcomes and risks to Project Managers and stakeholders.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

