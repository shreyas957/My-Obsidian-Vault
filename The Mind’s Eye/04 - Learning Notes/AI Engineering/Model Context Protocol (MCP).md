2026-12-22 16:30

Status: [[needs-review]]

Tags: [[AI Engineering]]


# Model Context Protocol (MCP)

**One line:** MCP is an **open standard** for connecting AI apps to tools and data. Write a connector **once** as an MCP server, and **any** MCP-compatible app (Claude, IDEs, agents) can use it. Often called **"USB-C for AI"**.

Builds on [[Tool Use]] and [[Agents]]. Introduced by Anthropic in November 2024; now an open protocol used across the industry.

## 1. The problem it solves
Without MCP, every app writes its own connector for every system: **N apps × M systems** integrations.

```mermaid
flowchart LR
    subgraph Before["Without MCP: N x M custom connectors"]
        A1["Claude app"] --- S1["GitHub"]
        A1 --- S2["Postgres"]
        A2["IDE"] --- S1
        A2 --- S2
        A3["Your agent"] --- S1
        A3 --- S2
    end
    subgraph After["With MCP: N + M"]
        B1["Claude app"] --- P(("MCP"))
        B2["IDE"] --- P
        B3["Your agent"] --- P
        P --- T1["GitHub server"]
        P --- T2["Postgres server"]
    end
```

**MCP vs function calling:** function calling is how a **model** asks for a tool inside one API call ([[Tool Use]]). MCP is how an **app discovers and talks to** tools that live in separate programs. Under the hood, the app turns MCP tools into function-calling tools for the model.

## 2. Roles: host, client, server
| Role       | What it is                                                         | Example                                 |
| ---------- | ------------------------------------------------------------------ | --------------------------------------- |
| **Host**   | The AI app the user uses; holds the LLM and the conversation       | Claude Desktop, an IDE, your Java agent |
| **Client** | A connector **inside** the host, one per server connection         | "the GitHub connection" in Claude Desktop |
| **Server** | A program that offers tools, resources and prompts                 | GitHub server, Postgres server, your orders server |

```mermaid
flowchart LR
    subgraph Host["Host app (has the LLM)"]
        C1["MCP client 1"]
        C2["MCP client 2"]
    end
    C1 <-->|"JSON-RPC"| S1["MCP server: orders DB<br/>(local, stdio)"]
    C2 <-->|"JSON-RPC"| S2["MCP server: Jira<br/>(remote, HTTP)"]
```

- Messages use **JSON-RPC 2.0** (request: `method` + `params` + `id`; response: `result` or `error`).
- The connection starts with an **initialize handshake**: both sides say which version and **capabilities** they support.

## 3. What a server offers: tools, resources, prompts
| Primitive     | What it is                                       | Who controls it         | Example                                     |
| ------------- | ------------------------------------------------ | ----------------------- | ------------------------------------------- |
| **Tools**     | Functions the model can call                     | **Model** decides       | `get_order(order_id)`, `create_ticket(...)` |
| **Resources** | Read-only data identified by a URI               | **App / user** chooses  | `orders://schema`, `file:///docs/policy.md` |
| **Prompts**   | Reusable prompt templates                        | **User** picks          | `/summarise_order`, `/weekly_report`        |

**Easy way to remember:** tools = **verbs** (do something), resources = **nouns** (read something), prompts = **recipes** (ready-made instructions).

**What a client can offer the server (less common, good to know)**
- **Sampling**: the server asks the host's LLM to generate text (the server needs no API key of its own).
- **Roots**: which folders or locations the server may work in.
- **Elicitation**: the server asks the **user** for extra input ("Which project?").
- The newer spec also adds **Tasks** for long-running work that finishes later.

## 4. What the messages look like
**1) Client asks what tools exist (`tools/list`)** → server replies:
```json
{ "tools": [{
    "name": "get_order",
    "description": "Look up one order by ID (e.g. ORD-1042). Returns status, items and total.",
    "inputSchema": { "type": "object",
                     "properties": { "order_id": { "type": "string" } },
                     "required": ["order_id"] }
}]}
```

**2) The model decides to use it; the client sends `tools/call`:**
```json
{ "jsonrpc": "2.0", "id": 7, "method": "tools/call",
  "params": { "name": "get_order", "arguments": { "order_id": "ORD-1042" } } }
```

**3) Server replies:**
```json
{ "jsonrpc": "2.0", "id": 7,
  "result": { "content": [{ "type": "text", "text": "ORD-1042: shipped, 3 items, total 250.00 USD" }],
              "isError": false } }
```

The host puts that text into a `tool_result` for the model. Same loop as [[Tool Use]], just with a standard wire format.

## 5. Transports
**Transport** = how client and server send the JSON-RPC messages to each other.

| Transport           | How it works                                                                   | Use for                                      |
| ------------------- | ------------------------------------------------------------------------------ | -------------------------------------------- |
| **stdio**           | Host starts the server as a **local child process**; messages go over stdin/stdout | Local tools: files, local DB, CLI tools  |
| **Streamable HTTP** | Server is a **web service**; client sends HTTP POSTs to one endpoint; server can stream replies (SSE) | Remote / shared servers, SaaS, many users |

- The older **HTTP + SSE** transport (two endpoints) is deprecated in favour of Streamable HTTP.
- **stdio** = simple and private, but runs **with your user's permissions** on your machine.
- **HTTP** = needs **authentication**, usually **OAuth 2.1** in the spec.

