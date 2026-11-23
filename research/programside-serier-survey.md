# Serier: behov og brugerrejser

Status: researchkladde, ikke researchfund. Dokumenteret 2026-11-16, justeret 2026-11-20.

Hører til: [undersøgelsesdesign](03-undersoegelsesdesign.md) og [beslutninger](../context/beslutninger.md).

## Kort variant: konkret serieoplevelse (2026-11-20)

En særskilt, kort Preely-variant afgrænser undersøgelsen til ét konkret besøg, hvor en serie var relevant. Den har ingen screener og spørger ikke til hele brugerrejsen.

### Spørgsmål

1. **Hvilken konkret serie handlede dit seneste besøg om?** — åbent, frivilligt.
2. **Hvad fik dig til at åbne TV 2 Play?** — åbent, frivilligt.
3. **Åbnede du siden for serien?** — ét svar: Ja, Nej eller Husker ikke.
4. **Hvad kan du huske, at du gjorde derinde?** — åbent, frivilligt.
5. **Var der noget, du manglede eller havde svært ved?** — åbent, frivilligt.
6. **Må vi kontakte dig til et kort interview om oplevelsen?** — Ja/Nej som forgreningsspørgsmål.

Ved Ja fortsætter deltageren til et obligatorisk åbent felt: **Skriv dit telefonnummer og et tidspunkt, hvor jeg må ringe.** Ved Nej afsluttes surveyet med en tak. Kontaktfeltet vises altså kun efter Ja.

### Velkomst og afslutning

Velkomsten beder deltageren tænke på ét konkret besøg i TV 2 Play, hvor en serie var relevant, også hvis seriesiden ikke blev åbnet. Den angiver 2–3 minutter og siger, at spørgsmål kan springes over, når de ikke passer.

Afslutningen takker for oplevelsen og siger, at deltagere, der har sagt ja til interview og skrevet telefonnummer og tidspunkt, bliver kontaktet.

### Status og før udsendelse

- Preely-testen hedder **Serier: konkret oplevelse (kort)**. Demografiske standarddata er slået fra.
- Preview-flowet er gennemgået for både Ja- og Nej-vejen: Ja viser kontaktfeltet, Nej afslutter med en tak. Det er ikke en respondentpilot.
- Preely viser en låsebesked i builderen, selv om indholdet blev gemt og kunne åbnes i preview. Det er ikke afklaret, om yderligere redigering er mulig.
- Deltagerlink og paneldeling er deaktiveret; der var ingen svar ved seneste kontrol 2026-11-20. Surveyet er ikke udsendt.
- Før deling skal formål, samtykke, adgang og opbevaring/sletning af telefonnumre afklares. Den nuværende tekst beskriver interviewkontakten, men ikke håndteringen af kontaktoplysninger.

Denne korte variant er ikke det samme instrument som den længere surveyversion nedenfor.

## Preely og kildegrundlag

