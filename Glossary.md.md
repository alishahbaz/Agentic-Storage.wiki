# Glossary

## Agentic storage

Persistent storage designed for autonomous AI agents. It stores agent work products and supports safe, auditable, recoverable access.

## Agent

An autonomous AI system that can take actions, use tools, and complete tasks beyond simple question-and-answer chat.

## LLM

**Large Language Model.** The model that generates language and powers many AI agents.

## Context window

The temporary working memory of an LLM session. It is fast but limited and does not persist after the session ends.

## Stateless

Having no built-in memory between sessions. An LLM does not automatically remember previous work unless external systems provide that memory.

## RAG

**Retrieval-Augmented Generation.** A pattern where relevant information is retrieved from an external source and added to the model’s context before generation.

## Vector database

A database optimized for storing and searching embeddings, which represent data in a numerical, semantic form.

## MCP

**Model Context Protocol.** A standard protocol that allows AI agents to interact with external tools and systems in a consistent way.

## MCP host

The AI application or runtime where the agent runs and where MCP connections are managed.

## MCP server

The component that exposes capabilities, such as storage functions, through MCP.

## JSON-RPC

A lightweight remote procedure call protocol often used for MCP communication.

## Resource

In MCP, a passive data object that can be read or requested, such as a file, record, or document.

## Tool

In MCP, an executable function that the agent can invoke, such as `write_file`, `list_directory`, or `create_snapshot`.

## Object storage

A storage model that stores data as objects, often accessed through APIs. Examples include S3-compatible systems.

## Block storage

A storage model that presents raw block devices to a system, often used for databases and performance-sensitive workloads.

## NAS

**Network Attached Storage.** A file-level storage system shared over a network.

## Immutable versioning

A storage pattern where writes create new versions instead of overwriting existing data, enabling rollback and auditability.

## Sandboxing

Limiting an agent’s access to specific directories, buckets, volumes, and operations.

## Intent validation

Requiring an agent to provide and justify a reason before a high-impact storage operation is allowed.

## Confused deputy problem

A security problem where a component with broad permissions is tricked or misled into acting outside its intended scope.

## Audit trail

A complete record of actions taken, including what happened, when it happened, and often why it happened.
