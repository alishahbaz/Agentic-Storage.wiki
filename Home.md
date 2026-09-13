# Home

**Agentic storage** is persistent, agent-aware storage for autonomous AI systems.

It gives AI agents a durable place to store work products, state, artifacts, logs, and knowledge, while protecting the organization with safety controls.

## Big picture

```mermaid
flowchart TB
  Agent["AI Agent"]
  Context["Context window (temporary)"]
  RAG["RAG / vector database (read input)"]
  MCP["MCP storage interface"]
  Safety["Safety layers"]
  Storage["Agentic storage backend"]
  Audit["Audit trail / versions"]

  Agent --> Context
  RAG -->|"retrieved context"| Agent
  Agent -->|"work product"| MCP
  MCP --> Safety
  Safety --> Storage
  Storage --> Audit
```

## Core idea

- LLM context windows are temporary.
- Agents produce outputs that must persist.
- RAG helps agents read context, but it does not solve durable output.
- MCP provides a standard interface to storage.
- Safety layers make agent-written storage trustworthy.

## Where to start

1. [What is Agentic Storage?](What-is-Agentic-Storage.md)
2. [Why Do We Need Agentic Storage?](Why-Do-We-Need-Agentic-Storage.md)
3. [RAG and Its Limits](RAG-Limits.md)
4. [MCP for Agentic Storage](MCP-for-Agentic-Storage.md)
5. [Safety Layers](Safety-Layers.md)
6. [Glossary](Glossary.md)

## Page index

| Page | Purpose |
|---|---|
| [What is Agentic Storage?](What-is-Agentic-Storage.md) | Defines agentic storage and explains the basic idea |
| [Why Do We Need Agentic Storage?](Why-Do-We-Need-Agentic-Storage.md) | Explains the stateless LLM problem and the output persistence problem |
| [RAG and Its Limits](RAG-Limits.md) | Shows how RAG helps and why RAG alone is not enough |
| [MCP for Agentic Storage](MCP-for-Agentic-Storage.md) | Explains MCP as a standard interface between agents and storage systems |
| [Safety Layers](Safety-Layers.md) | Covers immutable versioning, sandboxing, and intent validation |
| [Glossary](Glossary.md) | Key terms explained simply |