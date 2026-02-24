# LLM Provider Configuration

Synapse supports multiple LLM providers through a unified API. Each provider is configured via `FSynapseProviderConfig` and registered with the subsystem.

## Configuration via Project Settings

The simplest way to configure providers is through **Project Settings → Plugins → Synapse**.
No C++ code is required.

| Setting | Description |
|---------|-------------|
| **LLM Providers** | Array of named provider entries. Each entry pairs a unique `FName` with a full `FSynapseProviderConfig` (provider type, base URL, API key, default model, timeout, etc.). |
| **Default Provider** | The `FName` of the provider to use when a component or request does not specify one. Must match a name in the Providers array. |

When at least one provider is defined, Synapse automatically creates a `USynapseConfigDrivenSubsystem`
at startup. This concrete subsystem registers every enabled entry and sets the default provider, so
`USynapseComponent` instances work out of the box.

> **DataTable Providers:** The Provider Table and Personality Table use `TSoftObjectPtr<UDataTable>`
> references that are loaded on demand via `LoadSynchronous()`. You do **not** need to pre-load
> these assets; the subsystem and components handle it automatically at initialization.

> **Note:** If your project provides its own C++ subclass of `USynapseSubsystem`, the config-driven
> subsystem detects it and will not be created. Your subclass takes full priority.

### Provider Entry Fields

Each entry in the **LLM Providers** array exposes:

| Field | Type | Description |
|-------|------|-------------|
| Provider Name | `FName` | Unique identifier — referenced by `USynapseComponent::ProviderName` or `FSynapseRequest::RequestTag` |
| Provider Type | `ESynapseProviderType` | OpenAI, Claude, Ollama, LM Studio, Docker Model Runner, vLLM, Custom |
| Display Name | `FString` | Human-readable label (shown in logs) |
| Base URL | `FString` | API endpoint (e.g., `https://api.openai.com/v1`) |
| API Key | `FString` | Authentication key (leave empty for local providers) |
| Default Model | `FString` | Fallback model when not specified per-request |
| Organization Id | `FString` | OpenAI organization (optional) |
| Additional Headers | `TMap<FString, FString>` | Extra HTTP headers for all requests |
| Default Timeout | `FTimespan` | Per-request timeout (default 60 s) |
| Max Concurrent Requests | `int32` | Parallel request limit (default 4) |
| Enabled | `bool` | Toggle the provider on/off without removing it |
| Use Background Thread | `bool` | Non-blocking requests (default true) |

---

## Configuration via C++

For full programmatic control, create a C++ subclass of `USynapseSubsystem` and override
`ConfigureProviders()`. See [LLM Integration](LLM-Integration) for details.

---

## Supported Providers

| Provider | API Type | Embeddings | Notes |
|----------|----------|------------|-------|
| OpenAI | Cloud | ✅ Yes | GPT-3.5, GPT-4, GPT-4o, o1, o3, GPT-5 |
| Claude (Anthropic) | Cloud | ❌ No[^1] | Claude 3, Claude 3.5, Claude 4 |
| Ollama | Local | ✅ Yes | Open-source models (Llama, Mistral, etc.) |
| LM Studio | Local | ✅ Yes | OpenAI-compatible API |
| Docker Model Runner | Local/Cloud | ✅ Yes | Container-based deployment with model management |
| vLLM | Local/Cloud | ✅ Yes | High-performance inference server |
| Custom | Any | Configurable | User-provided provider implementation |

[^1]: Claude supports all RAG features (schemas, context injection) except native embedding generation. Use a separate embedding provider (OpenAI, Ollama, etc.) for semantic search.

---

## OpenAI / Azure OpenAI

```cpp
FSynapseProviderConfig Config;
Config.ProviderType = ESynapseProviderType::OpenAI;
Config.BaseURL = TEXT("https://api.openai.com/v1");
Config.APIKey = TEXT("sk-your-api-key");
Config.DefaultModel = TEXT("gpt-4");
Config.OrganizationId = TEXT("org-xxx"); // Optional
```

