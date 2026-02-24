Synapse exposes several settings through **Edit → Project Settings → Plugins → Synapse**.

## Editing Configuration Directly

You can also edit configuration values directly in `Config/DefaultGame.ini`:

```ini
[/Script/Synapse.SynapseSettings]
+Providers=(ProviderName="Qwen3",Config=(ProviderType=LMStudio,DisplayName="",BaseURL="http://127.0.0.1:1234/v1",Version="",APIKey="",DefaultModel="qwen/qwen3-14b",OrganizationId="",AdditionalHeaders=(),DefaultTimeout=+00000000.00:01:00.000000000,MaxConcurrentRequests=4,bEnabled=True,bUseBackgroundThread=True))
DefaultProviderName=Qwen3
ProviderTable=/Game/LLM/DT_LLMProviders.DT_LLMProviders
```

## Per-Platform Overrides

Platform-specific overrides go in the corresponding config file, e.g.:
- `Config/Windows/WindowsGame.ini`
- `Config/Linux/LinuxGame.ini`