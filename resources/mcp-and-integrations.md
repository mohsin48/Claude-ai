# MCP and Integrations

The Model Context Protocol (MCP) is an open protocol for connecting AI applications with external tools and data sources.

## Start here

- [MCP official website](https://modelcontextprotocol.io/)
- [MCP documentation](https://modelcontextprotocol.io/docs)
- [MCP specification](https://modelcontextprotocol.io/specification)
- [MCP servers repository](https://github.com/modelcontextprotocol/servers)
- [Anthropic: Introducing MCP](https://www.anthropic.com/news/model-context-protocol)
- [Claude Help Center](https://support.claude.com/)

## Before connecting a server

- Check who maintains the server and whether its source code is available.
- Understand which files, accounts, or services it can access.
- Grant the minimum permissions required.
- Avoid untrusted servers and never share secrets unnecessarily.
- Review tool calls and outputs, especially when they can change external data.
- Remove integrations you no longer use.

## Build with MCP

Read the [MCP documentation](https://modelcontextprotocol.io/docs) and [specification](https://modelcontextprotocol.io/specification) for implementation details. Check the official SDK and server repositories linked from the MCP documentation for current language support and examples.