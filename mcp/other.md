# Other: MCP setup for Vexaloom Labs Actors

5 Vexaloom Labs Actors list uncategorised tools as their main topic, across 5 websites. Each URL below loads a set of them into Apify's hosted MCP server.

[Back to the README](../README.md)

| Site | Actor | Returns | Tool name |
| --- | --- | --- | --- |
| **Adoptable** | [Adoptable Pet Finder: RescueGroups, Petfinder & Puppies](https://apify.com/vexaloom-labs/rescuegroups-org-adoptable-pet-finder-by-zip) | Returns source, recordType, name and 6 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/rescuegroups-org-adoptable-pet-finder-by-zip/) | `vexaloom-labs/rescuegroups-org-adoptable-pet-finder-by-zip` |
| **NHTSA** | [NHTSA VIN Decoder, Vehicle Specs & MPG Lookup](https://apify.com/vexaloom-labs/nhtsa-vin-decoder-and-vehicle-model-lookup) | Returns make, model, modelYear and 18 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/nhtsa-vin-decoder-and-vehicle-model-lookup/) | `vexaloom-labs/nhtsa-vin-decoder-and-vehicle-model-lookup` |
| **Scholarly** | [Scholarly Papers Search: OpenAlex, Semantic Scholar & More](https://apify.com/vexaloom-labs/openalex-citation-and-open-access-works-explorer) | Returns source, title, publicationYear and 7 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/openalex-citation-and-open-access-works-explorer/) | `vexaloom-labs/openalex-citation-and-open-access-works-explorer` |
| **Ticketmaster** | [Ticketmaster, TicketWeb, Eventbrite & Vivid Seats Events](https://apify.com/vexaloom-labs/ticketmaster-us-event-and-on-sale-date-finder) | Returns Source, Type, Event and 8 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/ticketmaster-us-event-and-on-sale-date-finder/) | `vexaloom-labs/ticketmaster-us-event-and-on-sale-date-finder` |
| **WebMD** | [WebMD, Drugs.com & DailyMed Drug and Health Info Lookup](https://apify.com/vexaloom-labs/webmd-health-condition-and-drug-information) | Returns source, recordType, name and 21 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://asimkhaniqbal.github.io/apify-actor-examples/actors/webmd-health-condition-and-drug-information/) | `vexaloom-labs/webmd-health-condition-and-drug-information` |

## Ready-made server URLs

Every Actor on this page:

```text
https://mcp.apify.com?tools=vexaloom-labs/rescuegroups-org-adoptable-pet-finder-by-zip,vexaloom-labs/nhtsa-vin-decoder-and-vehicle-model-lookup,vexaloom-labs/openalex-citation-and-open-access-works-explorer,vexaloom-labs/ticketmaster-us-event-and-on-sale-date-finder,vexaloom-labs/webmd-health-condition-and-drug-information
```

For a single Actor, put its tool name from the table after `https://mcp.apify.com?tools=`; for several, separate the names with commas.

## Add the URL to your client

### Claude (claude.ai and Claude Desktop)

**Settings > Connectors > Add custom connector**, paste the URL, then log in to Apify when Claude prompts you. Works on claude.ai and in Claude Desktop.

### Claude Code

```bash
claude mcp add apify "https://mcp.apify.com?tools=vexaloom-labs/rescuegroups-org-adoptable-pet-finder-by-zip,vexaloom-labs/nhtsa-vin-decoder-and-vehicle-model-lookup,vexaloom-labs/openalex-citation-and-open-access-works-explorer,vexaloom-labs/ticketmaster-us-event-and-on-sale-date-finder,vexaloom-labs/webmd-health-condition-and-drug-information" -t http
```

Claude Code opens the Apify sign-in page the first time it uses the server.

### Cursor

Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project) and sign in with Apify when Cursor asks:

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com?tools=vexaloom-labs/rescuegroups-org-adoptable-pet-finder-by-zip,vexaloom-labs/nhtsa-vin-decoder-and-vehicle-model-lookup,vexaloom-labs/openalex-citation-and-open-access-works-explorer,vexaloom-labs/ticketmaster-us-event-and-on-sale-date-finder,vexaloom-labs/webmd-health-condition-and-drug-information"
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
      "url": "https://mcp.apify.com?tools=vexaloom-labs/rescuegroups-org-adoptable-pet-finder-by-zip,vexaloom-labs/nhtsa-vin-decoder-and-vehicle-model-lookup,vexaloom-labs/openalex-citation-and-open-access-works-explorer,vexaloom-labs/ticketmaster-us-event-and-on-sale-date-finder,vexaloom-labs/webmd-health-condition-and-drug-information",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

Every run goes to your own Apify account, priced as listed on the Actor's Store page.
