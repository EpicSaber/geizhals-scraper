[Geizhals Scraper](https://apify.com/santamaria-automations/geizhals-scraper?fpr=data)

# Geizhals Price Comparison Scraper

Scrape product prices from [Geizhals.at](https://geizhals.at/) and [Geizhals.de](https://geizhals.de/), the leading tech price comparison platform in the DACH region.

## What You Get

- Product name, description, and specifications
- Prices from multiple retailers with shop names and links
- Product ratings and review counts
- Category and brand information
- Image URLs

## Use with AI Agents (MCP)

Connect this actor to any MCP-compatible AI client — Claude Desktop, Claude.ai, Cursor, VS Code, LangChain, LlamaIndex, or custom agents.

**Apify MCP server URL:**

```
https://mcp.apify.com?tools=santamaria-automations/geizhals-scraper
```

**Example prompt once connected:**

> "Use `geizhals-scraper` to scrape product listings from geizhals. Return results as a table."

Clients that support dynamic tool discovery (Claude.ai, VS Code) will receive the full input schema automatically via `add-actor`.

## How To Use

### Paste a search URL

Copy any Geizhals search URL with your filters applied:

```
{
  "searchUrls": ["https://geizhals.de/?cat=monlcd19wide&xf=11939_27"],
  "maxResults": 50
}
```

### Search by keyword

```
{
  "searchQuery": "RTX 4090",
  "maxResults": 20
}
```

## Pricing

Pay-per-result pricing. You only pay for the data you receive.

| Event | Price | Description |
| --- | --- | --- |
| Actor start | $0.001 | One-time charge per run |
| Product scraped | $0.003 | A product with prices from multiple retailers |

**Examples:**

- 100 products = **$0.30**
- 1,000 products = **$3.00**

No monthly fees. No minimum spend.

## Related Actors

**E-Commerce**

- [Galaxus.ch Scraper](https://apify.com/santamaria-automations/galaxus-ch-scraper) — Swiss online retailer
- [AliExpress Scraper](https://apify.com/santamaria-automations/aliexpress-scraper) — Chinese products
- [AutoScout24 Scraper](https://apify.com/santamaria-automations/autoscout24-scraper) — European cars

**Enrich your data**

- [Website Email & Phone Scraper](https://apify.com/santamaria-automations/website-email-scraper)
- [Google Maps Scraper](https://apify.com/santamaria-automations/google-maps-scraper)

## Issues & Feature Requests

If something is not working or you're missing a feature or data field, please [open an issue](https://console.apify.com/actors/Wy2iZFy8s7t77XuWf/issues) and we'll look into it.