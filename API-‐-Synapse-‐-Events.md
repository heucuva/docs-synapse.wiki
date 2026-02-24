Synapse uses an event-based system for communication between components and actors.

## FSynapseEvent

`FSynapseEvent` is the base struct for all Synapse events.

### Header

```cpp
#include "SynapseEvent.h"
```

### Fields

| Field | Type | Description |
|-------|------|-------------|
| `EventName` | `FName` | Identifies the type of event. |
| `Payload` | `TMap<FName, FString>` | Arbitrary key-value data attached to the event. |
| `Source` | `TWeakObjectPtr<UObject>` | The object that originated the event. |
| `Timestamp` | `double` | World time (in seconds) when the event was created. |

## Dispatching Events

Use `USynapseComponent::BroadcastEvent` to dispatch an event to all registered listeners:

```cpp
FSynapseEvent Event;
Event.EventName = TEXT("OnPlayerReady");
Event.Payload.Add(TEXT("PlayerID"), FString::FromInt(PlayerId));
SynapseComponent->BroadcastEvent(Event);
```

## Subscribing to Events

Implement `ISynapseInterface::OnSynapseEvent` on any Actor that should receive events:

```cpp
void AMyActor::OnSynapseEvent(const FSynapseEvent& Event)
{
    if (Event.EventName == TEXT("OnPlayerReady"))
    {
        // Handle the event
    }
}
```

## Built-in Event Names

| Event Name | Trigger |
|------------|---------|
| `OnSynapseReady` | Fired when the Synapse subsystem finishes initialization. |
| `OnConnectionEstablished` | Fired when a new network connection is made. |
| `OnConnectionLost` | Fired when a network connection is dropped. |