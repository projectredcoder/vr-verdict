# Labo 2 — Ontwerp een bruikbare bezoekersroute

**Platform:** VR Verdict — reviews van VR-games
**Adres:** `http://192.168.0.226:8080`
**Thema:** Twenty Twenty
**Testtoestellen:** Firefox op de laptop (Responsive Design Mode) en [INVULLEN: gsm-model]

## 1. Doelgroep en bezoekersvraag

- **Doelgroep:** jongeren en studenten met een VR-headset (Meta Quest, PC VR of PS VR2) die willen weten welke games de moeite waard zijn voor ze iets kopen.
- **Bezoekersvraag:** *"Waarop beoordeelt VR Verdict een game, en hoe lees ik de score?"*
- **Waar staat het antwoord:** op de pagina **About** (`/about/`), onder de kop **Hoe we scoren**. Daar staan de vier criteria (Gameplay, Immersie, Comfort, Prijs/kwaliteit), en dat elke review eindigt met een score op 10. Een korte versie staat ook in het vak **"Hoe scoren wij?"** onderaan elke review, met een link naar About.

## 2. De route

```
Home ──(knop / menu "About")──▶ About ──(menu "Home" / logo)──▶ Home
  │                               ▲
  └──(kaart "Nieuwste reviews")──▶ Review ──(knop "Lees hoe we scoren")
                                     └──(menu "Home" / logo)──▶ Home
```

| Pagina | URL | Rol in de route |
| --- | --- | --- |
| Home | `/` | Vertrekpunt: titel, korte intro, knop naar About, lijst met nieuwste reviews |
| About | `/about/` | Bestemming: beantwoordt de bezoekersvraag |
| Review Blade & Sorcery | `/review-blade-sorcery-vr-fantasy-sword-fighting/` | Review met score en een link terug naar About |
| Review Pavlov | `/review-pavlov-de-bekenste-multiplayer-shooter-in-vr/` | Tweede review, met hetzelfde patroon |

**Terugweg:** het menu bovenaan (Home · About) en het logo linksboven, dat naar Home linkt. Beide staan in de gedeelde header, dus op elke pagina. Ik controleerde alle menulinks, het logo en de knoppen: ze gaan allemaal naar een bestaande pagina.

## 3. Wat we deden en waar we het vonden

### Stap 1 — Opnieuw beginnen
In PowerShell, in de projectmap:
```powershell
docker compose down -v
docker compose up -d
```
Daarna installeerden we WordPress opnieuw. We verwijderden "Hello world!" en "Sample Page" en zetten de permalinks op *Berichtnaam*.
**Waar:** Berichten / Pagina's → Prullenbak; Instellingen → Permalinks.

### Stap 2 — Thema en kleuren
We kozen **Twenty Twenty**.
**Waar:** Weergave → Thema's; Weergave → Customize → Colors.

**Waarom dit thema past:** Twenty Twenty heeft grote, duidelijke koppen, een **Cover Template** voor een opvallende homepage, en een menu dat op smalle schermen automatisch een "Menu"-knop wordt. Voor een reviewsite die vooral op gsm bekeken wordt, is dat een goede basis.

Eerst gebruikten we een volledig donker kleurenschema (achtergrond `#0f1222`, accent `#1e8b8f`). Daarna stapten we over op lichtere kleuren, omdat lange reviewteksten op een lichte achtergrond rustiger lezen. De donkere homepage-afbeelding zorgt nog altijd voor contrast bovenaan.

| Instelling | Waarde |
| --- | --- |
| Achtergrond | `#eef0f7` (lichtgrijs-blauw) |
| Header & footer | `#1e2140` (donker) |
| Accentkleur | `#ae01f3` (paars) |

### Stap 3 — Logo
We maakten een eigen logo (een VR-bril waarvan de neusuitsparing een V vormt, voor *VR Verdict*) met een transparante achtergrond, zodat het op elke achtergrondkleur werkt.
**Waar:** Weergave → Customize → Site Identity → Logo.

