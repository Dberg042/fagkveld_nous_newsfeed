# Speaker Notes 2 - Hermes og Tech Newsfeed

Språk: norsk. Tone: enkel, varm, litt nerdete, litt morsom. Tenk: "jeg forteller en historie til kollegaer", ikke "jeg leser dokumentasjon".

Hovedhistorien:
Jeg startet med et enkelt spørsmål: er dette egentlig en AI-agent? Så fant jeg Hermes. Og med Hermes bygde jeg et newsfeed-system som faktisk jobber for oss.

---

## Slide 1 - sIntro - Var det egentlig en AI agent?

**Hva du sier**

Start rolig og personlig. Ikke gå rett på teknologien. Si at du har fulgt agent-bolgen lenge, og at du lenge var litt skeptisk.

"Jeg har prøvd mange AI-agent-verktøy siden 2024. Og hver gang tenkte jeg: ja ja, dette er kult, men er det egentlig en agent? Eller er det bare en chatbot med caps lock og litt selvtillit?"

Pek på agent-anatomi-bildet. Forklar veldig enkelt: En ekte agent må ha mål, kunne velge neste steg selv, bruke verktøy, huske noe, og vite når den er ferdig.

**Hvordan du leverer**

Varmt og litt ertende. Dette er ikke en teknisk eksamen. Dette er "bli med meg inn i jakten".

**Overgang**

"Så spørsmålet mitt var: når slutter dette å være demo, og når begynner det å bli ekte arbeid?"

---

## Slide 2 - s2 - Agenter glemmer, helt til Opus 4.5

**Hva du sier**

Fortell at 2025 ble kalt agentenes år, men at mye fortsatt var hype. Mange agenter kunne gjøre en oppgave, men de trengte masse styring.

"Det føltes litt som å ha en veldig smart praktikant med hukommelse som en gullfisk. Veldig flink i øyeblikket, men mandag morgen måtte du forklare hele livet ditt på nytt."

Bruk Boris Cherny-tweeten som bevis på at noe faktisk endret seg med Opus 4.5. Poenget er ikke "ny modell, hurra", men at modellen ble bedre på verktøybruk og langtidskontekst.

**Hvordan du leverer**

Bygg forventning. Dette er første vendepunkt.

**Overgang**

"Og akkurat da agent-koding begynte å bli enkelt, kom OpenClaw inn fra siden med full fart."

---

## Slide 3 - sBridge - Plutselig var agent-koding enkelt

**Hva du sier**

Fortell "Holy Moment"-historien som en liten scene. Peter Steinberger lager en reisebot i Marrakech. Den skal gi retninger, mattips og oversettelse. Så sender en bruker en talemelding ved en feil.

"Og boten svarer perfekt. Problemet? Han hadde aldri bygget talestøtte. Agenten kunne plutselig mer enn det skaperen trodde han hadde laget."

Pek på bildet. La det være litt magisk, men ikke overdriv. Poenget er: noen ganger oppdager vi at systemet har nye egenskaper når delene kobles riktig.

**Hvordan du leverer**

Fortell som en anekdote. Senk tempoet litt på punchlinen.

**Overgang**

"Men når noe blir populært veldig fort, kommer det ofte to ting samtidig: begeistring og problemer."

---

## Slide 4 - s3 - OpenClaw tok verden med storm

**Hva du sier**

Første del: la memet gjøre jobben. Si at OpenClaw ble et symbol på hvor fort dette feltet beveger seg.

"Alle ville prøve. Alle ville bygge. Og alle tenkte: dette er fremtiden. Så kom auditene. Og fremtiden hadde litt for mange åpne dører."

Når du klikker videre og kortene kommer inn, forklar de to problemene:

Først sikkerhet: OpenClaw hadde alvorlige svakheter. Ett-klikk RCE er ikke akkurat "koselig på jobb-laptopen".

Så amnesi: De fleste agentverktøy glemmer alt mellom økter. Du må forklare kontekst, krav og rare lokale detaljer igjen og igjen.

**Hvordan du leverer**

