# Synapse LLM Module

The `Synapse` module provides the core framework for integrating Large Language Models into your Unreal Engine game. Chat UI and markdown rendering are provided by the separate `SynapseChat` module.

## Features

- **Config-Driven Setup**: Configure LLM providers in Project Settings — no C++ subclass required
- **Abstract Game Instance Subsystem**: Easy-to-extend `USynapseSubsystem` for managing LLM connections
- **Multiple Provider Support**: OpenAI, Claude (Anthropic), Ollama, LM Studio, Docker Model Runner, vLLM, Custom
- **Actor Components**: Drop-in `USynapseComponent` for actors that need LLM interaction
- **Template Variables**: `{Key}` placeholder substitution in system prompts, passable from Blueprint or C++
- **Think/Response Separation**: Automatic extraction of chain-of-thought blocks into `ThinkContent` / `ThinkTagLabel`
- **Message Bus**: Thread-safe `FSynapseMessageBus` for async response delivery to the game thread
- **Instanced Struct Payloads**: Type-safe request/response extensions
- **Non-Blocking by Default**: All HTTP requests run on background threads

## Threading Model

LLM requests are **non-blocking by default**. When you submit a request:

1. The HTTP request is submitted to a background worker thread
2. Your game continues running without interruption
3. When the response arrives, it's queued in the message bus
4. The subsystem delivers responses on the game thread during its tick

This ensures that slow LLM responses never block your game loop.

```cpp
// Requests are always non-blocking
FGuid RequestId = LLM->QuickChat(TEXT("Tell me a story"));
// Code continues immediately, response comes via delegate/callback

// Handle response on game thread
LLM->OnResponseReceived.AddDynamic(this, &UMyClass::HandleResponse);

void UMyClass::HandleResponse(const FSynapseResponse& Response)
{
    // This runs on the game thread
    UpdateNPCDialogue(Response.Content);
}
```

---

## Quick Start

### Option A — Project Settings (No C++ Required)

1. Open **Project Settings → Plugins → Synapse**
2. In the **LLM Providers** array, click **+** to add a provider entry:
   - **Provider Name**: A unique name (e.g., `Ollama`)
   - **Provider Configuration**: Select the provider type, enter the Base URL / API Key / Model
3. Set the **Default Provider** to the name of the provider you want to use by default
4. That's it — `USynapseComponent` instances will find the config-driven subsystem automatically

The config-driven subsystem (`USynapseConfigDrivenSubsystem`) is created at startup when:
- At least one provider is defined in settings, **and**
- No other concrete `USynapseSubsystem` subclass exists in the project

> **Tip:** Each provider entry exposes the full `FSynapseProviderConfig` — provider type, base URL,
> API key, default model, organization ID, additional headers, timeout, concurrency limit, and
> whether to use a background thread.

### Option B — C++ Subclass (Full Control)

For projects that need custom routing, runtime provider registration, or other advanced behavior,
create a C++ subclass. This automatically disables the config-driven subsystem.

```cpp
// MyGameSynapseSubsystem.h
#pragma once

#include "Synapse.h"
#include "MyGameSynapseSubsystem.generated.h"

UCLASS()
class MYGAME_API UMyGameSynapseSubsystem : public USynapseSubsystem
{
    GENERATED_BODY()

protected:
    virtual void ConfigureProviders() override
    {
        // Register an OpenAI provider
        RegisterProvider(TEXT("OpenAI"), 
            FSynapseProviderConfig::MakeOpenAI(TEXT("sk-your-api-key"), TEXT("gpt-4")));
        
        // Register Claude (Anthropic) provider
        RegisterProvider(TEXT("Claude"),
            FSynapseProviderConfig::MakeClaude(TEXT("your-anthropic-key")));
        
        // Register a local Ollama provider
        RegisterProvider(TEXT("Ollama"),
            FSynapseProviderConfig::MakeOllama(TEXT("llama2")));
        
        // Register Docker Model Runner
        RegisterProvider(TEXT("Docker"),
            FSynapseProviderConfig::MakeDockerModelRunner(TEXT("ai/llama3.2")));
        
        // Register vLLM server
        RegisterProvider(TEXT("vLLM"),
            FSynapseProviderConfig::MakeVLLM(TEXT("meta-llama/Llama-2-7b-chat-hf")));
        
        // Set default
        SetDefaultProvider(TEXT("Ollama"));
    }
};
```

### 2. Submit Requests

