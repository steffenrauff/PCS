# Surveyscript: hvilke oplysninger hjælper brugerne med at vurdere et program?

**Testens navn:** Programside metadata brugerbehov
**Status:** Udkast til afprøvning (2026-11-14). Ikke afstemt med PM og UX, og ikke afprøvet på deltagere. Felter markeret **[udfyld]** er åbne.
**Hører til:** [03-undersoegelsesdesign.md](03-undersoegelsesdesign.md) · [02-researchspoergsmaal.md](02-researchspoergsmaal.md) (RQ0b, RQ2, RQ4) · beslutning 2026-11-12 i [../context/beslutninger.md](../context/beslutninger.md)
**Længde:** Ca. 8-10 minutter.

## Det surveyet skal svare på
Overordnet: *Hvilke informationselementer har brugerne reelt brug for for at afkode relevans?*

| # | Delspørgsmål | Besvares af |
|---|---|---|
| 1 | **Orientering:** Hvilke informationer lægger brugerne mærke til, når de vurderer en serie? | Spørgsmål A1 |
| 2 | **Videnshuller:** Hvilke informationer mangler de for at afkode relevans? | A2, A3 |
| 3 | **Kontekst:** Ændrer informationsbehovet sig mellem fiktion, underholdning og VODcast? | A4, A5, sammenligning på tværs af sider, C1 |

Evidens: selvrapporteret (**B**). Surveyet viser, hvad deltagerne siger, de bemærker og savner. Det viser ikke, hvad de kigger på, eller om en oplysning ændrer deres valg.

## Opsætning (til den, der bygger surveyet)

**Materiale**
- Tre programsider: én **fiktionsserie**, ét **underholdningsprogram**, én **VODcast**. **[udfyld: titler]** Eksempler fra testmaterialet i 03: "Den som dræber", "Simon siger", "Mogensen & Christiansen".
- Screenshots fra **samme platform** (desktop-web eller iOS, **[udfyld: vælg én]**) og **samme udsnit** af siden for alle tre. Teksten skal kunne læses. Ingen klik eller scroll.
- Samme log-in-tilstand på alle tre screenshots, så adgangsoplysninger ikke afviger.
- Billederne må ikke indeholde noter, markeringer eller hentydninger til, hvad vi leder efter.

**Modtagne screenshots (taget 2026-11-14, gemt i workspacet 2026-11-30)**

| Program | Det står på siden | Knap | Fil |
|---|---|---|---|
| Det næste træk | Magasiner · 1 sæson · "Ny episode på næste fredag" | Afspil S2026:E1 | [survey-det-naeste-traek-mobil.png](../context/screenshots/survey-det-naeste-traek-mobil.png) |
| Spillet | Echo · Reality · 2 sæsoner | Fortsæt (S2:E24) | [survey-spillet-mobil.png](../context/screenshots/survey-spillet-mobil.png) |
| Jomfruernes Ø | Echo · Reality · 1 sæson · "Ny episode på tirsdag" | Afspil første episode | [survey-jomfruernes-oe-mobil.png](../context/screenshots/survey-jomfruernes-oe-mobil.png) |

Originalfilnavne: `screencapture-play-tv2-dk-serie-{det-naeste-traek-tv2play | spillet-tv2echo | jomfruernes-oe-tv2echo}-2026-11-14-…png`.

Observeret på billederne (kontrolleret 2026-11-30):
- Alle tre er mobilbredde (ca. 285 px) og viser hele siden inkl. footer.
- **Ulig log-in-/seertilstand:** Spillet viser "Fortsæt" og S2:E24 (seer med historik). De to andre viser "Afspil" fra begyndelsen. Det bryder kravet om samme tilstand.
- **Spillet:** Browserens tilgængelighedsoverlays og markeringer ligger over "Andre så også" og footeren.
- Ingen af siderne er fiktion.

