# 07 · Test Grader and the Quality Report

## Test Grader

Test Grader treats the GT as a run and scores it with the guidance. The GT is the right answer, so the guidance should score it high.

- 90/100 or above before launching a job.
- Below 90: the guidance is the problem. The GT is fixed. Read the grader's reasoning, find the check it marked down or the wording it complained about, and fix the guidance.
- 97 to 100: usually the guidance is loose enough to leak the answer. Tighten it.
- Re-run after every change; it takes a few minutes and can run while you work.
- Scores move a little between runs. Fix what the reasoning names, not the number.

What the grader commonly deducts for, seen on the mock:
- typos and stray symbols (a currency symbol from another country, "all if" for "all of");
- a deliverable name in the guidance that differs from the GT's file name;
- a check that names one location in the GT when the property is split across tabs;
- a check that is ambiguous about a ratio's change (percent change or percentage points);
- a reuse check that implies more than the GT supports (fixed formula ranges will not take a restated ledger with extra rows, so say "pasted over the same rows").

## Quality Report (Env Linter) and Review Guidance

Before acting on a finding, decide whose it is. Only writer-fixable findings (in the statement, the GT, the grading or the data) should change the problem. Model behaviour, tooling and infrastructure findings should not.

- ACCEPT: fix it, then re-run the job and the report.
- REJECT: the finding itself is wrong. Cite the file, page, paragraph or cell that proves it. A reviewer reads the reason word for word.
- ANTHROPIC ONLY: the finding is real but only Anthropic can fix the cause, such as a timeout or a tool that failed. Do not use Reject for these.

A reason that holds up names the file and the spot. "I disagree", "False positive" with no reason, "Not an issue", or "The data is correct" without saying where, gets sent back.

A worked rejection, for a finding that the problem is too easy because the statement gives the method: "The volume, new-product and current-year-unit rules set the method where two professional approaches give different numbers; without them the bridge has two defensible answers and no mix line to absorb the gap (problem statement, paragraph four; GT, the product-level bridge block)."

Review Guidance must show no must-fix findings alongside the Quality Report before the team lead signs off. Fix each warning or note, or say in a line why it stays.

## Re-run rules

Any edit means a new job and a new Quality Report, including a typo fix in the grading. If job after job the problem is still too easy, stop tuning and go back to the idea.
