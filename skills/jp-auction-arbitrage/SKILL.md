---
name: jp-auction-arbitrage
description: Search live Yahoo! Auctions Japan listings paired with closed sold-median comparisons and landed arbitrage deal scoring via Apify Actor beloved_treeline/jp-auction-arbitrage-radar.
---

# Yahoo! Auctions Japan Arbitrage Skill

Use this skill when the user wants to scan Yahoo! Auctions Japan for vintage watches, film/digital cameras, luxury bags, or trading-card lots, compare live asks against closed sold medians in JPY, and identify discounted flip candidates.

## Call via Apify API

Set `APIFY_TOKEN` in the environment, then invoke the Actor:

```bash
curl -s -X POST "https://api.apify.com/v2/acts/beloved_treeline~jp-auction-arbitrage-radar/run-sync-get-dataset-items?token=${APIFY_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "seiko vintage",
    "maxItems": 10,
    "onlyBuyNow": true,
    "excludeJunk": true
  }'
```

## Notes for accurate arbitrage evaluation

- Narrow queries by brand and exact model/reference number (e.g., `seiko sarb033` rather than `watch`) so sold-median comparisons compare equivalent items.
- Keep `excludeJunk: true` on camera and watch queries to prevent broken parts (`ジャンク`) from skewing median prices downward.
- Always compute full landed cost (JPY bid + domestic shipping + proxy forwarding fee + international shipping + selling fees) before bidding. Web calculator: https://jpy.tavonilo.com/