- Kilder: brugerens afklaringer og godkendelser i samtalen "Preely survey om serier", dokumenteret 2026-11-16, samt den oprettede og gennemgåede Preely-kladde. Originalkilderne er ikke offentligt tilgængelige.
- Denne offentlige version er godkendt til PCS uden Preely-link, workspace-navn eller interne projekt-, test-, spørgsmåls- og sessions-id'er.
- Ved afslutning af opsætningen var både deltagerlink og paneldeling deaktiveret. Intet var sendt ud, og Preely viste 0 deltagere. Tekniske gennemløb foregik i preview, ikke som researchbesvarelser.
- Denne fil dokumenterer opsætningen, men synkroniseres ikke automatisk med Preely.
- 2026-11-19: Dokumentet er synkroniseret med Preely-versionen pr. 2026-11-19 kl. 13.30. Den er kortere end den tidligere kladde: B-vejen (06B, 07B, 08B, 09B, 12A/12B, 13B og 14) findes ikke længere, og tidsvinduet er "I dag" og "I går". Preely er den gældende kilde; mellemversioner fra samme dag er ikke dokumenteret her, men fremgår af [beslutningslog](../context/beslutninger.md). Deling er stadig slået fra, og der er ingen deltagere.
- Ved senere ændringer i Preely skal denne fil og Lucid-tabellen "Programside-serie-survey" opdateres eksplicit.
- Platformreference: [Preelys vejledning om branching](https://preely.com/academy/branching/).

## Formål og afgrænsning

Undersøge, hvilke behov brugerne har i deres rejser omkring serier, og hvordan programsiden hjælper eller hindrer dem i at komme videre.

Surveyet bidrager til projektets overordnede researchspørgsmål i [02](02-researchspoergsmaal.md), men afgrænser sig til ét konkret serierelateret besøg.

Serier er første anvendelsesområde for et rammeværk, der senere kan afprøves på andre indholdstyper. Undersøgelsen skal ikke kortlægge programsidens samlede anvendelse.

Dette er et andet undersøgelsesdesign end det tidligere [billedbaserede surveyscript](survey-script.md). Det tidligere script bevares. Denne kladde dokumenterer brugerens valgte retning for Preely-surveyet, ikke en ny PM/UX-godkendelse af det samlede PCS-scope.

- Arbejdsafgrænsningen omfatter fiktionsserier, dokumentarserier og realityserier.
- Film, sport, live og nyheder er udenfor.
- Enheden for analysen er ét konkret serierelateret besøg i dag eller i går.
- Rejser både med og uden programsiden skal kunne indgå, men i den nuværende Preely-version er forgreningen ved "Nej / usikker" ikke sat op (se routing nedenfor).
- Der vises ikke et screenshot i denne version. Det tidligere billede af *Spillet* var materiale til et andet, billedbaseret undersøgelsesdesign.
- Tidligere fiktive interviewfund er illustrative hypoteser, ikke evidens. De er ikke gemt som fund her.

## Rammeværk, version 1

| Dimension | Det skal undersøgelsen belyse |
|---|---|
| Anledning og kontekst | Hvad satte besøget i gang, og hvilken enhed blev brugt? |
| Mål | Hvad ville brugeren opnå før mødet med programsiden? |
| Behov | Hvad skulle brugeren vide, afklare eller kunne gøre? |
| Forløb | Hvad skete før, på og efter siden? Indgik siden overhovedet? |
| Sidens bidrag | Hvad hjalp siden med, og hvad blev ikke løst eller løst andre steder? |
| Resultat og konsekvens | Lykkedes brugeren, og hvad gjorde vedkommende ved eventuelle mangler? |

Det genbrugelige er strukturen. Behovskategorier fra serier er ikke på forhånd valideret for andre indholdstyper.

## Faktisk Preely-opsætning

- Sprog: dansk.
- Almindelige spørgsmål: `Open-ended question` eller `Multiple choice`. Spørgsmål 09 tillader flere svar; de øvrige flervalg tillader ét svar.
- Screening: separate godkendelsesregler pr. svar.
- Forgrening: ét `Branching`-spørgsmål (06) med to svarknapper.
- Demografiske standardspørgsmål: deaktiveret.
- Ingen respondentbilleder eller klikopgaver.
- Rækkefølgen er målt som afstand fra besøget: situation og anledning, enhed, om programsiden blev åbnet, og derefter spørgsmål om siden.

### Rækkefølge og routing

Numrene er interne labels i Preely, ikke et krav om synlige spørgsmålsnumre for deltagerne. Numrene er ikke omnummereret, efter spørgsmål er fjernet (der er fx ingen 02, 12A, 12B).

| Label | Type | Næste trin |
|---|---|---|
| 01 Screening - seneste besøg | Screening, ét svar | "I dag" og "I går" → 03. Øvrige → screeningafslutning |
| 03 Primært formål (Preely-label; spørgsmålet handler nu om situationen ved start) | Ét svar | 04 |
| 04 Anledning | Åbent | 05 |
| 05 Enhed | Ét svar | 06 |
| 06 Programside besøgt | Branching | Ja → fortsæt til 07. Nej / usikker → **ingen routing sat** |
| 07 Titel og vej ind | Åbent | 08 |
| 08 Behov på siden | Åbent | 09 |
| 09 Brug af siden | Flere svar | 10 |
| 10 Sidens hjælp | Ét svar | 11 |
| 11 Næste handling | Ét svar | 13A |
| 13A Mangler - med side | Åbent | Tak og afslutning |

**Åben fejl i Preely:** Knappen "Nej / usikker" i 06 har ikke fået en handling (Button 2 står på "Choose"). Deltagere, der ikke åbnede en programside, har derfor ingen defineret vej. Det skal afklares, før surveyet kan udsendes: enten en vej uden programside, eller at de afsluttes.

## Tekst i surveyet

### Velkomst

Titel: **Fortæl om sidste gang du brugte TV 2 Play til en serie**

> Vi vil gerne forstå, hvad du har brug for, når du finder, undersøger eller ser serier på TV 2 Play.
>
> Tænk på den seneste konkrete gang, du brugte TV 2 Play til en serie. Det er også relevant, hvis du ikke endte med at se noget.
>
> Fiktion, dokumentar og reality tæller alle med. Svar ud fra den konkrete gang og ikke ud fra, hvad du plejer at gøre.
>
> Du får spørgsmål om, hvad du ville, hvad du gjorde undervejs, og hvordan det gik. Det tager ca. 3–5 minutter at svare.
>
> Tak for hjælpen.
>
> Mvh Steffen fra TV 2

### 01 Screening - seneste besøg

**Hvornår brugte du senest TV 2 Play i forbindelse med en serie?**

- I dag
- I går
- For 2 dage siden eller mere
- Det har jeg ikke gjort
- Det husker jeg ikke

De to første svar har politikken `Approved`. De sidste tre har `End flow`. Tidsvinduet er bevidst kort, fordi erindring om detaljer, fx om en programside blev åbnet, falder hurtigt (se [beslutning 2026-11-19](../context/beslutninger.md)).

Screeningafslutning:

> Tak for din interesse. Denne undersøgelse handler om oplevelser fra i dag eller i går, så du behøver ikke besvare flere spørgsmål.

### 03 Situation ved besøgets start

**Hvad beskriver bedst situationen, da du åbnede TV 2 Play?**

- Jeg vidste præcis, **hvilken serie jeg ville se**
- Jeg havde **én bestemt serie i tankerne, men havde ikke besluttet mig for at se den**
- Jeg overvejede **flere forskellige serier**
- Jeg havde **ikke nogen bestemt serie i tankerne**
- Noget andet
- Husker ikke

### 04 Anledning

**Hvad fik dig til at åbne TV 2 Play ved netop det besøg?**

Beskriv kort, hvad der satte besøget i gang.

### 05 Enhed

**Hvilken enhed brugte du ved besøget?**

- TV
- Mobil
- Tablet
- Computer
- Anden enhed
- Husker ikke

### 06 Programside besøgt

**Åbnede du under besøget en side for en bestemt serie?**

Det vil sige siden, hvor du fx kan finde information om serien, sæsoner og afsnit og starte afspilning. Vi mener ikke forsiden eller selve videoafspilleren.

- Ja → fortsæt til 07
- Nej / usikker → ingen routing sat (se åben fejl ovenfor)

### 07 Titel og vej ind

**Hvordan kom du ind på den sidste serieside, du åbnede?**

### 08 Behov på siden

**Hvad ville du finde ud af eller gøre på siden?**

Hvis du ikke havde et bestemt formål med at åbne siden, kan du også skrive det.

### 09 Brug af siden

**Hvilke dele af siden brugte du eller lagde du mærke til?**

Vælg gerne flere (Preely: `Multiple choice` med flere svar tilladt).

- Beskrivelsen af serien
- Billeder
- Trailer eller videoklip
- Afspilningsknappen
- Sæsoner
- Afsnit
- Information om nye eller kommende afsnit
- Mulighed for at gemme/min liste
- Andet
- Husker ikke

### 10 Sidens hjælp

**Hvor meget hjalp siden dig med det, du ville?**

- Slet ikke
- I mindre grad
- I nogen grad
- I høj grad
- Fuldt ud
- Jeg havde ikke et bestemt mål på siden
- Ved ikke

### 11 Næste handling

**Hvad gjorde du umiddelbart efter siden?**

- Startede eller fortsatte afspilning
- Gik videre til andet indhold i TV 2 Play
- Søgte efter information uden for TV 2 Play
- Forlod TV 2 Play
- Noget andet
- Husker ikke

### 13A Mangler - med side

**Manglede du noget undervejs, som kunne have hjulpet dig videre?**

Beskriv gerne, hvad du manglede at vide eller kunne gøre. Hvis du ikke manglede noget, kan du springe spørgsmålet over.

### Tak og afslutning

> Tak for din tid og for at dele dine erfaringer med os. Det hjælper os med at gøre TV 2 Play bedre.
>
> Mvh. Steffen

## Analyse og begrænsninger

- Kod hvert besøg efter rammeværkets seks dimensioner. Brug konkrete svar som belæg; udfyld ikke manglende oplysninger med antagelser.
- Der er ikke længere et åbent målspørgsmål (02 er fjernet), og 03 spørger til situationen ved start (vidste seeren, hvilken serie hun ville se) frem for et formål. Målet fanges derfor indirekte af situation (03), anledning (04) og behov (08). Tolk ikke 03 som seerens egne ord om målet.
- Sammenhold 08, 09, 10 og 13A for programsidebesøg. 09 er hjulpet (flere valg) og viser, hvilke dele af siden seeren brugte eller bemærkede, ikke hvad seeren brugte dem til; brug 08 og 13A til det. En høj vurdering i 10 dokumenterer ikke alene, at siden er kritisk.
- Der er ingen spørgsmål om samlet resultat (hvor godt seeren nåede sit mål) og ingen vej for besøg uden programside. Det betyder, at surveyet i den nuværende form ikke kan besvare, om seeren nåede sit mål, eller hvordan behovet blev dækket uden siden. Se "Før udsendelse".
- Spørgsmål 10 har ikke en særskilt "gjorde det sværere"-mulighed. "Slet ikke" kan derfor betyde både ingen hjælp og hindring; hindring må aflæses af 13A.
- Spørgsmål 07 spørger ikke længere efter seriens titel, og 09 har ikke længere "Medvirkende". Serietype kan derfor ikke analyseres ud fra besvarelserne alene.
- Adskil "besøgte ikke" fra "usikker / husker ikke". Usikkerhed er ikke evidens for, at siden blev sprunget over.
- Et besøg uden afspilning kan være vellykket, eksempelvis ved et afklaret fravalg eller en afklaret udgivelsesdato.
- Materialet er selvrapportering. Det kan pege på bidrag og barrierer, men beviser ikke nødvendighed eller årsagssammenhænge.
- Kommende surveybesvarelser har evidensniveau **B** efter PCS' model. Denne kladde indeholder endnu ingen observationer eller fund. Fortolkninger og anbefalinger skal holdes adskilt fra besvarelserne.
- Resultater gælder de undersøgte serierelaterede besøg og rekrutteringen, ikke alle brugere eller alle indholdstyper. Repræsentativitet er ikke etableret.

## Før udsendelse

- Sæt routing op for "Nej / usikker" i 06 i Preely, eller beslut, at de afsluttes. Afgør også, om spørgsmål om samlet resultat og om behov uden programside skal tilbage (de blev fjernet i Preely 2026-11-19).
- Afstem med PM og UX, hvordan denne retning indgår i det samlede PCS-forløb. Surveyet spørger til besøg på alle enheder; det ændrer ikke i sig selv det tidligere platformsvalg for de observerede tests.
- Pilotér spørgeforståelse, læsbarhed, længde og de foreløbige svarkategorier med målgruppen, herunder om deltagerne forstår forskellen på formål (03) og anledning (04). Test også, hvor godt deltagerne husker besøget efter 1 og 5 dage. Teknisk preview erstatter ikke en respondentpilot.
- Rekruttér også uden for programsiden, så rejser uden siden kan indgå (kræver, at vejen for "Nej / usikker" er sat op).
- Fastlæg rekruttering og ønsket bredde mellem serietyper, enheder og besøgsformål.
- Åbn ikke deling eller udsend invitationer uden en særskilt beslutning.
- Ved senere ændringer i Preely skal denne fil og routingtabellen opdateres eksplicit.
