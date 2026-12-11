# 10 · Worked examples

Three examples. A is the guide's own. B designs an FP&A case task end to end on a 13-week cash schedule, and shows where headroom comes from and where it does not. C uses public filings to show the materiality test and a non-cash bridge. Every figure in B and C was recomputed from the source data, not copied.

---

# A · The guide's worked check

The brief asks for the revised operating margin to one decimal place. The unrounded result is 18.24%.

Check: The reported revised operating margin rounds to 18.2% at one decimal place.
Critical · Numeric · Revenue and operating profit must cover the same period and entity. Check the calculation method separately if the brief requires workings.

What it shows: the tolerance comes from the brief's rounding, not a default; the principle is stated; the method, if the brief asks for workings, is a second check rather than a clause in this one.

The practice items in reference 05 belong with it: a check defined by a supplied register catches a missing section, one defined by the answer's own list does not; a layout-free brief gets a rule-based check, not a row reference; a total and a recommendation are two checks.

---

# B · FP&A case task · a 13-week cash forecast and a facility recommendation

## The material

The schedule is openfpa's synthetic Ridgeline Chair Co. example, a seasonal D2C and wholesale chair brand. Opening cash $150,000. Receipts: D2C sales $38,000 every week; Amazon settlements $95,000 every second week from week 2; wholesale collections of $120,000 in week 4 and week 9. Disbursements: payroll $55,000 every second week from week 1; the spring-build purchase order, $220,000 deposit in week 3 and $240,000 balance in week 6; overhead $23,000 and marketing $18,000 every week; a quarterly tax estimate of $60,000 in week 11.

Recomputed: receipts $1,304,000, disbursements $1,438,000, closing cash $16,000 in week 13. Cash first goes negative in week 3 (−$94,000), is positive in weeks 4 and 5, negative again in weeks 6 to 8 with the low point of −$146,000 in week 7, and dips to −$18,000 in week 11.

## The brief

> Need a 13-week cash view for Ridgeline from Monday's balance before I see the bank about the working-capital line on the 14th. Everything's in the folder: bank balance, the payroll calendar, the Coupa PO for the spring build with its terms, the Amazon settlement report, wholesale remittances and the treasury policy. Show me where we'd be with no draw on the line, the low point and when we first go negative, and what line we should ask for under the policy. Workbook plus a half-page note I can forward. Weeks run Monday to Sunday, whole dollars.

It names the user, the decision, the cut-off and what each output must contain. Asking for the position with no draw is a requirement, not a hint: a forecast that draws automatically is a different deliverable (Titan 14, P12). It names none of the traps and no method.

## The decisions

**Load-bearing: schedule the lumps in their real weeks** (P13). The tempting shortcut is to spread monthly figures across weeks. Worked one at a time against the right answer:

- Spread the PO evenly: cash never goes negative. The recommendation becomes "no line needed".
- Pay the whole PO in week 3: low point −$334,000 in week 3.
- Pay the whole PO in week 6: low point −$146,000 in week 7, right, but first negative week 6, wrong.
- Payroll averaged across the weeks: low point −$133,308.
- Amazon averaged across weeks: low point −$124,077.
- Wholesale averaged across weeks: low point −$136,769.
- Everything spread: never negative, and closing cash still $16,000, because spreading moves cash between weeks without changing the totals.

Each record (payroll calendar, PO terms, settlement report, remittances) is a separate decision, and every one moves the low point outside any whole-dollar tolerance. But a model that smooths by habit fails all of them at once, so for headroom they behave like one root cause.

**Independent: a duplicated remittance** (P10). The remittance export lists the week-4 wholesale receipt twice. Counted twice, the low point moves to −$94,000 in week 3 and the line shrinks with it. The record is drafted into the fictional pack and has to reconcile with the AR ledger, which shows one receipt.

**Independent: the policy version** (guide FP&A trap, P25). The folder holds the treasury policy at 10% over the low point and a board-approved revision at 20%. Against the true low point that is $160,600 against $175,200. Deciding which applies needs the approval record.

**Independent: timing** (P25). The line has to be in place before the first negative week, week 3, not before the low point in week 7.

## Likely-error note, one of four

Shortcut: spread the $460,000 PO across the thirteen weeks. Evidence that rules it out: the PO's payment terms in Coupa, 220,000 on order and 240,000 on goods ready, dated in weeks 3 and 6. Correct treatment: two payments in those weeks. What would change: the forecast goes from never negative to a −$146,000 low point in week 7, and the recommendation from no line to a line of at least $175,200 by week 3.

## The Critical checks

