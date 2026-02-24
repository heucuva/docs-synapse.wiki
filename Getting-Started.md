This guide walks you through integrating the Synapse UE5 plugin into your Unreal Engine 5 project for the first time.

## Prerequisites

- Unreal Engine 5.0 or later
- Visual Studio 2022 (Windows) or Xcode 14+ (macOS)
- Basic familiarity with UE5 project structure

## Steps

### 1. Install the Plugin

Follow the [Installation](Installation) guide to add Synapse to your project.

### 2. Enable the Plugin

1. Open your UE5 project.
2. Navigate to **Edit → Plugins**.
3. Search for **Synapse** in the plugin list.
4. Enable the checkbox next to Synapse.
5. Restart the editor when prompted.

### 3. Configure the Plugin

After enabling the plugin, open the Synapse settings under **Edit → Project Settings → Plugins → Synapse** and follow the [Configuration](configuration.md) guide.

### 4. Add Synapse to Your Build

In your project's `Build.cs` file, add `"Synapse"` to the `PublicDependencyModuleNames` list:

```csharp
PublicDependencyModuleNames.AddRange(new string[] {
    "Core",
    "CoreUObject",
    "Engine",
    "Synapse"
});
```

### 5. Next Steps

- Explore the [API Reference](Api) to learn about available components and interfaces.
- Follow the [Basic Setup guide](Guides-‐-Basic-Setup) for a hands-on walkthrough.