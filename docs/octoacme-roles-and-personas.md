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

## QA/Testing Lead

### Role Summary
QA/Testing Leads own test strategy and quality assurance throughout delivery. They define quality gates, coordinate testing activities, and provide evidence that releases meet agreed requirements.

### Responsibilities
- Define test scope, test plans, and quality gates
- Coordinate functional, integration, regression, and user-acceptance testing
- Facilitate defect triage and track quality risks
- Recommend release readiness based on test results and residual risk

### Goals
- Prevent defects from reaching customers
- Provide timely, actionable quality information
- Maintain a test approach that is repeatable and proportionate to risk

### Typical Communication
- Test plans and defect summaries
- Quality and release-readiness reports
- Participation in planning, defect triage, and release reviews

### Interactions with Existing Roles
- With **Developers**, QA/Testing Leads clarify testability, acceptance criteria, and defect priorities, and agree on fixes and validation.
- With **Product Managers**, they confirm whether outcomes meet expected behavior and raise customer-impact risks.
- With **Project Managers**, they report testing progress, dependencies, and schedule or release risks.

---

## Release/DevOps Manager

### Role Summary
Release/DevOps Managers coordinate safe, repeatable delivery from a prepared build into production. They own release plans and operational readiness across environments.

### Responsibilities
- Plan deployments, environment readiness, and release windows
- Maintain deployment, rollback, and operational handoff procedures
- Coordinate release approvals and communication
- Monitor releases and escalate operational issues

### Goals
- Deliver releases predictably with minimal downtime
- Provide clear rollback and recovery paths
- Ensure delivery teams and support owners are operationally ready

### Typical Communication
- Release plans and deployment checklists
- Environment and release-status updates
- Release go/no-go and incident handoffs

### Interactions with Existing Roles
- With **Developers**, they coordinate build quality, deployment configuration, and remediation of release issues.
- With **QA/Testing Leads**, they confirm that candidates satisfy quality gates and that environment testing is complete.
- With **Project Managers**, they align release timing, dependencies, stakeholder communication, and risk decisions.

---

## UX/Design Lead

### Role Summary
UX/Design Leads represent users in discovery, design, and delivery decisions. They create coherent experiences and validate that implementation meets usability goals.

### Responsibilities
- Facilitate discovery and translate needs into user flows and designs
- Maintain design-system and accessibility standards
- Conduct or coordinate usability validation
- Resolve design trade-offs with delivery constraints

### Goals
- Improve usability, accessibility, and task success
- Keep the product experience consistent
- Validate assumptions early and cheaply

### Typical Communication
- Prototypes, design reviews, and usability findings
- Design specifications and accessibility requirements
- Participation in discovery, planning, and acceptance reviews

### Interactions with Existing Roles
- With **Product Managers**, they turn problem statements and user research into validated design directions and aligned priorities.
- With **Developers**, they clarify specifications, review implementation fidelity, and agree on feasible technical trade-offs.
- With **QA/Testing Leads**, they define usability and accessibility acceptance criteria and review findings that affect the user experience.

---

## Business Stakeholder/Executive Sponsor

### Role Summary
Business Stakeholders and Executive Sponsors provide strategic direction, secure support, and make decisions that affect scope, funding, or organizational priorities.

### Responsibilities
- Confirm strategic alignment and desired outcomes
- Make or unblock decisions outside team authority
- Approve major scope, funding, or risk trade-offs
- Resolve escalations that require organizational authority

### Goals
- Keep investment aligned with business value
- Enable timely decisions and remove major blockers
- Maintain executive visibility and sponsorship

### Typical Communication
- Sponsor briefings and decision requests
- Steering or governance updates
- Major risk, milestone, and benefits reviews

### Interactions with Existing Roles
- With **Product Managers**, they align product outcomes, funding, and roadmap priorities.
- With **Project Managers**, they receive consolidated status and make or support decisions on scope, resources, and major risks.
- With delivery teams, they clarify organizational constraints and remove cross-team or policy blockers.

---

## Security/Compliance Lead

### Role Summary
Security/Compliance Leads define security, privacy, and regulatory requirements and guide teams to meet them throughout the project lifecycle.

### Responsibilities
- Define applicable control and compliance requirements
- Conduct or facilitate security and privacy assessments
- Review threat models, evidence, and residual risks
- Coordinate remediation and release compliance approvals

### Goals
- Reduce security, privacy, and compliance exposure
- Make compliance requirements visible and actionable
- Maintain auditable evidence for delivery decisions

### Typical Communication
- Risk assessments and control checklists
- Security findings and remediation plans
- Compliance and go/no-go reviews

### Interactions with Existing Roles
- With **Developers**, they clarify secure design requirements, review findings, and agree on remediation ownership and deadlines.
- With **QA/Testing Leads**, they align security testing and evidence with the test strategy.
- With **Project Managers**, they identify compliance dependencies and gate status for plans and releases.
- With **Business Stakeholders/Executive Sponsors**, they present residual risk and seek explicit acceptance when required.

---

## Customer Success/Support Lead

### Role Summary
Customer Success/Support Leads represent customer and operational experience. They bring support trends, adoption insight, and service readiness into planning and delivery.

### Responsibilities
- Communicate customer needs, trends, and escalation themes
- Plan support readiness, documentation, training, and communications
- Coordinate customer rollout and feedback
- Provide operational handoff and post-release insight

### Goals
- Reduce customer friction during rollout
- Improve adoption and supportability
- Feed real customer outcomes back into prioritization

### Typical Communication
- Customer and support insights
- Rollout plans and support-readiness updates
- Post-release feedback and escalation reviews

### Interactions with Existing Roles
- With **Product Managers**, they contribute customer evidence and help validate priorities and success measures.
- With **QA/Testing Leads**, they identify likely support scenarios and review release-readiness and documentation.
- With **Project Managers**, they coordinate rollout dependencies, communication, training, and support coverage.
- With **Release/DevOps Managers**, they confirm support and monitoring arrangements for production changes.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

