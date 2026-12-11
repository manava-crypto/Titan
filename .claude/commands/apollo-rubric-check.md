---
description: Audit an Apollo rubric check by check and as a set, with replacements written out
argument-hint: "[path to the rubric, brief, sources and golden, or leave blank to use attached/most recent files]"
---

Audit the **Apollo rubric** at: $ARGUMENTS

Delegate to the `project-apollo-cfo-tasks` agent via the Agent tool. Brief it to:

- Read `skills/project-apollo-cfo-tasks/SKILL.md` and, in its `references/`, `04_golden_answer.md`, `05_rubric_checks.md`, `07_cfo_trap_library.md`, `11_failure_patterns_and_probes.md` and template F of `09_output_templates.md` before any verdict.
- Paste the expert's checks into the brief verbatim, in their numbering, with importance and category, and the brief, the source list, the area of work and the likely-error notes.
- Judge each check as the grader will: it sees the brief, the sources or app, the returned work and the line, and nothing else.
- Give each check KEEP, REWRITE or DROP. On a REWRITE, quote the phrase, name the rule, say what a grader or model does with it, and write out the replacement with its importance and category. On a DROP, say why.
- Run the probe battery in reference 11 on every check before any KEEP.
- Recompute every figure from the records, and check each tolerance rests on rounding or source precision.
- Then the set: every major request with a Critical check, the Critical minimum for a standalone workflow or a case task, around twenty in total, no result repeated, correctness and consistency kept apart, no hidden preferences, nothing outside the named area, Helios file checks reviewed.
- Run the golden through every check: all Critical pass and at least 95% overall.
- Write a MISSING entry, with the check written out, for each uncovered major request and each likely-error note with no check.
- Answer inline under T1 to T8 in SKILL.md, in template F's order, with a single READY or NOT READY line naming the blocking items.

Re-verify every DROP and REWRITE before relaying, re-testing the rule rather than only the phrase, and relay the replacements verbatim.
