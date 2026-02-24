# Concepts

This page explains the core architecture and terminology used by Synapse.

## Plugin Architecture

Synapse is organized into two modules:

- **Synapse** (runtime): contains all gameplay-facing types — `USynapseComponent`, `ISynapseInterface`, `FSynapseEvent`, and the network layer.
- **SynapseEditor** (editor-only): adds in-editor tooling, the settings panel, and Blueprint node customizations.

## Key Concepts

### Synapse Component

`USynapseComponent` is the central hub on each participating Actor. It:
- Maintains a list of registered listeners (other Actors that implement `ISynapseInterface`)
- Dispatches `FSynapseEvent` structs to those listeners
- Handles replication when network play is enabled

### Events

An `FSynapseEvent` is a lightweight, named message with an optional key-value payload. Events flow from the broadcasting component to all registered `ISynapseInterface` implementors in the world.

### Interfaces

`ISynapseInterface` is an opt-in contract. Any Actor that implements it will receive Synapse events. This design avoids tight coupling — Actors only need to know about the interface, not about each other.

### Synapse ID

Each Actor that participates in Synapse can expose a unique `FName` identifier via `GetSynapseID()`. This ID can be used in event payloads to address specific targets.

## Lifecycle

```
BeginPlay
  └── USynapseComponent::Activate
        └── Registers with the Synapse subsystem
              └── OnSynapseReady event fired
                    └── Regular BroadcastEvent calls possible
EndPlay
  └── USynapseComponent::Deactivate
        └── Unregisters from the Synapse subsystem
```