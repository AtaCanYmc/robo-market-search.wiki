# Agent Skilleri

Depodaki [`skills/`](https://github.com/AtaCanYmc/robo-market-search/tree/main/skills) klasörü, yapay zeka kodlama ajanlarının (Antigravity, Claude Code, Cursor, Codex, OpenCode vb.) `robo-market-search` komutlarını ve sözleşmelerini hatasız kullanabilmesi için 4 hazır `SKILL.md` paketi içerir.

## Mevcut Skiller

| Skill | Kapsam |
| :--- | :--- |
| `robo-market-search` | 6 Türk mağazasında `robo-search` CLI, Python SDK, `robo-mcp` ve REST API ile arama ve fiyat/stok karşılaştırma |
| `robo-market-cart-bom` | `robo-search cart`, `client.cart_search` ve `POST /api/v1/cart` ile kargo dahil sepet ve BOM optimizasyonu |
| `robo-market-agent` | `robo-agent` / `RoboMarketAgent` ile 7 adımlı BOM ve uyumluluk analizi, checkpoint/resume ve deterministik kontroller |
| `robo-market-store-plugin` | `BaseStore`, `@register_store`, `robo_market_search.stores` entry point ve çevrimdışı contract testleriyle yeni mağaza eklentisi geliştirme |

## Kurulum

### Skills CLI ile

```bash
npx skills add AtaCanYmc/robo-market-search
```

### Küresel (Global) Symlink ile

Depo kökünden kullandığınız ajanın skills dizinine bağlayın:

```bash
# Antigravity
mkdir -p ~/.gemini/config/skills
ln -s "$(pwd)"/skills/robo-market-* ~/.gemini/config/skills/

# Claude Code
mkdir -p ~/.claude/skills
ln -s "$(pwd)"/skills/robo-market-* ~/.claude/skills/

# Codex
mkdir -p ~/.codex/skills
ln -s "$(pwd)"/skills/robo-market-* ~/.codex/skills/
```

Tam rehber: [docs/skills.md](https://github.com/AtaCanYmc/robo-market-search/blob/main/docs/skills.md) · [skills/README.md](https://github.com/AtaCanYmc/robo-market-search/blob/main/skills/README.md)
