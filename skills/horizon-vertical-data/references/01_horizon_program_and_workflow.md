# 01 · Horizon and its workflow

From the Horizon onboarding guide for Vertical Data, Investment Finance (Q4), and the onboarding mock problem.

## What the work is

Horizon builds simulation environments that AI models train in. A model attempts a realistic piece of work, an AI grader scores the attempt against an answer key using the writer's written guidance, and the model learns from the score. Each unit of work is a problem. Vertical Data tests reasoning failures: the agent works from files and can run code.

## Words you will see

- Problem: one task the writer builds: a problem statement, input files, a correct answer and grading.
- Environment: the folder the problem lives in. Each workflow comes with a shared environment that holds its data room.
- Data room: the purchased files for the workflow. The writer picks the ones the model needs and builds the GT from them.
- Problem Data: extra input files the writer uploads, only when the data room is not enough.
- Ground Truth (GT): the correct answer, the finished files a senior reviewer would sign off on.
- Grader guidance: plain-English instructions that tell the grader what to check when it compares a run with the GT.
- Job and runs: a job runs the model on the problem several times (about ten attempts, one to five hours), and the grader scores each run.
- Test Grader: scores the GT as if it were a run, using the writer's guidance. It answers one question: does the guidance recognise the right answer?
- Quality Report (Env Linter): automatic findings on the problem. Review Guidance: advice on the draft guidance.

## Building a problem in the editor

1. Claim: open the Create tab and click Claim on the workflow.
2. Pick the environment: on Choose an environment, select the workflow's shared environment and click Start problem. If none shows, ask the team lead before clicking Use my own files.
3. Pick the files: tick the files the model needs in the Data Room section. Nothing is included until it is ticked.
4. Build: put the finished answer files in Ground Truth, then write the problem statement and the grader guidance.

## The clock and the check-ins

- Seven days to build the training problem; the clock starts on Continue to training.
- The team lead checks the setup before the first job, unlocks two jobs per check-in, and checks again at the Pre-Review QA. Failed or stopped jobs do not count towards the two.
- Send the team lead the idea before building.
- Reply to team lead feedback within three days, or say you cannot.
- Writers coming from Q3 build from the purchased data in the data room; duplicates and re-skins are not delivered.

## The bars

- Test Grader at 90/100 or above before launching a job. A self-score of 97 to 100 usually means the guidance is loose enough to leak the answer.
- Job average below 60%, with a real spread, such as 20% to 85% across ten runs. All-100, all-0 or one tight cluster is wrong.
- Review Guidance with no must-fix findings alongside a settled Quality Report before sign-off; every warning or note is fixed or carries a line on why it stays.
- Any edit, a typo in the grading included, means a new job and a new Quality Report.

## Order of work

Idea to the team lead → claim and pick the environment → tick the files → write and freeze the statement → build the GT against it → write the guidance → Test Grader to 90+ → team lead check → job → read the runs → Quality Report → iterate (each edit re-runs) → submit for the team lead's check → go-ahead → close-out write-ups.

A re-run after feedback throws away any write-ups already done, so the close-out starts only after the go-ahead.

## The mock problem (assessment step)

The onboarding assessment has a lighter version: the data room and GT are loaded and fixed, and the candidate writes only the statement and the guidance, runs Test Grader and pre-job QA, marks it complete, and predicts PASS (runs would average 60% or more) or FAIL. The case instructions are missing on purpose, so anything the work depends on (the date, who it is for, a rule, a definition, a threshold, what the deliverable must contain) has to be carried into the statement. Reference 09 walks through one.