Før de bruges, skal følgende afklares eller rettes:
- **Ingen fiktionsserie.** To af siderne er reality (Spillet, Jomfruernes Ø), og den tredje er et magasin. Kontekstspørgsmålet (fiktion mod underholdning) kan ikke besvares uden en fiktionsside. **[udfyld: udskift én reality-side med en fiktionsserie, eller ændr spørgsmålet]**
- **Er Det næste træk en VODcast?** Siden viser "Magasiner". **[udfyld: bekræft med PM]**
- **Spillet-screenshottet har browserværktøjer synlige.** Tilgængelighedsfelter og markeringer ligger hen over siden. Tag det om uden dem.
- **Layoutet er smalt (mobilvisning).** Det passer ikke med aftalt scope (desktop-web og iOS-app, beslutning 2026-11-07). **[udfyld: bekræft platform]**
- **Ulig seertilstand.** Spillet viser "Fortsæt"/S2:E24, de andre "Afspil". **[udfyld: tag alle tre om fra samme konto/tilstand, fx uden afspilningshistorik]**
- **Samme udsnit på alle tre.** Skær fra toppen til og med "Om [program]". Footeren med kanaler og kategorier udelades. Siderne har forskellig længde, så brug samme afgrænsning.

Beskårne versioner (fra toppen til og med "Om [program]", footer udeladt): `survey-*-mobil-udsnit.png` i [context/screenshots/](../context/screenshots). Spillet-udsnittet har stadig tilgængelighedsoverlayet over "Andre så også".

**Preely (2026-11-30):** Scriptet er bygget i testen "Programside metadata brugerbehov" ([beslutning](../context/beslutninger.md)). Ikke delt, ingen svar. Afvigelser fra scriptet:
- A3 kan ikke begrænses til højst to valg i Preely, og "Ingen af disse"/"Ved ikke" udelukker ikke de andre. Kun ordlyden styrer det.
- Siderne vises i fast rækkefølge og ikke randomiseret.
- Hver side vises i 20 sekunder (brugerens valg), ikke "så længe du har lyst".
- Prototypen bruger stadig de oprindelige, ubeskårne billeder. De beskårne skal erstattes via Replace under Edit prototype.
- Samtykketekst og dataopbevaring står ikke i velkomsten ([udfyld] ovenfor).

**Visning og rækkefølge**
- Én side ad gangen. Billedet er synligt, mens deltageren svarer på A1-A4 (og A5, hvis den tages med).
- Randomisér rækkefølgen af de tre sider. Randomisér rækkefølgen af svarmulighederne i A3, men hold "Andet", "Ingen af disse" og "Ved ikke" nederst.
- **Åbne spørgsmål (A1, A2) kommer før A3.** Ellers hjælper svarlisten deltagerne til at nævne ting, de ellers ikke ville have nævnt.
- Tving ikke svar på fritekstfelter. Gør A3 og A4 (og A5) obligatoriske.

**Før udsendelse**
- Afprøv på 2-3 personer uden for teamet, og notér, hvor de tøver eller misforstår et spørgsmål.
- Afklar: rekruttering, antal deltagere, samtykke og opbevaring af data. **[udfyld]** Rekruttering venter på as-is-billedet (beslutning 2026-11-07).

---

## Flow i surveyet

Velkomst og samtykke → B. Baggrund → A. Tre programsider (A1-A4, evt. A5) → C. Afsluttende spørgsmål → Afslutning.

### Velkomst og samtykke

> **Hjælp os med at gøre TV 2 Plays programsider bedre**
>
> Når du skal vælge, hvad du vil se på TV 2 Play, kigger du ofte på programmets side. Vi vil gerne vide, hvilke oplysninger der hjælper dig med at afgøre, om et program er noget for dig, og hvad du mangler.
>
> **Sådan foregår det**
> - Du får vist billeder af tre programsider, én ad gangen.
> - Til hver side stiller vi de samme få spørgsmål.
> - Det tager ca. 8-10 minutter.
>
> Der er ingen rigtige eller forkerte svar. Det er siderne, vi undersøger, ikke dig. Skriv det, du selv tænker, også hvis det er kort.
>
> **Dine svar**
> Dine svar bruges kun til at forbedre programsiderne på TV 2 Play. Du kan stoppe, når som helst. **[udfyld: anonymitet, hvem der ser svarene, opbevaring og kontaktperson, jf. aftalt samtykkeproces]**
>
> ☐ Jeg har læst ovenstående og vil gerne deltage.
>
> **[Knap: Start]**

