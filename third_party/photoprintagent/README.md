# PhotoPrintAgent

Cursor plugin that connects agents to [PhotoPrintAgent](https://photoprintagent.com) through PhotoPrintAgent's hosted [Model Context Protocol](https://modelcontextprotocol.io/) server.

Compare U.S. photo print prices, preview crops and track orders. Use saved photos or upload files with an HTTPS client. Review the photos, delivery address, total and terms before placing an order. Pay securely on PhotoPrintAgent.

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
| Photos & previews | Select saved photos or prepare an HTTPS upload, check processing status and preview crops |
| Quotes & orders | Quote delivery, place a buyer-approved order, look up saved orders and track status |
| Payment | Payment happens on PhotoPrintAgent's own checkout. Agents do not collect card details |

## Using photos in Cursor

For a saved photo, connect your account and use `list_photos`. For a local file, use a client that can securely send an authenticated HTTPS request. Direct attachment import with `import_photo` is available only for ChatGPT files.

1. Choose a product from `list_products`. For guest checkout, call `start_guest_checkout` once and keep the token private.
2. Call `create_upload` with the product ID and crop. This prepares the upload and returns the file limits and headers.
3. With the buyer’s permission, POST the raw image bytes to the returned `uploadUrl` on `https://photoprintagent.com`. Include the matching image `Content-Type`, the returned headers and the same guest or account credential as a bearer token. Keep credentials out of chat, URLs and logs.
4. Use the returned photo ID with `preview_print_item` and show the buyer the crop. If the client cannot transfer files securely, use an existing saved photo instead.

## Buyer approval and payment

Check `get_checkout_preferences` before collecting delivery details. With the buyer’s consent, call `quote_prints` and show the photos, delivery address and final total including shipping and tax. Get explicit approval of all three before calling `create_print_order`. If `setupTermsAccepted` is false, also obtain explicit agreement to the [current terms](https://photoprintagent.com/terms). Reconfirm any changes.

A zero-total order can start printing immediately. For a positive balance, give the buyer the private PhotoPrintAgent checkout link to pay. Never collect card details in chat. If the response is lost, use `lookup_order` or retry the identical request with the original idempotency key.

## Docs

- Website: https://photoprintagent.com
- MCP guide: https://photoprintagent.com/docs/mcp-narrow
- MCP server URL: https://photoprintagent.com/mcp-narrow

Logo is the official PhotoPrintAgent icon from https://photoprintagent.com/favicon.svg.

## License

MIT
