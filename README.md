# json_rpc_server_v1
V1 of my MCP &amp; AI engineering learning journey. A JSON-RPC tool server built from scratch in Python to understand request/response handling, dynamic tool registration, tool discovery, dispatching, error handling, and automated testing—the foundation for building a production-grade MCP system.
# 🚀 V1 — JSON-RPC Tool Server

**Part of my MCP & AI Engineering Learning Journey**

This is **Version 1** of my journey toward building a production-grade **MCP and AI engineering platform**.

Instead of immediately using an MCP SDK or framework, I'm starting from the fundamentals and progressively building the system myself. V1 focuses on understanding **JSON-RPC, tool registration, request dispatching, error handling, and automated testing**.

---

## 🎯 What I'm Learning

The main goal of V1 is to understand what happens underneath a tool-based AI system.

```text
Client
   │
   │ JSON-RPC Request
   ▼
Request Handler
   │
   ▼
Tool Registry
   │
   ▼
Tool Execution
   │
   ▼
JSON-RPC Response
```

The concepts learned here will later become the foundation for understanding **MCP servers and AI agents**.

---

# 🧠 Concepts Covered

### JSON-RPC

Understanding the basic structure of RPC communication:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {}
}
```

### Tool Registry

Tools are registered dynamically rather than hardcoded into the request handler.

```python
registry.register("add", add)
```

### Dynamic Dispatch

The server receives a tool name and dynamically finds the corresponding function:

```text
"add"
  ↓
Tool Registry
  ↓
add()
```

### Error Handling

The server handles cases such as:

* Unknown tools
* Unknown methods
* Division by zero
* Tool execution failures

### Automated Testing

The implementation includes automated tests using Python's `unittest` framework.

---

# 🛠️ Tools Implemented

V1 currently contains four simple tools:

| Tool         | Purpose              |
| ------------ | -------------------- |
| `add()`      | Add two numbers      |
| `subtract()` | Subtract two numbers |
| `multiply()` | Multiply two numbers |
| `divide()`   | Divide two numbers   |

---

# 📁 Project Structure

```text
json_rpc_server/
│
├── server.py
├── registry.py
├── tools.py
├── protocol.py
│
└── tests/
    ├── __init__.py
    └── test_server.py
```

### `tools.py`

Contains the actual calculator functions.

### `registry.py`

Manages dynamic tool registration and lookup.

### `server.py`

Handles JSON-RPC requests, dispatches methods, executes tools, and generates responses.

### `protocol.py`

Reserved for the protocol abstraction that will be developed in a later version.

### `tests/`

Contains automated tests for the implementation.

---

# 🧪 Testing

V1 currently contains **5 automated tests**.

Run them with:

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

Current result:

```text
test_add ... ok
test_division_by_zero ... ok
test_list_tools ... ok
test_multiply ... ok
test_unknown_tool ... ok

----------------------------------------------------------------------
Ran 5 tests

OK
```

---

# 🔄 Example Request Flow

A tool call such as:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "add",
    "arguments": {
      "a": 10,
      "b": 20
    }
  }
}
```

is processed as:

```text
JSON-RPC Request
       ↓
Read method
       ↓
Identify tool
       ↓
Tool Registry
       ↓
Find add()
       ↓
Execute add(10, 20)
       ↓
Generate response
       ↓
Return 30
```

---

# 💡 Why Start From Scratch?

Modern AI frameworks can hide many of the underlying concepts.

By implementing a simplified version myself first, I can understand:

```text
Protocol
   ↓
Request
   ↓
Dispatcher
   ↓
Tool Registry
   ↓
Tool Execution
   ↓
Response
```

This provides a foundation for understanding how more sophisticated systems such as **MCP servers and AI agents** work.

---

# 🚧 Current Limitations

V1 is intentionally simple.

It does **not** yet include:

* Actual MCP implementation
* MCP SDK
* Network transport
* Authentication
* Authorization
* Database integration
* AI agents
* RAG
* Redis
* Distributed workers
* Observability
* Cloud deployment

These will be explored progressively in later versions.

---

# 📈 Learning Journey

The project will evolve through progressively more complex versions:

```text
V1
JSON-RPC Tool Server
      ↓
V2
Clean Architecture
      ↓
V3
Network Communication
      ↓
V4
MCP Server
      ↓
V5
MCP Client
      ↓
V6
AI Agent
      ↓
V7+
Databases / RAG / Security /
Distributed Systems / Observability
```

Each version is designed to introduce a new engineering concept while building on the previous version.

---

# 🎯 V1 Status

**Status: ✅ Complete**

This version successfully implements the basic **request → dispatch → tool → response** workflow with automated testing.

> **Next:** Refactor the architecture and introduce proper protocol handling and validation in V2.

---

## 👨‍💻 Learning Philosophy

This project follows a **builder-first learning approach**:

```text
Learn
  ↓
Build
  ↓
Break
  ↓
Debug
  ↓
Understand
  ↓
Refactor
  ↓
Build something better
```

The goal isn't just to finish a project.

The goal is to understand **why the system works, how it fails, and how to engineer it properly.**
