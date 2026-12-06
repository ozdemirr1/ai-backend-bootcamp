# Month 5 — Backend systems fundamentals and reliable background jobs

Furkan approved this scope on 3 November 2026. The dates, estimates and unchecked acceptance items below record the plan as it stood that day. The [Month 5 report](../monthly-reports/month-05.md) records the subsequent results.

## Objectives and scope

Use Docker, Compose, Redis caching and rate limiting, Celery, GitHub Actions, retries and idempotency to run and observe a Python/FastAPI system. Use basic Linux, networking and logging tools to explain what happens when it fails.

Keep the existing React build and frontend CI. Use Celery for the worker. The scope excludes new React features, a frontend redesign, RQ, RAG, MCP, agents, Kubernetes, AI tasks, async SQLAlchemy and a hosting provider migration. The accompanying market research informed the decision. Its statistics and job listings were not independently verified for this plan.

## Schedule and capacity

Furkan set the start date to **4 November 2026**. Shift the daily schedule by one day to preserve the learning sessions. The planned finish is 30 November. The weeks are work blocks and can start on any day.

| Week | Proposed dates | Focus | Estimated active time |
| --- | --- | --- | --- |
| [17](../weekly-reports/week-17-plan.md) | 4–9 November | Dockerfile, Linux and Docker build CI | 20–24 hours |
| [18](../weekly-reports/week-18-plan.md) | 10–16 November | Compose, configuration, migrations and PostgreSQL CI | 20–26 hours |
| [19](../weekly-reports/week-19-plan.md) | 17–23 November | Scoped statistics, caching and rate limiting | 20–26 hours |
| [20](../weekly-reports/week-20-plan.md) | 24–30 November | Celery, retries, idempotency and system acceptance | 24–32 hours |

The total estimate is 84–108 hours. Week 17 is a short opening week. Review capacity midway through each week. If more time is needed, revise the dates and retain the planned tests and learning checks. Week 16's intensive pace does not set the expectation for this month. Each weekly plan proposes a daily sequence.

## Learning agreement

Furkan asked to cover each learning topic in full, including GitHub Actions, regardless of existing code or test counts. For each topic:

1. Explain the concept and its purpose using a small, comparable example.
2. Have the learner predict the outcome and run the example.
3. Make a bounded change in OpsDesk.
4. Introduce a controlled failure, read the logs and correct the problem.
5. Run the relevant test, write a short topic note and have the learner explain the design decision in their own words.

Keep experiments small. The mentor explains the architecture and reviews the work. The learner repeats the core steps independently. A typical session allocates 25% to concepts and examples, 45% to implementation, 20% to tests and diagnosis, and 10% to notes and explanation. Adjust the split as needed.

## GitHub Actions learning sequence

- **Week 17.** Explain CI and CD, YAML, workflows, events, runners, jobs, steps, `uses`, `run`, working directories, exit codes, and PR and push triggers. Walk through an existing workflow line by line. Write a small check, deliberately break it and diagnose the failure from its logs. Explain why checkout, Python/Node setup and locked dependency installation precede the Ruff, pytest, frontend and Docker checks.
- **Week 18.** Learn `needs`, job isolation, service containers, health checks, environment variables, secrets, minimum token permissions and the trust boundary for PR code. Set up PostgreSQL with disposable credentials, run guarded schema and data tests, check migrations and inspect a failed job. Explain what localhost refers to on the runner and inside a container.
- **Week 19.** Compare the CI dependency cache with the product's Redis cache. Cover cache keys, lockfiles, artifacts, logs, Redis service integration, timeouts and deterministic tests. Diagnose a broken Redis connection from CI logs and investigate flaky checks before considering a retry.
- **Week 20.** Test a real worker and broker. Collect service logs on failure, clean up resources, set job timeouts and interpret the checks. Explain how PR check results relate to merge rules. Use the existing repository settings without assuming a paid plan. Verify startup with a runtime smoke test after building the image. Automated production deployment is outside this month's requirements.

For acceptance, the learner explains an existing workflow, adapts a small job from an example and fixes a failed run using its logs.

## Target architecture

Keep the monorepo structure with `src/opsdesk`, `migrations`, `tests` and `frontend`. The proposed backend tree describes logical responsibilities and can be implemented in the existing directories.

- The root `Dockerfile` uses locked Python dependencies. The API and worker start from the same image with different commands. Build the existing React assets during the build stage as needed and serve them from FastAPI.
- Use `docker-compose.yml` for the API, PostgreSQL, Redis and, in Week 20, a Celery worker. Run migrations as a one-shot service. A small outbox dispatcher may run in a separate process or service. Keep it specific to this job.
- Separate the eviction and persistence needs of disposable cache/rate-limit data from those of the broker. Prefer a separate Redis instance for the broker. Logical database numbers share the instance's memory policy.
- Include `.dockerignore`, a secret-free `.env.example`, and README commands for startup, testing and recovery. Keep secrets out of image layers, build arguments, Git and logs.
- Extend the existing `.github/workflows/ci.yml` where applicable and avoid duplicating the pipeline.

On a clean checkout with Docker and Compose installed, document the one-time local configuration and secret setup. After that setup, `docker compose up --build` should start all required services.

## Technical contracts

### Docker, Compose and data

Use the application to explain images, containers, virtual environments, PID 1, signals, a non-root runtime, port bindings, DNS, service names, volumes and logs. Assess production readiness separately from image packaging. Distinguish process startup from readiness. A failed migration must block API and worker startup. Keep migration credentials out of the runtime and worker environments. Preserve volumes on routine shutdown.

