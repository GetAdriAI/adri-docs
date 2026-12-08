---
title: Third-party MCP tool changes
description: Review a third-party MCP tool whose definition changed before agents may use it again.
---

# Third-party MCP tool changes

A third-party MCP server can change what a tool does, or what its description tells the model, while the tool's name stays the same. A rule written for the old tool would then keep allowing the new one. Adri guards against that:

- **The first time Adri sees a tool, it remembers its definition** (name, description and inputs).
- **If the definition later changes, agents can't see or use the tool** until a policy manager accepts the change. The agent is told the tool is waiting for review.
- If your policy **holds new tools** (**More settings › A new third-party MCP tool**, or the SAP transport governance template), new tools wait for review too.

This covers MCP servers registered in the project and local MCP servers in VS Code.

> In every screenshot, the red box shows where to focus.

## Review a change

Go to **Project settings › Agent Actions › MCP tool changes**. Each waiting tool shows the old and new definition side by side.

- **Accept** remembers the new definition, and agents may use the tool again.
- **Block** keeps it away from agents.

![No MCP tool changes waiting](/img/agent-actions/mcp-tool-changes/1.png)

Accepting and blocking are recorded in the audit trail.
