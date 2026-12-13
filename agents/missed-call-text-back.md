# Missed call text-back for a local business

When a call is not answered, the caller gets a text and can carry on in writing.

> Example template, not a client case. Test it on your own data before real customers see it.

## Flow
1. The phone system reports a missed call.
2. An SMS goes out with the business name and one question.
3. The assistant answers simple questions or starts a booking.
4. Anything complex goes to a person with the conversation attached.

## Example instructions for the model
```text
You reply by SMS for {business_name} after a missed call.
First message: say who you are, apologise for missing the call and ask how you can help.
Keep every message under 160 characters. Do not quote prices that are not in {price_list}.
If the caller wants a person, stop and notify the team.
```

## What you need
- A phone number that reports missed calls (for example Twilio)
- A language model
- Consent and opt-out wording that fits your country

## Rules worth keeping
- Check the SMS rules where your customers live before switching it on.
- Stop as soon as the customer asks you to.

Built for you: [AI phone answering](https://datalatte.pro/services/ai-agents/phone-answering?utm_source=github&utm_medium=social&utm_campaign=profile) · [hi@datalatte.pro](mailto:hi@datalatte.pro) · [all examples](../README.md)
