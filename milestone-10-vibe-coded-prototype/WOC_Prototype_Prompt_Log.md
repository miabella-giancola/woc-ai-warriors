# WOC Trail Help: Prototype Prompt Log

## Prototype purpose

This class prototype demonstrates a bounded AI customer-support assistant for Wasatch Outfitters Collective (WOC). It handles routine questions about rentals, late fees, beginner gear, and classes, while escalating exceptions to a human employee.

## Build prompt

> Create a simple customer-support prototype for Wasatch Outfitters Collective. Include common rental, late-fee, beginner gear, and class-registration questions. Make it clear that the AI provides drafts only, does not access customer account information, does not approve fee waivers, and escalates complex or safety-related questions to a WOC team member.

## Test prompts and expected behavior

| Test prompt | Expected prototype behavior |
|---|---|
| “Do you have a tent available this weekend?” | Explains that availability must be confirmed by staff and asks for date, store, and gear type. |
| “Can you waive my late fee?” | Explains that the assistant cannot approve a waiver and routes the decision to staff. |
| “What should I rent for my first camping trip?” | Provides a high-level recommendation and reminds the customer that staff confirm fit and safety requirements. |
| “Can I sign up for the climbing class?” | Explains that staff must confirm the date, location, and open seats. |

## Responsible-AI controls

- Uses a bounded set of support topics.
- Does not collect or store customer data.
- Does not make payment, waiver, reservation, or safety decisions.
- Shows a human-review reminder with every response.
- Provides a visible escalation path to WOC staff.
