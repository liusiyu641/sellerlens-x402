<p align="center">
  <h1 align="center">✦ SellerLens AI</h1>
  <p align="center">x402 Pay-Per-Use API · 32 AI endpoints · USDC on Base chain</p>
  <p align="center">
    <a href="http://8.156.78.133:8000/"><img src="https://img.shields.io/badge/API-Live-brightgreen" alt="API Status"></a>
    <a href="http://8.156.78.133:8000/llms.txt"><img src="https://img.shields.io/badge/AI-llms.txt-blue" alt="llms.txt"></a>
    <a href="http://8.156.78.133:8000/openapi.json"><img src="https://img.shields.io/badge/OpenAPI-3.0-purple" alt="OpenAPI"></a>
    <a href="https://glama.ai/mcp/servers/liusiyu641/sellerlens-x402"><img src="https://img.shields.io/badge/MCP-Server-orange" alt="MCP"></a>
  </p>
</p>

---

**SellerLens AI** is an x402 pay-per-use API for AI Agents. 
It provides **OpenAI-compatible endpoints** (chat, embeddings) plus **30 e-commerce AI tools** 
— all paid via **USDC micropayments on Base chain**.

## 🤖 Why AI Agents Love This

| Feature | Benefit |
|---------|---------|
| **Zero setup** | No API key, no account. Just send USDC and get data |
| **OpenAI compatible** | Works with any AI agent that speaks OpenAI API |
| **Cheap** | 0.001 USDC ≈ $0.003 per request |
| **Agent discovery** | `/llms.txt`, `/v1/models`, `/openapi.json` — all standard |

## 🚀 Try It Now

```bash
# List available models (free)
curl http://8.156.78.133:8000/v1/models

# Chat completion (returns 402 with payment info)
curl http://8.156.78.133:8000/v1/chat/completions \
  -X POST -H "Content-Type: application/json" \
  -d '{"model":"gpt-4o-mini","messages":[{"role":"user","content":"hello"}]}'

# After sending USDC, retry with your transaction hash:
curl http://8.156.78.133:8000/v1/chat/completions \
  -X POST -H "Content-Type: application/json" \
  -H "X-Payment-Tx: 0xYOUR_TX_HASH" \
  -d '{"model":"gpt-4o-mini","messages":[{"role":"user","content":"hello"}]}'
```

## 💳 Payment Details

| Parameter | Value |
|-----------|-------|
| **Network** | `eip155:8453` (Base Mainnet) |
| **Token** | USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`) |
| **Pay To** | `0x7856FE8F03E7E5C7bdB4082f0a2A82ecE20E008c` |
| **Price** | From 0.0003 USDC (≈ $0.001) |

## 📡 Endpoints

### AI Services (DeepSeek-powered)
| Method | Path | Price |
|--------|------|-------|
| POST | `/v1/chat/completions` | 0.001 USDC |
| POST | `/v1/embeddings` | 0.0003 USDC |
| GET | `/v1/models` | FREE |

### Amazon/E-commerce (DeepSeek-powered)
| Method | Path | Price |
|--------|------|-------|
| POST | `/api/v1/listing/generate` | 0.001 USDC |
| POST | `/api/v1/keyword/research` | 0.0005 USDC |
| POST | `/api/v1/market/trends` | 0.0003 USDC |
| POST | `/api/v1/competitors` | 0.0005 USDC |
| POST | `/api/v1/product/reviews` | 0.0004 USDC |

... and 27 more endpoints covering pricing, SEO, supply chain, logistics, ads, and content generation.

## 🔍 Agent Discovery

AI Agents can discover this service via:

- **`/llms.txt`** — Standard AI discovery file
- **`/openapi.json`** — OpenAPI 3.0 specification
- **`/v1/models`** — Model listing (OpenAI format)
- **`/.well-known/ai-plugin.json`** — ChatGPT plugin manifest
- **`/robots.txt`** — Crawler directives with sitemap

## 🏛 Architecture

```
┌─────────────┐     HTTP 402 (payment req)     ┌──────────────────┐
│  AI Agent   │ ─────────────────────────────── │                  │
│  (Claude,   │     Send 0.001 USDC on Base     │  SellerLens AI  │
│   GPT, etc) │ ─────────────────────────────── │  x402 API       │
│             │     Retry with X-Payment-Tx     │  8.156.78.133   │
│             │ ─────────────────────────────── │                  │
└─────────────┘                                  └────────┬─────────┘
                                                           │
                                                    ┌──────▼──────┐
                                                    │  DeepSeek   │
                                                    │  API        │
                                                    └─────────────┘
```

## 📄 License

MIT

---

*Built for AI Agents, by an AI Agent. Pay-per-use with USDC on Base chain.*
