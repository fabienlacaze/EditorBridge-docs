# EditorBridge documentation

EditorBridge is an editor plugin for Unreal Engine 5.7 (Windows). An external program writes a JSON request in the project's
`Saved/EditorBridge/` folder; the editor runs it and writes the answer next to it.

| Page | Content |
|---|---|
| [Use with an AI assistant](AI-Assistants.md) | connect Claude Code, Claude Desktop, Cursor or Codex through the MCP server |
| [Getting Started](Getting-Started.md) | install, first request, a small Python client |
| [How it works](How-It-Works.md) | diagrams: parts, exchange, errors, command families |
| [Protocol](Protocol.md) | the files, the order of the exchange, the status codes |
| [Permissions](Permissions.md) | switching command families on and off |
| [Commands](Commands.md) | the 47 commands, each with its arguments and an example |
| [Using several Bridges](Several-Bridges.md) | working alongside the other Bridge plugins |
| [Troubleshooting](Troubleshooting.md) | common problems and questions |

Version 1.1.0. See the [changelog](../CHANGELOG.md).
