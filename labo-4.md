# Labo 4 — Laat bezoekers iets vinden en bijdragen

**Platform:** VR Verdict — reviews en catalogus van VR-games
**Adres:** `http://localhost:8080` (op de gsm via het IP-adres van de laptop, poort 8080)
**Thema:** Twenty Twenty · **Plugin:** Pods (uit labo 3); voor dit labo is geen extra plugin nodig.
**Testgegevens:** alle accounts, e-mailadressen en reacties zijn fictief. Wachtwoorden zijn weggelaten.

## 1. Bezoekersvraag

> *"Welke games kan ik spelen op mijn Meta Quest?"*

Een bezoeker die net een headset heeft, kent de titels van de games nog niet, maar weet wel **welke headset** hij heeft. Daarom filteren we op de taxonomie **Platform**. Als tweede filter kan de bezoeker op **Genre** kiezen.

## 2. Voorbereiding: catalogus uitgebreid naar 10 games

### Score met één decimaal
In labo 3 werd de score afgerond weergegeven (7,5 → 8). Met tien games zou dat het vergelijken echt verstoren, dus we losten het eerst op.
**Waar:** Pods Admin → Edit Pods → `vr_game` → Fields → Score → **Decimals** = `1` → Save Field → Save Pod. Daarna de bestaande games opnieuw bijgewerkt.
**Controle:** de detailpagina's tonen nu bv. *7.5/10* en *9.5/10*.

### Nieuwe termen
- **Genres:** Ritme, Adventure, Party (naast Shooter en Sword fighting)
- **Platforms:** **Apple Vision Pro**: een **bewust lege testterm**, zonder gekoppelde games

### Zeven nieuwe games

| Game | Genre | Platform |
| --- | --- | --- |
| Superhot | Shooter | PC VR, Meta Quest |
| Arizona Sunshine 2 | Shooter | PC VR, Meta Quest, PS VR2 |
| Beat Saber | Ritme | PC VR, Meta Quest |
| Asgard's Wrath 2 | Adventure | Meta Quest |
| Horizon Call of the Mountain | Adventure | PS VR2 |
| Gorilla Tag | Party | Meta Quest, PC VR |
| Job Simulator | Party | PC VR, Meta Quest, PS VR2 |



Job Simulator werd aangemaakt door het testaccount met de rol **Contributor** (zie de roltest).

## 3. Zoeken en filteren

### Pagina "Vind een game"
**Waar:** Pagina's → Nieuwe pagina → *Vind een game*, en via Weergave → Menu's toegevoegd aan het hoofdmenu (Home · Catalogus · About · Reviews · Vind een game).

Inhoud, volledig in de blokeditor:
- een korte intro: *Kies je headset of een genre en zie meteen welke games erbij passen.*
- een **Kolommen**-blok (brede breedte, CSS-klasse `vind-filter`) met twee kolommen:
  - **Op welke headset speel je?** + blok **Categorieënlijst** met als taxonomie **Platforms**, weergegeven als **dropdown**
  - **Welk genre zoek je?** + blok **Categorieënlijst** met als taxonomie **Genres**, als **dropdown**
- een uitleg voor een leeg resultaat (zie hieronder) en een knop **Bekijk alle games** → `/games/`

**Hoe het werkt:** kiest de bezoeker een term in de dropdown, dan opent WordPress meteen het **termarchief**, bv. `/platform/meta-quest/`. Dat archief toont automatisch alle gepubliceerde games met die term. Vandaar klikt de bezoeker door naar de detailpagina.

Daarnaast zoekt het **vergrootglas** in de header ook in de VR-games, voor een bezoeker die op een woord wil zoeken.

### Leeg resultaat begrijpelijk maken
**Probleem gevonden tijdens het testen:** we gaven de lege term *Apple Vision Pro* een beschrijving met uitleg en een link naar alle games. Twenty Twenty toont bij een leeg archief echter alleen **"Nothing Found"**, en de termbeschrijving verschijnt daar niet.

**Oplossing:** de uitleg staat nu op de pagina *Vind een game*, direct onder de dropdowns:
> *Krijg je "Nothing Found"? Dan staat er voor die keuze nog geen game in onze catalogus. Kies een andere headset of genre.*

met daaronder de knop **Bekijk alle games**. Bovendien blijft op een leeg archief het hoofdmenu zichtbaar, met **Catalogus** als weg terug naar alle items.

## 4. Reacties met moderatie

