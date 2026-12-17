---
name: intent-translator
description: Turn informal software and game ideas, creative direction, subjective feedback, and unclear symptoms into technical prompts, specs, or verified changes. Use for ambiguous goals such as premium UI, sluggish performance, visual realism, or game feel. Skip routine reviews and precise mechanical edits.
---

# Intent Translator

For translation, return a self-contained technical brief. For review, prioritize findings and checks. In either mode inspect read-only and write only explicitly requested artifacts. For implementation, keep the brief internal, make the change and verify it. Keep simple requests short.

## Scale effort to the decision

- Bypass a precise mechanical request such as changing a known color token. Perform the edit and its ordinary checks directly.
- Light for one reversible improvement with a clear cause. Use the core alone for one action and one check.
- Moderate for subjective feedback or unclear symptoms. Inspect the current result. Choose the smallest check that distinguishes plausible causes before prescribing a fix.
- Deep for interacting systems or costly failures. Map the critical path and guarantees at each boundary. Read guides in stages as decisions arise. Verify individual parts and the full journey.

Scale by consequences even when the prompt is short. Follow symptoms across layers without assuming the cause. Keep the brief proportional and avoid narrating internal steps.

## Translate the goal

1. **Outcome** — Identify who should notice what difference, in which task, scene, or workload. Preserve the user's creative direction, supplied facts, existing interactions and constraints unless asked to change them. Account for target hardware, input and performance budgets where relevant.
2. **Evidence** — Inspect relevant project instructions, stack, code, tests, runtime behavior, or references. Trace the affected path across layers. Separate observations from hypotheses. For new projects, define the core interaction and smallest complete working flow. Without project access, state assumptions and give conditional guidance.
3. **Technical request** — Specify the component, change, and expected effect. Choose the simplest sufficient approach compatible with the project. Prioritize by impact, evidence, cost, and risk. Include dependencies in execution order. Avoid unrelated rewrites, infrastructure, or effects. Respect explicit technique requests and flag material tradeoffs.
4. **Acceptance** — Describe how to reproduce the scenario, what success looks like, and which regression to check. Use existing targets or compare to a baseline under matched conditions. Label proposed thresholds as proposals.

For standalone briefs, use the four headings above unless a short prompt or requested format works better. Recover the idea from context first. If missing, ask one focused question. Label assumptions and optional techniques. Never invent facts or silently add requirements. Prefer reversible choices. Clarify consequential ambiguity about product behavior, data loss or incompatible directions before acting.

## Select context only as needed

Read the linked guide only when it could change the next decision or check. Add one guide per distinct unresolved question as needed. Never preload the library. Treat examples as hypotheses. In Windows PowerShell, read Markdown with `Get-Content -Encoding UTF8`.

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

For implementation, run relevant checks against the original goal. Include an edge case where useful. Use safe test data. Inspect visible results when possible. If the result falls short, revisit the cause and adjust. Repeat affected checks after the final edit. Claim only what each check demonstrated. Distinguish source inspection, rendered appearance, exercised behavior and measured performance. Flag subjective judgments, assumptions and unrun checks.
