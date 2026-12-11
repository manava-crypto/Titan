# Project Titan — Excel Task Authoring Framework

Project Titan is a programme in which an expert builds a real Excel job that leading AI models get wrong, then writes a rubric of pass/fail criteria that scores each model's attempt. This repository is the operating kit for that work: an agent, a skill, seven stage commands and fourteen references, built from the Titan task guide, the Titan rubric guide and the Excel rubric one-pager, with the Stellantis credit model repair as the worked fix-task example.

It also carries a second kit for Project Apollo, Aptura's Office of the CFO programme run in Helios: its own agent, skill, eight stage commands and twelve references, built from the Apollo expert guide. Both kits draw on a shared FP&A judgment reference distilled from openfpa, so the tasks they help build get their difficulty from finance decisions rather than volume.

## How Titan works

The expert hands a model the files they would hand a colleague, plus one prompt asking for the work. The model does the job in Excel, with no follow-up questions and no web access. The expert compares the model's workbook with their own answer and writes the rubric.

| | |
|---|---|
| The task | the exam |
| The prompt and files | the question |
| The model's output | a student's attempt |
| The rubric | the answer key |

An AI grader then opens each workbook, recalculates it, reads the reply, and marks one criterion at a time: met or not met. The score is the share of criteria met, each counting the same. The grader sees the prompt, the input files, the workbook and the reply, and nothing else — so anything the expert did not write down does not exist for it.

### The pipeline

Task side: the expert proposes the task → the programme screens it → the expert builds it on the task platform → the models run it → the expert writes the rubric → review and final QA.

Rubric side: the expert submits the rubric → a second reviewer rebuilds their numbers and tries the rubric on broken copies of the best output → the expert changes what comes back → final QA → task complete.

### A task has to be Real, Fair and Hard

**Real** — based on work the expert or their team have actually done, sanitised, testing how someone works in Excel. **Fair** — another expert, given only this prompt and these files, reaches the same answer, with no web access and no questions. **Hard** — leading models get it wrong; a one-formula exercise will not do it.

Fair and hard pull against each other. If two experts could defend different answers, the task is ambiguous rather than hard, and it will not be accepted: a model failing a vague brief says nothing about its capabilities.

### Three task types

**Build from scratch** — a brief and source documents; the model designs and builds the workbook, and it has to keep working when the inputs change. **Edit or extend** — a working workbook and a new input or requirement, taken forward in the workbook's own style, changing only what the request needs. **Fix a messy workbook** — an inherited, broken or half-finished workbook with a private defect list; the model finds and repairs the problems without breaking what already worked.

## The stages, and what the copilot does at each

| Stage | Command | What it does |
|---|---|---|
| Task screening | `/titan-task-check` | Judges Real, Fair and Hard; names the type; runs the before-you-submit list; checks the allowed range does not double as a defect map |
| Prompt check | `/titan-prompt-check` | Walks the prompt sentence by sentence, lists everything the answer depends on, cold-reads it, and writes the replacement wording |
| File check | `/titan-files-check` | Sweeps hidden sheets, comments, metadata, links and connections; checks provenance, features and format; runs the leakage sweep and the build check |
| Failure hunt | `/titan-failure-hunt` | Walks the best workbook cell by cell, then the others; classifies each failure by mode and category; counts one underlying error once |
| Rubric draft | `/titan-rubric-write` | Writes the criteria from the failure list, the prompt and the files, each tagged, with every figure recomputed from the inputs |
| Rubric check | `/titan-rubric-check` | KEEP, REWRITE or DROP on every criterion, then coverage, tags, contradictions and the four whole-rubric tests |
| Final QA | `/titan-final-qa` | Rebuilds every number, breaks the best output one defect at a time, tests a second valid approach, and runs the hand-over lists |

## The rules the framework enforces

**Write every criterion so a correct workbook passes it.** Describe what good looks like, not the mistake that was seen. A criterion that names the mistake can be passed by a different wrong answer; one that names the right result cannot.

**One check per criterion, one sentence, eight to twenty words**, readable on its own, naming things by their label and never by cell reference, with exact numbers to three significant figures — counts, dates, IDs and labels matching exactly, everything else within one per cent, a band for values near zero — the source named wherever inputs could conflict, and a Method criterion for every calculated key value.

**Tag Outcome or Quality**, adding Domain Specific only where a field convention applies and the prompt sets that audience. Four questions settle it, and the first does most of the work: if the prompt, an input file or the template fixes it, it is Outcome even when it feels like a judgement call.

