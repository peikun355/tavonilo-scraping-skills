# Tavonilo Web Data & Lead Enrichment Skills

Official Agent Skills for Claude Code, Cursor, Codex, Gemini CLI, and other [Agent Skills](https://agentskills.io)-compatible tools to run structured B2B lead enrichment and Yahoo! Auctions Japan arbitrage analysis via Apify Actors.

```bash
npx skills add peikun355/tavonilo-scraping-skills
```

## Included Skills

| Skill | Description | Runtime |
|---|---|---|
| `b2b-lead-enrichment` | Extract MX-verified B2B emails (filtering toxic role/trap prefixes), DNS TXT tech-stack signatures, and optional AI ICP scoring from company domains. | Apify Actor `beloved_treeline/website-contact-tech-ai-lead-enricher` |
| `jp-auction-arbitrage` | Scrape live Yahoo! Auctions Japan listings paired with closed sold-median pricing and landed deal scoring. | Apify Actor `beloved_treeline/jp-auction-arbitrage-radar` |

## Links

- Free B2B MX & tech-stack checker (no signup): https://leads.tavonilo.com/
- Yahoo! Auctions Japan deal radar web demo: https://jpauc.tavonilo.com/
- Apify publisher profile: https://apify.com/beloved_treeline
- 55-site contact scraper benchmark & field notes: https://blog.tavonilo.com/
- License: MIT
