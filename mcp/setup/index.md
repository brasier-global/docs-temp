# MCP setup

One token, one URL, added to your assistant's configuration.

## 1. Create a token

Project → **Tokens** → **New token**, kind
**MCP**. Copy it once.

## 2. Add the server

{
 "mcpServers": {
 "brasier": {
 "url": "https://mcp.brasier.dev/v1",
 "headers": { "Authorization": "Bearer $BRASIER_MCP_TOKEN" }
 }
 }
}

## 3. Ask

Ask your assistant about health or recent failures. It will call the Brasier
tools it needs.

> Scope the tokenAn MCP token is limited to the project it was created in. Do not create one at organization scope unless the assistant genuinely needs every project.
