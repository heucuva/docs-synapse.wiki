# API Reference

This section documents the public API exposed by the Synapse UE5 plugin.

## Modules

| Module | Type | Description |
|--------|------|-------------|
| `TOONSerializer` | Runtime | Fast, SIMD-accelerated text serialization format with reflection-based struct support |
| `Synapse` | Runtime | Core LLM integration: providers, subsystem, components, RAG, tool framework |
| `SynapseChat` | Runtime | Markdown/HTML rendering pipeline, chat UI widgets, think blocks, content renderers |
| `SynapseBuiltInTools` | Runtime | Pre-built tool implementations for common game operations |
| `SynapseEditor` | Editor | Editor Utility Widget for LLM chat, Blueprint visualization tools, provider settings |

## Categories

- [Components](API-‐-Synapse-‐-Components) — Actor components provided by Synapse
- [Interfaces](API-‐-Synapse-‐-Interfaces) — Blueprint and C++ interfaces
- [Events](API-‐-Synapse-‐-Events) — Event types and the event dispatch system

## C++ Namespace

All Synapse types live in the `Synapse` module. Include the primary header to access everything:

```cpp
#include "Synapse.h"
```