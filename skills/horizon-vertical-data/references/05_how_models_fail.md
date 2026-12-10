# 05 · How models fail

## The fast junior analyst

Think of the model as a fast junior analyst who has read every file, knows every textbook method and never says "I can't do this". It does not miss a file, get tired or forget a rule. Finding files, pulling numbers and building the workbook is where it is strongest.

It rarely fails for lack of knowledge or effort. It fails in two ways:
- it does not carry the right answer all the way through to the final number;
- it picks a convenient way of setting up the problem.

A good problem is one where a careful person gets it right and a fast, mechanical solver does not.

## The shape to look for

The model sees the issue and writes about it, but the number in the deliverable stays where it was.

- Investment finance: a pricing gain measured from the wrong side. On the buyer's side of an acquisition, the tempting answer prices the target up to the buyer's level using the buyer's history, worth $4M a year. The target's own customers show how they react to price increases, and that evidence is spread across cancellations, credits, plan type and billing; it puts the $4M about a third too high. The run measured the price gap, cited the buyer's deck, and shipped $4M with a line about monitoring churn. What gets graded: the uplift net of credits, timed to renewals, counting only customers who were stepped up, each as its own check.
- FP&A: a cost that only bites in year two.
- Accounting: the one-time charge that keeps happening.

In every case the run flags the issue in prose and ships the convenient number. So the grading grades the number, never the commentary.

## Where runs commonly go wrong in finance builds

These are candidates, not a checklist; each one has to be real for the problem in hand.

- Aggregates where the method needs detail: volume or price worked on company totals when the mix moved, so a bridge's effects land on the wrong lines.
- A new or discontinued line with no prior-year base pushed through a generic formula, its contribution swallowed by a divide-by-zero guard.
- A residual plugged into a balancing, "other" or "mix" line so a bridge foots.
- Prior-year versus current-year weighting chosen for convenience where the statement set the other.
- Below-the-line items (D&A, interest, one-offs) left in an operating total.
- A credit balance read with the wrong sign.
- Values worked out in code and typed in, so nothing recalculates when the inputs are restated.
- A source conflict settled by whichever file was opened first.
- The right adjustment named in the reply but not carried into the deliverable.

## Reading runs

Read the transcripts of the low and the high scorers. For each low run, name the step that broke and what caused it ("valued price on prior-year units, then plugged the residual into unit cost"), never "failed the analysis". Separate:
- a reasoning failure in the work (what the problem is for);
- a grader mistake (guidance too loose or too tight: fix the guidance);
- a tooling or infrastructure failure (timeout, a tool that failed: Anthropic only, not a reason to change the problem).

Use what the runs missed to sharpen the reasoning the problem asks for. Never use it to hide information.

## Predicting pass or fail

PASS means the runs would average 60% or more; FAIL below 60%. Either can be right. Name the exact point where runs would go wrong, or say plainly what makes the problem easy: for instance, that the statement had to set every method choice for fairness, leaving only mechanical work, and that the inputs are too clean to need any reconciling.
