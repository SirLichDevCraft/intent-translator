# Intent Translator

An Agent Skill for turning vague product and engineering requests into focused, evidence-based briefs. For implementation requests, it helps shape the work, carry it out, and verify the result.

## Selective context

The core workflow is in `SKILL.md`. Domain-specific guidance and worked examples live in `references/` and should be loaded only when the task needs them.

## Install

Clone into a personal skills directory used by Codex and Qwen Code:

```sh
git clone https://github.com/SirLichDevCraft/intent-translator.git ~/.agents/skills/intent-translator
```

For a project-local install, clone into `.agents/skills/intent-translator` at the repository root.

Start a new agent session after installing so it can discover the skill.