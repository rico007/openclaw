---
summary: "Configure Kimi Coding (Kimi Code subscription) as an LLM provider"
read_when:
  - You have a Kimi Code subscription and want to use it with OpenClaw
  - You need to configure the Kimi Coding API key
title: "Kimi Coding"
---

# Kimi Coding

Kimi Coding is the API for [Kimi Code](https://www.kimi.com/code) - a coding assistant powered by Moonshot AI's Kimi K2.5 model.

## Prerequisites

- A Kimi Code subscription from [kimi.com/code](https://www.kimi.com/code)
- Your Kimi API key (starts with `sk-kimi-`)

## Configuration

### 1. Set the API Key

Add your Kimi API key to your OpenClaw configuration:

```json
{
  "env": {
    "KIMI_API_KEY": "sk-kimi-..."
  }
}
```

Or set it via environment variable:
```bash
export KIMI_API_KEY="sk-kimi-..."
```

### 2. Set as Default Model

Configure Kimi Coding as your default model:

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "kimi-coding/kimi-for-coding"
      },
      "models": {
        "kimi-coding/kimi-for-coding": {
          "alias": "Kimi for Coding"
        }
      }
    }
  }
}
```

### 3. Full Configuration Example

```json5
{
  env: {
    KIMI_API_KEY: "sk-kimi-..."
  },
  agents: {
    defaults: {
      model: {
        primary: "kimi-coding/kimi-for-coding"
      },
      models: {
        "kimi-coding/kimi-for-coding": {
          alias: "Kimi for Coding"
        }
      }
    }
  },
  models: {
    providers: {
      "kimi-coding": {
        baseUrl: "https://api.kimi.com/coding/v1",
        api: "openai-completions",
        apiKey: "KIMI_API_KEY",
        headers: {
          "User-Agent": "claude-code/1.0"
        },
        models: [
          {
            id: "kimi-for-coding",
            name: "Kimi for Coding",
            reasoning: true,
            input: ["text", "image"],
            cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
            contextWindow: 262144,
            maxTokens: 8192
          }
        ]
      }
    }
  }
}
```

## Notes

- Kimi Coding uses the OpenAI-compatible API at `https://api.kimi.com/coding/v1`
- The API requires a `User-Agent: claude-code/1.0` header for compatibility
- Model ID is `kimi-for-coding` (not `kimi-k2.5` which is for Moonshot API)
- Kimi Coding is separate from Moonshot AI - they use different API endpoints and keys

## Troubleshooting

### "ROLE_UNSPECIFIED" Error

If you see this error, ensure your configuration includes the correct headers:
```json
"headers": {
  "User-Agent": "claude-code/1.0"
}
```

### "Message ordering conflict"

This can occur if the session transcript has issues. Try `/new` to start a fresh session.

## Differences from Moonshot API

| Feature | Moonshot API | Kimi Coding |
|---------|-------------|-------------|
| API Endpoint | `api.moonshot.ai/v1` | `api.kimi.com/coding/v1` |
| API Key Prefix | `sk-moonshot-...` | `sk-kimi-...` |
| Model ID | `kimi-k2.5` | `kimi-for-coding` |
| Subscription | Pay-per-use | Kimi Code subscription |
