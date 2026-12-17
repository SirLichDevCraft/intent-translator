# Quality verification

Start from the user's original phrase. Finish the sentence “Someone should now be able to …” and name the most important behavior that must remain unchanged. Pick the smallest observation that could disprove success. This makes the check useful even when the implementation seems convincing.
Choose evidence
Claim	Direct check	Common blind spot
Easier to use	Complete the main task with representative content and input methods	A polished default state hides recovery problems
More believable	Compare matched views and a moving sequence	A single camera angle hides broken shadows or sliding feet
Faster	Repeat a controlled workload and compare distributions	A warm cache or reduced output changes the result
More reliable	Interrupt an operation at its commitment boundary and retry	A success message can precede durable state
Easier to maintain	Exercise an existing consumer and trace a small future change	Lower line count can conceal new coupling
Ready to release	Run a clean build and critical journeys in a representative environment	Local defaults can differ from deployment
Exercise the boundaries
For logic changes, isolate the rule with focused tests. For storage or services, cover integration behavior where mocks cannot reproduce constraints or transaction timing. For full-stack work, follow one complete journey from user input to persisted state and back after reload. For multiplayer, compare perspectives after reconnect. Use synthetic data and isolated environments for side effects.

Include one likely failure and one regression relevant to the request. A retry test should check operation count and final state. A responsive layout test should include intermediate widths. A game replay should include both ordinary play and an interruption. Avoid adding unrelated test infrastructure for a small change.
Evaluate and iterate
Compare matched conditions and identify the strongest remaining mismatch. If a test passes but the experience still fails, question the proxy. Faster network time may leave a frozen UI. A higher average frame rate may hide worse hitches. Revise the diagnosis and rerun the relevant comparison after correcting it.

For broad builds, distinguish implemented behavior, verified behavior, and operational work that remains. Check configuration, recoverability, monitoring, and rollout only where the scope calls for them. Summarize evidence in plain language. Say which device, environment, or subjective judgment remains unverified. Never substitute a successful build for an observed interaction.


