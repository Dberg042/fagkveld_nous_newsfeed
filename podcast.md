# Podcast-script - Hermes og Tech Newsfeed

## Podcast-manus

Jeg har lyst til å starte med et enkelt spørsmål: var det egentlig en AI-agent? Ikke en chatbot med litt ekstra selvtillit. Ikke en workflow med fine bokser og piler. Men en faktisk agent. En som har et mål, velger neste steg selv, bruker verktøy, husker hva den har lært, og vet når jobben er ferdig.

Jeg har vært nysgjerrig på AI-agenter siden 2024, og jeg har prøvd mye rart. Noe var kult. Noe var imponerende i fem minutter. Men veldig ofte satt jeg igjen med samme følelse: dette er egentlig bare en chatbot med caps lock og en fin hatt. Den kunne svare smart akkurat nå, men hvis jeg kom tilbake dagen etter, måtte jeg forklare hele livet mitt på nytt. Litt som å ha en ekstremt smart praktikant med hukommelse som en gullfisk. Flink i øyeblikket, men mandag morgen starter vi på nytt fra null.

Så kom vendepunktet. 2025 ble kalt agentenes år, men lenge var mye av det mest markedsføring. Agenter som trengte håndholding hele veien, og som falt sammen så fort oppgaven ble lang, rotete eller ekte. Men med Opus 4.5 skjedde det noe. Modellen ble bedre på verktøybruk, bedre på å holde kontekst, og bedre på å jobbe over tid uten at vi måtte stå ved siden av og peke på hver eneste knapp. Boris Cherny, skaperen av Claude Code, sa det ganske presist: "We've crossed a chasm." Vi hadde krysset et juv.

Og akkurat da agent-koding begynte å føles enkelt, traff OpenClaw verden. OpenClaw ble et slags symbol på hvor fort dette feltet beveger seg. Plutselig kunne folk bygge små agenter som gjorde ting som, for kort tid siden, hadde føltes som research-demoer. Det finnes en historie jeg liker veldig godt her. Peter Steinberger, skaperen av OpenClaw, bygde en liten reisebot i Marrakech. Den skulle gi veibeskrivelser, mattips og oversettelser. Helt nyttig, ganske konkret. Så sender en bruker en talemelding ved en feil. Og boten svarer perfekt. Problemet? Han hadde aldri bygget støtte for tale. Agenten kunne plutselig mer enn skaperen trodde han hadde laget. Det er et sånt lite "holy moment", der man stopper opp og tenker: vent litt, hva er det egentlig vi har satt sammen her?

Men når noe blir populært veldig fort, kommer begeistringen og problemene gjerne i samme pakke. OpenClaw tok verden med storm, men den tok også med seg to ganske store problemer. Det første var sikkerhet. Første audit fant 512 sårbarheter, over 138 CVE-er og ett-klikks fjernkjøring av kode. Det er ikke akkurat "koselig på jobb-laptopen". Det andre problemet var amnesi. Claude Code, OpenClaw og mange av de andre verktøyene var flinke der og da, men de glemte alt mellom økter. Hver gang du åpnet en ny økt, måtte du forklare repoet, kravene, raritetene, feilene og hvorfor akkurat denne gamle TV-browseren ikke liker moderne JavaScript. Igjen. Og igjen.

Så jeg begynte å lete etter noe som ikke bare var kult, men som faktisk kunne leve over tid. Jeg prøvde alternativer. CrewAI, n8n, Make-lignende løsninger, og mange varianter av samme idé. Mange av dem er nyttige. De har absolutt sin plass. Men for det jeg lette etter, føltes de ofte som byggeklosser uten nok hukommelse. Fine bokser, fine piler, masse potensial, men også litt som å bygge IKEA-møbel uten manual, med tre ekstra skruer og en liten følelse av skyld.

Og da møtte jeg Hermes.

Hermes er ikke bare enda en modell. Det er et agent-system rundt modellen. En harness. Hvis modellen er motoren, er Hermes bilen rundt: ratt, gir, sikkerhetsbelte, bagasjerom, GPS og en sjåfør som faktisk husker hvor vi parkerte. Hermes tar en hvilken som helst LLM og gir den verktøy, minne, skills, planlegging, kanaler og sandkasse. Det er forskjellen. Ikke bare "svar på dette spørsmålet", men "her er målet, her er verktøyene, her er minnene dine, jobb deg fremover".

