# robo-market-search

6 Türk elektronik ve robotik mağazasını (**Robolink, Robotistan, Robo90, Direnç.net, Özdisan, Motorobit**) paralel olarak tarayan, fiyat/stok karşılaştırması ve sepet-kargo optimizasyonu yapan açık kaynak Python kütüphanesi ve uygulama paketi.

## Bileşenler

- **Core SDK (`robo_market_search`)**: `curl_cffi` ve `BeautifulSoup` tabanlı, yapay zeka bağımlılığı olmayan paralel tarama katmanı.
- **Service Layer (`robo_market_service`)**: Tekilleştirme, eşanlamlı genişletme, yeniden deneme ve SQLite/Redis önbellekleme.
- **Arayüzler**:
  - **CLI**: `robo-search`
  - **MCP Sunucusu**: `robo-mcp`
  - **REST API**: `robo-api` (FastAPI)
  - **Telegram Bot**: `robo-bot`
  - **Masaüstü Uygulaması**: Tauri + React
- **AI Donanım Asistanı (`robo_market_agent`)**: OpenAI, Anthropic, Gemini, Groq, DeepSeek veya yerel Ollama modelleriyle BYOK (kendi anahtarını getir) mimarisi.

## Hızlı Kurulum

```bash
pip install robo-market-search
# veya tüm arayüzlerle birlikte:
pip install -e ".[all]"
```

## Dokümantasyon

- [Mimari ve Katmanlar](https://github.com/AtaCanYmc/robo-market-search/blob/main/docs/architecture.md)
- [Yeni Mağaza Ekleme (Plugin)](https://github.com/AtaCanYmc/robo-market-search/blob/main/docs/plugin-development.md)
- [Yapılandırma](https://github.com/AtaCanYmc/robo-market-search/blob/main/docs/configuration.md)