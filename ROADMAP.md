# 12-Month Roadmap

## Target Role

Backend-focused developer building production AI applications, with practical
full-stack capability. Internship and junior backend/full-stack roles remain the
entry targets; this is a career direction, not a current seniority claim.

## Core Focus

Backend + Database + API + Cloud + AI Integration + Basic Frontend

## Monthly Plan

### Month 1
Engineering fundamentals, Git, terminal, Python refresh, HTTP/REST, type hints, pytest basics, Ruff, and dependency management.

### Month 2
FastAPI, PostgreSQL, SQLAlchemy, Alembic, authentication, basic CI, and first backend deployment.

### Month 3
Backend architecture, testing, logging, error handling, authorization/security,
and an early deployed OpsDesk backend preview. Expand meaningful CI coverage and
introduce Linux/network troubleshooting through deployment work. Keep persistence
synchronous; a bounded async HTTP exercise follows lifecycle understanding.

### Month 4
React, TypeScript, frontend integration, and a deployed full-stack demo.

Week 13 (6–11 October): [React foundation plan](weekly-reports/week-13-plan.md),
with a static shell, mock Ticket list, and controlled login/register forms inside
OpsDesk's `frontend/`. Budget 18 active hours within the normal 15–20 hour capacity.
Week 13 did not absorb the remaining Month 03 product backlog. Week 14 delivered
identity integration and in-memory session lifecycle. Missing Ticket reads, Tailwind
and protected-route work remain separately scoped. Deployment of the bounded
identity preview is verified at the 19 October checkpoint below; this does not
complete the full Ticket dashboard or remaining product backlog.

11 October checkpoint: Week 13 technical review passed with 23 frontend tests and
built-bundle browser evidence; product PR #41 merged as 511715d. The
[Week 14 plan](weekly-reports/week-14-plan.md) starts with frontend CI and the existing
registration/login/current-User APIs. Missing Ticket reads remain a separately scoped
dependency. Week 14 includes a hosting decision checkpoint; Week 15 targets a first
hosted identity-flow preview, subject to integration and deployment gates.

18 October checkpoint: Week 14 PR #42 merged normally at b0e6cab, with both
merge-commit CI workflows successful. Furkan selected Railway's one-time USD 5 /
up-to-30-day trial. The [Week 15 plan](weekly-reports/week-15-plan.md) allocates 18
hours to a hosted identity preview and its migration/origin/verification prerequisites.
Credit may run out before 30 days; paid continuation will be decided from actual
usage. Deployment was still unverified at that 18 October decision checkpoint.

19 October checkpoint: React and FastAPI now run on one public Railway origin,
with a separate persistent PostgreSQL service. Public HTML/assets/readiness and
learner browser registration/login/session/logout are verified at product `2f6e00d`.
Local backend regression: 506 passed, 160 deselected. Latest-head Backend and Frontend
CI both passed, rechecked on 19 October; runtime SHA confirmation, operational
checks and weekly merge remain.
The revised Week 15 plan prioritizes scoped tester feedback, abuse controls,
trial usage, backup/restore and rollback. Tickets remain mock data in the UI;
no AI feature is claimed. A LinkedIn draft documents this specific progression.

20 October correction: the original Month 04 sequence was foundations (Week 13),
API integration (Week 14), dashboard (Week 15), and UI polish (Week 16). The live
identity preview is valuable additional evidence but does not satisfy the dashboard
milestone. Week 14's real Ticket list and protected-route goals remain incomplete.
The 19 October operations-heavy schedule therefore needs correction, not a claim
that everything is on the original weekly schedule.

The following was the 20 October recovery scope; its Week 16 capacity/scope is
superseded by the intensive plan agreed on 25 October below.

Resume dashboard fundamentals during Week 15: table, status badges, search/filter
and a detail view, with fixture-backed behavior clearly labelled. Scope the missing
real Ticket list/detail backend dependency and Organization context explicitly.
Week 16 combines that integration priority with bounded Tailwind/responsive/
accessibility work; comments and role-aware actions are not promised without their
backend APIs. At handoff, estimate remaining scope and record any spillover before
calling the frontend MVP complete. Operations remain timeboxed follow-up work.
See the [alignment review](notes/react/month-04-alignment.md) for feature-level gaps.
The [Month 03 retrospective](monthly-reports/month-03.md) records carried product
work and the delayed deployment milestone; the preview does not close that backlog.

25 October checkpoint: Railway recovered and successfully deployed `255f937`;
public liveness/readiness return 200 and the learner confirms the latest interface.
Week 15 product PR #43 merged normally at `122c052`. Table/search/status/detail
and session-reset behavior are implemented with fixtures; real reads, comments
and role mutations remain open. Later on 25 October, the learner explicitly chose
an intensive 26 October–1 November calendar to close all original Month 04 goals.
The revised [Week 16 plan](weekly-reports/week-16-plan.md) replaces the earlier
18-hour allocation with 42 focused hours plus up to 8 contingency hours. It includes
real reads/search and protected navigation, persisted comments, a working
role-aware priority action, the complete UI package, tests and release/learning
evidence. Membership administration, assignment and full status workflow remain
separate backend scope; F12 is only partially covered by the priority action.
Re-estimate Tuesday and Friday; an unmet acceptance gate prevents Month 04 closure
and requires an explicit revised estimate/calendar, not a silent scope cut.

