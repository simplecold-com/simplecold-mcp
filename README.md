# SimpleCold MCP server: email verification for AI assistants

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-simplecold-com-simplecold-mcp-950e398b/badge.svg)](https://www.tensorblock.co/mcp/servers/github-simplecold-com-simplecold-mcp-950e398b)

Verify email addresses from Claude, ChatGPT, Cursor, VS Code and any other MCP client. Every result says whether the address is **deliverable, risky or undeliverable**, with a reason code and a plain-English reason ("Mailbox not found", "Accept-all domain", "Possible typo. Did you mean jane@gmail.com?").

SimpleCold hosts the server, so you don't install or run anything. Point your assistant at this URL:

```
https://simplecold.com/api/v1/mcp
```

- **Transport:** Streamable HTTP, stateless.
- **Auth:** sign in with your SimpleCold account (OAuth, for custom connectors in Claude and ChatGPT), or send an API key as `Authorization: Bearer <key>`.
- **Free to try:** a test key (`sc_test_…`) returns sandbox results without using credits. New accounts also get 10 free credits for real checks.

## Tools

| Tool | What it does | Read-only |
|---|---|---|
| `verify_email` | Verify one address in real time. | No (uses 1 credit) |
| `verify_emails` | Verify up to 50 addresses in one call, results in the same order. | No (1 credit each) |
| `start_list_verification` | Start a background job from a public CSV URL (up to 50 MB) or up to 10,000 addresses. Returns a list id. | No (reserves credits) |
| `get_list_status` | Status and progress of a list. | Yes |
| `get_list_results` | Summary of a list plus one page of results, optionally filtered by deliverable, risky, undeliverable or pending. | Yes |
| `get_credit_balance` | Credits available, reserved and spent. | Yes |

No tool deletes or changes anything in your account. The server can't touch API keys, billing or team settings.

## Connect it

### Claude (claude.ai and Claude Desktop)

SimpleCold is in the [Claude Connectors Directory](https://claude.ai/directory/connectors/simplecold-email-verification): open it and select **Connect**. Or add it yourself:

1. **Settings → Connectors → Add custom connector.**
2. Name it `SimpleCold`, URL `https://simplecold.com/api/v1/mcp`. Leave the OAuth client fields empty.
3. Select **Connect**, sign in to SimpleCold and select **Allow**.

On Team and Enterprise plans, an owner adds it under **Organization settings → Connectors** first.

### ChatGPT

With developer mode on (**Settings → Apps & Connectors → Advanced settings → Developer mode**), open **Settings → Apps & Connectors → Create**, enter `https://simplecold.com/api/v1/mcp`, choose **OAuth**, then sign in to SimpleCold and select **Allow**.

### Claude Code

```bash
claude mcp add --transport http simplecold https://simplecold.com/api/v1/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

### Cursor

Add to `~/.cursor/mcp.json` ([example](examples/cursor-mcp.json)):

```json
{
  "mcpServers": {
    "simplecold": {
      "url": "https://simplecold.com/api/v1/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### VS Code

Add to `.vscode/mcp.json` ([example](examples/vscode-mcp.json)). VS Code asks for the key the first time and stores it securely.

### Claude Desktop with an API key

Use the `mcp-remote` bridge ([example](examples/claude_desktop_config.json)). Needs Node.js 18 or later.

### OpenAI Responses API

```python
from openai import OpenAI

client = OpenAI()
response = client.responses.create(
    model="gpt-5.5",
    tools=[{
        "type": "mcp",
        "server_label": "simplecold",
        "server_url": "https://simplecold.com/api/v1/mcp",
        "headers": {"Authorization": "Bearer YOUR_API_KEY"},
        "require_approval": "never",
    }],
    input="Is jane.doe@example.com deliverable?",
)
print(response.output_text)
```

## Things to ask your assistant

- "Is jane.doe@acme.com a real address?"
- "Verify these 30 leads and tell me which ones to drop."
- "Here's a link to my CSV export. Clean the list and give me only the deliverable rows."
- "Why did these three addresses come back risky?"
- "How many SimpleCold credits do I have left?"

## Results

Each result has a `category` (`deliverable`, `risky`, `undeliverable`, or `pending` while a slow mail server is still answering), a `status` reason code and a `statusMessage`. A `processing` result can be collected by calling `verify_email` again within 30 minutes, at no extra charge. The full list of reason codes is in the [docs](https://simplecold.com/dashboard/docs/terminology).

## Pricing

One credit per address. Pay as you go from $7 for 1,000 credits, down to $0.00125 per address at volume, or monthly plans from $9. See [simplecold.com/pricing](https://simplecold.com/pricing).

## Links

- Website: [simplecold.com](https://simplecold.com)
- MCP docs: [simplecold.com/dashboard/docs/mcp](https://simplecold.com/dashboard/docs/mcp)
- REST API docs: [simplecold.com/dashboard/docs](https://simplecold.com/dashboard/docs)
- Official MCP Registry: `com.simplecold/email-verification`
- Privacy policy: [simplecold.com/privacy](https://simplecold.com/privacy)
- Support: support@simplecold.com

This repository holds the connection details and examples for the hosted server. The server itself runs on SimpleCold's infrastructure. MIT licensed.
