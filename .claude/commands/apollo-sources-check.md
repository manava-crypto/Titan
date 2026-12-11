---
description: Check an Apollo task's source files or assigned app for access, trap evidence, consistency and sanitisation
argument-hint: "[path to the source set, or leave blank to use attached/most recent files]"
---

Check the **Apollo sources** at: $ARGUMENTS

Delegate to the `project-apollo-cfo-tasks` agent via the Agent tool. Brief it to:

- Read `skills/project-apollo-cfo-tasks/SKILL.md` and, in its `references/`, `02_access_sources_and_apps.md`, `03_request_and_fair_traps.md` and template C of `09_output_templates.md`, plus `skills/project-titan-excel-tasks/references/04_file_preparation_and_integrity.md` and `13_human_voice_and_ai_tells.md`, before any verdict.
- Open every file in full and every app view the task needs. For workbooks, every sheet including hidden ones, notes, defined names, links, connections and file properties, opened once for formulas and once for cached values.
- Confirm each request in the brief can be completed from what is supplied.
- Walk every trap through the sources by identifier, date and status, and confirm the deciding record is present, readable and in the version the model sees.
- Check entity, period, units and currency agree across any reports the answer combines, including MockERP reports.
- For an app task, record the starting state and confirm it can be restored for the model run; for an app update, that the expected change and how to confirm it are specified; for a recommendation, that nothing requires the records to change.
- Check the file count is inside 10 to 50 for a file-based task and that each file earns its place.
- Sweep for personal details, private client information, and answers left in notes, hidden tabs or filenames.
- Run the build check over every file: fictional data has to read like a real export.
- Answer inline under T1 to T8 in SKILL.md, in template C's order, with a single READY or NOT READY line.

Re-verify every blocking finding before relaying, and keep the exact change on each one.