Bruk kontrast: først moro og hype, så "men..." med et smil.

**Overgang**

"Så jeg begynte å lete etter noe som ikke bare var kult, men som faktisk kunne leve over tid."

---

## Slide 5 - sAlt - Alternativene var bare kopier

**Hva du sier**

Her handler det om frustrasjonen. Du prøvde CrewAI, n8n, Make-lignende ting og mange varianter av samme ide.

"Det var mange fine bokser og piler. Og jeg elsker bokser og piler. Men etter hvert føltes det som å bygge IKEA-møbel uten manual, med tre ekstra skruer og en liten følelse av skyld."

Forklar at byggeklosser som Skills og agent.md var spennende, men fortsatt tunge å sette opp. Bildet viser "møtet med Hermes": her skifter historien fra leting til funn.

**Hvordan du leverer**

Personlig og lett. Ikke kritiser verktøyene for hardt. Si at de har sin plass, men ikke løste ditt problem.

**Overgang**

"Og da møtte jeg Hermes."

---

## Slide 6 - s1 - Hermes

**Hva du sier**

Dette er avsløringen. La animasjonen spille. Ikke snakk for mye mens teksten bygges.

Når "Hermes" kommer opp, si:

"Hermes er ikke bare enda en modell. Det er et agent-system rundt modellen. En harness. Den tar en LLM og gir den verktøy, minne, skills, planlegging og kanaler å jobbe gjennom."

Forklar setningen om et lite team: Nous Research er ikke en gigant som OpenAI eller Anthropic. Det er et mindre lab som bygger åpent, og likevel laget de noe som ble ekstremt mye brukt.

**Hvordan du leverer**

Gi dette slidet litt drama. Pause etter "Hermes."

**Overgang**

"Så hva er det egentlig Hermes gjør annerledes?"

---

## Slide 7 - s4 - Hva gjør Hermes annerledes?

**Hva du sier**

Forklar harness-bildet enkelt:

"Tenk på modellen som motoren. Hermes er bilen rundt: ratt, gir, sikkerhetsbelte, bagasjerom, GPS og en sjåfør som faktisk husker hvor vi parkerte."

Gå gjennom punktene i karusellen:

Overalt: samme agent kan møte deg i Telegram, Slack, Discord, e-post og CLI.

Husker: den bygger opp prosjektkunnskap og skills over tid.

Planlegger: den kan kjøre oppgaver uovervåket, ikke bare svare i chat.

Delegerer: den kan bruke subagenter med egne samtaler og terminaler.

Søker: web, nettleser, bilder og flere modeller.

Sandkasse: den kan kjøre isolert, ikke bare rett på maskinen din.

**Hvordan du leverer**

Ikke forklar alt teknisk. Bruk 10-15 sekunder per punkt. Trykk ekstra på "Husker" og "Sandkasse", for de er viktige i resten av historien.

**Overgang**

"Men det er også viktig hvem som bygger dette, og hvorfor."

---

## Slide 8 - s4b - Nous Research

**Hva du sier**

Presenter Nous Research som et åpent forskningslab. Hermes startet ikke som et glanset enterprise-produkt. Det startet som et internt verktøy og en lidenskap.

"Det jeg liker her er ikke bare teknologien. Det er filosofien: åpen kildekode, MIT-lisens, ingen vendor lock-in. Du kan kjøre det hvor du vil, på hvilken modell du vil."

Pek på bildene av Jeffrey Quesnelle og Teknium. Forklar at de bygger i det åpne, og at ideen ikke bare er "for utviklere", men for folk som vil få AI til å gjøre ekte arbeid.

**Hvordan du leverer**

Litt mer seriost her. Dette er verdidelen: åpenhet, kontroll og tilgjengelighet.

**Overgang**

"Og så skjedde noe interessant: dette lille lidenskapsprosjektet ble plutselig stort."

---

## Slide 9 - s4c - Fra lidenskapsprosjekt til verdens #1 agent

**Hva du sier**

Bruk skjermbildene som "bevisvegg". Ikke les alle tallene tungt. Poenget er at Hermes ikke bare er en rar ting du fant i et hjørne av internett.

