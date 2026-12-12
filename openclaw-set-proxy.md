
## 5. Configure OpenClaw to use your proxy

This step is particularly important in your environment, considering the network connectivity issue you encountered during npm installation.

The proxy you configured for npm does **not** automatically configure OpenClaw's runtime network connection.

Your architecture should look like this:

```text
Ubuntu
│
├── Browser
├── npm
└── OpenClaw Gateway
        │
        ▼
  HTTP Proxy
  127.0.0.1:10809
        │
        ▼
  OpenAI Servers
        │
        ▼
    AI Models
```

### Step 1: Check your proxy service

Assuming you are still using HTTP proxy port `10809`:

```bash
ss -lntp | grep 10809
```

Test connectivity to OpenAI:

```bash
curl -I -x http://127.0.0.1:10809 \
  https://api.openai.com/v1/models
```

An HTTP `401 Unauthorized` response is normal for this test because you have not provided API credentials. It indicates that the endpoint is reachable.

### Step 2: Configure terminal proxy variables

These are useful for command-line authentication and supporting processes.

```bash
export http_proxy="http://127.0.0.1:10809"
export https_proxy="$http_proxy"

export HTTP_PROXY="$http_proxy"
export HTTPS_PROXY="$https_proxy"

export no_proxy="localhost,127.0.0.1,::1"
export NO_PROXY="$no_proxy"

export NODE_USE_ENV_PROXY=1
```

### Step 3: Configure OpenClaw's native proxy

OpenClaw provides its own managed proxy configuration. This is preferable to relying exclusively on shell environment variables.

```bash
openclaw config set proxy.proxyUrl http://127.0.0.1:10809
```

Ensure local Gateway communication remains direct:

```bash
openclaw config set proxy.loopbackMode gateway-only
```

Verify the configuration:

```bash
openclaw config get proxy
```

The expected configuration is similar to:

```json
{
  "proxyUrl": "http://127.0.0.1:10809",
  "loopbackMode": "gateway-only"
}
```

This allows OpenClaw to route its supported external HTTP and WebSocket connections through your proxy while keeping local Gateway connections direct. [OpenClaw](https://docs.openclaw.ai/security/network-proxy?utm_source=chatgpt.com)

### Step 4: Reinstall the Gateway service configuration

Because your Gateway runs as a background systemd service, it may not inherit environment variables from your terminal.

```bash
openclaw gateway install --force
openclaw gateway restart
```

Check the service:

```bash
openclaw gateway status
```

Run diagnostics:

```bash
openclaw doctor
```

---

## 6. Configure OpenAI through the web dashboard

If you prefer a graphical interface instead of CLI commands, OpenClaw also supports model configuration through its dashboard.

```bash
openclaw dashboard
```

The default dashboard address is:

```text
http://127.0.0.1:18789
```

Navigate to:

```text
Settings
  └── Models
       └── Connect provider
            └── OpenAI
                 ├── Sign in with ChatGPT
                 ├── Codex login
                 └── API key
```

Select your authentication method, complete authorization, choose your model and test the connection.

---

## 7. Test your OpenAI model

Once authentication and proxy configuration are complete, execute:

```bash
openclaw models status
```

```bash
openclaw gateway status
```

```bash
openclaw models status --probe --probe-provider openai
```

Open the dashboard:

```bash
openclaw dashboard
```

Start a new conversation and send:

> Please introduce yourself, identify your configured AI model, and explain your available capabilities. Do not execute any system commands or modify any files.

You can also monitor OpenClaw logs in another terminal:

```bash
openclaw logs --follow
```

## 8. Common errors and solutions

| Error | Possible cause | Solution |
|---|---|---|
| `ECONNRESET` | Unstable network or proxy | Check proxy connectivity |
| `ETIMEDOUT` | Network connection timeout | Check OpenClaw proxy configuration |
| `401 Unauthorized` | Invalid or expired credentials | Authenticate again |
| `403 Forbidden` | Account, permission or access restriction | Check account eligibility |
| `429 Too Many Requests` | Rate or subscription usage limit | Check usage limits |
| `insufficient_quota` | API billing or credit problem | Check API billing |
| `Model not found` | Incorrect model ID or unavailable model | List available models |
| `502 Bad Gateway` | Proxy or upstream problem | Check proxy logs |
| `Handshake not finished` | WebSocket or proxy routing issue | Check proxy and loopback configuration |
| `Missing API key` | Authentication not configured | Configure the provider credential |

Useful troubleshooting commands:

```bash
openclaw doctor
```

```bash
openclaw models auth list --provider openai
```

```bash
openclaw config get proxy
```

```bash
journalctl --user -u openclaw-gateway.service -n 100
```

---
