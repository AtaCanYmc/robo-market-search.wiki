# CLI ve Sepet Optimizasyonu

`robo-search`, akıllı alt komut yönlendirmesi sayesinde `search` yazmadan doğrudan ürün adıyla çalıştırılabilir.

## Ürün Arama (`robo-search`)

```bash
# Doğrudan arama (fiyata göre artan sıralı)
robo-search "ESP32-WROOM" --limit 3 --stock-only

# Belirli bir mağazada arama
robo-search "Raspberry Pi 5" -l 3 -s -m robolink

# Yapılandırılmış çıktılar (otomasyon ve ajanlar için)
robo-search "DHT22" --limit 5 --stock-only --json
robo-search "DHT22" --limit 3 --markdown

# CSV dosyasından toplu arama (her satırda bir parça)
robo-search --csv parts.csv --limit 3 --stock-only --json
```

### Temel Seçenekler

| Seçenek | Açıklama |
| :--- | :--- |
| `-l, --limit INT` | Mağaza başına maksimum aday sayısı (varsayılan: `10`) |
| `-s, --stock-only` | Yalnızca stokta olan ürünleri listeler |
| `-m, --store TEXT` | Tek mağaza filtresi (`robolink`, `robotistan`, `robo90`, `direncnet`, `ozdisan`, `motorobit`) |
| `--sort / --no-sort` | Fiyata göre artan sıralama (varsayılan: `--sort`) |
| `-c, --csv PATH` | Parça listesi içeren CSV dosyası |
| `--json` / `--markdown` | JSON veya Markdown tablo çıktısı |

## Sepet Optimizasyonu (`robo-search cart`)

Tek mağazadan toplu alım ile mağazalar arasında kargo baremlerine göre bölünmüş sipariş (split-cart) maliyetlerini karşılaştırır.

```bash
# Çoklu parça sepet analizi
robo-search cart "ESP32" "5V Relay Module" "0.96 OLED Display" --limit 3

# Virgülle ayrılmış liste
robo-search cart "ESP32, DHT22, Jumper Kablo" --limit 3

# CSV dosyasından sepet analizi
robo-search cart --csv bom.csv --limit 5

# Özel kargo ücreti ve ücretsiz kargo baremi
robo-search cart "Arduino Uno" "Step Motor" \
  --shipping-robotistan 45.0 \
  --free-robotistan 1000 \
  --free-robolink 750
```

> CLI kargo bayrakları (`--shipping-[store]`, `--free-[store]`) `robolink`, `robotistan`, `robo90` ve `direncnet` için tanımlıdır. Altı mağazanın tamamı için [Python SDK](SDKs) veya REST API `shipping_overrides` parametresini kullanın.

## Sürüm Bilgisi

```bash
robo-search --version
```

İlgili depo rehberi: [docs/cli.md](https://github.com/AtaCanYmc/robo-market-search/blob/main/docs/cli.md)
