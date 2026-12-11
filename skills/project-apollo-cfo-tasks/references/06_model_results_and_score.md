# 06 · Model results and the score

From the guide, sections 8 and 9.

## Inspect the model's answer

Run AI Model on the current version, then Grade AI Model once the outputs are ready. Open the returned files. For each disputed mark, record which check was graded, what the model returned and where the evidence was found. Look for incorrect passes as well as incorrect failures: a pass on a check the work does not meet inflates the score as surely as a wrong fail deflates it.

For each grade, the copilot answers AGREE or DISPUTE. A DISPUTE names whether it is an incorrect pass or an incorrect fail, quotes the check, says what the returned work shows and where, and says whether the fix belongs to the check's wording (regrade) or to the grade alone.

## Check a score

Critical checks only: the number passed over the number graded. Passed 4 of 10 is 40%, within the target. Non-critical checks stay out of the calculation and have no separate difficulty target.

Report the score after the disputes are settled, and say which way each settled dispute moved it.

## Find out why the score is high

- **The answer is obvious from one file.** Look for a genuine decision that depends on a second source. Add the relevant approval, version history or exception record, and make sure it changes the outcome.
- **The prompt gives away the solution.** Remove the suggested method or hint. Keep every fact needed to choose the right approach.
- **The model passes with missing work.** Replace "if included" wording with an explicit expected result. Cover any required decision the rubric missed.
- **Most checks reward presentation.** Move cosmetic refinements to Non-critical where appropriate, keep the checks that protect usability, and restore balance by testing the decisions the brief already requires.
- **The model genuinely solved it.** Increase the work with a realistic exception or a second decision. Agree any change of scope, and update the sources, golden and checks together.

Reference 08 gives the decisions worth adding by area, and the order to try them in.

## Is a low score meaningful?

Trace each failure to its earliest cause. A wrong source version may affect a calculation, a table and a recommendation. Record the original mistake once and list its consequences, then check whether correcting the first mistake would also fix the others.

Report both numbers: the Critical pass rate, and the independent root causes behind the failures. A 30% score whose seven failures all trace to one misread record says the task turns on one decision; a 30% score with four independent root causes says the task is hard in four places. The guide's target is met either way, but the first is fragile, and the reviewer will ask.

Fix access problems, missing inputs and unfair checks first. Keep valid easy checks when they protect an essential requirement.

Never narrow the tolerance, add an arbitrary trap or remove correct passes just to change the score.

## When something changes

- New prompt, files or app data: run the model again and grade the new answer.
- Rubric wording only: regrade the existing answer.
- Corrected golden: repeat the reference checks and refresh any grades affected by the correction.

## What a model-results review covers

1. Every disputed mark, AGREE or DISPUTE, with the evidence.
2. A sweep for incorrect passes the expert did not dispute: read every passed Critical check against the returned files.
3. The Critical pass rate, passed over graded, against 40%.
4. Each failure traced to its earliest cause, with consequences listed under it.
5. Any failure caused by access, a missing input or an unfair check, which comes out of the reading before anything else.
6. If above target: the row of the table above that applies, the decision from references 07 and 08 that would add the work, the record it needs, and what has to be rerun.
7. If the model genuinely solved it: say so plainly. That is a finding about the task.