```cpp
// From anywhere with access to the game instance
UMyGameSynapseSubsystem* LLM = GetGameInstance()->GetSubsystem<UMyGameSynapseSubsystem>();

// Quick chat
FGuid RequestId = LLM->QuickChat(TEXT("What is the capital of France?"));

// With system prompt
FGuid RequestId = LLM->QuickChatWithSystem(
    TEXT("You are a helpful NPC shopkeeper."),
    TEXT("What items do you have for sale?"));

// Full request control
FSynapseRequest Request;
Request.Model = TEXT("gpt-4");
Request.AddSystemMessage(TEXT("You are an AI game master."));
Request.AddUserMessage(TEXT("Generate a quest description."));
Request.Config.Temperature = 0.9f;
Request.Config.MaxTokens = 500;
LLM->SubmitRequest(Request);
```

### 3. Handle Responses

```cpp
// Option 1: Blueprint-compatible delegate
LLM->OnResponseReceived.AddDynamic(this, &UMyClass::HandleResponse);

void UMyClass::HandleResponse(const FSynapseResponse& Response)
{
    if (Response.IsSuccess())
    {
        UE_LOG(LogTemp, Log, TEXT("LLM said: %s"), *Response.Content);

        // Chain-of-thought is pre-separated (empty when the model doesn't emit think tags)
        if (!Response.ThinkContent.IsEmpty())
        {
            UE_LOG(LogTemp, Verbose, TEXT("[%s] %s"),
                *Response.ThinkTagLabel.ToString(), *Response.ThinkContent);
        }
    }
    else
    {
        UE_LOG(LogTemp, Error, TEXT("LLM error: %s"), *Response.ErrorMessage);
    }
}

// Option 2: Direct callback
LLM->SubmitRequestWithCallback(Request, [](const FSynapseResponse& Response)
{
    // Handle response
});

// Option 3: Register for specific request
FSynapseMessageBus::Get().RegisterRequestCallback(RequestId, [](const FSynapseResponse& Response)
{
    // Handle this specific request's response
});
```

### 4. Using the Component

```cpp
// Add USynapseComponent to any actor
UPROPERTY(VisibleAnywhere)
USynapseComponent* SynapseComponent;

// In constructor
SynapseComponent = CreateDefaultSubobject<USynapseComponent>(TEXT("SynapseComponent"));
SynapseComponent->DefaultSystemPrompt = TEXT("You are a helpful assistant.");
SynapseComponent->bUseConversationHistory = true;
SynapseComponent->MaxConversationHistory = 10;

// Submit requests
SynapseComponent->Chat(TEXT("Hello!"));

// With template variables — {Key} placeholders in the system prompt are replaced
TMap<FString, FString> Vars;
Vars.Add(TEXT("PlayerName"), TEXT("Aria"));
Vars.Add(TEXT("WorldName"),  TEXT("Eldoria"));
SynapseComponent->Chat(TEXT("Introduce yourself."), Vars);

// Or via streaming
SynapseComponent->StreamChat(TEXT("Tell me about yourself."), Vars);

// Handle responses
SynapseComponent->OnResponse.AddDynamic(this, &AMyActor::OnResponse);
```

---

## Streaming Responses

```cpp
// Submit streaming request
LLM->SubmitStreamingRequest(Request);

// Handle chunks
LLM->OnStreamChunkReceived.AddDynamic(this, &UMyClass::HandleChunk);

void UMyClass::HandleChunk(const FSynapseStreamChunk& Chunk)
{
    // Append delta content as it arrives
    CurrentResponse += Chunk.DeltaContent;
    
    if (Chunk.bIsFinal)
    {
        // Stream complete
    }
}
```

---

## Template Variables

System prompts can contain `{Key}` placeholders that are replaced at request time.
This lets you author a single prompt template and fill in game-specific data per request.

### From Blueprint

`Chat`, `ChatWithSystem`, and `StreamChat` on `USynapseComponent` each expose a
`TemplateVariables` pin (a `TMap<FString, FString>`). Leave it unconnected for an
empty map, or wire up a **Make Map** node.

### From C++

```cpp
// Option 1 — pass directly to Chat / StreamChat
TMap<FString, FString> Vars;
Vars.Add(TEXT("PlayerName"), TEXT("Aria"));
Vars.Add(TEXT("WorldName"),  TEXT("Eldoria"));
SynapseComponent->Chat(TEXT("Introduce yourself."), Vars);

// Option 2 — builder pattern on FSynapseRequest
FSynapseRequest Request;
Request.AddSystemMessage(TEXT("You are {Role} in {WorldName}."));
Request.AddUserMessage(TEXT("Greet the player."));
Request.WithVar(TEXT("Role"), TEXT("a merchant"))
       .WithVar(TEXT("WorldName"), TEXT("Eldoria"));
SynapseComponent->SubmitRequest(Request);

// Option 3 — bulk
Request.WithVars(Vars);
```

