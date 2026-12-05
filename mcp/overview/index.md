# MCP overview

Let an assistant you already use read your Brasier data through the Model Context Protocol.

MCP is how an external assistant — an editor, a chat client, an agent — reads
your Brasier data without you copying numbers into a prompt.

## Three steps

- Create an MCP token in a project.

- Add the connection URL to your assistant.

- Ask it about health and recent failures.

## What it exposes

- Health

- Incidents

- Findings

- History

- Next steps

> Read-only by designThe MCP server exposes reads. It does not execute actions; those stay in the dashboard and the Copilot, where approval and receipts exist.
