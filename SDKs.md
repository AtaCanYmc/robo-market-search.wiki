# Python ve TypeScript SDK

## Python SDK (`robo_market_search`)

Çekirdek kütüphane yalnızca `curl_cffi` ve `beautifulsoup4` bağımlılıklarını kullanır; LLM veya web çerçevesi içermez.

```python
from robo_market_search import Client, search_provider
from robo_market_search.shared.models import ShippingInfo

client = Client(use_cache=True, cache_ttl_seconds=7200)

# 6 mağazada paralel arama
for product in client.search("Arduino Uno R3", limit_per_store=3):
    print(product.store, product.name, product.price, product.currency, product.in_stock)

# Tek mağaza araması
robolink_items = search_provider("robolink", "ESP32", limit=5)

# Kargo dahil sepet optimizasyonu
cart = client.cart_search(
    queries=["ESP32", "DHT22"],
    quantities=[2, 1],
    limit_per_store=5,
    shipping_overrides={
        "Robotistan": ShippingInfo(cost=59.90, free_threshold=1000.0),
    },
)
label, total = cart.best_overall()
print(label, total)
```

- `Client`, `UnifiedSearchClient` sınıfının takma adıdır.
- Varsayılan önbellek SQLite'dır (`~/.cache/robo_market_search/search_cache.db`). `ROBO_REDIS_URL` + `[redis]` ekiyle Redis kullanılır.
- Harici mağaza eklentileri için `discover_store_plugins()` ve `load_store_plugins(["mystore"])` kullanılır.

Tam Python SDK rehberi: [docs/sdk.md](https://github.com/AtaCanYmc/robo-market-search/blob/main/docs/sdk.md)

---

## TypeScript SDK (`@robo-market-search/sdk`)

FastAPI OpenAPI sözleşmesinden üretilen ESM TypeScript istemcisi ve tipleri (**Node.js >= 22** ve modern tarayıcı/bundler). Standart REST API'nin **28 işlemini** kapsar.

```bash
npm install @robo-market-search/sdk
```

```ts
import { createRoboMarketClient } from "@robo-market-search/sdk";
import type { components } from "@robo-market-search/sdk";

const client = createRoboMarketClient({
  baseUrl: "http://127.0.0.1:8000", // Sonuna /api/v1 eklemeyin
});

const body = {
  query: "LM358N",
  limit: 5,
  use_cache: false,
} satisfies components["schemas"]["SearchRequest"];

const { data, error, response } = await client.POST("/api/v1/search", { body });
if (error) {
  console.error(response.status, error.message);
} else {
  console.log(data.products);
}
```

### Paket Dışa Aktarımları

| Giriş noktası | İçerik |
| :--- | :--- |
| `@robo-market-search/sdk` | `createRoboMarketClient`, `RoboMarketClient`, `RoboMarketClientOptions`, `Middleware`, `paths`, `components`, `operations` |
| `@robo-market-search/sdk/schema` | Yalnızca OpenAPI'den üretilen tip tanımları |
| `@robo-market-search/sdk/openapi.json` | Normalize edilmiş OpenAPI JSON snapshot'ı |

- BYOK (`X-Provider`, `X-API-Key`) ve takip listesi (`X-Watch-Key`) başlıkları çağrı bazında verilir; SDK anahtar saklamaz.
- SSE BOM akışı `POST /api/v1/agent/bom/stream` üzerinden `parseAs: "stream"` ile ham `ReadableStream<Uint8Array>` olarak tüketilir.

Tam TypeScript SDK rehberi: [sdks/typescript/README.md](https://github.com/AtaCanYmc/robo-market-search/blob/main/sdks/typescript/README.md)
