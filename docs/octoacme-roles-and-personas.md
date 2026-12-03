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
Release Managers coordinate the readiness and delivery of a release, ensuring that deployment, verification, communication, and rollback plans are aligned. This role may be combined with another role on smaller projects, provided ownership is explicit.

### Responsibilities
- Coordinate release scope, readiness reviews, deployment windows, and go/no-go inputs
- Confirm that required acceptance criteria, CI checks, security reviews, release notes, and smoke tests are accounted for
- Coordinate deployment, post-deployment verification, and rollback or mitigation planning
- Communicate release timing, status, and outcomes to affected teams and stakeholders

### Goals
- Deliver predictable releases with controlled risk
- Ensure teams know their release responsibilities and handoffs
- Make deployment outcomes observable and supportable

### Typical Communication
- Release readiness reviews and deployment coordination
- Release plans, checklists, notes, and status updates
- Incident and escalation channels during deployment

### Interactions with Existing Roles
- Partners with the Project Manager to align release dates, dependencies, risks, and stakeholder updates
- Works with the Product Manager to confirm release scope and intended outcomes
- Coordinates with Developers and QA/Testing on completion, test evidence, smoke tests, and fixes
- Confirms operational handoff and customer support readiness with Support / Operations
- Consults the Security Lead on required security reviews or deployment controls

---

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or Delivery Facilitators help the delivery team work effectively by facilitating agreed ceremonies, surfacing impediments, and supporting continuous improvement. They facilitate the process; they do not replace the Project Manager's accountability for project plans, risks, or stakeholder reporting.

### Responsibilities
- Facilitate team ceremonies such as planning, standups, reviews, and retrospectives as agreed by the team
- Help identify and remove impediments or route them to the person who can resolve them
- Support clear working agreements, flow, and continuous improvement
- Encourage visibility of work, dependencies, and action items without taking ownership away from delivery roles

### Goals
- Improve collaboration and sustainable delivery flow
- Make blockers and improvement actions visible and actionable
- Help the team inspect and adapt its ways of working

### Typical Communication
- Team ceremonies and working sessions
- Impediment and action-item follow-ups
- Coordination with project and product leads on process or delivery concerns

### Interactions with Existing Roles
- Works with Developers and QA/Testing to surface blockers, balance flow, and improve team practices
- Partners with the Product Manager to support backlog readiness and effective refinement, while the Product Manager retains prioritization ownership
- Coordinates with the Project Manager on cross-team dependencies and delivery risks, while the Project Manager retains plan and reporting ownership
- Helps the team track retrospective actions and involves the relevant owners in follow-up

---

## UX / Design Leads

### Role Summary
UX / Design Leads shape user experiences and interaction patterns so that solutions are usable, accessible, and aligned with user needs and product goals.

### Responsibilities
- Research user needs and define user journeys, flows, and interaction designs
- Maintain design consistency and consider accessibility and usability requirements
- Validate designs through feedback, prototypes, or usability testing
- Provide implementation guidance and clarify design intent during delivery

### Goals
- Make product experiences useful, understandable, and accessible
- Identify usability risks early enough to inform scope and design decisions
- Keep delivered behavior aligned with validated user needs

### Typical Communication
- Design reviews, research readouts, and prototype walkthroughs
- Design specifications and handoff discussions with Developers
- Usability and acceptance discussions with Product Managers and QA/Testing

### Interactions with Existing Roles
- Partners with the Product Manager to connect user needs, product outcomes, and backlog priorities; the Product Manager owns product prioritization
- Collaborates with Developers on feasibility, design trade-offs, and implementation details
- Works with QA/Testing to make usability and accessibility expectations testable
- Engages stakeholders and users for feedback, with the Project Manager helping coordinate participation when needed

---

## Business / Domain Analysts

### Role Summary
Business / Domain Analysts clarify business processes and stakeholder needs, translating them into requirements and examples that the delivery team can understand and validate.

### Responsibilities
- Elicit and document business needs, workflows, rules, assumptions, and constraints
- Break down requirements and clarify edge cases with stakeholders and the team
- Support traceability from business needs to backlog items and acceptance criteria
- Help validate that delivered behavior addresses the agreed business need

