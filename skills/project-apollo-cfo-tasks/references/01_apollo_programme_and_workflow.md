# 01 · The Apollo programme and its workflow

From the Aptura Office of the CFO expert guide, Project Apollo, sections 1, 8 and 10.

## What Apollo is

An expert whose proposal has been approved builds an Office of the CFO task in Helios: a brief, the sources or an assigned app, their own finished answer, and a rubric of yes/no checks. A model then does the work, a grader marks it check by check, and the expert reviews what came back. The guide covers five areas of work: FP&A, reporting and close, reconciliations, audit and controls, and tax.

## The flow

Write the task, then Review the task, then QA the task. In Write the task the expert starts from the proposal they submitted, keeps the parts that work, and uses the screening feedback to decide what to improve.

What to do first in each part of Helios:

- **Feedback from screening.** Read the requested changes. If one changes the scope or the files needed, agree it with the reviewer in the private Slack channel before building.
- **Task prompt and files.** Read the brief as the person doing the work. Open the sources and any assigned app. Check there is enough information to complete each request.
- **Golden answer.** Upload the expert's own finished work: the answer used to check the model's work. It may take more than one file.
- **Rubric.** The list of yes/no checks for the completed work.
- **Model results.** Open the files the model produced, check why it passed or failed, make any corrections, and submit the complete task for review.

## What the model can use

All essential instructions go in the prompt, and all necessary evidence goes in the supplied files or the assigned app. The expert's likely errors, worked answers and grading checks stay separate from anything the model receives.

## The QC labels in Helios

QC means quality control. Open a flagged item, compare it with the actual work and fix the underlying issue; a warning can be a false alarm.

- **Prompt QC.** Can someone finish the task with the supplied materials? Resolve missing constraints and conflicting instructions.
- **Golden QC.** Compare the human answer with the brief. Correct omissions, unsupported conclusions and inconsistent outputs.
- **Rubric QC.** Bundled checks, ambiguous wording, hidden requirements.
- **Rubric against the files.** Confirm the evidence supports the expected answer, and allow other valid treatments.
- **Rubric coverage.** Any major ask without a Critical check; overcounting as well as gaps.
- **Golden Pass Check.** The human answer passes every Critical check and reaches at least 95% overall.

## The model run

Run AI Model on the current version, then Grade AI Model once the outputs are ready. Open the returned files; the grade alone is not evidence.

What to redo after a change:

- New prompt, files or app data: run the model again and grade the new answer.
- Rubric wording only: regrade the existing answer.
- Corrected golden: repeat the reference checks and refresh any grades affected by the correction.

## The bars

- Golden: passes every Critical check and scores at least 95% overall, with the self-test result kept alongside the submitted version.
- Difficulty: the model passes 40% or fewer of the Critical checks. Non-critical checks are left out of the calculation and have no separate difficulty target.
- Size: around twenty checks; at least one Critical check per major request; at least three Critical checks for a standalone workflow and ten for a case task.

## Where this copilot sits

| Stage | Command | Template |
| Task design and headroom | `/apollo-task-design` | A |
| Prompt check | `/apollo-prompt-check` | B |
| Sources and app check | `/apollo-sources-check` | C |
| Golden check | `/apollo-golden-check` | D |
| Rubric draft | `/apollo-rubric-write` | E |
| Rubric check | `/apollo-rubric-check` | F |
| Model results review | `/apollo-model-review` | G |
| Ready to submit | `/apollo-final-qa` | H |

The copilot drafts what the expert asks for and checks what they have built. The task, the golden and the decision to submit stay the expert's.
