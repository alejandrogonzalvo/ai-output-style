# ai-output-style

Two IDE-agnostic [Agent Skills](https://agentskills.io/) for lowering the cognitive load of LLM responses.

## Included Skills

- **`/configure-output-style`** (`skills/configure-output-style/SKILL.md`) — Runs an iterative feedback loop on real unfiltered LLM outputs, reverse-engineers a brief first-principles output style tailored to your brain, and installs it into your coding agent or IDE.
- **`/no-bullshit`** (`skills/no-bullshit/SKILL.md`) — My personal result from that loop: concise by default, full depth when asked, plain direct language, one thought per sentence, and a neutral voice.

## Install

Install with the Agent Skills CLI:

```bash
npx skills add alejandrogonzalvo/ai-output-style
```

Or copy the folders manually:
- Copy `skills/configure-output-style/` and `skills/no-bullshit/` into your agent or IDE's global or `.agents/skills/` folder.
- To pin `/no-bullshit` across context compaction, copy [rules/no-bullshit.md](rules/no-bullshit.md) into your tool's always-on instruction file (`AGENTS.md`, `CLAUDE.md`, or global rules directory).
