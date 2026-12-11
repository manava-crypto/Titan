# 14 · FP&A judgment and headroom

Where finance work goes wrong, written as traps a task can be built around, and how to stack them so leading models fall short without the task turning ambiguous. Shared with Project Apollo, whose reference 07 applies the same patterns by area of work.

## Where this comes from, and what it leaves out

Distilled from openfpa, an agent workbench for FP&A: monthly forecasting, month-end close, 13-week cash, segment roll-ups, divestiture sensitivities, and a CFO judgment layer with executable diagnostics. Its judgment layer and its diagnostics are a catalogue of where capable people and models get finance work wrong, which is exactly what a task needs to be hard.

What does not transfer: the Python kernel, the command line, the company memory folder and the champion-and-challenger promotion loop. A Titan model works in Excel with no scripts, and none of that machinery says anything about authoring a task. The ideas behind it do transfer, and Part 4 keeps them.

Use this reference on any finance task: FP&A, close, cash, reporting, valuation support. Each pattern says what the model is tempted to do, what in the files rules it out, the correct treatment, the failure mode in reference 05 it sits on, and the shape of the criterion it yields. The pattern is the idea; the records, numbers and rules always come from the expert's own pack.

## Part 1 · The patterns

### A · Periods and close

**P1 · A month that is not closed yet.** Shortcut: treat the latest month as final because it is in the export. Settled by: a close calendar, a "flash" or "prelim" label, or a gross margin several points above the trailing months with late COGS or accruals still to post. Treatment: exclude it from run-rate and trend conclusions, or flag it at the top. Mode 1, and mode 5 where the conclusion leans on it. Criterion: the run-rate on Summary uses the closed months January to August only.

**P2 · A seam between two sources or periods.** Shortcut: stack two exports and sum. Settled by: overlapping dates, the same invoice or journal in both pulls, or a gap month between them. Treatment: count each period once and say where the handoff sits. Mode 1. Criterion: September appears once in the actuals feeding the reforecast.

**P3 · A one-off inside the run-rate.** Shortcut: annualise the year to date. Settled by: a correction note, a board minute or a contract that marks the item one-time. Treatment: strip it from run-rate, show it separately. Mode 1. Criterion: the run-rate excludes the one-time contract named in the CFO's note.

**P4 · The reforecast posture.** Plan held, latest estimate (actuals to date and plan from the last closed balance), or run-rate (the year-to-date pace carried forward) give three different full-year numbers. Two professionals can pick differently, so the prompt names the posture or the rubric grades each defensible one. Mode 1 if the prompt fixes it, otherwise a fairness defect in the task. Criterion: the full-year forecast holds actuals to August and plan from September.

**P5 · The fiscal calendar.** Shortcut: assume calendar month-ends and twelve equal periods. Settled by: a 52/53-week year, 4-4-5 periods or a period end that is a Sunday. Treatment: compare like for like and name the extra week. Mode 1. Criterion: year-on-year growth on Summary adjusts for the 53rd week in the current year.

### B · Aggregation and classification

**P6 · Stock, flow, ratio.** Ending cash and balances are stocks: take the last period, never sum. Revenue and costs are flows: sum. Margins, days and rates are ratios: recompute from the summed numerator and denominator, never average the period or segment ratios. The averaging shortcut is the most common silent error in finance roll-ups. Mode 1. Criterion (Method): quarterly gross margin equals quarterly gross profit divided by quarterly revenue.

**P7 · Subtotal rows in an export.** Shortcut: sum every row of a P&L export, including Total revenue, Gross profit and Net income lines. Treatment: use detail lines only, tie to the export's own subtotals. Mode 1. Criterion: total revenue matches the Total revenue line in the export.

**P8 · Contra-revenue.** Discounts, refunds, returns, allowances and chargebacks reduce revenue; exports carry them as positives, negatives or in brackets. Shortcut: add them in at face value. Mode 1. Criterion: net revenue for Q2 is gross sales less the returns and discounts lines.

