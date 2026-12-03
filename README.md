# AI Lead Follow-Up Software: What CloseBot's Three Plans Cost, Which One Your Lead Volume Needs, and What Happens When a Lead Replies (Full Comparison Table)

CloseBot prices on messages rather than seats. The Free plan includes 100 messages a month at $0 and charges $0.08 for each one past that cap. The Agency plan bills a flat $0.012 per message, which you re-bill to clients at whatever markup you set. Business bundles message costs into the plan fee and covers overage from a wallet. One cost sits outside all three plans: CloseBot V2 requires your own OpenAI or Anthropic API key, so token spend lands on your provider bill, not theirs.

What follows is the plan table, how the message meter actually counts, what stops a sequence, what the native integrations cover, and where three other tools fit better.

> **Quick pick.** Testing an agent, or handling fewer than 100 messages a month? Start on Free. It costs nothing, and the overage rate is published, so the first paid month holds no surprises. Billing clients for done-for-you agents? The Agency plan's $0.012 per message exists to be marked up. 👉 [Open CloseBot's free plan](https://app.closebot.com/a?fpr=li87)

## The three CloseBot plans side by side

All three run the same agent builder. What changes is who pays for messages and whether you can put your own logo on the thing.

| Plan | Best for | What it costs | Billing | Start |
| --- | --- | --- | --- | --- |
| **Free** | Testing an agent, one-person businesses, low volume | $0; 100 messages/month included, then $0.08 per message | n/a | [ Start on the free plan](https://app.closebot.com/a?fpr=li87) |
| **Business** | One business running its own agents | Plan fee with messages bundled; overage covered by a wallet you top up | Monthly or annual | [ Open the Business plan](https://app.closebot.com/a?fpr=li87) |
| **Agency** | Agencies building and reselling agents for clients | Plan fee plus $0.012 per message, re-billable at your markup | Monthly or annual | [ Open the Agency plan](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Budget for two lines, the plan fee and the message cost. CloseBot publishes the message rates openly; the plan fee shows on the subscription screen when you choose monthly or annual billing.

A few platform rules apply across all three plans:

- **Message counting.** One message equals one segment, unless you unlock the Agent Node, which bills token costs instead and can consume several segments per message.
- **AI provider costs.** Not included. You connect your own OpenAI or Anthropic keys.
- **Knowledge library storage.** Charged on the text size of what you upload, so roughly 1 MB of documents works out to about 1,000 pages.
- **Native integrations.** HubSpot and HighLevel.
- **Agency extras.** Subaccounts, white labeling, re-billing, and client wallets topped up through your Stripe account.

## What the message meter means for a real month

The 100-message cap on Free counts messages, not leads. One chat that runs through two qualifying questions, an objection and a booking takes several messages, so treat the cap as a test budget rather than a working volume.

Overage is where the plan maths gets simple. On Free, every message past 100 costs $0.08. Once that overage line grows larger than the Business plan fee, the upgrade pays for itself; you just need the fee, which appears on the subscription screen. On Agency, $0.012 a message is the wholesale rate: your client's wallet pays you, your wallet pays CloseBot, and the gap between them is yours to set.

👉 [Compare the three plans on CloseBot's plans page](https://closebot.com/plans?fpr=li87)

## Where the agent actually talks to leads

Inside the chat channels of your CRM, plus email, plus anything you expose as a custom tool.

HubSpot and HighLevel are the two native integrations, and CloseBot takes over chat conversations in either without a migration. Agent nodes can send email, update CRM fields, add tags in HighLevel or lists in HubSpot, and call your own endpoints. A lead that lands in HighLevel gets answered in HighLevel's chat. If your leads live in a system with no native integration, the route in is a custom tool or a webhook into one of those two CRMs.

That scoping matters if you arrived looking for a tool that fires off SMS, WhatsApp and voice calls on its own. CloseBot is built around conversational replies in the CRM you already run, not around a multi-channel outbound dialer.

## What stops the follow-up

A reply does, and the cadence resets.

Each job flow can hold up to four follow-up cadences, each with its own timing and its own extra instructions, and the agent can move a lead between them based on how that lead behaves. The moment a reply arrives, the rules reset, so someone who books on day two stops receiving the day-five and day-ten messages.

Outbound follow-ups obey the availability windows set on the source, which is how CloseBot avoids the 2 a.m. text and the Sunday morning nudge. Inbound replies run around the clock, since the lead who fills in a form at 11 p.m. gets answered at 11 p.m.

There is also a reply-delay setting per persona. Instant is the default; the alternatives are Realistic at 20 to 45 seconds, Slow at 45 to 90 seconds, Random between 5 and 120 seconds, or a fixed delay you choose. Teams use it when an immediate answer reads too obviously like a bot on a channel where humans take a minute.

## Qualifying and booking without a human

Agent nodes reason through the reply before sending it, then use tools: pull availability, book, cancel, reschedule, update the record.

The agent checks your connected calendar, offers times inside the conversation, and creates the event once the lead's availability and the calendar line up. Timezone comes from the CRM contact, falling back to the source timezone when the record has none. If nothing is open, or the calendar fails to respond, it tags the contact so a person can see the gap rather than leaving the lead in silence.

## What buyers report, and what they complain about

Reviews on G2 in late 2026 praise the flow builder for how granular it goes, the HighLevel integration for cutting build hours, the debugging panel for testing before deployment, and the ability to run one bot across multiple subaccounts. One reviewer with two to three years of comparison behind them calls the performance "probably the most reliable" of the platforms they had tested, while noting features they consider non-negotiable are still missing and crediting the API for filling those gaps.

The recurring caution is that CloseBot is not switch-on software. Reviewers describe setup as quick and tuning as ongoing. If you want a tool that produces good conversations without anyone adjusting instructions and cadences for the first few weeks, budget the time or don't start.

## How three other tools compare

None of the three below publishes a list price on the pages reviewed, so treat this as a capability comparison rather than a cost one.

| Tool | Strongest at | Verified detail worth knowing |
| --- | --- | --- |
| **SalesLama** | SMS, email and WhatsApp follow-up with booking attached | Stops on reply; active hours 8 AM–9 PM Mon–Sat on Toronto time with quiet hours; two-way calendar sync still listed as "coming soon"; 7-day trial, no card, nothing charged automatically when the trial ends |
| **Zanus AI** | Stage-based sequences after a lead, a demo, a quote or a booking | A reply stops the sequence and alerts the owner; deliverability report covering bounces, complaints and engagement; 7 days free per company rather than per seat, no card |
| **Smartlead** | Cold email at volume | Unlimited follow-up emails; a reply stops the sequence; native HubSpot, Salesforce, Close and Pipedrive integrations |

SalesLama is the closest match if your leads arrive by text and WhatsApp and you want the booking page to carry your logo. Its published time-window controls are more specific than most, and the free plan means you can test the workflow before paying. The missing two-way calendar sync is the one gap to weigh if your team edits availability in two places.

Zanus AI suits teams that already know which moment triggers a sequence and want the follow-up written and tuned with the AI rather than built node by node. Per-company pricing matters if you have several people working the same inbox.

Smartlead is a cold outbound tool. Its follow-up logic and deliverability controls are built for sending sequences to people who have never heard of you, and the CRM integrations exist so replies land in the right record.

## Who shouldn't buy CloseBot

- **Teams running cold email at volume.** Smartlead's unlimited follow-ups and sender-reputation controls fit that job more directly.
- **Anyone who needs quote, invoice and payment in one place.** SalesLama carries a deal from accepted quote to recorded payment; CloseBot stops at the booked appointment and the updated record.
- **Local service businesses that want a missed-call text-back and ready-made industry templates.** Ideazic publishes templates for dental, HVAC, roofing and similar trades, and escalates from SMS to email to voice when nobody answers. Its own page notes these capabilities depend on configuration and legal permission, which is true of every tool in this category.
- **Teams unwilling to manage an API key.** Without an OpenAI or Anthropic key connected, the agent has nothing to think with.

## FAQ

**Does the free plan need a credit card?**
CloseBot's documentation describes the Free plan as no fee and no commitment, with 100 messages a month included. A card only comes into play once you pass the cap at $0.08 a message or move to a paid plan.

**Can I connect Meta or Google lead forms directly?**
CloseBot's published native integrations are HubSpot and HighLevel. Ad-platform connectors aren't on that list, so the practical route is pushing form fills into one of those two CRMs and letting the agent pick up the conversation there. Anything outside that pair runs through a custom tool or your own endpoint.

**Will it keep messaging someone who already replied?**
No. The rules reset the moment a lead replies, and the agent can switch that lead to a different cadence based on what they said.

**Will it message people at 2 a.m.?**
Inbound replies run 24/7 by design. Outbound follow-ups respect the availability windows set on the source, which is where the quiet hours live.

**What do I need before the first agent goes live?**
An OpenAI or Anthropic API key, a connected calendar, and a CRM on HubSpot or HighLevel.

## Picking a plan

Match the plan to how you get paid. Testing whether an agent can hold a conversation in your CRM? Free at $0 with 100 messages is the cheapest way to find out, and the overage rate is published so you can forecast the bill. Running one business where the overage line has grown past the Business fee? Move up. Getting paid by clients for the agents themselves? Agency at $0.012 per message is built for that margin.

Two things to confirm before you enter a card: your monthly message volume against the included cap, and that your API key is ready, because the agent cannot reply without one. 👉 [Start on CloseBot's free plan](https://app.closebot.com/a?fpr=li87)
