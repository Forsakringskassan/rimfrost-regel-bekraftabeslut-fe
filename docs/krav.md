# Krav — Bekräfta Beslut Frontend (BEKF)

## Bakgrund och syfte

Bekräfta Beslut frontend är en mikrofrontend som implementerar handläggarens
beslutsbekräftelse-formulär i ett förmåns-/ersättningsärende. Handläggaren granskar beräknade ersättningsutfall, väljer klassificerande beslutsvärden och bekräftar därmed beslutet, vilket skriver tillbaka ersättningsstatus och slutför uppgiften. Den finns för att formellt fastställa ett beräknat beslut innan ärendet går vidare.

---

## Intressenter och aktörer

| Aktör | Roll |
|---|---|
| Handläggare | Enda användarrollen; granskar och bekräftar beslut |
| Handläggarportalen (värdapplikation) | Laddar in denna mikrofrontend och förmedlar uppgiftens identifierare och handläggarens token |
| Bekräfta Beslut BFF | Enda bakomliggande tjänst denna mikrofrontend anropar |

---

## Funktionella krav

### BEKF-FR-01 — Visa beslutsunderlag

- **BEKF-FR-01.1** Vid öppning av uppgiften ska gränssnittet hämta och visa kundens
  ersättningsunderlag (utfall, period, belopp) för den angivna handläggningen.
- **BEKF-FR-01.2** Gränssnittet ska hämta referensdata för avslutstyp, beslutstyp och
  beslutsutfallstyp för att fylla klassificeringsvalen i formuläret.
- **BEKF-FR-01.3** Beslutsbekräftelse ska endast vara möjlig om referensdata innehåller ett
  fastställt statusvärde; annars ska ett tydligt meddelande visas och formuläret döljas.
- **BEKF-FR-01.4** Handläggaren ska kunna öppna en hjälptext som beskriver uppgiftstypen.
- **BEKF-FR-01.5** Gränssnittet ska visa alla kund- och sakuppgifter som BFF:en returnerar
  (DBG-FR-05.1): kundens namn och kön; anställningens organisationsnamn, organisationsnummer,
  arbetstid, anställningsdag och sista anställningsdag; samt för varje ersättning
  beslutsutfall, period, omfattning, belopp, beräkningsgrund och avslagsanledning (visas vid
  avslag eller när en anledning finns, annars "Ej angiven" vid avslag). Övriga saknade värden
  visas som "-". Tekniska id:n
  (`handlaggning_id`, `ersattning_id`) och `ersattningstyp` (ett id utan namn i BFF-svaret)
  visas inte.

### BEKF-FR-02 — Bekräfta beslut

- **BEKF-FR-02.1** Handläggaren ska ange avslutstyp, beslutstyp och beslutsutfall innan
  beslutet kan bekräftas.
- **BEKF-FR-02.2** Vid bekräftelse ska samtliga ersättningsposters status uppdateras
  till fastställd status, tillsammans med de valda klassificeringsvärdena.
- **BEKF-FR-02.3** Uppgiften ska markeras som slutförd endast om uppdateringen av
  ersättningsposternas status lyckades.
- **BEKF-FR-02.4** Vid lyckad bekräftelse ska handläggarportalen meddelas att uppgiften är
  klar, så att den kan tas bort från handläggarens uppgiftslista.
- **BEKF-FR-02.5** Efter en lyckad bekräftelse ska bekräftelseknappen inte längre kunna
  aktiveras igen för samma uppgift.

---

## Icke-funktionella krav

### BEKF-NFR-01 — Integrerbarhet

- **BEKF-NFR-01.1** Mikrofrontenden ska kunna laddas in dynamiskt i handläggarportalen och ta
  emot uppgiftens identifierare som indata från värdapplikationen.
- **BEKF-NFR-01.2** Bekräftelsestatus ska återställas när mikrofrontenden laddas ur, så att den
  inte felaktigt visas som bekräftad vid en efterföljande visning av ett annat ärende.
- **BEKF-NFR-01.3** Mikrofrontenden ska ta emot den inloggade handläggarens token från
  värdapplikationen och skicka den oförändrad i `Authorization`-headern på alla anrop till
  Bekräfta Beslut BFF.
- **BEKF-NFR-01.4** Saknas token ska inget anrop göras till BFF:en. Saknas token, eller avvisar
  BFF:en den (401), ska ett begripligt felmeddelande visas i stället för beslutsunderlaget.

### BEKF-NFR-02 — FKUI-version och delade beroenden

- **BEKF-NFR-02.1** Mikrofrontenden ska ange alla `@fkui/*`-paket (utom `@fkui/user-lib-design`,
  som har egen versionsserie) med exakt samma version som handläggarportalen (i dag `6.65.0`)
  och `vue` `^3.5.40`, så att det som byggs och testas här är samma version som körs i portalen.
- **BEKF-NFR-02.2** Module federation-konfigurationen ska dela `@fkui/vue` som singleton med
  `requiredVersion` `^6.65.0` och `vue` med `requiredVersion` `^3.5.40`.
- **BEKF-NFR-02.3** Knappen "Bekräfta beslut" ska ange `size` och `variant`, som FKUI kräver
  sedan 6.52, och se ut som tidigare (medium, primary).

---

## API-gränssnitt (översikt)

| API | Målgrupp | Specifikationsartefakt |
|---|---|---|
| Bekräfta Beslut BFF REST-API | Denna mikrofrontend | [rimfrost-regel-bekraftabeslut-bff-openapi](https://github.com/Forsakringskassan/rimfrost-regel-bekraftabeslut-bff-openapi) (`openapi.yaml`) |

---

## Integration med Bekräfta Beslut BFF

Mikrofrontenden talar uteslutande med sin dedikerade BFF. Den har ingen kännedom om
bakomliggande ärende- eller referensdatatjänster — allt sådant döljs av BFF:n.

Kontraktet mot BFF:n definieras av `openapi.yaml` i
[rimfrost-regel-bekraftabeslut-bff-openapi](https://github.com/Forsakringskassan/rimfrost-regel-bekraftabeslut-bff-openapi).
Mikrofrontendens typer (`src/stores/BekraftaBeslutStore.ts`) speglar specen en-till-en,
inklusive snake_case i fältnamnen (t.ex. `handlaggning_id`, `ersattning_id`), och svaret
används utan mappning.