**P9 · Unmapped and blank-account amounts.** Shortcut: drop rows that do not match the mapping, or an amount with no account. Treatment: map each row or show it on its own line with a reason; the model total ties to the source total. Mode 1, and mode 6 if the reply says everything was included. Criterion: the mapped total ties to the trial balance total, with the unmapped suspense line shown separately.

**P10 · Duplicates in an export.** The same document number or posting twice. Shortcut: sum it. Treatment: count once, show the duplicate. Mode 1. Criterion: invoice INV-40712 is counted once in the AR total.

**P11 · Fixed, variable and step-fixed costs.** Shortcut: flex every cost with revenue, or hold every cost flat. Settled by: contract terms, a commission cap, a headcount plan, a rent schedule. Mode 1. Criterion: the downside case holds rent and salaried payroll at plan while commissions scale with revenue.

### C · Cash

**P12 · Raw against financed cash.** A forecast that draws on the revolver automatically hides the shortfall it exists to show. Treatment: show the unfinanced position; a negative trough means a draw of at least that much, not insolvency. Mode 5. Criterion: the 13-week forecast shows the unfinanced low point before any revolver draw.

**P13 · Lumps smoothed away.** Shortcut: divide monthly figures into weeks. Settled by: a payroll calendar, PO payment terms, a tax instalment date, the weeks wholesale customers pay. The lumps are the signal: in the reference example (Apollo reference 10, example B) full smoothing turns a −146,000 trough in week 7 into a schedule that never goes below zero. A biweekly payroll with a payday in week 1 lands seven times in thirteen weeks, not six and a half. Mode 1. Criterion: the 13-week forecast shows payroll in each of the seven paydays on the payroll calendar.

**P14 · Bank flash against ledger cash.** In-flight receipts and uncleared payments mean the two rarely agree on the day. Treatment: say which one the opening balance is, and reconcile the difference if both are supplied. Mode 1. Criterion: opening cash is the bank balance at 2 March, with uncleared cheques shown as week-1 outflows.

**P15 · The opening working-capital seam.** When opening AR, AP or inventory differ from the balances the days assumptions imply, the whole gap lands in month 1 as a one-off cash swing that reads as operating performance. Treatment: open on actual balances and phase towards the days, or open on the implied balances and say so. Mode 5. Criterion: month-1 operating cash flow excludes the catch-up from opening AR to the 45-day level.

**P16 · The days basis.** 30-day months, 360 or 365 days, and whether DSO runs on revenue and DIO and DPO on COGS: each changes the balance. A choice, so the prompt or the files state it. Mode 1 if stated. Criterion: closing AR equals December revenue times 38 over 30.

**P17 · EBITDA that does not become cash.** Working capital build, capex, interest, tax and principal sit between them. Shortcut: treat EBITDA as cash generated. Mode 5. Criterion: the bridge from EBITDA to free cash flow shows working capital, capex, cash interest and cash tax as separate lines.

**P18 · Principal against interest.** Principal repayments are cash, not P&L; a revolver is often interest-only; interest runs on the balance outstanding. Shortcut: expense the repayment, or run interest on the original balance. Mode 1. Criterion: term-loan interest each month equals the opening balance times the annual rate over twelve.

### D · Non-cash and one-off items

**P19 · D&A expensed and added back.** Adding it back to cash without first charging it to the P&L inflates cash by the same amount. Mode 1. Criterion: operating cash flow equals net income plus D&A plus the working capital movement.

**P20 · Impairment.** Non-cash. It wrecks GAAP operating income without touching cash or the operating trend. Treatment: bridge GAAP to the operating figure and keep it out of the operating story. In the Fox Factory filings, FY2025 operating income of −$522.9m becomes $34.3m before the $557.3m goodwill impairment, while segment Adjusted EBITDA rose from $223.4m to $225.7m. Mode 5. Criterion: the commentary attributes the FY2025 operating loss to the non-cash goodwill impairment.

**P21 · Tax on a loss-making year or month.** Tax charged on each profitable month while losses in others are ignored overstates the year's tax; losses brought forward are used before tax is due; discrete benefits do not recur. Treatment follows the regime the files give. Mode 1. Criterion: the tax charge is the stated rate on full-year taxable profit after the brought-forward losses.

