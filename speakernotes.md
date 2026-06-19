# 🎤 Speaker Notes — «Var det egentlig en agent?»

Manus til presentasjonen. Tenk på dette som en kompis som hvisker deg i øret: *hva* du sier, og *hvordan* du sier det. Du trenger ikke lese ordrett — bildene gjør halve jobben, du limer dem sammen.

---

## Før du begynner

**Tre regler for tonen:**
1. **Du forteller en historie — din historie.** Snakk som til en kollega på kaffepause, ikke som en pressemelding.
2. **Tørrvittig slår høytidelig.** Smil med, ikke selg. Når du innrømmer en svakhet, vinner du salen.
3. **La punchlinene lande.** Etter en god setning: ti stille i to sekunder. Stillhet er ikke pinlig — det er dramaturgi.

**Navigasjon (det eneste du trenger i fingrene):**
- **→ / mellomrom** = neste · **←** = tilbake · **Home/End** = først/sist
- Teller nede til høyre viser hvor du er (`X / 20`). Grønn stripe nederst = framdrift.
- Noen slides **bygger seg i flere steg** — de er tydelig merket med 🖱️ nedenfor. Der klikker du *inni* sliden før du går videre.
- `L` = bytt språk · `E` = rediger tekst live (ikke trykk ved et uhell foran publikum 😅).

**Reisen i fem akter (~25 min + spørsmål):**
| Akt | Slides | Hva det handler om |
|-----|--------|--------------------|
| **Prolog** | 1 | Kroken: «er dette egentlig en agent?» |
| **Del A — Hermes-historien** | 2–12 | Vendepunktet, kaoset, helten, og hvorfor den er spesiell |
| **Del B — Det jeg bygde** | 13–16 | Newsfeed, Edi, Ceryx, menneske-gaten |
| **Del C — Under panseret** | 17–19 | Tech-stack + feilene agenten fikset selv |
| **Avslutning** | 20 | Takk + Hermes sier hei |

> 💡 Tidene under er forslag, ikke lov. Hvis salen er med deg — bruk tiden.

---

## PROLOG

### 1 · «Var det egentlig en AI agent?» `(sIntro)` — ⏱️ ~60 sek
**Fortell:**
> «Jeg har rota med AI-agenter siden 2024. Prøvd alt mulig. Og hele tiden satt jeg med samme følelse: er dette *egentlig* en agent? Eller bare en chatbot med fin hatt?»

Pek på bildet — de seks tingene som *burde* definere en agent (mål, autonomi, verktøybruk, loop, minne, stoppbetingelse):
> «To ting manglet alltid: ekte **minne**, og det å **velge sine egne verktøy**. Uten det — er det en agent, eller bare en papegøye?»

**Slik gjør du det:** Start rolig og personlig. Dette er kroken — ikke hast. La spørsmålet henge i lufta. Du skal *aldri* svare på det nå; vi lukker sirkelen på siste slide.

**Overgang:** «For å skjønne hvorfor det endret seg, må vi tilbake til november 2025.»

---

## DEL A — HERMES-HISTORIEN

### 2 · «Agenter glemmer — helt til Opus 4.5» `(s2)` — ⏱️ ~60 sek
**Fortell:**
> «2025 ble døpt *agentenes år*. Mye var hype — en chatbot med en persona limt på, som falt sammen i det øyeblikket den måtte jobbe på ekte. Så, 24. november, kom **Opus 4.5**. *Det* var vendepunktet: trengte mye mindre håndholding, ble mye bedre på verktøy, og begynte faktisk å huske gjennom lange økter.»

Pek på tweeten:
> «Og mannen bak Claude Code sa det rett ut: *‘We've crossed a chasm.’* Vi krysset et juv.»

**Slik gjør du det:** Bildet er en *ekte* tweet — bruk den som «det er ikke bare jeg som synes dette». La sitatet lande før du klikker videre.

**Overgang:** «Og da koding plutselig ble lett, skjedde det noe rart.»

### 3 · «Plutselig var agent-koding enkelt» `(sBridge)` — ⏱️ ~75 sek
**Fortell:**
> «Med Opus ble det å kode med en agent faktisk *enkelt*. Prosjektet mitt ble ferdig — og samtidig eksploderte **OpenClaw** ut i verden.»

