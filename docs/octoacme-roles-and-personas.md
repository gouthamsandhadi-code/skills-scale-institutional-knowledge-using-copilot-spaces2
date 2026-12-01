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

## QA Lead / Test Manager

### Role Summary
The QA Lead owns the test strategy and ensures that quality criteria are planned, measurable, and validated before release.

### Responsibilities
- Define the test strategy, test coverage approach, and quality risks
- Coordinate test planning and execution with developers and QA/Testing roles
- Clarify acceptance criteria and validate the Definition of Done
- Review defects, testing evidence, and release readiness
- Recommend quality improvements and additional risk-based testing

### Goals
- Prevent defects and provide confidence in releases
- Maintain appropriate test coverage across unit, integration, end-to-end, and manual testing
- Make quality risks visible early

### Typical Communication and Interactions
- Partners with Product Managers to turn product outcomes and acceptance criteria into testable requirements
- Works with Project Managers to plan testing activities and dependencies
- Collaborates with Developers on testability, defect resolution, and automated coverage
- Coordinates with the Release Manager on release verification and known-quality risks

---

## Scrum Master / Delivery Facilitator

### Role Summary
The Scrum Master or Delivery Facilitator helps the delivery team sustain an effective, predictable flow of work and continuously improve its practices.

### Responsibilities
- Facilitate standups, planning, reviews, and retrospectives
- Identify and help remove team-level impediments
- Encourage healthy prioritization, collaboration, and psychological safety
- Help the team improve process, flow, and delivery practices
- Escalate persistent cross-team dependencies when team-level resolution is insufficient

### Goals
- Reduce avoidable delivery friction and unplanned interruptions
- Improve team predictability and continuous improvement
- Ensure ceremonies support decisions rather than becoming process overhead

### Typical Communication and Interactions
- Works with Project Managers to distinguish team facilitation from schedule, risk, and dependency management
- Supports Product Managers and Developers by keeping refinement, planning, and review discussions focused
- Coordinates with the QA Lead to ensure quality activities and blockers are visible
- Escalates cross-team or organizational impediments through the established project communication path

---

## UX / Design Lead

### Role Summary
The UX / Design Lead represents customer needs in interaction and visual design decisions and ensures proposed solutions are usable and accessible.

### Responsibilities
- Define user flows, wireframes, prototypes, and design standards
- Validate designs through research, usability testing, and accessibility review
- Translate customer and product needs into clear design specifications
- Review implementation for fidelity, usability, and edge cases

### Goals
- Improve usability, accessibility, and customer satisfaction
- Reduce rework caused by unclear or infeasible designs
- Maintain a consistent, evidence-informed experience

### Typical Communication and Interactions
- Partners with Product Managers to align design outcomes with customer and business goals
- Collaborates with Developers on implementation feasibility and design-system constraints
- Works with the QA Lead to define usability and accessibility acceptance criteria
- Shares research findings and design decisions with stakeholders through Product and Project Managers

---

## Security Lead

### Role Summary
The Security Lead defines security requirements and helps the team identify, prioritize, and address security risks throughout delivery.

### Responsibilities
- Provide threat modeling and secure-design guidance
- Define relevant security controls and compliance expectations
- Review security findings and advise on risk severity and remediation
- Coordinate security scanning, incident response, and escalation procedures

### Goals
- Reduce security risk without unnecessarily blocking delivery
- Ensure security requirements are incorporated early
- Improve security ownership and incident readiness

### Typical Communication and Interactions
- Advises Product Managers on security trade-offs and release constraints
- Works with Developers to address vulnerabilities and incorporate secure practices
- Coordinates with the QA Lead on security test coverage and verification
- Supports the Release Manager with security checks, rollback decisions, and incident communication
- Escalates critical findings to the Project Manager and the applicable security incident process

---

## Release Manager / Deployment Owner

### Role Summary
The Release Manager or Deployment Owner coordinates production readiness and owns the execution of an agreed release process.

### Responsibilities
- Validate pre-release requirements and deployment prerequisites
- Coordinate staging and production deployment activities
- Run or supervise post-deployment verification
- Maintain release notes, rollback plans, and release communication
- Coordinate incident response or rollback with delivery and operations roles

### Goals
- Make releases repeatable and observable
- Minimize deployment risk and recovery time
- Ensure stakeholders and support teams receive timely, accurate information

### Typical Communication and Interactions
- Partners with Project Managers on release scheduling, dependencies, and status
- Confirms with Product Managers whether release scope and migration implications are understood
- Works with Developers and the QA Lead on merged changes, test evidence, and smoke tests
- Coordinates with the Security Lead on security prerequisites and exception handling
- Communicates release and rollback status to stakeholders and support teams

---

## Business Analyst / Requirements Lead

### Role Summary
The Business Analyst or Requirements Lead clarifies scope and requirements, traces decisions to outcomes, and helps delivery teams interpret stakeholder needs.

### Responsibilities
- Gather and refine stakeholder requirements and business rules
- Create requirement and acceptance-criteria documentation
- Trace requirements to success metrics and planned delivery work
- Facilitate requirement validation and manage clarifications
- Identify requirement ambiguities, gaps, and cross-functional impacts

### Goals
- Increase shared understanding of scope and expected outcomes
- Reduce rework caused by unclear or conflicting requirements
- Maintain traceability between business needs and delivered increments

### Typical Communication and Interactions
- Partners with Product Managers on scope, priorities, and success measures
- Works with Developers and QA Leads to refine testable requirements
- Provides clarifications to Project Managers for planning and dependency analysis
- Coordinates with UX / Design Leads and stakeholder liaisons on user needs and process changes

---

## Stakeholder Liaison / Change Manager

### Role Summary
The Stakeholder Liaison or Change Manager manages stakeholder alignment, organizational impact, adoption, and feedback outside the core delivery team.

### Responsibilities
- Identify stakeholder groups and their communication and training needs
- Coordinate readiness, adoption, and change-management activities
- Consolidate stakeholder feedback and communicate it to delivery leadership
- Support rollout announcements and post-release feedback collection
- Identify organizational or operational impacts that affect implementation

### Goals
- Improve stakeholder alignment and adoption
- Surface concerns early and reduce surprise impacts
- Ensure operational teams are prepared for delivered changes

### Typical Communication and Interactions
- Works with Product Managers to clarify the value, scope, and expected outcomes of a change
- Works with Project Managers on stakeholder plans, decisions, and escalation paths
- Coordinates with the Release Manager on announcements, enablement, and rollout timing
- Shares stakeholder concerns with the UX / Design Lead and Business Analyst / Requirements Lead
- Escalates unresolved adoption or support risks through the project governance path

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Adopt personas only when they provide clear, distinct ownership; avoid assigning overlapping responsibilities without an explicit decision boundary.

