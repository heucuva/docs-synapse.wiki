Synapse exposes the following UInterface types for use in C++ and Blueprints.

## ISynapseInterface

`ISynapseInterface` is the primary interface that any Actor can implement to participate in the Synapse system.

### Header

```cpp
#include "SynapseInterface.h"
```

### Methods

| Method | Description |
|--------|-------------|
| `OnSynapseEvent(const FSynapseEvent& Event)` | Called when a Synapse event is dispatched to this actor. |
| `GetSynapseID() const` | Returns the unique Synapse identifier for this actor. |

### Implementing the Interface (C++)

```cpp
UCLASS()
class MYGAME_API AMyActor : public AActor, public ISynapseInterface
{
    GENERATED_BODY()

public:
    virtual void OnSynapseEvent(const FSynapseEvent& Event) override;
    virtual FName GetSynapseID() const override;
};
```

### Implementing the Interface (Blueprint)

Add `ISynapseInterface` to a Blueprint class via the **Class Settings → Interfaces** panel, then implement the event nodes in the Event Graph.