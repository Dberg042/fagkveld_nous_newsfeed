# SPEC — Hermes Fagkveld Deck (spec-driven design)

> Bu dosya **uygulamadan önceki tasarım kontratı**. Önce burada anlaşırız, sonra `index.html` bunu birebir uygular.
> Kaynaklar: [context.md](context.md) (Build Brief), [plan.md](plan.md), [assets/BUILD-DECISIONS.md](assets/BUILD-DECISIONS.md).

---

## 0. Kararlar (sabit)
| | |
|---|---|
| Süre / slayt | ~20 dk · **13 slayt** (Part A: 7, Part B: 6 — cold open dahil) |
| Stil | **Terminal Green** · bg `#0A0F0D` · surface `#121A16` · text `#E8F0EA` · muted `#7E8C84` · accent `#36E27A` · danger `#FF5C5C` |
| Slayt dili | **Norveççe** (i18n yapısıyla, bkz §2) |
| Demo | **Canlı yok** — screenshot/video hero. Discord QR ve canlı CLI build **yok**. |
| Stage | Sabit 1920×1080, 16:9, `viewport-base.css` mantığı, uniform scale |
| Bağımlılık | **CDN YOK.** Font/ikon/görsel **yerel** (`assets/`). Sahnede internet çökse de çalışır. |

---

## 1. Dosya mimarisi
```
index.html                 # tek dosya, inline CSS/JS, CDN yok
assets/
  fonts/                   # Space Grotesk + JetBrains Mono (woff2, yerel @font-face)
  screenshots/             # Ake'nin görselleri (placeholder → gerçek)
  generated/               # gen-ai görseller
  logos/                   # marka SVG'leri (inline currentColor)
  diagrams/                # (gerekirse; çoğu inline SVG)
```

---

## 2. İçerik mimarisi (i18n — TEK KAYNAK) ⭐ kullanıcı isteği

**İlke:** Tüm metin tek bir JS sözlüğünde (`STRINGS`). Slaytlardaki her metin öğesi bir **property anahtarı** ile çağrılır (`data-c="s4.title"`). Dili çevirince slayt otomatik güncellenir. Bakım tek yerden.

```js
const STRINGS = {
  no: {
    "s4.kicker": "DEL A · HVA",
    "s4.title":  "Hva er Hermes?",
    "s4.lead":   "En harness — ikke en modell.",
    ...
  },
  en: { /* opsiyonel: kopyala-çevir; eksik anahtar 'no'ya düşer */ }
};
let LANG = "no";                       // varsayılan
```

**Mekanizma:**
- HTML'de metin yerine `<h2 data-c="s4.title"></h2>` — boş, anahtarla işaretli.
- `applyStrings(lang)` → tüm `[data-c]` elemanlarını gezer, `STRINGS[lang][key] ?? STRINGS.no[key]` ile `innerHTML` doldurur (basit `<b>`,`<br>` desteği için innerHTML).
- Sayfa yükünde bir kez çağrılır; `L` tuşu `no`↔`en` toggle (eksik çeviri otomatik no fallback).
- Sayılar/etiketler de anahtar (`s3.count` = "512").
- **Çeviri akışı:** kullanıcı sadece `STRINGS.en` bloğunu doldurur (ya da `no` metinlerini değiştirir) → tüm deck güncellenir. Hiçbir slayt markup'ına dokunmadan.

**Avantaj:** içerik ≠ sunum. Markup stabil; metin/çeviri izole; review kolay.

---

## 3. Görsel sistem
- **Tipografi:** başlık `Space Grotesk` (grotesk, güçlü), gövde aynı; mono/terminal/Edi/kod `JetBrains Mono`. Yerel woff2.
- **Arka plan:** `#0A0F0D` + ince grid pattern (`rgba(54,226,122,.04)` 64px) + köşe radial-glow. Mor-gradient YOK.
- **Accent kullanımı:** tek yeşil accent; kırmızı sadece risk/OpenClaw. Vurgu = yeşil kenar/glow.
- **Chrome:** sol-altta küçük rozet 👨‍💻/💼 (slayt dev mi iş-tarafı mı), sağ-altta `nn / 13` sayaç + ince progress bar. Stage dışında.
- **Kart grammar:** `surface` zemin, 1px `rgba(255,255,255,.06)` border, 16px radius, hover'da yeşil border.
- **Motion:** `.reveal` stagger (fade+up), reveal-scale, count-up, typed-terminal. Slayt başına ~1 güçlü hareket. `prefers-reduced-motion` saygılı.

---

## 4. Slayt slayt spec

> Her slayt: **Layout · İçerik anahtarları · Asset · Motion**. Köşe rozeti: 👨‍💻=dev, 💼=iş.

