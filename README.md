# Project ATOM MCP plugins

Local Mac integrations for the Project ATOM apps Jotley, Inkspring, OpenTalon, Textley, and Glimmer. Each app plugin includes the app’s skill and configuration for its local MCP server. Install the corresponding Mac app and enable MCP access before configuring the plugin.

| App | Plugin | Setup |
|---|---|---|
| Jotley | `protomota-jotley-mcp` | [Jotley setup](https://jotley.ai/mcp) |
| Inkspring | `protomota-inkspring-mcp` | [Inkspring setup](plugins/inkspring-mcp/README.md) |
| OpenTalon | `protomota-opentalon-mcp` | [OpenTalon setup](plugins/opentalon-mcp/README.md) |
| Textley | `protomota-textley-mcp` | [Textley setup](https://textley.ai/mcp/#claude-code) |
| Glimmer | `protomota-glimmer-mcp` | [Glimmer setup](https://www.glimmertoday.com/mcp#claude-code) |

In Claude Code, add this marketplace with `/plugin marketplace add projectatomai/mcp`, then install the plugin you want. For example, run `/plugin install protomota-jotley-mcp@protomota-mcp`. Follow the plugin’s README to enter the connection values shown in your Mac app.

Each MCP server runs inside its respective app. Check [the Project ATOM app directory](https://projectatom.ai/apps) for Mac availability and [the app skills](https://github.com/projectatomai/skills). Start with a read-only request and use a disposable item for your first write. Turn MCP access off in the app to revoke its connection.

The plugin files and skills here are public domain (Unlicense). See each app’s own terms for the app itself.
