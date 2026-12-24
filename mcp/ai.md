# AI: MCP setup for Vexaloom Labs Actors

7 Vexaloom Labs Actors list AI as their main topic, across 6 websites. Each URL below loads a set of them into Apify's hosted MCP server.

[Back to the README](../README.md)

| Site | Actor | Returns | Tool name |
| --- | --- | --- | --- |
| **arXiv** | [arXiv Papers Scraper — Search, IDs, Citations & Full Text](https://apify.com/vexaloom-labs/arxiv-search-with-date-doi-and-abstract-filters) | Returns arxivId, version, title and 24 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/arxiv-search-with-date-doi-and-abstract-filters/) | `vexaloom-labs/arxiv-search-with-date-doi-and-abstract-filters` |
| **BetaList** | [BetaList Launches, Search & Maker Profile Scraper](https://apify.com/vexaloom-labs/betalist-launches-search-and-maker-profile-scraper) | Returns name, tagline, launchDate and 5 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/betalist-launches-search-and-maker-profile-scraper/) | `vexaloom-labs/betalist-launches-search-and-maker-profile-scraper` |
| **Crunchbase** | [Crunchbase News & Funding Coverage Scraper](https://apify.com/vexaloom-labs/crunchbase-news-and-funding-coverage-scraper) | Returns Title, Published, Author and 40 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/crunchbase-news-and-funding-coverage-scraper/) | `vexaloom-labs/crunchbase-news-and-funding-coverage-scraper` |
| **ML** | [ML Paper, Leaderboard and Dataset Lookup (Papers with Code)](https://apify.com/vexaloom-labs/ml-paper-leaderboard-and-dataset-lookup-papers) | Returns recordType, title, name and 14 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/ml-paper-leaderboard-and-dataset-lookup-papers/) | `vexaloom-labs/ml-paper-leaderboard-and-dataset-lookup-papers` |
| **SimilarWeb** | [SimilarWeb Traffic & AI Chatbot Analytics Scraper](https://apify.com/vexaloom-labs/similarweb-traffic-and-ai-chatbot-analytics) | Returns Type, Domain, Title and 6 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/similarweb-traffic-and-ai-chatbot-analytics/) | `vexaloom-labs/similarweb-traffic-and-ai-chatbot-analytics` |
| **startup.jobs** | [startup.jobs Category & Keyword Job Scraper](https://apify.com/vexaloom-labs/startup-jobs-category-and-keyword-job-scraper) | Returns title, company, location and 4 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/startup-jobs-category-and-keyword-job-scraper/) | `vexaloom-labs/startup-jobs-category-and-keyword-job-scraper` |
| **Works on any site or none** | [Website Crawler to Markdown with SEO Metadata & Tech Stack](https://apify.com/vexaloom-labs/domain-scoped-site-crawler-for-markdown-datasets) | Returns URL, Title, Depth and 3 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/domain-scoped-site-crawler-for-markdown-datasets/) | `vexaloom-labs/domain-scoped-site-crawler-for-markdown-datasets` |

## Ready-made server URLs

Every Actor on this page:

```text
https://mcp.apify.com?tools=vexaloom-labs/arxiv-search-with-date-doi-and-abstract-filters,vexaloom-labs/betalist-launches-search-and-maker-profile-scraper,vexaloom-labs/crunchbase-news-and-funding-coverage-scraper,vexaloom-labs/ml-paper-leaderboard-and-dataset-lookup-papers,vexaloom-labs/similarweb-traffic-and-ai-chatbot-analytics,vexaloom-labs/startup-jobs-category-and-keyword-job-scraper,vexaloom-labs/domain-scoped-site-crawler-for-markdown-datasets
```

For a single Actor, put its tool name from the table after `https://mcp.apify.com?tools=`; for several, separate the names with commas.

## Add the URL to your client

### Claude (claude.ai and Claude Desktop)

**Settings > Connectors > Add custom connector**, paste the URL, then log in to Apify when Claude prompts you. Works on claude.ai and in Claude Desktop.

### Claude Code

```bash
claude mcp add apify "https://mcp.apify.com?tools=vexaloom-labs/arxiv-search-with-date-doi-and-abstract-filters,vexaloom-labs/betalist-launches-search-and-maker-profile-scraper,vexaloom-labs/crunchbase-news-and-funding-coverage-scraper,vexaloom-labs/ml-paper-leaderboard-and-dataset-lookup-papers,vexaloom-labs/similarweb-traffic-and-ai-chatbot-analytics,vexaloom-labs/startup-jobs-category-and-keyword-job-scraper,vexaloom-labs/domain-scoped-site-crawler-for-markdown-datasets" -t http
```

Claude Code opens the Apify sign-in page the first time it uses the server.

### Cursor

Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project) and sign in with Apify when Cursor asks:

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com?tools=vexaloom-labs/arxiv-search-with-date-doi-and-abstract-filters,vexaloom-labs/betalist-launches-search-and-maker-profile-scraper,vexaloom-labs/crunchbase-news-and-funding-coverage-scraper,vexaloom-labs/ml-paper-leaderboard-and-dataset-lookup-papers,vexaloom-labs/similarweb-traffic-and-ai-chatbot-analytics,vexaloom-labs/startup-jobs-category-and-keyword-job-scraper,vexaloom-labs/domain-scoped-site-crawler-for-markdown-datasets"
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
      "url": "https://mcp.apify.com?tools=vexaloom-labs/arxiv-search-with-date-doi-and-abstract-filters,vexaloom-labs/betalist-launches-search-and-maker-profile-scraper,vexaloom-labs/crunchbase-news-and-funding-coverage-scraper,vexaloom-labs/ml-paper-leaderboard-and-dataset-lookup-papers,vexaloom-labs/similarweb-traffic-and-ai-chatbot-analytics,vexaloom-labs/startup-jobs-category-and-keyword-job-scraper,vexaloom-labs/domain-scoped-site-crawler-for-markdown-datasets",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

Every run goes to your own Apify account, priced as listed on the Actor's Store page.
