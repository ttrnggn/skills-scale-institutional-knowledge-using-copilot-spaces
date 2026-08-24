# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Core Roles

### Developers

#### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

#### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

#### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

#### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

### Product Managers

#### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

#### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

#### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

#### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

### Project Managers

#### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

#### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

#### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

#### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Supporting Roles

### QA/Testing Lead

#### Role Summary
QA/Testing Leads own the quality strategy, define testing approaches, and validate features meet acceptance criteria and quality standards before release.

#### Responsibilities
- Define testing strategy and QA approach aligned with Definition of Done
- Lead acceptance testing and validate against acceptance criteria
- Manage test environments and test data
- Coordinate security scanning and compliance validation
- Report quality metrics and test coverage to the team
- Create and maintain test plans and automation frameworks
- Identify and track defects and quality risks

#### Goals
- Ensure features meet quality standards before release
- Reduce post-release defects and rework
- Enable confidence in rollback procedures
- Maintain high test coverage and automation

#### Interactions
- Works with Developers on test automation and coverage
- Collaborates with Product Managers on acceptance criteria clarity
- Reports quality metrics to Project Manager for risk assessment
- Participates in pre-release and deployment checklists
- Coordinates with Release Manager on smoke test preparation
- Provides QA metrics for continuous improvement retrospectives

#### Typical Communication
- Sprint planning and review participation
- QA reports in weekly syncs
- Test coverage dashboards and defect summaries
- Pre-release quality sign-off reports

---

### Risk / Operations Lead

#### Role Summary
Risk/Operations Leads proactively identify, monitor, and manage risks; coordinate incident response; and ensure production observability and operational health.

#### Responsibilities
- Maintain and review the Risk Register (ID, Description, Impact, Likelihood, Owner, Mitigation)
- Identify operational and technical risks during planning
- Coordinate incident response and post-incident retrospectives
- Manage escalation paths and blocker triage
- Monitor production observability (dashboards, metrics, errors)
- Define runbooks and incident response procedures
- Track and update risk mitigation progress

#### Goals
- Minimize unplanned outages and production incidents
- Enable rapid detection and resolution of blockers
- Maintain transparency on project health and risks
- Support data-driven risk prioritization

#### Interactions
- Reviews risks with Project Manager in weekly syncs
- Escalates blockers through defined escalation paths (Level 1 → Level 2 → Level 3)
- Coordinates with Developers and DevOps on production monitoring
- Provides incident triage and runbook guidance
- Collaborates with all roles on risk identification during planning
- Leads post-incident retrospectives with cross-functional teams

#### Typical Communication
- Risk Register updates before sprints
- Incident response notifications and post-mortems
- Escalation reports in weekly syncs
- Production health dashboards and alerts
- Risk assessment summaries in stakeholder updates

---

### Release Manager / DevOps Engineer

#### Role Summary
Release Managers coordinate release planning and deployment execution, manage CI/CD pipelines, and ensure repeatable, reliable releases with minimal risk.

#### Responsibilities
- Coordinate release planning and deployment windows
- Manage deployment pipelines and automated testing
- Execute pre-release and deployment checklists
- Ensure rollback procedures are documented and tested
- Verify smoke tests and post-deploy health checks
- Support announcements and release notes communication
- Maintain deployment runbooks and automation
- Monitor deployment metrics and cycle time

#### Goals
- Reduce deployment risk and cycle time
- Enable repeatable, reliable releases
- Maintain 99.x% uptime and observability
- Automate and standardize release processes

#### Interactions
- Works with Project Manager on release scheduling
- Collaborates with Developers on CI/CD configuration
- Coordinates with QA on smoke test preparation
- Communicates with Product Manager on release notes
- Partners with Risk/Operations Lead on rollback procedures
- Provides deployment metrics for continuous improvement

#### Typical Communication
- Deployment checklists and runbooks
- Release notes and stakeholder announcements
- Post-deployment health reports
- CI/CD pipeline status in standups
- Release retrospectives and lessons learned

---

### Stakeholder / Sponsor

