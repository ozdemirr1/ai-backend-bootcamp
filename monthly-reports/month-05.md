# Month 5 technical acceptance and handoff

The planned 30 November acceptance ran on 4 December 2026 at OpsDesk commit
`46a785d`. Furkan completed the final architecture review on the same day.
The [Week 20 PR](https://github.com/ozdemirr1/opsdesk/pull/54) contains the verified product changes.

| Area | Observed behavior | Evidence |
| --- | --- | --- |
| Docker packaging | The multi-stage image packages React assets with the Python API. The runtime uses an unprivileged account. | [Week 17](../weekly-reports/week-17.md) |
| Compose and PostgreSQL | API access uses loopback, internal services use Compose DNS, and the development volume survives restart. A separate restore exercise checked relationships and ID continuity. | [Week 18](../weekly-reports/week-18.md) |
| Cache and authentication limits | Ticket statistics respect current membership and visibility. The cache falls back to PostgreSQL on Redis failure. The enabled authentication limiter returns 503 when its counter store is unavailable. | [Week 19 acceptance](../weekly-reports/week-19.md) |
| Durable jobs | Ticket and event commit together. The explicit dispatcher can republish after an interrupted send. The worker records one simulation result per event, including duplicate delivery. | [Week 20](../weekly-reports/week-20.md) |
| Startup and regression | A fresh build served the frontend and API, completed a notification, and retained the result on restart. A failed migration blocked API and worker startup. Six workflows passed on the tested commit. | [Worker CI](https://github.com/ozdemirr1/opsdesk/actions/runs/47324264606) and [local acceptance](../weekly-reports/week-20.md) |

## Final learner review

Furkan traced the API response to the committed Ticket and outbox event. He
explained why redelivery can follow a dispatcher crash and how a unique result
per event protects the simulated outcome. He identified the migration logs as
the starting point for blocked startup and the worker and queue subscription
as the starting point for a published event with no result.

## Operational follow-up

The dispatcher currently runs on operator invocation. A hosted rollout requires
a dispatch schedule, hosting availability and budget checks, backup and restore
verification, and decisions about Redis capacity and trusted proxy configuration.
The acceptance evidence covers a local development environment and CI.

## CV wording

Built a Docker Compose development environment for a FastAPI application serving
a React frontend, with PostgreSQL, Redis and Celery. Implemented scoped Ticket
statistics caching, authentication rate limits and a notification simulation
that records one durable result per event across repeat deliveries.
