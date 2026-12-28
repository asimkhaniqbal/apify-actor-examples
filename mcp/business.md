# Business: MCP setup for Vexaloom Labs Actors

7 Vexaloom Labs Actors list business as their main topic, across 6 websites. Each URL below loads a set of them into Apify's hosted MCP server.

[Back to the README](../README.md)

| Site | Actor | Returns | Tool name |
| --- | --- | --- | --- |
| **Ahrefs** | [Ahrefs, SEMrush & SpyFu Domain Rating and Traffic Lookup](https://apify.com/vexaloom-labs/ahrefs-domain-rating-backlinks-and-traffic-lookup) | Returns source, recordType, type and 7 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/ahrefs-domain-rating-backlinks-and-traffic-lookup/) | `vexaloom-labs/ahrefs-domain-rating-backlinks-and-traffic-lookup` |
| **Brewery** | [Brewery Finder: Search by City, Type, Radius or ID](https://apify.com/vexaloom-labs/brewery-lookup-search-filter-random-or-by-uuid) | Returns source, name, breweryType and 9 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/brewery-lookup-search-filter-random-or-by-uuid/) | `vexaloom-labs/brewery-lookup-search-filter-random-or-by-uuid` |
| **DefiLlama** | [DefiLlama, DappRadar & L2Beat DeFi and Dapp Analytics](https://apify.com/vexaloom-labs/defillama-protocol-chain-and-yield-data-extractor) | Returns recordType, name, category and 23 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/defillama-protocol-chain-and-yield-data-extractor/) | `vexaloom-labs/defillama-protocol-chain-and-yield-data-extractor` |
| **Google Maps** | [Google Maps Business Search & Reviews MCP Server](https://apify.com/vexaloom-labs/google-maps-business-search-and-reviews-mcp-server) | Returns recordType, name, description and 49 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/google-maps-business-search-and-reviews-mcp-server/) | `vexaloom-labs/google-maps-business-search-and-reviews-mcp-server` |
| **Texas** | [Texas Professional & Occupational License Records Lookup](https://apify.com/vexaloom-labs/tdlr-occupational-license-records-for-texas-trades) | Returns source, licenseNumber, licenseType and 13 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/tdlr-occupational-license-records-for-texas-trades/) | `vexaloom-labs/tdlr-occupational-license-records-for-texas-trades` |
| **WeddingWire** | [WeddingWire, The Knot, Easy Weddings & Zola Vendor Directory](https://apify.com/vexaloom-labs/weddingwire-vendor-directory-and-profile-scraper) | Returns source, name, category and 8 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/weddingwire-vendor-directory-and-profile-scraper/) | `vexaloom-labs/weddingwire-vendor-directory-and-profile-scraper` |
| **Works on any site or none** | [Southeast Asia Jobs Scraper: 6 Job Boards & Salaries](https://apify.com/vexaloom-labs/jobstreet-southeast-asia-job-search-by-keyword) | Returns recordType, source, jobId and 17 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/jobstreet-southeast-asia-job-search-by-keyword/) | `vexaloom-labs/jobstreet-southeast-asia-job-search-by-keyword` |

## Ready-made server URLs

Every Actor on this page:

```text
https://mcp.apify.com?tools=vexaloom-labs/ahrefs-domain-rating-backlinks-and-traffic-lookup,vexaloom-labs/brewery-lookup-search-filter-random-or-by-uuid,vexaloom-labs/defillama-protocol-chain-and-yield-data-extractor,vexaloom-labs/google-maps-business-search-and-reviews-mcp-server,vexaloom-labs/tdlr-occupational-license-records-for-texas-trades,vexaloom-labs/weddingwire-vendor-directory-and-profile-scraper,vexaloom-labs/jobstreet-southeast-asia-job-search-by-keyword
```

For a single Actor, put its tool name from the table after `https://mcp.apify.com?tools=`; for several, separate the names with commas.

## Add the URL to your client

### Claude (claude.ai and Claude Desktop)

**Settings > Connectors > Add custom connector**, paste the URL, then log in to Apify when Claude prompts you. Works on claude.ai and in Claude Desktop.

### Claude Code

```bash
claude mcp add apify "https://mcp.apify.com?tools=vexaloom-labs/ahrefs-domain-rating-backlinks-and-traffic-lookup,vexaloom-labs/brewery-lookup-search-filter-random-or-by-uuid,vexaloom-labs/defillama-protocol-chain-and-yield-data-extractor,vexaloom-labs/google-maps-business-search-and-reviews-mcp-server,vexaloom-labs/tdlr-occupational-license-records-for-texas-trades,vexaloom-labs/weddingwire-vendor-directory-and-profile-scraper,vexaloom-labs/jobstreet-southeast-asia-job-search-by-keyword" -t http
```

Claude Code opens the Apify sign-in page the first time it uses the server.

### Cursor

Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project) and sign in with Apify when Cursor asks:

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com?tools=vexaloom-labs/ahrefs-domain-rating-backlinks-and-traffic-lookup,vexaloom-labs/brewery-lookup-search-filter-random-or-by-uuid,vexaloom-labs/defillama-protocol-chain-and-yield-data-extractor,vexaloom-labs/google-maps-business-search-and-reviews-mcp-server,vexaloom-labs/tdlr-occupational-license-records-for-texas-trades,vexaloom-labs/weddingwire-vendor-directory-and-profile-scraper,vexaloom-labs/jobstreet-southeast-asia-job-search-by-keyword"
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
      "url": "https://mcp.apify.com?tools=vexaloom-labs/ahrefs-domain-rating-backlinks-and-traffic-lookup,vexaloom-labs/brewery-lookup-search-filter-random-or-by-uuid,vexaloom-labs/defillama-protocol-chain-and-yield-data-extractor,vexaloom-labs/google-maps-business-search-and-reviews-mcp-server,vexaloom-labs/tdlr-occupational-license-records-for-texas-trades,vexaloom-labs/weddingwire-vendor-directory-and-profile-scraper,vexaloom-labs/jobstreet-southeast-asia-job-search-by-keyword",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

Every run goes to your own Apify account, priced as listed on the Actor's Store page.
