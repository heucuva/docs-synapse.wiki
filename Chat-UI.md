# Chat UI

The `SynapseChat` module provides a complete in-game chat interface with streaming support, tool result display, and markdown rendering.

---

## Runtime Chat Widget (`USynapseChatWidget`)

A complete in-game chat UI with message bubbles, streaming support, and tool result display:

```cpp
// USynapseChatWidget is a UUserWidget with built-in:
// - USynapseChatHeaderWidget (title bar)
// - USynapseChatReadoutWidget (message display with markdown rendering)
// - USynapseChatInputWidget (text input)
// - USynapseChatController (conversation logic)
```

---

## Chat Controller (`USynapseChatController`)

The `USynapseChatController` manages conversation state, provider selection, streaming, and tool execution:

```cpp
USynapseChatController* Controller = ChatWidget->GetController();

// Set provider
Controller->SetProvider(MyProvider);

// Send a message
Controller->SendUserMessage(TEXT("Hello!"));

// Configure
Controller->SetSystemPrompt(TEXT("You are a helpful assistant."));
Controller->SetStreamingEnabled(true);
Controller->SetToolsEnabled(true);
```

---

## Think Block Widget (`USynapseThinkBlockWidget`)

Collapsible chain-of-thought display for reasoning models. Think content is pre-separated at the `FSynapseResponse` level — all providers automatically split `Content`, `ThinkContent`, and `ThinkTagLabel` before dispatching to consumers.

Supported tag families: `<think>`, `<thinking>`, `<thought>`, `<reason>`, `<reasoning>`, `<reflect>`, `<reflection>`, `<|begin_of_thought|>`.

- Collapsed by default with a labeled header (e.g., "Thinking", "Reasoning")
- Click to expand/collapse
- During streaming: shows a live preview of the last 3 paragraphs with "⋯" ellipsis
- Full markdown rendering of think content when expanded

Consumers can access think content directly from the response:

```cpp
if (!Response.ThinkContent.IsEmpty())
{
    ShowThinkBubble(Response.ThinkTagLabel, Response.ThinkContent);
}
```

---

## Tool Result Widget (`USynapseToolResultWidget`)

Compact inline display for tool call results within the chat conversation.

---

## Content Renderer System

The chat uses an extensible content renderer system (`FSynapseContentRendererRegistry`) for rendering different types of message content (markdown, code, blueprints, etc.).

---

## Key Classes

| Class | Description |
|-------|-------------|
| `USynapseChatWidget` | Runtime chat widget |
| `USynapseChatHeaderWidget` | Chat title bar widget |
| `USynapseChatReadoutWidget` | Message display with markdown rendering |
| `USynapseChatInputWidget` | Text input widget |
| `USynapseChatController` | Chat logic controller |
| `USynapseThinkBlockWidget` | Collapsible chain-of-thought display |
| `USynapseToolResultWidget` | Inline tool result display |
| `FSynapseContentRendererRegistry` | Extensible content renderer system |

---

## See Also

- [Rendering](Rendering) — Markdown and HTML rendering pipeline
- [Tools](Tools) — Tool/function calling that displays in chat
- [Editor](Editor) — Editor chat widget (USynapseQueryWidget)