**Never write a criterion for anything already checked on every task** — live formulas, formula hygiene, working checks, merged cells and units, hashes and cut-off text, file basics. A broken one of those is an escalation to the platform, not a criterion.

**A rubric has to pass the best work, fail what would be sent back, resist pasted values and IFERROR, and accept a defensible alternative.** At least ten criteria, around twenty for a complex task — starting points, never targets.

**Count one underlying error once.** A wrong source input flowing consistently through the workbook is one source error, not one per affected cell. A summary that independently stops updating is a separate linking error.

**Everything has to read as expert-built.** The prompt, the scenario, every input file, the workbook and the criteria. Reference 13 lists what reads as generated — in prose and in a workbook's structure, formatting, data and file properties — and what a real working file carries instead.

**Difficulty comes from decisions, not volume.** On finance work, reference 14 gives thirty-four patterns where models take a shortcut — a month that is not closed, a seam between sources, a ratio averaged instead of recomputed, cash lumps smoothed into weeks, an impairment run through the operating story, intercompany left in, a facility sized without its buffer or timing — and the materiality test: work the shortcut's answer, and if it lands inside the tolerance, the trap catches nothing.

## Project Apollo

Apollo experts take an approved proposal through Write the task, Review the task and QA the task in Helios: a brief, 10 to 50 source files or an assigned app (Xero, Coupa, Salesforce Sales Cloud, SharePoint, Workday HCM, MockERP), their own golden answer, and a rubric of yes/no checks. It covers FP&A, reporting and close, reconciliations, audit and controls, and tax.

It differs from Titan in ways the copilot keeps apart. Checks carry Critical or Non-critical importance and one of six categories, and each Critical check states its principle. Tolerances come from rounding or source precision. The golden must pass every Critical check and score at least 95%. The model should pass 40% or fewer of the Critical checks, reached only through decisions — never by narrowing a tolerance, adding an arbitrary trap or removing a correct pass. Around twenty checks, with at least three Critical for a standalone workflow and ten for a case task. Each trap has a private likely-error note: the shortcut, the evidence that rules it out, the correct treatment and what would change.

| Stage | Command | What it does |
|---|---|---|
| Task design | `/apollo-task-design` | Chooses the load-bearing and independent decisions, walks each through the sources, writes the likely-error notes, runs the materiality test and the pre-run estimate against 40% |
| Brief check | `/apollo-prompt-check` | Vague request, walkthrough, unclear edit, hidden expectations; the replacement wording |
| Sources and app | `/apollo-sources-check` | Access, trap evidence in the version the model sees, entity-period-unit consistency, starting state, 10 to 50 files, sanitisation |
| Golden check | `/apollo-golden-check` | Completeness, traceability, one source version, cross-file agreement, the 95% golden pass check |
| Rubric draft | `/apollo-rubric-write` | Critical checks for every major request and every likely-error note, deliverable checks, justified tolerances |
| Rubric check | `/apollo-rubric-check` | KEEP, REWRITE or DROP on every check, then coverage, minimums, bundling, hidden preferences, alternatives |
| Model review | `/apollo-model-review` | AGREE or DISPUTE each grade, incorrect passes, the Critical score against 40%, root causes, what to add and rerun |
| Ready to submit | `/apollo-final-qa` | The guide's six ready-to-submit items, ticked from evidence |

## Where the FP&A material comes from

Reference 14 and Apollo's trap library are distilled from openfpa, an agent workbench for FP&A: its CFO judgment layer, its executable diagnostics (unclosed-month margin spikes, opening working-capital seams, unfinanced cash troughs, EBITDA-to-cash gaps, unmapped accounts), its 13-week cash and close workflows, its segment roll-up and divestiture work on Fox Factory's public filings, and its back-testing discipline. The Python kernel, command line and company-memory machinery did not carry across: a model in these programmes cannot run them, and they are about doing FP&A rather than authoring tasks. The worked examples in Apollo reference 10 recompute openfpa's 13-week schedule and Fox Factory's segment figures from source.

## Repository structure

