# Booking handoff · HighLevel

**One question before the calendar opens.** A service business can separate a broken unit from a replacement inquiry while keeping the customer’s original message in the appointment.

[Open the interactive concept](https://shalaka003.github.io/highlevel-intent-routing/) · [One-page proposal](brief.pdf) · [Product reference](https://help.gohighlevel.com/support/solutions/articles/155000006559-conversation-ai-multi-calendar-booking-setup-guide)

![Interactive preview of Booking handoff](preview.png)

## Try both paths

Start in **Conversation AI · HVAC**. These examples use simulated records.

| Choose | Expected behavior |
| --- | --- |
| Preview repair slot | Service calendar · Tuesday 10 AM. A diagnostic visit needs customer confirmation. |
| Preview estimate | Sales calendar · Wednesday 2 PM. Send the quote request with the original context. |

Open **Explore the model** to inspect the underlying scenarios. You can change inputs and replay the decision without affecting a real account.

## Design rationale

HighLevel supports intent-based calendars and a fallback. Start by improving the calendar descriptions. If overlapping requests still reach the wrong team, test one question before the booking action. Use a staffed intake queue when the answer stays unclear.

## Pilot and rollback

**Primary measure** · Appointments reassigned within 24 hours

Verify bot order and human handoff in a test account first. Randomize ambiguous leads by contact for two weeks. Measure attended, correctly routed visits per eligible lead after 14 more days. Audit staff load, abandonment and wrong visits. Any ignored human request stops the pilot. Restore staffed intake.

## Run locally

Download the repository and open `index.html` in a browser. The preview and `sandbox.html` work without dependencies, accounts, API keys or a build step. Open the proposal from the preview to inspect the experiment design. Reload to reset local state.

## Scope

Independent product exploration by [Shalaka Deshpande](https://github.com/Shalaka003). The examples illustrate a hypothesis. They do not report company performance or imply an affiliation with HighLevel. No production connections, transactions or live writes.
