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
Release Managers own the coordination and readiness of releases. They work across Product, Project, Engineering, and Quality roles to ensure a release has clear scope, approval, rollback coverage, and a communicated deployment plan.

### Responsibilities
- Maintain the release calendar and coordinate release windows
- Confirm that acceptance criteria, tests, release notes, and rollback plans are ready
- Coordinate deployments with Developers and Operations/Support
- Track release readiness, decisions, and unresolved release risks
- Communicate release status and timing to stakeholders

### Goals
- Deliver reliable releases with minimal customer disruption
- Make go/no-go decisions based on complete and visible readiness evidence
- Improve repeatability and recovery for deployments

### Typical Communication
- Pre-release readiness reviews and go/no-go checkpoints
- Release plans, deployment updates, and post-deployment verification
- Release notes and stakeholder announcements

### Interactions with Existing Roles
- Align scope and timing with Product Managers and Project Managers.
- Confirm implementation and rollback readiness with Developers.
- Review test and smoke-test evidence with the QA/Testing Lead.
- Coordinate operational monitoring and support coverage with Operations/Support.
- Escalate unresolved business or delivery risks to stakeholders and Project Managers.

---

## QA/Testing Leads

### Role Summary
QA/Testing Leads define the quality strategy and ensure that work is evaluated against agreed acceptance and operational expectations. They provide independent quality insight throughout planning, execution, and release.

### Responsibilities
- Define test strategies, coverage plans, and entry and exit criteria
- Coordinate unit, integration, end-to-end, and manual acceptance testing
- Report defects, trends, and residual quality risks
- Validate release smoke tests and readiness evidence
- Advocate for testability and observability with delivery teams

### Goals
- Prevent defects from reaching production
- Make quality risks visible and measurable
- Improve the efficiency and reliability of testing

### Typical Communication
- Test planning and defect triage
- Quality dashboards and acceptance status
- Release readiness and post-deployment verification reviews

### Interactions with Existing Roles
- Work with Product Managers to clarify acceptance expectations and priorities.
- Partner with Developers on testability, defect resolution, and automated coverage.
- Give Project Managers clear quality status and blocker information.
- Provide QA evidence to Release Managers for go/no-go decisions.
- Coordinate usability validation with UX/Design and operational scenarios with Operations/Support.

---

## Business or Domain Stakeholders

### Role Summary
Business or Domain Stakeholders provide subject-matter knowledge and validate whether a solution is appropriate for real operational and customer needs.

### Responsibilities
- Supply domain knowledge and clarify business rules
- Review proposed requirements and acceptance criteria
- Validate outcomes through business reviews and, when appropriate, end-user feedback
- Communicate policy, process, and operational constraints
- Help resolve prioritization questions that affect business value

### Goals
- Ensure the delivered solution reflects real business needs
- Identify domain risks and unintended consequences early
- Increase confidence in prioritization and acceptance decisions

### Typical Communication
- Requirement validation sessions and acceptance reviews
- Stakeholder updates and decision records
- Domain examples, scenarios, and feedback

### Interactions with Existing Roles
- Provide business context and priorities to Product Managers.
- Review scope and timeline impacts with Project Managers.
- Answer domain questions and validate behavior with Developers.
- Agree on business acceptance scenarios with QA/Testing.
- Coordinate design expectations with UX/Design Leads.

---

## Security and Compliance Representatives

### Role Summary
Security and Compliance Representatives ensure that project work identifies and addresses applicable security, privacy, and regulatory obligations.

### Responsibilities
- Review features for security, privacy, and compliance requirements
- Define required controls, evidence, and approval paths
- Support threat modeling and security test planning
- Track security and compliance risks and exceptions
- Participate in incident triage and escalation when required

### Goals
- Reduce preventable security and compliance exposure
- Make obligations and exceptions explicit and traceable
- Improve secure-by-design and incident response practices

### Typical Communication
- Security reviews and compliance checkpoints
- Risk records, exceptions, and remediation plans
- Security incident notifications and post-incident reviews

### Interactions with Existing Roles
- Advise Product Managers on scope constraints and compliance requirements.
- Help Project Managers track security risks and remediation commitments.
- Work with Developers to implement controls and address findings.
- Coordinate security test coverage and evidence with QA/Testing.
- Support Release Managers and Operations/Support during security-sensitive releases or incidents.

---

## Operations and Support Leads

### Role Summary
Operations and Support Leads represent operational readiness, service reliability, and customer support needs before, during, and after release.

### Responsibilities
- Review deployment, monitoring, support, and rollback readiness
- Maintain operational runbooks and escalation contacts
- Prepare support teams for changes, known issues, and customer questions
- Monitor production health and coordinate incident response
- Feed operational feedback into planning and continuous improvement

### Goals
- Keep released services observable, supportable, and recoverable
- Reduce operational burden and customer-impacting incidents
- Accelerate detection and coordinated incident response

### Typical Communication
- Operational readiness reviews and on-call handoffs
- Support documentation and release announcements
- Incident updates and post-incident action reviews

### Interactions with Existing Roles
- Work with Developers on observability, runbooks, and production diagnostics.
- Coordinate deployment and rollback readiness with Release Managers.
- Give Project Managers operational risks, dependencies, and effort estimates.
- Share support trends and release impacts with Product Managers.
- Validate operational scenarios with QA/Testing and security events with Security/Compliance.

---

## UX and Design Leads

### Role Summary
UX and Design Leads own user experience strategy and design consistency. They translate customer and business needs into usable, accessible, and coherent solutions.

### Responsibilities
- Facilitate design discovery and customer research
- Define workflows, prototypes, interaction patterns, and accessibility requirements
- Maintain design standards and reusable components
- Validate implemented experiences against approved designs
- Communicate usability risks and trade-offs

### Goals
- Improve usability and accessibility
- Keep user experiences consistent across features
- Reduce rework caused by late design or customer feedback

### Typical Communication
- Design reviews and usability sessions
- Prototypes, design specifications, and accessibility criteria
- Feedback on implemented flows and defect triage

### Interactions with Existing Roles
- Align problem framing, priority, and customer outcomes with Product Managers.
- Work with Developers on implementation feasibility and design details.
- Give QA/Testing usable acceptance scenarios and accessibility checks.
- Help Project Managers identify design dependencies and review milestones.
- Validate business workflows with Domain Stakeholders and operational support concerns with Operations/Support.

---

## Cross-role Accountability

The following accountabilities help clarify recurring handoffs across the personas:

| Activity | Accountable lead | Key contributors |
|---|---|---|
| Backlog priorities and acceptance outcomes | Product Manager | Project Manager, Domain Stakeholder, UX/Design, QA/Testing |
| Delivery plan and implementation | Project Manager + Developers | Product Manager, QA/Testing, UX/Design |
| Quality strategy and defect readiness | QA/Testing Lead | Developers, Product Manager, Release Manager |
| Release go/no-go decision | Release Manager | Product Manager, Project Manager, QA/Testing, Operations/Support, Security/Compliance |
| Production operations and incident response | Operations/Support Lead | Developers, Release Manager, Security/Compliance, Project Manager |
| Security and compliance obligations | Security/Compliance Representative | Product Manager, Developers, QA/Testing, Project Manager |
| Usability and accessibility validation | UX/Design Lead | Product Manager, Developers, QA/Testing, Domain Stakeholder |
| Retrospective actions | Project Manager | All delivery and stakeholder personas |

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