### E · Structure and consolidation

**P22 · Intercompany left in.** One entity billing a sibling inflates group revenue and cost, and makes one entity look profitable. Settled by: an intercompany schedule, counterparty codes, matching amounts. Mode 1. Criterion: group revenue excludes the 1.84m charged by UK Ltd to Ireland Ltd.

**P23 · Segments without segment COGS.** Under ASU 2023-07 many companies disclose segment sales and segment Adjusted EBITDA but not segment gross profit. Shortcut: invent a segment gross margin, or average the segment margins. Treatment: build segments down to the disclosed measure, keep everything below consolidated, and tie the segment total to the disclosed total. Mode 1 and P6. Criterion: total segment Adjusted EBITDA on Segments matches the segment footnote total.

**P24 · Entity, period, units and currency across combined reports.** Two reports for different entities or periods combined as one; thousands against units; one report in EUR. Mode 1. Criterion: the consolidated view converts the EUR entity at the period-average rate given in the FX file.

### F · Decisions

**P25 · Sizing a facility.** The line covers the trough plus a buffer and is in place before the first negative week. The buffer is a policy choice, so the prompt or a policy file states it. Mode 1 once stated, mode 5 if the recommendation ignores timing. Criterion: the recommended line is at least the week-7 trough plus the 20% buffer in the treasury policy.

**P26 · A divestiture or disposal.** Sale proceeds are one-off: out of free cash flow, into net debt. Interest saved runs from the month after close on the debt actually repaid. Selling earlier gives up more of the unit's cash flow and delevers sooner, so timing is a trade-off and not a free win. A unit that is not reported standalone gets a labelled sensitivity, not a precise answer. Mode 1, mode 5. Criterion: two-year free cash flow excludes the sale proceeds in every timing case.

**P27 · Ranking products, customers or SKUs.** By gross profit or contribution, never by revenue; a list margin before channel fees, returns and fulfilment overstates the D2C and marketplace lines. Mode 1, mode 5. Criterion: the SKU ranking on Mix orders products by contribution after channel fees.

**P28 · Which driver matters.** Rank sensitivities by their effect on the measure the decision turns on (usually the cash trough or covenant headroom), not on EBITDA alone. When flexing working-capital days, hold the opening balances so the transition shock shows. Mode 5. Criterion: the sensitivity table ranks DSO +15 days above revenue −10% on the cash low point.

**P29 · Scenarios that leak into each other.** A downside wired into shared driver cells moves the base case. Mode 2. Criterion: base-case closing cash is unchanged when the downside DSO is changed.

### G · Evidence discipline

**P30 · Reproducing actuals is not forecasting.** A model driven with the target year's actual drivers proves the arithmetic, not forecast skill. A forecast is judged on periods it was not fitted to. Where a task asks for a back-test, fitted and held-out periods are kept apart. Mode 5. Criterion: the back-test fits on FY2023 and FY2024 and scores FY2025 only.

**P31 · Growth read off one seasonal year.** H2 against H1 in a seasonal business is seasonality, not growth. Growth needs two years of the same months or a stated rate. Mode 1, mode 5. Criterion: next year's growth rate is the 4% in the budget letter, not the H2 to H1 change.

**P32 · Missing actuals are not zero error.** A month with no actuals cannot be scored as a perfect forecast, and a blank is not a zero. Mode 1, mode 6. Criterion: variance for November reads not yet available rather than nil.

**P33 · One miss is noise.** A method change earns its place from a same-signed miss across at least two closes, with one-offs screened out first. Mode 5. Criterion: the commentary attributes October's revenue shortfall to the one-off order slip rather than revising the run-rate.

**P34 · A fix that breaks an identity.** A change that improves the headline but breaks the balance sheet, cash continuity or a reconciliation is wrong, however good the headline. Mode 2. Criterion: closing cash each month equals opening cash plus net cash flow.

## Part 2 · Levers that add headroom

Difficulty in finance work comes from decisions, not volume. Each lever adds a decision a professional gets right from the records and a model is tempted to skip.

