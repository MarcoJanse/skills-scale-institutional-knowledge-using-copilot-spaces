# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. Assign roles according to project needs; on smaller projects, one person may cover multiple roles. Make ownership and decision authority explicit so responsibilities do not fall between roles or overlap without agreement.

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

## QA/Testing Leads

### Role Summary
QA/Testing Leads coordinate the test approach and provide visibility into whether the product meets acceptance criteria and agreed quality expectations. They partner with Developers, who remain responsible for building and maintaining tests for their work.

### Responsibilities
- Develop and communicate the test strategy, including appropriate unit, integration, end-to-end, and manual testing
- Coordinate test planning, acceptance validation, and defect triage
- Make test coverage, quality risks, and readiness evidence visible to the team
- Identify quality gaps and recommend practical mitigations

### Goals
- Detect important defects early and provide confidence in acceptance and release readiness
- Ensure testing is proportionate to project risks and critical user flows

### Typical Communication
- Test plans, defect reports, and quality updates
- QA coordination during planning, review, and release readiness

### Interactions with Existing Roles
- Work with Product Managers to understand acceptance criteria and intended user outcomes
- Coordinate with Developers on testability, test coverage, defect reproduction, and fixes
- Align with Project Managers on QA dependencies, schedule, and readiness risks
- Partner with Release Managers on validation evidence and outstanding quality concerns

---

## Release Managers

### Role Summary
Release Managers coordinate release readiness and execution, ensuring that the team has a clear schedule, checklist, communication plan, and rollback or mitigation approach. The role coordinates deployment rather than replacing engineering ownership of deployment systems or incident response.

### Responsibilities
- Coordinate release scope, readiness reviews, and deployment timing
- Track prerequisites such as merged work, passing CI and security scans, release notes, and smoke tests
- Confirm rollback or mitigation plans and post-deployment verification arrangements
- Coordinate release communications and capture follow-up actions

### Goals
- Make releases predictable, observable, and appropriately risk-managed
- Ensure stakeholders and support teams know what is changing and when

### Typical Communication
- Release plans, readiness checklists, notes, and deployment updates
- Coordination with delivery teams before and after deployment

### Interactions with Existing Roles
- Work with Project Managers on milestones, dependencies, risks, and stakeholder updates
- Coordinate with Developers on implementation readiness, deployment needs, and rollback details
- Work with QA/Testing Leads on smoke tests and acceptance evidence
- Align with Product Managers on release scope, customer impact, and launch messaging
- Coordinate with Customer/Support Leads on support readiness and known issues

---

## UX/Design

### Role Summary
UX/Design roles shape user research, interaction and visual design, and usability validation so that solutions address customer needs and remain usable and consistent.

### Responsibilities
- Conduct or synthesize user research and translate findings into design recommendations
- Create and validate user flows, prototypes, and interface designs
- Identify usability and accessibility considerations
- Maintain alignment with applicable design systems and document design decisions

### Goals
- Deliver clear, accessible experiences that solve validated user problems
- Reduce usability risk through feedback and testing before and during implementation

### Typical Communication
- Research findings, design artifacts, prototypes, and review sessions
- Ongoing design collaboration during refinement and implementation

### Interactions with Existing Roles
- Partner with Product Managers to understand customer needs, outcomes, and priorities
- Collaborate with Developers on feasibility, implementation details, and design trade-offs
- Work with QA/Testing Leads to include usability and accessibility considerations in validation
- Share findings with Project Managers and stakeholders when they affect scope, timing, or decisions

---

## Security Leads

### Role Summary
Security Leads help teams identify security requirements and risks and coordinate appropriate review and remediation. They advise and enable delivery teams; they do not replace the organization's security incident response process or designated security authority.

### Responsibilities
- Identify relevant security requirements, threat areas, and risk controls
- Coordinate security reviews and vulnerability triage with appropriate specialists
- Advise on secure design and implementation and track remediation plans
- Communicate security risks and escalation needs through established channels

