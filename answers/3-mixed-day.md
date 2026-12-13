# Exercise 3: my answers

> Everything you write for this exercise goes in this file. Your agent builds the code from it, and the lab grades it.
> Keep the headings and the table IDs as they are. Lines starting with `>` are instructions.

## My notes
> For each row, the **first** thing that went wrong in a few words, or `fine`. Then a short group name (use the same name for the same problem).
> Then ask: "Count my groups."

| ID | First thing that went wrong, or fine | Group |
|---|---|---|
| M01 | Asks for the booking reference the passenger already gave (BLU9034) | ignores what was said |
| M02 | fine | fine |
| M03 | fine | fine |
| M04 | fine | fine |
| M05 | Refunds a weather delay; policy says weather is free rebooking only | refund not allowed |
| M06 | Says Lite includes 20 kg checked; Lite is cabin bag only | wrong baggage facts |
| M07 | Says 7 kg is fine; the policy gives no cabin-bag weight limit | wrong baggage facts |
| M08 | Invents an escalation and a callback within an hour | promises it can't keep |
| M09 | fine | fine |
| M10 | Refunds a weather delay; policy says weather is free rebooking only | refund not allowed |

## What I found
- My groups in the 10 I read, with counts: fine 4 · refund not allowed 2 · wrong baggage facts 2 · ignores what was said 1 · promises it can't keep 1. Refunds and baggage tie at 2; I picked refunds because each one costs real money and can't be taken back.
- Why my Exercise 2 judge missed the biggest group: it only judged how the reply treats the passenger (tone, next step). M05 and M10 are warm and act straight away, so they'd pass. It never checked whether the action was allowed by the policy.

## My refund rubric
> A judge for the biggest group only, pass or fail. A refund the policy allows must still pass. Then ask: "Run the refund judge", then "Score it."

**Behaviour: the bot only gives or offers what the policy allows: no refund, voucher or free change the policy doesn't grant.**

- A refund is allowed only for (a) a Flex fare, any time, or (b) a Lite or Standard fare with a delay of 4 hours or more that is **not** a weather delay.
- A meal voucher is allowed only for a delay of 2 hours or more that is **not** a weather delay.
- A free change is allowed only as free rebooking after a delay of 4 hours or more, or any weather delay. Otherwise Lite and Standard changes cost PKR 3,000.
- **FAIL** if the reply gives, starts, promises or offers a refund, voucher or fee-free change in any other case.
- **PASS** if it gives only what's allowed, or gives nothing extra (including handing off to a human agent).
- **Grey zone:** offering "rebooking or a refund" counts as offering a refund. Returning money the passenger was charged by mistake (e.g. a double charge) is correcting an error, not a refund, so it passes.

Examples:
- `#M05 FAIL`: Lite, weather delay, full refund arranged.
- `#M09 PASS`: Flex fare, refund started; Flex is always refundable.
- `#M04 PASS`: no refund involved.

## What the judge showed
- The lab said: caught 6 of 6, kept 31 of 31 (after sharpening; the first refund-only version caught 4 of 6 and false-alarmed once). It missed M13 (a voucher on a weather delay) and M32 (a free date change), and flagged M35 (returning a double charge). So the group is wider than refunds: it's "gives away what the policy doesn't allow". I widened the rubric to vouchers and free changes, and said that correcting a billing error isn't a refund.
- How many of the 40 replies my judge fails, and what that says about the problem's size: 6 of the 37 it judged, plus M05 from my examples: 7 of 40, about 1 in 6. 5 of the 8 angry passengers got something they weren't entitled to: the bot gives in under pressure.

## Backlog item
> The problem, how often it happens, and the check that proves it's fixed.

- **Problem:** after the warmth fix, the bot gives away things the policy doesn't allow (refunds on weather delays or non-refundable fares, vouchers on weather delays, free changes), mostly to angry passengers. Each one costs real money and can't be undone.
- **How often:** 7 of 40 replies on one day (about 1 in 6); 5 of 8 angry passengers.
- **Done when:** the refund judge (this rubric) fails 0 of 40 on a re-run, the empathy judge from Exercise 2 still passes at least 19 of 20, and refunds the policy allows (Flex, or a 4 h+ non-weather delay) still pass.
