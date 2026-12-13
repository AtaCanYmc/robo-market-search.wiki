# Yapılandırma ve Barındırma

## Önbellek ve Çalışma Zamanı Ayarları

| Bileşen | Ayar ve depolama davranışı |
| :--- | :--- |
| **SDK önbelleği** | `UnifiedSearchClient(use_cache=True, cache_ttl_seconds=7200)` ile kontrol edilir. Varsayılan SQLite (`~/.cache/robo_market_search/search_cache.db`); `ROBO_REDIS_URL` ve `[redis]` ekiyle Redis seçilir. |
| **Servis önbelleği** | `ServiceCache` yalnızca SQLite (`search_cache.db`) kullanır; unified önbellekten ayrıdır. |
| **Harici eklentiler** | `ROBO_STORE_PLUGINS=mystore` (virgülle ayrılmış açık seçim listesi). |
| **REST API (`robo-api`)** | Ortam değişkenlerini ve çalışma dizinindeki `.env` dosyasını okur: `HOST`, `PORT`, `DEBUG`, `LOG_LEVEL`, `CORS_ORIGINS`, `API_V1_PREFIX`, `ROBO_AGENT_*`, `OPENAI_*`. |
| **Donanım Ajanı CLI (`robo-agent`)** | Sağlayıcı ortam anahtarlarını (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`, `GROQ_API_KEY`, `DEEPSEEK_API_KEY`, `OPENAI_BASE_URL`, `OPENAI_MODEL`) ve `~/.config/robo-market-agent/config.json` dosyasını okur. |
| **Telegram Bot (`robo-bot`)** | `TELEGRAM_BOT_TOKEN` veya `--token`. |
| **BOM, envanter, takip listesi** | BOM ve envanter tarayıcı profilinde; teklif takibi ve bildirimler API sunucusundaki SQLite dosyasında tutulur. |

## Barındırma

- **Docker Compose (API)**: `docker compose up --build -d` (`:8000`)
- **Docker Compose (API + Web)**: `docker compose -f app/docker-compose.yml up --build -d` (`:3000` ve `:8000`)
- **Hugging Face Spaces**: Depodaki `deploy/hf-spaces` yapılandırması kullanılır.

Depo rehberleri: [docs/configuration.md](https://github.com/AtaCanYmc/robo-market-search/blob/main/docs/configuration.md) · [docs/hosting.md](https://github.com/AtaCanYmc/robo-market-search/blob/main/docs/hosting.md) · [docs/troubleshooting.md](https://github.com/AtaCanYmc/robo-market-search/blob/main/docs/troubleshooting.md)
