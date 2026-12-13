# Kurulum

Python paketleri için **Python 3.10 veya üzeri** gerekir. TypeScript SDK için **Node.js 22 veya üzeri** gerekir.

## Homebrew (macOS ve Linux)

```bash
brew install atacanymc/tap/robo-market-search
robo-search "ESP32" --limit 3
```

## `pip` ve `pipx` Ekleri

Konsol komutları paketle kaydedilir; çalışabilmeleri için ilgili ek bağımlılıkların kurulu olması gerekir.

| İhtiyaç | Kurulum komutu | Giriş noktası |
| :--- | :--- | :--- |
| Python SDK (çekirdek) | `pip install robo-market-search` | `from robo_market_search import Client` |
| CLI | `pip install "robo-market-search[cli]"` | `robo-search` |
| REST API | `pip install "robo-market-search[api]"` | `robo-api` |
| Donanım ajanı | `pip install "robo-market-search[agent]"` | `robo-agent` |
| MCP sunucusu | `pip install "robo-market-search[mcp]"` | `robo-mcp` |
| Telegram bot | `pip install "robo-market-search[bot]"` | `robo-bot` |
| PDF/OCR belgeler | `pip install "robo-market-search[documents]"` | Datasheet PDF / OCR çıkarımı |
| Redis önbellek | `pip install "robo-market-search[redis]"` | `ROBO_REDIS_URL` |
| Tüm arayüzler (izole) | `pipx install "robo-market-search[all]"` | Beş konsol komutu |

> `[all]` eki `[redis]` bağımlılığını içermez. Redis kullanacaksanız `pip install "robo-market-search[all,redis]"` kurun.

### Tek satırlık kurulum betiği

```bash
curl -fsSL https://raw.githubusercontent.com/AtaCanYmc/robo-market-search/main/install.sh | bash
```

## TypeScript SDK (npm)

```bash
npm install @robo-market-search/sdk
```

Python çalışma zamanı gerektirmez; çalışan bir `robo-api` sunucusuna bağlanır. Ayrıntılar için [Python ve TypeScript SDK](SDKs) sayfasına bakın.

## Docker ve Docker Compose

Yalnızca REST API (`http://localhost:8000`):

```bash
git clone https://github.com/AtaCanYmc/robo-market-search.git
cd robo-market-search
docker compose up --build -d
```

REST API + React Web arayüzü (`http://localhost:3000` ve `http://localhost:8000`):

```bash
docker compose -f app/docker-compose.yml up --build -d
```

> İki Compose dosyası da `8000` portunu kullandığından aynı anda çalıştırmayın.

## Masaüstü Uygulaması (Tauri) ve İkili Dosyalar

macOS, Windows ve Linux masaüstü yükleyicileri ile bağımsız CLI dosyaları için [GitHub Releases](https://github.com/AtaCanYmc/robo-market-search/releases) sayfasını kullanın.

İlgili depo rehberi: [docs/installation.md](https://github.com/AtaCanYmc/robo-market-search/blob/main/docs/installation.md)
