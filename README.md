# Meta Reva MCP server

[Meta Reva](https://metareva.com/en/) connects a company's WhatsApp line to the ERP, accounting or e-commerce software it already uses. This repository documents its public MCP server, which gives AI assistants up-to-date information about the product. It does not give access to any customer's data.

- Endpoint: `https://metareva.com/mcp` (Streamable HTTP, no sign-in)
- Registry name: `com.metareva/metareva`
- Languages: Turkish and English

## Connect

```json
{
  "mcpServers": {
    "metareva": {
      "type": "http",
      "url": "https://metareva.com/mcp"
    }
  }
}
```

## Tools

| Tool | What it does |
| --- | --- |
| `get_company_info` | What Meta Reva does, and contact details |
| `list_features` | The main jobs it handles on WhatsApp |
| `list_industries` | Industries served, with page links |
| `search_integrations` | Checks whether a given software is on the integration list |
| `get_faq` | Common questions about setup, pricing and security |
| `request_callback` | Asks the team to call back; needs the person's permission |

## Links

- Website: https://metareva.com
- Integrations: https://metareva.com/en/integrations/
- Contact: info@metareva.com
