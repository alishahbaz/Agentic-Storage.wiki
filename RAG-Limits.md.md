# RAG and Its Limits

**RAG** stands for **Retrieval-Augmented Generation**.

RAG is a common way to connect an LLM to external knowledge, such as documents, policies, or historical data.

It is very useful. But RAG alone is not enough for agentic storage.

## What RAG does well

RAG helps with the **input problem**.

It allows an agent to:

- query a vector database
- perform semantic search
- retrieve relevant documents
- place useful context into the model’s context window
- generate a better response based on that context

```mermaid
flowchart LR
  Agent["Agent"]
  VectorDB["Vector DB / documents / policies"]
  Context["Context window"]
  Output["Generated response"]
  Artifact["Work product: script, playbook, change"]
  Store["Durable storage"]

  Agent -->|"semantic query"| VectorDB
  VectorDB -->|"relevant context"| Context
  Context --> Agent
  Agent --> Output
  Output --> Artifact
  Artifact -->|"RAG alone does not persist this"| Store
```

## Why RAG is not enough

RAG is fundamentally a **read-only** pattern from the agent’s perspective.

It helps the agent get information in, but it does not solve what happens when the agent produces information out.

If the agent writes:

- a Python script
- a remediation playbook
- an incident report
- a configuration change
- a workflow state file

RAG does not tell us where that work product should be durably stored.

## The gap

RAG solves:

> “How does the agent get relevant context?”

Agentic storage also needs to solve:

> “Where does the agent put the work it creates?”
>
> “How is that work protected?”
>
> “How can we audit or roll back agent actions?”

## Simple comparison

| Capability | RAG | Agentic storage |
|---|---|---|
| Retrieves documents | Yes | Often yes |
| Provides semantic search | Yes | Often yes |
| Helps agent generate better answers | Yes | Yes, if integrated |
| Stores agent output durably | No, not by itself | Yes |
| Supports rollback | Not inherently | Can, with immutable versioning |
| Supports audit trails | Not inherently | Can, with versioning and logging |
| Defines how agent writes work products | No | Yes |

## Key takeaway

RAG is important, but it is only one piece.

> RAG helps the agent read.  
> Agentic storage helps the agent write, persist, and be accountable.

## Next

- [MCP for Agentic Storage](MCP-for-Agentic-Storage.md)
- [Safety Layers](Safety-Layers.md)