### B. Screener og baggrund
Hold den kort. Spørgsmålene bruges til at beskrive deltagerne og til at sammenligne grupper, ikke til at udelukke på forhånd, medmindre rekrutteringen kræver det. **[udfyld: kriterier]**

**B1. Hvor ofte bruger du TV 2 Play?**
Vælg ét svar.
- Dagligt eller næsten dagligt
- Ugentligt
- Månedligt
- Sjældnere
- Aldrig

**B2. Hvilken enhed bruger du oftest til at se TV 2 Play?**
Vælg ét svar.
- Telefon eller tablet (app)
- Computer (browser)
- Smart-tv eller tv-boks
- Andet / ved ikke

**B3. Har du pt. adgang til TV 2 Play (abonnement eller anden adgang)?**
Vælg ét svar.
- Ja
- Nej
- Ved ikke

*Formål: Adgang påvirker, hvad man lægger mærke til på siden (RQ3, RQ5). Svaret gør det muligt at sammenligne med og uden adgang.*

**B4. Hvor ofte kigger du på programmets side, før du vælger at se noget?**
*(Valgfri. Tages kun med, hvis der er plads. Fjern, hvis surveyet bliver for langt.)*
- Altid
- Ofte
- Af og til
- Sjældent
- Aldrig

### A. Pr. programside (gentages tre gange)

**Indledning og opgave til hver side**

Teksten hører til positionen (første, anden, tredje side), ikke til et bestemt program, fordi rækkefølgen randomiseres. Ordlyden er ens på alle sider, så svarene kan sammenlignes. Teksten nævner hverken genre, format eller titel, fordi det er det, A3 undersøger.

> **Side 1 af 3**
>
> **Introduktion**
> Forestil dig, at du er på TV 2 Play og er kommet ind på siden for et program. Du skal vurdere, om programmet er noget for dig.
>
> **Din opgave**
> Se på siden, så længe du har lyst. Svar derefter på spørgsmålene om, hvad du lægger mærke til, og hvad du eventuelt mangler at vide.
>
> Billedet bliver stående, mens du svarer. Du kan ikke klikke eller scrolle i det.

> **Side 2 af 3**
> Nu får du vist siden for et andet program. Forestil dig igen, at du skal vurdere, om det er noget for dig.
>
> Svar på de samme spørgsmål ud fra denne side.

> **Side 3 af 3**
> Det er den sidste side. Forestil dig igen, at du skal vurdere, om programmet er noget for dig.
>
> Svar på de samme spørgsmål ud fra denne side.

**[Vis screenshot: de tre programsider i randomiseret rækkefølge, se "Opsætning"]**

**A1. Hvad på siden lagde du først mærke til, da du skulle vurdere, om programmet var noget for dig?**
Fritekst. Gerne flere ting.
*Orientering.*

**A2. Er der noget, du mangler at vide for at kunne beslutte, om programmet er noget for dig?**
Fritekst. Skriv, hvad du mangler, eller at du ikke mangler noget.
*Videnshuller.*

**A3. Hvilke to typer information er vigtigst for dig, når du skal vurdere, om netop dette program er noget for dig?**
Vælg højst to. Du må også vælge information, som ikke er vist på siden.
- Beskrivelse af, hvad programmet handler om
- Genre, fx krimi eller reality
- Format, fx serie, samtaleprogram eller VODcast
- Billeder fra eller illustration af programmet
- Medvirkende, fx skuespillere eller værter
- Produktionsår
- Antal afsnit og afsnittenes længde
- Trailer eller videoklip
- Andet: ________ *(valgfrit fritekstfelt)*
- **Ingen af disse** *(udelukker de andre)*
- **Ved ikke** *(udelukker de andre)*

