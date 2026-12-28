<div align="center">

# Context7 MCP Client

### Asynchronous MCP Server Integration using FastMCP

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastMCP](https://img.shields.io/badge/FastMCP-009688?style=for-the-badge)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-121212?style=for-the-badge)
![Context7](https://img.shields.io/badge/Context7-7C3AED?style=for-the-badge)
![AsyncIO](https://img.shields.io/badge/AsyncIO-00599C?style=for-the-badge)

An asynchronous Python client for discovering and executing MCP tools through STDIO and HTTP transports.

</div>

---

## 📌 Overview

This project demonstrates the integration of existing Model Context Protocol (MCP) servers using the FastMCP framework.

It enables Python applications to communicate with the Context7 MCP Server, discover available tools, execute asynchronous requests, and retrieve up-to-date technical documentation and code examples.

The project explores two communication mechanisms, STDIO for local server interaction and Streamable HTTP for remote server communication.

## 🎯 Objectives

- Establish connections with existing MCP servers.
- Implement STDIO and HTTP transports.
- Perform asynchronous client-server communication.
- Discover available MCP tools dynamically.
- Execute tools using structured input parameters.
- Retrieve library documentation through Context7.
- Understand MCP client-server architecture.

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| Dual Transport Support | Supports STDIO and Streamable HTTP |
| Asynchronous Execution | Uses Python asyncio for non-blocking requests |
| Dynamic Tool Discovery | Retrieves available tools and input schemas |
| Tool Execution | Invokes MCP tools with structured arguments |
| Documentation Retrieval | Fetches relevant technical documentation |
| Context7 Integration | Accesses library documentation and code examples |
| Session Management | Manages MCP connection lifecycles |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["User / Python Application"]
    B["FastMCP Client"]
    C{"Transport Selection"}
    D["STDIO Transport"]
    E["Streamable HTTP Transport"]
    F["Local Context7 MCP Server"]
    G["Remote Context7 MCP Server"]
    H["Context7 Documentation Service"]
    I["Documentation and Code Examples"]

    A --> B
    B --> C
    C -->|Local| D
    C -->|Remote| E
    D <-->|Standard Input / Output| F
    E <-->|HTTPS| G
    F <--> H
    G <--> H
    B --> I

    style A fill:#1e293b,color:#ffffff,stroke:#334155
    style B fill:#2563eb,color:#ffffff,stroke:#1d4ed8
    style C fill:#7c3aed,color:#ffffff,stroke:#6d28d9
    style D fill:#0891b2,color:#ffffff
    style E fill:#0891b2,color:#ffffff
    style F fill:#059669,color:#ffffff
    style G fill:#059669,color:#ffffff
    style H fill:#ea580c,color:#ffffff
    style I fill:#16a34a,color:#ffffff
```

### Architecture Components

| Component | Responsibility |
|-----------|----------------|
| Python Application | Initiates documentation requests |
| FastMCP Client | Manages MCP communication and sessions |
| Transport Layer | Handles communication between client and server |
| MCP Server | Exposes tools and processes requests |
| Context7 Service | Retrieves relevant documentation |
| Response Layer | Returns documentation and code examples |

---

## ⚙️ Technology Stack

| Technology | Purpose |
|------------|---------|
| Python | Core programming language |
| FastMCP | MCP client implementation |
| AsyncIO | Asynchronous programming |
| MCP | Standardized tool communication |
| Context7 | Documentation retrieval |
| STDIO | Local process communication |
| Streamable HTTP | Remote server communication |
| Node.js | Local Context7 server runtime |
| JSON-RPC | MCP message exchange |

---

## 🔄 Application Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Initialize FastMCP Client]
    B --> C[Configure Transport]
    C --> D[Establish MCP Connection]
    D --> E[Discover Available Tools]
    E --> F[Resolve Library ID]
    F --> G[Select Matching Library]
    G --> H[Query Documentation]
    H --> I[Receive Tool Response]
    I --> J[Display Documentation]
    J --> K[Close MCP Session]
    K --> L([End])

    style A fill:#16a34a,color:#ffffff
    style L fill:#dc2626,color:#ffffff
    style B fill:#2563eb,color:#ffffff
    style E fill:#7c3aed,color:#ffffff
    style H fill:#7c3aed,color:#ffffff
    style J fill:#059669,color:#ffffff
```

---

## 🔁 Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant C as FastMCP Client
    participant S as Context7 MCP Server
    participant D as Documentation Service

    U->>C: Submit library query
    C->>S: Initialize MCP session
    S-->>C: Server capabilities
    C->>S: List available tools
    S-->>C: Tool definitions
    C->>S: Resolve library ID
    S->>D: Search libraries
    D-->>S: Matching libraries
    S-->>C: Library IDs
    C->>S: Query documentation
    S->>D: Retrieve relevant content
    D-->>S: Documentation and examples
    S-->>C: Tool response
    C-->>U: Display results
```

---

## 🌐 Transport Comparison

| Parameter | STDIO | Streamable HTTP |
|-----------|-------|-----------------|
| Communication | Standard input/output | HTTP/HTTPS |
| Server Location | Local subprocess | Remote or local endpoint |
| Process Management | Client-managed | Independently managed |
| Local Node.js Requirement | Yes, for Context7 via npx | No |
| Connection Method | Process pipes | Network requests |
| Primary Use Case | Local development | Remote integration |
| Internet for Context7 | Required | Required |

---

## 🛠️ Installation

### Prerequisites

- Python 3.10 or above
- pip
- Node.js and npm for STDIO
- Internet connection

### 1. Create a Virtual Environment

```bash
python -m venv venv
```

### 2. Activate the Virtual Environment

**Windows**

```bash
venv\Scripts\activate
```

**macOS / Linux**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install fastmcp
```

### 4. Verify Node.js Installation

```bash
node --version
npm --version
npx --version
```

---

## 🔌 MCP Server Configuration

### STDIO Transport

The STDIO transport launches the Context7 MCP server as a local subprocess.

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": [
        "-y",
        "@upstash/context7-mcp"
      ]
    }
  }
}
```

### HTTP Transport

The HTTP transport connects directly to the hosted Context7 MCP server.

```json
{
  "mcpServers": {
    "context7": {
      "url": "https://mcp.context7.com/mcp"
    }
  }
}
```

---

## 🧰 Available Context7 Tools

### 1. Resolve Library ID

**Tool:** `resolve-library-id`

Converts a library name into a Context7-compatible library identifier.

**Example Input**

```json
{
  "libraryName": "FastAPI",
  "query": "How to create a REST API using FastAPI?"
}
```

### 2. Query Documentation

**Tool:** `query-docs`

Retrieves relevant documentation and code examples using a selected library ID.

**Example Input**

```json
{
  "libraryId": "/fastapi/fastapi",
  "query": "How to create a REST API using FastAPI?"
}
```

Tool names and parameters may vary depending on the server version. Use tool discovery to verify the available schemas.

---

## 📊 Expected Results

| Operation | Expected Result |
|-----------|-----------------|
| MCP Initialization | Connection established |
| STDIO Connection | Local server initialized |
| HTTP Connection | Remote server connected |
| Tool Discovery | Available tools retrieved |
| Library Resolution | Matching library IDs returned |
| Documentation Query | Relevant documentation retrieved |
| Session Closure | Resources released |

---

## 💡 Use Cases

- AI-powered coding assistants
- Automated documentation retrieval
- LLM tool integration
- AI agent development
- Developer productivity tools
- Retrieval-augmented generation pipelines
- Intelligent development environments

---

## 🚀 Future Enhancements

- [ ] Integration with multiple MCP servers
- [ ] LLM-based automatic tool selection
- [ ] Authentication and API key management
- [ ] Response caching
- [ ] Retry and timeout handling
- [ ] Streamlit-based interactive dashboard
- [ ] Transport latency benchmarking
- [ ] Docker-based deployment
- [ ] Integration with LangChain and LangGraph

---

## 📚 Learning Outcomes

- Understanding Model Context Protocol architecture.
- Implementing asynchronous communication in Python.
- Configuring multiple MCP transport mechanisms.
- Discovering and invoking external tools.
- Integrating documentation services with AI applications.

---

## 📖 References

- [Model Context Protocol](https://modelcontextprotocol.io/)
- [FastMCP Documentation](https://gofastmcp.com/)
- [Context7 GitHub Repository](https://github.com/upstash/context7)
- [Python AsyncIO](https://docs.python.org/3/library/asyncio.html)

---

## 👨‍💻 Author

Anuksha K
M.tech Data Science 
B.tech Artificial Intelligence & Data Science

---

<div align="center">

**Built with Python, FastMCP and Context7**

</div>