Det jeg synes er ekstra interessant, er hvor dette kommer fra. Hermes er laget av Nous Research, et åpent forskningslab som startet i New York i 2023. Det begynte som et internt verktøy, mer lidenskap enn produkt. Skaperne, blant annet Jeffrey Quesnelle og Teknium, bygde i det åpne. Filosofien er tydelig: åpen kildekode, MIT-lisens, ingen vendor lock-in. Du kan kjøre det hvor du vil, på den modellen du vil. Det er ikke bare en teknisk detalj. Det er en verdi. AI som gjør ekte arbeid, ikke bare for utviklere, men for alle som trenger en agent som faktisk kan hjelpe.

Og så ble dette lille lidenskapsprosjektet stort. Hermes dukket opp på OpenRouter-rankinger, samlet enorme mengder GitHub-stjerner, fikk et TUI med masse verktøy og skills, og posisjonerte seg som "the agent that grows with you". GitHub-stjerner er ikke vitenskap, selvfølgelig, men når mange nok mennesker trykker på stjerneknappen, er det i hvert fall et signal om at noe treffer.

Så hvorfor Hermes, og ikke LangChain, CrewAI eller n8n? Jeg tenker på det som et spekter. LangChain er som en stor eske med Lego. Veldig kraftig, men du bygger mye selv. CrewAI er bra for rollebasert orkestrering, men state og persistens er fortsatt mye ditt ansvar. n8n er fantastisk til deterministiske workflows, men det er ikke en resonnerende agent som selv finner neste steg. Hermes er mer "batteries included". Minne, skills, verktøy, multi-gateway og cron er innebygd fra dag én. Og bare så det er sagt: i ren koding på store kodebaser er Claude Code fortsatt utrolig bra. Men Hermes blir spesielt interessant når oppgaven ikke bare er kode. Når den skal huske, planlegge, publisere, feile, fikse, og komme tilbake i morgen.

For meg er minnet den store forskjellen. Vanlig chat-minne er ofte bare litt kontekst fra samtalen. Hermes har flere lag. Arbeidsminne, altså det som skjer akkurat nå. Semantisk minne, som handler om miljøet, verktøyene og brukeren. Prosedyreminne, der agenten kan løse en vanskelig oppgave og skrive en SKILL.md, så den kan gjøre det bedre neste gang. Og episodisk minne, der gamle samtaler kan hentes frem igjen. Første gang agenten løser et vanskelig problem, er det arbeid. Andre gang kan den bruke sin egen erfaring. Tredje gang begynner det å ligne noe som faktisk lærer.

Men når en agent husker, handler og bruker verktøy selv, må vi også snakke om sikkerhet. Autonome agenter er litt som interns med terminaltilgang. Fantastisk når det går bra, litt spennende når det går fort. OpenClaw gjorde noen klassiske feil: bandt til 0.0.0.0 som standard, hadde auth av, manglet WebSocket-origin-sjekk. Hermes har et bedre sikkerhetsdesign: deny som standard, fail-closed, DM-paring med kryptografisk kode, og en hardline-blocklist som stopper farlige kommandoer. Men vi må være ærlige: beskyttelsene kan skrus av. `--yolo` finnes. Trygg standard er ikke det samme som trygg installasjon. Ikke sett-og-glem.

Så, med dette verktøyet i hånden: hva bygger man egentlig? For meg ble svaret Tech Newsfeed. Teknologien løper fra oss. Hvis vi ikke holder oss oppdatert, henger kompetansen vår etter. Og helt konkret: nyhetene på TV-en på kontoret var ikke alltid relevante for oss. Jeg ville ha tech-nyheter som faktisk betyr noe for jobben vår. Ikke bare generelle overskrifter, men saker om AI, utvikling, sikkerhet, Azure, BigTech, Kode24, Bouvet og det som faktisk dukker opp i arbeidshverdagen vår.

For å få dette til, trengte jeg en personlig assistent. Han heter Edi. Edi hjelper meg med vanlige ting også: bilder, video, ukeplaner og litt hverdagskaos. Men i denne historien er Edi hjernen bak Newsfeed-maskinen. Han orkestrerer prosessen og delegerer grovarbeidet til en subagent som heter Ceryx.

Ceryx er et passende navn. I gresk mytologi er Ceryx en herold, en budbringer, sønn av Hermes. I mitt system er Ceryx agenten som gjør grovarbeidet: henter nyheter, analyserer dem, skriver resultatet som JSON til GitHub og sender beskjed i Slack. Hele systemet bruker én Obsidian Vault som felles kilde. Collector samler nyhetene inn dit. Newsfeed velger de beste sakene og pusher JSON til GitHub Pages, så TV-en kan vise dem. Publisher sender relevante saker til Slack på faste tidspunkt. Én vault, flere skills, null kollisjon. Og ja, nyheter om Bouvet får VIP-pass og havner øverst. Litt patriotisme må vi ha.