"Her ser vi signalene: OpenRouter-ranking, GitHub-stjerner, offisiell nettside, TUI med masse verktøy og skills. Dette har fart."

Si gjerne:

"Og ja, GitHub-stjerner er ikke vitenskap. Men 195k stjerner er i hvert fall et tegn på at noen har trykket ganske hardt på stjerneknappen."

**Hvordan du leverer**

Lett og overbevisende. Dette slidet skal gi troverdighet, ikke detaljforklaring.

**Overgang**

"Men hvorfor valgte jeg Hermes, og ikke de andre kjente verktøyene?"

---

## Slide 10 - s5 - Hvorfor Hermes?

**Hva du sier**

Forklar spekteret fra "bibliotek" til "ferdig agent".

"LangChain er som å få en eske med Lego. Veldig kraftig, men du bygger selv. CrewAI gir deg roller og orkestrering. n8n gir deg workflow-noder. Hermes gir deg en ferdig agent med minne, skills, verktøy og cron fra dag en."

Vær ærlig om Claude Code:

"Når jeg skal kode i en stor kodebase, er Claude Code fortsatt fantastisk. Men Hermes er sterk når oppgaven ikke bare er kode. Når den skal huske, planlegge, publisere og komme tilbake i morgen."

**Hvordan du leverer**

Rettferdig og pragmatisk. Ikke "Hermes er best til alt", men "Hermes passer denne typen arbeid".

**Overgang**

"Og den største forskjellen for meg var minne."

---

## Slide 11 - s6 - Agent-minne

**Hva du sier**

Gjør minne veldig konkret.

"Vanlig chat-minne er ofte: jeg husker litt av samtalen. Hermes-minne er mer lagdelt. Det er arbeidsminne akkurat nå, semantisk minne om miljø og bruker, prosedyreminne i skills, og episodisk minne fra gamle samtaler."

Forklar compound-effekten:

"Første gang agenten løser et vanskelig problem, er det arbeid. Andre gang kan den bruke sin egen SKILL.md. Tredje gang begynner det å ligne erfaring."

Bruk diagrammet til å vise at verdien øker over tid fordi agenten ikke starter fra null.

**Hvordan du leverer**

Dette er en kjerneidé. Ta deg tid. Bruk gjerne et eget eksempel: "som når du slipper å forklare repo-strukturen hver morgen".

**Overgang**

"Men når en agent husker og handler selv, må vi også snakke om sikkerhet."

---

## Slide 12 - s7 - Er Hermes trygg?

**Hva du sier**

Start ærlig:

"Autonome agenter er litt som interns med terminaltilgang. Fantastisk når det går bra, litt spennende når det går fort."

Sammenlign OpenClaw-feilene med Hermes-designen. OpenClaw hadde åpne standarder: 0.0.0.0, auth av, manglende origin-sjekk. Hermes har bedre design: deny som standard, fail-closed, blokkering av farlige kommandoer.

Men les advarselen tydelig: beskyttelsene kan skrus av. `--yolo` finnes.

"Trygg standard er ikke det samme som trygg installasjon. Det er fortsatt vårt ansvar å bruke verktøyet riktig."

**Hvordan du leverer**

Sober, men ikke skremmende. Publikum skal stole på at du har tenkt på risiko.

**Overgang**

"Så, med dette verktøyet i hånden: hva bygger vi som faktisk hjelper oss?"

---

## Slide 13 - sWhy - Hva gjør man med en kraftig agent?

**Hva du sier**

Nå går historien fra Hermes til ditt konkrete prosjekt: Tech Newsfeed.

"Teknologien beveger seg så fort at det nesten er en deltidsjobb å henge med. Og nyhetene på TV-en på kontoret traff ikke alltid jobbhverdagen vår. Så jeg tenkte: hva om vi lager en feed som faktisk bryr seg om det vi bryr oss om?"

Pek på Magnus Hedemark-bildet. Det viser kjeden: ChatGPT, Claude, OpenClaw, Hermes. Bruk det som en morsom "evolusjonsplakat".

