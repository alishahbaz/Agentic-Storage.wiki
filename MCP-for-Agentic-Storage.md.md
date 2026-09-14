# MCP for Agentic Storage

The **Model Context Protocol**, or **MCP**, is a standard that helps AI agents interact with external systems in a consistent way.

For agentic storage, MCP is useful because it gives agents a **uniform interface** to different storage systems.

## The problem before MCP

If every storage system has its own API, the agent has to deal with all of them separately.

You might have:

- object storage
- block storage
- NAS / file storage
- database storage
- backup systems

Each one may have:

- different APIs
- different data models
- different authentication
- different permissions
- different error behavior

That does not scale well.

```mermaid
flowchart TB
  Agent["AI Agent"]
  ObjAPI["Object storage API"]
  BlockAPI["Block storage API"]
  NASAPI["NAS / file API"]
  Obj["Object store"]
  Block["Block volumes"]
  NAS["File shares"]

  Agent --> ObjAPI --> Obj
  Agent --> BlockAPI --> Block
  Agent --> NASAPI --> NAS
```

## The MCP approach

With MCP, the agent talks to a standard protocol, not directly to a pile of custom storage APIs.

The architecture looks like this:

```mermaid
flowchart TB
  Host["MCP Host: AI application / agent"]
  Protocol["MCP protocol using JSON-RPC"]
  Server["MCP Storage Server"]
  Obj["Object storage"]
  Block["Block storage"]
  NAS["NAS / file storage"]

  Host --> Protocol --> Server
  Server --> Obj
  Server --> Block
  Server --> NAS
```

## Main parts

| Part | What it is |
|---|---|
| **MCP host** | The AI application or runtime where the agent runs |
| **MCP server** | The component that exposes storage capabilities through MCP |
| **MCP protocol** | The communication layer, commonly using JSON-RPC |
| **Storage backend** | The actual object, block, file, or other storage system |

The agent does not need to care whether the backend is object storage, block storage, or NAS. It interacts with the MCP server, and the MCP server handles the translation.

## MCP primitives: resources and tools

MCP servers expose capabilities through primitives. Two important ones are **resources** and **tools**.

### Resources

Resources are passive data objects.

Examples:

- file contents
- database records
- logs
- policy documents
- configuration files

When the agent needs context, it can request resources.

This is conceptually similar to RAG, but it is standardized through MCP.

### Tools

Tools are executable functions the agent can invoke.

Examples:

- `list_directory`
- `read_file`
- `write_file`
- `create_snapshot`
- `restore_version`
- `archive_object`
- `create_bucket`

The agent calls the tool. The MCP server translates that call into the correct backend operation.

## Example interaction

```mermaid
sequenceDiagram
  participant A as Agent
  participant M as MCP Storage Server
  participant S as Storage Backend
  A->>M: Request resource
  M->>S: Read file / record
  S-->>M: Data
  M-->>A: Resource content
  A->>M: Call tool, e.g. write_file
  M->>S: Translate to backend API
  S-->>M: Success
  M-->>A: Result
```

## Why this matters

MCP helps make agentic storage practical.

Without it, every agent integration can become custom code. With it, the agent can use a consistent interface across many storage systems.

## Key takeaway

> MCP gives agents a standard way to read and write storage without custom integration code for every backend.

## Next

- [Safety Layers](Safety-Layers.md)
- [Glossary](Glossary.md)