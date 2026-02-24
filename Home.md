# Synapse — LLM Integration for Unreal Engine

Synapse is a comprehensive plugin for integrating Large Language Models into Unreal Engine games. It provides a config-driven provider system, streaming chat UI, tool/function calling, RAG (Retrieval-Augmented Generation), markdown rendering, and a custom SIMD-accelerated serialization format.

## Modules

| Module | Type | Description |
|--------|------|-------------|
| `TOONSerializer` | Runtime | Fast, SIMD-accelerated text serialization format with reflection-based struct support |
| `Synapse` | Runtime | Core LLM integration: providers, subsystem, components, RAG, tool framework |
| `SynapseChat` | Runtime | Markdown/HTML rendering pipeline, chat UI widgets, think blocks, content renderers |
| `SynapseBuiltInTools` | Runtime | Pre-built tool implementations for common game operations |
| `SynapseEditor` | Editor | Editor Utility Widget for LLM chat, Blueprint visualization tools, provider settings |

## Documentation

- [LLM Integration](LLM-Integration) — Core subsystem, quick start, threading, components, streaming
- [Providers](Providers) — Provider configuration (OpenAI, Claude, Ollama, LM Studio, Docker Model Runner, vLLM, Custom)
- [Docker Model Runner](Docker-Model-Runner) — Local and scalable server deployment guide
- [Tools](Tools) — Tool/function calling framework
- [RAG](RAG) — Retrieval-Augmented Generation (schemas, object store, context building)
- [Chat UI](Chat-UI) — Runtime chat widget, think blocks, tool result display
- [Rendering](Rendering) — Markdown and HTML rendering pipeline
- [Editor](Editor) — Editor utilities, Blueprint visualization, core types reference
- [Serialization](Serialization) — TOON format specification, options, template helpers
