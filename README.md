# HubSpot AI appointment setter: which CloseBot plan you need, what it writes into your CRM, and why the booking route decides whether your no-show reports work

Two things decide whether a HubSpot AI appointment setter earns its monthly fee: whether it writes a real meeting record with an outcome value attached, and whether it books through your HubSpot scheduling page or its own calendar. Get either wrong and you end up with meetings that never appear on the rep's day and a show rate you can't calculate.

CloseBot is one of the HubSpot marketplace apps selling this job. It advertises a connection to your portal in 30 seconds or less, and the free account requires no credit card.

> Start on Free with a single channel, live chat is the easiest to watch, and confirm that a test booking lands as a meeting with `hs_meeting_outcome` set to SCHEDULED. Business is the plan for one company once you clear the 100-reply free ceiling. Agencies building for clients want Agency for the multi-portal view and the rebilling layer. CloseBot's marketplace listing publishes no prices and its own pages disagree on the Business figure, so confirm the number at checkout.
>
> 👉 [Open a free CloseBot account and connect one channel](https://app.closebot.com/a?fpr=li87)

## CloseBot's three plans, side by side

What separates the plans is reply volume, how many agents you can build, and whether you get the white-label and rebilling layer agencies need.

| Plan | Best for | What you get | Price | Get started |
| --- | --- | --- | --- | --- |
| **Free** | One-person shops, and anyone testing whether the agent qualifies properly | 100 AI replies per month, then $0.08 per reply; 1 MB knowledge storage; some advanced job-flow actions unavailable | $0 | [Create a free account](https://app.closebot.com/a?fpr=li87) |
| **Business** | A single company running its own agents | 500 messages included per month with the ceiling raised for a fee; 1, 3, 10 or unlimited agents depending on tier; 7-day trial | CloseBot's pages quote $64/mo, $97/mo and $81/mo annual. Confirm at checkout. | [Start the Business trial](https://app.closebot.com/settings?tab=subscription&plan=business&toggle=monthly&fpr=li87) |
| **Agency** | Agencies building and reselling agents for clients | Unlimited agents, white-label client portal, rebilling at your own markup, per-message cost drawn from a client wallet; 7-day trial | $397/mo on the same page that lists $64 Business | [Start the Agency trial](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Three different Business figures appear in CloseBot's own material: $64/month on a Black Friday page dated November 2025, $97/month quoted from a September 2026 post, and $81/month for annual billing on the plans page as reported in a November 2026 review. The HubSpot marketplace listing carries no numbers at all and tells buyers to contact the partner for current pricing. Budget roughly $80–100 a month for Business and read the checkout screen before you type card details.

Two costs sit outside the plan fee. CloseBot V2 runs on your own Anthropic or OpenAI API keys, and the subscription does not cover token spend, so your AI provider bill lands on top. There are also no refunds; the 7-day trial on Business and Agency is the entire risk-free window. Run real traffic through it rather than a demo bot you built for the occasion.

👉 [Check the current Business and Agency prices](https://closebot.com/plans?fpr=li87)

## What CloseBot actually changes inside your HubSpot portal

It reads and writes five object types: Contacts, Conversations, Contact Lists, Meetings and Owners. Contact data stays in HubSpot rather than in CloseBot's own store; the app receives updates through HubSpot app webhooks and writes back through the HubSpot API.

The three actions it performs:

1. Qualifies leads across your connected HubSpot channels, including live chat, SMS and Facebook Messenger.
2. Books meetings onto your HubSpot calendars, and can reschedule or cancel them, with each action showing in the contact's activity feed.
3. Updates contact properties and list membership while the conversation is still running.

You control who it talks to with the lists and channels you already have. Two examples CloseBot gives: only chat with contacts who are not on a specific list, such as newsletter subscribers, and only run on a specific channel such as live chat.

The drag-and-drop builder handles routing. You can add leads to different HubSpot lists depending on whether they came from a referral or paid ads, and send them to different calendars based on intent or source. Before going live, the Testing Portal shows how the AI will respond and which properties, lists and calendars it will update.

Smaller pieces that matter in practice: follow-up messages, knowledge base uploads, and Smarter FAQ, where the agent flags a question it can't answer, you supply the answer once, and it can return to that lead with it. Persona A/B testing lets you compare two agent styles against the same traffic. For partners, one CloseBot account can manage agents across multiple HubSpot instances.

👉 [Start the 7-day Business trial](https://app.closebot.com/settings?tab=subscription&plan=business&toggle=monthly&fpr=li87)

## The booking route decision that most comparisons skip

There are two ways for a setter to put a meeting on a calendar, and they produce very different results. This is where you should spend your evaluation time.

**Route A: booking through a HubSpot scheduling page.** The setter reads availability and books through HubSpot's Scheduler API. HubSpot checks the rep's connected Google, Office 365 or Exchange calendar to prevent double-booking, then creates the event on both the organiser's and the attendee's calendars. A connected calendar is mandatory; without one, the meeting link shows no available times at all.

**Route B: booking in the setter's own calendar, then logging it.** The setter creates a meeting record through the Meetings API, and HubSpot treats that as logging a record. Do not assume an invitation goes out. Somebody has to send the calendar invite, and you need to know who.

The practical consequence: Route A with a rep who never connected their calendar produces an empty booking page, while Route B with no invite step produces a lead who was told they're booked and never received anything. Both look fine in a demo.

Meetings also carry an outcome field with five values: SCHEDULED, COMPLETED, RESCHEDULED, NO_SHOW and CANCELED. If the setter writes the booking and never updates that field, your show-rate and no-show reporting in HubSpot has nothing to read.

## Where this breaks after go-live

Four failures show up repeatedly once the agent is handling real inbound traffic:

- **Phone-only leads create duplicates.** Email is HubSpot's deduplication key. Leads captured with a phone number alone need a phone match before creation, or you get a second contact record for the same person.
- **Owner IDs drift.** When a rep leaves, meetings assigned to their `hubspot_owner_id` point at nobody and nobody gets reminded.
- **Stage IDs change.** Someone rebuilds a pipeline, the internal stage IDs shift, and deal creation starts failing silently.
- **Outcomes stop updating.** The first booking writes SCHEDULED and nothing ever updates it, so no-shows look like completed meetings in every report.

Two field-level traps are worth knowing before you configure anything. Deal stage and pipeline must be written as internal IDs, not the labels you see in the UI. Lifecycle stage only moves forward by default through HubSpot's own tools; a setter trying to move a contact back a stage won't take effect unless the value is cleared first. If you use the leads object, available in Sales Hub Professional and Enterprise, map status to the lead label and disqualification reason rather than the contact's lead status.

Six checks for the first week:

1. Does the agent pick up inside your target response time?
2. Does each test lead exist as exactly one contact, searched by both email and phone?
3. Does every call and message land on the timeline with a summary?
4. Does the meeting have the right owner, timezone and `hs_meeting_outcome` = SCHEDULED?
5. When you mark a no-show in the setter, does HubSpot show NO_SHOW?
6. Is the deal in the correct pipeline and stage, and did the workflow you expected actually fire?

## What it takes to connect, and where you'll hit limits

HubSpot offers four credential paths, and they are not interchangeable. A service key is created by a super admin under Settings → Integrations → Service Keys; it can't receive webhooks, so it suits a setter that only reads and writes records while leads arrive by another route. A static-auth app is built by your developer through the HubSpot CLI, distributed privately, and supports webhooks. A vendor-built OAuth app installs privately on up to 10 accounts, or goes to the marketplace. Legacy private apps still work but HubSpot says they lack the latest features.

Minimum scopes for this job are `crm.objects.contacts.read` and `crm.objects.contacts.write`, plus `crm.objects.deals.write` if the setter creates deals.

On triggering: the workflow "Send a webhook" action requires Data Hub Professional or Enterprise. Failed deliveries retry for up to three days, and 4XX responses are not retried except 429. Without that subscription you're on app webhooks or polling, and a five-minute polling interval adds up to five minutes to every response.

Rate limits for legacy private apps run at 100 requests per 10 seconds on Free and Starter, 190 on Professional and Enterprise. A booked lead costs roughly 10 requests once you count the contact upsert, calls, messages, meeting and deal, which puts the ceiling far above normal inbound volume.

## How CloseBot sits next to the alternatives

Three other routes come up in the same buying conversation. Pricing below is what each vendor publishes.

| Option | What you're buying | Published pricing | Fits when |
| --- | --- | --- | --- |
| **CloseBot** | Agent that qualifies and books across HubSpot channels, with list and channel scoping | Free tier, then paid plans (see table above) | You want the setter inside HubSpot's own conversation channels and calendars |
| **ReplySetter** | Replies in the HubSpot conversations inbox as a HubSpot user you choose, across live chat, Messenger and email, typically within a minute | From $97/month, per the vendor | You want replies to appear under a named rep inside the inbox thread |
| **AfterLead** | Managed, voice-first follow-up across voice, SMS and email for 30 days, with white-glove install | Vendor positions it for teams spending $3,000+/month on lead gen or handling 100+ inbound leads monthly | You want someone else to install, tune and run it, and you have the volume to justify it |
| **HubSpot Meeting Scheduler** | Native scheduling with round-robin, group scheduling, calendar sync and AI prep and follow-up drafts | Free tier; Sales Hub Professional at $90/seat/month billed annually, per HubSpot's own comparison | You mainly need routing and scheduling rather than conversational qualification |

One limit applies across the ecosystem: HubSpot doesn't let apps send WhatsApp messages. WhatsApp conversations can be read, but your team replies inside HubSpot. If WhatsApp is a primary inbound channel, no third-party setter on this list closes that gap for you.

HubSpot's own AI does a different job. Its prospecting agent watches accounts for buying signals, finds leads and drafts outreach, and its service tools answer support questions. That's portal-side assistance, not a setter picking up a live conversation and putting a meeting on a rep's calendar.

## FAQ

**Will an AI-booked meeting appear on the rep's HubSpot calendar?**
Only if the setter books through a HubSpot scheduling page and that rep has connected Google, Office 365 or Exchange. Booking in the setter's own calendar and logging the record puts the meeting in HubSpot without guaranteeing an invite went out.

**Can I trigger the setter from a HubSpot workflow?**
Only along a path that supports webhooks. The "Send a webhook" workflow action needs Data Hub Professional or Enterprise; without it you're relying on app webhooks or polling.

**Is the Free plan enough to judge it?**
100 replies a month is enough for one channel at low volume and enough to see whether qualification and booking work. It caps out fast on real inbound, and some advanced job-flow actions aren't available on Free.

**Do I need my own AI API keys?**
Yes. CloseBot V2 requires your own Anthropic or OpenAI keys, and token costs are separate from the subscription.

## Which plan to pick

Match the plan to the shape of your pipeline rather than to the feature list:

- Testing one channel, or a one-person business → **Free**, with a test booking verified end to end.
- One company, multiple HubSpot channels, more than 100 replies a month → **Business**, using the 7-day trial on live traffic.
- An agency running agents across several client portals with rebilling → **Agency**, which is the only tier with the multi-account and white-label layer.

Two things to settle before you pay. Confirm the current Business or Agency figure on the checkout screen, because CloseBot's published numbers don't agree with each other. And go in knowing there are no refunds, which makes the 7-day trial the only no-risk period you get.

👉 [Compare the Business and Agency plans side by side](https://closebot.com/plans?fpr=li87)
