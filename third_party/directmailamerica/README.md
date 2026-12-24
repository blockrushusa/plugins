# DirectMailAmerica

Cursor plugin that connects agents to [DirectMailAmerica](https://directmailamerica.com) through DirectMailAmerica's hosted [Model Context Protocol](https://modelcontextprotocol.io/) server at `https://directmailamerica.com/api/mcp`.

Print and mail USPS letters, Certified Mail and postcards, run Email to Letter and Email to Postcard, and track orders.

## Install

1. Open **Cursor Settings → Plugins**.
2. Search for **DirectMailAmerica**.
3. Click **Install**, then connect your DirectMailAmerica workspace when prompted (OAuth).

Or run `/add-plugin directmailamerica` in chat.

## MCP

```json
{
  "mcpServers": {
    "directmailamerica": {
      "type": "http",
      "url": "https://directmailamerica.com/api/mcp"
    }
  }
}
```

Auth is DirectMailAmerica's OAuth Connect flow with PKCE. The plugin does not include an API key, client secret, or Bearer header. Cursor prompts for DirectMailAmerica sign-in when account tools are used. Public discovery, catalog, and standard pricing tools work without signing in. Call `get_connection_status` to see whether the connection is authenticated, which workspace and environment it represents, and which permissions were granted. Staging (`lbl_test_`) workspaces never buy postage.

## Before you connect

You need a DirectMailAmerica workspace for mailing, order history, billing, Email to Letter, and Email to Postcard. Quotes, previews, and catalog lookups can run before sign-in. Mailing spends workspace credits or an authorized payment and cannot be undone.

## What agents can do

| Area | Capabilities |
| --- | --- |
| Quotes, previews and catalog | Standard price quotes, product catalog, letter and product previews, and saved quotes |
| Mailing (paid, approval required) | Send letters, Certified Mail, and postcards only after the user approves the exact preview, addresses, and price |
| Addresses, cover sheets, artwork | List, save, and validate addresses; manage cover sheets; generate and convert postcard artwork |
| Email to Letter | Inbox, rules, budgets, letterheads, previews, and approve or reject pending letters |
| Email to Postcard | Postcard inbox, rules, artwork, quotes, and review before mailing |
| Status and billing | Job list and details, letter status, documents, credits, and billing history |
| Workspace | Workspace settings and webhook settings (secrets are never returned over MCP) |

The hosted runtime is the source of truth for tool names and schemas.

## Notes

- Mailing is real, costs money, and cannot be undone. Agents should mail only after the user has explicitly approved the exact preview, addresses, and price, and should ask again if anything changes.
- Email to Letter and Email to Postcard rules default to approval mode. Automatic sending needs the user's explicit consent.
- Public tools cannot read workspace history, inbox, balance, or jobs.

## Docs

- Agents page: https://directmailamerica.com/agents
- MCP docs: https://directmailamerica.com/docs/mcp
- Server URL: https://directmailamerica.com/api/mcp
- Support: support@directmailamerica.com

Logo is DirectMailAmerica's official mark.

## License

MIT
