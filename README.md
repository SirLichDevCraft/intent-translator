# Intent Translator

> Turn broad product and engineering requests into concrete work grounded in project evidence.

Intent Translator is an [Agent Skill](https://agentskills.io/) for translating requests like “make this easier to use” or “make saving reliable” into clear outcomes, focused technical changes, and checks that show whether the work succeeded.

Use it to write a brief for another developer, review a proposal, or carry out an implementation request. It adapts its effort to the stakes and complexity of the task.

## What it does

- **Clarifies the outcome:** preserves the user's goal and constraints in concrete terms.
- **Starts from evidence:** inspects relevant project instructions, code, behavior, and tests before settling on a cause or solution.
- **Scopes the change:** identifies the component, expected effect, dependencies, and tradeoffs while avoiding unrelated work.
- **Defines acceptance:** describes how to reproduce the scenario, recognize success, and check a relevant regression.
- **Closes the loop:** for implementation requests, carries out the work and checks the result against the original request.

For a standalone brief, it uses four sections: **Outcome**, **Evidence**, **Technical request**, and **Acceptance**. Reviews return prioritized findings and checks.

## Selective context

The short [`SKILL.md`](SKILL.md) contains the core workflow and a decision map. It points to focused guides under [`references/`](references/) only when a specific decision needs them. Agents should load the relevant guide on demand instead of pulling the whole library into context.

| Topic | Reference |
| --- | --- |
| Visual hierarchy, interaction, responsive behavior, accessibility | [`frontend-design.md`](references/frontend-design.md) |
| Service boundaries, retries, queues, API behavior | [`backend-architecture.md`](references/backend-architecture.md) |
| Data integrity, queries, migrations, concurrent writes | [`databases.md`](references/databases.md) |
| Desktop, mobile, CLI, libraries, state ownership, maintainability | [`software-engineering.md`](references/software-engineering.md) |
| Lighting, materials, composition, water, 2D or 3D visuals | [`game-rendering.md`](references/game-rendering.md) |
| Input, feedback, difficulty, camera, perceived control | [`game-feel.md`](references/game-feel.md) |
| Motion, collisions, vehicles, rigs, timing | [`physics-animation.md`](references/physics-animation.md) |
| Sound, environmental storytelling, ambience | [`audio-atmosphere.md`](references/audio-atmosphere.md) |
| Latency, throughput, memory, frame pacing | [`performance.md`](references/performance.md) |
| Permissions, privacy, sensitive data, trust boundaries | [`security-privacy.md`](references/security-privacy.md) |
| Release confidence and regression strategy | [`quality-verification.md`](references/quality-verification.md) |
| Worked examples and brief format | [`worked-translations.md`](references/worked-translations.md) |

## Example requests

- “Turn ‘make offline sync trustworthy’ into an implementation brief. Inspect the current sync flow first.”
- “Review this proposal for data-loss risks. Give me prioritized findings and checks.”
- “Make the save flow more reliable. Investigate the failure, implement the smallest suitable fix, and verify recovery after interruption.”

## Install

Codex and Qwen Code can discover personal skills from `~/.agents/skills/`. This also makes the skill available to their ACP sessions in Zed.

**macOS or Linux**

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/SirLichDevCraft/intent-translator.git ~/.agents/skills/intent-translator
```

**Windows PowerShell**

```powershell
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
git clone https://github.com/SirLichDevCraft/intent-translator.git "$HOME\.agents\skills\intent-translator"
```

For a project-only install, clone into `.agents/skills/intent-translator` at the repository root. Start a new agent session after installing.

## Repository layout

```text
intent-translator/
├── SKILL.md
└── references/
    ├── backend-architecture.md
    ├── databases.md
    ├── frontend-design.md
    ├── game-feel.md
    ├── game-rendering.md
    ├── performance.md
    ├── physics-animation.md
    ├── quality-verification.md
    ├── security-privacy.md
    ├── software-engineering.md
    ├── audio-atmosphere.md
    └── worked-translations.md
```