---

## Claude (Anthropic)

Claude is Anthropic's family of AI assistants, including Claude 3 Opus, Sonnet, Haiku, and Claude 4 models:

```cpp
// Quick configuration
FSynapseProviderConfig Config = FSynapseProviderConfig::MakeClaude(
    TEXT("your-anthropic-api-key"),         // API key
    TEXT("claude-sonnet-4-20250514")        // Model (default)
);

// Or configure manually
FSynapseProviderConfig Config;
Config.ProviderType = ESynapseProviderType::Claude;
Config.BaseURL = TEXT("https://api.anthropic.com/v1");
Config.APIKey = TEXT("your-anthropic-api-key");
Config.DefaultModel = TEXT("claude-sonnet-4-20250514");

// Register with subsystem
RegisterProvider(TEXT("Claude"), Config);
```

**Supported Claude Models:**
- `claude-sonnet-4-20250514` - Claude Sonnet 4 (recommended)
- `claude-3-5-sonnet-20241022` - Claude 3.5 Sonnet
- `claude-3-5-haiku-20241022` - Claude 3.5 Haiku (fast)
- `claude-3-opus-20240229` - Claude 3 Opus (most capable)
- `claude-3-sonnet-20240229` - Claude 3 Sonnet
- `claude-3-haiku-20240307` - Claude 3 Haiku

**RAG and Schema Support:**

Claude fully supports:
- ✅ Schema injection (automatic USTRUCT schema generation)
- ✅ RAG context injection (objects and data in prompts)
- ✅ Tool/function calling
- ❌ Native embedding generation (use a separate provider for semantic search)

For semantic search with Claude, configure a separate embedding provider:

```cpp
// Use Claude for chat, OpenAI for embeddings
RegisterProvider(TEXT("Claude"), FSynapseProviderConfig::MakeClaude(ClaudeKey));
RegisterProvider(TEXT("Embeddings"), FSynapseProviderConfig::MakeOpenAI(OpenAIKey, TEXT("text-embedding-3-small")));

SetDefaultProvider(TEXT("Claude"));

// RAG subsystem can use a different provider for embeddings
RAG->SetEmbeddingProvider(TEXT("Embeddings"));
```

---

## Ollama (Local)

```cpp
FSynapseProviderConfig Config = FSynapseProviderConfig::MakeOllama(
    TEXT("llama2"),                    // Model name
    TEXT("http://localhost:11434")     // Ollama server URL
);
```

---

## LM Studio (Local)

```cpp
FSynapseProviderConfig Config = FSynapseProviderConfig::MakeLMStudio(
    TEXT("loaded-model"),              // Model name
    TEXT("http://localhost:1234/")     // LM Studio server URL
);
```

---

## Docker Model Runner

Docker Model Runner is a first-class provider with additional management features:

```cpp
// Quick configuration
FSynapseProviderConfig Config = FSynapseProviderConfig::MakeDockerModelRunner(
    TEXT("ai/llama3.2"),                     // Model name
    TEXT("http://localhost:8080/engines/v1") // Docker Model Runner URL
);

// Register with subsystem
USynapseProviderDockerModelRunner* Provider = Cast<USynapseProviderDockerModelRunner>(
    LLM->RegisterProvider(TEXT("DockerLLM"), Config));

// Use management features
Provider->ListModels([](bool bSuccess, const TArray<FDockerModelRunnerModelInfo>& Models)
{
    for (const FDockerModelRunnerModelInfo& Model : Models)
    {
        UE_LOG(LogTemp, Log, TEXT("Model: %s (%s, %s)"), 
            *Model.ModelId, *Model.ParameterSize, *Model.Quantization);
    }
});

// Pull a new model
Provider->PullModel(TEXT("ai/mistral-nemo"), nullptr, [](bool bSuccess, const FString& Message)
{
    UE_LOG(LogTemp, Log, TEXT("Pull result: %s"), *Message);
});

// Load model into memory for faster inference
Provider->LoadModel(TEXT("ai/llama3.2"), [](bool bSuccess, const FString& Message)
{
    UE_LOG(LogTemp, Log, TEXT("Load result: %s"), *Message);
});

// Check health status
Provider->GetHealthStatus([](const FDockerModelRunnerHealthStatus& Status)
{
    if (Status.bIsHealthy)
    {
        UE_LOG(LogTemp, Log, TEXT("Docker Model Runner v%s - GPU: %s, %d models loaded"),
            *Status.Version, *Status.GPUStatus, Status.LoadedModelsCount);
    }
});
```

