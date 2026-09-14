# Safety Layers

Agentic storage is not just storage that an agent can write to.

It is storage **designed for autonomous agents**, and that requires safety layers.

Agents can make mistakes. They can hallucinate. They can misinterpret instructions. They can take actions that seem logical in isolation but are destructive in context.

So the storage layer needs built-in protection.

## Why safety matters

A human user with broad permissions is risky. An autonomous agent with broad permissions is even riskier, because it can act quickly and at scale.

The storage layer should not assume the agent always knows what it is doing.

## Three important safety layers

| Layer | What it does | Why it matters |
|---|---|---|
| Immutable versioning | Every write creates a new version instead of overwriting | Allows rollback and full audit trails |
| Sandboxing | Limits the agent to specific paths and operations | Prevents agents from acting outside their intended scope |
| Intent validation | Requires reasoning or justification before high-impact actions | Reduces accidental or malicious destructive actions |

## 1. Immutable versioning

With immutable versioning, writes do not overwrite old data.

Instead, every change creates a new version.

This means:

- the agent can never truly delete data
- data can be archived instead of destroyed
- every action leaves an audit trail
- any state can be restored

```mermaid
flowchart LR
  A["Version 1"] --> B["Version 2"]
  B --> C["Version 3"]
  C --> D["Version 4"]
  D --> Rollback["Rollback to any previous version"]
```

## Why this matters

If an agent accidentally corrupts a file or overwrites an important document, immutable versioning lets you recover.

It turns “I deleted it” into “I archived a new version.”

## 2. Sandboxing

Sandboxing means the agent operates inside a constrained environment.

It has access only to:

- specific directories
- specific buckets
- specific volumes
- specific operations

It does not get broad access to the whole storage system by default.

### Example

If an agent is supposed to manage application logs, it should not have access to:

- system binaries
- financial records
- production secrets
- unrelated application data

Sandboxing helps prevent the **confused deputy problem**, where an agent with broad permissions is tricked or misled into acting outside its intended scope.

```mermaid
flowchart TB
  Agent["Agent"]
  Allowed["Allowed scope: app logs"]
  Blocked["Blocked scope: system data, secrets, unrelated files"]
  Agent --> Allowed
  Agent -. "should not reach" .-> Blocked
```

## 3. Intent validation

Before a high-impact operation, the storage layer can require the agent to explain **why**.

For example:

- “Why should these files be deleted?”
- “Why should this configuration be changed?”
- “Why should this snapshot be promoted?”

Agentic AI systems are often good at generating reasoning chains. The storage layer can ask the agent to provide that reasoning, then verify it before proceeding.

### Example

An agent requests a deletion operation.

The storage layer asks:

> “Provide the reason for this deletion.”

The agent responds:

> “These files are older than 90 days and exceed the retention policy.”

The storage layer checks that claim against the policy.

If the claim is valid, the operation proceeds.

```mermaid
sequenceDiagram
  participant A as Agent
  participant S as Storage layer
  participant P as Policy / rules
  A->>S: Request high-impact operation
  S->>A: Ask for reasoning
  A-->>S: Files are older than 90 days per retention policy
  S->>P: Verify claim
  P-->>S: Claim is consistent
  S->>S: Apply immutable versioning
  S-->>A: Operation complete
```

## Overall safety flow

```mermaid
flowchart LR
  Req["Agent operation request"]
  Ver["Immutable versioning"]
  Sand["Sandboxing / permissions"]
  Intent["Intent validation"]
  Back["Storage backend"]
  Trail["Audit trail"]

  Req --> Ver --> Sand --> Intent --> Back --> Trail
```

## Key takeaway

Agentic storage should be built so that:

- agent mistakes are recoverable
- agent access is limited
- high-impact actions are justified
- every operation is auditable

In short:

> Give the agent persistent storage, but give the organization control, visibility, and rollback.

## Next

- [Glossary](Glossary.md)
- [Home](Home.md)