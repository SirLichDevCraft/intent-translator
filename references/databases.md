# Databases

Begin with the business rule and the actual access pattern. Express an invariant in plain language, such as “a seat can have only one active reservation per performance.” Identify all writers, including imports, background work, and older app versions. Verify which guarantees the deployed storage engine provides.
Diagnose reads
Capture the query shape, frequency, data distribution, rows returned, and time spent waiting. Test with representative volumes and a large tenant. Separate connection pool wait, lock contention, execution, transfer, and application serialization. If a list issues one lookup per item, batch related reads before tuning individual lookups.

Use a safe query plan on representative data. Execution-based analysis may run the statement, so use a disposable copy for mutations or expensive workloads. Inspect actual versus estimated rows when available. Consider an index matching frequent filters, joins, and ordering. Check write overhead, storage, and overlap with existing indexes. A scan can be appropriate for small tables or broad results.

For unstable pagination, add a unique tie breaker to the ordering and encode all ordering fields in the cursor. Keep tenant and permission filters on every page. Decide whether users need a live feed or a stable snapshot during concurrent edits.
Protect writes
A separate existence check followed by insert can race. Prefer a database constraint where supported and translate conflicts into a useful domain result. For concurrent edits, compare a revision in the write itself. For multi-record invariants, choose transaction isolation or locking according to the engine. Keep lock order consistent. Retry the complete transaction only when external effects are safe to repeat.
Evolve data safely
When versions overlap, add compatible fields first. Define the authoritative value during transition. Update writers, backfill in restartable bounded batches, compare old and new values, then move readers. Account for writes arriving during backfill. Check lock duration and replication lag. Separate destructive cleanup from rollout until recovery and compatibility are understood.

Validate on a disposable dataset with nulls, duplicates, boundary dates, and realistic skew. Run two competing writers against the same record and inspect the final state. Interrupt and resume the migration. Test old and new clients during overlap. For changes that discard information, specify how to restore it and verify the restoration path before claiming reversibility.
Decision example
If a report slows down near month end, compare the same query across sparse and dense periods. Check estimated row counts before adding indexes. Verify that changing date filters retains the correct business timezone and includes each boundary record once.


