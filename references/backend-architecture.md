# Backend architecture

Translate “robust” into a specific guarantee. Ask what must still be true if a client retries, a worker exits, or a dependency times out. Draw the request path from caller through authorization, validation, durable changes, external effects, and response. Identify the point after which repeating the operation could cause harm.
Decide where work belongs
Keep a bounded operation synchronous when the caller needs its result immediately. For long-running work, first determine whether the caller can proceed with a job identifier. If so, persist acceptance before acknowledging, expose job status with ownership checks, and define cancellation and terminal failure. A queue shifts work in time and adds delivery and monitoring concerns.

Keep related writes in a local transaction when practical. If a committed change must emit an event, consider writing an outbox record in that transaction and delivering it asynchronously. Consumers still need duplicate handling. Before proposing a new service, name the independent scaling, deployment, or ownership need and the additional failure boundary it creates.
Resolve common symptoms
- Sometimes duplicates. Distinguish multiple clicks from transport retries and worker redelivery. Scope a stable operation identifier to the authorized caller and action. Record a request fingerprint and result atomically where feasible. Define behavior for simultaneous requests, changed payloads, and expired keys.
- Sometimes hangs. Trace time spent queued, waiting for connections, and calling dependencies. Set deadlines within the caller's budget. Propagate cancellation where safe. Retry only transient, repeatable operations with bounded backoff and jitter. Avoid retries at every layer.
- Shows success but nothing happened. Distinguish accepted, committed, and completed. If an external provider might have accepted a request before timeout, reconcile using its operation identifier. Preserve uncertainty until the outcome is known.
- Clients break after upgrades. Check deployed clients, error shapes, pagination, omitted fields, and unknown enum handling. Prefer compatible additions and staged removal with evidence of adoption.
Verify the guarantee
Use controlled dependencies and synthetic records. Replay a request while the original is running, then simulate a lost response after commit. Restart a worker between executing an effect and acknowledging the message. Check durable state, external effect count, and client-visible status. Include a caller lacking permission. Record correlation IDs, dependency timing, retries, and terminal outcomes without sensitive payloads. Confirm operators can distinguish backlog from repeated failure.
Decision example
If an export times out only while waiting for a worker, inspect queue age before raising the request timeout. Confirm the caller can retrieve the same job after reconnecting and that abandoned jobs eventually reach a visible terminal state.


