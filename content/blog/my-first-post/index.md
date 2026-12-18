---
title: 'How MCP Works'
date: 2026-11-30T18:07:39Z
draft: false
description: 'An overview of how the MCP system operates.'
noindex: false
featured: false
pinned: false
# comments: false
series:
#  -
categories:
  - Technology
tags:
  - MCP
images:
#  -
# menu:
#   main:
#     weight: 100
#     params:
#       icon:
#         vendor: bs
#         name: book
#         color: '#e24d0e'
---

MCP works as a client-server protocol that lets an LLM client discover and call tools exposed by MCP servers. The client and server communicate over a transport layer using JSON-RPC messages.

<!--more-->

Components of the MCP system include the client, the server, and the transport layer that facilitates communication between them. The client can query the server for available tools and invoke them as needed. The server, on the other hand, registers the tools it exposes and handles incoming requests from clients. The transport layer ensures reliable message delivery and proper sequencing of JSON-RPC messages between the client and server.

![A diagram of the MCP client, server and transport layer](mcp-diagram.png)

---

## A request, step by step

> [!NOTE]
> MCP messages use JSON-RPC 2.0, so every request has a method name and an id.

> [!TIP]
> Start with one tool on the server, and add more once the first one works.

> [!WARNING]
> A server can run commands on your computer. Only connect to servers you trust.

This is what a client sends to ask a server which tools it has:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list"
}
```

The same flow as your picture, but drawn from text:

```mermaid
flowchart TD
    accTitle: How an MCP request travels
    accDescr: The user asks the MCP client. The client sends JSON-RPC through the transport, stdio or SSE, to the MCP server, which answers with tools, resources and prompts. The client gives this context to the language model, and its response goes back to the user.
    User -->|Query| Client[MCP Client]
    Client -->|JSON-RPC| Transport
    Transport -->|stdio / SSE| Server[MCP Server]
    Server -->|Tools / Resources / Prompts| Client
    Client -->|Context| LLM
    LLM -->|Response| User
```
