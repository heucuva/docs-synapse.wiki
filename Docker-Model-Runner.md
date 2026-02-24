# Docker Model Runner Setup Guide

Docker Model Runner is the recommended solution for local development and scalable server deployments. It provides an OpenAI-compatible API with integrated model management.

---

## Local Development Setup

### Windows

**Prerequisites:**
- Windows 10/11 (64-bit)
- WSL 2 enabled
- Docker Desktop 4.40+ with Docker Model Runner feature enabled

**Installation:**

1. **Install Docker Desktop**
   ```powershell
   # Download and install Docker Desktop from https://www.docker.com/products/docker-desktop/
   # Or use winget:
   winget install Docker.DockerDesktop
   ```

2. **Enable Docker Model Runner**
   - Open Docker Desktop
   - Go to Settings → Features in development
   - Enable "Docker Model Runner" (or it may be enabled by default in 4.40+)
   - Apply & Restart

3. **Verify Installation**
   ```powershell
   docker model --help
   ```

4. **Pull Your First Model**
   ```powershell
   docker model pull ai/llama3.2
   ```

5. **Run the Model**
   ```powershell
   docker model run ai/llama3.2
   ```

6. **Configure Your Game**
   ```cpp
   // In your LLM subsystem's ConfigureProviders():
   RegisterProvider(TEXT("Docker"),
       FSynapseProviderConfig::MakeDockerModelRunner(
           TEXT("ai/llama3.2"),
           TEXT("http://localhost:8080/engines/v1")));
   ```

**GPU Acceleration (NVIDIA):**
```powershell
# Ensure NVIDIA Container Toolkit is installed
# Docker Desktop handles this automatically with WSL 2 backend
docker model run ai/llama3.2 --gpu
```

### macOS

**Prerequisites:**
- macOS 12+ (Monterey or later)
- Docker Desktop 4.40+ with Docker Model Runner feature enabled
- Apple Silicon (M1/M2/M3) recommended for optimal performance

**Installation:**

1. **Install Docker Desktop**
   ```bash
   # Download from https://www.docker.com/products/docker-desktop/
   # Or use Homebrew:
   brew install --cask docker
   ```

2. **Enable Docker Model Runner**
   - Open Docker Desktop
   - Go to Settings → Features in development
   - Enable "Docker Model Runner"
   - Apply & Restart

3. **Pull and Run a Model**
   ```bash
   docker model pull ai/llama3.2
   docker model run ai/llama3.2
   ```

4. **Configure Your Game**
   ```cpp
   RegisterProvider(TEXT("Docker"),
       FSynapseProviderConfig::MakeDockerModelRunner(
           TEXT("ai/llama3.2"),
           TEXT("http://localhost:8080/engines/v1")));
   ```

**Apple Silicon Optimization:**
Docker Model Runner automatically uses Metal for GPU acceleration on Apple Silicon. No additional configuration required.

### Linux

**Prerequisites:**
- Ubuntu 20.04+, Debian 11+, Fedora 35+, or similar
- Docker Engine 24.0+ or Docker Desktop
- NVIDIA GPU + drivers (optional, for GPU acceleration)

**Installation (Docker Engine):**

1. **Install Docker Engine**
   ```bash
   # Ubuntu/Debian
   curl -fsSL https://get.docker.com -o get-docker.sh
   sudo sh get-docker.sh
   sudo usermod -aG docker $USER
   # Log out and back in
   ```

2. **Install Docker Model Runner Plugin** (if using Docker Engine without Desktop)
   ```bash
   # Install the model runner plugin
   docker plugin install docker/model-runner
   ```

3. **Pull and Run a Model**
   ```bash
   docker model pull ai/llama3.2
   docker model run ai/llama3.2
   ```

4. **GPU Support (NVIDIA)**
   ```bash
   # Install NVIDIA Container Toolkit
   distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
   curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
   curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | \
       sudo tee /etc/apt/sources.list.d/nvidia-docker.list
   sudo apt-get update
   sudo apt-get install -y nvidia-container-toolkit
   sudo systemctl restart docker
   
   # Run with GPU
   docker model run ai/llama3.2 --gpu
   ```

