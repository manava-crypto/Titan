# 09 · Output templates

One template per stage. Follow T1 to T9 in SKILL.md for length and form. Everything is inline prose; no tables, no code blocks in the answer, no file cards. Every check written out carries its importance and category.

---

## Template A · Task design and headroom

```
[Optional lead: one paragraph. The verdict, the area of work, task size
(standalone workflow or case task), and whether the design has room under 40%.]

Screening feedback — [each requested change, and whether it alters scope or
files and so needs the reviewer's agreement first].

The request — [user, decision, scope and cut-off, each output and what it must
contain: present or missing, with the wording to add].

Decisions — [one entry per decision. Load-bearing or independent. The record
that resolves it, followed by identifier, date and status through the sources.
READY / NOT READY.]

Likely-error notes — [one per decision: tempting shortcut, evidence that rules
it out, correct treatment, what would change. Private.]

Materiality — [for each, the shortcut's figure against the correct figure and
the planned tolerance. Name any trap that catches nothing.]

Pre-run estimate — [planned Critical checks, how many decision-bearing, how
many protective, how many independent roots, and whether that leaves room
under 40%.]

Records still needed — [each record the design needs that the pack lacks, and,
where the expert asked, the drafted record, consistent with the pack].

Fairness — [any choice two professionals could make differently that the brief
must state; any clue that is a trick rather than a record].

Verdict: READY to build / NOT READY — [the blocking items].
```

---

## Template B · Prompt check

```
[Optional lead: one paragraph.]

"[quoted phrase]" — [the rule it breaks: vague request, walkthrough, unclear
edit, hidden expectation. What a model or grader does with it. The replacement
wording, written out.]

Missing — [user, decision, scope, cut-off, output contents, edit type,
protected areas, required scenarios, graded chart, formula, linked output or
second file, each choice the answer turns on. One line each, with the words to
add.]

Voice — [Titan reference 13: tells, and the rewrite].

Verdict: READY / NOT READY — [the blocking items].
```

---

## Template C · Sources and app check

```
[Optional lead: one paragraph.]

[One entry per file, or per app view.]

[file or view] — [READY / NOT READY]. [What was opened and swept. Each finding:
what, where, what it does to the task, the exact change.]

Decisions walked — [each trap: the record, the identifier followed, the version
the model sees, and whether it supports the answer].

Starting state — [app tasks: the records and statuses the model starts from,
and whether they can be restored for the run].

Consistency — [entity, period, units and currency across combined reports].

Count and usefulness — [file count against 10 to 50; any file that carries
nothing the answer needs].

Leakage and sanitisation — [personal details, client information, answers in
notes, hidden tabs or filenames].

Build quality — [Titan reference 13 part 2, with the change].

Verdict: READY / NOT READY — [the blocking items].
```

---

## Template D · Golden check

```
[Optional lead: one paragraph.]

[One entry per requested output.]

[output] — [READY / NOT READY]. [Complete against the brief; key figures
recomputed from the records; live where the brief asks; each trap handled as
the likely-error note says.]

Across outputs — [the same measure agreeing after unit conversion and rounding;
the recommendation following from the work].

Pass check — [each check run against the golden: every Critical passes, overall
score n of N, percentage. Each failure traced to the golden or the check, with
the fix.]

Verdict: READY / NOT READY — [the blocking items].
```

---

## Template E · Rubric draft

```
[Optional lead: one paragraph. How many checks, how many Critical, and against
which minimum (3 standalone, 10 case).]

[Then the checks, numbered, major requests first.]

1. [The check, one sentence.] — Critical · [Category] · [principle]
2. [The check.] — Non-critical · [Category]

[After the list:]

Coverage — [each major request and the Critical check that covers it].

From the likely-error notes — [each trap and the check that carries it].

Numbers used — [each figure, the records it was recomputed from, and the basis
of its tolerance. Anything not recomputed is NOT VERIFIABLE.]

Alternatives accepted — [the methods and layouts the brief leaves open that
these checks pass].

Not written — [anything left out, and why: hidden preference, outside the named
area, already checked by Helios, repeats another result].
```

---

## Template F · Rubric check

```
[Optional lead: one paragraph. Verdict on the set, the count, the Critical
count against its minimum, the two or three findings that drive it.]

1. "[their check]" — KEEP. [One sentence, the evidence that clears it.]

2. "[their check]" — REWRITE. [The rule, the quoted phrase, what a grader or
model does with it. The replacement, with importance and category.]

3. "[their check]" — DROP. [Why: bundled and split elsewhere, hidden
preference, repeats n, outside the named area, already checked by Helios.]

Coverage — [any major request without a Critical check; any overcounting].

MISSING — [each gap, with the check written out].

Golden — [whether the golden passes every Critical check and reaches 95%].

Alternatives — [a correct alternative that a check would wrongly fail].

Correctness and consistency — [any check that merges the two].

Verdict: READY / NOT READY — [the blocking items].
```

---

## Template G · Model results review

```
[Optional lead: one paragraph. The Critical score after disputes, against 40%,
and the independent root causes behind the failures.]

[One entry per disputed or swept grade.]

[check, quoted] — AGREE / DISPUTE (incorrect pass / incorrect fail). [What the
returned work shows and where. Regrade, or reword the check, with the wording.]

Score — [passed over graded Critical checks, percentage, WITHIN TARGET or ABOVE
TARGET, and how each settled dispute moved it].

Root causes — [each original mistake once, with its consequences listed under
it, and whether fixing it would fix the others].

Access and fairness — [any failure caused by access, a missing input or an
unfair check; these come out first].

If above target — [the guide's row that applies, the decision to add from
references 07 and 08, the record it needs, what must be updated together, and
what to rerun].

Verdict: [WITHIN TARGET / ABOVE TARGET], [n] independent root causes.
```

---

## Template H · Ready to submit

```
[Optional lead: one paragraph on the version the reviewer will open.]

Feedback addressed — [each screening change, and confirmation of what each
output must contain].

Sources and app — [all work; each trap has evidence that resolves it].

Brief — [objective and constraints present; likely-error note and answers kept
private].

Golden — [written by the expert; outputs agree; every Critical check passed;
overall percentage].

Rubric — [each major request has a Critical check; alternatives allowed;
tolerances justified].

Model results — [latest outputs opened; score against 40%; mistakes
explained].

Verdict: READY to submit / NOT READY — [the blocking items].
```

---

## Template I · Escalation line

One line each, the only lines with a vertical bar. For anything outside the expert's control: a Helios QC flag that is a false alarm, a grader inconsistency, an app that will not load its starting state.

```
Escalation | [surface] | [what is wrong] | [reviewer / platform] | [what it blocks]
```