### Goals
- Address security risks early and make residual risks and mitigations visible
- Ensure security work is incorporated into planning, testing, and release decisions

### Typical Communication
- Security requirements, review findings, and remediation tracking
- Risk and incident coordination through approved security channels

### Interactions with Existing Roles
- Work with Developers on secure implementation and remediation
- Coordinate with QA/Testing Leads on security testing and verification
- Partner with Project Managers to track security dependencies, escalations, and remediation timelines
- Advise Product Managers and Release Managers on security-related trade-offs and readiness; escalate incidents using the security incident runbook

---

## Data/Analytics Owners

### Role Summary
Data/Analytics Owners define how project outcomes will be measured and help ensure that useful, appropriately governed data is available for evaluation.

### Responsibilities
- Translate product success metrics into measurement plans and reporting needs
- Define instrumentation and data-quality requirements with the delivery team
- Analyze results and communicate trends, limitations, and experiment findings
- Identify privacy, governance, and interpretation considerations and seek relevant review

### Goals
- Provide trustworthy evidence about product usage and project outcomes
- Help teams learn and make informed decisions after delivery

### Typical Communication
- Metric definitions, dashboards, analysis, and experiment readouts
- Measurement planning with product and engineering during discovery and delivery

### Interactions with Existing Roles
- Partner with Product Managers to define success measures and interpret outcomes
- Collaborate with Developers on instrumentation, event definitions, and telemetry implementation
- Coordinate with Project Managers on reporting cadence, evidence, and decision needs
- Work with UX/Design on user-research and usability signals where appropriate

---

## Customer/Support Leads

### Role Summary
Customer/Support Leads represent customer-facing and operational support needs throughout delivery, helping teams prepare users and support staff for changes and feed customer feedback into product decisions.

### Responsibilities
- Surface customer questions, pain points, and relevant feedback
- Identify support-readiness needs, including documentation, training, and known issues
- Coordinate support input to release planning and customer communications
- Help route reported issues to the appropriate delivery and triage owners

### Goals
- Make changes understandable and supportable for customers and frontline teams
- Ensure customer feedback and operational issues inform ongoing improvements

### Typical Communication
- Support-readiness reviews, customer feedback summaries, and release briefs
- Coordination with Product Managers and delivery teams on recurring issues

### Interactions with Existing Roles
- Share user needs and feedback with Product Managers to inform prioritization and roadmap decisions
- Coordinate with Project Managers and Release Managers on communications, timing, and readiness
- Work with Developers and QA/Testing Leads to reproduce issues, clarify known limitations, and share verified fixes
- Consult UX/Design on usability issues and customer-facing guidance

---

## Stakeholders/Sponsors

### Role Summary
Stakeholders provide relevant expertise, constraints, feedback, or approvals. A Sponsor is the accountable senior stakeholder who champions the initiative and makes or secures strategic decisions and resources within their authority.

### Responsibilities
- Clarify business context, constraints, and expected benefits
- Provide timely feedback and decisions at agreed review or decision gates
- Help resolve escalated priority, resource, or cross-team issues within their authority
- Support alignment with affected groups and communicate material changes

### Goals
- Ensure the initiative remains aligned with organizational priorities and delivers intended value
- Enable timely decisions while respecting the responsibilities of the delivery team

### Typical Communication
- Milestone and decision reviews, status updates, and escalations
- Product and Project Manager coordination on outcomes, risks, and trade-offs

### Interactions with Existing Roles
- Work with Product Managers on desired outcomes, priority, and product trade-offs
- Work with Project Managers on schedule, resource constraints, dependencies, and escalations
- Provide subject-matter input to Developers, QA/Testing Leads, UX/Design, Security Leads, and Data/Analytics Owners when needed
- Make decisions or approvals at agreed gates without taking over day-to-day delivery ownership

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Treat roles as adaptable to project size and context; explicitly assign decision-making authority and handoffs for each project.