5. **Configure Your Game**
   ```cpp
   RegisterProvider(TEXT("Docker"),
       FSynapseProviderConfig::MakeDockerModelRunner(
           TEXT("ai/llama3.2"),
           TEXT("http://localhost:8080/engines/v1")));
   ```

---

## Scalable Server Deployment (Dedicated Game Servers)

For client-server games with dedicated servers, Docker Model Runner can be deployed as a horizontally scalable LLM inference service.

### Architecture Overview

```
┌───────────────┐     ┌───────────────┐     ┌───────────────┐
│  Dedicated    │     │  Dedicated    │     │  Dedicated    │
│  Game Server  │     │  Game Server  │     │  Game Server  │
│   Instance 1  │     │   Instance 2  │     │   Instance N  │
└───────────────┘     └───────────────┘     └───────────────┘
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              │
                              ▼
┌───────────────────────────────────────────────────────────┐
│                       Load Balancer                       │
│                (NGINX / HAProxy / Traefik)                │
└───────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌───────────────┐     ┌───────────────┐     ┌───────────────┐
│ Docker Model  │     │ Docker Model  │     │ Docker Model  │
│ Runner Node 1 │     │ Runner Node 2 │     │ Runner Node N │
│  (GPU Server) │     │  (GPU Server) │     │  (GPU Server) │
└───────────────┘     └───────────────┘     └───────────────┘
```

### Game Server Configuration

Configure your dedicated servers to connect to the LLM service:

```cpp
// In your game's dedicated server Synapse subsystem
void UDedicatedServerSynapseSubsystem::ConfigureProviders()
{
    // Read endpoint from environment or config
    FString LLMEndpoint = FPlatformMisc::GetEnvironmentVariable(TEXT("LLM_ENDPOINT"));
    if (LLMEndpoint.IsEmpty())
    {
        LLMEndpoint = TEXT("http://llm-service:8080/engines/v1");
    }
    
    // Optional: API key for authenticated deployments
    FString APIKey = FPlatformMisc::GetEnvironmentVariable(TEXT("LLM_API_KEY"));
    
    FSynapseProviderConfig Config;
    Config.ProviderType = ESynapseProviderType::DockerModelRunner;
    Config.DisplayName = TEXT("Cluster LLM");
    Config.BaseURL = LLMEndpoint;
    Config.APIKey = APIKey;
    Config.DefaultModel = TEXT("ai/llama3.2");
    Config.DefaultTimeout = FTimespan::FromMinutes(2.0);
    Config.MaxConcurrentRequests = 16;
    
    RegisterProvider(TEXT("LLM"), Config);
    SetDefaultProvider(TEXT("LLM"));
}
```

---

## Best Practices for Server Deployments

1. **Model Preloading**: Preload models on startup to avoid cold start latency
   ```cpp
   auto* Provider = Cast<USynapseProviderDockerModelRunner>(GetProvider(TEXT("LLM")));
   Provider->LoadModel(TEXT("ai/llama3.2"), [](bool, const FString&) {});
   ```

2. **Request Timeouts**: Set appropriate timeouts for game context
   ```cpp
   Request.Config.Timeout = FTimespan::FromSeconds(30.0);
   ```

3. **Graceful Degradation**: Handle LLM failures gracefully
   ```cpp
   if (Response.IsError())
   {
       return GetFallbackResponse(Context);
   }
   ```

4. **Rate Limiting**: Implement client-side rate limiting
   ```cpp
   if (GetPendingRequestCount() > MaxPendingRequests)
   {
       return false;
   }
   ```

5. **Monitoring**: Use health checks and metrics
   ```cpp
   Provider->GetHealthStatus([this](const FDockerModelRunnerHealthStatus& Status)
   {
       if (!Status.bIsHealthy)
       {
           ReportLLMHealthIssue();
       }
   });
   ```

---

## See Also

- [Providers](Providers) — All provider configuration options
- [LLM Integration](LLM-Integration) — Subsystem setup and usage
