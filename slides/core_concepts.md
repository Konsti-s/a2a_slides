## Core A2A Concepts

**Some key building blocks defined in A2A:**

* 🎴 [**Agent Cards & Discovery**](https://a2a-protocol.org/latest/specification/#57-sample-agent-card) - Self-description at `.well-known/agent.json`
  * Agents advertise capabilities, skills, and supported content types
  * Clients discover what an agent can do before connecting
  
* 📋 [**Tasks**](https://a2a-protocol.org/latest/specification/#61-task-object) - Stateful, long-running operations
  * Unlike MCP's stateless tool calls, tasks track progress through states
  * Context persists across multiple turns of interaction
  
* 💌 [**Messages**](https://a2a-protocol.org/latest/specification/#64-message-object) - Rich, multi-modal communication
  * Text, links, binary, structured data - agents negotiate compatible formats

> Tasks enable true conversation, not just function calls
>
> Built on [JSON-RPC](https://www.jsonrpc.org/specification) 2.0 over HTTPS