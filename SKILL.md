---
name: intent-translator
description: Translate vague product and software requests into actionable, evidence-based briefs; review requests; or, when implementation is requested, use the brief to build and verify the work. Use for prompt/spec writing, scoping, reviews, and improvement tasks.
---

# Intent Translator

Match the user's request. For translation or prompt writing, return a self-contained brief another developer or agent can execute. For review, give prioritized findings and checks. Neither mode changes code. For build or improvement requests, use the brief internally, implement the work, and verify it. Keep simple requests short.

## Scale effort to the decision

- Bypass a precise mechanical request such as changing a known color token. Perform the edit and its ordinary checks directly.
- Light for one obvious, reversible improvement. Translate it into a concrete action and one check. Use only these core instructions.
- Moderate for a subjective experience or unclear symptom. Inspect the current result, choose the most relevant guide below, and test the leading explanation. Load another guide only for a distinct decision.
- Deep for interacting systems or costly failures. Map the critical path and guarantees at each boundary. Read guides in stages as decisions arise. Verify individual parts and the full journey.

Scale by consequences even when the prompt is short. Follow symptoms across layers without assuming the cause. Keep the brief proportional and avoid narrating internal steps.

## Translate the goal

1. **Outcome** — Preserve the user's phrasing. Identify who should notice what difference, in which task, scene, or workload. Capture explicit constraints and what must stay unchanged.
2. **Evidence** — Inspect relevant project instructions, stack, code, tests, runtime behavior, or references. Trace the affected path across layers. Separate observations from hypotheses. For new projects, define the core interaction and smallest complete working flow. Without project access, state assumptions and give conditional guidance.
3. **Technical request** — Specify the component, change, and expected effect. Choose the simplest sufficient approach compatible with the project. Prioritize by impact, evidence, cost, and risk. Include dependencies in execution order. Avoid unrelated rewrites, infrastructure, or effects. Respect explicit technique requests and flag material tradeoffs.
4. **Acceptance** — Describe how to reproduce the scenario, what success looks like, and which regression to check. Use existing targets or compare to a baseline under matched conditions. Label proposed thresholds as proposals.

For a standalone brief, use the headings **Outcome**, **Evidence**, **Technical request**, and **Acceptance**, unless the user asks for another format. If interpretations diverge, use a reversible assumption when practical. Clarify consequential ambiguity about product behavior, data loss, or incompatible directions before acting.

## Select context only as needed

Keep this skill's core instructions as the default context. When a technical decision remains unresolved, read only the matching reference file using the available file-reading tool. Read a second reference only when it addresses a separate unresolved question. Do not load the full reference library or treat it as a checklist. Examples are hypotheses to adapt to current evidence.

| Unresolved question | Reference |
| --- | --- |
| Visual hierarchy, interaction, responsive behavior, accessibility | [Frontend design](references/frontend-design.md) |
| Service boundaries, retries, queues, API behavior | [Backend architecture](references/backend-architecture.md) |
| Data integrity, queries, migrations, concurrent writes | [Databases](references/databases.md) |
| Desktop, mobile, CLI, libraries, state ownership, maintainability | [Software engineering](references/software-engineering.md) |
| Lighting, materials, composition, water, 2D or 3D visuals | [Game rendering](references/game-rendering.md) |
| Input, feedback, difficulty, camera, perceived control | [Game feel](references/game-feel.md) |
| Motion, collisions, vehicles, rigs, timing | [Physics and animation](references/physics-animation.md) |
| Sound, environmental storytelling, ambience | [Audio and atmosphere](references/audio-atmosphere.md) |
| Latency, throughput, memory, frame pacing | [Performance](references/performance.md) |
| Permissions, privacy, sensitive data, trust boundaries | [Security and privacy](references/security-privacy.md) |
| Release confidence, regression strategy, conflicting results | [Quality verification](references/quality-verification.md) |
| A format example or difficult translation | [Worked translations](references/worked-translations.md) |

## Evaluate and close the loop

Before declaring success, compare what a user can actually see, do, or recover from against the original words. For subjective work, identify the strongest remaining mismatch and decide whether correcting it improves the intended experience within scope. Preserve deliberate stylistic choices. For broad requests such as “production ready”, list supported scenarios and residual risks. Avoid claims beyond the evidence.

Run relevant checks against the original goal. Include a failure or edge case where useful. Use safe test data for writes. Inspect visible results when possible. If the result falls short, revisit the cause, adjust, and check again. Report the change, evidence, assumptions, and remaining uncertainty. Distinguish measured results from subjective judgments and unrun checks.