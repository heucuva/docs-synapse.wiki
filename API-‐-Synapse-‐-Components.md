Synapse provides the following UActorComponent subclasses.

## USynapseComponent

`USynapseComponent` is the primary component that enables Synapse functionality on any Actor.

### Header

```cpp
#include "SynapseComponent.h"
```

### Class Hierarchy

```
UObject
└── UActorComponent
    └── USynapseComponent
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `bAutoActivate` | `bool` | Automatically activates the component on BeginPlay. |
| `TickInterval` | `float` | Override for the per-component tick interval. |

### Methods

| Method | Description |
|--------|-------------|
| `Activate(bool bReset)` | Activates the component. |
| `Deactivate()` | Deactivates the component. |
| `IsReady() const` | Returns `true` when the component is fully initialized. |
| `BroadcastEvent(const FSynapseEvent& Event)` | Dispatches an event to all registered listeners. |

### Blueprint Callable

All public methods are marked `BlueprintCallable` and accessible from Blueprints.