### Goals
- Reduce ambiguity and rework caused by incomplete or conflicting requirements
- Ensure business rules and operational context are represented in delivery decisions
- Support shared understanding across stakeholders and the delivery team

### Typical Communication
- Stakeholder interviews and process-mapping sessions
- Requirement reviews and backlog refinement
- Examples, decision records, and acceptance-criteria discussions

### Interactions with Existing Roles
- Works with the Product Manager to clarify outcomes and requirements; the Product Manager retains ownership of product scope and prioritization
- Coordinates with the Project Manager on scope questions, dependencies, and stakeholder availability
- Partners with Developers and QA/Testing to clarify requirements, edge cases, and test scenarios
- Checks business interpretation and proposed outcomes with relevant stakeholders

---

## Security Leads

### Role Summary
Security Leads help teams identify and address security requirements and risks throughout design, implementation, testing, and release. They coordinate with the appropriate security function and follow the organization's incident processes.

### Responsibilities
- Identify applicable security requirements, threat considerations, and review needs
- Advise teams on secure design and implementation practices
- Coordinate security assessments and track findings through resolution or documented risk decisions
- Help ensure security considerations are included in release readiness and incident preparation

### Goals
- Identify security risks early and ensure they have accountable owners
- Integrate security into delivery without leaving controls to the end of the project
- Support safe releases and appropriate escalation of security concerns

### Typical Communication
- Design and threat-model reviews
- Security assessment findings and remediation tracking
- Coordination with Security on-call or incident response channels when required

### Interactions with Existing Roles
- Advises Developers on secure implementation and resolution of security findings
- Works with QA/Testing to include relevant security scenarios in validation
- Coordinates with the Release Manager on security gates or deployment controls
- Partners with the Project Manager to record security risks, owners, mitigations, and escalations
- Consults the Product Manager on security implications that affect scope or customer outcomes; security incidents follow the security incident runbook

---

## Technical Writers / Documentation Leads

### Role Summary
Technical Writers or Documentation Leads create and maintain clear user-facing, technical, and operational documentation so teams and customers can understand and use delivered capabilities.

### Responsibilities
- Identify documentation needs and keep relevant content accurate and accessible
- Prepare user guides, operational instructions, and release documentation as appropriate
- Coordinate reviews with subject-matter experts and track documentation changes with product changes
- Help make process knowledge discoverable and maintainable

### Goals
- Give users and internal teams reliable guidance
- Reduce confusion and support burden caused by missing or outdated documentation
- Ensure documentation is ready alongside the changes it describes

### Typical Communication
- Documentation reviews and subject-matter interviews
- Drafts, content change requests, and release-note coordination
- Collaboration in planning and release readiness activities

### Interactions with Existing Roles
- Works with Product Managers and stakeholders to confirm audience, user needs, and expected behavior
- Partners with Developers and QA/Testing to verify technical details and changed behavior
- Coordinates with the Release Manager on release notes, timing, and publication
- Aligns documentation tasks and dependencies with the Project Manager's plan

---

## Support / Operations Leads

### Role Summary
Support / Operations Leads represent the needs of teams that operate, support, and respond to customer issues for delivered services. They help ensure solutions can be monitored, supported, and recovered.

### Responsibilities
- Identify operational readiness, supportability, monitoring, and runbook needs
- Prepare support teams for changes, including known issues and escalation routes
- Provide feedback from incidents and customer support trends to inform improvement
- Participate in launch readiness and post-deployment verification as appropriate

### Goals
- Make services supportable and operationally resilient
- Reduce time to detect, communicate, and resolve customer-impacting issues
- Ensure support teams understand changes and where to escalate concerns

### Typical Communication
- Operational readiness reviews and handoff sessions
- Runbooks, dashboards, support notes, and incident channels
- Feedback loops with Product Managers and delivery teams

### Interactions with Existing Roles
- Works with the Release Manager on launch readiness, deployment communications, verification, and rollback coordination
- Collaborates with Developers and QA/Testing on diagnostics, monitoring, acceptance, and operational test coverage
- Shares customer issues and operational feedback with the Product Manager to inform priorities and success measures
- Coordinates with the Project Manager on readiness risks, dependencies, and stakeholder communication

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Projects may combine responsibilities when appropriate, but should name an accountable owner for each responsibility and make handoffs and escalation paths clear.