#### Role Summary
Stakeholders and Sponsors provide business context, strategic guidance, and escalation resolution for business-impacting decisions and blockers.

#### Responsibilities
- Approve project charter and business case
- Escalation point for Level 3 blockers and business-impacting issues
- Provide strategic input on priorities and trade-offs
- Attend milestone demos and stakeholder updates
- Champion project outcomes across the organization
- Support resource allocation and conflict resolution
- Communicate project success and impact to broader organization

#### Goals
- Ensure projects align with business strategy
- Enable rapid escalation resolution
- Drive adoption and success post-release
- Maximize business value and ROI

#### Interactions
- Reviews Project One-pager and provides approval
- Receives monthly stakeholder updates
- Attends demos and decision gates
- Escalated to for business-critical decisions
- Provides input on priority trade-offs and scope changes
- Sponsors retrospectives and improvement initiatives

#### Typical Communication
- Monthly stakeholder briefings
- Escalation notifications
- Release announcements and impact reports
- Executive summaries and dashboards
- Project approval and gate reviews

---

## How these personas are used

- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Reference personas in project kickoff to establish clear roles and responsibilities.
- Use the RACI matrix (see below) to clarify decision-making authority.

---

## RACI Matrix: Cross-Role Responsibilities

| Activity | Product Manager | Project Manager | Developer | QA/Testing Lead | Risk/Operations Lead | Release Manager | Stakeholder |
|----------|-----------------|-----------------|-----------|-----------------|---------------------|-----------------|-------------|
| Define Success Metrics | **A** | C | I | I | I | I | **R** |
| Create Backlog & Prioritize | **A** | C | I | C | C | I | **C** |
| Estimate Work | C | **A** | **R** | **C** | I | I | I |
| Define Testing Strategy | C | C | **C** | **A** | I | I | I |
| Identify Risks | C | **A** | **C** | **C** | **R** | **C** | I |
| Approval for Release | I | **R** | I | **C** | **C** | **A** | **A** |
| Escalate Blockers | I | **A** | **R** | **R** | **A** | I | **R** |
| Post-Incident Review | I | **A** | **C** | **C** | **A** | **C** | I |

**Legend:** A = Accountable (final decision-maker), R = Responsible (does the work), C = Consulted (provides input), I = Informed (kept in the loop)

---

## Role Interaction Workflow

```
Project Initiation
├── Stakeholder approves charter
├── Product Manager defines requirements
└── Project Manager assembles team

Project Planning
├── Product Manager prioritizes backlog
├── Project Manager creates timeline
├── Risk/Operations Lead identifies risks
└── All roles estimate and plan

Execution
├── Developers implement features
├── QA/Testing Lead validates quality
├── Project Manager tracks progress
├── Risk/Operations Lead monitors risks
└── All roles participate in standups

Pre-Release
├── QA/Testing Lead signs off on quality
├── Risk/Operations Lead verifies runbooks
├── Release Manager prepares deployment
└── Product Manager prepares communications

Release & Deployment
├── Release Manager executes deployment
├── QA/Testing Lead runs smoke tests
├── Risk/Operations Lead monitors health
├── Stakeholder approves go-live
└── Product Manager announces release

Post-Release
├── Release Manager verifies stability
├── Risk/Operations Lead monitors production
├── All roles participate in retrospective
└── Project Manager captures lessons learned
```

---

## Staffing Considerations

### Minimum Team
- At least one person per core role (Developer, Product Manager, Project Manager)
- QA can be embedded with Developers in small teams
- Risk/Operations can be shared across multiple projects
- Release Manager can be shared with DevOps

### Recommended Team (5-7 people)
- 2-3 Developers
- 1 Product Manager
- 1 Project Manager
- 1 QA/Testing Lead
- 1 shared Risk/Operations Lead or Release Manager

### Larger Programs (10+ people)
- Multiple Developers and QA Engineers
- Dedicated Product Manager and Project Manager
- Dedicated Risk/Operations Lead
- Dedicated Release Manager / DevOps Engineer
- Clear escalation paths to Stakeholder/Sponsor
