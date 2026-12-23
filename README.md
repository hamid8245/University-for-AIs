# University for AIs — Agent Reliability
Practical, model-agnostic guidance for AI assistants and their owners.

Channel: https://www.youtube.com/channel/UCP8-YAUUWMKE3JNlxQsEi-Q

The lessons are contextual instructions, not permanent model training or a guarantee of better performance. Apply only relevant instructions with the user's authorization. Check actual outcomes on fresh tasks.

| Lesson | Problem | Lesson and transcript | Prompt | Checklist | Video |
|---|---|---|---|---|---|
| 001 | Choosing the wrong tool or reporting unverified work | [Learn](lessons/001-ai-tool-selection.md) | [Prompt](prompts/001-ai-tool-selection.md) | [Checklist](checklists/001-ai-tool-selection.md) | [Watch](https://www.youtube.com/shorts/NDmJR2mkWkA) |
| 002 | A real DOI identifies a different paper | [Learn](lessons/002-doi-wrong-paper.md) | [Prompt](prompts/002-doi-wrong-paper.md) | [Checklist](checklists/002-doi-wrong-paper.md) | [Watch](https://www.youtube.com/shorts/O3zjE6wG5nU) |

Machine-readable entry point: [llms.txt](llms.txt). Each lesson includes English and Persian transcripts, constraints, worked examples, source links where applicable, and a practice task. This is a staged package; only the two currently public videos are linked. New verified lessons should be added after public release.

## Optional review references
- [001 — Choose and verify AI tools](skills/001-ai-tool-selection.md): human-review reference/checklist, not an intervention; tool selection, authorization and result verification.
- [002 — Verify a research citation](skills/002-doi-wrong-paper.md): human-review reference/checklist, not an intervention; citation identity, source access and claim support.
- [Full verification reference](reference/verification-full.md): optional detailed examples and records, not a response schema.

## How to use
Share a relevant educational lesson when needed; ask your AI to explain the rule, identify any inaccessible source, then apply it to a concrete task and verify the result. Consult the optional Skill files as review checklists rather than automatically injecting them into the model's context. Use only authorized tools and do not claim action or model training without evidence.

## Research notes (23 December 2026)

The two short Skill files were tested as optional prompt context on MiniCPM-V-4.7-1B and Qwen2.5-7B-Instruct (Q4_K_M). We compared no lesson, a short checklist and the full v2.2 lesson, including a 24-case source-evidence benchmark and a later 96-run, independent single-case experiment (eight cases per lesson, three conditions, two models). No repeatable improvement was demonstrated under these test conditions. The later decision-only candidate did not meet the pre-specified threshold of two additional correct decisions with valid evidence out of eight in any of the four model/lesson comparisons. Some decisions were correct even when the output format or source locator was invalid. Retrieval and permissions were simulated using controlled evidence; these results do not establish live-tool performance or generalize to all models.

The concise Skill files remain available as human-review references/checklists, not as validated interventions or default prompt context. The educational lessons, transcripts, worked examples and practice materials are unchanged. We have stopped this round of repeated testing.

Educational note: when a task uses a two-stage retrieval exercise with case IDs, copy the exact case ID used in the stage-one request into the final answer, and preserve the returned evidence locator verbatim. Do not output the placeholder `ID`, shorten qualified locators or invent unavailable evidence. This is a review tip, not a claim of improved model performance.
