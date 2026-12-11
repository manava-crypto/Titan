# 05 · Writing and judging checks

From the guide, sections 5, 6 and 7. A rubric is the list of checks used to grade an answer. Each line is one criterion. A grader reads that line, looks at the returned work, and decides pass or fail.

## Turn one request into a check

1. **Pick one request.** Underline one thing the prompt asks for. Start with a result, decision or explanation that matters to the person using it.
2. **Find the evidence.** Work it out from the sources. Decide what the grader should be able to see in the returned work. If the method matters, the prompt must ask for visible workings.
3. **Write a pass statement.** A positive sentence naming the output, the specific result and what counts as correct. Supply the expected answer or the test in the check, so a grader can apply it without private notes.
4. **Set the boundary.** For a number: the unit, the period and the acceptable range. Base the range on rounding or source precision. Use an exact value only where justified, such as a discrete count.
5. **Assign importance.** Critical if missing it would leave a major request unanswered or make the result unsafe to use; state the professional principle behind it. Non-critical for a useful refinement.
6. **Try to break it.** Test a correct alternative and an incomplete answer. The alternative passes; the omission fails. If half the sentence can pass while half fails, split it.

## The worked check

The brief asks for the revised operating margin to one decimal place. The unrounded result is 18.24%.

Check: The reported revised operating margin rounds to 18.2% at one decimal place.
Critical · Numeric · Revenue and operating profit must cover the same period and entity. Check the calculation method separately if the brief requires workings.

## Sentence templates

- "The [deliverable] reports [specific outcome] for [scope or period] within [justified tolerance]."
- For a judgement: "The [deliverable] explains how [specific evidence] affects [decision]."

Replace each bracket with the actual test. For a judgement, name the evidence that would support a defensible choice; a recommendation passes with different wording if it explains the relevant constraint and its effect. Independent requests get separate checks.

## Categories, weak against better

- **Structural.** Weak: All sections are complete. Better: The exception log has a separate entry for each of the three affected teams, Sales, Operations and HR.
- **Logic.** Weak: The analysis makes sense. Better: The reconciliation counts the settlement shown in both bank exports exactly once.
- **Numeric.** Weak: The total matches the golden. Better: The approved total rounds to £24,500 to the nearest pound.
- **Methodology.** Weak: The right approach is used. Better: The reported average weights each rate by its transaction volume.
- **Formatting.** Weak: The output looks professional. Better: The requested chart is editable in the slide deck.
- **Consistency and coherence.** Weak: Everything ties. Better: The memo reports the same final total as the supporting table after rounding to whole pounds.

A useful check tells two people what evidence to look for and how to reach the same verdict. Pick the category that best describes what is being tested.

## The practice items, with answers

- Which check catches a missing section? "The commentary explains the impact of each risk identified in the supplied risk register" catches it, because the required risks are defined outside the answer. "If a risk is listed, the commentary explains its impact" passes an answer that lists none.
- The brief allows any layout. Which check is fair? "The summary identifies the highest-priority exception under the supplied ranking rule." Pinning it to "row 7 under Urgent" fails a correct answer laid out differently.
- The prompt asks for a total and a recommendation. Two checks, one for each result.

## How many checks

Around twenty in total, Critical and Non-critical together. Every major request has at least one Critical check. At least three Critical checks for a standalone workflow and ten for a case task. Add checks for uncovered requirements; never repeat a result to reach a count. One failed Critical check fails the attempt. Non-critical checks are reported separately.

## Checks that fit the deliverable

Start with the result the user needs. Add a file or presentation check when it tests something the brief requires or the user needs to use the output.

- **Workbook.** Trace key figures to the supplied inputs. Test live formulas by changing a relevant input in a copy. Recalculate and look for broken links or error values in required outputs.
- **Scenario model.** If a selector is required, test each requested case separately, recording the expected measure and range for each. Restore the starting selection.
- **Document.** Look for the requested conclusion and its supporting evidence. Check tables, headings and references remain readable in the finished file.
- **Slides.** Does the commentary explain the business impact? Compare charts and tables with the underlying analysis. Test native charts, labels or source footers only where required.
- **Across outputs.** Compare the same measure for the same population and date, after unit conversion and agreed rounding. Check separately whether each conclusion follows from the evidence.
- **App action.** The expected change is in the assigned workspace, on the named record, and nothing outside it changed; where the brief asks for a recommendation instead, the underlying records are unchanged.

## Correctness and consistency are separate

If the workbook carries a wrong total and the memo repeats it accurately, the numeric check fails and the consistency check passes. If the memo miscopies the workbook total, that is a separate error. Write the two as two checks.

## Hidden preferences

A matching font, frozen panes, calculation settings, a particular chart style or a specific tab order needs an explicit reason in the brief or the template. A general request for polished work does not establish those rules.

If Helios already checks a file issue, review that result before adding the same test to the rubric. Check work outside the named area only when the brief makes the wider scope clear.

## Expected values and tolerances

- Recompute every expected value from the records before it goes in a check, never from the golden's cells or a model's.
- State the unit and the period on every number.
- The tolerance follows the brief's rounding or the precision of the source: "rounds to 18.2% at one decimal place", "to the nearest thousand pounds", "within £1 of the bank total after rounding". Write down why.
- Exact only where justified: a count of exceptions, a document number, a date, a status.
- Where several answers are defensible, state the feasible set and the rule that bounds it ("on or before 24 December", "between the two approved scenarios").
- Never narrow a tolerance below what rounding or source precision supports to make a model fail.

## Method and working

If the method matters, the brief asks for visible workings and a separate Methodology check tests them. For a ratio rolled up across periods, segments or entities, the Methodology check states the relationship ("weights each rate by its transaction volume", "equals total gross profit divided by total revenue"). Where the brief asks for a working model, a pasted figure fails the method check even if the number is right.
