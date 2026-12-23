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

## Engineering Leads / Technical Leads

### Role Summary
Engineering Leads own technical direction and implementation feasibility. They connect product goals with sustainable, secure, and maintainable engineering decisions.

### Responsibilities
- Define architecture approaches and technical standards
- Assess implementation feasibility and technical dependencies
- Identify and mitigate technical risks
- Lead design reviews and support code quality and maintainability
- Coach Developers and help the team apply testability and observability practices

### Goals
- Deliver reliable solutions that support project outcomes
- Make trade-offs between scope, schedule, quality, and maintainability explicit
- Reduce production risk and avoid preventable technical debt

### Interactions with Existing Roles
- Partner with the **Project Manager** on estimates, dependencies, technical milestones, and escalation needs.
- Work with the **Product Manager** to evaluate feasibility and propose scope or sequencing alternatives that preserve customer value.
- Guide **Developers** through design, implementation, review, and delivery decisions.
- Coordinate with **QA/Testing** on test strategy and with Security, Operations, and Release roles on readiness.

---

## UX / Design Leads

### Role Summary
UX / Design Leads represent users throughout discovery and delivery. They turn user needs and accessibility requirements into clear, validated design direction.

### Responsibilities
- Lead user research, journey mapping, interaction design, and accessibility review
- Create and maintain design patterns and approved interaction specifications
- Validate concepts with users and stakeholders
- Collaborate on acceptance criteria that describe the intended experience

### Goals
- Improve usability, consistency, and accessibility
- Ensure implemented solutions reflect validated user needs
- Reduce rework caused by late discovery of experience or usability issues

### Interactions with Existing Roles
- Partner with the **Product Manager** to clarify problem statements, user needs, and success criteria.
- Work with **Developers** and the **Engineering Lead** to ensure designs are feasible and implemented accurately.
- Coordinate with **QA/Testing** on usability, accessibility, and acceptance scenarios.
- Provide design inputs to the **Project Manager** for planning and dependency management.

---

## QA / Test Leads

### Role Summary
QA / Test Leads own the quality approach and release confidence. They ensure acceptance expectations are measurable and test coverage reflects project and operational risks.

### Responsibilities
- Define test strategy, test levels, automation priorities, and quality entry/exit criteria
- Define and maintain the quality aspects of the Definition of Done
- Identify quality and production-readiness risks
- Facilitate acceptance testing and critical end-to-end smoke testing
- Support Developers with testability and review quality findings

### Goals
- Prevent defects from reaching production
- Make release readiness evidence-based
- Balance automated, integration, and manual testing appropriately

### Interactions with Existing Roles
- Work with **Developers** on testability, unit and integration coverage, and defect resolution.
- Collaborate with the **Product Manager** to ensure acceptance criteria are observable and complete.
- Coordinate with the **Engineering Lead** on technical quality risks and with the **Project Manager** on testing milestones.
- Validate release readiness with Release / Delivery and Operations leads.

---

## Release / Delivery Managers

### Role Summary
Release / Delivery Managers coordinate the activities required to move approved work safely into production. They make deployment, rollback, and stakeholder communication responsibilities explicit.

### Responsibilities
- Plan release windows and deployment sequencing
- Recommend go/no-go readiness based on confirmed rollback and mitigation plans
- Coordinate release notes and stakeholder announcements
- Track unresolved release dependencies and blockers

### Goals
- Deliver releases predictably and with minimal disruption
- Ensure rollback and mitigation paths are ready before deployment
- Keep delivery status and release impacts visible to stakeholders

### Interactions with Existing Roles
- Work with the **Project Manager** on schedules, dependencies, and stakeholder communications.
- Coordinate with **Developers** and the **Engineering Lead** on deployment steps and rollback ownership.
- Confirm quality evidence with **QA/Testing** and operational readiness with Operations / On-call.
- Partner with the **Product Manager** and Support / Customer Success on release impact and customer messaging.
- Escalate unresolved release-readiness disagreements to the **Project Manager** and named Sponsor or project decision owner for the final decision.

