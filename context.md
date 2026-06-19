# context.md — Hermes Fagkveld Deck (Build Brief)
### Claude Code + `frontend-slides` skill için yapım dosyası

> **Bu dosya ne için?** Claude Code'a `frontend-slides` skill'iyle birlikte verilecek. Hedef: **20 dakikalık, detaylı ama görsel** bir sunum (tek-HTML, sıfır-bağımlılık).
> **Derin anlatım metni + doğrulanmış fact'ler ayrı dosyada:** `hermes-fagkveld-sunum-plani.md` (companion).

---

## 1. Proje Brief

- **Konu:** Hermes Agent (Nous Research) — ne/neden farklı, nasıl çalışır, güvenli mi + Ake'nin onunla kurduğu gerçek sistem.
- **Süre:** **20 dakika**, iki bölüm:
  - **Part A — Hermes (~12 dk):** problem, kırılma (Opus 4.5), Hermes nedir (harness + Nous + Teknium + OpenRouter #1), ajan hafıza türleri, güvenlik.
  - **Part B — "Ben bununla ne yaptım" (~8 dk):** Edi (Ake'nin Hermes ajanı), Ceryx Collector → Obsidian vault → newsfeed → GitHub Pages TV + Slack pipeline'ı.
- **Kitle:** Karışık — geliştirici + danışman/satış. Norveççe konuşma.
- **Ortam:** Bouvet fagkveld'i. Profesyonel, teknik/güvenlik konulu.
- **Stil:** **Keynote DEĞİL.** Detaylı slaytlar serbest — iş akışı diyagramları, ekran görüntüleri, alakalı görseller, kod parçacıkları kullanılabilir. Ama yine de **görsel ve engaging**, metin duvarı değil.
- **Slayt dili:** Anahtar başlıklar İngilizce/Norveççe; ekran görüntüleri zaten Norveççe (Edi'nin mesajları). Konuşma Norveççe.

### Slayt ilkeleri (keynote değil ama disiplinli)
- Her slayt **tek net fikir** etrafında. Diyagram/akış/screenshot serbest.
- Metin olabilir ama **paragraf duvarı yok** — madde, etiketli diyagram, vurgulu kısa metin.
- Koyu zemin + tek güçlü accent. Görsel hiyerarşi net.
- Ake'nin gerçek ekran görüntüleri (Edi mesajı, test sayfası, TV, Slack) **kahraman görseller** — bunları büyük ve net göster.

---

## 2. Görsel Yön (Style + Tokens)

**Stil (`frontend-slides` preset'lerinden):** Birincil **Terminal Green** (dev/güvenlik kredisi) veya boardroom-safe istersen **Signal** (navy + gold) / **Cobalt Grid**. Yön: dark + tek accent + temiz tipografi, AI-slop mor-gradient'ten kaç.

**Palet (Terminal/dark — token):**
```
--bg:        #0A0F0D     --surface: #121A16
--text:      #E8F0EA     --muted:   #7E8C84
--accent:    #36E27A   /* terminal green */
--danger:    #FF5C5C   /* OpenClaw/risk kırmızısı */
```
*(Signal alternatifi: bg #0B1220, accent gold #E8B84B, text #EAEEF6.)*

**Tipografi:** Başlık güçlü grotesk (Space Grotesk / Archivo / Inter Tight); kod/terminal/Edi-mesajı için mono (JetBrains Mono / IBM Plex Mono). Fontlar **inline/yerel**.

---

## 3. Asset Kaynakları (linkler + ne için)

- **frontend-slides skill:** https://github.com/zarazhangrui/frontend-slides — tek-HTML deck, Vercel deploy + PDF export script'leri içeride.
- **Iconify line-md:** https://icon-sets.iconify.design/line-md/ — animasyonlu çizgi ikonları (reveal anları).
- **Simple Icons:** https://simpleicons.org/ — marka logoları (CrewAI, n8n, LangChain, Discord, Slack, GitHub, Azure, OpenAI, Anthropic…).
- *(Ek set:* **Lucide** / **Tabler** — shield/lock/key güvenlik ikonları.)*
- **Görseller (ücretsiz/ticari-güvenli):** Unsplash, Pexels, Pixabay (foto); unDraw, Storyset (illüstrasyon, accent rengine boyanır); Haikei + Hero Patterns (arka plan/pattern); Brandfetch (logo). ⚠️ Google Images'tan rastgele çekme — telif. Gen ai icin image promptlari olustur, info graphic yada onemli bir konuda yada internette bulamayacagimiz bir resim. En az 1-2 adet gen ai image olsun sunumda. 

---

## 4. İkon & Asset Kuralları (ZORUNLU)
1. **Her şey inline / yerel — CDN YOK.** Sahnede internet çökerse kaybolmasın (+ "kendi bağımlılıklarımı kontrol ederim" mesajı).
2. Monokrom SVG'leri palette boya (`currentColor`/`fill`).
3. line-md animasyonlarını reveal için kullan, abartma (slayt başına ~1 hareketli öğe).
4. 16:9 sabit, 1920×1080.

---

## 5. Engagement & Motion
- **Typed-terminal cold open** (Terminal Green ile).
- **Number count-up:** 224B token; OpenClaw 512 CVE; #1 reveal.
- **Kırmızı/yeşil split:** güvenlikte OpenClaw hataları ↔ Hermes tasarımı.
- **Compounding grafiği** (Claude Code düz vs Hermes düşen — skill reuse).
- **Kademeli diagram build:** harness + pipeline parça parça belirsin.
- **Canlı Discord QR:** izleyici Edi'ye mesaj atsın, cevap projeksiyonda.
- **"Amnezi" running gag** + **meta an** ("bu slaytları bir agent skill'i üretti").

---

## 6. AKIŞ — PART A: Hermes (~12 dk)

| # | Slayt | Görsel / Motion | Asset | ~süre |
|---|---|---|---|---|
| 1 | **Cold open** — "90 günde dünyanın 1 numaralı ajanını tahttan indirdi" | Typed-terminal | line-md | 1.0 |
| 2 | **Problem: ajanlar unutur** + Opus 4.5 kırılması (Boris, "crossed a chasm") | İki-panel; Anthropic logo | Simple Icons | 2.0 |
| 3 | **OpenClaw + 2 sorun:** 🔓 güvenlik (512 count-up) + 🧠 amnezi | Kırmızı; count-up | line-md lock | 1.5 |
| 4 | **Hermes nedir?** harness (model değil) + Nous/Teknium + #1 (224B vs 186B) | Harness diyagramı (kademeli) + count-up | custom SVG + logolar | 2.5 |
| 5 | **Neden Hermes? (vs CrewAI/n8n/LangChain)** + karşılaştırma | Spektrum + sade tablo | Simple Icons | 2.0 |
| 6 | **Ajan hafıza türleri → Hermes'te nasıl** (4 katman + skill reuse) | 4-katman diagram + compounding grafiği | custom SVG | 2.0 |
| 7 | **Güvenli mi?** 7 katman + dürüst "kur-ve-unut değil" | Kırmızı/yeşil split | line-md shield | 1.0 |

> Not: Artık keynote olmadığı için karşılaştırma tablosu ve 4-katman hafıza diyagramı **detaylı** olabilir. Companion dosyadaki doğru rakamları kullan (MEMORY.md 2.200 / USER.md 1.375; Dreamer=Honcho).

---

## 7. AKIŞ — PART B: "Ben bununla ne yaptım" (~8 dk) ⭐

> Bu bölüm gerçek, çalışan sistem. "Slayt değil — bu sabah çalıştı." Asıl etkileyici kısım burası. Ake'nin gerçek ekran görüntüleri kahraman görsel.

| # | Slayt | Görsel | ~süre |
|---|---|---|---|
| 8 | **"Tanışın: Edi"** — benim Hermes ajanım. Her sabah bana mesaj atar. | Edi'nin gerçek sabah mesajı (ekran görüntüsü) | 1.5 |
| 9 | **Pipeline** — Collector → Vault → Newsfeed → [TV + Slack] | Kademeli akış diyagramı | 2.0 |
| 10 | **İnsan kapısı + TV-optimizasyon** — test sayfası onayı, eski TV render script'i | Test sayfası + TV ekran görüntüsü | 1.5 |
| 11 | **Prod mühendisliği** — PAT, credential fail-fast, post-push verify, silent-failure avı, auto-failover | Kod/akış vurgu | 2.0 |
| 12 | **Kapanış** — callback: "Benchmark değildi. 'Beni tanıyor mu?' idi." + QR (deck + repo) | Cold-open dönüşü + QR | 1.0 |

### Part B — gerçek sistem detayı (agent slaytları bunlardan kursun)

**Ajanın adı: Edi** (Ake'nin Hermes ajanı). Edi her sabah Ake'ye cron sonucunu mesaj atar. Gerçek mesaj formatı (Norveççe — ekran görüntüsü olarak göster, mock gerekiyorsa bunu kullan):

```
Cronjob Response: Ceryx Collector — TÜM scraping → Vault (job_id: bc3abaf68f61)
Ceryx Collector — Fullført 2026-06-16
Vault-fil: /root/.../daily/2026-06-16.md (8,5 KB)
| Seksjon | Antall |   Nyheter 9 | AI-tips 2 | Memes 0 (Reddit-blokkert)
Nyheter (etter prioritet):
 1. Anthropic suspenderer Fable 5 og Mythos 5 (pri 850)
 2. Salesforce kjøper Fin/Intercom $3,6 mrd (pri 800)
 3. Splunk Pre-Auth RCE CVE-2026-20253 CVSS 9.8 (pri 800)
 4. npm 12 deaktiverer auto-run scripts (pri 750)
 ...
Bouvet: Søk gjennomført — ingen Bouvet-nyheter i dag.
Kvalitetskontroll: norsk 200–300 tegn, prioriteringer 600–850, kategorier spredt, ingen duplikater.
```

**Pipeline akışı (diyagram — 3 skill, tek ajan Edi, cron'la):**
1. **Ceryx Collector** (03:00, DeepSeek-V4-Flash) → HN/TLDR/Kode24/Simplifying AI tarar → Obsidian vault'a Norveççe yazar. Kaynak = gerçek yayıncı (HN/TLDR değil). Bouvet geçen haber otomatik en üst (pri 950).
2. **Newsfeed** (05:30, DeepSeek-V4-Pro) → vault'tan en yüksek öncelikli ~10 haberi seçer, analiz/kritik eder, JSON üretir → **GitHub Pages**'e push (TV karuseli).
3. **Ceryx Publisher** (06:00/09:30/13:00) → vault → Slack'e **günde 3 kez**, "Ceryx 🪶" şakacı sesiyle.

**İnsan kapısı (human-in-the-loop):** Edi içeriği `date_test`'e yazar. Ake **test sayfasına girer, kontrol eder**, onaylarsa workflow'u çalıştırır ve `date` (prod) güncellenir → TV yenilenir. "Bu adımı otomatikleştirebilirdim, bilerek bırakmadım — insan kapısı bug değil, özellik."

**TV-optimizasyon script'i:** Newsfeed içerikleri yüklerken bir script çalışır; resimleri ve içeriği **eski televizyonların render edebileceği** şekilde optimize eder (boyut/format). Donanım kısıtına saygı = gerçek prod detayı.

**Hepsi PAT token ile:** Edi tüm git işlemlerini bir GitHub PAT'i ile yapar — toplar, Obsidian'a yazar, analiz/kritik eder, en alakalıları bulup **GitHub'a push eder**, Ake'ye haber verir, Slack'e gönderir.

**Prod mühendisliği (güvenlik/güvenilirlik — Ake'nin markası, skill'lerden):**
- **Step 0 — credential fail-fast:** push'tan önce PAT'i **authenticated** `/user` endpoint'ine karşı test eder. *Neden:* public repo'lar unauthenticated çağrıya 200 döner → false positive. Token süresi dolmuşsa iş baştan durur, boşa emek yok.
- **Post-push verification (zorunlu):** `git push` exit code'u yetmez; `git fetch` + local HEAD vs origin/main karşılaştırması. "Cron `ok` = ajan döngüsü bitti, veri GitHub'a ulaştı demek DEĞİL."
- **Silent failure avı:** `empty_response_exhausted` → cron yeşil, sıfır iş, Discord bildirimi bile yok. Tek kanıt: GitHub'da eksik klasör. → her run sonrası klasör kontrolü.
- **Auto-failover:** OpenRouter 403 → Azure Foundry'e geç, tekrar dene.
- **Status lifecycle:** `available → newsfeed → slack-published` — tek vault'u 3 skill çakışmasız paylaşır.
- **Tirith:** `cat | python3` pattern'ini bloklar (injection koruması).

---

## 8. Demo Kararı (20 dk)

Part B zaten gerçek sistemin show-and-tell'i — esas "demo" bu. Seçenekler:
- **Önerilen:** Edi'nin sabah mesajını + test sayfasını + canlı GitHub repo/Pages'i + Slack mesajlarını göster. İstersen **canlı Discord/Slack'ten Edi'ye mesaj at**, projeksiyonda cevaplasın (~1-2 dk, düşük risk, multi-gateway kanıtı).
- **Opsiyonel (ilk istediğin):** Edi'ye canlı "küçük bir CLI tool yaz + commit et" yaptır. 20 dk'da riskli — istersen yap ama **video yedeği** çek; ya da tamamen kes, çünkü pipeline zaten "Hermes GitHub'a commit'liyor"u daha güçlü gösteriyor.
- **Asla:** internet/LLM'e bağımlı uzun canlı build'i tek yedeksiz deneme.

---

## 9. Ake'nin sağlayacağı asset'ler (ekran görüntüleri — placeholder bırak)
- [ ] Edi'nin gerçek **sabah mesajı** (Slack/Discord/Telegram screenshot)
- [ ] **Test sayfası** görüntüsü (onay kapısı)
- [ ] **Eski TV** ekranında dönen karusel (fotoğraf)
- [ ] **GitHub repo / Pages** (Dberg042/BKBD_newsfeed) — commit geçmişi
- [ ] **Slack** Ceryx yayınları (3 slot)
- [ ] Skill dosyalarından kod parçacıkları (Step 0 credential check, post-push verify) — "real engineering" slaytı için

---

## 10. Sahnede doğru söyle — kritik fact'ler (tam liste companion'da)
- Yaratıcılar: **Boris Cherny** (Claude Code), **Jeffrey Quesnelle** (Nous CEO), **Teknium** (Hermes serisi).
- **Nous Research** (Noose değil), NYC 2023. **Claude Code** (Cloud Code değil).
- Opus 4.5: 24 Kas 2025. Hermes lansman: 25 Şub 2026. Hermes #1: 10 May 2026, ~224B token/gün (OpenClaw 186B).
- Hafıza: MEMORY.md 2.200 / USER.md 1.375 karakter (9.000 DEĞİL). Dreamer/Deriver = Honcho (çekirdek değil).
- Güvenlik: 7 katman, varsayılan deny + fail-closed; ama `--yolo`/`off` ile kapatılabilir.
- Kodlama: büyük kod tabanında **Claude Code en iyisi**; `hermes mcp serve` ile birlikte çalışabilirler.
- ⚠️ `hermes-agent.ai` resmî DEĞİL (fan/affiliate). Resmî: `hermes-agent.nousresearch.com`.

---

## 11. Agent için Yapım Kuralları
- Tek `index.html`, inline CSS/JS, harici bağımlılık yok (font/ikon/görsel gömülü).
- 16:9 sabit; `frontend-slides`'ın `viewport-base.css` mantığı.
- Klavye nav (←/→), ilerleme göstergesi, erişilebilir kontrast, `prefers-reduced-motion`.
- Köşede küçük **👨‍💻/💼** işareti (slayt dev-derin mi iş-tarafı mı).
- Ake asset'leri için **placeholder** bırak; dosya gelince değiştir.
- Bitince: `scripts/deploy.sh` (Vercel) + `scripts/export-pdf.sh` (yedek PDF).
- ~12 slayt; Part A 7 slayt (~12 dk), Part B 5 slayt (~8 dk).

---

## 12. Companion dosyalar
- `hermes-fagkveld-sunum-plani.md` — tam anlatım, hikaye, doğrulanmış fact'ler, güvenlik deep-dive, fact kartı.
- Bu dosya (`context.md`) — görsel/asset/yapım brief'i + 20-dk akış (Part A + Part B).