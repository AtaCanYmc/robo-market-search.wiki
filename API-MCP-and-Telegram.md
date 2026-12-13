# REST API, MCP ve Telegram

## REST API (`robo-api`)

`[api]` kurulumu sonrasında FastAPI sunucusunu başlatın:

```bash
robo-api
# Varsayılan: http://localhost:8000 (/docs, /redoc, /openapi.json, /health)
```

```bash
curl http://localhost:8000/health
curl -X POST http://localhost:8000/api/v1/search \
  -H "Content-Type: application/json" \
  -d '{"query":"ESP32","limit":3}'
```

- REST yanıtındaki ürün adı alanı `title`, Python SDK `Product` modelindeki alan `name` olarak adlandırılır.
- `/api/v1/agent/*` uç noktaları istek başına BYOK başlıklarını kabul eder (`X-Provider`, `X-API-Key`, `X-OpenAI-API-Key`, `X-OpenAI-Base-URL`, `X-Base-URL`, `X-OpenAI-Model`, `X-Gemini-API-Key`, `X-Anthropic-API-Key`, `Authorization: Bearer ...`). Öncelik sırası: istek gövdesi > `X-OpenAI-API-Key` > `Authorization: Bearer` > `X-API-Key` > sağlayıcıya özel başlık.
- Teklif takip listesi (`/api/v1/watchlist/*`) kullanıcıya özel `X-Watch-Key` UUID başlığıyla çalışır ve gözlemleri sunucudaki SQLite dosyasında saklar.

Tam sözleşme: [docs/api.md](https://github.com/AtaCanYmc/robo-market-search/blob/main/docs/api.md)

---

## MCP Sunucusu (`robo-mcp`)

`[mcp]` kurulumundan sonra MCP istemcinize stdio sunucusu ekleyin:

```json
{
  "mcpServers": {
    "robo-market-search": {
      "command": "robo-mcp",
      "args": []
    }
  }
}
```

- `search_electronic_components(query: str, limit_per_store: int = 5)` aracını sunar.
- Sepet optimizasyonu MCP üzerinden sunulmaz; sepet planlaması için [CLI](CLI-and-Cart), [SDK](SDKs) veya REST API kullanın.

Ayrıntılar: [docs/mcp.md](https://github.com/AtaCanYmc/robo-market-search/blob/main/docs/mcp.md)

---

## Telegram Bot (`robo-bot`)

`[bot]` kurulumu sonrasında bot token'ını verip başlatın:

```bash
TELEGRAM_BOT_TOKEN="123456:ABC..." robo-bot
```

Bot long polling kullanır; Telegram sohbetinde `/ara ESP32` komutuyla arama yapılabilir.

Ayrıntılar: [docs/telegram.md](https://github.com/AtaCanYmc/robo-market-search/blob/main/docs/telegram.md)