### Stap 4 — Homepage
De pagina **Home** bevat:
- een kop **VR Verdict** en een korte intro (*Eerlijke reviews van VR-games…*);
- een **knop** naar de About-pagina;
- een **scheidingslijn** en de kop **Nieuwste reviews**;
- een **querylus** die automatisch alle berichten toont, met uitgelichte afbeelding en samenvatting.

Als template kozen we **Cover Template**, met de eigen headerafbeelding als uitgelichte afbeelding. De overlay staat op een donkere kleur met lage dekking, zodat de afbeelding zichtbaar blijft en de titel leesbaar is.
**Waar:** Pagina's → Home (blokeditor; template rechts in de zijbalk); Weergave → Customize → Cover Template.

Home is ingesteld als startpagina.
**Waar:** Instellingen → Lezen → *Een statische pagina* → Homepage: Home.

### Stap 5 — Informatiepagina About
De pagina **About** bevat een korte uitleg, de kop **Hoe we scoren** met een lijst van de vier criteria, en een eigen afbeelding met dezelfde vier criteria als balken.

**Alt-tekst:** [INVULLEN: de alt-tekst die je gebruikte]. De afbeelding vat de scorecriteria visueel samen, dus de alt-tekst beschrijft die functie en niet hoe de afbeelding eruitziet.
**Waar:** Pagina's → About; alt-tekst via Media → afbeelding → *Alternatieve tekst*.

### Stap 6 — Reviews
We schreven twee reviews als **bericht**: Blade & Sorcery en Pavlov. Elke review heeft een tabel *Over de game*, pluspunten en minpunten in twee **kolommen**, en een eindoordeel met score. Bij elke review vulden we zelf een **samenvatting** in, zodat de kaart op Home een nette tekst toont in plaats van de inhoud van de tabel.
**Waar:** Berichten → Nieuw bericht; categorie *Reviews*, tags per platform.

### Stap 7 — Menu
Zonder eigen menu toonde WordPress de pagina's alfabetisch (About · Home). We maakten een eigen menu **Hoofdmenu** met de volgorde Home · About en wezen het toe aan *Horizontal Desktop Menu* en *Mobile Menu*.
**Waar:** Weergave → Menu's.

### Stap 8 — Groep en gesynchroniseerd patroon "Score-uitleg"
Onderaan de review van Blade & Sorcery maakten we een **Groep** met:
- de kop **Hoe scoren wij?**;
- een korte uitleg van de score;
- een knop **Lees hoe we scoren** naar `/about/`.

De groep heeft een eigen achtergrondkleur en padding, zodat ze als één samenhangend vak zichtbaar is. Van die groep maakten we een **gesynchroniseerd patroon** met de naam *Score-uitleg*, en dat patroon voegden we ook toe aan de review van Pavlov.
**Waar:** in de editor: groep selecteren → ⋮ → *Patroon maken*; invoegen via + → Patronen → Mijn patronen.

**Test:** we wijzigden de achtergrondkleur van de groep in één review (van donkerblauw naar een lichte kleur, passend bij het nieuwe kleurenschema). Na het opslaan was de wijziging ook zichtbaar in de andere review.

**Waar is een wijziging zichtbaar?** Op elke pagina waar het patroon is ingevoegd, nu dus de twee reviews. Een niet-gesynchroniseerd patroon zou alleen een kopie invoegen, en een latere wijziging zou dan maar op één plek gebeuren. De **header** daarentegen staat automatisch op álle pagina's: dat is het gedeelde onderdeel van het thema zelf.

### Stap 9 — Eigen CSS
**Waar:** Weergave → Customize → Extra CSS.

**Regel 1 — de knop naar About laten opvallen**

*Probleem:* de knop naar About viel op de homepage weinig op, en met het toetsenbord was de focus nauwelijks zichtbaar.

```css
.home .wp-block-button__link {
  background: #22d3ee;
  color: #0b0b1a;
  font-weight: 700;
}
.home .wp-block-button__link:focus-visible {
  outline: 3px solid #0b0b1a;
  outline-offset: 4px;
}
```

De focusrand was eerst wit. Na de overstap naar lichtere kleuren was die onzichtbaar, dus we maakten hem donker.

**Regel 2 — de homepage-afbeelding op tablet**

