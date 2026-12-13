# Robo Market Search Wiki

**Robolink, Robotistan, Robo90, Direnç.net, Özdisan ve Motorobit** mağazalarını paralel olarak arayan, fiyatları TL cinsinden karşılaştıran, kargo dahil sepet/BOM optimizasyonu yapan açık kaynak ekosistem.

Temel arama için LLM anahtarı gerekmez. Tüm arayüzler aynı arama çekirdeğini paylaşır.

## Bileşenler ve Arayüzler

| Bileşen | Açıklama | Rehber |
| :--- | :--- | :--- |
| **CLI (`robo-search`)** | 6 mağazada arama, stok filtresi, JSON/Markdown çıktı ve kargo dahil sepet karşılaştırması | [CLI ve Sepet Optimizasyonu](CLI-and-Cart) |
| **Python SDK (`robo_market_search`)** | Yalnızca `curl_cffi` ve `beautifulsoup4` gerektiren paralel arama, önbellek ve sepet çekirdeği | [Python ve TypeScript SDK](SDKs) |
| **TypeScript SDK (`@robo-market-search/sdk`)** | FastAPI OpenAPI sözleşmesinden üretilen ESM istemci ve tipler (28 işlem, Node 22+ / tarayıcı) | [Python ve TypeScript SDK](SDKs) |
| **REST API (`robo-api`)** | FastAPI sunucusu, BYOK başlıkları, SSE akışı, teklif takip listesi (watchlist) ve mühendislik uç noktaları | [REST API, MCP ve Telegram](API-MCP-and-Telegram) |
| **MCP Sunucusu (`robo-mcp`)** | Claude Desktop, Cursor, VS Code ve diğer MCP istemcileri için stdio arama sunucusu | [REST API, MCP ve Telegram](API-MCP-and-Telegram) |
| **Telegram Bot (`robo-bot`)** | Long polling ile `/ara` komutu üzerinden mağaza araması | [REST API, MCP ve Telegram](API-MCP-and-Telegram) |
| **Donanım Ajanı (`robo-agent`)** | 7 adımlı BYOK proje analizi, BOM, uyumluluk raporu, checkpoint/resume ve deterministik DC devre kontrolleri | [Donanım Ajanı ve BOM](Hardware-Agent-and-BOM) |
| **Web ve Masaüstü (Tauri + React)** | Tekli/toplu arama, BOM (CSV/TSV/KiCad XML), envanter, teklif takibi ve mağaza sağlığı arayüzü | [Kurulum](Installation) |
| **Agent Skilleri (`skills/`)** | Kodlama ajanları için 4 hazır `SKILL.md` paketi | [Agent Skilleri](Agent-Skills) |
| **Mağaza Eklentileri** | `BaseStore` ve `robo_market_search.stores` entry point'i ile açık seçimli (opt-in) harici mağaza sağlayıcıları | [Mimari ve Mağaza Eklentileri](Architecture-and-Plugins) |

## Hızlı Kurulum

```bash
# Homebrew (macOS / Linux)
brew install atacanymc/tap/robo-market-search

# Tüm CLI araçları (pipx, izole ortam)
pipx install "robo-market-search[all]"

# Yalnızca Python SDK
pip install robo-market-search

# TypeScript SDK (npm)
npm install @robo-market-search/sdk

# Docker ile REST API
docker compose up --build -d
```

## Wiki Sayfaları

- [Kurulum](Installation) — Homebrew, `pip`/`pipx` ekleri, Docker Compose, npm ve masaüstü yükleyicileri
- [CLI ve Sepet Optimizasyonu](CLI-and-Cart) — `robo-search` arama, filtreleme ve `cart` komutları
- [Python ve TypeScript SDK](SDKs) — Python `Client` ve `@robo-market-search/sdk` örnekleri
- [REST API, MCP ve Telegram](API-MCP-and-Telegram) — `robo-api`, `robo-mcp` ve `robo-bot` entegrasyonu
- [Donanım Ajanı ve BOM](Hardware-Agent-and-BOM) — `robo-agent`, checkpoint/resume, BOM/envanter ve deterministik kontroller
- [Agent Skilleri](Agent-Skills) — `skills/` paketlerinin kurulumu ve kullanımı
- [Mimari ve Mağaza Eklentileri](Architecture-and-Plugins) — 4 katmanlı mimari ve yeni mağaza eklentisi geliştirme
- [Yapılandırma ve Barındırma](Configuration-and-Hosting) — Ortam değişkenleri, önbellek, BYOK ve barındırma
