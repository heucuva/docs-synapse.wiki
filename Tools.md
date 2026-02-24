# Tool/Function Calling

The Synapse module provides comprehensive tool/function calling support, allowing LLMs to execute game actions through structured interfaces.

---

## Overview

Tool calling enables LLMs to:
- Execute predefined functions with typed parameters
- Interact with the game world safely through allow/deny lists
- Use built-in tools for common operations (logging, actor spawning, etc.)
- Define custom tools using USTRUCT reflection

---

## Built-in Tools (SynapseBuiltInTools Module)

| Tool | Class | Description |
|------|-------|-------------|
| `log` | `USynapseLogTool` | Log messages to the output log |
| `spawn_actor` | `USynapseSpawnActorTool` | Spawn an actor in the world |
| `destroy_actor` | `USynapseDestroyActorTool` | Destroy an actor by name |
| `query_world` | `USynapseQueryWorldTool` | Query actors and world state |
| `get_time` | `USynapseGetTimeTool` | Get current game and real time |
| `set_property` | `USynapseSetPropertyTool` | Set a property on an actor |
| `get_property` | `USynapseGetPropertyTool` | Get a property from an actor |

---

## Basic Usage

```cpp
// Get the tool subsystem
USynapseToolSubsystem* ToolSubsystem = LLM->GetToolSubsystem();

// Submit a request with tools
FSynapseRequest Request;
Request.AddSystemMessage(TEXT("You are a helpful game assistant with access to tools."));
Request.AddUserMessage(TEXT("Spawn a light at position (0, 0, 100)"));

// Enable all registered tools
Request.ToolsJson = ToolSubsystem->GenerateToolsJson();
Request.ToolChoice = TEXT("auto");

LLM->SubmitRequest(Request);

// In your response handler
void HandleResponse(const FSynapseResponse& Response)
{
    if (Response.RequiresToolExecution())
    {
        LLM->HandleToolCallsAutomatically(OriginalRequest, Response);
    }
    else
    {
        UE_LOG(LogTemp, Log, TEXT("Response: %s"), *Response.Content);
    }
}
```

---

## Registering Custom Tools

### From USTRUCT

```cpp
USTRUCT()
struct FSpawnWeaponParams
{
    GENERATED_BODY()

    UPROPERTY(meta = (ToolTip = "Type of weapon to spawn"))
    FString WeaponType;

    UPROPERTY(meta = (ToolTip = "Spawn location"))
    FVector Location;

    UPROPERTY(meta = (ToolTip = "Initial ammo count", Optional))
    int32 AmmoCount = 30;
};

// Register the tool
ToolSubsystem->RegisterToolFromStruct<FSpawnWeaponParams>(
    TEXT("spawn_weapon"),
    TEXT("Spawn a weapon in the game world"),
    FSynapseToolHandler::CreateLambda([](const FSynapseToolCall& Call, FSynapseToolResult& Result)
    {
        FString WeaponType = Call.GetStringArg(TEXT("WeaponType"));
        FVector Location(
            Call.GetFloatArg(TEXT("Location.X")),
            Call.GetFloatArg(TEXT("Location.Y")),
            Call.GetFloatArg(TEXT("Location.Z"))
        );
        int32 Ammo = Call.GetIntArg(TEXT("AmmoCount"), 30);

        Result = FSynapseToolResult::Success(Call.Id, Call.ToolName,
            FString::Printf(TEXT("Spawned %s at %s with %d ammo"),
                *WeaponType, *Location.ToString(), Ammo));
        return true;
    })
);
```

### Manual Tool Definition

```cpp
FSynapseTool Tool(TEXT("get_player_info"), TEXT("Get information about the player"));
Tool.AddParam(FSynapseToolParam::Boolean(TEXT("include_inventory"), TEXT("Include inventory list"), false))
    .AddParam(FSynapseToolParam::Boolean(TEXT("include_stats"), TEXT("Include player stats"), false));

ToolSubsystem->RegisterTool(Tool,
    FSynapseToolHandler::CreateUObject(this, &UMyClass::HandleGetPlayerInfo));
```

---

## Auto-Registering Tools

Subclass `USynapseToolBase` for tools that register themselves automatically:

```cpp
UCLASS()
class UMyCustomTool : public USynapseToolBase
{
    GENERATED_BODY()
    
    // ISynapseToolInterface interface
    virtual FSynapseTool GetToolDefinition() const override;
    virtual FSynapseToolResult Execute(const FSynapseToolCall& Call, UWorld* World) override;
};
```

---

## Tool Choice Configuration

```cpp
// Let LLM decide (default)
Request.ToolChoice = TEXT("auto");

// Force tool use
Request.ToolChoice = TEXT("required");

// Disable tools for this request
Request.ToolChoice = TEXT("none");

// Force specific tool
Request.ForceToolCall(TEXT("spawn_actor"));
```

---

## Tools Asset

Store tool configurations in a `USynapseToolsAsset` DataAsset:

```cpp
USynapseToolsAsset* ToolsAsset = LoadObject<USynapseToolsAsset>(
    nullptr, TEXT("/Game/Data/LLM/DA_GameTools"));
ToolsAsset->ApplyToExecutor(ToolSubsystem);
```

---

## Types Reference

| Type | Description |
|------|-------------|
| `FSynapseTool` | Tool definition with name, description, parameters |
| `FSynapseToolParam` | Parameter definition (JSON Schema compatible) |
| `FSynapseToolCall` | Tool call from LLM with arguments |
| `FSynapseToolResult` | Execution result with success/failure |
| `FSynapseToolChoiceConfig` | Tool choice configuration |
| `USynapseToolSubsystem` | Main subsystem for registering and executing tools |
| `USynapseToolBase` | Abstract base for self-registering tools |
| `ISynapseToolInterface` | Tool interface contract |
| `USynapseToolsAsset` | DataAsset for tool configurations |

---

## See Also

- [Chat UI](Chat-UI) — Tool result display in chat (SynapseChat module)
- [LLM Integration](LLM-Integration) — Subsystem and request setup
- [RAG](RAG) — Retrieval-Augmented Generation
- [Providers](Providers) — Provider configuration
