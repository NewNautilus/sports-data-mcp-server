[Sports Data Mcp Server](https://apify.com/alizarin_refrigerator-owner/sports-data-mcp-server?fpr=data)

# Sports Data MCP Server

62 MCP tools for sports data: NHL, MLB, NBA, NFL, NCAA, Premier League, and WWE. Includes teams, rosters, standings, player stats, schedules, game stats, injury reports, and more.

**BYOK (Bring Your Own Key)** -- you provide your own API credentials.

---

## Before You Start

This actor requires your own API credentials to fetch real data.

**Where to get your key:** Your Apify API token (optional, only needed for pay-per-event billing)

You can test with **Demo Mode** first (free, no key needed) to see the output format before committing.

---

## Quick Start

### Test with Demo Mode (free, no API key needed)

```
{
  "demoMode": true
}
```

### Run with real data

```
{
  "demoMode": false,
  "apifyToken": "YOUR_API_KEY_HERE",
  "footballDataApiKey": "YOUR_API_KEY_HERE",
  "tool": "nhl_standings"
}
```

---

## Input Parameters

| Parameter | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `apifyToken` | string | - | Yes* | Your Apify API token (optional, only needed for pay-per-event billing) |
| `footballDataApiKey` | string | - | Yes* | API key for Premier League data (free tier: 10 calls/min). Get one at football-data.org |
| `tool` | string | `"nhl_standings"` | Yes* | Which sports data tool to use |
| `toolInput` | object | - | No | Input parameters for the selected tool (see README for each tool's inputs) |
| `demoMode` | boolean | `true` | No | Run with sample data (no API calls, free to test) |
| `webhookUrl` | string | - | No | Optional webhook URL to receive results when the actor finishes |

*Required when Demo Mode is off.

---

## Pricing

This actor uses **pay-per-event** billing:

| Event | Description | Price |
| --- | --- | --- |
| Tool Execution | Each MCP tool execution for sports data | $0.05 |

**Demo mode is free** -- no charges for sample data.

---

## Troubleshooting

### "API key is required"

You have Demo Mode turned **off** but didn't provide an API key. Either:

- Turn Demo Mode **on** to test with sample data
- Add your API key in the input

### "API error 403" or "Unauthorized"

Your API key is invalid, expired, or doesn't have access to this specific API endpoint. Double-check your key and account permissions.

### "API error 429" or "Rate limit"

Too many requests. Wait a minute and try again, or reduce the number of items per run.

### No results or empty dataset

Check the run log for error messages. Common causes:

- Invalid input format (check the examples above)
- API key without proper permissions
- The target data doesn't exist or is too small to track

### How do I test without an API key?

Enable **Demo Mode** in the input. This returns realistic sample data so you can verify the output format works for your workflow.

---

**Built by John Rippy | [Actor Arsenal](https://actorarsenal.com)**