---
name: b2b-lead-enrichment
description: Extract MX-verified B2B company contact emails, filter toxic compliance/role mailboxes, detect tech stacks from HTML and DNS TXT records, and generate structured sales lead intelligence via Apify Actor beloved_treeline/website-contact-tech-ai-lead-enricher.
---

# B2B Lead Enrichment Skill

Use this skill when the user wants to enrich a list of company websites or Google Maps domains with verified emails, tech stack signals (HubSpot, Salesforce, Klaviyo, Postmark, Shopify, Stripe), and optional ICP/opener fields before cold outreach.

## When to use

- Turning raw domains from Google Maps, Crunchbase, or directories into outreach-ready CSV/JSON leads.
- Filtering toxic scraped addresses (`privacy@`, `abuse@`, `legal@`, `security@`, `noreply@`) and dead MX domains before sending.
- Spotting active marketing/CRM stacks from DNS TXT verification records without running a headless browser.

## Call via Apify API

Set `APIFY_TOKEN` in the environment, then call the Actor synchronously or start a run:

```bash
curl -s -X POST "https://api.apify.com/v2/acts/beloved_treeline~website-contact-tech-ai-lead-enricher/run-sync-get-dataset-items?token=${APIFY_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "websites": ["https://linear.app", "https://cal.com"],
    "includeAiInsights": false
  }'
```

### Quick check without an API key

For small ad-hoc checks (up to 3 domains per lookup), use the free browser checker at https://leads.tavonilo.com/ before running bulk batches on Apify.

## Best practices

1. Always normalize bare domains to lowercase hostnames and deduplicate before calling the Actor.
2. Drop any domain where MX lookup returns empty (`hasMx: false`) before uploading to a cold-email sequencer.
3. Exclude `privacy@`, `abuse@`, `legal@`, and `dpo@` prefixes even if returned from footer links.
4. Set `includeAiInsights: true` only after filtering out invalid or parked domains.
