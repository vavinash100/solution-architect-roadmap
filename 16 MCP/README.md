# MCP (Model Context Protocol): learning path

> Information reflects December 2026. Latest stable MCP specification at that date: **2026-07-28** (stateless protocol). The 7 source cards describe the earlier handshake-based model; documents 02 and 04 explain the differences.

| # | Document | Source card | Study time |
|---|---|---|---|
| 01 | [What is MCP](01-What-is-MCP.md) | what is MCP | 1.5 h |
| 02 | [Architecture: host, client, server](02-MCP-Architecture-Host-Client-Server.md) | architecture | 2 h |
| 03 | [Tools, resources, prompts](03-Tools-Resources-and-Prompts.md) | what servers expose | 2 h |
| 04 | [Transports and request flow](04-Transports-and-Request-Flow.md) | transports, request flow | 3 h |
| 05 | [Building an MCP server](05-Building-an-MCP-Server.md) | building | 3 h |
| 06 | [MCP security](06-MCP-Security.md) | security | 3 h |
| 07 | [MCP clients, databases and integrations](07-MCP-Clients-Databases-and-Integrations.md) | your `MCP.pdf` notes (AI Learning Notes) | 3 h |

Total about 17.5 hours. Related: [AI Security](../15%20AI%20Security/README.md), [API Design 07](../06%20API%20Design/07-REST-vs-GraphQL-vs-gRPC.md).

**Source differences:** cards show `initialize` then `tools/list`; spec 2026-07-28 removed the required handshake and sessions, added `server/discover`, per-request `_meta`, and `Mcp-Method`/`Mcp-Name` headers. Azure API Management can expose REST APIs as MCP servers (tools only).

**Status:** Written 7 of 7. Diagrams are animated step by step: follow the numbers. Red means a failure or an attack.
