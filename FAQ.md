# FAQ

## General

**Q: What versions of Unreal Engine does Synapse support?**

Synapse supports Unreal Engine 5.0 and later.

---

**Q: Does Synapse work with Blueprints only, or do I need C++?**

Synapse is fully usable from Blueprints. All public methods are `BlueprintCallable` and all interfaces have Blueprint implementations. C++ is only required if you want to extend the plugin itself.

---

**Q: Is Synapse multiplayer-ready?**

Yes. `USynapseComponent` supports UE5's native replication system. Events broadcast on the server are forwarded to all connected clients.

---

## Installation

**Q: The plugin doesn't appear in Edit → Plugins after installation.**

Ensure the plugin folder is in either the engine `Plugins/` directory or your project's `Plugins/` directory, and that the `.uplugin` file is present at the root of the plugin folder.

---

**Q: I'm getting linker errors after adding "Synapse" to Build.cs.**

Make sure you regenerated project files after adding the plugin. On Windows, right-click your `.uproject` and select **Generate Visual Studio project files**.

---

## Usage

**Q: My Actor isn't receiving events even though it implements ISynapseInterface.**

Make sure the Actor is registered with a `USynapseComponent` in the same world. The component must be active (`bAutoActivate = true` or manually called `Activate()`).

---

**Q: How do I send an event only to a specific Actor?**

Include the target's Synapse ID in the event payload, and filter on the receiving end using `GetSynapseID()`.