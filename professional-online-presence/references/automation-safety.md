# Automation and Safety Reference

Use this reference when turning a presence plan into workflows or integrations.

## Minimum automation specification

For each workflow record:

- trigger and source;
- filters and deduplication key;
- data fields used and data minimization decision;
- action and destination;
- exact customer-facing message;
- response window and business-hours behavior;
- owner and escalation channel;
- retry, failure, and fallback behavior;
- audit log and retention period;
- success metric and test cases.

## Safe default routing

1. Receive event.
2. Normalize and deduplicate.
3. Classify only into approved intents.
4. Check business hours and consent.
5. Send an approved low-risk acknowledgement or create a human task.
6. Suppress automation for sensitive, ambiguous, hostile, or unsupported content.
7. Log outcome and handoff.

## Escalate immediately

Escalate complaints, threats, safety matters, legal or regulatory questions, payment/refund disputes, medical or financial advice, privacy/data requests, account-specific orders, uncertain identity, media inquiries, and any request that requires an unverified promise.

## Message template shape

“Thanks for reaching out to [business]. We received your message about [topic]. [Useful verified next step]. A member of our team will [reply/action] within [window]. If this is urgent or you need a person, reply ‘human’ or contact [approved channel].”

Keep templates short, truthful, editable, and localized. Do not make the bot pretend to be a human or imply that a person has reviewed a message when none has.

## Test matrix

Test at least: normal inquiry, missing information, duplicate event, out-of-hours inquiry, unsupported language, angry customer, sensitive request, opt-out, link failure, service outage, and human handoff. Record expected result, actual result, timestamp, and reviewer.
