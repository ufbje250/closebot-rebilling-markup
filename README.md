# AI Agent Rebilling Platform: What CloseBot Charges, How Much Markup You Can Add, and When Building Your Own Billing Wins (Full Plan Table)

CloseBot's Agency plan is the one to look at if you resell AI agents to clients: it bills you **$0.012 per message**, lets you set your own markup with no published cap, and charges you nothing for user seats or knowledge-library storage, both of which you can bill clients for. If you're a product team that needs to meter your own agent and charge your own end users, CloseBot is the wrong shape and you should be reading the Valmi, Revinci and Rebillia section instead.

Those are two genuinely different purchases that share one search phrase, so the rest of this piece splits them and then goes deep on the money: what each CloseBot plan includes, how the markup math works out per client, what your real cost per conversation is once AI provider tokens are counted, and which parts of a rebilling pipeline break quietly if you build it yourself.

> **Quick pick**
> - **Agency, BPO or consultant white-labeling agents:** CloseBot Agency, $0.012/message wholesale, re-billable at your markup, white-label client portal, 7-day trial. 👉 [See CloseBot's current plan lineup and message pricing](https://closebot.com/plans?fpr=li87)
> - **One small business bot, low volume:** CloseBot Free, $0 for the first 100 messages each month, $0.08 per message after that.
> - **Product team billing your own users:** not CloseBot. Valmi's free tier covers 100K API requests a month; Revinci and Rebillia sell the metering layer without a white-label resale story.

## Two kinds of rebilling, and only one of them is CloseBot

An agency model means you buy capacity at wholesale, wrap it in your own brand, and charge clients retail. CloseBot, Myna and most "white-label AI agent" platforms live here. Your margin is the spread between the wholesale rate and whatever your client agrees to pay.

The other model is a SaaS charging its own customers for what they consume. You built an agent, you pay OpenAI or Anthropic per token, and you need to meter that usage, price it, invoice it and keep the margin positive. Valmi, Revinci, Rebillia and LangWatch's open-source demo all target this second problem. There's no reseller in the middle.

The distinction matters because the features don't transfer. CloseBot's rebilling gives you a client portal with your logo and a Stripe connection that pays you directly. It won't help you price an outcome-based contract or attribute token spend across 40 enterprise tenants.

Market pressure explains why the first model is growing. Gartner's survey from February 2026 found 91% of customer service leaders under pressure to implement AI in 2026, Deloitte found 42% of companies adopting agents still running early or limited deployments, and Sinch reported 74% have rolled back or shut down a live customer-communications agent. Businesses want the outcome; they mostly don't want to operate the thing. That gap is what an agency sells into.

## CloseBot's plans in full

CloseBot runs three plan types: Free, Business and Agency. The split is not about feature gating so much as about who owns the client relationship.

| Plan | Who it fits | Messages and pricing | Key limits | Get started |
| --- | --- | --- | --- | --- |
| **Free** | One small business, low volume, no reselling | $0/month, 100 messages included, **$0.08 per message** beyond that | No rebilling, no white-label portal | [Check the Free plan limits](https://closebot.com/plans?fpr=li87) |
| **Business** | A company running agents for its own lead qualification and booking | Paid monthly, **500 messages included** at the base tier, raise the ceiling to buy at better bulk rates, overage billed at **2x** and drawn from your wallet | No rebilling and no white-label client view | [Compare Business tier ceilings](https://closebot.com/plans?fpr=li87) |
| **Agency** | Agencies building done-for-you agents and reselling them | **$0.012 per message** wholesale, re-billable at any markup you set; 7-day trial | Rebilling, white-label client portal, unlimited team seats, unlimited training uploads, up to 100k AI replies | [Start the Agency plan on monthly billing](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Three things about that table that the plan cards don't spell out.

**The Business monthly fee isn't a single number.** You pay more each month to raise the message ceiling, and the higher ceiling is what unlocks bulk pricing. If you're forecasting, treat the ceiling as the real product decision, not the base subscription.

**The Agency plan's economics run on messages, not a per-client platform fee.** CloseBot's plans page doesn't list a separate monthly charge per client workspace. You pay $0.012 per message response out of your own wallet, your client tops up their wallet and that money lands in your Stripe account, and the gap between the two is your profit.

**Upgrading from Business to Agency is a plan change, not a migration.** CloseBot's own material notes that the Business plan simply doesn't expose rebilling or white-labeling, so agencies that start on Business hit a wall the moment they want to bill a client through the platform.

## What CloseBot charges you for, and what it doesn't

This is where the margin actually comes from, and it's the part most comparisons skip.

| Cost line | What CloseBot charges the agency | Can you re-bill it? |
| --- | --- | --- |
| Message responses | $0.012 per message, deducted from your wallet | Yes, at any markup |
| User seats | Nothing | Yes, billed to clients hourly so mid-month additions and removals prorate |
| Knowledge library storage | Nothing | Yes, and clients with a seat can upload their own documents |
| AI provider tokens (OpenAI, Anthropic) | Nothing, because CloseBot V2 requires **your own API keys** and doesn't cover provider costs | Your call, but it's a real cost you carry |

The seats and storage lines are pure margin. CloseBot charges you zero and lets you charge whatever you like, so a client with eight seats and a fat knowledge base can be profitable before a single message is sent.

The token line is the one that bites. Because V2 runs on your own provider keys, your true cost per conversation is $0.012 plus whatever the model burned. CloseBot's own documentation warns that **one message equals one segment** unless you're using the Agent Node with tools and unlimited instruction size enabled, in which case you're billed on token costs and a single message can consume several segments. Budget from your actual conversation lengths, not from the headline per-message rate.

There's also a billing setup detail worth knowing before you promise a client a portal. Rebilling lives under Account Settings → Agency → Rebilling, where you connect your Stripe account and flip the toggle. You can attach an existing Stripe customer or create a new one, and for clients you don't want to give a seat to, there's a generated payment-method link they can use to add a card. Per-client markup rates are adjustable per source, so a high-touch client and a self-serve client don't have to share a price.

## The markup math, worked out per client

Margin is not the same as markup multiple, and mixing the two is how agencies underprice themselves.

If your wholesale cost is $0.012 per message and you charge the client $0.03, your margin is 1 − (0.012 ÷ 0.03) = **60%**. Charge $0.024 and it's 50%. Charge $0.036 and it's 66.7%. A 3x markup is a 66.7% margin; a 2x markup is 50%.

Run it at volume. One client sending 1,000 messages a month at $0.03 brings in $30 against $12 of wholesale cost, so $18 of gross profit. Ten such clients is $180 a month from messages alone, before seat and storage markup, before any setup or management fee you charge for building the agent.

Now compare the ceiling elsewhere in the market. Myna's rebilling lets you set a flat monthly price plus a markup on AI, SMS, phone and email usage of **up to 100%**, which caps your retail price at 2x cost and therefore caps message margin at 50%. CloseBot's documentation states you can set whatever markup you want on the per-message rate. If you're pricing a done-for-you offer at 3x or 4x, that difference decides which platform you can build the business on.

For a sense of what healthy agent margins look like on the usage-billing side, Revinci publishes a worked example: 14,208 tokens on gpt-4o, cost recorded at $0.06342, amount billed at $0.21312, margin 70.3%. That's a 3.36x multiple. Agencies reselling message-based agents are chasing the same ratio from the other direction.

## Before you trust any rebilling dashboard, check these four things

Whether you buy or build, the invoice is only as good as the event pipeline behind it. LangWatch's open-source agent-billing demo is the clearest public reference for what "correct" looks like, and it exposes the failure modes that don't show up in a feature list.

**Signature verification on raw bytes.** The demo's receiver validates an HMAC signature over the raw request body before parsing. Parse first and you'll validate a re-serialized payload that no longer matches.

**Deduplication by envelope id.** Webhook delivery retries. Without idempotency keyed on the envelope id, a network hiccup becomes a double charge on a client's wallet.

**Replacement of settled events by completed ones.** A settled event gets superseded by the completed event that follows it. If your ledger only appends, you'll bill on provisional numbers.

**Reconciliation against summaries.** The demo compares a checksum against spend summaries and, when they diverge, runs a cursor diff against the raw spend events. That's the difference between "the dashboard looks fine" and "the books are right."

Three smaller details are worth copying. Budget breaches need two distinct messages, one for the workspace budget and one for the individual user's allowance, because the person reading the error needs to know who tops up; LangWatch selects between them using a budget scope field on the 402 response. Closing a billing period must reset only the manual-window caps, never the rolling monthly allowances, and recorded spend must never change. And if you pass user identifiers into a metering gateway, send a stable pseudonymous id rather than an email, since gateways store the value as sent and may retain spend events for 13 months.

CloseBot handles the equivalent plumbing for you on the message side, which is most of why agencies pay the per-message rate instead of building it.

## Build or buy: where the line actually sits

Building metering and rebilling yourself is a real option, and the LangWatch demo shows the honest cost. You need a LangWatch instance on an **Enterprise plan** to use the webhook endpoints, an organization API key with gateway and webhook permissions, a receiver in TypeScript or Python (both are provided, plus a billing ledger, a reconciliation script and a provisioning module), and a separate process for the standalone receiver if you want two independent ledgers. The demo also provisions three budgets per tenant on signup: a $5.00 hard cap that blocks, a $2.50 soft cap that warns, and a $1.00 per-seat monthly allowance that blocks.

That's a weekend for a competent engineer and a quarter of maintenance for a team. It makes sense when billing logic is your product, when you need outcome-based pricing that no vendor supports, or when you're processing enough volume that a per-message or platform fee exceeds an engineer's time.

Buying makes sense below that line, and it's not only about effort. CloseBot's agency stack includes telephony, channel compliance, number warm-up and per-client daily limits and throttles, none of which appear in a metering demo. If your clients are in the US and you're sending SMS on their behalf, that compliance layer is the expensive part, not the ledger.

## How the alternatives compare

All figures below are what the vendors' pages showed when checked, and none of these are substitutes for CloseBot's agency model unless stated.

| Platform | Model | Published pricing | Notes |
| --- | --- | --- | --- |
| **Myna** | White-label agency resale | Agency plan **$199/month**, annual billing at 10 months' price for 12 | Unlimited client workspaces, custom app and API domains, Stripe payouts to 195+ countries with 100+ payment methods, markup capped at **100%** on AI, SMS, phone and email; usage billed to you at cost via credits |
| **Valmi** | Outcome, activity or hybrid billing for your own agents | **Free $0** (pricing and profitability tools, first-year cost monitoring, up to 100K monthly API requests); Pro and Enterprise both **Custom** | 99.5% uptime commitment; 99.9%, SOC 2 and HIPAA only on Enterprise; Python SDK available, Node.js and Go listed as coming soon |
| **Revinci** | Metering, rating, cost and margin for AI companies | Not publicly priced | 100K events/sec ingest, p99 rating under 40ms, 20+ pricing models, real-time COGS and margin guardrails, SDKs for TS/Py/Go/Java |
| **Rebillia** | Subscription and usage billing with an agent-native interface | Not publicly priced | OAuth 2.0 REST API, MCP server installable with a single npx command across 500+ AI clients, HMAC-SHA256 webhooks, 1,000 requests/min on Pro, hybrid recurring plus metered plus one-time charges |

A few other names come up in this category, including Paid.ai, Chargebee's agentic billing work and SuperBill's dunning agent. They're worth a look if your problem is collections or enterprise commits rather than white-label resale, but none of them offer the agency portal that CloseBot and Myna are built around.

The short version of the comparison: Myna is the closest direct competitor and the only one with a public agency price, but its 100% markup cap limits your ceiling. Valmi and Revinci solve the metering problem well and don't solve the resale problem at all. Rebillia sits between the two, strong on API and agent-driven billing operations, with no public price to plan against.

## Which one to pick

Match the platform to the shape of your business, not to the feature list.

**You're an agency selling done-for-you agents, and you want the widest markup room:** CloseBot Agency. At $0.012 per message with no published markup cap, plus free seats and storage you can resell, the margin structure is more flexible than Myna's capped 100%. 👉 [Open the Agency plan signup and check the 7-day trial](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87)

**You want a fixed monthly platform cost and unlimited client workspaces:** Myna at $199/month, or 10 months' price for 12 on annual billing, is easier to forecast than per-message wholesale, provided a 50% margin ceiling works for your pricing.

**You built an agent and need to bill your own customers:** Valmi if you want to start at $0 and experiment with outcome pricing, Revinci if you need high-throughput rating with margin guardrails on every transaction, Rebillia if you want your own AI agents driving pricing experiments and retention actions through an API.

**You're technical, the volume is high, and billing logic is part of your product:** the LangWatch demo plus your own receiver is a legitimate path, as long as you go in knowing it needs an Enterprise plan and ongoing reconciliation work.

Two things to confirm before you enter a card anywhere. First, ask whether the platform bills you at cost or at a rate you can mark up, because that single answer determines whether you have a business or a reselling hobby. Second, check what happens to your economics when AI provider tokens are added, since CloseBot V2 requires your own API keys and the $0.012 message rate doesn't include them. 👉 [Compare the Free, Business and Agency tiers side by side](https://closebot.com/plans?fpr=li87)
