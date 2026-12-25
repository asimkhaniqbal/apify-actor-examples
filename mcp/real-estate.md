# Real Estate: MCP setup for Vexaloom Labs Actors

2 Vexaloom Labs Actors list real estate as their main topic, across 2 websites. Each URL below loads a set of them into Apify's hosted MCP server.

[Back to the README](../README.md)

| Site | Actor | Returns | Tool name |
| --- | --- | --- | --- |
| **Idealista** | [Idealista & European Property Listings: ES, IT, PT, GR, FI](https://apify.com/vexaloom-labs/idealista-search-listings-price-and-feature) | Returns Source, ID, Price and 13 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/idealista-search-listings-price-and-feature/) | `vexaloom-labs/idealista-search-listings-price-and-feature` |
| **Mortgage** | [Mortgage Rates & Lender Comparison Scraper](https://apify.com/vexaloom-labs/zillow-daily-mortgage-rate-and-lender-quote) | Returns Source, Type, Product and 53 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/zillow-daily-mortgage-rate-and-lender-quote/) | `vexaloom-labs/zillow-daily-mortgage-rate-and-lender-quote` |

## Ready-made server URLs

Every Actor on this page:

```text
https://mcp.apify.com?tools=vexaloom-labs/idealista-search-listings-price-and-feature,vexaloom-labs/zillow-daily-mortgage-rate-and-lender-quote
```

For a single Actor, put its tool name from the table after `https://mcp.apify.com?tools=`; for several, separate the names with commas.

## Add the URL to your client

### Claude (claude.ai and Claude Desktop)

**Settings > Connectors > Add custom connector**, paste the URL, then log in to Apify when Claude prompts you. Works on claude.ai and in Claude Desktop.

### Claude Code

```bash
claude mcp add apify "https://mcp.apify.com?tools=vexaloom-labs/idealista-search-listings-price-and-feature,vexaloom-labs/zillow-daily-mortgage-rate-and-lender-quote" -t http
```

Claude Code opens the Apify sign-in page the first time it uses the server.

### Cursor

Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project) and sign in with Apify when Cursor asks:

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com?tools=vexaloom-labs/idealista-search-listings-price-and-feature,vexaloom-labs/zillow-daily-mortgage-rate-and-lender-quote"
    }
  }
}
```

### n8n

Drop an **MCP Client Tool** node into your AI Agent workflow, paste the URL as its endpoint (HTTP Streamable transport, where your version asks), and authenticate with **Bearer** plus your Apify API token.

### Any other MCP client

No OAuth in your client? Pass your Apify API token as a header. Never commit the token.

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com?tools=vexaloom-labs/idealista-search-listings-price-and-feature,vexaloom-labs/zillow-daily-mortgage-rate-and-lender-quote",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

Every run goes to your own Apify account, priced as listed on the Actor's Store page.
