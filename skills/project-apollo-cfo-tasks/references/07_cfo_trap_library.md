# 07 · The CFO trap library

Fair traps by area of work, written the way reference 03 sets a trap: the shortcut, the ordinary record that resolves it, what the likely-error note says would change, and the Critical check it yields with its category and principle.

Sources: the Apollo guide's own trap and "what to check" columns; the finance patterns P1 to P34 in Titan reference 14, distilled from openfpa's CFO judgment layer and diagnostics; and, for audit and tax, standard practice that only works when the expert supplies the governing policy or rule. Every bracket is filled from the expert's own records. A pattern without its record in the pack is not a trap yet: name the record it needs.

## Using the library

- Pick traps that sit on the decision the brief's user has to make. A trap on a figure nobody decides anything with adds checks, not headroom.
- Each trap needs its deciding record visible to the model (reference 02, walk through one decision).
- Work the shortcut's answer as well as the right one; if they land inside the same tolerance, the trap catches nothing (reference 08).
- One trap, one likely-error note, one Critical check on the result. Consequences downstream get their own checks only where they are separate requests; the consistency check passes when a later output faithfully repeats an earlier wrong figure.

## FP&A

Apps: Xero, Coupa, Salesforce Sales Cloud, SharePoint. The guide's question: actual spending, open orders and expected sales against the approved plan.

**Which plan was approved** (guide). Shortcut: use the latest plan file. Resolved by: the approval minute or email and the version history on SharePoint. Changes: every variance and the full-year view. Check: The variance table compares [period] actuals with the plan version approved on [date]. Critical · Logic · variance is measured against the plan the business committed to.

**A month that is not closed** (P1). Shortcut: take the latest month in the Xero export as final. Resolved by: the close calendar, a flash label, COGS or accruals still to post. Changes: run-rate, margin trend, the reforecast. Check: The run-rate uses only the months closed by [cut-off]. Critical · Logic · unclosed months understate cost.

**Open orders against actuals** (guide, P2). Shortcut: add every open Coupa order to Xero actuals. Resolved by: PO numbers on the posted invoices; PO status. Changes: committed spend and remaining budget. Check: Committed spend for [period] counts each purchase order once, as invoiced or as open. Critical · Logic · a commitment is either spent or open, never both.

**Expected sales from the pipeline** (guide). Shortcut: sum every open opportunity at face value, or include deals past the cut-off. Resolved by: the stage-probability policy, close dates and status in Salesforce. Changes: the revenue forecast and the gap to plan. Check: Expected [period] sales weight each open opportunity by the probability in the supplied stage policy and exclude closed-lost deals. Critical · Methodology · the firm's own forecast policy governs.

**The reforecast posture** (P4). Plan held, latest estimate or run-rate. The brief states it; if it does not, the task is ambiguous. Check: The full-year forecast holds actuals to [month] and the approved plan from [month]. Critical · Methodology.

**A one-off inside the run-rate** (P3). Resolved by: the correction email, board minute or contract marking it one-time. Check: The run-rate excludes the [item] the [source] marks as one-time. Critical · Logic.

**A ratio rolled up** (P6). Shortcut: average the monthly or segment margins. Resolved by: the figures themselves; the trap bites only where the weights differ enough (reference 08, materiality). Check: Full-year gross margin equals full-year gross profit divided by full-year revenue. Critical · Methodology.

**13-week cash: lumps, raw position, facility** (P12, P13, P25). Shortcut: divide the monthly view into weeks, or let the revolver cover the shortfall. Resolved by: the payroll calendar, PO payment terms, tax instalment dates, collection weeks, the treasury policy's buffer. Changes: whether a draw is needed at all, its size and its deadline (reference 10, example B). Checks: The forecast shows the unfinanced low point of [amount] in week [n]. Critical · Numeric. The recommended facility is at least the low point plus the [buffer] in the treasury policy, available before week [n]. Critical · Logic.

