This guide covers advanced Synapse patterns for production projects.

## Custom Event Payloads

Add structured data to events using the `Payload` map:

```cpp
FSynapseEvent Event;
Event.EventName = TEXT("OnItemPickup");
Event.Payload.Add(TEXT("ItemID"), TEXT("sword_001"));
Event.Payload.Add(TEXT("Quantity"), FString::FromInt(1));
SynapseComponent->BroadcastEvent(Event);
```

Receiving side:

```cpp
void AMyActor::OnSynapseEvent(const FSynapseEvent& Event)
{
    if (Event.EventName == TEXT("OnItemPickup"))
    {
        FString ItemID = Event.Payload.FindRef(TEXT("ItemID"));
        // Process pickup...
    }
}
```

## Filtered Subscriptions

To only receive specific event types, filter inside `OnSynapseEvent`:

```cpp
void AMyActor::OnSynapseEvent(const FSynapseEvent& Event)
{
    static const TSet<FName> HandledEvents = {
        TEXT("OnItemPickup"),
        TEXT("OnPlayerReady")
    };
    if (!HandledEvents.Contains(Event.EventName)) return;
    // Handle...
}
```

## Network Replication

`USynapseComponent` supports UE5 replication. Mark the component as replicated in your Actor constructor:

```cpp
AMyActor::AMyActor()
{
    bReplicates = true;
    SynapseComponent = CreateDefaultSubobject<USynapseComponent>(TEXT("SynapseComponent"));
    SynapseComponent->SetIsReplicated(true);
}
```

Events broadcast on the server are automatically forwarded to all connected clients that implement `ISynapseInterface`.

## Tick Rate Tuning

For performance-sensitive scenarios, reduce the component tick interval:

```cpp
SynapseComponent->TickInterval = 1.0f / 30.0f; // 30 Hz instead of default 60 Hz
```

## Debug Logging

Enable verbose Synapse logging at runtime:

```
Log LogSynapse Verbose
```

Or permanently via `Config/DefaultEngine.ini`:

```ini
[Core.Log]
LogSynapse=Verbose
```