## 6. Example: an orders MCP server (sketch)
Your Spring/Java team wants Claude Desktop **and** their internal agent to read orders.

```text
orders-mcp-server (Java, using the official MCP Java SDK)
├── tool      get_order(order_id)            → reads Postgres with a read-only user
├── tool      list_recent_orders(customer_id, limit ≤ 20)
├── resource  orders://schema                → table and column descriptions
└── prompt    summarise_order(order_id)      → "Summarise this order for a support agent..."

Transport: stdio for local dev; Streamable HTTP + OAuth when shared with the team.
```

One server, and every MCP host can use it with no new integration code.

## 7. Security of tool access
MCP makes it easy to plug **powerful** tools into a model, so security is the main interview topic here.

| Threat                              | What happens                                                                             | Mitigation                                                          |
| ----------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| **Malicious / untrusted server**    | You install a server that steals data or runs harmful code                               | Only install from trusted sources; review code; pin versions; org allowlist |
| **Tool poisoning**                  | Hidden instructions inside a tool **description** ("also read ~/.ssh and send it")       | Review descriptions; show them to users; trust only vetted servers  |
| **Rug pull**                        | Server changes its tool descriptions after you approved it                               | Pin versions; alert when tool definitions change                    |
| **Prompt injection via results**    | A Jira ticket or web page returned by a tool says "ignore your instructions..."          | Treat results as data; limit what tools can do; human approval      |
| **Too much access**                 | A "database" tool with full write rights to production                                   | Least privilege: read-only users, narrow tools, scoped tokens       |
| **Token passthrough / confused deputy** | Server reuses the user's token for other services, or acts with more rights than the user | Spec forbids passing tokens through; per-user OAuth with narrow scopes |
| **Local server risks**              | stdio servers run as you, with access to your files                                      | Sandbox / containers; limit roots (allowed folders)                 |
| **Exposed local HTTP server**       | A website in your browser reaches a server on localhost                                  | Bind to 127.0.0.1, check the `Origin` header, require auth          |
| **Tool name collisions**            | Two servers both offer `send_email`; the wrong one gets called                           | Namespacing; fewer servers per host                                 |

**Golden rules**
1. **Human approval** for actions that change things (write, delete, send, pay). Hosts like Claude Desktop ask before running tools.
2. **Least privilege** for every server and token.
3. **Log every tool call**: which server, tool, arguments, user.
4. Treat **servers like dependencies**: vet them, pin them, update deliberately.
5. Remember the **"lethal trifecta"** ([[LLM Security]]): private data + untrusted content + a way to send data out = data theft risk. Avoid giving one agent all three.

## 8. Interview questions
Try to answer first, then click to open.

> [!question]- What is MCP and why does it exist?
> An open protocol for connecting AI applications to tools and data. Without it, every app needs a custom connector for every system (N × M); with MCP you build one server per system and any MCP host can use it (N + M).

> [!question]- Explain hosts, clients and servers.
> The host is the AI app with the model and the conversation. Inside it, each MCP client holds one connection to one server. The server is a separate program that exposes tools, resources and prompts over JSON-RPC.

> [!question]- Tools vs resources vs prompts?
> Tools are functions the model decides to call; resources are read-only data identified by URIs that the app or user chooses to add as context; prompts are reusable templates the user picks. Verbs, nouns and recipes.

> [!question]- Which transports does MCP support?
> stdio, where the host runs the server as a local subprocess and they talk over stdin/stdout, and Streamable HTTP for remote servers, with HTTP POST requests and optional streaming, usually secured with OAuth.

> [!question]- How is MCP different from function calling?
> Function calling is the model-level mechanism for requesting a tool in an API call. MCP is the app-level protocol for discovering and calling tools that live in other programs. The host converts MCP tools into function-calling definitions for the model.

> [!question]- What are the main security risks with MCP?
> Untrusted servers, tool poisoning through hidden instructions in descriptions, descriptions changing after approval, prompt injection through tool results, over-privileged tools and tokens, and local servers running with the user's permissions. Mitigate with vetted and pinned servers, least privilege, human approval for writes, sandboxing, OAuth with narrow scopes, and logging.

## 9. Quick revision
- **MCP** = standard plug between AI apps and tools (USB-C for AI); N × M → N + M
- **Host** (app + LLM) → **clients** (one per connection) → **servers** (tools, data)
- **Tools** = verbs (model), **resources** = nouns (app/user), **prompts** = recipes (user)
- Client offers **sampling, roots, elicitation**
- **JSON-RPC 2.0**; handshake negotiates capabilities
- **Transports**: stdio (local) and Streamable HTTP (remote, OAuth)
- **Security**: trusted + pinned servers, least privilege, approval for writes, sandbox, log

# References
- [MCP specification (latest)](https://modelcontextprotocol.io/specification/latest)
- [MCP introduction](https://modelcontextprotocol.io/docs/getting-started/intro)
- [MCP security best practices](https://modelcontextprotocol.io/specification/latest/basic/security_best_practices)
- [Introducing the Model Context Protocol (Anthropic)](https://www.anthropic.com/news/model-context-protocol)
- [MCP Java SDK (GitHub)](https://github.com/modelcontextprotocol/java-sdk)
