# Software engineering

Turn “cleaner”, “solid”, or “easier to extend” into a concrete future change or failure scenario. Find the smallest example that reveals the friction. A long function with one coherent transformation may be easier to maintain than a chain of wrappers with hidden state.
Identify the contract
List the behavior callers can observe. For a library this may include errors, ordering, cancellation, thread safety, and ownership of returned objects. For a CLI include exit status, standard streams, machine-readable output, and behavior without an interactive terminal. For a desktop or mobile app include persisted formats, lifecycle transitions, and interrupted operations.

Capture representative behavior before changing internals. Distinguish intended compatibility from a known bug. Add a failing example for the bug and protect adjacent behavior separately. Keep unrelated formatting and dependency upgrades out of a focused repair.
Choose a boundary
- Hard to change. Trace one new feature through the code. If adding a format touches argument parsing, business logic, and output, isolate rendering behind a small function. Introduce a plugin interface only when real extension requirements justify lifecycle and version management.
- State gets out of sync. Identify the authoritative value and its owner. Derive display state where practical. For overlapping async work, associate results with the active operation and ignore superseded completions. Cancellation alone may arrive too late.
- Unreliable on restart. Identify what exists only in memory. Persist necessary state before reporting it saved. Account for partial writes, format upgrades, permission errors, and low storage. Keep unsaved work recoverable.
- Slows down over time. Match each subscription, file, task, and native handle with a teardown path. Compare retained resources after repeated open and close cycles. Check exceptions and early returns as well as normal completion.
Verify the change
Use a fresh install and an upgrade fixture when formats change. Exercise resume after suspension, cancellation during work, and immediate retry. Run a CLI through a pipe and check its streams independently. For libraries compile or run a small existing consumer. For refactors, demonstrate that the proposed future change is now localized. If the new structure adds indirection without reducing the number of decisions a maintainer must understand, reconsider it.
Decision example
If cancelling an import leaves partial results, define whether completed rows should survive. For all-or-nothing imports, stage and validate before publishing. For resumable imports, persist progress with the data and verify restarting consumes each source record exactly once.


