# Beslutninger

Nyeste øverst. Én beslutning pr. afsnit.

## 2026-11-30: Preely-testen "Programside metadata brugerbehov" udbygget efter surveyscriptet
- **Kontekst:** En kladde fra 12. nov. lå allerede i Preely (tre sider, A1 kun på side 1, A3 som "vælg alle"). Brugeren valgte at udbygge den, så den matcher [survey-script.md](../research/survey-script.md), og at beholde 20 sekunders visning.
- **Beslutning:** B1-B3 før første side. Pr. side A1-A5 (A1 og A2 valgfri, A3-A5 obligatoriske). C1-C2 til sidst (valgfri). A3 har scriptets 11 svarmuligheder inkl. "Ingen af disse" og "Ved ikke". B4 er ikke med. A5 er med (fem trin med tekst).
- **Begrundelse:** Scriptet er designet til at besvare RQ0b, RQ2 og RQ4, og kladden manglede baggrund, kontrolvariabel, sikkerhed og afsluttende spørgsmål.
- **Konsekvens:** Preely kan ikke begrænse A3 til højst to valg eller gøre "Ingen af disse"/"Ved ikke" gensidigt udelukkende. Det styres kun af ordlyden, så svar med flere end to valg skal håndteres i analysen. Rækkefølgen af de tre sider er fast (Jomfruernes Ø, Spillet, Det næste træk), ikke randomiseret. Testen er ikke delt og har ingen svar.
- **Åbent før udsendelse:** De beskårne billeder (`context/screenshots/survey-*-mobil-udsnit.png`) er ikke uploadet til Preelys prototype. Se åbne punkter i survey-script.md (fiktionsside, platform, seertilstand, samtykketekst, rekruttering).
- **Kilde:** Brugerens valg i denne samtale, 2026-11-30.

## 2026-11-20: Kort variant af seriesurvey oprettet
- **Kontekst:** Brugeren ønskede at skære ned på dækningen af hele brugerrejsen og spørge til ét konkret besøg, hvor en serie var relevant.
- **Beslutning:** Opret en separat Preely-variant med seks hovedspørgsmål om serietitel, anledning til at åbne TV 2 Play, om seriesiden blev åbnet, hvad seeren gjorde dér, eventuelle mangler og mulighed for et kort interview. Der er ingen screener. Efter brugerens valg vises et obligatorisk felt med telefonnummer og ringetid kun efter Ja; Nej afslutter med en tak.
- **Begrundelse:** Brugerens ønske om en kortere, konkret variant.
- **Konsekvens:** Variationen dokumenteres i [serie-surveykladden](../research/programside-serier-survey.md) og [undersøgelsesdesignet](../research/03-undersoegelsesdesign.md). Preview af både Ja- og Nej-vejen er gennemgået, men testen er ikke udsendt; deltagerlink og paneldeling er deaktiveret, og der var ingen svar ved seneste kontrol. Demografiske standarddata er slået fra. Builderen viser en låsebesked, selv om indholdet blev gemt og preview kunne åbnes.
- **Åbent før udsendelse:** Afklar formål, samtykke, adgang og opbevaring/sletning af kontaktoplysninger, før deling.
- **Kilde:** Brugerens bestilling og valg om kun at vise kontaktfeltet efter Ja i denne samtale, 2026-11-20.

## 2026-11-19: Dokumentationen følger Preely-versionen pr. 13.30
- **Kontekst:** Preely-surveyet blev ændret i Preely efter de foregående beslutninger i dag. Det er kortere: 06B, 07B, 08B, 09B, 12A, 12B, 13B og 14 findes ikke længere, 13A er et åbent spørgsmål, og tekster i 04-11 er omformuleret (fx 07 og 10). Der er ikke medvirkende i 09 og ikke "Flere enheder" i 05.
- **Beslutning:** Preely er gældende kilde. [Serie-surveykladden](../research/programside-serier-survey.md) og Lucid-tabellen er synkroniseret til den.
- **Begrundelse:** Dokumentationen skal vise det, der faktisk ligger i Preely.
- **Konsekvens:** Surveyet har ingen routing for "Nej / usikker" i 06 og ingen spørgsmål om samlet resultat. Det skal afklares, før det kan udsendes. De tidligere beslutninger i dag om 08B, 09B og "gjorde det sværere" gælder ikke længere for det udsendte survey.
- **Kilde:** Brugerens bekræftelse i denne samtale, 2026-11-19 ("ja"), efter gennemgang af Preely.

