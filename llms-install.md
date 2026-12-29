# Installing the pug.li MCP server

pug.li is a hosted (remote) MCP server. There is nothing to clone, build or run.

1. Add a remote MCP server with this URL, over Streamable HTTP: `https://pug.li/mcp`
2. On first use, the client opens a browser. The user signs in to pug.li and approves access.
3. Example config:

```json
{
  "mcpServers": {
    "pugli": {
      "type": "http",
      "url": "https://pug.li/mcp"
    }
  }
}
```

4. Check that it works by calling `list_links`.

If the client can't open a browser, ask the user to make an API key at https://app.pug.li/agent and send it as `Authorization: Bearer <key>`. Never print the key or commit it.

The user needs a pug.li account. Accounts are open by invite: https://pug.li