### Instellingen
1. **Reacties op VR-games inschakelen:** Pods Admin → Edit Pods → `vr_game` → Advanced Options → Supports → ☑ **Comments** → Save Pod.
2. **Moderatie:** Settings → Discussion:
   - ☑ *Comment author must fill out name and email*
   - ☑ **Comment must be manually approved**
   - ☐ *Comment author must have a previously approved comment*: uitgevinkt, anders wordt een tweede reactie van dezelfde persoon automatisch goedgekeurd
   - e-mailmeldingen uitgezet (de Docker-site kan geen e-mail versturen)
3. **Reacties openzetten op de bestaande games:** de games stonden op *Discussion: Closed*, omdat ze gemaakt waren voordat Comments was ingeschakeld. Opgelost via VR-games → alle games selecteren → Bulk actions → **Edit** → Comments = **Allow** → Update. Nieuwe games krijgen automatisch open reacties.

### Waarom handmatige moderatie past bij de doelgroep
De doelgroep zijn **jongeren en studenten met een VR-headset**. Reacties op gamesites trekken vaak spam aan (bv. links naar "cheats" of goedkope game-keys), maar ook spoilers en scheldtaal. Omdat een deel van de lezers jong is, willen we dat er **niets publiek verschijnt zonder controle**. Daarom:
- moet elke reactie **handmatig goedgekeurd** worden, ook van terugkerende bezoekers;
- zijn **naam en e-mail verplicht**, wat anonieme spam iets moeilijker maakt;
- modereert de rol **Editor** (redactie), en kunnen gastschrijvers dat niet.

Het nadeel is dat een reactie niet meteen zichtbaar is. Voor een kleine reviewsite weegt dat niet op tegen het risico van ongepaste inhoud.

## 5. Gebruikersrollen

### Testaccounts
**Waar:** Users → Add New, met *Send the new user an email* uitgevinkt.

| Gebruikersnaam | E-mail (fictief) | Rol | Rol op het platform |
| --- | --- | --- | --- |
| `test-gastschrijver` | gastschrijver@example.com | **Contributor** | gastschrijver die nieuwe games aanlevert |
| `test-redacteur` | redacteur@example.com | **Editor** | redactie die controleert, publiceert en modereert |

**Gescheiden sessies:** beheerder in een gewoon Firefox-venster, `test-gastschrijver` in een Firefox-privévenster, `test-redacteur` in een andere browser. Twee Firefox-privévensters delen dezelfde sessie, dus voor het tweede account was een andere browser nodig.

### Gekozen handeling: een VR-game publiceren
Dat past bij het project: een gastschrijver mag een game voorstellen, maar de redactie beslist wat er in de catalogus verschijnt.

### Overzicht roltest

| Rol | Actie | Verwachte toegang | Wat er werkelijk gebeurde |
| --- | --- | --- | --- |
| Contributor | nieuwe VR-game (Job Simulator) schrijven | ✅ toegestaan | ✅ game aangemaakt met tekst, genre, platformen en velden |
| Contributor | VR-game **publiceren** | ❌ geweigerd | ✅ geweigerd: er was geen knop *Publish*, alleen **Submit for Review**. De status werd **Pending**, en de game verscheen **niet** in `/games/`. |
| Contributor | afbeelding uploaden | ❌ geweigerd | ✅ geweigerd: melding dat de gebruiker geen toestemming heeft om media te uploaden |
| Editor | VR-game **publiceren** | ✅ toegestaan | ✅ Job Simulator stond als *Pending* in de lijst, werd gepubliceerd en verscheen in `/games/` |
| Editor | afbeelding uploaden | ✅ toegestaan | ✅ de redacteur voegde de uitgelichte afbeelding toe vóór publicatie |
| Editor | reactie **goedkeuren** | ✅ toegestaan | ✅ zie de controle Moderatie |


Dat een Contributor geen media mag uploaden, bleek een bruikbare werkverdeling: de gastschrijver levert tekst en gegevens, en de redactie voegt de afbeelding toe en controleert daarbij meteen de gebruiksrechten.

## 6. Controles

### Treffend resultaat
**Voorspelling vóór de test**, filter *Platform = Meta Quest*:
- **verwachte treffers:** Blade & Sorcery, Superhot, Arizona Sunshine 2, Beat Saber, Asgard's Wrath 2, Gorilla Tag, Job Simulator
- **verwacht uitgesloten:** Pavlov, Half-Life: Alyx, Horizon Call of the Mountain

**Test:** gsm-breedte (Firefox, Responsive Design Mode, 390 px, en op de eigen gsm) → menu → *Vind een game* → dropdown *Meta Quest* → `/platform/meta-quest/` → klik op **Beat Saber**.

