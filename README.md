<img src="logo.png" alt="Outfia logo" width="96" />

# Outfia MCP Server

Remote [Model Context Protocol](https://modelcontextprotocol.io) server for **[Outfia](https://www.outfia.io)**, an online AI clothes changer and virtual try-on. Ask Claude, ChatGPT, Cursor or any other MCP app to try real clothes on a photo, change an outfit or haircut, make ghost mannequin product shots, rate an outfit, or style looks from clothes you own.

- **Website:** https://www.outfia.io
- **Setup guide:** https://www.outfia.io/mcp
- **Endpoint (Streamable HTTP, OAuth 2.1):** `https://api.outfia.io/mcp`
- **Pricing:** https://www.outfia.io/pricing (free credits every day, credit packs from $2.99 that never expire)

This is a hosted server. There is nothing to install and no API key: your assistant opens the browser once so you can sign in and approve access. This repository holds the connection details only.

## Connect

### Claude, ChatGPT and other apps

Add a custom connector (remote MCP server) with this address and choose OAuth if asked:

```text
https://api.outfia.io/mcp
```

One-click links for Claude and Cursor are on [outfia.io/mcp](https://www.outfia.io/mcp).

### Claude Code

```bash
claude mcp add --transport http --scope user outfia https://api.outfia.io/mcp
```

Then type `/mcp`, pick `outfia` and sign in.

### Codex CLI

```bash
codex mcp add outfia --url https://api.outfia.io/mcp
codex mcp login outfia
```

### Config file

```json
{
  "mcpServers": {
    "outfia": {
      "type": "http",
      "url": "https://api.outfia.io/mcp"
    }
  }
}
```

## Tools

Tools that make pictures return the price first and start only when called again with `confirm: true`. Failed runs are refunded.

| Tool | What it does |
| --- | --- |
| `try_on` | Dress a person or a ready-made model in up to 3 real garments from photos |
| `change_outfit` | 14 outfit styles with colors and backgrounds |
| `change_hairstyle` | New haircut, hair color or beard with the same face |
| `ghost_mannequin` | Flat-lay or hanger photo to ghost mannequin product shot |
| `edit_photo` | Any other change, described in your own words |
| `rate_outfit` | Scores for color, proportion, fit and occasion, plus one fix (free, daily limit) |
| `suggest_outfits` | Complete looks from up to 4 photos of your clothes (free, daily limit) |
| `draw_looks` | Draw those looks on you or on an AI model |
| `remove_watermark` | Clean copy of a free result |
| `check_jobs` | Progress, links and previews of the pictures |
| `list_styles` | Every style, model, haircut and option, with prices |
| `upload_photo` | Upload a photo from your device |
| `list_creations` | Your pictures from the last 7 days |
| `get_credits` | Balance, free runs left today and credit packs |
| `list_credit_history` | What your credits were spent on |

## Example prompts

- "Here is my photo and a link to a dress I'm thinking of buying. Show me wearing it."
- "Style this gingham top three ways for a weekend in Lisbon, then draw the look I like best."
- "Turn these flat-lay photos into ghost mannequin shots on white, and tell me the price first."
- "Rate this outfit for a job interview."

## Privacy

Photos and results are deleted after 24 hours and are never used to train AI models. Use photos of yourself or of adults who agreed. Outfia does not remove clothing or make revealing images. You can disconnect an assistant at any time in your [account settings](https://www.outfia.io/settings/connections).

## Support

support@outfia.io

## License

MIT, for the contents of this repository.
