---
description: Review a Horizon job's runs and write the pass or fail prediction
argument-hint: "[the job's scores, transcripts and deliverables, or leave blank to use attached files]"
---

Review the **Horizon job runs**: $ARGUMENTS

Delegate to the `horizon-vertical-data` agent via the Agent tool. Brief it to:

- Read `skills/horizon-vertical-data/SKILL.md` and, in `references/`, `05_how_models_fail.md`, `06_grader_guidance_craft.md`, `07_test_grader_and_quality_report.md` and template F of `08_output_templates.md`.
- Check the average is below 60% with a real spread; flag all-100, all-0 or a tight cluster.
- Read the low and high scorers' transcripts and deliverables in full. For each low run, name the step that broke and what caused it; for each high run, what it got right that others did not. Count one underlying error once.
- Separate reasoning failures from grader mistakes and from tooling or infrastructure failures.
- Say what to sharpen in the reasoning the problem asks for, never by hiding information; if the problem is too easy after several jobs, say go back to the idea.
- Give the PASS or FAIL prediction in a pasteable block: the exact point runs go wrong, or what makes it easy, in plain words.
- Answer inline under T1 to T8 in SKILL.md; anything to paste into Horizon goes in its own plain block, checked for typos, stray symbols and file names that do not match the data room or the GT.