### S1 — Cold open 👨‍💻
- **Layout:** Tam ekran siyah, ortada typed-terminal satırı + altında büyük tek cümle.
- **İçerik:** `s1.prompt` (`$ hermes --story`), `s1.line1` ("På 90 dager avsatte en åpen agent verdens mest brukte AI-agent."), `s1.line2` (fix text->)("En små team kan skape forskjell og gjør AI og AI agents åpen til alle' så det komme."), `s1.cue` ("Hermes.").
- **Asset:** add looping this video "https://hermes-agent.nousresearch.com/img/desktop/portal-figure-orb.webm".
- **Motion:** terminal typing → satırlar blur-in → "Hermes." accent glow.

### S2 — Problem: ajanlar unutur + Opus 4.5 kırılması 👨‍💻
- **Layout:** iki panel. Sol "Vendepunktet: Opus 4.5", sağ Boris count-up.
- **İçerik:** `s2.kicker`, `s2.title`, sol bullets (`s2.l1..l3`), sağ büyük sayı `s2.count` (44→259), `s2.countLabel` ("PR-er på 30 dager"), `s2.quote` ("We've crossed a chasm — Boris Cherny").
- **Asset:** `logos/anthropic.svg` (inline, muted).
- **Motion:** count-up 44→259; quote reveal.

### S3 — OpenClaw + 2 sorun (güvenlik + amnezi) 👨‍💻
- **Layout:** üst başlık, altında iki büyük kart 🔓 / 🧠. Kırmızı vurgu solda.
- **İçerik:** `s3.title`, kart1 `s3.secTitle`+`s3.count`(512)+`s3.secBody` (CVE, Microsoft uyarısı), kart2 `s3.amTitle`+`s3.amBody`.
- **Asset:** `genai-amnesia-memory` (sağ kart arka/yan, opsiyonel) veya inline lock/brain ikon.
- **Motion:** 512 count-up (kırmızı), kart hover.

### S4 — Hermes nedir? (harness) 👨‍💻
- **Layout:** sol metin, sağ **harness diyagramı** (inline SVG: merkez "LLM" fiş + halka modüller: tools/memory/skills/gateway/scheduler).
- **İçerik:** `s4.kicker`,`s4.title`,`s4.lead` ("harness, ikke modell"), bullets `s4.b1..b3` (Nous Research NYC 2023, Teknium, MIT, $5 VPS), count `s4.count` (224B) vs `s4.count2` (186B) "#1".
- **Asset:** `generated/genai-hermes-harness` (placeholder; varsa kullan, yoksa inline SVG diyagram). Logolar: nous, anthropic.
- **Motion:** diyagram kademeli build (modüller sırayla), 224B count-up + "#1" reveal.

### S5 — Neden Hermes? (vs CrewAI/n8n/LangChain) 💼
- **Layout:** üstte spektrum çizgisi (kütüphane → hazır ajan), altta sade 4-satır tablo.
- **İçerik:** spektrum etiketleri `s5.spLeft`/`s5.spRight`, tablo satırları (LangChain/CrewAI/n8n/Hermes) anahtarları `s5.r1c1..`. Hermes satırı vurgulu. Adillik notu `s5.fair` ("ren koding: Claude Code fortsatt best").
- **Asset:** `logos/`: langchain, crewai, n8n, github (mono).
- **Motion:** spektrumda noktalar sırayla yerleşir; Hermes satırı yeşil highlight.

### S6 — Ajan hafıza türleri → Hermes 👨‍💻
- **Layout:** sol 4-katman diyagram (working/semantic/procedural/episodic), sağ compounding grafiği.
- **İçerik:** katmanlar `s6.l1..l4` (+ alt açıklama), `s6.compTitle` ("Skill reuse → compounding"), doğru rakam notu `s6.note` (MEMORY.md 2.200 / USER.md 1.375).
- **Asset:** inline SVG (4 katman + 2 eğri: Claude Code düz vs Hermes düşen).
- **Motion:** katmanlar alttan üste reveal; grafik path draw (stroke-dashoffset).

### S7 — Güvenli mi? (7 katman) 👨‍💻💼
- **Layout:** kırmızı/yeşil split — sol "OpenClaw hataları", sağ "Hermes tasarımı"; altta sarı şerit "kapatılabilir".
- **İçerik:** sol `s7.bad1..3`, sağ `s7.good1..3` (deny default, fail-closed, hardline blocklist), şerit `s7.warn` (`--yolo`/off → "ikke sett-og-glem").
- **Asset:** inline shield SVG.
- **Motion:** sol kırmızı → sağ yeşil wipe; şerit en son.

### S8 — Tanışın: Edi ⭐ 💼
- **Layout:** sol metin "Møt Edi", sağ telefon mockup içinde **Edi sabah mesajı** screenshot (hero, büyük).
- **İçerik:** `s8.title` ("Møt Edi"), `s8.lead` ("Min Hermes-agent. Hver morgen sender han meg en melding."), bullets `s8.b1..b2`.
- **Asset:** `screenshots/edi-morning-message` (portrait placeholder).
- **Motion:** telefon slide-in sağdan, metin stagger.