---

## Security / Compliance Leads

### Role Summary
Security / Compliance Leads define and review required safeguards. They help teams address security, privacy, and regulatory obligations as part of delivery rather than as a late gate.

### Responsibilities
- Define applicable security and compliance requirements
- Review designs and releases for relevant risks
- Advise on threat mitigation, controls, evidence, and exceptions
- Coordinate security findings and escalation
- Define which risk owner accepts or escalates residual risk

### Goals
- Prevent unacceptable security or compliance risk
- Integrate controls into normal planning and delivery
- Maintain auditable decisions and remediation ownership

### Interactions with Existing Roles
- Advise **Developers** and the **Engineering Lead** during design and implementation.
- Work with **QA/Testing** on security test coverage and with the **Project Manager** on findings, remediation, and deadlines.
- Escalate unresolved risks to the appropriate Sponsor or Security leadership.
- Support Release / Delivery readiness reviews when security approval or evidence is required.
- Assign remediation implementation to **Developers**, with the **Engineering Lead** accountable for technical completion and the **Project Manager** tracking schedule and escalation.

---

## Operations / On-call Leads

### Role Summary
Operations / On-call Leads ensure that delivered systems can be monitored, supported, and recovered in production.

### Responsibilities
- Define observability, capacity, backup, and on-call requirements
- Prepare runbooks, dashboards, alerts, and incident procedures
- Participate in deployment verification and rollback decisions
- Coordinate incident response and operational follow-up

### Goals
- Improve production reliability and recovery time
- Ensure teams can detect and respond to incidents quickly
- Incorporate operational evidence into delivery and improvement decisions

### Interactions with Existing Roles
- Partner with **Developers** and the **Engineering Lead** on monitoring, resilience, and runbooks.
- Coordinate with **QA/Testing** on smoke tests and with Release / Delivery on deployment and rollback.
- Provide operational risks and support needs to the **Project Manager**.
- Share production findings with the **Product Manager** and Data / Analytics Lead to inform priorities.

---

## Support / Customer Success Leads

### Role Summary
Support / Customer Success Leads bring customer impact and supportability into project decisions. They help translate product changes into clear guidance for users and support teams.

### Responsibilities
- Gather recurring customer issues and support themes
- Assess whether releases are supportable and communicate expected impact
- Prepare documentation, knowledge articles, and support enablement
- Validate customer outcomes and escalate adoption or satisfaction risks

### Goals
- Reduce customer disruption and support workload
- Improve understanding of real customer needs and release impact
- Accelerate feedback between users and delivery teams

### Interactions with Existing Roles
- Share user feedback and support trends with the **Product Manager**.
- Coordinate release communications and enablement with the **Project Manager** and Release / Delivery Manager.
- Help **Developers**, the **Engineering Lead**, and **QA/Testing** understand high-impact customer scenarios.
- Work with UX / Design and Data / Analytics Leads to validate customer experience and outcomes.

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads establish how project outcomes are measured and whether evidence supports a successful delivery.

### Responsibilities
- Advise on measurement plans and translate approved success metrics into measurable indicators
- Specify instrumentation, dashboards, experiments, and evaluation methods
- Interpret usage, quality, and operational data
- Identify data-quality and measurement limitations

### Goals
- Make project decisions evidence-based
- Ensure success metrics are measurable and tracked consistently
- Distinguish delivery activity from customer and business impact

### Interactions with Existing Roles
- Align metrics and evaluation plans with the **Product Manager**.
- Work with **Developers** and the **Engineering Lead** to implement reliable telemetry.
- Provide evidence to the **Project Manager** and stakeholders for status and decision-making.
- Coordinate with Operations / On-call on operational measures and with UX / Support Leads on customer signals.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

