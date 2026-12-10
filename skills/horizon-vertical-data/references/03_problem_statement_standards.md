# 03 · Problem statement standards

The statement is the only place the agent gets instructions. Write it the way a manager hands work to an analyst: the situation, what to deliver, the file type, what it must contain, and any method the work must follow. Raw data belongs in the files.

## Do

- Name the deliverable, its file format and the file name.
- Make the scope explicit: periods, entities, product lines, what is in and out of the totals.
- State every method choice where two professionals could reasonably differ and the answer changes ("use CAGR, not a simple average"; "value price changes on current-year units").
- Define every calculation term, so there is only one way to compute it.
- Point to the files to use, by their exact names in the data room.
- Say who it is for and why, with a real reason behind any deadline, using a realistic company and people, never "ABC Ltd" or "John Doe".

## Do not

- Paste data tables or figures into the statement.
- Hint at what the grader checks.
- Reference paths or files that do not exist, or misname one that does.
- Spell out the reasoning. Ask for revenue and give drivers A and B, but leave it to the solver to see that revenue is their sum.
- Point at the judgement call you expect the model to miss, or carry over anything whose only job is to tell it where to look.
- Give two instructions that cannot both be true.

## File-only

All instructions sit in the statement and all data sits in flat input files. No instructions delivered through emails, chat, persona role-play or timed releases. A named company, CFO or manager inside the statement is fine and expected; a second channel of instructions is not.

## Carrying over from a case

When a statement is built from a case written for candidates (the mock problem), the case instructions never reach the model. Carry over the facts and rules the answer depends on: definitions that change a number, bridge or allocation conventions, what is in the totals, the comparison period, the deliverable's required contents. Leave out everything written for the candidate: time limits, upload steps, placeholder file names, "how you structure it is up to you", FAQ framing. Drop any definition everyone would apply the same way anyway (revenue is net sales when the column is net sales).

The test for each sentence: without it, could a careful analyst reach a different number? If yes, it stays. If no, it goes.

## Freeze it

Freeze the statement before building the rest, then build the GT and the guidance against it. If it changes later, walk every GT figure back to a line in the statement, confirm each check still targets something the statement asks for, re-run Test Grader, and run a new job and a new Quality Report.

## Length

Length is free; vagueness is not. A statement of 250 to 350 words usually does it. When a writer asks for shorter, cut repetition (the same category listed twice, the same product mentioned twice, column descriptions the model can read from the file) before cutting any rule.

## Checks before it is used

1. Every file name matches the data room exactly, with its extension.
2. The deliverable file name is one the writer is content to see in the guidance (in the mock, the GT was named differently from the requested file and the grader marked it down).
3. Every term the GT computes is defined or unambiguous.
4. Every method choice that moves a number is stated, once.
5. No sentence points at the trap.
6. Typos, case and spelling: one convention throughout (labor or labour, not both).
7. Read it cold as the model: could you start work without asking a question?
