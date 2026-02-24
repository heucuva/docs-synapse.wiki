## Installing from the Marketplace

Synapse is available through the Unreal Engine Marketplace. Once purchased:

1. Open the **Epic Games Launcher**.
2. Navigate to **Library → Vault**.
3. Locate **Synapse** and click **Install to Engine** or **Add to Project**.

## Installing from Source

To build Synapse from the source repository:

1. Clone the repository into your project's `Plugins/` directory:

   ```bash
   cd MyProject/Plugins
   git clone https://github.com/heucuva/synapse Synapse
   ```

2. Regenerate your project files:
   - **Windows**: Right-click your `.uproject` file and select **Generate Visual Studio project files**.
   - **macOS**: Run `GenerateProjectFiles.command` from the Unreal Engine installation.

3. Build the project in Visual Studio or Xcode.

## Verifying the Installation

After installing, confirm the plugin appears in **Edit → Plugins** under the **Gameplay** category with the version number displayed.

## Requirements

| Component | Minimum Version |
|-----------|----------------|
| Unreal Engine | 5.0 |
| Visual Studio | 2022 (v17.0) |
| Windows SDK | 10.0.18362.0 |
| Xcode | 14.0 |

## Uninstalling

To remove Synapse from a project, disable it in the Plugins window and delete the `Plugins/Synapse` folder (if installed from source).