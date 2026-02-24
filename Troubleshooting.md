## Plugin Won't Load

**Symptom**: The Synapse plugin does not appear in the Plugins list or fails to load.

**Solutions**:
1. Verify the `.uplugin` file is present in the plugin folder.
2. Check the Output Log for `LogPluginManager` errors at startup.
3. Confirm the engine version in the `.uplugin` matches your UE5 installation.

---

## Linker Errors

**Symptom**: Build fails with unresolved external symbols referencing `Synapse`.

**Solutions**:
1. Confirm `"Synapse"` is in `PublicDependencyModuleNames` in your `.Build.cs`.
2. Regenerate project files and rebuild.
3. Check that the plugin is enabled in **Edit → Plugins**.

---

## Events Not Being Received

**Symptom**: `OnSynapseEvent` is never called on an Actor that implements `ISynapseInterface`.

**Solutions**:
1. Verify `USynapseComponent` is added to the broadcasting Actor and is active.
2. Confirm the receiving Actor implements `ISynapseInterface` (both the UInterface class and the native interface class).
3. Enable debug logging (`bEnableDebugLogging = true`) and inspect the Output Log for event dispatch traces.

---

## Multiplayer: Events Only Received on Server

**Symptom**: In a multiplayer session, events are dispatched on the server but clients don't receive them.

**Solutions**:
1. Ensure `bReplicates = true` on the owning Actor and `SetIsReplicated(true)` on the `USynapseComponent`.
2. Verify the client Actors also have `ISynapseInterface` implemented.
3. Check network role (`GetLocalRole()`) to confirm replication is set up correctly.

---

## High CPU Usage

**Symptom**: Profiler shows Synapse consuming excessive CPU time.

**Solutions**:
1. Reduce `TickRate` in **Project Settings → Plugins → Synapse**.
2. Decrease `TickInterval` on individual `USynapseComponent` instances.
3. Use filtered subscriptions to reduce per-event processing overhead (see [Advanced Usage](../guides/advanced-usage.md)).