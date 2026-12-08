# n8n-nodes-ballast

Official [n8n](https://n8n.io) community node for [Ballast](https://ballast.to).

Connect cold email sequences, lead lists, mailbox warmup health, and real-time Unibox reply events directly to your automated workflows.

---

## Installation

Ballast is a **verified community node**: n8n reviewed it, and it works on n8n Cloud as well as self-hosted n8n.

### n8n Cloud
1. Open a workflow and click **+** (or press Tab) to open the nodes panel.
2. Search for **Ballast** and add it to the canvas.

If it doesn't show up, an instance owner turns on **Verified community nodes** in the Admin Panel, then restarts the instance.

### Self-hosted n8n (UI)
1. Go to **Settings > Community Nodes**.
2. Click **Install a community node**.
3. Enter `n8n-nodes-ballast` and click **Install**.

### Self-hosted CLI / Docker
In your n8n root directory or inside your Docker volume:

```bash
npm install n8n-nodes-ballast
```

Restart your n8n instance once the package is installed.

---

## Credentials

The node authenticates with a Ballast workspace API key.

1. In your [Ballast](https://ballast.to/dashboard) dashboard, open **Settings > API keys**.
2. Generate an API key (starts with `bl_`).
3. In n8n, create a new **Ballast API** credential and paste your API key.
4. Base URL defaults to `https://ballast.to/api/v1`. Keep the default unless you are routing through a proxy.

---

## Nodes

### 1. Ballast Trigger

Registers a signed webhook on Ballast and starts your workflow when chosen events fire.

Supported trigger events:
* **Lead Replied (`lead.replied`)**: A recipient answered a campaign email (out-of-office and auto-replies excluded).
* **Reply Labeled (`lead.labeled`)**: A reply received a category from AI, a rule, or an operator (Interested, Not now, Out of office, Wrong person, Unsubscribe).
* **Lead Bounced (`lead.bounced`)**: An email to a lead bounced hard.
* **Lead Unsubscribed (`lead.unsubscribed`)**: A lead opted out via header, link, or reply.
* **Spam Complaint (`lead.complained`)**: Recipient provider reported an email as spam.
* **Lead Won (`lead.won`)**: A lead was marked won in the workspace.
* **Campaign Paused (`campaign.paused`)**: A campaign stopped sending because of an operator, a label trigger, a breaker trip, or its end date.

### 2. Ballast (Action Node)

Perform operations across your Ballast workspace.

#### Campaign
* **Add Leads to Campaign**: Assign leads or whole lists to a campaign sequence.
* **Create**: Create a new draft campaign, with optional sequence template.
* **Get**: Retrieve campaign settings, step sequence, and schedule.
* **Get Many**: List workspace campaigns with lead progress counters.
* **Pause**: Pause a running campaign immediately.
* **Resume or Launch**: Resume a paused campaign or launch a draft.

#### Lead
* **Create**: Add a new contact with email, company, title, geo, and custom fields.
* **Get**: Retrieve lead details, lists, and assigned labels.
* **Get Many**: List workspace leads with pagination and search.
* **Add Suppression**: Suppress an email or an entire domain (`@competitor.com`) so no mailbox sends to it.

#### Mailbox
* **Get Many**: List connected sending mailboxes with sending limits, ramp-up stage, and domain DNS health.
* **Get Warmup Status**: Retrieve mailbox warmup health scores and inbox placement ratios.

#### Unibox
* **Get Threads**: List conversation threads filtered by read state or urgency.
* **Send Reply**: Answer a thread directly from the original mailbox, keeping headers and message history intact.
* **Set Label**: Categorize a thread or clear existing labels.

---

## Ready-to-Import Workflow Templates

Import any JSON file below via **Workflows > Import from File** in n8n.

### With the Ballast node

Install this package first (on n8n Cloud it appears once the verified node is released).

* **[Apollo Lead Generation with Fact-Checked AI First Lines](templates/apollo-ai-ballast-lead-gen.json)**: finds people in Apollo (free search), skips companies already in Ballast and keeps one person per company before spending credits, reads each company's website, scores fit and writes a first line that must quote the site. A Code node checks the quote is really there, then creates the lead with `first_line` and adds it to your campaign.
* **[Google Maps Leads with Review-Based AI First Lines](templates/google-maps-ballast-review-lines.json)**: runs the Apify Google Maps Scraper, keeps open, well-rated businesses with an email on their website, drops chains and addresses already in Ballast, then writes a first line from what customers say in one review. A Code node checks the quoted phrase is really in that review before the business goes into your campaign.
* **[Cold Emails from Google Sheets with Follow-Ups That Stop on Reply](templates/google-sheets-cold-email-ballast.json)**: the Gmail bulk sender, rebuilt to send through Ballast. New rows go into your campaign every 15 minutes (extra columns become variables, an optional fact-checked AI first line), and replies, bounces, unsubscribes, spam reports and wins are written back to the row as they happen.

### With standard n8n nodes only

Webhook, HTTP Request, OpenAI, Google Sheets and Slack nodes: these run on n8n Cloud and self-hosted today, without the Ballast node.

* **[Cold Email Reply Triage (OpenAI GPT-4o-mini + Slack)](templates/cold-email-reply-triage.json)**: receives `lead.replied` webhooks, classifies replies (`interested`, `unsubscribe`, `out_of_office`, `other`), auto-suppresses opt-outs, applies labels in Ballast, and pings Slack only on warm replies.
* **[Daily Sending Domain SPF / DKIM / DMARC & Blacklist Monitor (Free, No API Key)](templates/daily-domain-dmarc-monitor.json)**: checks all your outbound domains every morning against Ballast's public `/api/v1/check` endpoint and posts Slack alerts with exact DNS fixes whenever a domain drops below your score threshold or fails a check.
* **[Google Sheets to Ballast Campaign Sync](templates/google-sheets-to-ballast-campaign.json)**: polls a Google Sheet for unsynced leads, upserts and enrolls them directly into a Ballast campaign via `POST /api/v1/leads/upsert`, and writes back the enrollment status and lead ID so rows never duplicate.

---

## Common Workflows

### 1. Ingest Scraped Leads into a Sequence
```
Apollo / Clay Scraper -> LLM Enrichment -> Filter Qualified -> Ballast: Add Lead -> Ballast: Add Leads to Campaign
```

### 2. Auto-route Positive Replies to CRM
```
Ballast Trigger (Reply Labeled: Interested) -> Slack Alert / CRM Deal Creation (HubSpot, Pipedrive)
```

### 3. Safety Circuit Breaker on Bounce
```
Ballast Trigger (Lead Bounced) -> Verify List Source -> Ballast: Add Suppression
```

---

## Development

```bash
git clone https://github.com/useballast/n8n-nodes-ballast.git
cd n8n-nodes-ballast
npm install
npm run dev    # starts n8n with the node loaded and rebuilds on change
npm run lint   # the same rules n8n uses to verify community nodes
npm run build
```

## Releasing

Versions are published to npm by GitHub Actions with a provenance statement (`.github/workflows/publish.yml`), which n8n requires for verified community nodes. Run `npm run release` locally: it lints, builds, bumps the version, updates the changelog, tags and pushes, and the tag starts the publish workflow.

---

## License

[MIT](LICENSE)

