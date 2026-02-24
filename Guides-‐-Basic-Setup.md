# Basic Setup

This guide walks through adding Synapse to an existing UE5 project step by step.

## 1. Install and Enable the Plugin

Follow the [Installation](Installation) guide, then enable the plugin in **Edit → Plugins**.

## 2. Add the Dependency

In `Source/MyGame/MyGame.Build.cs`, add `"Synapse"` to `PublicDependencyModuleNames`:

```csharp
PublicDependencyModuleNames.AddRange(new string[] {
    "Core", "CoreUObject", "Engine", "InputCore",
    "Synapse"
});
```

## 3. Add USynapseComponent to an Actor

```cpp
// MyActor.h
#include "SynapseComponent.h"

UCLASS()
class MYGAME_API AMyActor : public AActor
{
    GENERATED_BODY()

    UPROPERTY(VisibleAnywhere)
    TObjectPtr<USynapseComponent> SynapseComponent;

public:
    AMyActor();
};

// MyActor.cpp
AMyActor::AMyActor()
{
    SynapseComponent = CreateDefaultSubobject<USynapseComponent>(TEXT("SynapseComponent"));
}
```

## 4. Implement the Interface

Implement `ISynapseInterface` to receive events:

```cpp
// MyActor.h
#include "SynapseInterface.h"

UCLASS()
class MYGAME_API AMyActor : public AActor, public ISynapseInterface
{
    GENERATED_BODY()

public:
    virtual void OnSynapseEvent(const FSynapseEvent& Event) override;
};

// MyActor.cpp
void AMyActor::OnSynapseEvent(const FSynapseEvent& Event)
{
    UE_LOG(LogTemp, Log, TEXT("Received Synapse event: %s"), *Event.EventName.ToString());
}
```

## 5. Broadcast an Event

```cpp
FSynapseEvent Event;
Event.EventName = TEXT("MyCustomEvent");
SynapseComponent->BroadcastEvent(Event);
```

## Next Steps

See [Advanced Usage](Guides-‐-Advanced-Usage) for custom event payloads and network replication.