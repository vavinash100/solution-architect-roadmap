# MCP (Model Context Protocol)

> Information reflects December 2026. Latest stable MCP specification at that date: **2026-07-28** (stateless protocol). Many guides still describe the earlier handshake-based model; documents 02 and 04 explain the differences.

| # | Step | Document | Study time |
|---|---|---|---|
| 01 | 148 | [What is MCP](01-What-is-MCP.md) | 1.5 h |
| 02 | 149 | [Architecture: host, client, server](02-MCP-Architecture-Host-Client-Server.md) | 2 h |
| 03 | 150 | [Tools, resources, prompts](03-Tools-Resources-and-Prompts.md) | 2 h |
| 04 | 151 | [Transports and request flow](04-Transports-and-Request-Flow.md) | 3 h |
| 05 | 152 | [Building an MCP server](05-Building-an-MCP-Server.md) | 3 h |
| 06 | 153 | [MCP security](06-MCP-Security.md) | 3 h |
| 07 | 154 | [MCP clients, databases and integrations](07-MCP-Clients-Databases-and-Integrations.md) | 3 h |

Total about 17.5 hours. Follow the **Step** numbers: they come from the [learning path](../LEARNING-PATH.md), which moves between folders so that each topic builds on the last.

**Note:** older material shows `initialize` then `tools/list`; spec 2026-07-28 removed the required handshake and sessions, added `server/discover`, per-request `_meta`, and `Mcp-Method`/`Mcp-Name` headers. Azure API Management can expose REST APIs as MCP servers (tools only).

**Status:** Written 7 of 7. Diagrams are animated step by step: follow the numbers. Red means a failure or an attack.
