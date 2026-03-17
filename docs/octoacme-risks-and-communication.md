# OctoAcme — Risk Management & Communication

## Purpose
Explain how to identify, manage, and communicate risks and dependencies.

## Risk Register
Maintain a simple table with:
- ID
- Description
- Impact (High/Med/Low)
- Likelihood (High/Med/Low)
- Owner
- Mitigation plan
- Status

## Risk Lifecycle
- Identify: during planning and ongoing execution
- Assess: estimate impact and likelihood
- Mitigate: reduced via actions, contingency plans
- Monitor: review at weekly syncs and update status

## Stakeholder Communication
- Identify stakeholder groups and communication needs (e.g., engineering, sales, support)
- Provide regular updates (weekly or milestone-based)
- Use a single source of truth (project README or release doc) for status

## Communication Templates
Weekly Status Template:
- Progress this week:
- Next steps:
- Risks & blockers:
- Ask / decisions needed:

Incident Communication
- Triage summary
- Actions being taken
- Expected timeline
- Post-incident blameless retrospective scheduled

## Escalation Paths
- Team-level -> PM -> Product Lead -> Sponsor
- For security incidents, follow the security incident runbook and notify Security on-call

## Project Risk Escalation Path Checklist

Use this checklist when a risk materializes or is at risk of becoming a blocker. Each step maps to a role owner to ensure clear accountability.

### Level 1 — Team Triage
- [ ] **Owner: Developer / QA / DevOps / UX Lead** — Risk identified and described in the risk register (ID, description, impact, likelihood)
- [ ] **Owner: Developer / QA** — Initial mitigation steps attempted or documented
- [ ] **Owner: Stakeholder Coordinator** — Relevant stakeholder groups notified if the risk affects their area
- [ ] Outcome: resolved at team level OR escalated to Level 2

### Level 2 — Project Manager Escalation
- [ ] **Owner: Project Manager (PM)** — Risk reviewed in weekly sync; impact and likelihood re-assessed
- [ ] **Owner: PM** — Mitigation plan updated; dependencies and blockers identified
- [ ] **Owner: DevOps / Release Engineer** — Deployment or infrastructure risks assessed for release impact
- [ ] **Owner: Data Analyst** — Metrics impact evaluated if the risk affects KPIs or instrumentation
- [ ] **Owner: PM** — Communication sent to affected stakeholders via Stakeholder Coordinator
- [ ] Outcome: resolved at PM level OR escalated to Level 3

### Level 3 — Product Lead / Sponsor Escalation
- [ ] **Owner: PM** — Formal escalation document prepared (risk summary, impact, options, recommendation)
- [ ] **Owner: Product Manager (PdM)** — Backlog and roadmap impacts assessed
- [ ] **Owner: External Consultant** (if applicable) — Specialist input requested for high-complexity risks
- [ ] **Owner: Sponsor / Product Lead** — Decision made and communicated to project team
- [ ] **Owner: PM** — Risk register updated with decision, owner, and resolution timeline
- [ ] Outcome: resolution plan in place with named owner and target date

### Special Cases
- **Security incident**: follow the security incident runbook immediately; notify Security on-call; PM informed in parallel.
- **UX / Usability risk**: UX Lead documents impact; escalated to PdM if user-facing release is at risk.
- **Data / Metrics risk**: Data Analyst flags to PM; PdM decides whether to delay release or ship with known gap.
