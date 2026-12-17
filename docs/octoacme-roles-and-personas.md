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

## Release Managers

### Role Summary
Release Managers coordinate release readiness and ensure deployments are planned, approved, executed, and communicated with appropriate rollback coverage.

### Responsibilities
- Define release windows and coordinate go/no-go decisions
- Confirm that acceptance criteria, CI checks, security scans, and smoke tests are complete
- Maintain release notes, deployment plans, and rollback or mitigation plans
- Coordinate production verification and stakeholder announcements

### Goals
- Deliver reliable, low-risk releases
- Ensure every release has clear ownership and a recovery plan
- Improve coordination across delivery, operations, and support teams

### Interactions with Existing Roles
- Work with Project Managers on schedules, risks, and cross-team dependencies
- Work with Product Managers on scope, release value, and stakeholder messaging
- Work with Developers on deployment readiness and rollback implementation
- Work with QA/Testing on release acceptance and smoke-test results
- Coordinate with Operations/On-Call Owners and support teams during rollout and recovery

---

## Business Analysts

### Role Summary
Business Analysts clarify stakeholder needs and convert business processes and requirements into actionable, testable backlog work.

### Responsibilities
- Gather and analyze stakeholder needs and current-state workflows
- Document requirements, dependencies, assumptions, and process changes
- Help refine acceptance criteria and validate that delivered work meets business needs
- Trace requirements across planning, implementation, and release activities

### Goals
- Reduce ambiguity and rework in requirements
- Improve traceability from business need to delivered outcome
- Surface process, policy, and stakeholder constraints early

### Interactions with Existing Roles
- Work with Product Managers to clarify outcomes, priorities, and success measures
- Work with Project Managers to identify scope, dependencies, and planning impacts
- Work with Developers to validate feasibility and refine implementation details
- Work with QA/Testing to ensure acceptance criteria cover business scenarios

---

## Engineering / Technical Leads

### Role Summary
Engineering or Technical Leads provide technical direction, guide architecture decisions, and help the team deliver maintainable solutions with manageable risk.

### Responsibilities
- Define architecture and implementation approaches
- Review technical designs and identify cross-service or integration risks
- Support estimation, capacity, and sequencing decisions
- Mentor Developers and promote consistent engineering practices
- Coordinate technical readiness for release and operations

### Goals
- Deliver scalable, maintainable, and observable systems
- Make technical trade-offs explicit and timely
- Reduce production and integration risk

### Interactions with Existing Roles
- Work with Developers on design, code reviews, implementation, and technical decisions
- Work with Project Managers on estimates, dependencies, and risk escalation
- Work with Product Managers on feasibility, scope trade-offs, and delivery options
- Work with QA/Testing on testability, environments, and quality strategy
- Work with Operations/On-Call Owners on observability, runbooks, and incident fixes

---

## QA / Test Leads

### Role Summary
QA or Test Leads own the quality strategy and coordinate test coverage, defect triage, and release-quality decisions.

### Responsibilities
- Define the test approach, environments, and coverage priorities
- Coordinate unit, integration, end-to-end, accessibility, and exploratory testing
- Triage defects and communicate readiness and residual risk
- Validate that acceptance criteria and the Definition of Done are met
- Prepare or oversee smoke tests for releases

### Goals
- Prevent defects and detect meaningful failures early
- Make quality status and release risk visible
- Maintain consistent, repeatable quality practices

### Interactions with Existing Roles
- Work with Developers on testability, defect resolution, and automation
- Work with Product Managers to clarify acceptance criteria and business-risk priorities
- Work with Project Managers on test milestones, dependencies, and readiness reports
- Work with Release Managers on release gates and smoke-test results
- Work with Security/Compliance Leads when controls, privacy, or compliance testing is required

---

## Operations / On-Call Owners

### Role Summary
Operations or On-Call Owners ensure production services are observable, supportable, and recoverable, and lead operational response when issues occur.

### Responsibilities
- Operate and monitor production systems
- Maintain runbooks, dashboards, alerts, and on-call practices
- Coordinate incident response and communicate operational health
- Support rollback and recovery procedures
- Ensure operational follow-up actions are completed

### Goals
- Improve availability, reliability, and incident response
- Reduce mean time to detection and recovery
- Keep operational risks visible to delivery and leadership teams

### Interactions with Existing Roles
- Work with Developers and Technical Leads on observability, fixes, and incident root causes
- Work with Release Managers on deployment readiness, verification, and rollback
- Work with Project Managers on operational risks, mitigation actions, and post-incident follow-up
- Work with Security/Compliance Leads on security incidents and evidence requirements

---

## Stakeholders / Sponsors

### Role Summary
Stakeholders and Sponsors provide executive context, approve major priorities or changes, and resolve high-impact decisions and resource constraints.

### Responsibilities
- Confirm business context, outcomes, and strategic alignment
- Approve significant scope, funding, or priority changes when required
- Unblock organizational dependencies and resource constraints
- Review progress, risk, and decisions that affect business outcomes

### Goals
- Keep delivery aligned with organizational priorities
- Resolve cross-functional decisions and escalations promptly
- Provide clear sponsorship and accountability

### Interactions with Existing Roles
- Work with Product Managers on business outcomes, prioritization, and value measures
- Work with Project Managers on major risks, progress, and sponsor-level escalation
- Work with Technical Leads and delivery leads on significant technical trade-offs
- Work with Release Managers on high-impact release decisions and stakeholder communications

---

## Security / Compliance Leads

### Role Summary
Security or Compliance Leads define security and regulatory requirements, assess associated risks, and verify that project practices meet organizational obligations.

### Responsibilities
- Translate security and compliance policies into project requirements
- Assess design, implementation, release, and incident risks
- Coordinate security reviews, evidence collection, and required remediation
- Advise teams on threat modeling, privacy, and control ownership
- Participate in release and incident escalation as appropriate

### Goals
- Reduce security and compliance risk
- Embed controls into planning and delivery instead of treating them as late-stage checks
- Improve readiness for audits and security incidents

### Interactions with Existing Roles
- Work with Developers and Technical Leads on secure implementation and threat mitigation
- Work with QA/Test Leads on security and compliance validation
- Work with Release Managers on release gates and control evidence
- Work with Project Managers on security dependencies, risks, and escalations
- Work with Operations/On-Call Owners on incident response and operational controls

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

