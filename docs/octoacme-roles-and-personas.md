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

## QA / Testing

### Role Summary
QA and Testing engineers validate that features meet acceptance criteria, quality standards, and user expectations before release.

### Responsibilities
- Design and execute test plans (functional, regression, exploratory)
- Define and maintain acceptance criteria alongside Product Managers
- Report and track defects through resolution
- Automate test suites for repeatable coverage
- Sign off on releases from a quality perspective

### Goals
- Ensure every release meets quality and usability standards
- Reduce escaped defects reaching production
- Promote a culture of quality across the team

### Typical Communication
- Sprint ceremonies (planning, review, retrospectives)
- Defect reports and test summary docs
- Collaboration with Developers on testability and DevOps on CI pipelines

---

## UX Lead

### Role Summary
The UX Lead owns the user experience strategy and ensures that product decisions are grounded in real user needs and translate into intuitive, accessible interfaces.

### Responsibilities
- Own user experience strategy and design direction across the product
- Conduct user research (interviews, usability studies, surveys) to surface insights
- Review and critique prototypes and designs for usability and consistency
- Ensure design patterns align with accessibility standards
- Collaborate with Product Managers to translate user needs into requirements
- Work with Developers to verify that implemented features match design intent

### Goals
- Deliver experiences that are intuitive, inclusive, and satisfying for users
- Reduce friction and support calls through proactive usability improvements
- Maintain a consistent design language across the product

### Typical Communication
- Design reviews and prototype walkthroughs with the product and engineering team
- User research reports shared with Product Managers and Stakeholders
- Feedback loops with Developers and QA during implementation and testing

### Interactions with Other Roles
- **Product Manager**: aligns UX priorities with product roadmap and success metrics
- **Developers**: reviews implementation fidelity against design specs; provides detailed handoff assets
- **QA / Testing**: flags UX acceptance criteria for exploratory and usability testing
- **Stakeholders**: presents research findings and design rationale for informed decision-making

---

## DevOps / Release Engineer

### Role Summary
The DevOps/Release Engineer ensures that software is built, tested, and deployed reliably and efficiently. They are the custodians of the CI/CD pipeline, infrastructure, and production health.

### Responsibilities
- Design, build, and maintain CI/CD pipelines for automated testing and deployment
- Manage infrastructure as code (IaC) and cloud resource provisioning
- Coordinate release scheduling and rollout strategies (canary, blue-green, etc.)
- Monitor system health and respond to production incidents
- Establish observability standards (logging, metrics, alerting)
- Work with Developers and QA to ensure deployments are automated, repeatable, and safe

### Goals
- Achieve fast, reliable, and low-risk deployments
- Minimize mean time to recovery (MTTR) for production incidents
- Continuously improve deployment frequency and pipeline stability

### Typical Communication
- Release notes and deployment runbooks
- Incident reports and post-mortems
- Sync with Developers and QA during sprint cycles for pipeline and environment needs

### Interactions with Other Roles
- **Developers**: provides tooling guidance, reviews code for deployment readiness, manages branching strategies
- **QA / Testing**: coordinates environment provisioning for test runs; integrates automated test gates into pipelines
- **Project Manager (PM)**: communicates release schedules, deployment risks, and production issues
- **Product Manager**: aligns on release cadence and feature flag strategies

---

## Data Analyst

### Role Summary
The Data Analyst defines, tracks, and surfaces the metrics that guide product and business decisions. They transform raw data into actionable insight for the team.

### Responsibilities
- Define and document key product and business metrics in collaboration with Product Managers
- Build and maintain dashboards and reports for project and product health
- Conduct user behavior analysis to identify trends, drop-offs, and opportunities
- Instrument tracking requirements alongside Developers
- Prepare data summaries for stakeholder reviews and decision gates

### Goals
- Enable data-driven decision-making at every stage of the project lifecycle
- Surface early signals of success or risk from product usage data
- Ensure metrics are consistently defined, measured, and understood across the team

### Typical Communication
- Metrics reviews during sprint or milestone retrospectives
- Dashboard walkthroughs with Product Managers and Stakeholders
- Instrumentation requirements shared with Developers

### Interactions with Other Roles
- **Product Manager**: collaborates to define success metrics and OKRs; provides data to support prioritization decisions
- **Developers**: specifies instrumentation and event tracking requirements
- **Stakeholders**: delivers periodic data summaries and insight reports
- **Project Manager (PM)**: supports reporting on project KPIs and delivery velocity

---

## Stakeholder Coordinator

### Role Summary
The Stakeholder Coordinator is the central point of contact for key business stakeholders. They ensure requirements and feedback are captured accurately and that the team and stakeholders stay aligned throughout the project.

### Responsibilities
- Maintain the stakeholder register and map communication needs for each group
- Compile, consolidate, and clarify requirements and feedback from stakeholder groups
- Coordinate stakeholder review sessions, demos, and sign-off checkpoints
- Track open questions and decisions requiring stakeholder input
- Ensure stakeholder communications are consistent, timely, and actionable

### Goals
- Eliminate gaps between stakeholder expectations and project deliverables
- Reduce friction in stakeholder communication and approvals
- Ensure all relevant stakeholder voices are represented in project decisions

### Typical Communication
- Stakeholder briefings and review meeting facilitation
- Requirements consolidation documents and feedback logs
- Escalation to Project Manager when stakeholder alignment is at risk

### Interactions with Other Roles
- **Project Manager (PM)**: acts as the PM's primary liaison to stakeholder groups; escalates blockers and decisions
- **Product Manager**: routes stakeholder requirements and feedback into roadmap and backlog discussions
- **Developers**: communicates stakeholder context for features requiring business process understanding
- **UX Lead**: arranges stakeholder participation in user research and design reviews

---

## External Consultant

### Role Summary
The External Consultant provides specialized expertise that the core team may not have in-house. They are engaged for scoped engagements such as architecture reviews, security audits, process improvements, or domain-specific analysis.

### Responsibilities
- Provide expert analysis, recommendations, and best practices within their specialty area
- Review existing processes, architecture, or deliverables and identify improvement opportunities
- Produce clearly scoped deliverables (reports, assessments, proof-of-concept implementations)
- Transfer knowledge to the internal team to reduce ongoing dependency on external support
- Coordinate with the Project Manager on engagement scope, timeline, and deliverables

### Goals
- Deliver high-value, actionable recommendations within the agreed engagement scope
- Enable the internal team to sustain improvements after the engagement ends
- Avoid introducing dependencies or technical debt through prescribed solutions

### Typical Communication
- Kickoff and scoping meetings with PM and relevant technical leads
- Interim findings and final recommendation reports
- Knowledge transfer sessions with Developers, DevOps, or other relevant roles

### Interactions with Other Roles
- **Project Manager (PM)**: primary point of coordination for scope, schedule, and deliverable acceptance
- **Developers / DevOps**: collaborates on technical recommendations and implementation guidance
- **Product Manager**: aligns specialist recommendations with product strategy and priorities
- **Stakeholders**: presents findings and recommendations for awareness and decision input

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- When assigning ownership in risk registers, checklists, or decision gates, reference the role name from this document to maintain consistency across project documentation.

