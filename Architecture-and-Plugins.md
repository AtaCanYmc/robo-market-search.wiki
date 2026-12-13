# Mimari ve Mağaza Eklentileri

## 4 Katmanlı Mimari

| Katman / Paket | Sorumluluk | Bağımlılık kuralı |
| :--- | :--- | :--- |
| `robo_market_search` | 6 mağaza, `ThreadPoolExecutor` paralel arama, `curl_cffi` HTTP, `CircuitBreaker`, önbellek, sepet, CLI/MCP/Bot | Yalnızca `curl_cffi` + `beautifulsoup4`; AI ve web çerçevesi yok |
| `robo_market_service` | Normalleştirme, eşanlamlı genişletme, tekilleştirme, sıralama, yeniden deneme ve `ServiceCache` | AI içermez |
| `robo_market_agent` | 7 adımlı donanım analizi, BOM, uyumluluk ve takılabilir BYOK LLM sağlayıcıları | `robo_market_service` üzerine kurulur |
| `robo_market_api` | FastAPI `/api/v1`, BYOK başlıkları, SSE, teklif takibi ve mühendislik uç noktaları | Web ve masaüstü istemcilerine hizmet verir |

Dayanıklılık:
- `HTTPClient` (`curl_cffi` TLS impersonation + 403/429/zaman aşımı yeniden denemesi)
- Mağaza başına `CircuitBreaker`
- Mağaza bazlı `SOURCE_TTLS` (`Ozdisan` / `Motorobit` 3600 sn; varsayılan 7200 sn)

## Harici Mağaza Eklentileri (Store Plugins)

Topluluk mağaza sağlayıcıları ayrı Python paketlerinde `BaseStore` alt sınıfı olarak geliştirilip `robo_market_search.stores` entry point'iyle yayımlanabilir:

```toml
[project.entry-points."robo_market_search.stores"]
mystore = "my_store_plugin.store:MyStore"
```

Kurulu eklentiler güvenlik gereği **kendiliğinden etkinleşmez** (opt-in):

```python
from robo_market_search import discover_store_plugins, load_store_plugins

available = discover_store_plugins()   # Yalnızca metadata okur
loaded = load_store_plugins(["mystore"])
```

CLI ve REST API başlangıcında açık seçim için:

```bash
ROBO_STORE_PLUGINS=mystore robo-search "ESP32" --store mystore
```

Depo rehberleri: [docs/architecture.md](https://github.com/AtaCanYmc/robo-market-search/blob/main/docs/architecture.md) · [docs/plugin-development.md](https://github.com/AtaCanYmc/robo-market-search/blob/main/docs/plugin-development.md) · [examples/store-plugin](https://github.com/AtaCanYmc/robo-market-search/tree/main/examples/store-plugin)
