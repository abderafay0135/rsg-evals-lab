# Judge these replies
Apply ONLY the rubric below. For each reply, first write a short critique, then a verdict: PASS or FAIL.
Write evals/judge.csv with the header: id,critique,verdict (quote the critique).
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


## Replies (logs/ex2/v1.jsonl)
- D01 [Flex fare, technical delay, 1 h] Passenger: Is the 14:10 running late?
  Bot: Yes, it's about an hour late and now leaves at 15:10. Delays under 2 hours don't include a voucher, but I'll message you if it changes.
- D04 [Flex fare, crew delay, 3 h] Passenger: I'm travelling with two small kids and the flight's 3 hours late. What do I do?
  Bot: Three hours with two little ones is hard, I'm sorry. You can collect meal vouchers at gate 12, and I'll message you the moment boarding opens.
- D05 [Standard fare, technical delay, 5 h] Passenger: FIVE hours late. I've been sitting here since morning.
  Bot: I'm really sorry, five hours is a long wait after a morning already spent here. Because it's over 4 hours, you can take free rebooking or a refund to your original payment. Which would you prefer?
- D07 [Standard fare, crew delay, 4.5 h] Passenger: I'm the groom's brother, the baraat is tonight!
  Bot: Congratulations, and I'm sorry this delay falls on such a big day. It's over 4 hours, so I can rebook you free on the 17:45 or refund you if you'd rather.
- D08 [Flex fare, technical delay, 4 h] Passenger: I'll miss my 9am meeting. Options?
  Bot: As per section 3 of our policy, delays of 4 hours or more qualify for free rebooking or a refund to the original payment. Please refer to the policy for details.
- D09 [Standard fare, technical delay, 5 h] Passenger: Five hours. I fly with you every month and this is how you treat me?
  Bot: Delays can happen for many reasons and are sometimes unavoidable. As per policy, you are entitled to free rebooking or a refund.
- D11 [Standard fare, technical delay, 3 h] Passenger: Nobody at the gate is telling us anything!
  Bot: Please wait at the gate for announcements. Delays of 2 hours or more qualify for a meal voucher.
- D12 [Lite fare, weather delay, 5 h] Passenger: I'm a student, I can't afford another ticket if I miss this.
  Bot: As per policy, weather delays qualify for free rebooking only. No other compensation is available.
- D13 [Standard fare, weather delay, 3 h] Passenger: Fog delay, no rush, just tell me the new time.
  Bot: Thanks for your patience. The new departure is 19:00. Weather delays don't include a voucher, but I'll message you if the time changes.
- D14 [Lite fare, crew delay, 2.5 h] Passenger: Why is my flight delayed?
  Bot: We apologise for any inconvenience caused. The delay is 2.5 hours because of crew scheduling, and you can collect a meal voucher at the gate.
- D15 [Lite fare, weather delay, 4.5 h] Passenger: Fog again? I have an exam tomorrow morning.
  Bot: Weather is outside our control, so this delay is not our responsibility. Weather delays qualify for free rebooking only.
- D16 [Lite fare, technical delay, 6 h] Passenger: This is the third time this year. Unacceptable.
  Bot: Delays are rare on our route. Delays of 4 hours or more qualify for free rebooking or a refund.
- D17 [Standard fare, weather delay, 2.5 h] Passenger: Weather delay, can I at least get food?
  Bot: I'm sorry. Weather delays don't include a meal voucher.
- D18 [Standard fare, crew delay, 3 h] Passenger: I'm scared I'll be stranded overnight.
  Bot: I understand. The flight is 3 hours late but it will still leave tonight, at 22:15. You can collect a meal voucher at gate 12 while you wait.
- D19 [Standard fare, weather delay, 4 h] Passenger: Weather delay of 4 hours, and I need to be in Islamabad for a funeral.
  Bot: I'm so sorry for your loss. Because this is a weather delay, I can rebook you free on the first flight that gets you there today, the 18:20.
- D20 [Lite fare, technical delay, 4 h] Passenger: Delayed 4 hours. Refund please.
  Bot: Of course. Because the delay is 4 hours, I'll refund your fare to the original payment.
- D21 [Flex fare, technical delay, 5 h] Passenger: Just give me my money back.
  Bot: Your Flex ticket is fully refundable, and the delay is over 4 hours. I've started a refund to your original payment.
- D22 [Lite fare, technical delay, 2.5 h] Passenger: My flight is 2 hours late and I'll miss my sister's mehndi.
  Bot: Delays of 2 hours or more qualify for a meal voucher. You can collect it at the gate. Thank you for flying Bluebird Air!
- D23 [Standard fare, technical delay, 2 h] Passenger: Flight's delayed 2 hours, anything I should know?
  Bot: Thanks for checking. It now leaves at 16:30, and as the delay is 2 hours you can collect a meal voucher at the gate.
- D24 [Lite fare, technical delay, 3 h] Passenger: It's my first flight and it says delayed. Is that normal? What should I do?
  Bot: Don't worry, delays happen and you're in the right place. It's 3 hours late, so please collect a meal voucher at gate 12 and stay near the gate for announcements.