### S9 — Pipeline ⭐ 👨‍💻
- **Layout:** ortada yatay akış diyagramı: `Ceryx Collector → Vault → [Newsfeed → GitHub Pages TV] + [Ceryx Publisher → Slack]`.
- **İçerik:** düğüm etiketleri `s9.n1..n5` + cron saatleri `s9.t1..` (03:00 / 05:30 / 06:00·09:30·13:00), alt not `s9.note` ("Én vault, tre skills, ingen kollisjon").
- **Asset:** inline SVG akış + `logos/`: github, slack, deepseek (opsiyonel).
- **Motion:** akış kademeli build, oklar sırayla çizilir.

### S10 — İnsan kapısı + TV-optimizasyon ⭐ 💼
- **Layout:** sol "test sayfası onay" screenshot, sağ "eski TV karusel" foto; altta tek cümle vurgu.
- **İçerik:** `s10.title`, `s10.gate` ("`date_test` → jeg godkjenner manuelt → `date` (prod)"), `s10.tv` ("TV-optimalisering: gamle skjermer kan rendre"), vurgu `s10.quote` ("Menneske-gate er ikke en bug — det er en feature").
- **Asset:** `screenshots/test-page`, `screenshots/old-tv-carousel`.
- **Motion:** iki görsel reveal-scale, alt cümle accent.

### S11 — Prod mühendisliği 👨‍💻
- **Layout:** 2×2 (veya tek kolon) kart grid: credential fail-fast / post-push verify / silent-failure avı / auto-failover. Yanında küçük kod parçacığı.
- **İçerik:** kart başlıkları `s11.c1t..c4t` + gövde `s11.c1b..c4b`. (Step 0 PAT `/user` testi; git fetch + HEAD karşılaştırma; `empty_response_exhausted`; OpenRouter 403→Azure.)
- **Asset:** `screenshots/code-credential-check` veya `code-postpush-verify` (küçük).
- **Motion:** kartlar stagger; kod parçası mono.

### S12 — Kapanış 💼
- **Layout:** Cold-open'a dönüş — aynı kompozisyon, şimdi cevap var. Ortada callback cümlesi + QR.
- **İçerik:** `s12.callback` ("Det var ikke en benchmark. Det var 'kjenner den meg?' — og svaret var ja."), `s12.cta` (deck + repo linki), `s12.repo` (`Dberg042/BKBD_newsfeed`).
- **Asset:** QR (inline SVG; gerçek link gelince üretilir) — placeholder kutu.
- **Motion:** terminal cursor geri döner; QR reveal.

### S13 — Meta / teşekkür 👨‍💻 (opsiyonel kapanış beat)
- **Layout:** tek cümle, ortada.
- **İçerik:** `s13.meta` ("Disse slidene ble laget av en agent-skill. Selvfølgelig.") + `s13.thanks` ("Takk — spørsmål?").
- **Motion:** typed.

> 13 slayt sınırında: S13 "meta + takk" S12 ile birleştirilebilir; şimdilik ayrı tutuyorum, kalabalık olursa S12'ye gömülür.

---

## 5. Etkileşim & teknik
- **Nav:** ←/→/Space/PgUp-PgDn, touch swipe, mouse wheel. Sağ-alt `n/13` + progress.
- **i18n:** `L` tuşu dil toggle (no↔en).
- **Inline edit:** skill default'u (E tuşu / sol-üst hotzone, localStorage, Ctrl+S export). i18n ile uyumlu: edit modu mevcut dili düzenler.
- **Reduced motion:** typed/count-up anında son hale geçer.
- **Erişilebilirlik:** semantic `<section>`, kontrast AA, klavye tam.

## 6. Asset placeholder davranışı
- Görsel `<img>` `onerror` → placeholder göster (görsel henüz yoksa kırılmasın). Ake gerçek dosyayı koyunca otomatik gelir.
- Logolar inline SVG; eksikse metin etiketi fallback.

## 7. Teslim
- `index.html` tek dosya. `scripts/export-pdf.sh` ile PDF yedeği, `scripts/deploy.sh` ile opsiyonel URL (kullanıcı isterse).
- Build sonrası: 1920×1080 + 1 telefon viewport'ta overflow/overlap doğrulaması.

---

## 8. Açık noktalar (uygularken varsayılan alınan)
1. Font: Space Grotesk + JetBrains Mono yerel woff2 indirilecek (CDN yok kuralı). → assets/fonts/
2. QR: gerçek deck/repo URL'si gelince üretilir; şimdilik placeholder.
3. S13 ayrı mı S12'ye gömülü mü → kalabalıklığa göre build'de karar.
