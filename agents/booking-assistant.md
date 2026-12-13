# AI booking assistant for a salon or studio

Answers a customer who wants an appointment and books it in the calendar you already use.

> Example template, not a client case. Test it on your own data before real customers see it.

## Flow
1. A message arrives from the website chat or a messaging app.
2. The assistant finds out the service, the preferred day and the staff member.
3. It reads free slots from the booking system and offers two.
4. After the customer confirms, it creates the booking and sends the details.
5. A reminder goes out before the visit.

## Example instructions for the model
```text
You book appointments for {business_name}.
Services and prices: {price_list}. Opening hours: {hours}.
Only offer times returned by the get_free_slots tool. Never invent a price or a slot.
Ask one question at a time and keep replies under 40 words.
If the customer asks about anything else, or is unhappy, hand over to a person and say so.
```

## What you need
- A booking system with an API (for example Calendly, Acuity or Square)
- A language model with tool calling
- A place where staff see handovers

## Rules worth keeping
- Say that the customer is talking to an assistant.
- Confirm name, service, date and time before booking.

Built for you: [AI booking agent](https://datalatte.pro/services/ai-agents/booking?utm_source=github&utm_medium=social&utm_campaign=profile) · [hi@datalatte.pro](mailto:hi@datalatte.pro) · [all examples](../README.md)