"Det startet med nysgjerrighet. Så ble det et faktisk system."

**Hvordan du leverer**

Dette er broen inn i Del B. Gjør det personlig og praktisk.

**Overgang**

"For å få dette til, trengte jeg en personlig assistent. Møt Edi."

---

## Slide 14 - s8 - Møt Edi

**Hva du sier**

Presenter Edi som din personlige assistent og hjernen bak prosessen.

"Edi hjelper meg med vanlige ting: bilder, video, ukeplaner, litt hverdagskaos. Men i denne historien er Edi sjefen for Newsfeed-maskinen."

Pek på Edi-morgenmeldingen. Forklar at dette er et eksempel på hvordan agenten ikke bare svarer på kommandoer, men kommer tilbake med nyttig informasjon.

Si at Edi delegerer grov-arbeidet til Ceryx.

**Hvordan du leverer**

Personlig og vennlig. Edi skal føles som en karakter i historien.

**Overgang**

"Og hver god sjef trenger en god herold. Det er Ceryx."

---

## Slide 15 - s9 - En vault, tre skills, null kollisjon

**Hva du sier**

Forklar Ceryx kort: I gresk mytologi er Ceryx en herold, en budbringer. Her er Ceryx subagenten som går ut og henter nyheter.

Gå gjennom pipeline-diagrammet:

Collector samler nyheter inn i Obsidian Vault.

Newsfeed tar de beste sakene og skriver JSON til GitHub, så TV-en kan vise dem.

Ceryx Publisher sender relevante saker til Slack på faste tidspunkt.

Poenget med "null kollisjon" er at status og planfiler holder prosessene fra å trakke på hverandre.

Sleng inn Bouvet-regelen:

"Og ja, Bouvet-nyheter får VIP-pass og havner øverst. Litt patriotisme må vi ha."

**Hvordan du leverer**

Dette er systemforklaringen. Hold tempoet rolig og bruk diagrammet som kart.

**Overgang**

"Men jeg ville ikke at agenten bare skulle publisere rett til produksjon. Der kommer menneske-gaten."

---

## Slide 16 - s10 - Menneske-gate + TV-optimalisering

**Hva du sier**

Forklar at agenten skriver til test først. Du godkjenner manuelt. Deretter blir det produksjon.

"Dette er ikke fordi vi ikke stoler på agenten. Det er fordi vi har lært av historien: en liten menneskelig stopp mellom agent og offentlig skjerm er ganske billig forsikring."

Pek på test-siden og gammel TV-karusell. Forklar at gamle TV-er kan være vanskelige: gammel Chromium, begrenset ytelse, bilder som må optimaliseres.

"AI-delen er spennende, men noen ganger er den ekte bossfighten en gammel TV-browser."

**Hvordan du leverer**

Praktisk og litt morsomt. Dette slidet viser modenhet: ikke bare agent, men produksjonsflyt.

**Overgang**

"Så hva ligger under panseret?"

---

## Slide 17 - sStack - Tech-stacken

**Hva du sier**

Forklar hvor enkel stacken egentlig er:

"Ingen backend. Ingen database. Repoet er databasen, cachen og CDN-en. Det er litt frekt, men det virker."

Gå gjennom fire kort:

GitHub Actions bygger og deployer.

Sharp optimaliserer bilder, og resultatet committes tilbake.

`[skip ci]` hindrer infinite loop når bildekomprimering lager commits.

Tizen/TV-browseren er gammel, så JavaScript må være konservativt.

"Optional chaining er fint. Helt til en gammel TV ser det og bare legger seg ned uten å si fra."

**Hvordan du leverer**

Teknisk, men med korte forklaringer. Publikum skal sitte igjen med: enkelt, robust, litt smart.

**Overgang**

"Og så trenger agenten verktøy for å hente og vurdere nyhetene."

---

## Slide 18 - sHTools - Verktøyene, analysen og prioriteringen

**Hva du sier**

Presenter dette som agentens arbeidsbenk.