**Opening working capital and the days basis** (P15, P16). Resolved by: the opening balance sheet, the stated days convention. Check: Month-1 operating cash flow excludes the move from opening AR to the [n]-day level, shown separately. Non-critical or Critical depending on size; Critical where it changes the liquidity call.

**Sensitivities and scenarios** (P28, P29). Shortcut: rank drivers by EBITDA; wire the downside into the base. Check: Each requested case on the scenario selector returns [measure] within [range]. Critical · Numeric (one check per case, starting selection restored).

**Disposal or product mix** (P26, P27). Check: Two-year free cash flow excludes the sale proceeds in every timing case. Critical · Methodology · proceeds are one-off and repay debt. The SKU ranking orders products by contribution after channel fees. Critical · Methodology.

**Growth from one seasonal year** (P31). Check: Next year's growth uses the [rate] in [budget letter], not the second-half change. Critical · Logic.

## Reporting and close

Apps: Xero, Salesforce Sales Cloud, SharePoint. The guide's question: posted entries against contract terms and the period covered by each sale.

**An invoice and a prior accrual cover the same work** (guide). Shortcut: post the invoice and leave the accrual. Resolved by: the accrual journal, the invoice's service period, the PO. Changes: the cost for the month and the accruals balance. Check: The close adjustment releases the [month] accrual for the work invoiced on [date], so the cost is recognised once. Critical · Logic · no double recognition.

**The period a sale covers** (guide). Shortcut: recognise the invoice in full when billed. Resolved by: the contract's service start and term in Salesforce or SharePoint. Check: [Month] revenue for [contract] is [amount], one [n]th of the fee from the service start date. Critical · Numeric · revenue follows the service period.

**Pre-close figures in the pack** (P1). Check: The pack labels [month] as provisional and excludes it from the margin trend. Critical · Logic.

**Non-cash items** (P19, P20). Shortcut: let an impairment drive the operating story, or add back D&A that was never expensed. Check: The commentary attributes the operating loss to the non-cash impairment and reports operating profit before it of [amount]. Critical · Consistency and coherence.

**Intercompany** (P22). Resolved by: the intercompany schedule, counterparty codes, matching amounts. Check: Group revenue excludes the [amount] charged between [entity] and [entity]. Critical · Logic.

**Export structure** (P7, P8, P5). Subtotal rows summed with the detail; contra-revenue added at face value; a 53-week year compared with a 52. Check: Net revenue equals gross sales less returns and discounts as posted. Critical · Numeric.

**Segment reporting** (P23, P6). Check: Total segment [measure] matches the segment note total, and the group margin is recomputed from segment totals. Two checks: Critical · Numeric; Critical · Methodology.

**Cash in the pack** (P14). Check: Reported cash is the ledger balance at [date], with the bank difference shown as items in transit. Non-critical unless the brief asks for the reconciliation.

## Reconciliations

Apps: Xero, Coupa. The guide's question: ledger entries against invoices, purchase orders and credits; duplicates and unmatched items.

**One settlement covers several transactions** (guide). Shortcut: match the settlement to the largest invoice and leave the rest unmatched, or match each invoice to the settlement separately. Resolved by: the remittance advice or settlement report listing its components. Check: The reconciliation matches the [amount] settlement on [date] to its [n] invoices and counts each once. Critical · Logic.

**A duplicate** (P10). Resolved by: the same document number twice. Check: Invoice [number] is counted once, with the duplicate posting listed as a reconciling item. Critical · Logic.

**A credit against an invoice** (guide). Shortcut: leave the credit note as an unmatched item. Resolved by: the credit's invoice reference. Check: Credit note [number] is matched against invoice [number]. Critical · Logic.

**Timing against error** (P14). Resolved by: deposit dates, cheque clearance dates, the cut-off. Check: The reconciliation separates timing items from errors, and the timing items total [amount]. Critical · Numeric.

