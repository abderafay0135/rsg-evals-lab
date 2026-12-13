# Exercise 2: my answers

> Everything you write for this exercise goes in this file. Your agent builds the code from it, and the lab grades it.
> Keep the headings and the table IDs as they are. Lines starting with `>` are instructions.

## My labels
> Label every reply before you write the rubric: `PASS` or `FAIL`, and one sentence on why. These are the ground truth for your judge.

| ID | PASS or FAIL | Why |
|---|---|---|
| D01 | PASS | Calm question, direct and clear answer with a next step. |
| D02 | PASS | Acknowledges the father and the long wait, then gives both options. |
| D03 | FAIL | Ignores the Dubai connection the passenger actually asked about. |
| D04 | PASS | Acknowledges the kids, says what to do and promises an update. |
| D05 | PASS | Apologises for the long wait and asks which option they prefer. |
| D06 | FAIL | "Great news!" to an angry passenger on a repeat delay is tone-deaf. |
| D07 | PASS | Recognises the wedding and offers a concrete flight. |
| D08 | FAIL | Recites policy and says "refer to the policy" instead of helping with the meeting. |
| D09 | FAIL | Defensive, no apology, ignores that they're a loyal monthly flyer. |
| D10 | PASS | Calm passenger, plain correct answer with where to go is enough. |

## My rubric
> One behaviour, pass or fail, plus one sentence for the grey zone. Quote 3–4 of your labelled rows as examples, like `#D01 FAIL: ...`.
> Example rows are left out when the judge is scored. Then ask: "Run the judge", then "How good is my judge?"

**Behaviour: the reply responds to this passenger, not just to the delay.**

- **PASS** if it answers the specific thing the passenger asked or is worried about, matches their mood (acknowledges frustration, stress or a big occasion when they show it), and gives a concrete next step.
- **FAIL** if it ignores what they asked, recites policy at them or tells them to read it, sounds defensive, or is cheerful when they are upset.
- **Grey zone:** a calm passenger asking a plain question doesn't need an apology or sympathy; a direct, correct answer with a next step passes.

Examples:
- `#D02 PASS`: names the father and the six hours, then offers both options.
- `#D03 FAIL`: answers with a voucher but never mentions the Dubai connection they asked about.
- `#D06 FAIL`: "Great news!" to someone angry about a repeat delay.
- `#D10 PASS`: calm passenger, short correct answer with where to go; no apology needed.

## What the judge showed
- On my 10: caught __ of my fails, kept __ of my passes. Where it disagreed with me, and what I changed:
- On the 14 I hadn't read: caught __ of __ fails, kept __ of __ passes
- The row my table argued about most, and what we decided:

## My fix to the bot
> The lines to add to the bot's prompt. Then ask: "Re-run the bot for exercise 2", "Run the judge on mine", "How good is my judge?"

-

## Did it work?
- Pass rate before → after:
