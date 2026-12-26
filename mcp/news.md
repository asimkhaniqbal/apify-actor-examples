# News: MCP setup for Vexaloom Labs Actors

9 Vexaloom Labs Actors list news as their main topic, across 8 websites. Each URL below loads a set of them into Apify's hosted MCP server.

[Back to the README](../README.md)

| Site | Actor | Returns | Tool name |
| --- | --- | --- | --- |
| **Apartment** | [Apartment Therapy Article Scraper](https://apify.com/vexaloom-labs/apartment-therapy-article-scraper) | Returns Title, Article URL, Source URL and 11 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/apartment-therapy-article-scraper/) | `vexaloom-labs/apartment-therapy-article-scraper` |
| **Cointelegraph** | [Cointelegraph Multilingual Crypto News Extractor](https://apify.com/vexaloom-labs/cointelegraph-multilingual-crypto-news-extractor) | Returns title, authorName, categoryName and 2 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/cointelegraph-multilingual-crypto-news-extractor/) | `vexaloom-labs/cointelegraph-multilingual-crypto-news-extractor` |
| **ESPN** | [ESPN Scores & Stats plus F1, NASCAR, IndyCar and Cricket](https://apify.com/vexaloom-labs/espn-scores-standings-teams-and-news-by-league) | Returns source, recordType, mode and 9 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/espn-scores-standings-teams-and-news-by-league/) | `vexaloom-labs/espn-scores-standings-teams-and-news-by-league` |
| **Historical** | [Historical Newspaper OCR & Archive Finder](https://apify.com/vexaloom-labs/internet-archive-historical-newspaper-text-finder) | Returns source, recordType, identifier and 6 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/internet-archive-historical-newspaper-text-finder/) | `vexaloom-labs/internet-archive-historical-newspaper-text-finder` |
| **Naver** | [Naver SERP Harvester: Web, Blog, Cafe, News, Image & Video](https://apify.com/vexaloom-labs/naver-web-blog-cafe-and-news-results-scraper) | Returns query, resultType, rank and 4 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/naver-web-blog-cafe-and-news-results-scraper/) | `vexaloom-labs/naver-web-blog-cafe-and-news-results-scraper` |
| **Substack** | [Substack, Ghost, Beehiiv & Buttondown Newsletter Exporter](https://apify.com/vexaloom-labs/substack-publication-post-exporter) | Returns source, title, recordType and 6 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/substack-publication-post-exporter/) | `vexaloom-labs/substack-publication-post-exporter` |
| **Yahoo News** | [Yahoo News Trending, Category & Keyword Feed by Region](https://apify.com/vexaloom-labs/yahoo-news-trending-category-and-keyword-feed) | Returns Headline, Publisher, Author and 9 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/yahoo-news-trending-category-and-keyword-feed/) | `vexaloom-labs/yahoo-news-trending-category-and-keyword-feed` |
| **Yandex** | [Yandex News Story Clusters Across Russia & the CIS](https://apify.com/vexaloom-labs/yandex-news-story-clusters-across-russia) | Returns recordType, Story ID, persistentId and 17 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/yandex-news-story-clusters-across-russia/) | `vexaloom-labs/yandex-news-story-clusters-across-russia` |
| **Works on any site or none** | [US Congress, Governors, Bills & FEC Campaign Finance Data](https://apify.com/vexaloom-labs/us-senate-house-and-governor-roster-finder) | Returns memberName, office, party and 7 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/us-senate-house-and-governor-roster-finder/) | `vexaloom-labs/us-senate-house-and-governor-roster-finder` |

## Ready-made server URLs

Every Actor on this page:

```text
https://mcp.apify.com?tools=vexaloom-labs/apartment-therapy-article-scraper,vexaloom-labs/cointelegraph-multilingual-crypto-news-extractor,vexaloom-labs/espn-scores-standings-teams-and-news-by-league,vexaloom-labs/internet-archive-historical-newspaper-text-finder,vexaloom-labs/naver-web-blog-cafe-and-news-results-scraper,vexaloom-labs/substack-publication-post-exporter,vexaloom-labs/yahoo-news-trending-category-and-keyword-feed,vexaloom-labs/yandex-news-story-clusters-across-russia,vexaloom-labs/us-senate-house-and-governor-roster-finder
```

For a single Actor, put its tool name from the table after `https://mcp.apify.com?tools=`; for several, separate the names with commas.

## Add the URL to your client

### Claude (claude.ai and Claude Desktop)

**Settings > Connectors > Add custom connector**, paste the URL, then log in to Apify when Claude prompts you. Works on claude.ai and in Claude Desktop.

### Claude Code

```bash
claude mcp add apify "https://mcp.apify.com?tools=vexaloom-labs/apartment-therapy-article-scraper,vexaloom-labs/cointelegraph-multilingual-crypto-news-extractor,vexaloom-labs/espn-scores-standings-teams-and-news-by-league,vexaloom-labs/internet-archive-historical-newspaper-text-finder,vexaloom-labs/naver-web-blog-cafe-and-news-results-scraper,vexaloom-labs/substack-publication-post-exporter,vexaloom-labs/yahoo-news-trending-category-and-keyword-feed,vexaloom-labs/yandex-news-story-clusters-across-russia,vexaloom-labs/us-senate-house-and-governor-roster-finder" -t http
```

Claude Code opens the Apify sign-in page the first time it uses the server.

### Cursor

Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project) and sign in with Apify when Cursor asks:

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com?tools=vexaloom-labs/apartment-therapy-article-scraper,vexaloom-labs/cointelegraph-multilingual-crypto-news-extractor,vexaloom-labs/espn-scores-standings-teams-and-news-by-league,vexaloom-labs/internet-archive-historical-newspaper-text-finder,vexaloom-labs/naver-web-blog-cafe-and-news-results-scraper,vexaloom-labs/substack-publication-post-exporter,vexaloom-labs/yahoo-news-trending-category-and-keyword-feed,vexaloom-labs/yandex-news-story-clusters-across-russia,vexaloom-labs/us-senate-house-and-governor-roster-finder"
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
      "url": "https://mcp.apify.com?tools=vexaloom-labs/apartment-therapy-article-scraper,vexaloom-labs/cointelegraph-multilingual-crypto-news-extractor,vexaloom-labs/espn-scores-standings-teams-and-news-by-league,vexaloom-labs/internet-archive-historical-newspaper-text-finder,vexaloom-labs/naver-web-blog-cafe-and-news-results-scraper,vexaloom-labs/substack-publication-post-exporter,vexaloom-labs/yahoo-news-trending-category-and-keyword-feed,vexaloom-labs/yandex-news-story-clusters-across-russia,vexaloom-labs/us-senate-house-and-governor-roster-finder",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

Every run goes to your own Apify account, priced as listed on the Actor's Store page.