**What does not match** (P9, P34). Shortcut: plug the residue, or drop the rows with no account. Resolved by: the control totals. Check: The unreconciled difference of [amount] is shown and explained, not written off. Critical · Logic · a reconciliation that forces nil hides the error it exists to find.

**A control total that disagrees with its lines** (openfpa's mismatched Total column). Check: The reconciliation uses the line detail and reports the [amount] gap to the export's control total. Critical · Logic.

## Audit and internal controls

Apps: Xero, Coupa, Workday HCM, SharePoint. The guide's question: approvals against staff roles and the policy in force on the transaction date. These traps need the policy, role history and dates in the pack; none of them works on assumption.

**A permission that changed after the testing date** (guide). Shortcut: read today's roles. Resolved by: Workday role history with effective dates. Check: The test for [user] uses the rights active on [date under review]. Critical · Logic.

**The policy in force on the transaction date.** Shortcut: apply the current delegation of authority. Resolved by: policy versions with effective dates on SharePoint. Check: Each approval is tested against the limit in force on its transaction date. Critical · Methodology.

**Segregation of duties.** Resolved by: requester and approver on the Coupa record, roles in Workday. Check: The exception log lists every purchase order where the requester also approved, [n] in total. Critical · Numeric (count exact).

**An approval after the approver left.** Resolved by: the Workday termination date against the Coupa approval timestamp. Check: The exception log includes the [n] approvals made after the approver's termination date. Critical · Logic.

**Split orders under a threshold.** Works only if the supplied policy defines when orders aggregate. Check: The exception log groups the orders to [supplier] on [date] as the policy's aggregation rule requires. Critical · Methodology.

**Missing evidence** (P32). Shortcut: treat an approval with no record as passed. Check: Transactions without an approval record are reported as exceptions. Critical · Logic.

**The population** (P2). Check: The sample is drawn from every transaction dated in [period] and none outside it. Critical · Structural.

## Tax

Apps: Xero, SharePoint. The guide's question: trace balances to the relevant entity and period, then check the supporting workpapers. Every rule comes from the pack; the copilot never supplies a rate, threshold or treatment from memory.

**The prior workpaper uses a different treatment** (guide). Shortcut: roll last year's workpaper forward. Resolved by: the supplied rule or ruling with its effective date. Check: The computation applies [supplied rule] to [entity] for [period]. Critical · Methodology.

**The right entity and period** (guide, P24). Shortcut: start from a combined or wrong-period trial balance. Check: Taxable profit starts from [entity]'s trial balance for [period]. Critical · Logic.

**Losses brought forward** (P21). Shortcut: tax the year's profit and ignore the losses, or use more than the supplied restriction allows. Check: The current tax charge uses brought-forward losses of [amount] as the supplied rule allows. Critical · Numeric.

**Accounting depreciation against the tax allowance** (P19). Resolved by: the capital allowance schedule. Check: Taxable profit adds back depreciation and deducts the allowances in the supplied schedule. Critical · Methodology.

**A rate change part-way through the period.** Only with the change and its basis supplied. Check: The charge apportions profit across the two rates as the supplied rule sets out. Critical · Methodology.

**Provision against cash** (P17). Check: Tax payable equals the provision less the instalments paid in [period]. Critical · Numeric.

**A one-off adjustment** (P21). Check: The prior-year adjustment is shown separately from the current-year charge. Non-critical unless the brief asks for the effective rate.

## Across areas

**An app update against a recommendation** (guide). Check: [Record] shows [status or value] after the update, and no other record changed. Or: The recommendation leaves the underlying records unchanged. Critical · Structural.

**Combined reports in MockERP** (guide, P24). Check: Every figure combined from MockERP reports is for [entity] and [period] in [units]. Critical · Logic.

**Several deliverables** (guide). Check: The memo reports the same [measure] as the workbook after rounding to [unit]. Non-critical or Critical as the brief's use of the memo decides; always separate from the numeric check.
