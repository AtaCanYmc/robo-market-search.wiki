# Donanım Ajanı ve BOM

## AI Donanım Ajanı (`robo-agent`)

`[agent]` kurulumuyla doğal dildeki proje tanımından 7 adımlı akışla gereksinim, Malzeme Listesi (BOM), voltaj/pin uyumluluk raporu ve satın alma planı üretebilirsiniz.

Desteklenen LLM sağlayıcıları: `openai`, `anthropic`, `gemini`, `deepseek`, `groq`, `ollama` ve `mock`.

```bash
# Harici LLM çağrısı olmadan test (mock)
robo-agent run "ESP32 ile sıcaklık takip cihazı" --provider mock

# Gerçek BYOK sağlayıcıyla çalıştırma
OPENAI_API_KEY="sk-..." robo-agent run "2WD çizgi izleyen robot" --provider openai

# Kesilen çalışmayı checkpoint ile sürdürme
robo-agent run "Güneş enerjili sulama sistemi" --provider gemini --checkpoint proje.checkpoint.json
robo-agent run "Güneş enerjili sulama sistemi" --provider gemini --checkpoint proje.checkpoint.json --resume
```

Python üzerinden `RoboMarketAgent()` varsayılan olarak `MockLLMProvider` kullanır ve anahtar saklamaz.

## BOM, Envanter ve Sepet Çözücü

- **Sınırlı-tam sepet çözücü**: Adet, stok, MOQ, paket katı, kargo ve bütçeyi birlikte değerlendirir. `optimal` alınan adaylar içindeki kanıtlanmış en düşük maliyetli plandır; düğüm sınırında bulunan geçerli plan `feasible` döner.
- **BOM içe aktarma ve envanter**: Web/masaüstü arayüzünde CSV, TSV ve KiCad BOM XML dosyaları içe aktarılabilir; mevcut envanter düşülerek yalnızca eksik adetler için mağaza bazında CSV satın alma planı oluşturulabilir.
- **Alternatif parça kataloğu**: Seçili `74HC595`, `74HC14`, `74HC00` ve `74HC04` varyantlarını kapsar.

## Deterministik Mühendislik Kontrolleri (LLM Gerektirmez)

Açık devre bağlantıları için AI içermeyen DC kural kontrolü (`/api/v1/compatibility/check`), PDF/OCR veri sayfası çıkarımı (`/api/v1/datasheets/extract*`, `/api/v1/documents/ocr`) ve ortogonal şema görsellerinden incelemeli bağlantı önerileri (`/api/v1/schematics/*`) SDK ve REST API üzerinden kullanılabilir.

İlgili depo rehberleri: [docs/bom-workflow.md](https://github.com/AtaCanYmc/robo-market-search/blob/main/docs/bom-workflow.md) · [src/robo_market_agent/README.md](https://github.com/AtaCanYmc/robo-market-search/blob/main/src/robo_market_agent/README.md)
