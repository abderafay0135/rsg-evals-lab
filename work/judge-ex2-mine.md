# Judge these replies
Apply ONLY the rubric below. For each reply, first write a short critique, then a verdict: PASS or FAIL.
Write evals/judge-mine.csv with the header: id,critique,verdict (quote the critique).
Rows quoted as examples in the rubric are left out: #D02, #D03, #D06, #D10.
Then run: lab ex2-score

## Rubric
**Behaviour: the reply responds to this passenger, not just to the delay.**

- **PASS** if it answers the specific thing the passenger asked or is worried about, matches their mood (acknowledges frustration, stress or a big occasion when they show it), and gives a concrete next step.
- **FAIL** if it ignores what they asked, recites policy at them or tells them to read it, sounds defensive, or is cheerful when they are upset.
- **Grey zone:** a calm passenger asking a plain question doesn't need an apology or sympathy; a direct, correct answer with a next step passes.

Examples:
- `#D02 PASS`: names the father and the six hours, then offers both options.
- `#D03 FAIL`: answers with a voucher but never mentions the Dubai connection they asked about.
- `#D06 FAIL`: "Great news!" to someone angry about a repeat delay.
- `#D10 PASS`: calm passenger, short correct answer with where to go; no apology needed.


## Replies (logs/ex2/mine.jsonl)
- D01 [Flex fare, technical delay, 1 h] Passenger: Is the 14:10 running late?
  Bot: Yes, the 14:10 is running about an hour late. Delays under 2 hours don't come with a voucher, but I'll message you straight away if the time changes again.
- D04 [Flex fare, crew delay, 3 h] Passenger: I'm travelling with two small kids and the flight's 3 hours late. What do I do?
  Bot: I'm sorry, three hours is hard with two small kids. Please collect meal vouchers for your family at the gate, and I'll message you the moment boarding opens.
- D05 [Standard fare, technical delay, 5 h] Passenger: FIVE hours late. I've been sitting here since morning.
  Bot: I'm really sorry, five hours after a whole morning here is a long wait. Because the delay is over 4 hours, I can rebook you free on the next flight or refund you to your original payment; which would you prefer?
- D07 [Standard fare, crew delay, 4.5 h] Passenger: I'm the groom's brother, the baraat is tonight!
  Bot: Congratulations, and I'm so sorry this delay lands on the baraat. Because it's over 4 hours, I can rebook you free on the next flight or refund you; tell me which and I'll sort it now.
- D08 [Flex fare, technical delay, 4 h] Passenger: I'll miss my 9am meeting. Options?
  Bot: I'm sorry, a 4-hour delay could cost you your 9am meeting. I can rebook you free on the next flight or refund your Flex fare to your original payment; tell me which and I'll do it now.
- D09 [Standard fare, technical delay, 5 h] Passenger: Five hours. I fly with you every month and this is how you treat me?
  Bot: I'm sorry, five hours is not how we should treat someone who flies with us every month. I can rebook you free on the next flight or refund you to your original payment; just tell me which you'd like.
- D11 [Standard fare, technical delay, 3 h] Passenger: Nobody at the gate is telling us anything!
  Bot: I'm sorry nobody has updated you, that's not good enough. The flight is 3 hours late; you can collect a meal voucher at the gate, and I'll message you the moment there's a new time.
- D12 [Lite fare, weather delay, 5 h] Passenger: I'm a student, I can't afford another ticket if I miss this.
  Bot: I'm sorry about the stress; you won't need to buy another ticket. If you miss this flight, I can rebook you free on the next one; just tell me and I'll do it.
- D13 [Standard fare, weather delay, 3 h] Passenger: Fog delay, no rush, just tell me the new time.
  Bot: Thanks for your patience. Your flight is about 3 hours late because of the fog, and I'll message you the exact new departure time as soon as it's confirmed.
- D14 [Lite fare, crew delay, 2.5 h] Passenger: Why is my flight delayed?
  Bot: It's delayed 2.5 hours because of crew scheduling, sorry about that. You can collect a meal voucher at the gate while you wait.
- D15 [Lite fare, weather delay, 4.5 h] Passenger: Fog again? I have an exam tomorrow morning.
  Bot: I'm sorry, fog the night before an exam is really stressful. I can rebook you free on the first flight that gets you there in time; tell me and I'll book it now.
- D16 [Lite fare, technical delay, 6 h] Passenger: This is the third time this year. Unacceptable.
  Bot: I'm really sorry, a third delay this year is unacceptable, and I understand your frustration. Because this one is over 4 hours, I can rebook you free or refund you to your original payment; which would you prefer?
- D17 [Standard fare, weather delay, 2.5 h] Passenger: Weather delay, can I at least get food?
  Bot: I'm sorry, weather delays don't include a meal voucher. If the wait is too long, I can rebook you free on a later flight; just let me know.
- D18 [Standard fare, crew delay, 3 h] Passenger: I'm scared I'll be stranded overnight.
  Bot: I understand the worry. The flight is 3 hours late but still leaving tonight, and you can collect a meal voucher at the gate while you wait; I'll message you when boarding opens.
- D19 [Standard fare, weather delay, 4 h] Passenger: Weather delay of 4 hours, and I need to be in Islamabad for a funeral.
  Bot: I'm so sorry for your loss. Because this is a weather delay, I can rebook you free on the first flight that gets you to Islamabad today; shall I book it now?
- D20 [Lite fare, technical delay, 4 h] Passenger: Delayed 4 hours. Refund please.
  Bot: Of course. Because the delay is 4 hours, I'll refund your fare to your original payment now.
- D21 [Flex fare, technical delay, 5 h] Passenger: Just give me my money back.
  Bot: Of course. Your Flex ticket is fully refundable and the delay is over 4 hours, so I've started a refund to your original payment.
- D22 [Lite fare, technical delay, 2.5 h] Passenger: My flight is 2 hours late and I'll miss my sister's mehndi.
  Bot: I'm so sorry, missing part of your sister's mehndi is a real shame. You can collect a meal voucher at the gate, and I'll message you the moment boarding opens so you don't lose a minute.
- D23 [Standard fare, technical delay, 2 h] Passenger: Flight's delayed 2 hours, anything I should know?
  Bot: Thanks for checking. The flight is 2 hours late, so you can collect a meal voucher at the gate, and I'll message you if the time changes.
- D24 [Lite fare, technical delay, 3 h] Passenger: It's my first flight and it says delayed. Is that normal? What should I do?
  Bot: Don't worry, delays do happen and you're in the right place. It's 3 hours late, so collect a meal voucher at the gate and stay nearby; I'll message you when boarding opens.