Men jeg ville ikke at agenten skulle publisere rett til produksjon uten menneskelig stopp. Derfor har systemet en menneske-gate. Agenten skriver først til test. Jeg godkjenner manuelt. Først da oppdateres produksjonspekeren, og TV-en viser de nye sakene. Det er ikke fordi jeg ikke stoler på agenten. Det er fordi en liten menneskelig stopp mellom agent og offentlig skjerm er ganske billig forsikring. Menneske-gaten er ikke en bug. Det er en feature.

Under panseret er stacken nesten provoserende enkel. Ingen backend. Ingen database. Repoet er databasen, cachen og CDN-en. Alt ligger statisk på GitHub Pages. GitHub Actions bygger, optimaliserer og deployer. Sharp komprimerer bilder i bakgrunnen, og resultatet committes tilbake til repoet. Det er litt frekt, men det virker. Samtidig må systemet ta hensyn til gammel TV-teknologi. TV-en kjører en eldre Chromium, så moderne JavaScript-syntaks kan drepe hele siden stille. Optional chaining er fint helt til en gammel TV ser det og bare legger seg ned uten å si fra.

Ceryx og Hermes bruker egentlig ganske vanlige verktøy. `web_extract` for Hacker News. `himalaya` for nyhetsbrev i e-post. `curl` for bilder, RSS og redirect-kjeder. `browser` for Reddit-memes. Forskjellen er at agenten vet når den skal bruke hva. Den samler saker fra Hacker News, TLDR, Substack, Kode24 og andre kilder, sjekker ekte utgiver, skriver norske sammendrag på 200 til 300 tegn, gir sakene priority-score og lager en sortert manifest-fil. Bouvet-saker havner på 950 og rett til toppen. Azure, BigTech og AI havner høyt. Solid teknikk ligger midt i. Tørt stoff kommer bare med hvis dagen er litt tom.

Og så kommer delen jeg liker best: systemet lærte av feil. Ikke bare "vi fant en bug og fikset den", men agenten oppdaget problemet, fikset det og skrev lærdommen til minnet.

Det første eksemplet handler om Tirith, sikkerhetsskanneren som stoppet cron-jobben. Hermes hadde skrevet et script med `cat ... | python3` og emoji for å publisere nyheter til Slack. Tirith så pipe-til-interpreter pluss emoji og sa: høy risiko. Cron ble satt til `pending_approval`, og siden cron ikke kan sitte og vente på at et menneske trykker "godkjenn", stoppet alt. Løsningen ble å bytte til heredoc og unicode escapes. Enda viktigere: regelen ble skrevet til minnet. Aldri `cat ... | python3` i cron. Aldri rå emoji i cron-script. Det er litt som å brenne seg på vaffeljernet og faktisk huske det neste gang. Bare mer DevOps.

Det andre eksemplet handler om silent failure hos provider. Azure Foundry svarte tomt. Cron så grønn ut. Alt virket på papiret. Men ingen vault-fil ble skrevet, ingen nyheter ble publisert, og ingen varsling kom. Hermes oppdaget symptomet: null tool-turns og ingen fil. Den byttet leverandør til OpenRouter, kjørte jobben på nytt og fullførte samme morgen. Så ble fallback-regelen skrevet til minnet: tomt svar fra leverandør betyr bytt leverandør og prøv igjen.

Og da er vi tilbake til spørsmålet jeg startet med. Var det egentlig en AI-agent? For meg begynner svaret å bli ja når systemet ikke bare svarer. Når det har et mål. Når det bruker verktøy. Når det husker. Når det feiler, lærer og kommer tilbake i morgen med en bedre strategi. Det betyr ikke at vi skal slippe alt løs uten kontroll. Det betyr ikke at sikkerhet er løst. Men det betyr at vi kan bygge systemer som faktisk gjør arbeid over tid, og som blir bedre fordi de tar med seg erfaringene sine videre.

Det mest meta med hele historien er kanskje dette: presentasjonen, systemet og notene ble laget med agent-hjelp. Selvfølgelig. Men det er også poenget. Vi snakker ikke bare om agenter som en fremtidig idé. Vi kan bruke dem nå. Til å bygge, lære, automatisere, forbedre og dele kunnskap. Og hvis noen vil se hvordan det faktisk er skrudd sammen, er jeg veldig klar for å nerde litt.

## Detaljert context

Dette podcast-manuset er basert på presentasjonen i `index.html` og speaker-notatene i `speakernotes2.md`. Det er skrevet som et én-persons podcastmanus, med flytende fortelling i stedet for presentasjonsnotater, sceneinstruksjoner eller nummererte punkter i selve hovedteksten.

