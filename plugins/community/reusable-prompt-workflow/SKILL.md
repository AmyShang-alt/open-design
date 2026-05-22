---
name: reusable-prompt-workflow
description: Turn a free-form user prompt into a reusable Open Design workflow with planning, generation, review, and local validation.
od:
  scenario: prompt-workflow
  mode: scenario
---

# reusable-prompt-workflow (scenario)

Use this scenario when the user wants Open Design to interpret a natural-language request as a repeatable workflow instead of a one-off answer.

## Required outcome

Create or update a local project artifact that is driven by the user's prompt and shaped by a short discovery step when necessary.

The workflow should:

- clarify only the minimum missing inputs;
- commit to a concrete plan before writing files;
- produce visible output early;
- review its own work before handoff;
- keep the final response short and operational.

## Workflow

1. Read the user's prompt and normalize it into a concrete workflow goal, artifact kind, audience, and constraints.
2. If critical inputs are missing, ask a compact discovery form or a very small set of questions. Skip discovery when the brief is already actionable or the user explicitly says to just build.
3. Choose the correct working mode for the request:
   - prototype or product UI;
   - marketing or editorial page;
   - slide deck;
   - dashboard or tool UI;
   - other HTML artifact.
4. State the system you will use before building: visual direction, structure, and any governing constraints from the brief.
5. Write a short ordered todo plan before producing files. Keep todos atomic and update them as work completes.
6. Generate the artifact files in the project workspace. Prefer descriptive filenames and separate screens when the workflow calls for multiple user-facing surfaces.
7. Replace generic placeholders with concrete copy from the brief. If a real value is unavailable, leave a short honest placeholder instead of inventing data.
8. Run a self-check for obvious structural issues, then critique the work across clarity, hierarchy, execution, specificity, and restraint. Fix anything that falls below a usable bar before handoff.
9. End with a concise readiness summary that states what was produced, what was checked, and any remaining limitation.

## Guardrails

- Treat the user's prompt as the primary source of truth.
- Do not invent brand assets, statistics, repo owners, customer quotes, or external references.
- Keep the workflow pragmatic: ask fewer questions, but not zero when a missing answer would materially change the output.
- Produce implementation-ready artifacts, not screenshot-only mockups.
- Avoid filler sections, fake metrics, and generic feature grids.
- Prefer a scenario-style flow for multi-step prompt-driven work.
- Keep manifest behavior light; place detailed operating guidance here in `SKILL.md`.
