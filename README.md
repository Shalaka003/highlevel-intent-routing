# HighLevel · Repair visit or replacement quote?

**Lead AI Solutions Analyst**

“My AC stopped working. What would a new one cost?” Booking the wrong team could waste a service visit.

[Open the demo](https://shalaka003.github.io/highlevel-intent-routing/) · [One-page brief](brief.pdf) · [Product context](https://help.gohighlevel.com/support/solutions/articles/155000006559-conversation-ai-multi-calendar-booking-setup-guide)

![Booking assistant](preview.png)

## Try each scenario

- **Repair** • Offer a service visit. Tuesday at 10 am is available. Ask the customer to confirm before booking.
- **Quote** • Offer an estimate. Wednesday at 2 pm is available. Send the original request to the estimator after confirmation.
- **Unsure** • Route to staff. Preserve the conversation and wait for a coordinator to accept the handoff.
- **A person** • Pause the bot. Pass the thread to staffed intake. Keep the request open until a person accepts.

## The Ask

Approve a two-week test on ambiguous requests at one agency. Agency Operations would lead validation. Build approval stays separate.

HighLevel supports multiple calendars and fallback routing. This tests whether one clarification helps when a lead mentions two services.

First tune the existing calendar descriptions. Randomize remaining ambiguous leads by contact. Allow another 14 days for attendance.

**Go / no-go** Keep the question only if correct attended visits per eligible lead rise and abandonment stays flat or falls. Stop immediately on an ignored human request.

**Outcome** Correctly routed visits attended per eligible lead

At Capturely, I built an AI tool that routed support requests and cut median resolution time by 30%.

Independent proposal by [Shalaka Deshpande](https://www.linkedin.com/in/shalaka3/). All examples and thresholds are illustrative. Open index.html locally. The [sandbox](sandbox.html) uses simulated inputs only.
