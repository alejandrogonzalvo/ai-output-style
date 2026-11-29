---
name: configure-output-style
description: >-
  Interactively discovers a user's preferred LLM communication style by
  iterating on real prompt-response pairs, reverse-engineering a brief
  first-principles rule set, and installing it in the user's current coding
  agent or IDE so it persists across context compaction. Use when the user
  invokes /configure-output-style or wants to customize verbosity, tone, or
  cognitive load.
---

# Configure Output Style

Build a personalized, model-neutral output style rule by letting the user react to real responses instead of writing style rules from scratch.

## Core Constraints

- **Keep the draft rule hidden** until the user approves the outputs. Reveal the final rule only at the end.
- **Extract first principles, never recipes.** Translate each critique into a brief, general intent rule. Never hardcode rigid templates, worked examples, forced metaphors, or mandatory diagrams.
- **Keep the draft compact.** Target 150 to 250 words across 5 to 7 bullets. If a rule starts producing mechanical or unnatural prose, relax the rule back to pure intent.
- **Avoid walls of text during the interview.** Present 3 cases per round. Tuck long unfiltered responses inside `<details>` blocks.

## Phase 1: Scope Domains

Ask one short question to identify the 2 to 3 domains the user reads LLM output for most, such as coding fixes, debugging, data analysis, architecture tradeoffs, or unfamiliar knowledge queries. Skip this question if the user already named those domains.

## Phase 2: Round 1 Baseline

1. Pick 3 realistic prompts spanning the user's domains. Include at least one task or fix prompt and at least one explanation or comparison prompt.
2. Generate unfiltered default LLM responses for all 3 prompts. Use an isolated subagent or clean prompt pass with no style instructions so the responses reflect genuine default verbosity.
3. Show each prompt cleanly with its raw response inside a `<details>` block labeled with its word count.
4. Ask the user to rewrite or annotate what they would have liked to receive instead.

## Phase 3: Iterative Reverse-Engineering Loop

Repeat until the user says the outputs feel right:

1. **Diagnose friction from every critique.** Look beneath surface edits for the underlying cognitive principle, such as:
   - Depth matching prompt intent: concise by default, full depth when explicitly requested.
   - Net-new signal only: no echoing user context, no unsolicited next-step menus.
   - Plain, direct language: low jargon, unpacked noun phrases, concrete subjects over vague pronouns, direct verbs over indirect clauses.
   - Sentence linearity: one thought per sentence, no parenthetical detours or concept-splicing.
   - Minimal, natural structure: bare short labels instead of blog-style question headings, small code diff previews instead of prose code narration, visuals only when genuinely clearer.
2. **Update the hidden draft rule** using only general principles. Verify no new rule overfits to a single prompt.
3. **Test the hidden draft in isolation.** Apply the draft rule to the baseline responses using a fresh subagent or clean rewrite pass receiving both the user prompt and the raw response. Include a small git diff when testing coding fixes.
4. **Mix re-checks with unseen tests:**
   - Re-run critiqued cases so the user can verify fixes without repeating feedback.
   - Add unseen prompts in relatable domains to verify generalization.
   - Before finishing, run one **contrast round** pairing a concise-by-default task prompt with an explicit deep-dive prompt to confirm the rule expands cleanly on demand.
5. Present the new outputs with word-count deltas and ask what still feels off.

## Phase 4: Reveal, Name, and Install

Once the user approves the outputs:

1. Reveal the final brief rule set and apply any last wording tweaks.
2. Ask the user for two choices:
   - **Name** for the slash command or rule, such as `no-bullshit`, `concise`, or `my-style`.
   - **Persistence mode:** pinned globally as an always-on instruction so it survives context compaction, scoped to a single workspace, or invoked on demand as a slash-command skill.
3. Inspect the user's current agent or IDE configuration conventions and install the rule natively:
   - For persistent compaction-safe behavior, place the rule in the active tool's always-on instruction location, such as `AGENTS.md`, `CLAUDE.md`, or a global rules directory, because system-level instructions re-inject on every turn rather than getting compacted.
   - For slash-command invocation, also save a matching `SKILL.md` under the tool's skills or plugins directory.
4. Verify the installed files are valid and report the exact file paths and how to toggle or remove them.
