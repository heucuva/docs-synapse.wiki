# RAG (Retrieval-Augmented Generation)

The Synapse module includes a full RAG subsystem for structured context injection into LLM requests.

---

## Overview

```cpp
// Get the RAG subsystem
USynapseRAGSubsystem* RAG = GameInstance->GetSubsystem<USynapseRAGSubsystem>();

// Three main operations:
// 1. Register schemas (data structure definitions)
// 2. Store objects (game data instances)
// 3. Query/retrieve for LLM context
```

---

## Registering Schemas

Schemas describe your data structures so the LLM understands the shape of your game data:

```cpp
// Auto-generate schema from USTRUCT via reflection
USTRUCT(BlueprintType)
struct FInventoryItem
{
    GENERATED_BODY()
    
    UPROPERTY()
    FString ItemName;
    
    UPROPERTY()
    int32 Quantity;
    
    UPROPERTY()
    float Weight;
    
    UPROPERTY()
    TArray<FString> Tags;
};

// Register from struct reflection
FSynapseSchema ItemSchema = FSynapseSchema::FromStruct(FInventoryItem::StaticStruct());
RAG->RegisterSchema(ItemSchema);

// Or create manually with custom description
FSynapseSchema Schema;
Schema.SchemaId = FName("PlayerStats");
Schema.Description = "Player statistics including health, stamina, and experience";
FSynapseSchemaProperty HealthProp;
HealthProp.Name = TEXT("Health");
HealthProp.TypeName = TEXT("float");
HealthProp.Description = TEXT("Current health points (0-100)");
Schema.Properties.Add(HealthProp);
RAG->RegisterSchema(Schema);
```

---

## Storing Objects

Store game data objects for later retrieval:

```cpp
// Create RAG object from struct
FSynapseRAGObject SwordObj = FSynapseRAGObject::FromInstancedStruct(
    FInstancedStruct::Make(Sword),
    FName("InventoryItem"),
    TEXT("IronSword"),
    TEXT("A basic iron sword for combat")
);
SwordObj.Tags = { FName("equipment"), FName("weapon"), FName("starter") };

FGuid SwordId = RAG->StoreObject(SwordObj);
```

---

## Querying Objects

Retrieve relevant objects using text or semantic search:

```cpp
// Text-based search
FSynapseRAGQuery Query;
Query.QueryText = "iron weapons";
Query.MaxResults = 5;
Query.SchemaFilter = { FName("InventoryItem") };
Query.TagFilter = { FName("weapon") };
Query.MinRelevance = 0.3f;

FSynapseRAGQueryResult Result = RAG->Query(Query);

for (const FSynapseRAGObject& Obj : Result.Objects)
{
    UE_LOG(LogRAG, Log, TEXT("Found: %s (score: %.2f)"), *Obj.Label, Obj.RelevanceScore);
}

// Semantic search using embeddings
TArray<float> QueryEmbedding = GetEmbeddingFromModel("melee combat items");
TArray<FSynapseRAGObject> SimilarItems = RAG->SemanticSearch(QueryEmbedding, 5);
```

---

## Building Context for LLM Requests

```cpp
// Query and build context in one step
FSynapseRAGQuery Query;
Query.QueryText = "player inventory weapons";
Query.MaxResults = 5;

FSynapseRAGContextConfig ContextConfig;
ContextConfig.bIncludeSchemas = true;
ContextConfig.bIncludeObjects = true;
ContextConfig.MaxContextLength = 2000;

FSynapseRAGContext Context = RAG->BuildContext(Query, ContextConfig);

// Add to LLM request
FSynapseRequest Request;
Request.AddSystemMessage(Context.BuildContextString());
Request.AddUserMessage("What weapons does the player have equipped?");
```

---

## Fluent API

`FSynapseRequest` includes built-in RAG configuration:

```cpp
Request
    .WithSchema("PlayerStats")
    .WithSchema("InventoryItem")
    .WithObject(SwordId)
    .WithRAGQuery("combat items", 5)
    .AddUserMessage("Describe the player's combat readiness");
```

---

## Embedding Generation

```cpp
// Check if embeddings are available
if (RAG->CanGenerateEmbeddings())
{
    RAG->GenerateEmbedding(TEXT("player combat equipment"),
        FOnSynapseEmbeddingComplete::CreateLambda([](const FSynapseEmbeddingResult& Result)
        {
            if (Result.IsValid())
            {
                const TArray<float>& Embedding = Result.GetEmbedding();
            }
        }));
}
```

---

## Persistence

Save and load RAG data to/from files, DataTables, and DataAssets:

```cpp
#include "RAG/SynapseRAGPersistence.h"

// Save RAG data to file
FSynapseRAGPersistenceOptions Options;
Options.bCompress = true;
Options.bIncludeEmbeddings = true;

FString SavePath = USynapseRAGPersistence::GetDefaultSavePath("MyRAGData.Synapserag");
FSynapseRAGPersistenceResult Result = USynapseRAGPersistence::SaveToFile(RAG, SavePath, Options);

// Load RAG data from file
Options.bClearBeforeLoad = true;
Result = USynapseRAGPersistence::LoadFromFile(RAG, SavePath, Options);

// Import from DataTable
UDataTable* ItemTable = LoadObject<UDataTable>(nullptr, TEXT("/Game/Data/DT_Items"));
FSynapseRAGPersistenceResult Result = USynapseRAGPersistence::ImportFromDataTable(
    RAG, ItemTable, "ItemData", true);  // bGenerateEmbeddings
```

---

## Types Reference

| Type | Description |
|------|-------------|
| `FSynapseSchema` | Schema definition with properties |
| `FSynapseSchemaProperty` | Property definition (name, type, description) |
| `FSynapseRAGObject` | Stored object with serialized data and metadata |
| `FSynapseRAGQuery` | Query configuration for retrieval |
| `FSynapseRAGQueryResult` | Query results with relevance scores |
| `FSynapseRAGContext` | Built context ready for LLM prompt |
| `FSynapseRAGContextConfig` | Configuration for context building |
| `FSynapseEmbeddingRequest` | Request for generating embeddings |
| `FSynapseEmbeddingResult` | Result containing embedding vectors |
| `FSynapseRAGCacheConfig` | Cache settings (capacity, TTL, eviction policy) |
| `FSynapseRAGPersistenceData` | Serializable persistence container |
| `USynapseRAGSubsystem` | Game instance subsystem managing RAG |
| `USynapseRAGPersistence` | Static utility class for persistence operations |

---

## Thread Safety

The RAG subsystem is thread-safe for all operations. You can register schemas, store objects, and query from any thread.

---

## See Also

- [LLM Integration](LLM-Integration) — Subsystem and request setup
- [Tools](Tools) — Tool/function calling
- [Serialization](Serialization) — TOON format used by RAG persistence