## 2026-11-19: Spørgsmål 03, 09 og 10 erstattet med brugerens formuleringer
- **Kontekst:** Efter at 01B og 02 var fjernet, ville brugeren have bedre, mere konkrete spørgsmål om situation, brug og hjælp.
- **Beslutning:** 03 er nu "Hvad beskriver bedst situationen, da du åbnede TV 2 Play?" med seks svar. 09 er nu flervalg: "Hvilke dele af siden brugte du eller lagde du mærke til?" med elleve svar. 10 er tilbage til "I hvilken grad hjalp siden dig med det, du ville?" uden svaret "Siden gjorde det sværere for mig".
- **Begrundelse:** Brugerens valg. 09 som flervalg er hurtigere at besvare og kræver mindre erindring end fritekst.
- **Konsekvens:** Hindring kan ikke længere læses direkte af 10 og må udledes af 13A/13B og 14. 09 viser, hvilke dele af siden seeren brugte, men ikke hvad de blev brugt til. Se analysenoterne i [serie-surveykladden](../research/programside-serier-survey.md). Lucid-tabellen er opdateret.
- **Kilde:** Brugerens bestilling i denne samtale, 2026-11-19.

## 2026-11-19: Kortere erindringsvindue, ingen erindringsspørgsmål og målspørgsmål fjernet
- **Kontekst:** Surveyet accepterede besøg op til syv dage tilbage. Detaljer som om en programside blev åbnet glemmes hurtigt, og seere kan rekonstruere svar frem for at huske dem.
- **Beslutning:** Screeningen accepterer kun "I dag" og "I går". Svarene "2-7 dage" og "mere end 7 dage" er erstattet af "For 2 dage siden eller mere" (afslutter). Et foreslået erindringsspørgsmål (01B) blev fravalgt, fordi screeningen allerede begrænser til højst 2 dage, og "husker ikke" håndteres i de relevante spørgsmål. Det åbne målspørgsmål 02 ("Hvad ville du gerne ved det besøg?") er fjernet, fordi det overlapper med 03.
- **Begrundelse:** Bedre erindringskvalitet uden ekstra spørgsmål.
- **Konsekvens:** Rekrutteringsbredden bliver mindre, og målet fanges nu kun som hjulpen kategori (03) plus anledning (04) og behov (08/08B). [Serie-surveykladden](../research/programside-serier-survey.md) og Lucid-tabellen er opdateret. Om et længere vindue kan accepteres, afgøres i pilotrunden. Tidligere beslutning 2026-11-16 om "seneste syv dage" er hermed ændret.
- **Kilde:** Brugerens bestilling i denne samtale, 2026-11-19.

## 2026-11-19: Preely-kladden justeres efter det fælles researchspørgsmål
- **Kontekst:** Vurderingen af spørgerammen pegede på, at "slet ikke" i spørgsmålet om sidens hjælp ikke kan skelne mellem ingen hjælp og hindring, og at vejen uden programside manglede spørgsmål om behov og valg.
- **Beslutning:** I Preely er spørgsmål 10 omformuleret til "Hvordan hjalp eller hindrede siden dig i det, du ville?" med svaret "Siden gjorde det sværere for mig". Vejen uden programside har fået 08B (behov) og 09B (hvorfor ikke en programside).
- **Begrundelse:** Hindring skal være synlig i svarene, og rejser med og uden programside skal kunne sammenlignes.
- **Konsekvens:** [Serie-surveykladden](../research/programside-serier-survey.md) er opdateret. Surveyet er stadig ikke udsendt og skal pilotteres, bl.a. for forskellen på mål og anledning.
- **Kilde:** Brugerens bestilling i denne samtale, 2026-11-19.

## 2026-11-18: Fælles overordnet researchspørgsmål for programsider
- **Kontekst:** Det tidligere surveyoplæg tog udgangspunkt i et screenshot og en situation, hvor seeren vurderer, om vedkommende vil afspille indholdet med det samme. Det dækkede ikke programsidens forskellige brugssituationer og seernes forskellige mål.
- **Beslutning:** Projektets overordnede researchspørgsmål er: "I hvilke situationer bruger seerne programsiden, hvad forsøger de at opnå, og hvordan hjælper eller hindrer siden dem i at nå deres mål?" HS1 og HS2 er undersøgelsesspor under dette fælles spørgsmål.
- **Begrundelse:** Forstå først seernes situationer, mål og programsidens rolle, før der fokuseres på bestemte informationselementer på siden.
- **Konsekvens:** [02](../research/02-researchspoergsmaal.md) bruger spørgsmålet som fælles ramme. Surveyet i [03](../research/03-undersoegelsesdesign.md) og [serie-surveykladden](../research/programside-serier-survey.md) er afgrænsede bidrag, ikke dækkende for alle programsidens brugssituationer. Det tidligere billedbaserede oplæg bevares som historisk udkast.
- **Kilde:** Brugerens beslutning i denne samtale, 2026-11-18.

