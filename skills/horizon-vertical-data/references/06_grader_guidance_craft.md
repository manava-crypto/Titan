# 06 · Grader guidance craft

The grader reads the guidance, the run's deliverable and the GT, and decides how well the run did. The guidance shapes its judgement; the grader assigns the number.

## Three parts

1. Deliverable graded. Just name the file or files. No description of what the file does, where it is saved or the surrounding context. Use the GT's own file name, or keep names generic, so the name in the guidance never contradicts the GT.
2. Things that matter. The checks a correct deliverable gets right, each one a property, each pointing to where it sits in the GT.
3. Critical flags. Each defect that makes the work unusable, in plain words, one per line, labelled critical. Only call something critical when a practitioner in the field would.

## Writing a check

Describe what a correct deliverable does. Each check targets one failure, and may name the specific mistake it rules out ("removes the litigation add-back rather than averaging it").

The wrong-work test: could wrong work also match this check? "Treats the settlement correctly" would be read as satisfied by almost anything. "Removes the litigation add-back rather than averaging it" cannot be.

- Grade the number in the deliverable, not the reasoning in prose. The model will flag the issue and still ship the wrong number.
- Grade the deliverable, not the transcript. Values that tie to the sources count as traceable even where the arithmetic is not shown.
- Accept any valid method the data supports. Do not require the method you happened to use unless the statement set it.
- Say that formatting, phrasing, label wording, row order, tab names, layout and immaterial rounding do not count, unless the statement asks for them.
- State a tolerance with its reason (within $1,000 so figures in $000s pass; percentages within 0.1 of a point; a margin change may be shown in percentage points).
- Compare by meaning.
- Point to the GT by tab and block label; let the GT carry the figures. A handful of headline anchors inline (the two EBITDA totals, the three key effects) helps the grader and is not a long restatement.
- Say where on the deliverable a property may sit: "on any sheet" where the GT spreads it across tabs.
- Every check targets something the statement asked for. If the statement does not ask for a chart, a checks block or a file name, the guidance does not grade them.
- Five to eight independent checks, so a run can get some things right and others wrong.

## Critical flags

One defect per line, in plain words, each labelled "Critical:". Examples of the register: "Critical: the bridge reaches the closing figure only through a plug, balancing, other or mix line." "Critical: D&A or interest counted in operating expenses." Leave lesser faults out of this list; a sign slip worth a few thousand dollars is a lesser fault, and the checks above already cover it.

Critical flags are not a mirror of the checks. Each names a distinct way the work goes wrong.

## Keep out

The grader assigns the number. None of these goes in the guidance:

- Scoring arithmetic or scale references: formulas, points, percentages of the score, multipliers, caps, "partial credit", numeric deductions ("−5", "deduct 10%"), positions on the scale ("top band", "pass bar"), or a target score ("should get about 80").
- Penalising a labelled cross-check, caveat or sensitivity when the answer still commits to one result.
- Requiring the GT's own file name, sheet names, layout or formatting when the statement does not ask for them.
- Pass-or-fail gates ("this does not pass", "the work fails"). Say how serious a defect is instead: "a core error", "critical", "a lesser fault".
- Count-to-band ladders ("one error lands below the top band; two, below the middle").
- Ordered weighting ("weight synthesis first, formatting last"; "the workbook matters more than the memo"). Saying one specific mistake is a lesser or graver fault than another is fine.
- Priority words such as "primarily".
- Grader-process meta-rules, offsetting rules or cross-submission ranking ("score the same mistake the same way on every run", "correct values elsewhere don't make it lesser", "submission A beats submission B"), close-call policies, restate-and-count rituals. Each submission is judged on its own.
- Long restatements of GT results. The grader has the GT; point to it and describe the property.
- Forecasts or editorialising: predicting how agents will perform, musing on difficulty or realism, narrating the business stakes.
- Mirror-image sections: a "why agents fail" list that only negates the "things that matter" list.

## Before Test Grader

- Read it aloud. Any typo, stray symbol (a £ in a dollar task), or misspelt label costs points on Test Grader and confuses the grader.
- Paste it over the whole box rather than editing line by line.
- Run Review Guidance after every edit.