Restrict destructive tests to `opsdesk_product_test`. Run CI tests on the runner and connect to disposable PostgreSQL at 127.0.0.1, keeping the existing guard. A container service hostname would require a separately reviewed and tested allowlist change. Keep development, test and hosted data and credentials separate.

### Redis caching and rate limiting

First establish the uncached contract for `GET /organizations/{organization_id}/ticket-stats`. Count tickets per current status. Customers see only their own records. Staff see records within the same organization. The endpoint can be demonstrated without a chart or a new React panel.

Check current authorization on every request before looking in the cache. Include the organization, visibility or user scope, query and schema version in the key. Measure TTL and invalidation. Invalidate the relevant statistics after a ticket creation commits. A rollback leaves the cache alone. Test a race where an older concurrent query repopulates the cache. Changing priority does not affect per-status counts. Apply a timeout and fall back to an authorized database query during a Redis cache outage.

For registration and login, use an atomic counter with expiry, HTTP 429 and Retry-After. Define trusted proxy and client IP handling before accepting X-Forwarded-For. Keep raw passwords and tokens out of logs. The proposed response when the limiter store is unavailable is HTTP 503. Choose thresholds before implementation. Explain how sessions differ from caching and retain the current JWT, session and refresh-token design.

### Celery and idempotency

Teach a simple task, broker and worker with a simulation log first. Next exercise controlled failures, retries and timeouts. Add a durable result and test duplicate delivery. Finally, demonstrate the gap between committing and publishing, then introduce the small outbox and dispatcher.

The first job simulates a ticket notification. Real email and AI calls are outside its scope. Store the ticket and notification event in the same PostgreSQL transaction. A small dispatcher publishes committed events to the broker. A crash before or after publication can result in redelivery. Pass only the ID to the worker and load the record from the database. Bound retries for transient errors with backoff, jitter and timeouts. Surface permanent failures in a visible failed state.

Enforce one durable simulated-notification record per event ID through a unique constraint and transaction. Duplicate or concurrent deliveries produce one logical result. The log label is `notification_simulated`. Exactly-once logging and exactly-once delivery to an external service are outside this guarantee.

Write a short note on how an Idempotency-Key contract could prevent a repeated HTTP POST from creating two tickets. General HTTP middleware is optional. This month's required guarantee covers the worker and its durable simulation result. Repeated HTTP requests need their own idempotency contract.

## CI and acceptance criteria

Retain Ruff checks and formatting, non-integration pytest and frontend CI on PRs. Add the Docker build in Week 17. For Q03 in Week 18, run isolated schema checks followed by data tests. Add Redis and worker integration checks in Weeks 19–20. Serialize database suites that use the same target and use test-only credentials. Check startup separately from a successful image build.

- [ ] After the documented setup, one Compose command supports a cold start and restart.
- [ ] Explain health, readiness and failures involving migrations, ports, DNS and configuration.
- [ ] Verify persistence across restart and isolate test, development and hosted targets.
- [ ] Test cache hits, misses, TTL, invalidation and customer, staff and organization boundaries.
- [ ] Test rate-limit concurrency, expiry, HTTP 429 and Redis outages.
- [ ] A committed ticket event reaches the worker. Rollback creates no job.
- [ ] Recover an event after a broker outage and verify one database result after duplicate delivery.
- [ ] Verify retry exhaustion, worker restart outcomes and safe logs.
- [ ] Ruff, pytest, Docker build and required integration jobs pass on the PR.
- [ ] Complete the README, weekly reports and the learner's architecture explanation with evidence.

## Independent month-end review

- [ ] Rebuild the environment from the README and explain how images, containers, networks and volumes relate.
- [ ] Use logs to locate and correct a port, configuration or service connection failure.
- [ ] Explain a CI job and fix a controlled failure.
- [ ] Demonstrate cache hits, misses and access scope for the same statistics request.
- [ ] Submit a job twice and explain why it produces one durable result.
- [ ] Recover work created during a broker outage once the broker returns and explain the limits of recovery.

Week 20 has the heaviest workload. Check retries and idempotency on 27 November, then the outbox and integration on 29 November. If learning or testing is incomplete, move the 30 November closing review before starting Month 6. The six-day opening week also requires an estimated 20–24 hours. These figures are planning assumptions.

## Carry-over and issue scope

Issues #19 and #24 were closed as completed on 3 November. Target #25, PostgreSQL CI, in Week 18. Keep #26, the broader backend release, open until its dependencies are complete. Issues #16, #17, the assignment portion of #20, and #21, #22 and #23 remain in the backlog with dates to be decided separately.

At the start of Week 17, review the Month 4 dependency findings, provider audit, hosting usage and gaps in hosted backup, export and restore. Hosted recovery requires its own evidence. Implement rate limiting in Week 19 and assess hosted enablement separately. Broader demo invitations, new paid services and migration away from Railway require separate decisions.

## Working method and references

Explain the reasoning and a small analogous example, implement the bounded change, have the learner review the code, verify it with pytest, integration or manual checks, and then commit. The learner should explain the failure, authorization and data boundaries. Keep product labels focused on behavior and record only observed test results and demonstrated independent work. Preserve weekly commit history with normal PR merges.

Official references used in the 3 November planning review:

- [Docker Compose startup and readiness](https://docs.docker.com/compose/how-tos/startup-order/)
- [Celery tasks, retries and idempotency](https://docs.celeryq.dev/en/stable/userguide/tasks.html)
- [Redis INCR and rate-limiter examples](https://redis.io/docs/latest/commands/incr/)

Draft CV wording for use only after acceptance testing:

> Built a Docker Compose development environment for FastAPI, PostgreSQL, Redis and Celery. Added authorization-scoped caching, rate limiting and a notification simulation with retry and idempotency controls. Integrated Ruff, pytest and Docker build checks into the pull request workflow.
