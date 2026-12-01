# n8n workflows for lead generation, creator outreach and monitoring (Apify)

Ready-to-import **n8n workflows** that pull fresh data from Apify actors on a schedule and send it where you work: Google Sheets, Slack or email. Each workflow uses a plain **HTTP Request** node (no community node to install), so it runs on n8n Cloud and self-hosted n8n alike.

| Workflow | What it does | Data source |
|---|---|---|
| [Google Maps leads → Google Sheets](workflows/google-maps-leads-to-sheets.json) | Every Monday: local businesses for a trade + city, with phone, website, email and socials, appended to a sheet | [Google Maps Scraper](https://apify.com/rp_openpro.ai/google-maps-scraper) |
| [Businesses without a website → Google Sheets](workflows/businesses-without-website-to-sheets.json) | Every Monday: local businesses with no website, or only a Facebook / booking page, for web designers and local SEO agencies | [Google Maps Leads Without Website](https://apify.com/rp_openpro.ai/google-maps-no-website-leads) |
| [YouTube creator emails → Google Sheets](workflows/youtube-creator-emails-to-sheets.json) | Every Monday: YouTube creators in your niche with their public business email, subscribers and Instagram/TikTok links | [YouTube Channel Email Finder](https://apify.com/rp_openpro.ai/youtube-channel-email-finder) |
| [Reddit buying-intent alerts → Slack](workflows/reddit-buying-intent-to-slack.json) | Every hour: new Reddit posts asking for a tool like yours ("looking for a CRM", "alternative to …"), only posts you haven't seen | [Reddit Scraper](https://apify.com/rp_openpro.ai/reddit-scraper) |
| [New public tenders → email](workflows/public-tenders-to-email.json) | Every morning: new government tenders for your keywords from SAM.gov, EU TED, UK Find a Tender and BOAMP | [Public Tenders Scraper](https://apify.com/rp_openpro.ai/public-tenders-scraper) |

## How to use

1. Download a workflow JSON and import it in n8n (**Workflows → Import from file**).
2. Create an **HTTP Header Auth** credential: name `Authorization`, value `Bearer YOUR_APIFY_TOKEN` (Apify Console → Settings → API & Integrations). A free Apify account comes with monthly credit, no credit card needed.
3. Edit the keywords / city in the Apify node, pick your Google Sheet, Slack channel or email account, and activate.

Each workflow calls Apify's `run-sync-get-dataset-items` endpoint, which runs the actor and returns its results in the same request (up to 5 minutes). For longer runs, switch to "Run actor" + "Get dataset items".

## Costs

You pay the actor's per-result price from your Apify account, for example about $2 per 1,000 Google Maps places or $1.50 per 1,000 Reddit posts. The prices are on each actor's page.

## Contributing

Issues and pull requests with more workflows (Make, Zapier, Airtable, HubSpot) are welcome.

License: MIT