- **A second source that changes the answer.** An approval record, a version history, a correction note, an aging report that overrides the stated terms. One file alone should never give the answer (P1, P3, P4, P14, P22).
- **A seam.** A period boundary, a source handoff, an opening balance that does not sit at the modelled level (P2, P15).
- **An aggregation choice.** A ratio across periods or segments, a stock across periods (P6).
- **A timing lump.** Real weeks for payroll, PO deposits and balances, tax instalments and large collections (P13).
- **A non-cash or one-off item** to bridge rather than run through (P3, P19, P20, P21).
- **A consolidation step** (P22, P23, P24).
- **A decision under a stated constraint.** A facility, a covenant, a disposal, a hold-or-cut call (P25 to P28).
- **A load-bearing chain.** One judgment that drives a calculation, then a table, then the recommendation. Miss it and the workbook reaches a confident wrong answer. Pair it with at least two independent decisions so the task does not rest on one slip.

What does not add headroom: more rows of the same arithmetic, round numbers, a tighter tolerance, a hidden input, a puzzle in the files, or a trap whose correct treatment moves the answer by less than the tolerance.

## Part 3 · The materiality test

Before relying on a trap, work the shortcut's answer as well as the right one. If the shortcut lands inside the tolerance, the trap catches nothing.

Fox Factory's segments show it. Recomputed from the filed segment sales and Adjusted EBITDA, the weighted FY2025 margin is 15.38% and the simple average of the three segment margins is 15.26%: 15.4% against 15.3% at one decimal, a 0.13-point gap that a ±0.2-point band would wave through. In FY2023 the same shortcut gives 22.79% against a weighted 22.11%, a 0.68-point gap no defensible band misses. The trap is the same; only one year makes it bite. Choose the period, entity or mix where the shortcut is material, and never narrow a tolerance below what rounding or source precision justifies to manufacture a failure.

## Part 4 · Forecast tasks are fair only when the choices are fixed

A forecast has many defensible answers. To grade one, the prompt or the files fix the choices that move it: the reforecast posture (P4), the growth basis (P31), the days basis (P16), the buffer policy (P25), the tax basis (P21), which plan version is approved. What is left open is graded as a feasible set with a Method criterion for the relationship, not as one value. If two professionals could defend different forecasts from the same pack, the task is ambiguous, not hard.

Keep reproduction and forecasting apart in the reference answer as well (P30). Reproducing last year's reported figures from its actual drivers checks the build; it says nothing about whether next year's numbers are right.

## Part 5 · Proof discipline for the reference answer

- Recompute every line the task turns on independently of the workbook's own cells, and compare line by line and period by period, not only the totals.
- Change a root input and watch it flow through every output it should move, and none it should not.
- When a check fails, fix the formula, never the tolerance.
- A missing line, a duplicated label or an error value is a failure, not a rounding question.
- Near zero, use an absolute band rather than a percentage.
- Name any residue and where it comes from (rounding, translation, a disclosed difference) rather than forcing it to nil.

## Part 6 · At each Titan stage

**Screening.** Under Hard, name the patterns the difficulty rests on and check each passes the materiality test. If the only difficulty is arithmetic on a clean table, propose a lever from Part 2 that the expert's own records can support, and say which record it needs.

**Prompt.** State the choices in Part 4 without naming the trap: "hold the plan from September", not "watch out for the September seam".

**Files.** Keep the clue in ordinary records: the payroll calendar, the aging report, the correction email. A clue in a cell note or a white-font cell is a trick.

**Failure hunt.** Run the patterns over the best workbook as a checklist: every ratio recomputed (P6), every stock taken at period end, every lump in its week (P13), every non-cash item bridged (P19, P20), every seam counted once (P2), cash shown unfinanced (P12).

**Rubric.** Each pattern above ends with a criterion shape. Root values from the inputs carry a figure; ratios, roll-ups and bridges get a Method criterion stating the relationship.

**Final QA.** Add finance breaks to the broken-copy list in reference 08: average a ratio, sum a stock, smooth a lump, add back D&A without expensing it, leave intercompany in, wire the downside into the base. Each should fail a named criterion.