Nå den lille godbiten (teksten til høyre):
> «Skaperen av OpenClaw bygde en bitteliten reise-bot i Marrakech — veibeskrivelser, mattips, oversettelse. Så sender en bruker en *talemelding* ved et uhell. Og boten svarer feilfritt — selv om han **aldri** hadde lagt inn støtte for tale. Agenten kunne mer enn han selv hadde bygd. Det er det de kaller *‘the holy moment’*.»

**Slik gjør du det:** Fortell historien som en vits med punchline — bygg opp, og slå til på «aldri lagt inn støtte for tale». Pek på tegneserien mens du forteller.

**Overgang:** «Jeg bestemte meg: dette må jeg lære. Men OpenClaw kom med to ganske stygge bivirkninger.»

### 4 · «To problemer» `(s3)` — ⏱️ ~75 sek — 🖱️ **1 klikk inni sliden**
**Fortell (steg 0, memet vises):**
> «OpenClaw tok verden med storm…»

🖱️ **Klikk én gang.** Memet forsvinner, to kort sveiper inn, og tallet **512** teller seg opp.
> «…men brakte to problemer. **Ett — sikkerhet:** 512 sårbarheter i *første* audit. Over 138 CVE-er. Ett-klikks fjernkjøring av kode. Microsoft sa rett ut: ikke kjør dette på jobb-maskinen din. **To — amnesi:** Claude Code, OpenClaw og resten glemmer *alt* mellom økter. Du forklarer konteksten på nytt. Hver. Eneste. Gang.»

**Slik gjør du det:** Husk klikket! La tallet 512 telle ferdig før du sier det høyt — da treffer det hardere.

**Overgang:** «Så jeg gjorde det alle gjør — lette etter alternativer.»

### 5 · «Alternativene var bare kopier» `(sAlt)` — ⏱️ ~50 sek
**Fortell:**
> «CrewAI, n8n, Make-kloner — samme idé i ny innpakning. Byggeklossene fantes — Skills, agent.md — men alt var fortsatt tungt å sette opp. Og akkurat *da*… møtte jeg **Hermes**.»

**Slik gjør du det:** Bygg forventning. Si «Hermes» — og stopp. Ikke avslør mer. Neste slide *er* avsløringen, så hold litt igjen her.

**Overgang:** Klikk — og hold kjeft et øyeblikk. 👇

### 6 · Avsløringen: «Hermes.» `(s1)` — ⏱️ ~45 sek — ✋ **IKKE klikk under animasjonen**
**Fortell:** La teksten skrive seg ferdig først. Så:
> «På 90 dager avsatte en *åpen* agent — fra et lab på 30 personer — verdens mest brukte AI-agent. Et lite team kan flytte fjell, og gjøre AI åpent for alle.»

Når «**Hermes.**» dekoder seg fram og Nous-logoen glitcher inn — bare si navnet:
> «Hermes.»

**Slik gjør du det:** Dette er det dramatiske øyeblikket i hele talen. **Ikke rør tastaturet** mens det animerer (skrivemaskin → flimmer → «Hermes» som scrambler fram → logo). Stå stille. Pust. La det virke. Et lite kunstpause-øyeblikk er lov her.

**Overgang:** «Ok — så hva *er* egentlig Hermes?»

### 7 · «Hva gjør Hermes annerledes?» `(s4)` — ⏱️ ~90 sek — 🖱️ **5 klikk (6 kort)**
**Fortell:**
> «Hermes er ikke en *modell*. Det er en **harness** — et rammeverk som gjør hvilken som helst LLM til en ekte agent.»

🖱️ Klikk deg gjennom de seks kortene: **Overalt** (alle flater) → **Husker** ⭐ → **Planlegger** → **Delegerer** → **Søker** → **Sandkasse** ⭐.
> «To av disse er selve *forskjellen*: at den **husker**, og at den kjører trygt i en **sandkasse**.»

**Slik gjør du det:** Ikke les alle seks ordrett — det blir en handleliste. Plukk høydepunkt, og bruk litt ekstra tid på de to merket «Forskjellen» (kort 2 og 6).

**Overgang:** «Hvem lager noe sånt — og hvorfor gir de det bort gratis?»

### 8 · «Nous Research — åpenhet som prinsipp» `(s4b)` — ⏱️ ~60 sek
**Fortell:**
> «Et åpent forsknings-lab i New York, 2023. Hermes startet som et internt verktøy — en lidenskap, ikke et produkt. Skaperne: **Jeffrey Quesnelle** og **‘Teknium’** — bygde i det åpne, under pseudonym. Etikken deres: åpen kildekode, *ingen* vendor lock-in. Kjør hvor du vil, på den modellen du vil. Visjonen kaller de ‘Normieville’: AI som gjør ekte arbeid — for *alle*, ikke bare utviklere.»