For detailed deployment and setup instructions, see [Docker Model Runner](Docker-Model-Runner).

---

## vLLM

vLLM is a high-performance inference server that provides an OpenAI-compatible API. It's ideal for production deployments requiring high throughput:

```cpp
// Quick configuration
FSynapseProviderConfig Config = FSynapseProviderConfig::MakeVLLM(
    TEXT("meta-llama/Llama-2-7b-chat-hf"),    // Model name (Hugging Face model ID)
    TEXT("http://localhost:8000/v1")           // vLLM server URL (default port)
);

// Register with subsystem
RegisterProvider(TEXT("vLLM"), Config);

// Or configure manually for more control
FSynapseProviderConfig Config;
Config.ProviderType = ESynapseProviderType::VLLM;
Config.DisplayName = TEXT("vLLM Production");
Config.BaseURL = TEXT("http://your-vllm-server:8000/v1");
Config.DefaultModel = TEXT("meta-llama/Llama-2-7b-chat-hf");
Config.APIKey = TEXT("your-api-key");  // Optional, if vLLM configured with auth
```

**Starting a vLLM Server:**

```bash
# Install vLLM
pip install vllm

# Start server with a model
python -m vllm.entrypoints.openai.api_server \
    --model meta-llama/Llama-2-7b-chat-hf \
    --port 8000

# With GPU memory optimization
python -m vllm.entrypoints.openai.api_server \
    --model meta-llama/Llama-2-7b-chat-hf \
    --gpu-memory-utilization 0.9 \
    --max-model-len 4096
```

**Notes:**
- vLLM uses the OpenAI-compatible API, so it shares the same provider implementation as OpenAI
- Supports embeddings if the model supports them
- Ideal for batched inference and high-concurrency scenarios
- See [vLLM documentation](https://docs.vllm.ai/) for advanced configuration

---

## Custom Provider

Subclass `USynapseProviderBase` for custom provider implementations:

```cpp
FSynapseProviderConfig Config;
Config.ProviderType = ESynapseProviderType::Custom;
Config.DisplayName = TEXT("My Custom Provider");
Config.BaseURL = TEXT("https://my-llm-api.example.com/v1");
Config.DefaultModel = TEXT("my-model");
```

---

## Provider Types Reference

| Class | Description |
|-------|-------------|
| `USynapseProviderBase` | Abstract provider base class |
| `USynapseProviderOpenAI` | OpenAI-compatible provider |
| `USynapseProviderClaude` | Anthropic Claude provider |
| `USynapseProviderOllama` | Ollama provider |
| `USynapseProviderDockerModelRunner` | Docker Model Runner provider (extends OpenAI) |
| `ESynapseProviderType` | OpenAI, Claude, Ollama, LMStudio, DockerModelRunner, VLLM, Custom |
| `USynapseSettings` | `UDeveloperSettings` — Project Settings → Plugins → Synapse |
| `USynapseConfigDrivenSubsystem` | Concrete subsystem auto-created from Project Settings providers |
| `FSynapseNamedProviderEntry` | Struct pairing a unique `FName` with `FSynapseProviderConfig` |

---

## See Also

- [LLM Integration](LLM-Integration) — Subsystem setup and usage
- [Docker Model Runner](Docker-Model-Runner) — Detailed deployment guide
- [Tools](Tools) — Tool/function calling with providers