```text
project-titan/
├── README.md                           # this file
├── CLAUDE.md                           # routing and house rules
├── .claude/
│   ├── agents/
│   │   ├── project-titan-excel-tasks.md
│   │   └── project-apollo-cfo-tasks.md
│   ├── commands/                       # one slash command per stage
│   │   ├── titan-task-check.md
│   │   ├── titan-prompt-check.md
│   │   ├── titan-files-check.md
│   │   ├── titan-failure-hunt.md
│   │   ├── titan-rubric-write.md
│   │   ├── titan-rubric-check.md
│   │   ├── titan-final-qa.md
│   │   └── apollo-*.md                 # eight Apollo stage commands
│   └── skills/
│       ├── project-titan-excel-tasks -> ../../skills/project-titan-excel-tasks
│       └── project-apollo-cfo-tasks -> ../../skills/project-apollo-cfo-tasks
├── rules/
│   ├── project-titan-excel-tasks.mdc   # Cursor rule for Titan work
│   └── project-apollo-cfo-tasks.mdc    # Cursor rule for Apollo work
└── skills/
    ├── project-titan-excel-tasks/
    │   ├── SKILL.md                    # operative rules for every stage
    │   └── references/
    │       ├── 01_titan_program_and_workflow.md     # pipeline, scoring, hand-overs
    │       ├── 02_task_design_standards.md          # Real, Fair, Hard; the three types
    │       ├── 03_prompt_standards.md               # say, leave out, worked contrasts
    │       ├── 04_file_preparation_and_integrity.md # sanitisation, provenance, tricks
    │       ├── 05_failure_taxonomy.md               # six modes, five areas, four categories
    │       ├── 06_rubric_criterion_craft.md         # the pattern and the twelve rules
    │       ├── 07_tagging_and_coverage.md           # tags, four questions, coverage matrix
    │       ├── 08_rubric_stress_tests.md            # shortcuts, broken copies, last tests
    │       ├── 09_output_templates.md               # templates A to H
    │       ├── 10_worked_examples.md                # Series A cap table; Stellantis repair
    │       ├── 11_failure_patterns_and_lessons.md   # how rubrics go wrong; probe battery
    │       ├── 12_checklists.md                     # task, rubric and final QA checklists
    │       ├── 13_human_voice_and_ai_tells.md       # making everything read as expert-built (shared)
    │       └── 14_fpa_judgment_and_headroom.md      # finance patterns, headroom levers (shared)
    └── project-apollo-cfo-tasks/
        ├── SKILL.md                    # Apollo rules, and where they differ from Titan
        └── references/
            ├── 01_apollo_programme_and_workflow.md  # Helios flow, QC labels, bars, reruns
            ├── 02_access_sources_and_apps.md        # apps by area, one decision walked, files
            ├── 03_request_and_fair_traps.md         # clear request, fair trap, likely-error note
            ├── 04_golden_answer.md                  # single and multi-golden, the 95% pass check
            ├── 05_rubric_checks.md                  # six steps, importance, categories, deliverables
            ├── 06_model_results_and_score.md        # disputes, the 40% score, root causes
            ├── 07_cfo_trap_library.md               # fair traps by area of work
            ├── 08_headroom_design.md                # assembling decisions under the 40% target
            ├── 09_output_templates.md               # templates A to I
            ├── 10_worked_examples.md                # guide check; 13-week cash; segment reporting
            ├── 11_failure_patterns_and_probes.md    # how Apollo work goes wrong; probe battery
            └── 12_checklists.md                     # stage gates and the six submit items
```

## Using it

In Claude Code, open this repository, type the stage command and attach the pack:

```bash
/titan-rubric-check
```

```bash
/apollo-task-design
```

Elsewhere, point any agent at `skills/project-titan-excel-tasks/SKILL.md` or `skills/project-apollo-cfo-tasks/SKILL.md` and it will load what each stage needs; Apollo also reads Titan references 04, 13 and 14, so keep the two skill folders together. For Cursor, the two rules in `rules/` apply automatically, each to its own programme's work.

## Sources

Built from the Titan task guide (eight sections: the idea, a good task, task types, the prompt, example, model failures, files, before you submit), the Titan rubric guide (nine sections: what a rubric is, five habits, what good looks like, four steps, find the failures, write each criterion, tag each criterion, good versus bad, before you submit), and the Excel failures and good rubrics one-pager (five failure areas, good versus weak criteria, the two criterion types, how many criteria). The Stellantis credit model repair supplies the worked fix-task example and the screening lessons in reference 11.

Apollo is built from the Aptura Office of the CFO expert guide for Project Apollo (ten sections: the approved proposal, what the model can access, a clear request and a fair trap, the human answer, what a rubric is, spotting a weak check, checks that fit the deliverable, the Helios checks, a score above target, and ready to submit). The shared FP&A judgment reference is distilled from openfpa (MIT), as described above.