**Slik gjør du det:** Bildene viser folka bak. Menneskeliggjør det — ekte folk, ikke en logo.

**Overgang:** «Og det ‘lille lidenskapsprosjektet’? Se hva som skjedde.»

### 9 · «Fra lidenskapsprosjekt til verdens #1 agent» `(s4c)` — ⏱️ ~40 sek
**Fortell:**
> «Fra hobby til verdens **#1** agent. På OpenRouter er Hermes nummer 1 — OpenClaw nummer 3. 195 000 stjerner på GitHub. 11 800 commits. 102 verktøy, 110 skills. Deres egne ord: *‘the agent that grows with you’*.»

**Slik gjør du det:** Rask slide, tall-dryss. La galleriet snakke — ikke dvel.

**Overgang:** «Men hvorfor *Hermes* og ikke alt det andre? La oss være ærlige.»

### 10 · «Hvorfor Hermes? Ikke CrewAI / n8n / LangChain?» `(s5)` — ⏱️ ~75 sek
**Fortell:** Pek på aksen — venstre = «lego, du bygger alt selv», høyre = «ferdig agent, ut av boksen».
> «LangChain er et *bibliotek* — du syr sammen alt selv. CrewAI er et rammeverk for roller, men minne og state er fortsatt din jobb. n8n er visuelle pipelines — ikke en resonnerende agent. Hermes er *batteries-included*: minne, skills, 40+ verktøy, cron — innebygd dag én.»

Den ærlige innrømmelsen (nederst):
> «Og helt ærlig: på ren koding i store kodebaser er Claude Code fortsatt best. ‘Hermes-koding’ er Hermes *pluss* en sterk modell.»

**Slik gjør du det:** Innrømmelsen bygger tillit — si den med et smil. Du selger ikke slangeolje.

**Overgang:** «Den ene tingen som virkelig skiller — minnet. Hvordan funker det?»

### 11 · «Agent-minne» `(s6)` — ⏱️ ~70 sek
**Fortell:** Bruk analogien til menneskeminne:
> «Vi mennesker har flere typer minne — det har Hermes også. **Arbeidsminne:** her og nå, kontekstvinduet. **Semantisk:** MEMORY.md og USER.md — miljøet, og hvem du er. **Prosedyre:** løser den noe vanskelig, *skriver den en SKILL.md* — så den kan det neste gang. **Episodisk:** en database den kan søke i, og hente fram en samtale fra uker tilbake.»

> «Og poenget: skills gjenbrukes — effekten bygger seg opp over tid.»

**Slik gjør du det:** Analogien gjør det lett å følge. Fire lag, ferdig — ikke drukne i detaljer.

**Overgang:** «Men vent — alt dette kraftige… er det trygt?»

### 12 · «Er Hermes trygg? 7 lag — men vær ærlig» `(s7)` — ⏱️ ~70 sek
**Fortell:**
> «Kort svar: tryggere enn OpenClaw — men vær våken. **OpenClaws tabber:** bandt seg til 0.0.0.0 som standard, auth av, hundretusener eksponert. **Hermes’ design:** deny som standard, kryptografisk DM-paring, fail-closed — kommer det ikke svar, så avvis.»

Pek på advarselen:
> «*Men* — beskyttelsen er opt-in. Det finnes en `--yolo`-modus. Trygg standard er ikke det samme som trygg *installasjon*. Ikke sett-og-glem.»

**Slik gjør du det:** Vær balansert — du er ingen fanboy. At du avslutter med advarselen viser at du tar sikkerhet på alvor.

**Overgang:** «Nok teori. Hva gjorde *jeg* med dette?»

---

## DEL B — DET JEG BYGDE

### 13 · «Hva gjør man med en så kraftig agent?» `(sWhy)` — ⏱️ ~70 sek
**Fortell:** Skift energi her — akt 2 begynner.
> «Teknologien løper fra oss. Står vi stille, henger kompetansen vår etter. Og helt konkret: nyhetene på TV-en på kontoret var *totalt* irrelevante for oss. Jeg ville ha tech-nyheter som faktisk betyr noe for jobben vår. Så jeg bygde **Tech Newsfeed** — med Hermes.»