*Probleem:* zie de breedtetest hieronder.

```css
@media (min-width: 600px) and (max-width: 1000px) {
  .cover-header { background-position: 75% center; }
}
```

## 4. Waar beheer je wat?

| Wat | Waar | Waar zichtbaar |
| --- | --- | --- |
| Inhoud van Home en About | Pagina's → [pagina] → blokeditor | Alleen op die pagina |
| Inhoud van een review | Berichten → [bericht] | Op die review, en als kaart op Home (via de querylus) |
| Patroon *Score-uitleg* | Editor → ⋮ → Patronen beheren | In elke review waar het patroon is ingevoegd |
| **Header** (logo + menu) | Customize → Site Identity; Weergave → Menu's | **Op alle pagina's** |
| **Footer** (widgets + copyright) | Weergave → Widgets | **Op alle pagina's** |
| Kleuren | Customize → Colors | Hele site |
| Cover van de homepage | Customize → Cover Template | Pagina's met de Cover Template (nu alleen Home) |
| Eigen CSS | Customize → Extra CSS | Waar de selector van toepassing is (`.home` → alleen de homepage) |

## 5. Testresultaten

### Schermbreedtes
Getest in Firefox met Responsive Design Mode (**Ctrl + Shift + M**), telkens met de route Home → About → Home.

| Breedte | Verwacht | Werkelijk |
| --- | --- | --- |
| Gsm (390 px) | Menu wordt een knop, kolommen onder elkaar, geen horizontaal scrollen | ✅ Goed. Het menu wordt de knop "Menu", de plus- en minpunten staan onder elkaar, er is geen horizontale scrollbalk, en de knop naar About blijft goed zichtbaar. |
| Tablet (768 px) | Zelfde inhoud, iets breder | ⚠️ Eerst minder goed: de homepage-afbeelding werd bijgesneden tot het hoge scherm, waardoor de VR-bril rechts grotendeels buiten beeld viel. ✅ Na CSS-regel 2 is de bril weer zichtbaar. |
| Desktop (1280 px) | Menu naast het logo, grote coverafbeelding | ✅ Goed. Menu naast het logo, en de coverafbeelding toont titel en bril volledig. |

**Onderdeel waarvan de presentatie verandert op een smal scherm:** het menu (horizontale links → knop "Menu") en de twee kolommen met plus- en minpunten (naast elkaar → onder elkaar).

### Toetsenbord
Met **Tab** doorliepen we Home → About → Home zonder muis. De focus springt in logische volgorde: logo, menu-items, knop naar About, en daarna de kaarten van de reviews. De focus is overal zichtbaar, op de knop naar About extra duidelijk door de donkere focusrand uit CSS-regel 1. Na de kleurwijziging testten we opnieuw: de focusrand blijft zichtbaar.

### Bereik van de vormgeving
- **Bedoelde plek:** de knop naar About op Home is cyaan, met vette donkere tekst.
- **Vergelijkbaar onderdeel zonder effect:** de knop **Lees hoe we scoren** in het patroon onderaan een review heeft de gewone stijl van het thema. CSS-regel 1 begint met `.home` en geldt dus alleen op de homepage.

## 6. Ontwerpkeuze bevestigd/aangepast door testen

**Aangepast:** de positie van de homepage-afbeelding op tablet. Op gsm en desktop leek alles goed, maar pas bij de test op 768 px bleek dat de VR-bril, het belangrijkste deel van de afbeelding, wegviel. Met `background-position: 75% center` voor tabletbreedtes blijft de bril in beeld.

**Bevestigd:** de knop naar About bovenaan Home. Op alle drie de breedtes staat die zonder scrollen in beeld, dus de bezoeker vindt de weg naar het antwoord meteen.

## 7. Nog open

- [ ] Gebruiksrecht van de review-afbeeldingen: vervangen door eigen screenshots of de bron vermelden. Het logo en de afbeeldingen van Home en About zijn eigen werk.
- [ ] Extra uitdaging (optioneel): een medestudent de bezoekersvraag laten beantwoorden zonder hulp, de eerste twijfel noteren en één kleine aanpassing testen.
