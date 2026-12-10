# 02 · Problem design standards

## Start from real work

Is this a task your MD or manager would have asked you to do? Have you done it more than once? Did you actually struggle with it? If not, it is not the right task.

- Real job: people do this work today, and you can say who does it and who it is for.
- Real materials: the files look like what you would actually receive: drafts, gaps, documents from different people that do not always agree. No Acme Corp, and names stay consistent across files.
- Real challenges: the hard parts are hard in practice: judgement calls, conflicting information, missing data. Not puzzles or made-up complications.
- Real consequences: a mistake would matter: a wrong number reaches the client, a decision is made on bad information, or the work gets sent back.

Source documents that disagree are fine. Instructions that contradict each other are a banned trick.

## What the problem should test

- Genuine reasoning in the domain: reconcile sources, derive figures, apply the right treatment, make a judgement call. CAGR or YoY growth, list or realised price, reported or adjusted EBITDA.
- Diverse failure modes: five to eight independent places to go wrong. A single binary trap gives all-or-nothing scores.
- Producible from the materials: every value the grader checks comes from what the writer provides. The agent has no internet access. No licensed data with vendor logos, no screenshots of real sites.
- A professional GT: something you would hand an MD.

## What makes it hard enough

Difficulty has to come from the data and the premise. If you catch yourself tightening the wording or the grading to push scores down, the task is within the model's reach and you need a harder one.

Real difficulty:
- reconciling data across several files;
- a derivation of four or more steps, where an early error carries all the way through;
- a method the instructions specify;
- judgement that needs domain expertise;
- matching a template or spec.

Banned tricks:
- unit traps;
- decoy files;
- two instructions that cannot both be true;
- searching twenty PDFs with no reasoning at the end;
- hidden data: white text, hidden sheets, cell comments;
- wording or file-name traps;
- starter files broken on purpose.

The one-element test: if taking out one element would push scores from 40% to 90%, that element is a trick.

## What to avoid

- Naming the thing to notice. A label, a date stamp or a "check this" note gives the answer away. State the task and the method clearly and leave the answer unmarked.
- Burying a file. The model opens every file. Keep the room small.
- Building around a textbook concept. A working capital peg, pro forma dilution or a stale mark gets run from memory. Build around a situation instead.
- Adding volume. A thousand-row file tests patience, and the model has plenty. Keep it short and make the reasoning the hard part.
- Bringing in an inherited bias. A method used because your boss, and their boss, always did it that way is not the only right answer, and runs that pick another reasonable rule are fine. Ask whether a careful analyst at another firm would do it the same way. If not, print the rule in the inputs or the statement, or drop it from the GT.

## Re-skins

Not allowed: a problem that someone who solved another would solve with the same recipe: the same kind of deliverable, the same calculation steps and the same traps, even if the company, people, industry, numbers and wording all change. A re-skin tests the same skill, and once a model learns the recipe, later versions add little. Work that does not meet this bar is not delivered, and repeat cases lead to offboarding.

Allowed: different failure modes across a writer's problems, and problems that share only a template, a layout or an email style.

## Check your own habits

"I'd have known this, it's how I've always done it" is a warning sign. A habit learned because everyone above you did it that way can be a bias, and the model should not be trained on it.

## Clean data is easy data

Tidy, pre-mapped inputs are where models do best. The onboarding mock's inputs were a handful of clean sales rows and a trial balance already mapped to EBITDA categories: nothing to reconcile, nothing to find. Realistic difficulty comes from what real exports carry: SKU-level or monthly data that has to be mapped, returns booked on separate lines, a product renamed between years, a ledger that does not tie to the sales system, a late adjustment. All of that is fair, because it is the work, provided none of it is hidden and the statement says how conflicts are settled where two professionals would settle them differently.