"Hermes og Ceryx bruker ikke magi. De bruker ganske vanlige verktøy: web_extract, himalaya, curl, browser. Forskjellen er at agenten vet når den skal bruke hva."

Forklar kildene: Hacker News, TLDR, Substack, Kode24 og dagens meme.

Forklar priority-scoring enkelt:

"Bouvet er 950 og rett til toppen. Azure, BigTech og AI ligger høyt. Solid teknikk er midten. Marginale saker kommer bare med hvis dagen er litt tom."

Avslutt med kvalitet: ekte utgiver, norsk sammendrag, ingen avkuttede "..."-tekster.

**Hvordan du leverer**

Som en kokk som viser ingrediensene. Verktøyene er ingredienser, priority-scoring er oppskriften.

**Overgang**

"Og så kommer den delen som gjørde meg mest fornøyd: systemet lærte av feil."

---

## Slide 19 - sHFix - Feilene Hermes lærte å løse selv

**Hva du sier**

Start med monsteret:

"Det som imponerte meg var ikke at alt fungerte første gang. Det gjørde det ikke. Det imponerende var at feilene ble til hukommelse."

Hendelse å, Tirith:

Forklar at sikkerhetsskanneren stoppet cron fordi scriptet brukte `cat ... | python3` og emoji. Agenten måtte endre monsteret: heredoc og unicode escapes. Deretter skrev den regelen til minnet.

"Det er litt som når du brenner deg på vaffeljernet og faktisk husker det neste gang. Bare mer DevOps."

Hendelse B, provider:

Forklar silent failure: cron ble grønn, men ingenting skjedde. Agenten oppdaget 0 tool-turns, byttet provider og kjørte på nytt.

Poenget: ikke bare observasjon, men oppdage, fikse, huske.

**Hvordan du leverer**

Dette er payoffen. Bruk tydelig rytme: problem, oppdaget, løst, husket.

**Overgang**

"Så alt dette - slidene, systemet, notene - ble faktisk laget med agent-hjelp."

---

## Slide 20 - s13 - Takk

**Hva du sier**

La videoen spille litt. Så avslutt enkelt:

"Disse slidene ble laget av en agent-skill. Det er litt meta, men også hele poenget. Vi snakker ikke bare om agenter. Vi bruker dem til å bygge, lære og forbedre arbeidsflyten vår."

Avslutt med:

"Takk for meg. Spørsmål? Og hvis noen vil se hvordan dette faktisk er skrudd sammen etterpå, så er jeg veldig klar for å nerde litt."

**Hvordan du leverer**

Smil, senk skuldrene, inviter til dialog. Ikke avslutt som en salgspitch. Avslutt som en kollega som har vist frem noe som faktisk funker.

---

## Kort øveversjon

Hvis du bare vil huske historien:

1. Jeg jaktet på en ekte agent.
2. Opus 4.5 og OpenClaw viste at agent-koding ble ekte.
3. OpenClaw viste også problemene: sikkerhet og amnesi.
4. Hermes løste mye av dette med harness, minne, skills og sandkasse.
5. Jeg brukte Hermes til å bygge Tech Newsfeed.
6. Edi orkestrerer, Ceryx henter og publiserer.
7. GitHub Pages, Actions og gammel TV gjør resten.
8. Det viktigste: systemet lærer av feil.

## Leveringstips

Snakk som om du forteller en reise, ikke som om du forsvarer en arkitektur.

Hold det enkelt:
"Hvorfor bryr vi oss?" for du forklarer "hvordan virker det?"

Bruk bildene aktivt:
Pek på tweeten, meme-bildene, Hermes-bevisene, Edi-meldingen, pipeline-diagrammet og TV-skjermene. La hvert bilde gjøre litt av jobben.

Bruk humor når den allerede ligger i materialet:
gullfisk-minne, gammel TV-browser, Bouvet VIP-pass, vaffeljern-DevOps. Ikke press inn vitser i sikkerhetsdelen.

Husk hovedpoenget:
Hermes er interessant fordi agenten ikke bare svarer. Den husker, handler, feiler, lærer og kommer tilbake i morgen.