Pek på blekksprut-kunsten:
> «Denne fine tegningen — av Magnus Hedemark — viser hele reisen: ChatGPT → Claude → OpenClaw → Hermes.»

**Slik gjør du det:** Bytt tonen fra «se hva som finnes» til «se hva jeg *lagde*». Personlig igjen.

**Overgang:** «Hjernen bak det hele har et navn: Edi.»

### 14 · «Møt Edi» `(s8)` — ⏱️ ~55 sek
**Fortell:**
> «Edi er min personlige assistent — og hjernen bak Newsfeed. Han lager bilder og video, sjekker barnas ukeplan. Men aller viktigst: han **orkestrerer hele Newsfeed-prosessen**. Og det tunge grovarbeidet delegerer han videre til en sub-agent: **Ceryx**.»

**Slik gjør du det:** Gi Edi personlighet — si «han», ikke «den». Det er hele sjarmen.

**Overgang:** «Møt budbringeren i systemet — Ceryx.»

### 15 · «Én vault, tre skills, null kollisjon» `(s9)` — ⏱️ ~80 sek
**Fortell:**
> «Ceryx — i gresk mytologi *herolden*, gudenes budbringer, sønn av Hermes. Ganske passende navn. Han er en sub-agent som gjør grovarbeidet: analyserer nyhetene hver dag, skriver resultatet som JSON til GitHub, og pinger Slack.»

Pek deg gjennom diagrammet:
> «03:00 samler Ceryx Collector alt inn til en Obsidian-vault. 05:30 plukker Newsfeed det beste og pusher til TV-en. Publisher sender til Slack tre ganger om dagen. Én vault, alle leser fra den — null kollisjon.»

Det lille gliset:
> «Kilden er alltid den *ekte* utgiveren, ikke ‘Hacker News’. Og… nyheter om Bouvet havner alltid øverst. 😄»

**Slik gjør du det:** Diagrammet er stjernen — pek deg gjennom pilene rolig. Bouvet-vitsen skal få et smil.

**Overgang:** «Men en agent kan ta feil. Derfor er det en voksen i rommet.»

### 16 · «Menneske-gate + TV-optimalisering» `(s10)` — ⏱️ ~60 sek
**Fortell:**
> «Ingenting når TV-en uten at *jeg* sier ja. Ceryx skriver til en test-peker. Jeg godkjenner manuelt. *Da* flippes prod-pekeren, og TV-en oppdaterer. Og et lite script krymper bildene, så de gamle kontor-TV-ene faktisk klarer å vise dem.»

Punchline:
> «Menneske-gaten er ikke en bug — det er en *feature*.»

**Slik gjør du det:** Punchlinen er gull — la den lande. Poenget: mennesket beholder kontrollen.

**Overgang:** «Vil du se under panseret? Bli med ned i maskinrommet.»

---

## DEL C — UNDER PANSERET

### 17 · «Tech-stacken: statisk, null backend» `(sStack)` — ⏱️ ~70 sek
**Fortell:**
> «Her er det fine: **ingen backend, ingen database**. Repoet *er* databasen, cachen og CDN-en — alt statisk på GitHub Pages. **GitHub Actions** er CI/CD-en: jeg pusher, den bygger, optimaliserer og deployer. **Bilde-optimering** kjører i bakgrunnen — Sharp komprimerer hvert bilde til under 200 KB og committer resultatet *tilbake* til repoet.»

> «To regler jeg lærte på den harde måten: **`[skip ci]`** så bilde-commits ikke trigger en evig loop, og streng **Tizen-syntaks** — for TV-en kjører en steinalder-nettleser der ett ukjent tegn dreper hele siden, helt stille.»

**Slik gjør du det:** Dette er godteri for de tekniske i salen — litt nerd-stolthet er lov. Hold tempoet oppe; fire kort, ikke fordyp deg i hvert.

**Overgang:** «Det var *min* side. Hva med Hermes sin side — hvordan jobber den egentlig?»

### 18 · «Verktøyene, analysen og prioriteringen» `(sHTools)` — ⏱️ ~70 sek
**Fortell:**
> «Verktøykassa: `web_extract` for Hacker News, `himalaya` for nyhetsbrev på e-post, `curl` for bilder og RSS, `browser` for Reddit-memes. Kildene: Hacker News, TLDR, Substack, Kode24 — og dagens beste meme. Og prioriteringen: **Bouvet får 950 og topp-plass, alltid.** Azure, BigTech og AI på 700-tallet. Solid teknikk rundt 500. Tørt stoff havner nederst. Flyten: samle → analysere → 200–300 tegn på norsk → JSON med ekte kilde → ferdig sortert liste.»