| Verwacht | Werkelijk |
| --- | --- |
| de 7 games hierboven staan in het resultaat | ✅ zoals voorspeld |
| Pavlov, Half-Life: Alyx en Horizon ontbreken | ✅ terecht uitgesloten (geen Meta Quest) |
| de link opent de detailpagina van Beat Saber | ✅ detailpagina opent, met genre, platform, score en comfort |

### Leeg resultaat
**Test:** filter op de lege term *Apple Vision Pro* (`/platform/apple-vision-pro/`).

| Verwacht | Werkelijk |
| --- | --- |
| uitleg uit de termbeschrijving, met een link naar alle games | ❌ Twenty Twenty toont alleen **"Nothing Found"**; de beschrijving verschijnt niet bij een leeg archief |
| weg terug naar alle items | ✅ het hoofdmenu blijft zichtbaar; **Catalogus** leidt naar `/games/` met alle games |

**Aanpassing:** de uitleg over "Nothing Found" en de knop *Bekijk alle games* staan nu op de pagina *Vind een game* (zie sectie 3).

### Moderatie
**Test:** een fictieve reactie op **Beat Saber**, als bezoeker zonder aanmelding.
- Naam: *Jonas Test*, e-mail: *jonas@example.com*
- Tekst: *Leuke game, vooral op Expert+ word je echt moe!*

| Moment | Bezoeker A (schrijver) | Bezoeker B (andere browser / gsm, niet aangemeld) |
| --- | --- | --- |
| Vlak na indienen | ziet de reactie met *"Your comment is awaiting moderation."*; de teller toont **"0 replies"** | ✅ ziet de reactie **niet** |
| Na goedkeuring door `test-redacteur` (Comments → Approve) | reactie zichtbaar | ✅ reactie **zichtbaar** |

**Opvallend:** de schrijver ziet zijn eigen reactie meteen. WordPress toont een wachtende reactie alleen aan wie ze plaatste, als bevestiging. Dat de teller op *0 replies* bleef, toont dat ze nog niet publiek was.

**Bewijs:** screenshot van de melding *"Your comment is awaiting moderation"* met *0 replies*.

### Rolverschil
Zie het overzicht in sectie 5. De weigering zagen we:
- aan de **ontbrekende knop *Publish*** (alleen *Submit for Review*);
- aan de **status *Pending***, en aan het feit dat de game niet in `/games/` stond tot de Editor ze publiceerde;
- aan de **melding** bij het uploaden van media.

## 7. Extra: vormgeving van de archieven en de filterpagina
Na de tests pasten we de weergave aan, omdat alle items onder elkaar stonden en de reviews hun volledige tekst toonden.

- **Samenvattingen in archieven:** Customize → Theme Options → *On archive pages, posts show* = **Summary**.
- **Archieven als kaarten in een raster** (Customize → Additional CSS): alle archieven (`body.archive`: catalogus, genres, platformen en de categorie Reviews) tonen de items als kaarten, met 2 kolommen vanaf 700 px en 3 vanaf 1100 px. Op een gsm blijven ze onder elkaar.
- **Filterpagina:** het Kolommen-blok staat op brede breedte, en de CSS voor `.vind-filter` maakt van elke kolom een witte kaart met een brede dropdown en een duidelijke focusrand. Omdat de regels alleen voor `.vind-filter` gelden, veranderen andere dropdowns op de site niet.

## 8. Gebruikte instellingen en plugins

| Onderdeel | Waar beheerd |
| --- | --- |
| Filter (dropdowns) | Pagina *Vind een game* → blok Categorieënlijst (taxonomie Platforms / Genres) |
| Termen en lege testterm | VR-games → Platforms / Genres |
| Reacties op VR-games | Pods Admin → `vr_game` → Advanced Options → Supports → Comments |
| Moderatieregels | Settings → Discussion |
| Reacties per game open/dicht | editor van de game → Discussion, of Bulk Edit |
| Moderatie zelf | Comments (Approve / Spam / Trash) |
| Rollen en testaccounts | Users |
| Archiefweergave | Customize → Theme Options en Additional CSS |

**Plugin:** **Pods** (uit labo 3) levert het post type `vr_game` en de taxonomieën Genre en Platform. Zonder die taxonomieën zou er niets zijn om op te filteren. Voor zoeken, filteren, reacties en rollen gebruikten we alleen functies van WordPress zelf: het blok Categorieënlijst, de discussie-instellingen en de standaardrollen.
