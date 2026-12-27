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

## UX/Design Leads

### Role Summary
UX/Design Leads turn customer and business needs into usable, consistent experiences. They own user research, interaction design, visual guidance, and usability validation.

### Responsibilities
- Plan and conduct user research and usability testing
- Translate insights and requirements into workflows, prototypes, and design specifications
- Maintain visual and interaction consistency across the product
- Identify usability risks and recommend trade-offs
- Validate that implemented experiences match agreed designs

### Goals
- Create accessible, understandable, and effective user experiences
- Reduce design rework and usability-related defects
- Ensure decisions are informed by customer evidence

### Typical Communication and Interactions
- Work with Product Managers to frame problems, review evidence, and prioritize experience outcomes
- Collaborate with Developers on feasibility, implementation details, design reviews, and accessibility
- Coordinate with Project Managers on discovery estimates, design dependencies, reviews, and decision deadlines
- Share prototypes and research findings during planning, and escalate unresolved usability risks that affect scope or acceptance criteria

---

## QA/Test Leads

### Role Summary
QA/Test Leads own the quality approach for a project. They define test strategy, coverage, quality gates, and defect triage practices.

### Responsibilities
- Define test plans and quality gates for features and releases
- Coordinate functional, integration, exploratory, and regression testing
- Review acceptance criteria for testability and completeness
- Triage defects and track quality risks
- Recommend release blockers and track remediation

### Goals
- Detect defects early and reduce escaped defects
- Provide consistent evidence of release readiness
- Improve the testability and reliability of delivered work

### Typical Communication and Interactions
- Partner with Product Managers to clarify acceptance criteria and quality expectations
- Work with Developers on testability, automated tests, environments, reproducible defects, and fixes
- Coordinate with Project Managers on testing dependencies, quality risks, milestones, and release decisions
- Escalate unresolved high-severity defects and release blockers through the agreed risk and delivery channels

---

## Release/Change Leads

### Role Summary
Release/Change Leads coordinate safe, controlled delivery of changes into production and other environments. They own release planning, change communication, readiness checks, and rollback preparedness.

### Responsibilities
- Build and maintain release and deployment plans
- Coordinate change approvals and communication
- Verify rollout, monitoring, rollback, and support readiness
- Track release dependencies and windows
- Capture change outcomes and follow-up actions

### Goals
- Minimize deployment disruption and recovery time
- Make release readiness and change impact visible
- Create consistent, repeatable release practices

### Typical Communication and Interactions
- Coordinate with Project Managers on schedules, dependencies, stakeholder updates, and go/no-go timing
- Work with Developers on deployment packages, validation, observability, and rollback procedures
- Align with Product Managers and Customer/Support Leads on release value, user impact, messaging, and support readiness
- Escalate unresolved deployment, rollback, or change-approval risks before the release proceeds

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads define how the team measures outcomes and whether the delivered solution is achieving its expected impact. They own measurement plans, instrumentation requirements, and analytical interpretation.

### Responsibilities
- Define success metrics and instrumentation requirements
- Validate data quality, definitions, and reporting approaches
- Analyze experiments and product outcomes
- Communicate findings, limitations, and recommended actions
- Identify measurement gaps and risks

### Goals
- Produce reliable evidence for product and delivery decisions
- Connect delivered features to measurable customer and business outcomes
- Reduce ambiguity about whether a result is successful

### Typical Communication and Interactions
- Collaborate with Product Managers to define success criteria and interpret outcomes
- Work with Developers to specify events, telemetry, reporting needs, and data validation
- Coordinate with Project Managers on analysis milestones, dependencies, and data-risk reporting
- Escalate material data-quality concerns or inconclusive results when they affect acceptance, prioritization, or go/no-go decisions

---

## Security/Compliance Leads

### Role Summary
Security/Compliance Leads ensure that project decisions and implementations meet applicable security, privacy, and regulatory requirements. They coordinate reviews and track residual risk.

### Responsibilities
- Identify applicable security and compliance obligations
- Review designs, implementation changes, and operational controls
- Coordinate threat modeling, audits, and remediation
- Define evidence and acceptance requirements
- Track residual risk and exceptions

### Goals
- Prevent avoidable security and compliance failures
- Resolve risks within agreed timelines
- Maintain clear evidence and accountable decisions

### Typical Communication and Interactions
- Advise Product Managers on regulatory constraints and risk-based trade-offs
- Work with Developers on secure design, implementation, review findings, and remediation
- Coordinate with Project Managers on review schedules, blockers, dependencies, and risk reporting
- Escalate unresolved high-risk findings or policy exceptions through approved security and delivery governance

---

## Customer/Support Leads

### Role Summary
Customer/Support Leads represent customer and operational experience. They collect customer feedback, triage issues, and prepare support teams for new or changed products.

### Responsibilities
- Capture and prioritize customer feedback and recurring issues
- Triage incoming incidents and route technical inquiries
- Maintain support knowledge, runbooks, and release guidance
- Assess customer and operational impact
- Communicate known issues and mitigations

### Goals
- Improve customer satisfaction and issue resolution time
- Surface real-world needs and recurring problems
- Ensure releases do not create avoidable support disruption

### Typical Communication and Interactions
- Partner with Product Managers to provide customer evidence and recommend backlog priorities
- Work with Developers on diagnosis, reproduction, fixes, and validation
- Coordinate with Project Managers on customer-impact risks, release communications, and support readiness
- Escalate severe or widespread customer impact through incident, risk, and stakeholder channels

---

## How personas collaborate across the lifecycle

- **Initiation and planning:** Product Managers, UX/Design Leads, Data/Analytics Leads, and Customer/Support Leads clarify the problem and outcomes. Project Managers identify delivery dependencies and risks, and Security/Compliance and QA/Test Leads establish relevant constraints and quality approaches.
- **Execution:** Developers, UX/Design Leads, QA/Test Leads, and Security/Compliance Leads collaborate on implementation and validation. Product Managers confirm priorities and acceptance, while Project Managers maintain schedules and escalate cross-role blockers.
- **Release:** Release/Change Leads coordinate with Developers, QA/Test Leads, Security/Compliance Leads, Project Managers, and Customer/Support Leads to confirm readiness, communications, rollback, and support coverage.
- **Retrospective and improvement:** Product Managers and Data/Analytics Leads review outcomes, while the delivery team discusses quality, process, customer, security, and operational findings. Project Managers track follow-up actions and assign owners.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