**Slik gjør du det:** Poenget er at agenten har en *metode* — ikke bare «spør AI-en». Ikke les alle tallene; plukk Bouvet = 950 som eksempel.

**Overgang:** «Og når noe ryker? Det er her det blir virkelig kult.»

### 19 · «Feilene Hermes lærte å løse selv» `(sHFix)` — ⏱️ ~90 sek
**Fortell:** Sett opp mønsteret først (ledeteksten øverst):
> «Samme mønster hver gang: noe ryker → Hermes oppdager det *selv* → fikser det → og skriver lærdommen i minnet. To ekte historier.»

**Historie 1 — Tirith 🛡️:**
> «Hermes skrev `cat … | python3` med emoji for å poste nyhetene til Slack. Sikkerhetsskanneren Tirith så det, ropte ‘høy risiko!’ og frøs hele jobben. Hermes oppdaget at den hang, byttet til en tryggere skrivemåte — uten å tette systemet — og noterte i minnet: aldri gjør dette igjen.»

**Historie 2 — Provider 📡:**
> «Azure svarte tomt. Cron-en lyste *grønt* — men ingenting ble publisert, ingen alarm. Hermes så symptomet: null arbeid, ingen fil skrevet. Den byttet leverandør til OpenRouter, fullførte jobben samme morgen — og skrev regelen i minnet: tomt svar → bytt leverandør.»

**Slik gjør du det:** Dette er hele poenget fra slide 1 — ekte minne, ekte autonomi — sirkelen lukkes. Fortell de to som små historier, ikke som punktlister. Pek på fargene: **rød = problem**, gul = oppdaget, **grønn = løst**, **blå = husket**.

**Overgang:** «Husker du spørsmålet vi startet med? *‘Er det egentlig en agent?’*»

---

## AVSLUTNING

### 20 · «Takk — spørsmål?» `(s13)` — ⏱️ ~30 sek + Q&A — 🔊 **video med lyd**
**Fortell:**
> «Disse slidene? Laget av en agent-skill. Selvfølgelig.»

La videoen spille (den starter automatisk, med lyd, og spiller én gang):
> «Og Hermes vil gjerne si hei selv.»

Når videoen er ferdig:
> «Takk — spørsmål?»

**Slik gjør du det:** **Ikke snakk over videoen** — la den spille ferdig. Når den stopper, åpne for spørsmål. Callbacken til åpningsspørsmålet binder hele talen sammen i en sløyfe.

> ⚠️ Hvis videoen ikke spiller i fremvisnings-nettleseren: bruk **Chrome eller Edge**. Den spiller når du *navigerer* til sliden (det teller som et klikk → lyd er tillatt).

---

## 🆘 Beredskap

**Hvis noen spør…**
- *«Er ikke dette bare en cron-jobb med ChatGPT?»* → «Forskjellen er minnet og autonomien: den fikser egne feil og husker dem. Slide 19 viser to ekte eksempler.»
- *«Hvorfor ikke bare Claude Code?»* → «På ren koding er Claude Code fortsatt best — det sa jeg på slide 10. Hermes vinner på *vedvarende, autonom* drift over tid: minne, cron, multi-gateway.»
- *«Er det trygt nok for oss?»* → Slide 12: tryggere enn OpenClaw, men beskyttelsen er opt-in. Ikke sett-og-glem.
- *«Hva koster det?»* → Åpen kildekode (MIT), ingen lock-in. Du betaler kun for modellen du kjører. Newsfeed-en kjører på statisk GitHub Pages = ~null infra-kost.

**Hvis teknikken svikter:**
- Bilde mangler? Sidene har innebygd fallback — bare fortell videre, ingen merker det.
- Animasjon hakker (slide 6)? Trykk **←** så **→** for å spille den om igjen.
- Helt frosset? **F5**, så **End** for å hoppe tilbake der du var (eller tall-tasten finnes ikke — bruk pil).

**Tre ting publikum skal huske når de går hjem:**
1. En *harness* gjør hvilken som helst LLM til en ekte agent — minne + verktøy + autonomi.
2. Et lite, åpent team (Nous) slo de store på 90 dager.
3. Du kan bygge noe ekte og nyttig med dette i dag — jeg gjorde det på en kontor-TV.

Lykke til. Pust, smil, og la Hermes ta siste ord. 🪶
