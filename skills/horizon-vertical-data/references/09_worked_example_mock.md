# 09 · Worked example: the onboarding mock

The onboarding mock asks candidates to keep the case confidential, so this example keeps the shape and the lessons and leaves out the company, the people, the files and the figures.

## The case

A consumer products maker with six product lines. One line was put on clearance in the current year; a new line launched partway through it. Revenue grew about 10% but EBITDA grew less and margin slipped. The CFO wants to know what moved EBITDA before the Board meets. Two inputs: an ERP sales extract by product and year, and a GL opex trial balance already mapped to EBITDA categories, including a credit balance and below-the-line D&A and interest. Deliverable: one workbook with a consolidated P&L for both years with $ and % changes and EBITDA margin, and an EBITDA bridge with fixed lines: opening EBITDA, volume, price, unit cost, four opex effects, closing EBITDA. The CFO reuses the model when the ledger is restated.

## The judgement call

Total units fell slightly while revenue rose. Valuing the volume change on company totals gives a negative volume effect; valuing it product by product at each line's own prior-year unit contribution gives a large positive one. That mix effect is the point a careful analyst gets right and a quick reading gets wrong. Two smaller ones sit beside it: the new line has no prior-year unit contribution, and the price and unit cost changes have to be valued on current-year units for the bridge to foot with no mix line.

## The fairness trade

The case's own bridge conventions (product-level volume at prior-year unit contribution; a new line's contribution all in volume) are method rules: without them, two professionals defend different numbers and there is no line to absorb the gap. So they had to go in the statement. The GT also valued price and unit cost on current-year units, which the case never said; that had to be added for the same reason. Once every method choice was stated, what was left was a well-specified build, and the honest prediction was PASS.

The lesson: when fairness forces the statement to give away every judgement call, the problem is too easy, and the fix is in the data and the premise, not the wording. Here the inputs were too clean: a handful of tidy sales rows and a ledger already mapped. A SKU-level or monthly export, returns on separate lines, a renamed product, or a ledger that does not tie to the sales system would have made the model find and reconcile the data, not just sum it.

## The statement

Written as a manager's request to a new analyst, about 300 words: the company and its six lines in a sentence, the clearance and the launch, the result and the Board date; the two files by exact name with their sign convention; the deliverable file name; the P&L lines listed in full with $ and % change and EBITDA margin; the bridge lines in order and "no others", landing on the P&L's closing EBITDA; the one definition that moves a number (what counts as variable cost) and the scope (all six lines in the totals); the three bridge method rules; reuse on restatement, so the pulls stay in the workbook and everything runs from them with formulas.

What came out of the case and why: the time limit, the upload steps and the placeholder file name (candidate-only); definitions everyone applies the same way (revenue is net sales when the column says so; EBITDA excludes D&A when the ledger flags those accounts); "not against plan" once the plan sentence was gone.

## The guidance and Test Grader

Three parts. Six things that matter: the P&L lines and margin; the bridge shape and landing; the volume effect; the price and unit cost effects; the opex effects; formulas back to the pulls. Five critical flags: a plug or balancing line; totals or averages instead of product by product; a line left out of the totals or its contribution missing from volume; D&A or interest in EBITDA; typed-in values that do not recalculate. A sign slip on the credit balance, worth a few thousand dollars, was judged a lesser fault and left out of the flags.

Scores and what moved them:
- 88: typos introduced while pasting (a pound sign in a dollar task, "GR" and "FT's" for GT, "all if"), and the deliverable name in the guidance differing from the GT file name.
- 90: typos still in the pasted copy; the grader also asked whether the margin's change was percent or percentage points, and noted that the GT's fixed formula ranges would not take a ledger with extra rows.
- Fixes: deliverable line set to the GT's file name; "its change may be shown in percentage points"; "restated balances pasted over the same rows"; "appear on any sheet of the workbook" for the P&L lines, because the GT's front sheet showed only total opex and the full P&L sat on a workings tab; the whole box pasted over rather than edited.

## Prediction as submitted

PASS: the statement sets the whole bridge method, so the P&L is a straight sum and the bridge a standard split; the likely slips are typing in values worked out outside Excel, or valuing price on prior-year units and plugging the gap; most runs should still get the P&L, the volume effect and the opex effects right. Plus the note that the source files were too clean to test reconciling or finding the data.
