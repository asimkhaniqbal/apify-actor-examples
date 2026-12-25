# SEO Tools: MCP setup for Vexaloom Labs Actors

3 Vexaloom Labs Actors list SEO tools as their main topic, across 2 websites. Each URL below loads a set of them into Apify's hosted MCP server.

[Back to the README](../README.md)

| Site | Actor | Returns | Tool name |
| --- | --- | --- | --- |
| **Google Trends** | [Google Trends Interest & Related Query Scraper](https://apify.com/vexaloom-labs/google-trends-interest-and-related-query-scraper) | Returns Type, Terms, Trending term and 33 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/google-trends-interest-and-related-query-scraper/) | `vexaloom-labs/google-trends-interest-and-related-query-scraper` |
| **Yandex** | [Yandex Search Results, Images & Knowledge Graph Scraper](https://apify.com/vexaloom-labs/yandex-serp-and-knowledge-graph-scraper) | Returns Source, Record Type, Query and 23 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/yandex-serp-and-knowledge-graph-scraper/) | `vexaloom-labs/yandex-serp-and-knowledge-graph-scraper` |
| **Works on any site or none** | [Human-Like Website Pageview Traffic Simulator](https://apify.com/vexaloom-labs/human-like-website-pageview-traffic-simulator) | Returns URL, Final URL, Status and 12 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/human-like-website-pageview-traffic-simulator/) | `vexaloom-labs/human-like-website-pageview-traffic-simulator` |

## Ready-made server URLs

Every Actor on this page:

```text
https://mcp.apify.com?tools=vexaloom-labs/google-trends-interest-and-related-query-scraper,vexaloom-labs/yandex-serp-and-knowledge-graph-scraper,vexaloom-labs/human-like-website-pageview-traffic-simulator
```

For a single Actor, put its tool name from the table after `https://mcp.apify.com?tools=`; for several, separate the names with commas.

## Add the URL to your client

### Claude (claude.ai and Claude Desktop)

**Settings > Connectors > Add custom connector**, paste the URL, then log in to Apify when Claude prompts you. Works on claude.ai and in Claude Desktop.

### Claude Code

```bash
claude mcp add apify "https://mcp.apify.com?tools=vexaloom-labs/google-trends-interest-and-related-query-scraper,vexaloom-labs/yandex-serp-and-knowledge-graph-scraper,vexaloom-labs/human-like-website-pageview-traffic-simulator" -t http
```

Claude Code opens the Apify sign-in page the first time it uses the server.

### Cursor

Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project) and sign in with Apify when Cursor asks:

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com?tools=vexaloom-labs/google-trends-interest-and-related-query-scraper,vexaloom-labs/yandex-serp-and-knowledge-graph-scraper,vexaloom-labs/human-like-website-pageview-traffic-simulator"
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
      "url": "https://mcp.apify.com?tools=vexaloom-labs/google-trends-interest-and-related-query-scraper,vexaloom-labs/yandex-serp-and-knowledge-graph-scraper,vexaloom-labs/human-like-website-pageview-traffic-simulator",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

Every run goes to your own Apify account, priced as listed on the Actor's Store page.