## 2026-11-16: Preely-survey starter med serier og konkrete brugerrejser
- **Kontekst:** Brugeren vil undersøge, hvilke behov programsiden adresserer i brugerrejserne, før der fokuseres på enkelte informationselementer.
- **Beslutning:** Første Preely-survey afgrænses til serier og tager udgangspunkt i det seneste serierelaterede besøg inden for syv dage. Både rejser med og uden programsiden indgår. Rammeværket er version 1 til senere afprøvning på andre indholdstyper.
- **Begrundelse:** Starte i ét indholdsområde uden at foregive at dække alle programsidens anvendelser.
- **Konsekvens:** Den nye [surveykladde](../research/programside-serier-survey.md) dokumenterer den faktisk oprettede forgrening. Det tidligere billedbaserede script bevares som tidligere udkast. Ændringer af det samlede PCS-scope eller PM/UX-godkendelse er ikke dokumenteret. Surveyet er ikke udsendt.
- **Kilde:** Brugerens afklaringer og godkendelser i samtalen "Preely survey om serier", dokumenteret 2026-11-16. Samme dag godkendte brugeren offentliggørelse i PCS uden interne links og id'er. Originalkilderne er ikke offentligt tilgængelige.

## 2026-11-12: Tre spørgsmål danner grundlag for survey
- **Kontekst:** Undersøgelse af, hvilke informationselementer der hjælper brugerne med at afkode relevans.
- **Beslutning:** Surveyet skal arbejde videre med orientering (hvad brugerne lægger mærke til), videnshuller (hvad de mangler) og kontekst (om behovet varierer mellem fx fiktion og underholdning).
- **Begrundelse:** Ikke oplyst.
- **Konsekvens:** Spørgsmålene bruges som grundlag for surveyudformningen i [03](../research/03-undersoegelsesdesign.md). Det øvrige undersøgelsesdesign er ikke ændret.
- **Kilde:** Brugerens valg i chat 2026-11-12.
- **Status:** Supersederet som projektets overordnede framing af beslutningen 2026-11-18. Spørgsmålene bevares som historisk udgangspunkt for det tidligere billedbaserede oplæg.

## 2026-11-09: RQ12-14 fjernes
- **Kontekst:** RQ12 (kundeservicedata om adgang), RQ13 (indgang og afspilning efter besøg, tidlige stop) og RQ14 ("Andre så også", allerede besvaret).
- **Beslutning:** Spørgsmålene er fjernet fra [02](../research/02-researchspoergsmaal.md), opgaverne og sporingstabellen i Lucid.
- **Begrundelse:** [udfyld]
- **Konsekvens:** Opgaven "Find ejere til RQ12 og RQ13" er droppet. Tidlige stop som proxy for forventningsafstemning (K18) hænger nu kun på RQ11.
- **Kilde:** Aftalt i chat 2026-11-09.

## 2026-11-09: PM og UX er enige i definitionen af "afkode og forstå"
- **Kontekst:** Definitionen i [begreber.md](begreber.md) var et udkast (RQ0a).
- **Beslutning:** PM og UX er enige i definitionen: afkode → forstå → beslutte, hvor målet er at reducere brugerens usikkerhed om programmet.
- **Begrundelse:** Giver et fælles grundlag for tagging, interviewguide og syntese.
- **Konsekvens:** begreber.md er ikke længere et udkast for grundidé og akser 1-4. Brugssituation (afsnit 5) og fasen "efter afspilning" er stadig åbne.
- **Kilde:** PM og UX 2026-11-09.

## 2026-11-09: Nedslagsområder til brugertest
- **Kontekst:** Sessionerne skal dække de mest typiske serieformater inden for det nye scope.
- **Beslutning:** Vi tester fire typer programsider: en fiktionsserie som "Den som dræber", en VODcast (Mogensen & Christiansen), et underholdningsprogram (Simon siger) og en programside med trailer.
- **Begrundelse:** Formaterne har forskellige afkodningsbehov (medvirkende, afsnit, tone), og trailer-POC'en (K19) giver et sammenligningsgrundlag.
- **Konsekvens:** Testmateriale og opgaver i [03](../research/03-undersoegelsesdesign.md) bygges op om de fire nedslag. Konkrete titler for VODcast og trailer skal vælges.
- **Kilde:** Workshop med PM 2026-11-09 (K20).

