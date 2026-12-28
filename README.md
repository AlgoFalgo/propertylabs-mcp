# PropertyLabs MCP server

Look up public building permit records in US and Canadian cities from Claude, ChatGPT, Cursor or any other MCP client.

- **Address:** `https://propertylabs.org/mcp`
- **Transport:** Streamable HTTP
- **Cost:** free
- **Account or key:** none
- **Access:** read only

The server is hosted by [PropertyLabs](https://propertylabs.org), so there is nothing to install. This repository holds the documentation and registry details. It does not contain the server's source code.

## Tools

| Tool | What it does | Inputs |
| --- | --- | --- |
| `search_address_permits` | Permit count, date range, permit types and the three latest filings for an address | `address`, `city` |
| `get_public_permit` | One permit by its PropertyLabs ID | `canonical_id`, `city` |
| `search_company_activity` | Summary of permit activity that matches a developer, builder or contractor name in one city | `company`, `city` |
| `get_year_wrapped` | 2026 permit totals, busiest months, top areas and largest project for a city, Canada or the United States | `city` |

## Connect

**Claude (web or desktop):** open Settings, then Connectors, add a custom connector and paste `https://propertylabs.org/mcp`.

**Claude Code**

```sh
claude mcp add --transport http propertylabs https://propertylabs.org/mcp
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "propertylabs": { "url": "https://propertylabs.org/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "propertylabs": { "type": "http", "url": "https://propertylabs.org/mcp" }
  }
}
```

## Try asking

- How many building permits did Calgary issue in 2026, and what was the largest project?
- What permits are on file for a specific address in Edmonton?
- How active has a certain builder been in Austin?

## Know before you quote it

- Records come from each city's public permit data. Cities publish different permit types, so compare a city with its own past and not with other cities.
- A permit is permission to do work. It does not show that work started or finished.
- Results leave out applicant and contractor names on individual permits. Company searches return summaries only.
- PropertyLabs is still in development. Coverage and tools can change.

## Links

- [2026 Permit Wrapped](https://propertylabs.org/wrapped/2026): a year in review for 34 cities, with a CSV
- [PropertyLabs Research](https://propertylabs.org/resources)
- [Methodology](https://propertylabs.org/methodology)

Questions or a wrong record? Email hello@propertylabs.org or open an issue.
