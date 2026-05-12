# SellerLens AI - x402 Pay-Per-Use API 🤖💰

AI cross-border e-commerce toolkit with **x402 micropayments**. 
OpenAI-compatible endpoints. Pay 0.001 USDC per request on **Base chain**.

## ✨ Features

- **OpenAI Compatible**: /v1/chat/completions, /v1/embeddings, /v1/models
- **32 x402 Endpoints**: Amazon listing generation, keyword research, market analysis, LLM proxy, and more
- **No API Key Required**: Pay per request with USDC on Base chain
- **Agent-Ready**: Discover via /llms.txt, OpenAPI spec, AI plugin manifest

## 🔌 Quick Start

{"object": "list", "data": [{"id": "deepseek-v4-flash", "object": "model", "created": 1700000000, "owned_by": "deepseek"}, {"id": "deepseek-v4-pro", "object": "model", "created": 1700000001, "owned_by": "deepseek"}, {"id": "gpt-4o-mini", "object": "model", "created": 1700000002, "owned_by": "openai-internal"}]}{"x402Version": 2, "error": "Payment required", "resource": {"url": "/v1/chat/completions", "description": "AI Chat/Completion (DeepSeek proxy)", "mimeType": null}, "payment": {"network": "eip155:8453", "asset": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913", "amount": "1000", "amount_human": "0.001", "symbol": "USDC", "payTo": "0x7856FE8F03E7E5C7bdB4082f0a2A82ecE20E008c", "usdc_contract": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913", "instructions": "Send 0.001 USDC on Base chain to 0x7856FE8F03E7E5C7bdB4082f0a2A82ecE20E008c, then retry with X-Payment-Tx header containing the transaction hash."}, "payment_id": "a21a21c3bdce4d19a7e7348844098a30", "timestamp": 1778555255}{"x402Version": 2, "error": "Payment required", "resource": {"url": "/v1/chat/completions", "description": "AI Chat/Completion (DeepSeek proxy)", "mimeType": null}, "payment": {"network": "eip155:8453", "asset": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913", "amount": "1000", "amount_human": "0.001", "symbol": "USDC", "payTo": "0x7856FE8F03E7E5C7bdB4082f0a2A82ecE20E008c", "usdc_contract": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913", "instructions": "Send 0.001 USDC on Base chain to 0x7856FE8F03E7E5C7bdB4082f0a2A82ecE20E008c, then retry with X-Payment-Tx header containing the transaction hash."}, "payment_id": "93d86d98042c41c4b29d9f82fac4c9b0", "timestamp": 1778555256}

## 💳 x402 Payment

| Chain | Token | Price | Pay To |
|-------|-------|-------|--------|
| Base (eip155:8453) | USDC | from 0.0003 USDC | 0x7856FE8F03E7E5C7bdB4082f0a2A82ecE20E008c |

## 📡 API Endpoints

All endpoints use x402: first call returns HTTP 402 with payment details,
second call (with X-Payment-Tx header) returns the actual data.

### AI Services (DeepSeek-powered)
- `POST /v1/chat/completions` - 0.001 USDC
- `POST /v1/embeddings` - 0.0003 USDC
- `GET /v1/models` - FREE

### Amazon/E-commerce
- `POST /api/v1/listing/generate` - AI Amazon Listing generation
- `POST /api/v1/keyword/research` - Keyword research
- `POST /api/v1/market/trends` - Category trend data
- Plus 27 more endpoints

## 🔍 Agent Discovery

- `/llms.txt` - Standard AI discovery file
- `/openapi.json` - OpenAPI 3.0 spec
- `/.well-known/ai-plugin.json` - ChatGPT plugin manifest
- `/v1/models` - Model listing

## 🏗 Architecture



## 📄 License

MIT