*Prioritering. Svarlisten bygger på elementer fra programsider.md og K22. Kontrollér, at den dækker det, deltagerne nævner i A1-A2 i pilotkørslen. Svar på information, der ikke er vist, er stadig brugbare.*

**A4. Kendte du programmet, før du så siden?**
Vælg ét svar.
- Jeg har set det
- Jeg kendte det, men har ikke set det
- Jeg kendte det ikke
- Ved ikke

*Kontrolvariabel: forhåndskendskab kan ændre svarene.*

**A5. Hvor sikker er du på, om programmet er noget for dig, ud fra det, du ser på siden?** *(Forslag, ikke afstemt: følger definitionen af "forstå" som at reducere usikkerhed.)*
Vælg ét svar.
1. Slet ikke sikker
2. Lidt sikker
3. Nogenlunde sikker
4. Ret sikker
5. Meget sikker

*Hvis A5 tages med, så skal alle fem trin have tekst, ikke kun endepunkterne. K22 viser, hvad der sker, når skalaens ender ikke kendes. Læg A5 efter A3, så den ikke påvirker de åbne svar.*

### C. Efter alle tre sider

**C1. Var der oplysninger, som var særligt vigtige for dig ved ét af programmerne, men ikke ved de andre? Hvilke, og hvorfor?**
Fritekst. Valgfrit.
*Kontekst: oplevede forskelle mellem formaterne.*

**C2. Er der andet, du vil fortælle om, hvad der hjælper dig med at vælge et program?**
Fritekst. Valgfrit.

### Afslutning

> **Tak for din hjælp**
> Dine svar er gemt. **[udfyld: hvad sker der nu, evt. kontaktoplysninger]**

---

## Spørgsmål, der med vilje ikke er med
- **"Hvad synes du om siden?"** Det er et holdningsspørgsmål, der ikke fortæller, hvilke oplysninger der mangler.
- **Direkte spørgsmål om medvirkende** ("Savner du medvirkende?") Det leder deltagerne. Medvirkende kommer frem via A1, A2 og A3. K22 viser, at medvirkende kan påvirke valg, men ikke at brugerne savner dem på programsiden.
- **Spørgsmål om adfærd** ("Ville du se det?") Surveyet kan ikke måle adfærd. Brug observation i sessionerne.

## Sådan læses svarene
1. **Kod A1 og A2** efter elementnavnene i [../context/programsider.md](../context/programsider.md) og efter spørgsmålsaksen i [../context/begreber.md](../context/begreber.md) (hvad, relevans, adgang, navigation). Notér, hvad der ikke passer, i stedet for at tvinge det ind.
2. **Sammenlign A3 på tværs af de tre sider.** Forskelle mellem formater er kun et signal, hvis de går igen, når man også tager højde for A4 (kendskab) og for den konkrete titel.
3. **Læs A2 mod A3.** Information, deltagerne savner i A2 og vælger i A3 uden at se den på siden, er det klareste videnshul.
4. **Kør ikke procenter på små grupper.** Rapportér antal. Ved få deltagere er svarene hypoteser, ikke fund.
5. **Husk begrænsningen:** Selvrapporteret (B), og screenshots afspejler ikke, hvad man ville gøre på en rigtig side.

## Åbne punkter
- Hvilken platform vises i screenshots (desktop-web eller iOS)?
- Konkrete titler for fiktion, underholdning og VODcast.
- Rekruttering, antal deltagere, samtykketekst og dataopbevaring.
- Skal A5 (sikkerhed) med? Skal B4 med?
- Skal svarlisten i A3 afprøves og justeres efter en pilot?