2 November outcome: protected real-data Ticket creation/reads, comments, priority
and the scoped Tailwind/responsive UI are delivered through OpsDesk PR #49.
Local recovery and hosted persistence evidence are recorded in the
[Month 04 review](monthly-reports/month-04.md). Operational acceptance gates and
personal learner reflection remain open; the earlier checkpoints above are history,
not a claim that the current product still uses mock data. Month 05 preparation
must carry these items visibly rather than silently marking the whole checklist done.

### Month 5

Completed on 4 December 2026 following the planned 30 November acceptance.
See the [Month 5 report](monthly-reports/month-05.md) for verified outcomes.

Docker/Compose, Redis caching and rate limiting, Celery workers with bounded
retry/idempotency, Linux/networking/logging and expanded GitHub Actions CI.
Approved scope on 3 November: [Month 05 plan](monthly-plans/month-05.md),
[Week 17](weekly-reports/week-17-plan.md), [18](weekly-reports/week-18-plan.md),
[19](weekly-reports/week-19-plan.md), [20](weekly-reports/week-20-plan.md).
Existing Ruff/pytest/frontend CI continues; Docker build and guarded PostgreSQL/
Redis/worker checks are additions. No new React, RAG, MCP, agents, Kubernetes,
cloud-provider move or AI implementation this month. Celery is selected over RQ.
Dates and hours are estimates; acceptance gates govern completion. GitHub Actions
fundamentals are taught fully; small examples, failure diagnosis and independent
explanation precede completion claims.

### Month 6
The [Month 6 learning plan](monthly-plans/month-06.en.md) uses the OpenAI Python SDK
and Responses API for Ticket summaries, category and priority suggestions.
Weeks 21–24 connect validated output to Celery, scoped read-only tools and staff
review. Versioned evaluation starts with the first feature and grows to 60
synthetic cases, with Python, Promptfoo and CI checks for quality, authorization,
failure behavior, latency and cost. Compare MCP conceptually after direct tool calling.

### Month 7
RAG fundamentals, embeddings, document upload, and early retrieval/answer evals.
Study MCP as a bounded integration topic after direct tool calling.

### Month 8
pgvector, retrieval/answer evaluation, RAG security, and DocuMind completion.
If capacity permits, evaluate one bounded agent workflow with authorization,
prompt-injection tests, execution limits, and observability. Recheck Agents API
and SDK options at adoption time; beta APIs and multi-agent orchestration are
not required project dependencies.

### Month 9
HireMatch AI project.

### Month 10
Advanced CI/CD, production deployment, monitoring, performance, and security.

### Month 11
Interview preparation, SQL, data structures, open source.

### Month 12
Final CV, LinkedIn, GitHub, project polish, mock interviews, and an intensive application sprint.

## Delivery Milestones

These are the original target milestones, not a completion checklist. As of
25 October, Month 02 CI/deployment and the complete Month 03 backend release
were not delivered in their original windows. CI shipped in Month 03; a narrower
identity preview shipped in Month 04. The Month 04 UI/integration was delivered by 2 November, but its operational
gates and the broader R01 release remain open. See the [Month 04 review](monthly-reports/month-04.md) and the
[dated carry-over matrix](notes/react/month-04-alignment.md#25-october-checkpoint-and-carry-over)
for delivered scope, dependencies and the next decisions.


- Month 1: Clean Python learning projects with notes and basic checks
- Month 2: First deployed FastAPI and PostgreSQL API
- Month 3: Deployed OpsDesk backend preview
- Month 4: Deployed OpsDesk full-stack demo
- Month 5: Verified Compose environment, scoped Redis cache/rate limiting, retry/idempotent Celery notification simulation and PR Docker/integration checks
- Month 6: Staff-reviewed OpsDesk AI suggestions, repeatable evaluation and a reproducible demo. Hosted delivery depends on operational readiness.
- Month 8: DocuMind demo with retrieval evaluation
- Month 9: HireMatch AI MVP
- Month 10: Production engineering improvements
- Month 12: Final portfolio and application sprint

## Career Visibility Milestones

- Week 02: Publish the first learning journey update on LinkedIn
- Month 1: Publish the Python engineering and first-month review
- Month 2: Share the first deployed backend API
- Month 3: Start internship applications and active networking
- Month 4-6: Share product milestones and make an early open-source contribution
- Month 5: Start targeted junior backend applications in Türkiye
- Month 6: Start targeted AI/backend startup applications
- Month 8: Start suitable global internship and remote applications
- Month 12: Complete the final CV, LinkedIn, GitHub, and application sprint

## Monthly Market Reviews

- [September 2026 review](monthly-reports/2026-09-market-review.md), recorded
  17 September: retain the career direction; start evals with the first AI feature
  and make later agent work bounded, measurable, and optional.
- Existing earlier roadmap revisions remain in Git history. The
  [Month 02 report](monthly-reports/month-02.md#roadmap-variance-and-carry-over)
  records that the original Month 02 CI/deployment targets were not completed then.
  Minimal CI subsequently shipped in OpsDesk; the hosted identity preview
  shipped in Month 04 and recovered on 25 October. The broader R01 backend
  release and real Ticket UI remain open; the smaller preview does not close them.
- React + TypeScript remains Month 04; Docker/Redis remain Month 05. Do not move
  the learner back to pre-FastAPI fundamentals or switch persistence to async just
  to mirror a market checklist. Frameworks follow direct SDK/API understanding;
  Kubernetes and certifications remain later optional choices.
- Weekly capacity remains 15–20 hours. Security, observability, and evaluation
  accompany features rather than waiting for the final production-engineering month.
