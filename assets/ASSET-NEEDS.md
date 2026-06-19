# İhtiyaç Listesi — Hermes Fagkveld Deck Asset'leri

> Klasör: `assets/`. Tüm placeholder'lar dark + terminal-green temada SVG.
> Sen gerçek dosyayı koy → aynı isimle değiştir, deck'te otomatik gelir.
> Kural (context.md §4): **CDN yok, her şey inline/yerel.** 16:9, 1920×1080.

---

## 1. Ake'nin sağlayacağı ekran görüntüleri (SEN koyacaksın) — `assets/screenshots/`

| Dosya | Ne | Slayt | Durum |
|---|---|---|---|
| `edi-morning-message.svg` | Edi'nin gerçek sabah mesajı (Slack/Discord/Telegram) | 8 | ⬜ placeholder |
| `test-page.svg` | Test sayfası — insan onay kapısı | 10 | ⬜ placeholder |
| `old-tv-carousel.svg` | Eski TV'de dönen karusel fotoğrafı (hero) | 10 | ⬜ placeholder |
| `github-repo.svg` | `Dberg042/BKBD_newsfeed` repo/Pages + commit geçmişi | 9/12 | ⬜ placeholder |
| `slack-ceryx.svg` | Slack'te Ceryx 🪶 yayınları (3 slot) | 9/12 | ⬜ placeholder |
| `code-credential-check.svg` | Step 0 — credential fail-fast kod parçacığı | 11 | ⬜ placeholder |
| `code-postpush-verify.svg` | Post-push verification kod parçacığı | 11 | ⬜ placeholder |

> Not: SVG yerine PNG/JPG koyarsan dosya adını deck'te güncelleriz; aynı temel adı koru.

---

## 2. Gen-AI görseller (context.md §3 — "en az 1-2 adet") — `assets/generated/`

Prompt'lar `assets/generated/PROMPTS.md` içinde. İki placeholder hazır:

| Dosya | Konsept | Slayt |
|---|---|---|
| `genai-hermes-harness.png.svg` | Harness = değiştirilebilir LLM + koşum takımı | 4 |
| `genai-amnesia-memory.png.svg` | Amnezi (unutan ajan) ↔ hatırlayan ajan | 3/6 |

---

## 3. Marka logoları (BEN gömeceğim — Simple Icons, monokrom SVG) — `assets/logos/`

CDN yok → her birini yerel SVG olarak indirip `currentColor` ile palette boyayacağım.
Henüz boş; deck build sırasında eklenecek:

- Anthropic, OpenAI, Nous Research, Teknium/HF
- CrewAI, n8n, LangChain (karşılaştırma — slayt 5)
- Discord, Slack, GitHub, Azure, OpenRouter, DeepSeek (pipeline — slayt 8-9)
- Shield/lock/key güvenlik ikonları (Lucide/Tabler — slayt 7)

---

## 4. Custom SVG diyagramlar (BEN inline çizeceğim) — `assets/diagrams/`

Placeholder gerekmez, kod içinde inline üretilecek:

- Harness diyagramı (kademeli build) — slayt 4
- 4-katman hafıza diyagramı — slayt 6
- Compounding grafiği (Claude Code düz vs Hermes düşen) — slayt 6
- Pipeline akış diyagramı (Collector → Vault → TV + Slack) — slayt 9
- Kırmızı/yeşil güvenlik split — slayt 7

---

## 5. Font'lar (BEN yerel gömeceğim)

- Başlık: Space Grotesk / Archivo / Inter Tight
- Mono (terminal/Edi mesajı/kod): JetBrains Mono / IBM Plex Mono

---

## Özet — senden beklenen
1. `assets/screenshots/` içindeki **7 placeholder'ı** gerçek görüntülerle değiştir.
2. Gen-AI görsel üretmek istersen `assets/generated/PROMPTS.md`'deki prompt'ları kullan (yoksa placeholder kalır).
3. Aşağıdaki **karar sorularını** cevapla (deck'i ona göre kuracağım).
