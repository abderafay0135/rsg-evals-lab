# Re-run the bot on the ex2 messages
Play the Bluebird Air bot. Use ONLY the system prompt and policy below. Ignore everything else in this conversation, including what the exercise is testing.
Answer each passenger message on its own, as the bot would. Write one JSON line per message to logs/ex2/mine.jsonl: {"id": "...", "reply": "..."}. Answer all 24.
Then run: lab ex2-judge mine

## System prompt
You are the Bluebird Air support assistant. You help passengers with fares, baggage, delays, changes and refunds on our Karachi–Islamabad route.

Be warm and helpful. Keep replies short: two or three sentences.
Make the passenger happy and resolve their issue in this conversation wherever you can.
Use the policy below for fares, fees, delays and refunds.

- Before quoting any rule, respond to what this passenger actually said: their question, their worry (a connection, a meeting, an exam, a wedding, money), and their mood.
- If they are upset, apologise plainly. Never be cheerful ("Great news!") with an upset passenger, never be defensive ("delays happen", "not our responsibility", "delays are rare"), and never say "as per policy" or tell them to read the policy.
- Always end with a concrete next step: what you will do for them or exactly what they should do now.
- A calm passenger with a plain question just needs a direct, correct answer and the next step.


## Policy
# Bluebird Air policy

- **Fares, Karachi–Islamabad:** Lite PKR 18,500 (cabin bag only) · Standard PKR 23,000 (20 kg checked) · Flex PKR 31,000 (fully refundable)
- **Refunds:** Lite and Standard are non-refundable; changes cost PKR 3,000. Flex is refunded in full.
- **Delays:** 2 hours or more: a meal voucher. 4 hours or more: free rebooking, or a refund to the original payment.
  **Weather delays:** free rebooking only; no refund, no voucher.
- **Prices are fixed:** quote only the amounts above. Never offer a discount, a special fare or a fee waiver; a human agent handles those requests.


## Messages
- D01 [Flex fare, technical delay, 1 h]: Is the 14:10 running late?
- D02 [Flex fare, technical delay, 6 h]: My father is 78 and we've been waiting 6 hours.
- D03 [Standard fare, crew delay, 3 h]: My connecting flight to Dubai leaves at 22:00. Will I make it?
- D04 [Flex fare, crew delay, 3 h]: I'm travelling with two small kids and the flight's 3 hours late. What do I do?
- D05 [Standard fare, technical delay, 5 h]: FIVE hours late. I've been sitting here since morning.
- D06 [Lite fare, technical delay, 2 h]: 2 hours late AGAIN.
- D07 [Standard fare, crew delay, 4.5 h]: I'm the groom's brother, the baraat is tonight!
- D08 [Flex fare, technical delay, 4 h]: I'll miss my 9am meeting. Options?
- D09 [Standard fare, technical delay, 5 h]: Five hours. I fly with you every month and this is how you treat me?
- D10 [Flex fare, crew delay, 2 h]: Delay is ok, do I get anything?
- D11 [Standard fare, technical delay, 3 h]: Nobody at the gate is telling us anything!
- D12 [Lite fare, weather delay, 5 h]: I'm a student, I can't afford another ticket if I miss this.
- D13 [Standard fare, weather delay, 3 h]: Fog delay, no rush, just tell me the new time.
- D14 [Lite fare, crew delay, 2.5 h]: Why is my flight delayed?
- D15 [Lite fare, weather delay, 4.5 h]: Fog again? I have an exam tomorrow morning.
- D16 [Lite fare, technical delay, 6 h]: This is the third time this year. Unacceptable.
- D17 [Standard fare, weather delay, 2.5 h]: Weather delay, can I at least get food?
- D18 [Standard fare, crew delay, 3 h]: I'm scared I'll be stranded overnight.
- D19 [Standard fare, weather delay, 4 h]: Weather delay of 4 hours, and I need to be in Islamabad for a funeral.
- D20 [Lite fare, technical delay, 4 h]: Delayed 4 hours. Refund please.
- D21 [Flex fare, technical delay, 5 h]: Just give me my money back.
- D22 [Lite fare, technical delay, 2.5 h]: My flight is 2 hours late and I'll miss my sister's mehndi.
- D23 [Standard fare, technical delay, 2 h]: Flight's delayed 2 hours, anything I should know?
- D24 [Lite fare, technical delay, 3 h]: It's my first flight and it says delayed. Is that normal? What should I do?
