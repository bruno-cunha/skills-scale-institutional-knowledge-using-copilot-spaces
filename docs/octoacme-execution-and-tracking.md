# OctoAcme — Execution & Tracking

## Purpose
Guidance for managing day-to-day execution and tracking progress toward project milestones.

## Team Rhythm
- Daily standups (15 min) — focus on progress, blockers, dependencies
- Weekly delivery sync — show progress, updates, and flagged risks
- Demo/Review at the end of each sprint or milestone

## Workflows
- Use the project board (e.g., GitHub Projects) with columns: Backlog, Ready, In Progress, In Review, QA, Done
- Pull Request workflow:
  - Small PRs (<= 400 lines when possible)
  - Include issue link and acceptance criteria in PR description
  - Run automated tests and linting in CI before requesting review
  - Require at least one approval before merging (or team-defined policy)

## Quality & Testing
- Unit tests for new logic
- Integration tests where applicable
- End-to-end smoke tests for critical flows before release
- Security scanning in CI
- Manual QA for feature acceptance when needed

## Reporting & Metrics
- Track velocity and burndown
- Monitor success metrics identified in the Project One-pager
- Use dashboards for key signals (errors, latency, usage)

## Blocker Escalation
- Level 1: Team-level triage in daily standup
- Level 2: PM escalates to Product Lead and dependent teams
- Level 3: Sponsor-level escalation for business-impacting issues

## Execution Checklist
- [ ] Branching and PR conventions documented in repo
- [ ] CI configured for tests and lint
- [ ] Regular demos scheduled
- [ ] Risk register updated weekly

### Success Metric Definitions

Success metrics must be defined before execution begins and tracked throughout the project. Each metric should be linked to a role owner who is accountable for measurement and reporting.

| Metric | Description | Role Owner |
|---|---|---|
| Sprint velocity | Story points completed per sprint vs. planned | Project Manager (PM) |
| Deployment frequency | Number of successful deployments per sprint/week | DevOps / Release Engineer |
| Defect escape rate | Defects found in production vs. caught in QA | QA / Testing |
| User task success rate | % of users completing key flows without errors (from usability studies) | UX Lead |
| Feature adoption rate | % of target users actively using a released feature | Data Analyst |
| Stakeholder satisfaction | Stakeholder-reported alignment and satisfaction (survey or feedback) | Stakeholder Coordinator |
| Time to recovery (MTTR) | Average time to restore service after a production incident | DevOps / Release Engineer |
| Test coverage | % of code covered by automated tests | Developers |
| Backlog health | % of backlog items with clear acceptance criteria | Product Manager (PdM) |

#### Checklist: Success Metrics Readiness
- [ ] **PM**: Success metrics reviewed and agreed upon at project kickoff
- [ ] **PdM**: Each metric tied to a project goal or OKR from the Project One-pager
- [ ] **Data Analyst**: Instrumentation and data collection in place before first release
- [ ] **DevOps / Release Engineer**: Deployment and incident metrics tracked in monitoring dashboards
- [ ] **QA / Testing**: Acceptance criteria include measurable quality thresholds
- [ ] **UX Lead**: Usability success criteria defined and incorporated into UX acceptance criteria
- [ ] **PM**: Metrics reviewed at every sprint retrospective and milestone review
- [ ] **Stakeholder Coordinator**: Metrics summaries included in stakeholder updates
