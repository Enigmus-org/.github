
<div align="center">

<img src="https://enigmus.cc/images/enigmus-icon-96.png" width="96" alt="Enigmus">

# Enigmus

### Private AI, locally.

On-device intelligence for Mac, iPhone, and iPad.
Powered by Apple silicon and MLX.

[![Website](https://img.shields.io/badge/Website-enigmus.cc-007AFF?style=flat-square)](https://enigmus.cc/)
[![App Store](https://img.shields.io/badge/App_Store-Download-black?style=flat-square&logo=apple)](https://apps.apple.com/app/enigmus/id6771532268)
[![MLX](https://img.shields.io/badge/Powered_by-MLX-blue?style=flat-square)](https://github.com/ml-explore/mlx)
![Privacy](https://img.shields.io/badge/Privacy-On--Device-2ea44f?style=flat-square)

</div>

## About

Enigmus brings large language models directly to your Apple
devices. Inference happens on your hardware, giving you
control over your conversations and data.

No cloud inference. No accounts. No telemetry. Free.

## Capabilities

- **Local inference** — Powered by Apple's MLX framework.
- **Open-weight models** — Qwen, Gemma, Bonsai, and more.
- **Native experience** — Built for macOS, iOS, and iPadOS.
- **Reasoning** — Fast and thinking modes.
- **Offline intelligence** — No internet required for inference.
- **LLM Server** — OpenAI-compatible API for local integrations.
- **Tool calling** — Extend supported models with external tools.
- **Privacy by design** — Conversations stored on your device.

## For Developers

Enigmus exposes an OpenAI-compatible API, allowing developers
to integrate local language models into applications, coding
agents, scripts, and existing workflows.

Enable the LLM Server in Enigmus settings to get started.

```bash
curl http://127.0.0.1:31415/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "enigmus",
    "messages": [
      {
        "role": "user",
        "content": "Hello, Enigmus!"
      }
    ]
  }'
```

| Endpoint | Description |
|---|---|
| `POST /v1/chat/completions` | Chat completions |
| `GET /v1/models` | Model information |
| `GET /` | Browser-based chat |

## Supported Platforms

| Platform | Hardware |
|---|---|
| macOS | Apple silicon |
| iOS | iPhone 13 or newer |
| iPadOS | M1 or newer |

Model availability depends on device memory.

## Philosophy

We believe personal intelligence should remain personal.

AI should run on hardware you own, respect your privacy,
and work without unnecessary dependencies on cloud services.

## Resources

- [Official Website](https://enigmus.cc/)
- [Download Enigmus](https://apps.apple.com/app/enigmus/id6771532268)
- [Apple MLX](https://github.com/ml-explore/mlx)
- [RSS Feed](https://enigmus.cc/feed.xml)

---

<div align="center">

**Your device. Your data. Your AI.**

[enigmus.cc](https://enigmus.cc/)

</div>
