# PhotoPrintAgent

Cursor plugin that connects agents to [PhotoPrintAgent](https://photoprintagent.com) through PhotoPrintAgent's hosted [Model Context Protocol](https://modelcontextprotocol.io/) server.

Order photo prints from PhotoPrintAgent with U.S. home delivery. Browse the live catalog with prices and shipping, upload photos, check crops in a print preview, estimate prices, and prepare a guest order for the buyer to approve. Payment happens on PhotoPrintAgent's own checkout, and orders can be tracked afterward.

## Install

In Cursor, open **Settings -> Plugins**, search for **PhotoPrintAgent**, and click **Install**. You can also run `/add-plugin photoprintagent`.

Guest checkout is the default. Catalog browsing and prices need no account. A guest session is created only when starting an order. OAuth is optional for linking an existing PhotoPrintAgent account.

## MCP

```json
{
  "mcpServers": {
    "photoprintagent": {
      "type": "http",
      "url": "https://photoprintagent.com/mcp-narrow"
    }
  }
}
```

Public catalog discovery and price estimates need no credential. When a buyer starts an order, the agent starts a guest session and keeps the returned guest token private. OAuth is optional and uses PKCE (S256) when linking an existing account. There is no client ID or API key to configure for guest checkout.

## What agents can do

| Area | Capabilities |
| --- | --- |
| Catalog & prices | Browse the live catalog with unit prices and configured U.S. shipping, and estimate print and shipping charges |
| Photos & previews | Upload or import photos, check processing status, list saved photos, and review crops in a print preview |
| Quotes & orders | Prepare a guest quote, create an order after the buyer approves, look up saved orders, and track status |
| Payment | Payment happens on PhotoPrintAgent's own checkout. Agents do not collect card details |

## Docs

- Website: https://photoprintagent.com
- MCP guide: https://photoprintagent.com/docs/mcp-narrow
- MCP server URL: https://photoprintagent.com/mcp-narrow

Logo is the official PhotoPrintAgent icon from https://photoprintagent.com/favicon.svg.

## License

MIT
