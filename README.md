# Extractivio MCP
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-gjarrosson-extractivio-mcp-9eb4816d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-gjarrosson-extractivio-mcp-9eb4816d)


Extractivio is a hosted [Model Context Protocol](https://modelcontextprotocol.io) server that converts text-based PDF bank and credit card statements into structured transactions. Each transaction includes an ISO date, a description, a signed amount (negative means money out), and a running balance, plus a per-row check that previous balance plus amount equals the printed balance. Clients can also validate OFX, QFX or QBO text, list conversions stored in the account, and read the account's monthly page usage. Scanned PDFs without a text layer are not supported.

This repository is documentation only. It does not contain product source code. The server runs at the endpoint below; there is no local package to install.

## Endpoint

| | |
| --- | --- |
| URL | `https://www.extractivio.com/api/mcp` |
| Transport | Streamable HTTP. Send JSON-RPC as `POST` with `Content-Type: application/json` and `Accept: application/json, text/event-stream`. |
| Discovery | `initialize` and `tools/list` do not require a key. |
| Tool calls | `tools/call` and `resources/read` require an API key. |

Full product documentation: [Hosted MCP server](https://www.extractivio.com/docs/mcp). A walkthrough for Claude Code, Cursor and VS Code is in the [MCP guide](https://www.extractivio.com/en/guides/mcp-server-pdf-bank-statements).

## Authentication

Send the key as a request header:

```
Authorization: Bearer ex_your_key
```

Create a key in your Extractivio account:

1. Sign in at [https://www.extractivio.com/login](https://www.extractivio.com/login).
2. Open [https://www.extractivio.com/account](https://www.extractivio.com/account) and choose **Create API key**.
3. Copy the key. It starts with `ex_` and is shown only once.

Treat the key like a password. Do not put a real key in a public repository, in client-side code, or in a prompt that is logged. An account can have up to 10 active keys. If a key is lost, revoke it and create a new one.

`initialize` and `tools/list` work without a key and return no account data. Calling a tool without a valid key returns HTTP 401.

## Client setup

Every client needs the same three things: the endpoint `https://www.extractivio.com/api/mcp`, the Streamable HTTP transport, and the header `Authorization: Bearer ex_your_key`. Only the place you enter them differs. Replace `ex_your_key` with your key, and do not commit a file that contains a real key.

Copy-paste configs are also in [`examples/`](examples/).

### Claude (custom connector)

Claude Desktop adds a remote server as a **custom connector** in the app settings, not in a JSON file. This server uses a header-based API key.

1. Enter a name, for example `extractivio`.
2. Enter `https://www.extractivio.com/api/mcp` as the remote MCP server URL.
3. Choose the option that lets you set request headers (not a sign-in flow).
4. Add a header named `Authorization` with the value `Bearer ex_your_key`.

If the form does not accept a custom header, the connector can still list the four tools, but tool calls return 401 because they need the key.

For Claude Code:

```bash
claude mcp add --transport http extractivio https://www.extractivio.com/api/mcp \
  --header "Authorization: Bearer ex_your_key"
```

### Cursor (`mcp.json`)

Add the server to Cursor's MCP configuration file (`mcp.json`):

```json
{
  "mcpServers": {
    "extractivio": {
      "url": "https://www.extractivio.com/api/mcp",
      "headers": { "Authorization": "Bearer ex_your_key" }
    }
  }
}
```

See also [`examples/cursor.mcp.json`](examples/cursor.mcp.json).

### Cline

Open the MCP settings JSON from Cline's MCP Servers panel. Set `"type": "streamableHttp"` explicitly; without it Cline uses its older SSE transport, which this server does not offer.

```json
{
  "mcpServers": {
    "extractivio": {
      "type": "streamableHttp",
      "url": "https://www.extractivio.com/api/mcp",
      "headers": { "Authorization": "Bearer ex_your_key" },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

See also [`examples/cline.mcp.json`](examples/cline.mcp.json).

### VS Code (`.vscode/mcp.json`)

Create `.vscode/mcp.json` in your workspace. VS Code prompts for the key when the server starts, so the file itself holds no secret:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "extractivio-api-key",
      "description": "Extractivio API key (starts with ex_)",
      "password": true
    }
  ],
  "servers": {
    "extractivio": {
      "type": "http",
      "url": "https://www.extractivio.com/api/mcp",
      "headers": {
        "Authorization": "Bearer ${input:extractivio-api-key}"
      }
    }
  }
}
```

See also [`examples/vscode.mcp.json`](examples/vscode.mcp.json).

The [hosted MCP docs](https://www.extractivio.com/docs/mcp) also show a workspace-root `.mcp.json` that reads the key from an `EXTRACTIVIO_KEY` environment variable.

## Tools

These names, titles, descriptions and parameters were read from an unauthenticated `tools/list` on the live endpoint.

| Tool | Title | Description | Parameters |
| --- | --- | --- | --- |
| `convert_statement` | Convert a PDF bank statement | Extracts the transactions from a text-based PDF bank or credit card statement. Returns date (ISO), description, signed amount (negative = money out) and running balance for each transaction, plus a balance check (rows where previous balance + amount equals the printed balance). Provide the PDF as `file_url` (a public https link) or `file_base64`. Scanned PDFs without a text layer are not supported. Each call uses monthly quota, counted in pages. | `file_url` (string): public https URL of the PDF. `file_base64` (string): PDF bytes, base64-encoded. `filename` (string): original file name, used for stored results. `format` (string, default `json`): `json`, `csv`, `xero`, `qbo`, `ofx`, `qfx`, `qif`, or `iif`. `date_order` (string): `dmy` or `mdy`; omit to auto-detect. `bank` (string): optional bank slug (for example `chase`). `store` (boolean, default `false`): keep the result so `list_conversions` can return it. IIF only: `account` (string), `offset` (string), `account_type` (`bank` or `ccard`). Provide `file_url` or `file_base64`. |
| `validate_ofx` | Validate an OFX, QFX or QBO file | Checks the text of an OFX, QFX or QBO file for problems that make QuickBooks, Quicken or other accounting software reject it: missing bank ID, invalid dates or amounts, duplicate transaction IDs, missing balance. Does not use quota. | `content` (string, required): full text of the file. `filename` (string): file name including extension (`.qbo`, `.qfx` or `.ofx`); the extension decides which rules apply. |
| `list_conversions` | List stored conversions | Lists results kept in the account, newest first: conversions made with `store=true`. Email import is coming soon. | `limit` (integer, 1–50, default 10). `include_transactions` (boolean, default `false`): include every transaction, not just the summary. |
| `get_usage` | Get API usage | Pages used and included this calendar month for the account behind the API key. | None. |

Prefer `file_url` over `file_base64`. To check a connection without spending quota, call `get_usage` or `validate_ofx`.

A sample statement you can use for a first conversion:

`https://www.extractivio.com/benchmark/us-debit-credit-balance.pdf`

For United States statements, pass `date_order` as `mdy`.

API and MCP conversions are processed on Extractivio's servers. If the file must stay on the user's computer, use the [website converter](https://www.extractivio.com/en) instead, which reads text-based PDFs in the browser.

## Plans and limits

Confirmed on [Pricing](https://www.extractivio.com/pricing), [Authentication](https://www.extractivio.com/docs/authentication), and [Limits](https://www.extractivio.com/docs/limits). Quota is shared by the REST API and the hosted MCP server, counted in PDF pages, and resets on the first day of each calendar month, UTC.

| Plan | Pages per month | Formats |
| --- | --- | --- |
| Free | 30 | `json` and `csv` |
| Pro | 500 | `json`, `csv`, `xero`, `qbo`, `ofx`, `qfx`, `qif`, `iif` |
| Business | 5,000 | Same formats as Pro |

Other confirmed limits: 60 requests per minute per account (REST and MCP combined); 15 MB file size; one file per request; up to 10 API keys per account. The website converter needs no key and uses no quota. Current prices are on the [pricing page](https://www.extractivio.com/pricing).

A request for a format that is not on the plan returns 403 `format_unavailable`.

## Privacy and support

- Product: [https://www.extractivio.com](https://www.extractivio.com)
- MCP docs: [https://www.extractivio.com/docs/mcp](https://www.extractivio.com/docs/mcp)
- Privacy (English): [https://www.extractivio.com/en/privacy](https://www.extractivio.com/en/privacy)
- Privacy (French): [https://www.extractivio.com/fr/confidentialite](https://www.extractivio.com/fr/confidentialite)
- Terms: [https://www.extractivio.com/en/terms](https://www.extractivio.com/en/terms)
- Support: [https://www.extractivio.com/support](https://www.extractivio.com/support)
- Help: [https://www.extractivio.com/en/help](https://www.extractivio.com/en/help)
- Email: [contact@extractivio.com](mailto:contact@extractivio.com)

Do not send real bank statements to support. Describe the layout, or send a statement with the figures changed.

## License

The documentation in this repository is licensed under [CC BY 4.0](LICENSE).