1. Opening cash is $150,000, the bank balance at the start of week 1. Numeric. Protective.
2. Payroll of $55,000 falls in weeks 1, 3, 5, 7, 9, 11 and 13, as the payroll calendar sets out. Numeric. Decision.
3. The spring-build PO is paid $220,000 in week 3 and $240,000 in week 6. Numeric. Decision.
4. Amazon settlements of $95,000 land every second week from week 2. Numeric. Decision.
5. Wholesale receipts of $120,000 land in weeks 4 and 9. Numeric. Decision.
6. The week-4 wholesale remittance is counted once. Logic. Decision.
7. The forecast shows the position before any draw on the line. Methodology. Protective, because the brief asks for it.
8. The lowest unfinanced balance is −$146,000, in week 7. Numeric. Decision.
9. Cash first goes negative in week 3. Numeric. Decision.
10. The recommended line is at least $175,200, the low point plus the 20% buffer in the approved policy revision. Logic. Decision. A line rounded to the nearest thousand, $175,000, falls short of the policy and fails.
11. The note says the line must be available before week 3. Logic. Decision.
12. Closing cash in week 13 is $16,000. Numeric. Protective: any shortcut that spreads the right totals still gets it right.

Non-critical: the note gives the same low point and week as the workbook (Consistency and coherence); the week-11 dip from the tax estimate is shown (Numeric).

Twelve Critical checks clears the case-task minimum of ten; nine of twelve are decision-bearing.

## The pre-run estimate, and what it teaches

A model that smooths everything but reads the duplicate and the policy correctly passes checks 1, 6, 7 and 12: 4 of 12, 33%. A model that schedules every lump correctly but counts the remittance twice and uses the superseded policy passes 1 to 5, 7, 9 and 11: 8 of 12, 67%. The duplicate alone costs it three checks (6, 8 and 12, closing cash $136,000), which is one root cause with three consequences.

So the lumps carry the task against a weak model, and the drafted records carry it against a strong one. Against a strong model the design is above target; one more independent decision is worth adding before the run, from a different lever: opening cash taken from the bank flash with an uncleared payment run in the ledger (P14), or a one-off customer prepayment in week 2 marked as such in the remittance note (P3). A score built only on smoothing would be low against a weak model and say little, because every failure traces to one habit.

---

# C · Reporting case · segment margins and a non-cash loss

## The material

Fox Factory Holding's FY2023 to FY2025 segment note and income statement, as pulled from SEC EDGAR in openfpa's worked example. Three segments, PVG, AAG and SSG, disclosed with net sales and Adjusted EBITDA but no segment cost of sales (ASU 2023-07).

## The materiality test on a margin roll-up

The shortcut: average the three segment margins. The correct treatment: total segment Adjusted EBITDA over total segment net sales (P6).

- FY2025: weighted 15.38%, average 15.26%. At one decimal place, 15.4% against 15.3%; at whole percent, 15% against 15%. A board pack rounded to whole percent makes this trap catch nothing.
- FY2024: weighted 16.03%, average 15.67%. 16.0% against 15.7%.
- FY2023: weighted 22.11%, average 22.79%. 22.1% against 22.8%. AAG at 23.0% and SSG at 30.3% on very different sales make the weights matter.

If the brief's user wants the FY2023 to FY2025 trend, the roll-up is a real decision. If they only want FY2025 at whole percent, it is not, and tightening the rounding to manufacture a failure is exactly what the guide forbids.

Check: The FY2023 group Adjusted EBITDA margin rounds to 22.1% at one decimal place. Critical · Numeric · the group margin is total segment Adjusted EBITDA over total segment net sales.
Check: The group margin for each year weights each segment's margin by its net sales. Critical · Methodology.

## The non-cash bridge

FY2025 operating income is −$522.9m after a $557.3m goodwill impairment: $34.3m before it. Segment Adjusted EBITDA rose from $223.4m to $225.7m, and net sales grew 5.3%. The shortcut is to read the operating loss as the business deteriorating (P20).

Check: The commentary attributes the FY2025 operating loss to the $557.3m non-cash goodwill impairment. Critical · Logic · a non-cash charge is not operating performance.
Check: Operating income before the impairment is reported as $34.3m. Critical · Numeric.

## A choice the brief must fix

Q1 FY2026 net sales grew 3.8% on Q1 FY2025; FY2025 grew 5.3% on FY2024. A FY2026 outlook anchored on one or the other differs, and both are defensible. If the pack asks for an outlook, the brief names the anchor or the check accepts the feasible range with a Methodology check on how the anchor was applied (Titan 14, Part 4).

## What C teaches

The same trap can be decisive or decorative depending on the period and rounding the user needs. Choose the scope for the user's decision first, then test whether the trap bites in it; never the other way round.
