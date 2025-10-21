**TOTD:**

- explore how web apps can be integrated with AI tools
- learn about Model Context Protocol (MCP)
- implement simple MCP server

## Terms and theory

> The Model Context Protocol (MCP) is an open protocol that enables seamless integration between LLM applications and external data sources and tools. Whether you're building an AI-powered IDE, enhancing a chat interface, or creating custom AI workflows, MCP provides a standardized way to connect LLMs with the context they need.

MCP is a high level protocol created by Antropic (company behind Claude). It is built upon [JSON-RPC protocol](https://www.jsonrpc.org/specification) and it can use following transport layers:

* [stdio](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports#stdio) (standard input/output) - Used for local MCP servers
* [streamable HTTP](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports#streamable-http) - Used for remote MCP servers

In the context of web apps, only streamable HTTP transport is applicable. It uses HTTP POST and GET requests, optionally making use of [Server-Sent Events](https://en.wikipedia.org/wiki/Server-sent_events) (SSE) to stream multiple server messages. All requests must be sent to one path, usually `/mcp`.

Servers offer any of the following capabilities to clients:

* tools - Functions for the AI model to execute
* resources - Context and data, for the user or the AI model to use
* prompts - Templated messages and workflows for users

### Tools

- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) -  Visual testing tool for MCP servers
- [Java SDK](https://github.com/modelcontextprotocol/java-sdk) & [Spring AI](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-server-boot-starter-docs.html)
- [Claude](https://claude.ai)

## Sources

- https://modelcontextprotocol.io/specification/2025-06-18
- https://spring.io/blog/2025/09/16/spring-ai-mcp-intro-blog#advanced-server-features
- https://docs.spring.io/spring-ai/reference/1.1/api/mcp/mcp-streamable-http-server-boot-starter-docs.html#_usage_examples
- https://modelcontextprotocol.io/docs/develop/connect-remote-servers#connecting-to-a-remote-mcp-server
- https://developers.cloudflare.com/agents/guides/test-remote-mcp-server/#connect-your-remote-mcp-server-to-claude-desktop-via-a-local-proxy
