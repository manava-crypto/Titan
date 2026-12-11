# 02 · What the model can access: sources and apps

From the guide, section 2. A task uses files alone or includes an app in Helios. Open the assigned workspace and confirm what is already there before adding more material.

## Apps by area of work

These are examples of where the records sit. Use the apps and files provided in the Helios task.

- **FP&A.** Xero, Coupa, Salesforce Sales Cloud, Microsoft SharePoint. Compare actual spending, open orders and expected sales with the approved plan.
- **Financial reporting and close.** Xero, Salesforce Sales Cloud, SharePoint. Match posted entries to contract terms and the period covered by each sale.
- **High-volume reconciliations.** Xero, Coupa. Match ledger entries to invoices, purchase orders and credits. Check for duplicate or unmatched items.
- **Audit and internal controls.** Xero, Coupa, Workday HCM, SharePoint. Compare approvals with staff roles and the policy in force on the transaction date.
- **Corporate and international tax.** Xero, SharePoint. Trace balances to the relevant entity and period, then check the supporting tax workpapers.

MockERP is a simulated business system that may appear in Helios. When using it, check that the entity, period and units match across the reports being combined.

## Walk through one decision

1. Find one record that changes the answer. Follow it through the other sources using a stable identifier, date and status.
2. Check that the version available to the model supports the answer. If two sources disagree, confirm how a professional can decide which one applies.
3. If the task asks for an app update, specify the change and how to confirm it. For a recommendation, say what to return and leave the underlying records unchanged.

Do this for every trap in the task, not only the first. A trap whose deciding record the model cannot see, or sees only in a later version, is not fair.

## If something is missing

Tell the reviewer which record or view was expected and where it was looked for. Keep the answer out of the prompt.

## File-based tasks

- The onboarding range is 10 to 50 source files. Keep each file useful: a file that carries nothing the answer needs, or that only pads the count, is noise rather than difficulty.
- Use authorised, de-identified or fictional data.
- Remove personal details, private client information, and answers left in notes, hidden tabs or filenames.

The full sanitisation sweep (hidden sheets and rows, comments and notes, file properties, links and connections, embedded objects, consistent renaming) is Titan reference 04; it applies to every Apollo file. The build and voice check in Titan reference 13 applies too: fictional data has to read like a real export, with real codes, irregular dates, unround amounts and the mess a live file carries.

## Checks to run on a source set or app

- Every file opens, and every app view the task needs is reachable from the starting state.
- Each request in the brief can be completed from what is supplied.
- Each trap's deciding record is present, readable and in the version the model sees.
- Identifiers, dates and statuses are stable across sources, so a record can be followed from one to the next.
- Entity, period, units and currency agree across any reports the answer combines, or the difference is itself part of the task and resolvable.
- For an app action: the starting state is recorded and can be restored for the model run; the expected change and how to confirm it are specified.
- For a recommendation: nothing in the task requires the model to change the underlying records.
- No answer leaks: no worked figure, no likely-error note, no grading check, no filename that names the result.
- File count inside 10 to 50 for a file-based task, each file earning its place.