Substitution is applied to **all system-role messages** in the request.
Tool-call continuations automatically carry the original template variables forward.

---

## Think / Response Separation

Many reasoning models (DeepSeek, QwQ, Claude with extended thinking, etc.)
wrap chain-of-thought in tags like `<think>…</think>`.  Synapse automatically
splits this content at the response level so consumers don't have to parse it.

| Field | Type | Description |
|-------|------|-------------|
| `Content` | `FString` | Response text **without** think/reasoning blocks |
| `ThinkContent` | `FString` | Extracted think/reasoning text (without tags) |
| `ThinkTagLabel` | `FText` | Display label ("Thinking", "Reasoning", "Reflecting") |

All providers flow through a single convergence point that calls
`SeparateThinkFromContent()` before dispatching to consumers, so these fields
are always populated regardless of which provider you use.

Supported tag families:
- `<think>`, `<thinking>`, `<thought>`
- `<reason>`, `<reasoning>`
- `<reflect>`, `<reflection>`
- `<|begin_of_thought|>` / `<|end_of_thought|>`

```cpp
void HandleResponse(const FSynapseResponse& Response)
{
    // Response text (think blocks already stripped)
    UpdateDialogueUI(Response.Content);

    // Chain-of-thought (if present)
    if (!Response.ThinkContent.IsEmpty())
    {
        ShowThinkBubble(Response.ThinkTagLabel, Response.ThinkContent);
    }
}
```

---

## Custom Request/Response Payloads

Use `FInstancedStruct` for type-safe extensions:

```cpp
USTRUCT()
struct FMyCustomPayload
{
    GENERATED_BODY()
    
    UPROPERTY()
    FString GameContext;
    
    UPROPERTY()
    int32 PlayerLevel;
};

// Attach custom payload to request
FSynapseRequest Request;
Request.CustomPayload.InitializeAs<FMyCustomPayload>();
FMyCustomPayload& Payload = Request.CustomPayload.GetMutable<FMyCustomPayload>();
Payload.GameContext = TEXT("Combat");
Payload.PlayerLevel = 25;
```

---

## Core Types

| Struct | Description |
|--------|-------------|
| `FSynapseMessage` | Conversation message (Role, Content, ToolCallId) |
| `FSynapseGenerationConfig` | Temperature, MaxTokens, TopP, StopSequences, bStream |
| `FSynapseProviderConfig` | BaseURL, APIKey, DefaultModel, ProviderType, Timeout |
| `FSynapseRequest` | Full LLM request (Messages, Model, Config, TemplateVariables, RAG, Tools) |
| `FSynapseResponse` | LLM response (Content, ThinkContent, ThinkTagLabel, Status, Usage, ToolCalls) |
| `FSynapseUsage` | Token counts (Prompt, Completion, Total) |
| `FSynapseStreamChunk` | Streaming response chunk |

| Enum | Values | Description |
|------|--------|-------------|
| `ESynapseRole` | System, User, Assistant, Tool | Message sender role |
| `ESynapseRequestStatus` | Pending, InProgress, Completed, Failed, Cancelled | Request lifecycle state |

| Class | Description |
|-------|-------------|
| `USynapseSubsystem` | Abstract `UGameInstanceSubsystem` — subclass for full control |
| `USynapseConfigDrivenSubsystem` | Concrete subsystem auto-created from Project Settings providers |
| `USynapseSettings` | `UDeveloperSettings` — Project Settings → Plugins → Synapse |
| `FSynapseNamedProviderEntry` | Pairs a unique `FName` with an `FSynapseProviderConfig` |
| `USynapseComponent` | Drop-on-actor `UActorComponent` for LLM interaction |
| `FSynapseMessageBus` | Thread-safe response delivery (worker → game thread) |

---

## See Also

- [Providers](Providers) — Detailed provider configuration
- [Docker Model Runner](Docker-Model-Runner) — Local deployment guide
- [RAG](RAG) — Retrieval-Augmented Generation
- [Tools](Tools) — Tool/function calling
- [Chat UI](Chat-UI) — Chat widgets (SynapseChat module)
- [Rendering](Rendering) — Markdown/HTML rendering (SynapseChat module)
- [Serialization](Serialization) — TOON format used by Synapse
