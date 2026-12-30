# Transaction boundaries for background analysis

An export request illustrates the timing problem. A staff member may have
access when they click Export and lose it before the report is generated.
Check access before starting the expensive work and again before making
the result available.

```mermaid
sequenceDiagram
    participant D as Dispatcher
    participant B as Redis
    participant W as Worker
    participant DB as PostgreSQL
    participant P as Fake provider
    D->>B: Publish job UUID
    B-->>D: Accepted
    D->>DB: Record publication
    B->>W: Deliver job UUID
    W->>DB: Lock queued job and verify current access
    alt Access denied
        W->>DB: Commit failed job
    else Access allowed
        W->>DB: Commit running job and release locks
        W->>P: Send title and description
        P-->>W: Return proposal
        W->>DB: Lock running job and recheck access and ticket
        alt Authorized and current
            W->>DB: Commit pending suggestion and completed job together
        else Access lost or ticket changed
            W->>DB: Commit failure without a suggestion
        end
    end
```

This trace shows a consumer that starts after publication is recorded.
A faster consumer can start before the dispatcher finishes that write.
The outbox tracks broker acceptance, the job tracks execution and the
suggestion tracks staff review. Each answers a different question.

Moving revocation from queue time to the provider call changes the expected
call count from zero to one. Both cases leave zero suggestions. Measure
provider attempts independently of the database uniqueness constraint.
See [request identity and recovery](analysis-request-idempotency.md).
