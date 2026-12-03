# CloseBot walkthrough: build a booking agent with one node and three tools — is the free plan enough, and why don't the old node tutorials match the builder?

A working CloseBot build is one Agent node, three tools switched on, and a handful of titled prompt sections. CloseBot's own build guide puts a concierge-style agent live on a site and over SMS in under an hour, and that estimate is realistic once you know which screen you're on.

The complication is version drift. Most CloseBot walkthroughs still circulating were recorded on the node-based builder, where you dragged Start, Statement, Objective, Branch, Switch, Conversation and GHL Booking nodes onto a canvas. CloseBot's documentation now states that the Agent node is the only node you should ever need, with prompt sections, tools and exits absorbing the jobs those single-purpose nodes used to do. If you're following a 2025 video and can't find the Objective node, nothing is broken.

> **Quick pick:** test one scenario on the Free plan (100 messages a month included, one agent, five actions per job flow) and move to Business when a second conversation path or higher volume shows up.
> 👉 [Create a CloseBot account and check the current tier limits](https://app.closebot.com/a?fpr=li87)

## CloseBot plans at a glance

CloseBot sells three tiers and meters all of them by message. The message rules below come from CloseBot's own plan documentation; the subscription prices don't, because CloseBot's plans page, its help docs and older promo posts have quoted different entry numbers, and the figure at checkout is the only one worth trusting.

| Plan | Built for | Included messages | What actually limits you | Price and signup |
| --- | --- | --- | --- | --- |
| **Free** | Testing one scenario, one-person businesses | 100/month included, then $0.08 per message | One agent; five actions per job flow; two of five AI providers; one seat; 1MB knowledge storage; no live chat support | Set at checkout  [Start free](https://app.closebot.com/a?fpr=li87) |
| **Business** | Businesses running their own inbound leads | 500-message ceiling you can raise monthly; overage billed at a 2x rate from your wallet | Message ceiling and overage rate are the main cost levers | Set at checkout  [Compare Business](https://app.closebot.com/a?fpr=li87) |
| **Agency** | Agencies building and reselling agents for clients | $0.006 per message wholesale; you set the client markup | Client wallets run through your Stripe account; margin comes from your markup | Set at checkout  [See Agency terms](https://app.closebot.com/a?fpr=li87) |

Knowledge library storage is billed on the text size of what you upload, and 1MB is roughly 1,000 pages of text, so storage is rarely the line item that hurts.

Two things the table can't tell you. Every CloseBot account can connect unlimited sources, and one agent can run across unlimited HighLevel sub-accounts even on the free plan. And the API key question is genuinely unresolved in CloseBot's own material: the build guide says Free and Business plans don't require you to paste a provider key while agency accounts do, but the help docs and a plans-page FAQ have said the opposite about bring-your-own-key. If your pricing model depends on passing token costs to a client, confirm that with support first.

## What to have ready before step one

A GoHighLevel sub-account with an SMS-enabled number, a CloseBot account, website edit access for the chat widget, and a QR code generator. That's it for a first build. A provider API key from OpenAI, Anthropic, DeepSeek, Grok or Gemini only enters the picture on agency accounts, per the build guide referenced above.

## The walkthrough, in the order the current builder expects

### 1. Connect the source

Sources → **+ Add Source** → GoHighLevel → approve the OAuth prompt → pick the sub-account you want the agent to operate on. Then open Source Filters and set the channel plus tag or list rules that decide whether the agent is **ON** or **OFF** for contacts on that source. Skipping this is how people end up with an agent that replies to every dormant lead in a five-year-old database.

### 2. Create the agent

Agents tab → the **+** button → new AI workflow. You can attach the source here or later. Four starting points are offered: from scratch, a template from the library, an AI prompt, or the template marketplace. Build the first one from scratch. Templates are faster and teach you nothing about why the thing books the wrong calendar.

### 3. Write prompt sections, not a paragraph

The minimum viable configuration CloseBot documents is one prompt instruction and three tools. The instruction reads:

> Find out what they need, then offer times and book one. We need their first name, email and phone before booking.

The agent chooses how to ask for the name, email and phone, so the thread reads like a conversation instead of a form. It can't skip them either, because the prompt makes those details a precondition for booking, and Update Contact writes each answer to the contact record as it arrives.

Multi-path businesses don't need multiple bots for this. Use titled sections: one for intake (name, email, phone, reason for joining), one per goal with its follow-up question, one that maps each reason to a calendar. A gym looks like this:

| Reason for joining | What the agent asks | Where they book |
| --- | --- | --- |
| Weight loss | How much they want to lose | Muscle and Weight Loss calendar |
| Muscle gain | How much they want to gain | Muscle and Weight Loss calendar |
| Cardio | Nothing more, but a deposit is required | Miscellaneous calendar, after payment |
| Anything else | Nothing more | Miscellaneous calendar |

Titled sections are what keep a long prompt reliable. The agent reads labelled instructions the way a new hire reads a playbook, instead of parsing one run-on block of conditions where the booking rule can get lost.

### 4. Switch on the tools

Three to start: **Update Contact**, **Check Appointment Availability**, **Book Appointments**. Two more once you need them: **Update Tag / List** and **Get Property Details**. Tools are the agent's permissions. An agent without a booking tool cannot book, whatever the prompt says, which is why permissions do more work than wording in complex builds.

### 5. Fill the knowledge library

Web Crawl with breadth 10 links and depth 2 levels covers most sites. Notes hold the things that change weekly: the Wi-Fi password, the printer code, the door code for a day pass. Notes are editable in place, so you fix them instead of deleting and re-uploading. Connect each item to the relevant HighLevel source.

Don't crawl the whole site. CloseBot's docs call web crawl the easiest way to flood an agent, and more material doesn't automatically produce better answers. Ten pages your visitors actually ask about beats four hundred they don't.

### 6. Publish and test

Publish and Test, then keep testing until the awkward replies stop surprising you. If publishing throws an error, the usual cause is a persona that was never attached to the flow. Open settings, select the persona, save and close, publish again.

### 7. Put it in front of people

CloseBot runs on your CRM's channels, so the web chat window comes from HighLevel: Sites → **+ Chat Widget** → build it → Get Code → paste the snippet into your site editor.

For SMS, build a QR code in HighLevel (Sites → **+ QR Codes**) that opens the phone's messaging app with a message pre-filled, something like "I'm an existing member and need help." When it arrives, the agent already knows which branch it's on.

### 8. Clean up the contacts it creates

A chat widget generates visitors who never leave a phone number or email. Build a HighLevel automation that deletes contacts older than 24 hours with neither field attached. It keeps the list usable and keeps your message spend pointed at people who can actually be contacted.

## One agent or several?

Start with one. Split only when an action must never happen early, or when two kinds of lead need conversations that share almost nothing.

The gym deposit is the clean case. Booking before payment should never happen, so the cardio path doesn't get booking permission. The main agent explains the deposit and stops there. When your HighLevel payment workflow tags the contact as paid, an exit with a tag rule fires before the AI runs and hands that contact to a booking agent that can only book the Miscellaneous calendar.

Real estate is the other shape. An intake agent collects name, email and phone, works out buyer, seller or both, and holds four exits. Anything unclear goes to a Stop Responding node, which doubles as spam protection. The buyer agent asks for budget, applies the buyer tag and books the realtor calendar. The seller agent applies the seller tag, pulls the address, gets a valuation through Get Property Details, then asks about timeline; anyone selling within two months exits to a wholesale booking agent. The permissions matter more than the diagram: the seller agent can look up a valuation but can't book, and the booking agent can book but only its own calendar.

CloseBot's own rule of thumb for the middle ground is blunt. Don't add an agent just to hold more instructions, because that's what prompt sections are for.

## If you learned CloseBot from a 2025 tutorial

The vocabulary still floating around maps onto the current builder like this:

| What the old tutorial calls it | What to do now |
| --- | --- |
| Start node | Implicit. The agent node fires on the inbound message. |
| Statement node, fixed text | Put the exact wording in a prompt section; wrap codes and keywords in quotes so they survive verbatim |
| Statement node, AI-generated | A prompt section |
| Objective node | A prompt section plus the Update Contact tool |
| Branch or Switch node | Prompt sections, or an exit with a tag rule when routing must be deterministic |
| Conversation node | The agent itself; open conversation is the default behaviour |
| GHL Booking node | The Book Appointments tool with a calendar attached |
| Delay node | Follow-up sequences, or a tag-rule exit |
| Persona | Unchanged, still attached to the flow |

Two habits from the node era are worth keeping. Quote anything that must be reproduced exactly, like a coupon code, because quotation marks are a strong signal for verbatim output. And decide up front whether you want conversational booking (the whole exchange happens in the thread) or link-based booking (you send a calendar link). Conversational is easier for the contact; a link is easier for rescheduling, because people already know how to click one.

## Where first builds break

- **Persona never attached.** Publishing fails until you pick one in the flow's settings.
- **Repeats questions the CRM already answers.** Turn on Allow Skip for any field that may already be populated, or returning contacts get asked for their email a fourth time.
- **Old automations still live.** If you're migrating from V1, draft the old workflows before testing the new agent, or both will reply.
- **Every entry point lands in one flow.** With several QR codes, keywords or offers, build a small router workflow that reads the inbound message, applies a tag, and routes to the matching agent.
- **Five actions on a free build.** The free tier caps a job flow at five actions, which fits the three-tool setup above and not much else.
- **Typo frequency left at a default.** The persona editor includes a slider for AI typos. The author of one public demo recommends 0% for medical or professional services and warns against pushing it to 100% for anything. Treat that as one practitioner's advice, not a platform rule.

## Questions that come up mid-build

**Does CloseBot work with HubSpot?** Yes. HubSpot is a supported source alongside HighLevel and LeadConnector, and the agent model is the same.

**Can it book straight into a GoHighLevel calendar?** Yes, through the Book Appointments tool. Older tutorials paste a calendar ID into a booking node; the current builder attaches the calendar to the tool instead.

**Do I need my own OpenAI or Anthropic key?** On Free and Business, per CloseBot's build guide, no. On agency accounts, yes. The docs and the plans page have contradicted each other on this, so confirm before you build a client price around it.

**How long does a first build take?** CloseBot describes a concierge build going live in under an hour, and the minimum configuration above is genuinely that short. Multi-path builds take longer, mostly because writing clean prompt sections takes thought.

**Does this replace GoHighLevel automations?** No. It sits in front of them. HighLevel's automations handle form logic and static triggers well but stall when a reply doesn't match a branch; the agent keeps the conversation going when someone answers "not sure yet."

## Picking a starting tier

One scenario, one agent, testing whether people reply at all: Free plan, 100 messages, accept the five-action cap.

Live inbound leads on your own calendar, or a second conversation path: Business, and raise the message ceiling rather than paying overage at the doubled rate.

Building agents for clients and rebilling usage: Agency, where the $0.006 per message wholesale cost and your markup decide whether the offer works.

Before you pay, confirm two numbers: the subscription total at checkout, since CloseBot's published entry price hasn't been consistent, and the message ceiling you're actually buying, because that's the cost that scales with success.

👉 [Start with the Free plan, or compare Business and Agency at checkout](https://app.closebot.com/a?fpr=li87)
