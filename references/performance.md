# Performance

Translate “faster” into a journey and a unit. Opening a document, typing a query, completing a purchase, processing a batch, and rotating a camera expose different bottlenecks. Specify where timing starts and when the user can act again. Separate immediate acknowledgment from completion.
Establish a baseline
Record the build mode, device, dataset, network conditions, and workload. Compare cold start and steady state separately. Use representative release builds when possible. Repeat the baseline to understand noise. For interactive workloads examine slow samples as well as the typical case. Avoid drawing percentile conclusions from a handful of observations.
Follow the delay
- Web. Separate network wait, resource discovery, decoding, scripting, layout, and paint. If the largest image starts late, investigate discovery and priority before compressing it again. If typing stalls despite fast responses, inspect long tasks and rerenders. If content shifts, reserve dimensions for late assets.
- Services. Compare queue time, downstream calls, database execution, and serialization. Measure throughput alongside error rate and latency. Increasing concurrency against a saturated dependency may worsen tail latency. Bound work and expose overload deliberately. Cache only with defined freshness, invalidation, and access scope.
- Desktop and mobile. Check main-thread work, file access, decoding, synchronization, and background tasks. Moving work off the UI thread helps only when the result can arrive asynchronously. Include coordination and copying costs. Test cancellation and navigation away during work.
- Games. Capture frame-time distribution and hitch locations. A 60 Hz display interval is about 16.7 ms. Use the actual project target. Separate CPU simulation, submission, GPU work, asset streaming, and synchronization waits. Investigate first-use shader compilation when spikes coincide with new materials.
- Memory. Compare retained allocations after repeating a complete cycle and returning to idle. Distinguish a bounded cache from unbounded growth. Inspect ownership before adding collection calls.
Decide whether to keep the change
Change one dominant cost and rerun the same workload. Compare correctness, memory, battery or server cost, and visual fidelity where affected. Watch for work shifted to startup or another user action. Report baseline, result, conditions, sample size, and remaining uncertainty. If the difference is within normal variation, treat the gain as unconfirmed. If measurement is unavailable, provide a reproducible check and label the expected benefit as a hypothesis.
Decision example
If search results arrive quickly but typing still stutters, replay the interaction with a local fixture of identical size. If the stall remains, profile rendering and filtering before changing network behavior. Compare input delay on the same device.


