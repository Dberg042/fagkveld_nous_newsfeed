# Fagkveld Sunum Planı — "Hermes: Hatırlayan Ajan"
### *The agent that grows with you*

> **Bu dosya ne için?** Bunu bir slayt-LLM'ine (Canva / Gamma / Claude) verip slaytları ürettireceksin. Her slayt bloğunda 4 şey var:
> - **🖼️ Görsel fikri** — slaytta ne görünsün
> - **📝 Slayta yazılacak** — ekrana basılacak kısa metin (İngilizce; istersen LLM'e "render in Norwegian" dedirt)
> - **🎤 Anlatım (sen)** — sahnede ne söyleyeceğin / hikaye dokunuşu
> - **✅ Doğrulanmış fact** — sahnede yanlış söylememen için kontrol edilmiş bilgi
>
> **Künye:** ~45–60 dk · Karışık kitle (dev + danışman/satış) · Demo: terminal + Discord + canlı newsfeed pipeline
>
> **Dil önerisi:** Slaytlar İngilizce (karışık + teknik kitleye nötr), konuşma Norveççe. Slayt-LLM'ine "keep slide text English, I'll narrate in Norwegian" diyebilirsin.

---

## 🎬 COLD OPEN (Slide 0 — sahneye çıkar çıkmaz)

Teknik slayt yok. Karanlık ekran, tek cümle.

**📝 Slayta yazılacak:**
> *In 90 days, an open-source agent from a 30-person lab dethroned the most-used AI agent in the world.*
> *Nobody at the big three saw it coming.*

**🎤 Anlatım:** "Bu akşam size son 3 ayda olan bir şeyi anlatacağım. Küçük bir ekibin, kendi işlerini kolaylaştırmak için yaptıkları bir araç, OpenAI-Anthropic-Google üçlüsünün gölgesinde sessizce büyüdü ve dünyanın en çok kullanılan AI ajanı oldu. Adı Hermes. Ama önce, bunu mümkün kılan kırılma noktasından başlayalım."

*Neden işe yarıyor:* Hem dev hem satışçı "nasıl yani?" diye merak ediyor. Gerilim kuruyorsun, cevabı 9. slaytta veriyorsun.

---

## 1️⃣ 2025: "Ajanların Yılı" — ama asıl kırılma Opus 4.5

**🖼️ Görsel fikri:** Solda "2025 = Year of AI Agents" manşet kolajı (hype), sağda tek bir net grafik: Boris Cherny'nin %0 → %100 AI-yazılan-kod eğrisi.

**📝 Slayta yazılacak:**
- 2025: everyone *said* it was the year of agents
- Nov 24, 2025: Claude Opus 4.5 ships — "best model in the world for coding & agents"
- Boris Cherny (creator of Claude Code): *first time Claude Code wrote 100% of my code*
- 44 PRs in a week → 259 PRs in 30 days
- The threshold: AI crossed from "assistant" to "I'll just let it do it"

**🎤 Anlatım:** "2025 boyunca herkes 'ajanların yılı' dedi durdu ama ortada hâlâ promptla itip kakılan, her şeyi elle düzelttiğimiz araçlar vardı. Asıl kırılma kasım sonunda geldi: Opus 4.5. Claude Code'un yaratıcısı Boris Cherny, modeli birkaç hafta kullandıktan sonra 'hayatımda ilk kez kodumun %100'ünü Claude Code yazdı' dedi — bir haftada 44 PR, sonra bir ayda 259. İlginç olan şu: Boris en yavaş, en büyük modeli seçiyor (Opus 4.5 + thinking), çünkü daha az yönlendirme gerektirdiği için sonuçta daha hızlı bitiriyor. İşte o an 'neden ben yazayım ki?' eşiği geçildi."

**✅ Doğrulanmış fact:**
- Opus 4.5 — 24 Kasım 2025, Anthropic. Gemini 3 Pro ve GPT-5.1'i kodlama benchmark'larında geçti, ~%80.9 SWE-bench.
- Boris Cherny = Claude Code'un yaratıcısı/başı. "We've crossed a chasm" — onun ifadesi.
- Jeffrey'nin (Nous CEO) podcast'teki "modeller en iyi yazılımcıdan %1 daha iyi oldu" çerçevesi: bunu **Jeffrey'nin yorumu** olarak sun, kanıtlanmış metrik gibi değil. "Nous'un CEO'su bir podcast'te şöyle diyor..." de.

---

## 2️⃣ Modeller hazır oldu → Claude Code & OpenClaw patlaması → ve iki sorun

**🖼️ Görsel fikri:** Üç kutu. (1) Claude Code — IDE/terminal copilot. (2) OpenClaw — "the people's agent" + kırmızı uyarı rozetleri. (3) Ortak iki sorun: 🧠 Amnesia + 🔓 Security.

**📝 Slayta yazılacak:**
- Models got "good enough" → agents exploded into the mainstream
- **OpenClaw** (Peter Steinberger, Nov 2025): self-hosted agent, took the world by storm
- But it brought two problems with it:
  - 🔓 **Security crisis** — 512 vulns in first audit · 138+ CVEs · one-click RCE (CVE-2026-25253) · Microsoft: *"not appropriate to run on a standard personal or corporate machine"*
  - 🧠 **Amnesia** — Claude Code, OpenClaw & co. forget everything between sessions. You re-explain context every single time.

**🎤 Anlatım:** "Modeller birden 'yeterince iyi' olunca ajanlar ana akıma taştı. OpenClaw fırtına gibi geldi — herkes kendi sunucusunda bir ajan çalıştırmaya başladı. Ama iki sorunu da beraberinde getirdi. Birincisi güvenlik: bu benim alanım, o yüzden biraz duracağım. İlk auditte 512 açık çıktı, tek tıkla makineyi ele geçiren bir RCE vardı, Microsoft resmen 'bunu iş bilgisayarında çalıştırmayın' dedi. İkincisi ise daha sinsi: hafıza. Pazartesi öğrettiğini salı unutuyor. Her oturumda aynı şeyi baştan anlatıyorsun."

**✅ Doğrulanmış fact:**
- OpenClaw: Peter Steinberger (Avusturyalı dev), Kasım 2025. Varsayılan olarak `0.0.0.0`'a bağlanıyordu → yüz binlerce instance internete açık kaldı.
- CVE-2026-25253: cross-site WebSocket hijack → tek tıkla RCE, CVSS 8.8. v2026.1.29'da yamandı.
- CVE-2026-32922: privilege escalation, CVSS 9.9.
- ClawHub: 2.857 skill'den 341'i zararlı (335'i tek "ClawHavoc" kampanyası).

*Danışman/satış için köprü:* "Bir müşteriye 'ajan kuralım' derken, hangi ajan olduğu güvenlik açısından her şeyi değiştiriyor."

---

## 3️⃣ Hermes Agent nedir? (harness kavramı + bir kasırga hikayesi)

**🖼️ Görsel fikri:** Ortada LLM (değiştirilebilir bir fiş gibi), etrafında "harness" halkası: tools, memory, skills, gateway, scheduler. Altında Nous Research logosu + "Hermes" model soyağacı (2023 fine-tunes → 2026 Agent).

**📝 Slayta yazılacak:**
- Hermes Agent = a **harness**, not a model. The scaffolding *around* any LLM that turns it into a persistent, autonomous agent.
- Built by **Nous Research** (NYC, 2023) — open-source lab, decentralized-AI ethos
- Lineage: the *Hermes* name started as fine-tuned open models (55M+ HF downloads). The **Agent** is the new chapter.
- Launched **Feb 25, 2026**. MIT license. Runs on a $5 VPS or a GPU cluster.

**🎤 Anlatım (hikaye dokunuşu):** "Önce kavram: 'harness'. Hermes bir model değil — herhangi bir modelin etrafına geçirilen bir koşum takımı. Modeli al, Hermes'in koşumunu tak, ortaya kalıcı, hafızalı, kendi başına iş yapan bir ajan çıkıyor.

Hikayesi de güzel: Hermes en başta satılacak bir ürün değildi. Nous Research'teki araştırmacıların kendi işlerini otomatikleştirmek için yaptığı **şirket-içi bir araçtı** — hatta OpenClaw daha çıkmadan önce ellerinde bir versiyonu vardı. Ekip aracı hobiyle, severek kullandığı için ürün rakiplerinden çok daha cilalı ve sağlam oldu. Kurucusu Jeffrey'nin deyimiyle 'son üç ayda bir kasırga' yaşandı."

**✅ Doğrulanmış fact:**
- Nous Research: 2023, NYC, $65M yatırım. Kurucular yukarıda (Slide 1 notu).
- **Teknium** = orijinal Hermes serisinin geliştiricisi, Head of Post Training, takma isimli kalıyor — bunu söylersen open-source topluluğundaki devler bayılır.
- Hermes Agent: 25 Şubat 2026 lansman, MIT lisans.
- "Whirlwind / normieville / emergent behavior" anlatısı: senin podcast notların. Jeffrey'ye atfederek anlat, "sıradan insanlar bile (normieville) kullanmaya başladı, AI'ın sadece gelişmiş bir Google araması olmadığını, arkada gerçek iş yapabildiğini gördüler" — bu cümle kitleyi yakalar.

---

## 4️⃣ Neden Hermes? Neden CrewAI / n8n / LangChain değil?

**🖼️ Görsel fikri:** Bir spektrum çizgisi. Solda "kütüphane/lego" (sen kurarsın), sağda "hazır ajan" (kutudan çıkar çalışır). Her aracı çizgiye yerleştir.

**📝 Slayta yazılacak:**
- **LangChain** = a *library*. You assemble the agent. Power + boilerplate. You own memory, state, glue.
- **CrewAI** = a multi-agent *framework*. Great for role-based orchestration POCs. State & persistence still on you.
- **n8n** = workflow *automation* (visual nodes). Deterministic pipelines, not an autonomous reasoning agent.
- **Hermes** = a *batteries-included autonomous agent*. Memory, skills, 40+ tools, multi-platform gateway, cron — all built in, day one.

**🎤 Anlatım:** "Şimdi en çok gelen soru: 'CrewAI/LangChain/n8n var zaten, fark ne?' Cevap kategori farkı. LangChain bir kütüphane — sana lego veriyor, ajanı sen kuruyorsun, hafızayı sen yönetiyorsun. CrewAI çok-ajanlı orkestrasyon için güzel bir framework ama yine iskeleti sen kuruyorsun. n8n ise workflow otomasyonu — node bağlıyorsun, deterministik, ama 'düşünen' bir ajan değil. Hermes ise kutudan çıkar çıkmaz çalışan, hafızası-skill'i-gateway'i hazır gelen bir ajan. Diğerleriyle 'inşa edersin', Hermes'le 'kurarsın ve konuşmaya başlarsın'."

**✅ Doğrulanmış fact:** Hermes'in built-in'leri: 40+ tool, persistent memory (MEMORY.md/USER.md), skill sistemi, 6 terminal backend (local/Docker/SSH/Singularity/Modal/Daytona), cron scheduler, MCP desteği, 200+ model (no lock-in). Kaynak: resmî docs + README.

---

## 5️⃣ Karşılaştırma Tablosu (anchor slide — danışmanlar fotoğraf çeker)

**🖼️ Görsel fikri:** Temiz tablo, Hermes satırı vurgulu.

**📝 Slayta yazılacak:**

| | Çalışma yeri | Hafıza | En iyi olduğu yer | Zayıf nokta |
|---|---|---|---|---|
| **Azure AI Foundry** | Cloud (Azure) | Session, manuel | Enterprise compliance, SLA | Lock-in, maliyet |
| **CrewAI** | Local Python | Yok (manuel) | Multi-agent POC | State sende, prod değil |
| **n8n** | Self-host/cloud | Workflow state | Deterministik otomasyon | Otonom akıl yürütme yok |
| **Claude Code / Codex** | Terminal/IDE | Oturum-kapsamlı | **Büyük kod tabanı, çok-dosyalı refactor (sınıfının en iyisi)** | Oturum sonu sıfırlanır; Anthropic-only |
| **OpenClaw** | Self-hosted | Sınırlı | Erişilebilirlik, ClawHub | 🔓 Ciddi güvenlik geçmişi |
| **Hermes** | Self-hosted (VPS+) | **Persistent + skills** | Hafıza, otonomi, multi-gateway, MIT, model-agnostik | Yeni (Şub 2026), az vaka; kodlama kalitesi takılan modele bağlı |

**🎤 Anlatım:** Tabloyu tek tek okuma — "üç şeye bakın" de: çalışma yeri, hafıza sütunu, ve en sağdaki zayıf nokta. "Hermes'in tek gerçek zayıflığı yaşı — çok yeni. Ama o boşluğu hafıza ve otonomiyle kapatıyor."

**🎤 Adillik (kitle teknik, hakkını ver):** "Karşılaştırmayı tek taraflı yapmayacağım, çünkü değil. **Saf kodlamada, büyük bir kod tabanını anlayıp tutarlı çok-dosyalı refactor yapmada Claude Code hâlâ sınıfının en iyisi.** Hermes'in kodlama kalitesi içine taktığın modele bağlı — Claude Sonnet takarsan harika, ucuz yerel 70B takarsan tool seçiminde zayıflıyor. Yani 'Hermes kodlama' demek aslında 'Hermes + güçlü model' demek."

**🎤 Rakip değil, tamamlayıcı (güçlü mesaj):** "İkisini karşı karşıya koymak zorunda değilsin. `hermes mcp serve` ile Hermes bir MCP sunucusu olarak Claude Desktop'a veya Cursor'a bağlanabiliyor — yani Claude Code'u günlük kodlama arayüzün olarak kullanıp, Hermes'i arkadaki kalıcı hafıza ve background-task katmanı olarak çalıştırabilirsin. Birlikte çalışıyorlar."

**🎤 Bonus (satış köprüsü):** "Hangisi ne zaman?" diye ekle: Azure zaten Azure'daki compliance müşterisi için; n8n basit deterministik akış için; Claude Code IDE'de derin kodlama için; Hermes self-hosted + kalıcı + çok-görevli + veri-hassas senaryolar için.

> 🔎 **Kaynak notu (sahnede söyleme, senin için):** Bu satırların bir kısmını `hermes-agent.ai/vs/claude-code`'dan çapraz kontrol ettim. **O site resmî değil — bir fan/affiliate sayfası** (altta itiraf ediyor) ve "FlyHermes" adlı ücretli hosting'e funnel'lıyor. Olgusal iddiaları çoğunlukla doğru ama çerçevesi tek taraflı ("Claude Code Telegram'a mesaj atamıyor" gibi haksız ✗'ler). Anekdot maliyet rakamlarına ($9/ay, $14/ay) ve "OpenAI Tools Hub review"a sahnede güvenme — doğrulanamaz. Pricing göstereceksen Claude Code'un güncel fiyatını canlı kontrol et, ezbere sayı verme.

---

## 6️⃣ Ajan hafıza türleri — ve Hermes'te gerçekte nasıl çalışıyor

> ⚠️ **SAHNEDE DİKKAT — 3 yaygın yanlış (bir dev seni buradan yakalar):**
> 1. "Hot Memory ~9.000 karakter" diye bir şey **yok**. Gerçek: MEMORY.md = 2.200 karakter (~800 token), USER.md = 1.375 karakter (~500 token). Toplam ~1.300 token.
> 2. Hafıza **otomatik sıkışmaz**. Limit dolunca araç hata döndürür, ajan o turda **elle** yer açar.
> 3. "Deriver / Dialectic / Dreamer rüya döngüsü" Hermes çekirdeği **değil** — bunlar **Honcho**'ya (8 opsiyonel harici provider'dan biri) ait. Çekirdek `session_search` LLM özetlemesi yapmaz, ham mesaj döner.

**🖼️ Görsel fikri:** 4 katmanlı diyagram (aşağıda ayrı bir diyagram olarak da çizdirebilirim).

**📝 Slayta yazılacak — Hermes'in hafıza katmanları:**
1. **Working memory** — context window + oturum başı sistem promptu (frozen snapshot, prefix-cache dostu)
2. **Semantic memory** — `MEMORY.md` (ortam/araç/öğrenilenler) + `USER.md` (kullanıcı profili), `~/.hermes/memories/`
3. **Procedural memory** — Skill Library: `~/.hermes/skills/` + `SKILL.md`, progressive disclosure, learning loop (zor görevi çözünce skill yazar)
4. **Episodic memory** — `~/.hermes/state.db` (SQLite + FTS5), `session_search` ile haftalar önceki konuşmayı bulur
- *Opsiyonel:* 8 harici provider (Honcho, Mem0, Supermemory, OpenViking…) — knowledge graph, dreaming, fact extraction ekler

**🎤 Anlatım:** "Ajan hafızası dört çeşit: çalışma, anlamsal, prosedürel, episodik. Çoğu ajan bunların bir-ikisini yapıyor; Hermes dördünü de yapıyor. Anlamsal hafıza basit markdown dosyaları — MEMORY.md ve USER.md. Bilerek küçük tutulmuş, çünkü her oturumda prompta giriyor. Prosedürel hafıza en sevdiğim kısım: zor bir işi çözünce kendine bir SKILL.md yazıyor, bir daha sıfırdan çözmüyor. Episodik kısım ise SQLite'ta tüm geçmiş — 'geçen hafta neyi konuşmuştuk?' diye arayabiliyor. CoALA çerçevesiyle güzel örtüşüyor (ama 'birebir aynısı' demeyeceğim, o kadar da değil)."

**✅ Doğrulanmış fact:** Hepsi resmî Memory docs'tan. Frozen snapshot bilinçli: prefix cache performansı için.

---

## 7️⃣ DEMO — Bölüm A: Terminal + Discord (Hermes'i canlı görelim) ⭐

**🖼️ Görsel fikri:** Slayt minimal — sadece "LIVE DEMO" + küçük bir terminal ikonu. Asıl gösteri ekranda.

**Demo akışı (provalı + yedek videolu):**
1. **Kurulum (göster, canlı kurma):** `curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash` slaytta dursun. Sen kurulu kopyada `hermes`, `hermes model` (provider değiştir — "tek satır, kod yok"), `hermes tools`.
2. **Sıfırdan CLI tool + GitHub commit:** Hermes'e ver →
   > *"Create a Python CLI tool `pdf-redact` that takes a PDF and a list of regex patterns, redacts matches, outputs a redacted PDF. Add tests + README. Then init git, create a GitHub repo under my account, and push with a clean commit message."*
   - Plan yapışını, tool seçişini, kod+test yazışını anlat.
   - **Bilerek bir hata bırak** → "şimdi nasıl debug ediyor görelim" (en güçlü an).
3. **Discord gateway:** Telefonundan Discord'a yaz, aynı ajan oradan cevaplasın → "ajan laptopuma bağlı değil, cloud VM'de çalışıyor, ben Discord'dan konuşuyorum."

**🎤 Anlatım köprüsü:** "Tek bir gateway process'ten Telegram, Discord, Slack, CLI — hepsi aynı ajana, aynı hafızaya."

*Neden pdf-redact:* Senin güvenlik/GDPR alanına oturuyor, danışman tarafı "müşteriye bunu satarım" diyor.

---

## 8️⃣ DEMO — Bölüm B: Gerçek dünya — Office TV Newsfeed pipeline ⭐⭐

> Bu senin kendi prod sistemin. "Slayt değil, gerçekten her sabah çalışıyor" demek izleyiciyi vurur.

**🖼️ Görsel fikri:** Akış diyagramı (aşağıda ayrı çizdirilebilir):
`Ceryx Collector → Obsidian Vault → [Newsfeed → GitHub Pages TV] + [Ceryx Publisher → Slack]`

**📝 Slayta yazılacak:**
- **Ceryx Collector** (03:00): HN, TLDR, Kode24, Simplifying AI'ı tarar → Obsidian vault'a Norveççe yazar
- **Newsfeed** (05:30): vault → 7–10 JSON haber → GitHub Pages → ofis TV'sinde dönen karusel
- **Ceryx Publisher** (06:00/09:30/13:00): vault → Slack'e günde 3 yayın, "Ceryx" şakacı sesiyle
- **Tek vault, üç ajan** — çakışma yok
- **Bouvet kuralı:** Bouvet geçen her haber otomatik en üstte (priority 900+) 😄

**🎤 Anlatım (eğlenceli dokunuş):** "Bu sistemi ofis TV'miz için ben kurdum ve şu an her sabah çalışıyor. Ajanların isimleri Yunan mitolojisinden: Hermes haberci tanrı, Ceryx de onun habercisi oğlu — Slack mesajlarını '🪶 Ceryx' diye imzalıyor. Bir de küçük bir easter egg var: Bouvet geçen her haber otomatik en üste çıkıyor. Patrona selam." (gül)

**✅ Doğrulanmış fact:** Skill dosyalarından — Collector `DeepSeek-V4-Flash`, Newsfeed `DeepSeek-V4-Pro`, OpenRouter↔Azure Foundry auto-failover. Hepsi gerçek senin repo'nda (`Dberg042/BKBD_newsfeed`).

---

## 9️⃣ Ajan Orkestrasyonu — basit ajanlardan dayanıklı sisteme

> Burası dev'lerin en çok değer vereceği slayt. "Tek ajan kolay, orkestrasyon zor" mesajı.

**🖼️ Görsel fikri:** Status lifecycle şeması: `available → newsfeed / slack-published`. Yanında cron saatleri ve failover okları.

**📝 Slayta yazılacak — gerçek prod dersleri:**
- **Status lifecycle** — tek vault'u üç ajan paylaşıyor; `available → newsfeed → slack-published` ile çakışmasız koordinasyon
- **Auto-failover** — OpenRouter 403 → Azure Foundry'e geç, tekrar dene (sağlayıcı çökse de pipeline ayakta)
- **Silent failure avı** — `empty_response_exhausted`: cron `ok` der ama sıfır iş yapılmıştır → çıktı dosyasını kontrol et
- **Human-in-the-loop gate** — Newsfeed sadece `date_test`'i günceller; prod `date`'i **Ake elle onaylar** (otomatikleştirmemeyi bilinçli seçtim)
- **Tirith güvenlik tarayıcı** — `cat | python3` pattern'ini bloklar (prompt-injection/exfiltration koruması)

**🎤 Anlatım:** "Bir ajan çalıştırmak kolay. İşin zor kısmı: sağlayıcı çökerse? İki ajan aynı haberi iki kere yayınlarsa? Cron 'tamam' der ama hiçbir şey yapmamışsa? Bunların hepsi başıma geldi, çözümlerini sisteme gömdüm. En sevdiğim detay: TV'ye haber çıkmadan önce **ben elle onaylıyorum** — bu adımı otomatikleştirebilirdim ama bilerek bırakmadım. İnsan kapısı bazen özelliktir, bug değil."

**🎤 Güvenlik köprüsü:** "Bu beni bir sonraki konuya götürüyor — ve bu benim asıl alanım: güvenlik." → Slide 9B'ye geç.

---

## 🔒 9B — Hermes güvenli mi? (senin uzmanlık slaytın ⭐)

> Bu slayt seni odadaki en değerli kişi yapar. Kimse bir ajanı güvenlik gözüyle anlatmıyor. Sen anlat. Ama **dürüst** anlat — "güvenli" diye satma, "şu koşullarda güvenli" diye anlat. Senin markan zaten bu.

**🖼️ Görsel fikri:** İki kolon. Sol: "OpenClaw'ın yaptığı hatalar" (kırmızı). Sağ: "Hermes'in aynı yerde yaptığı tasarım" (yeşil). Altta sarı bir şerit: "ama dikkat — bunlar kapatılabilir".

**📝 Slayta yazılacak — Hermes'in 7 katmanlı savunması (defense-in-depth):**
1. **User authorization** — varsayılan **deny**; allowlist + DM pairing (kriptografik kod, 1 saat TTL, rate-limit, 5 hatada kilit)
2. **Dangerous command approval** — manual / smart / off; timeout'ta **fail-closed** (cevap gelmezse reddet)
3. **Hardline blocklist** — `--yolo` ile bile geçilemeyen taban: `rm -rf /`, fork bomb, `mkfs`, `dd`, `curl | sh`
4. **Container isolation** — Docker `--cap-drop ALL`, `no-new-privileges`, pids-limit, hardened tmpfs
5. **MCP credential filtering** — alt süreçlere sadece güvenli env değişkenleri; hata mesajlarında token **[REDACTED]**
6. **Context file injection scanning** — `AGENTS.md`/`SOUL.md` prompt-injection ve görünmez Unicode için taranır
7. **Cross-session isolation + input sanitization** — oturumlar birbirinin verisine erişemez

**Ekstra (slaytta küçük):** SSRF koruması (RFC1918 + cloud metadata `169.254.169.254` bloklu, fail-closed) · **Tirith** içerik-düzeyi tarayıcı (homograph, pipe-to-interpreter) · website blocklist · tedarik-zinciri advisory tarayıcı (örn. zehirlenmiş `mistralai 2.4.6`'yı işaretler).

**🎤 Anlatım (OpenClaw kontrastı):** "Hatırlayın, OpenClaw neyi yanlış yaptı: varsayılan olarak `0.0.0.0`'a bağlanıp internete açıldı, auth kapalıydı, WebSocket origin doğrulaması yoktu. Hermes'in dokümanına baktığınızda neredeyse her madde bu hataların tam tersi: varsayılan **deny**, onay gelmezse **reddet**, ve `--yolo` deseniz bile sistemi yok edecek komutları çalıştırmayı reddeden bir 'taban' var. Bu tesadüf değil — OpenClaw krizinden ders çıkarılarak tasarlanmış gibi duruyor."

**🎤 Ama dürüst ol — "güvenli" mutlak değil (bunu söylemen seni güvenilir yapar):**
- ⚠️ **Korumalar opt-in / config'e bağlı.** `approvals.mode: off`, `--yolo`, `GATEWAY_ALLOW_ALL_USERS=true` mevcut. Varsayılanlar iyi ama dikkatsiz operatör kapatabilir. "Güvenli varsayılan ≠ güvenli kurulum."
- ⚠️ **Container backend'lerde dangerous-command kontrolü atlanır** (sınır artık container). İzolasyon zayıfsa risk host'a geçer.
- ⚠️ **Tirith varsayılan `fail_open: true`** — kurulu değilse komut geçer (pattern-matching yine çalışır). Yüksek güvenlikte `fail_open: false` yap.
- ⚠️ **Genç proje + geniş saldırı yüzeyi** (40+ tool, shell, browser, MCP). CVE yığını olmaması "güvenli" demek değil — daha az incelenmiş, daha yeni bir hedef demek.
- ⚠️ **Temel risk sınıfı duruyor:** ajan hâlâ LLM-üretimi kod çalıştırıyor. Prompt injection bu sınıftaki TÜM ajanlar için var; Hermes azaltıyor (tarama, SSRF, injection-detection) ama **sıfırlayamıyor**.

**🎤 Danışman sonucu (net mesaj):** "Yani müşteriye dürüst cevap: Hermes, bu sınıftaki en güvenlik-bilinçli ajanlardan biri — ama 'kur ve unut' değil. Veri-hassas, self-hosted senaryoda **doğru kurulursa** savunulabilir bir seçim: container backend, açık allowlist, prod'da YOLO yok, Tirith fail-closed, non-root, `.env` 0600. İşte tam burada biz danışman olarak değer katıyoruz — aracı değil, **güvenli kurulumu** satıyoruz."

**✅ Doğrulanmış fact:** Hepsi resmî güvenlik docs'tan (`/docs/user-guide/security`). 7 katman, hardline blocklist, Tirith, SSRF, DM pairing parametreleri (8 karakter, 1 saat TTL, 5-hata kilit) dahil.

---

## 🔟 Kapanış — bizim için ne demek + ilham

**🖼️ Görsel fikri:** Cold-open'a geri dön. Aynı cümle, ama şimdi cevabı biliyoruz.

**📝 Slayta yazılacak:**
- The shift: from **chat-first** tools → **persistent, self-improving** agents that compound over time
- Hermes won not on a benchmark, but on **memory + ownership + polish** — a passion project that reached "normieville"
- For us at Bouvet:
  - ✅ Self-hosted + data-sensitive + persistent automation müşterileri için fit
  - ⚠️ Basit one-shot iş / saf Azure müşterisi / Python'a uzak ekip için **değil**
  - 💡 Güvenlik + AI kesişimi = bizim danışmanlık avantajımız
- **Try it:** `curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash` — $5 VPS yeter

**🎤 Kapanış cümlesi:** "2025 ajanların yılıydı dediler. Ama belki de asıl hikaye şu: en iyi araç, en büyük şirketten değil, kendi sorununu çözmek isteyen tutkulu küçük bir ekipten çıktı. Ve o araç hatırlıyor. Soru benchmark değildi — 'bu araç beni tanıyor mu?' idi. Cevap evetti." → Q&A.

---

## 📋 Sahnede doğru söyle — hızlı fact kartı

| İddia | Doğrusu |
|---|---|
| Yaratıcı | **Boris Cherny** (Claude Code), **Jeffrey Quesnelle** (Nous CEO), **Teknium** (Hermes serisi) |
| Şirket | **Nous Research** (Noose değil), NYC, 2023, $65M |
| Araç | **Claude Code** (Cloud Code değil) |
| Opus 4.5 | 24 Kasım 2025 |
| Hermes lansman | 25 Şubat 2026 |
| Hermes #1 | 10 Mayıs 2026, ~224B token/gün (OpenClaw 186B) |
| GitHub | ~192k yıldız (Mayıs'ta 140k'dı) |
| Hafıza limitleri | MEMORY.md 2.200 / USER.md 1.375 karakter (9.000 DEĞİL) |
| Dreamer/Deriver | Honcho'ya ait, Hermes çekirdeği değil |
| Güvenlik | 7 katmanlı; varsayılan **deny** + fail-closed; ama `--yolo`/`off` ile kapatılabilir → "kur ve unut değil" |
| Kodlama | Büyük kod tabanında **Claude Code en iyisi**; Hermes'in kalitesi taktığın modele bağlı |
| Birlikte çalışma | `hermes mcp serve` → Hermes, Claude Desktop/Cursor'a MCP sunucusu olur (rakip değil, tamamlayıcı) |
| ⚠️ `hermes-agent.ai` | Resmî DEĞİL — fan/affiliate sitesi, FlyHermes'e funnel'lıyor. Anekdot rakamlarına güvenme. Resmî: `hermes-agent.nousresearch.com` |

---

## ✅ Demo hazırlık checklist

- [ ] Tüm demoyu önceden **video kaydet** (API rate-limit / internet kesintisi için yedek)
- [ ] Hermes iki ortamda hazır: local + cloud VM
- [ ] GitHub auth, LLM API key, `.env` test edilmiş
- [ ] Demo promptlarını bir dosyaya yaz (sahnede yazma)
- [ ] Discord gateway telefonunda hazır
- [ ] Newsfeed pipeline'ın canlı çalıştığını göster (TV ekranı görüntüsü / GitHub Pages linki)
- [ ] Karşılaştırma tablosu ve fact kartı yanında bulunsun

---

## 🇳🇴 Ekibe gönderim için Norveççe özet (3–4 satır)

> **Fagkveld: Hermes — agenten som husker**
>
> Jeg holder en faglig presentasjon (~50 min) om Hermes Agent fra Nous Research — den åpne kildekode-agenten som på 90 dager gikk forbi OpenClaw og ble verdens mest brukte AI-agent. Vi starter med vendepunktet (Opus 4.5), ser på hvorfor Hermes skiller seg fra CrewAI, n8n, LangChain og Claude Code, og hva som gjør den spesiell: persistent minne, selvgenererende ferdigheter og en innebygd læringssløyfe. Så en live demo — Hermes bygger et CLI-verktøy fra bunnen og pusher til GitHub, pluss min egen newsfeed-pipeline som kjører i produksjon for kontor-TV-en. Målet: at både utviklere og rådgivere ser hvor self-hosted, hukommelsesbaserte agenter passer i kundeprosjektene våre — særlig der datasensitivitet, GDPR og vendor lock-in er sentralt.