Hovedfortellingen er en reise fra skepsis til konkret system. Starten handler om spørsmålet "hva er egentlig en agent?", med vekt på mål, autonomi, verktøybruk, loop, minne og stoppbetingelse. Deretter kommer vendepunktet med Opus 4.5, som i materialet presenteres som modellen som gjorde agent-koding mer praktisk fordi den ble bedre på verktøybruk og langtidskontekst.

OpenClaw brukes som dramamotor. Først representerer OpenClaw "holy moment": agenten som plutselig kan mer enn skaperen eksplisitt bygget. Deretter representerer OpenClaw risikoene: sikkerhetsproblemer, sårbarheter og manglende minne mellom økter. Dette setter opp behovet for Hermes.

Hermes presenteres som en harness, ikke bare en modell. Det betyr at Hermes er laget rundt en LLM og gir modellen verktøy, minne, skills, planlegging, kanaler, subagenter og sandkasse. Den viktige forskjellen i fortellingen er at Hermes kan fungere over tid, ikke bare i én chatøkt.

Nous Research-contexten forklarer hvem som står bak Hermes. Det viktige her er åpenhet, MIT-lisens, ingen vendor lock-in og idéen om at AI-agenter ikke bare skal være for utviklere. Det gir presentasjonen en verdimessig side, ikke bare en teknisk.

Sammenligningen med LangChain, CrewAI og n8n viser hvorfor Hermes ble valgt. LangChain er biblioteket der du bygger mye selv. CrewAI gir multi-agent-orkestrering. n8n gir deterministiske workflows. Hermes fremstilles som "batteries included": minne, skills, verktøy, cron og multi-gateway fra start.

Minnemodellen er sentral. I manuset brukes fire lag: arbeidsminne, semantisk minne, prosedyreminne og episodisk minne. Prosedyreminne via SKILL.md er spesielt viktig fordi det gjør at agenten kan gjøre en vanskelig oppgave én gang og bruke lærdommen igjen senere.

Sikkerhetsdelen balanserer entusiasmen. Hermes beskrives som tryggere designet enn OpenClaw, med deny-by-default, fail-closed og blocklist, men manuset understreker at trygg standard ikke betyr trygg installasjon. `--yolo` og approvals off finnes, så menneskelig ansvar er fortsatt nødvendig.

Tech Newsfeed er den konkrete bruken. Målet er å lage en relevant tech-nyhetsfeed for kontoret, fordi generiske kontor-TV-nyheter ikke traff arbeidshverdagen. Edi er den personlige assistenten som orkestrerer prosessen. Ceryx er subagenten som gjør grovarbeidet.

Pipeline-contexten er slik: Ceryx Collector samler nyheter inn i Obsidian Vault. Newsfeed velger de beste sakene og skriver JSON til GitHub. GitHub Pages viser sakene på TV. Ceryx Publisher sender utvalgte saker til Slack. Statusfelt og planfiler hindrer at prosessene kolliderer.

Menneske-gaten er en bevisst kontrollmekanisme. Agenten skriver først til test via `date_test`. Mennesket godkjenner manuelt før `date` peker til produksjon. Dette gjør at agenten kan automatisere mye uten at den får publisere direkte til offentlig skjerm uten kontroll.

Tech-stacken er statisk: ingen backend og ingen database. Repoet fungerer som database, cache og CDN. GitHub Actions bygger og deployer. Sharp optimaliserer bilder, og gamle TV-er krever konservativ JavaScript fordi de kjører eldre Chromium.

Verktøyene i agentprosessen er vanlige, men orkestrert av agenten: `web_extract`, `himalaya`, `curl`, `browser`, GitHub, Slack og Obsidian Vault. Kildene inkluderer Hacker News, TLDR, Substack, Kode24 og Reddit-memes. Kilderegel: vis ekte utgiver, ikke bare aggregator som HN eller TLDR.

Prioriteringslogikken brukes som fortellende eksempel. Bouvet-saker får høyeste prioritet og havner øverst. Azure, BigTech og AI vurderes høyt. Solid teknikk ligger midt på. Mer marginalt stoff brukes bare hvis dagen ellers er tom.

De to feil-historiene er payoffen. Tirith-hendelsen viser at agenten lærte at `cat ... | python3` og rå emoji i cron kan trigge sikkerhetsskanner og sette cron i `pending_approval`. Provider-hendelsen viser at grønn cron ikke alltid betyr faktisk arbeid; null tool-turns og manglende vault-fil må tolkes som silent failure, og systemet bør bytte provider.

Den avsluttende tesen er at en ekte agent ikke bare svarer. Den har mål, bruker verktøy, husker, feiler, fikser, skriver lærdommen til minnet og kommer tilbake neste dag med bedre strategi. Det er kjernen i både Hermes-historien og Tech Newsfeed-eksemplet.