## 2026-11-09: "Afkode og forstå" betyder at reducere usikkerhed om programmet
- **Kontekst:** OKR'en bruger ordene uden definition (RQ0a).
- **Beslutning:** At afkode og forstå handler om at reducere brugerens usikkerhed om programmet.
- **Begrundelse:** PM's formulering på workshoppen. Den passer med begrebsmodellens fokus på korrekthed og sikkerhed.
- **Konsekvens:** Sikkerhed (lav/middel/høj) bliver et centralt mål i sessionerne, ikke kun korrekthed. Se [begreber.md](begreber.md).
- **Kilde:** Workshop med PM 2026-11-09 (K20).

## 2026-11-09: Rammeværk ud fra programcyklussen: før, under og efter afspilning
- **Kontekst:** Brugerne har forskellige spørgsmål afhængigt af, hvor de er i forløbet med et program.
- **Beslutning:** Researchen struktureres efter tre faser: før afspilning, under afspilning og efter afspilning. Hver fase har sine egne brugerspørgsmål.
- **Begrundelse:** Aftalt med PM som fælles forståelsesramme.
- **Konsekvens:** Faserne bliver en akse i [begreber.md](begreber.md) og bruges til at strukturere interviewguiden. "Under" omfatter Se videre på både programside og forside.
- **Kilde:** Workshop med PM 2026-11-09 (K20).

## 2026-11-09: Indholdsscope er serier med låst contentID, ikke live-events
- **Kontekst:** Programsiden findes i tre varianter: serie, enkeltstående program og live-event.
- **Beslutning:** Vi fokuserer på programmer med låst contentID (serier og programmer), ikke live-events. Inden for det fokuserer vi på serier, fordi de er et mere dominerende indholdsformat end enkeltstående indhold.
- **Begrundelse:** Aftalt med PM. Serier fylder mest i brugen.
- **Konsekvens:** RQ8 (live) er nedprioriteret og bliver et videnshul. Film og enkeltstående indhold testes ikke i første runde.
- **Kilde:** Workshop med PM 2026-11-09 (K20).

## 2026-11-07: Alle aktiviteter kobles til et researchspørgsmål
- **Kontekst:** Der er kort tid, og forløbet har mange mulige aktiviteter.
- **Beslutning:** Hver aktivitet i [opgaver.md](../opgaver.md) og på roadmappen i Lucid peger på mindst ét RQ i [02](../research/02-researchspoergsmaal.md).
- **Begrundelse:** Så bidrager al tid direkte til KR 1, og det er tydeligt, hvad der bliver ubesvaret, hvis en aktivitet droppes.
- **Konsekvens:** Aktiviteter uden et RQ droppes, eller også tilføjes der et RQ. Ubesvarede RQ'er bliver videnshuller ved overdragelsen.
- **Kilde:** Aftalt i chat 2026-11-07.

## 2026-11-07: Rekruttering venter på as-is-billedet
- **Kontekst:** Rekruttering tager tid, men målgruppe og kriterier afhænger af, hvad vi allerede ved om brugerbehovet.
- **Beslutning:** Rekrutteringen starter først, når eksisterende indsigter (01) og researchspørgsmål (02) er på plads.
- **Begrundelse:** Så bliver screeneren skarpere, og vi tester det, vi faktisk ikke ved.
- **Konsekvens:** Sessionerne rykker sandsynligvis fra slutningen af uge 46 til uge 47. Der bliver mindre tid til analyse før overdragelsen 27. nov.
- **Kilde:** Aftalt i chat 2026-11-07.

## 2026-11-07: Platform-scope er desktop-web og iOS-app
- **Kontekst:** Programsiden findes på web, iOS, Android og TV, og layout og handlinger er forskellige (fx "Påmind mig" kun på iOS).
- **Beslutning:** Første runde dækker desktop-web og iOS-app. TV-appen kommer i backloggen.
- **Begrundelse:** Begge platforme er allerede kortlagt med screenshots af alle tre varianter, og der er kort tid til research.
- **Konsekvens:** Resultaterne kan ikke uden videre overføres til TV. TV står som videnshul ved overdragelsen, hvis det ikke nås.
- **Kilde:** Aftalt i chat 2026-11-07. Screenshots i `context/screenshots/`.

<!--
## ÅÅÅÅ-MM-DD: [Beslutning]
- **Kontekst:**
- **Beslutning:**
- **Begrundelse:**
- **Konsekvens:**
- **Kilde:**
-->
