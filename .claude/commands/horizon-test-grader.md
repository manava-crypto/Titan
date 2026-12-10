---
description: Triage a Horizon Test Grader result, Quality Report or Review Guidance findings
argument-hint: "[the score and grader reasoning, or the findings, plus the guidance, statement and GT]"
---

Triage the **Horizon Test Grader result or Quality Report**: $ARGUMENTS

Delegate to the `horizon-vertical-data` agent via the Agent tool. Brief it to:

- Read `skills/horizon-vertical-data/SKILL.md` and, in `references/`, `07_test_grader_and_quality_report.md`, `06_grader_guidance_craft.md` and template E of `08_output_templates.md`.
- For a Test Grader result: read the reasoning, not just the score. Quote each thing it marked down and write the fix. The GT is fixed; only the guidance changes. Below 90, fix until it clears; at 97 to 100, tighten. Separate typos in the pasted copy from wording that needs to change.
- For Quality Report or Review Guidance findings: decide whose each one is, then ACCEPT with the fix, REJECT with a reason to paste that names the file and the spot, or ANTHROPIC ONLY. Never "not an issue" or "false positive" without evidence.
- List exactly which changes were made, line by line, and what must be re-run after them.
- Answer inline under T1 to T8 in SKILL.md; anything to paste into Horizon goes in its own plain block, checked for typos, stray symbols and file names that do not match the data room or the GT.

Quote the score, the grader's reasoning or the findings verbatim in the brief.
