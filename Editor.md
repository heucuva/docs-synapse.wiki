# Editor Utilities

The `SynapseEditor` module provides editor-only tools for testing, debugging, and interacting with LLMs directly within the Unreal Editor.

---

## Synapse Query Widget (`USynapseQueryWidget`)

A VS Code Copilot-style Editor Utility Widget for interactive LLM chat. Built entirely in C++, it works standalone in the editor **without requiring Play In Editor (PIE)**.

### Features

- **Built-in dark theme chat UI** similar to VS Code Copilot
- **Provider Configuration**: Choose from registered LLM providers via `USynapseSettingsPanel`
- **System Prompt Configuration**: Set and modify the system prompt
- **Chat Interface**: Full conversation history with `USynapseChatReadoutWidget`
- **Markdown Rendering**: Complete markdown-to-widget pipeline for assistant messages
- **Think Block Visualization**: Collapsible chain-of-thought display for reasoning models
- **Tool Calling**: Visual tool result display with `USynapseToolResultWidget`
- **Streaming Support**: Real-time response streaming with progressive rendering
- **Blueprint Visualization**: Inline Blueprint graph rendering with pan/zoom
- **Token Tracking**: Monitor total token usage per session
- **Export/Copy**: Copy conversation history with original markdown preserved

---

## Blueprint Visualization

The `SynapseEditor` module includes a complete Blueprint graph visualization system that allows LLMs to create, read, and modify Unreal Blueprints.

### Features

- **Blueprint Parsing**: Parse Blueprint paste text and JSON into structured graph data (`FBlueprintGraphData`)
- **Blueprint Rendering**: Render full Blueprint node graphs as interactive UMG widgets with:
  - Node rendering with pins, titles, and icons
  - Wire/connection rendering between pins
  - Grid background
  - Pan and zoom via `SPannableCanvas`
- **Chat Integration**: `USynapseBlueprintWidget` renders Blueprint graphs inline in chat messages when LLMs output ` ```blueprint ` code blocks
- **CRUD Tools**: Editor-time tools for `create_blueprint`, `read_blueprint`, `update_blueprint`, `delete_blueprint`
- **Schema Registration**: Automatic Blueprint schema registration with the RAG system via `USynapseBlueprintSchemaSubsystem`

---

## Editor Module Dependencies

Add `SynapseEditor` to your editor module dependencies:

```csharp
// In YourEditorModule.Build.cs
PrivateDependencyModuleNames.Add("SynapseEditor");
```

`SynapseEditor` depends on `SynapseChat` for markdown rendering, chat widgets, and think block display.

---

## Core Types Reference

### Enums

| Enum | Values | Description |
|------|--------|-------------|
| `ESynapseRole` | System, User, Assistant, Tool | Message sender role |
| `ESynapseRequestStatus` | Pending, InProgress, Completed, Failed, Cancelled | Request lifecycle state |
| `ESynapseProviderType` | OpenAI, Claude, Ollama, LMStudio, DockerModelRunner, VLLM, Custom | Backend provider type |

### Core Structs

| Struct | Description |
|--------|-------------|
| `FSynapseMessage` | Conversation message (Role, Content, ToolCallId) |
| `FSynapseGenerationConfig` | Temperature, MaxTokens, TopP, StopSequences, bStream |
| `FSynapseProviderConfig` | BaseURL, APIKey, DefaultModel, ProviderType, Timeout |
| `FSynapseRequest` | Full LLM request (Messages, Model, Config, TemplateVariables, RAG, Tools) |
| `FSynapseResponse` | LLM response (Content, ThinkContent, ThinkTagLabel, Status, Usage, ToolCalls) |
| `FSynapseUsage` | Token counts (Prompt, Completion, Total) |
| `FSynapseStreamChunk` | Streaming response chunk |

### Key Classes

| Class | Description |
|-------|-------------|
| `USynapseSubsystem` | Abstract `UGameInstanceSubsystem` — subclass to use |
| `USynapseComponent` | Drop-on-actor `UActorComponent` for LLM interaction |
| `USynapseProviderBase` | Abstract provider base class |
| `USynapseProviderOpenAI` | OpenAI-compatible provider |
| `USynapseProviderClaude` | Anthropic Claude provider |
| `USynapseProviderOllama` | Ollama provider |
| `USynapseProviderDockerModelRunner` | Docker Model Runner provider (extends OpenAI) |
| `USynapseToolSubsystem` | Tool registry and execution engine |
| `USynapseToolBase` | Abstract self-registering tool base |
| `USynapseRAGSubsystem` | RAG schema registry, object store, and retrieval |
| `FSynapseMessageBus` | Thread-safe response delivery (worker → game thread) |
| `FMarkdownParser` | CommonMark-compliant markdown → AST parser (SynapseChat) |
| `FMarkdownRenderer` | AST → multiple output format renderer (SynapseChat) |
| `FHtmlParser` | HTML string → DOM tree parser (SynapseChat) |
| `FHtmlWidgetRenderer` | DOM → UMG widget renderer (SynapseChat) |
| `USynapseChatWidget` | Runtime chat widget (SynapseChat) |
| `USynapseChatController` | Chat logic controller (SynapseChat) |
| `USynapseThinkBlockWidget` | Collapsible chain-of-thought display (SynapseChat) |
| `USelectableMarkdownWidget` | Markdown content display with selection and copy support (SynapseChat) |
| `USelectableRichText` | Rich text with selection and copy (SynapseChat) |
| `USynapseQueryWidget` | Editor Utility Widget for LLM chat |

---

## See Also

- [Chat UI](Chat-UI) — Runtime chat widget
- [Rendering](Rendering) — Markdown and HTML rendering pipeline
- [Tools](Tools) — Tool/function calling
- [RAG](RAG) — Retrieval-Augmented Generation
