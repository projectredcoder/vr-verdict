# Labo 3 — Bouw een dynamische catalogus

**Platform:** VR Verdict — reviews van VR-games
**Adres:** `http://localhost:8080`
**Thema:** Twenty Twenty · **Plugin:** Pods – Custom Content Types and Fields

## 1. Bezoekersvraag

> *"Welke shooter scoort het hoogst, en hoe intens speelt hij?"*

De vraag bevat een **groep** (het genre *Shooter*) en twee **kenmerken** van een item (de *score* en het *comfortniveau*). Om ze te beantwoorden moet de bezoeker per game kunnen zien tot welk genre ze behoort, welke score ze kreeg en hoe intens ze speelt.

## 2. Van vraag naar inhoudsmodel

| Informatie | Gekozen als | Waarom |
| --- | --- | --- |
| VR-game | **custom post type** `vr_game` | Een catalogusitem is iets anders dan een review-bericht: het heeft vaste kenmerken en een eigen archief. |
| Genre | **taxonomie** `genre` | Meerdere games delen hetzelfde genre, en per genre wil je een overzicht (termarchief). |
| Platform | **taxonomie** `platform` | Een game kan op meerdere headsets staan; bezoekers willen per headset kunnen kijken. |
| Score | **veld** (getal) | Elke game heeft een eigen waarde die je vergelijkt. Het is geen groep. |
| Comfort | **veld** (vaste keuzelijst) | Eén waarde per game uit een vaste lijst, zodat de games vergelijkbaar blijven. |
| Review | **veld** (relatie naar een bericht), **optioneel** | Koppelt een game aan de volledige review, als die bestaat. |
| Beschrijving | **vrije tekst** (blokeditor) | Uitleg die per game anders is en niet vergeleken hoeft te worden. |

### Waarom Score een veld is en Genre een term
- **Score als veld:** de score is een waarde die bij één game hoort en die bezoekers **vergelijken** (8,0 tegen 9,5). Een term "9,5" zou een zinloze groep zijn met meestal maar één game, en een termarchief per score heeft geen nut.
- **Genre als term:** een genre is een **groep** die meerdere games delen. Als term krijgt elk genre automatisch een eigen archiefpagina (`/genre/shooter/`), en nieuwe games komen er vanzelf bij. Als vrij tekstveld zou dat niet kunnen, en schrijffouten ("shooter" tegen "Shooter") zouden de groep splitsen.

## 3. Datadictionary

| Naam | Soort | Type / formaat | Doel | Voorbeeldwaarde | Plek op de publieke site |
| --- | --- | --- | --- | --- | --- |
| `vr_game` | post type | titel, inhoud, samenvatting, uitgelichte afbeelding | Eén catalogusitem per game | *Half-Life: Alyx* | Archief `/games/` en detailpagina `/game/[slug]/` |
| `genre` | taxonomie | hiërarchisch (zoals categorieën) | Games groeperen per soort | *Shooter*, *Sword fighting* | Lijst "Genre" op de detailpagina; termarchief `/genre/shooter/` |
| `platform` | taxonomie | niet-hiërarchisch (zoals tags) | Tonen op welke headsets een game speelt | *PC VR*, *Meta Quest*, *PS VR2* | Lijst "Platform" op de detailpagina; termarchief `/platform/pc-vr/` |
| `score` | veld | getal, 0–10, 1 decimaal, verplicht | Games vergelijken op kwaliteit | `9.5` | "Score: 9.5/10" op de detailpagina |
| `comfort` | veld | keuzelijst: Comfortabel / Gemiddeld / Intens, verplicht | Tonen hoe intens een game is | *Gemiddeld* | "Comfort: Gemiddeld" op de detailpagina |
| `review_link` | veld | relatie naar één bericht (review), **optioneel** | Doorverwijzen naar de volledige review | review *Pavlov* | Link "Lees onze volledige review →"; bij een leeg veld: *"Nog geen review beschikbaar."* |

## 4. De drie testitems

| Game | Genre | Platform | Score | Comfort | Review |
| --- | --- | --- | --- | --- | --- |
| Pavlov | Shooter | PC VR, PS VR2 | 7.5 | Intens | review Pavlov |
| Half-Life: Alyx | Shooter | PC VR | 9.5 | Gemiddeld | **bewust leeg** |
| Blade & Sorcery | Sword fighting | PC VR, Meta Quest | 8.5 | Intens | review Blade & Sorcery |

De items zijn zo gekozen dat ze het model testen:
- **twee items in dezelfde groep** (Shooter) met een **verschillende waarde** (score 7.5 tegen 9.5, comfort Intens tegen Gemiddeld);
- **een derde item in een andere groep** (Sword fighting);
- **één bewust leeg optioneel veld** (Review bij Half-Life: Alyx, waarvan nog geen review bestaat).

## 5. Stappen

### Stap 1 — Pods installeren
**Waar:** Plugins → Nieuwe plugin → *Pods – Custom Content Types and Fields* → Installeren → Activeren.
**Waarom een plugin:** het post type, de taxonomieën en de velden zijn zo geregistreerd **los van het thema**. Kiezen we later een ander thema, dan blijft de catalogus bestaan.

### Stap 2 — Post type `vr_game`
**Waar:** Pods Admin → Add New → Create New.
- Content Type: *Custom Post Type*; labels *VR-game* / *VR-games*; Pod Name `vr_game`
- Content Privacy aan; REST API aan (nodig voor de blokeditor en de querylus)
- Advanced Options: *Enable Archive Page* aan (slug `games`); *Rewrite* aan (slug `game`)
- Supports: Title, Editor, Featured Image, Excerpt

**Controle:** links in het dashboard verscheen het menu **VR-games**.

### Stap 3 — Velden
**Waar:** Pods Admin → Edit Pods → `vr_game` → tabblad Fields → Add Field.
- `score`: Number, 1 decimaal, min 0, max 10, verplicht
- `comfort`: Relationship → *Simple (custom defined list)* met Comfortabel / Gemiddeld / Intens, single select, verplicht
- `review_link`: optioneel (zie fout 1 voor het definitieve type)

**Controle:** bij een nieuwe VR-game stonden de drie velden onderaan, onder *Meta Boxes*.

### Stap 4 — Taxonomieën
**Waar:** Pods Admin → Add New → Custom Taxonomy.
- `genre`: hiërarchisch, gekoppeld aan VR-games (tabblad Connections), Rewrite aan
- `platform`: niet-hiërarchisch, gekoppeld aan VR-games, Rewrite aan

Daarna maakten we de termen aan via VR-games → Genres (*Shooter*, *Sword fighting*) en VR-games → Platforms (*PC VR*, *Meta Quest*, *PS VR2*).
**Controle:** in de editor van een VR-game verschenen rechts de panelen *Genres* en *Platforms*.

### Stap 5 — Permalinks vernieuwen
**Waar:** Instellingen → Permalinks → Opslaan (zonder iets te veranderen).
**Waarom:** WordPress leert zo de nieuwe adressen `/games/`, `/game/...`, `/genre/...` en `/platform/...`. Anders geven die een 404.

### Stap 6 — Velden tonen op de detailpagina
Twenty Twenty toont eigen velden niet vanzelf. Daarom gebruiken we een **Pods Template** met **Auto Template**.

1. Pods Admin → Components → **Templates** ingeschakeld.
2. Pods Admin → Templates → Add New → *VR-game detail*:

```
<ul class="vr-game-info">
  <li><strong>Genre:</strong> {@genre.name}</li>
  <li><strong>Platform:</strong> {@platform.name}</li>
  <li><strong>Score:</strong> {@score}/10</li>
  <li><strong>Comfort:</strong> {@comfort}</li>
</ul>
[if review_link]
  <p><a href="{@review_link.permalink}">Lees onze volledige review →</a></p>
[else]
  <p><em>Nog geen review beschikbaar.</em></p>
[/if]
```

3. Pods Admin → Edit Pods → `vr_game` → **Auto Template Options**: *Singular Template* = *VR-game detail*, locatie **After** (onder de eigen tekst).

Het blok `[if]…[else]…[/if]` bepaalt hoe een **leeg optioneel veld** wordt weergegeven: in plaats van een lege of kapotte link verschijnt een korte zin.

### Stap 7 — De drie items
**Waar:** VR-games → Nieuw. Per game: titel, eigen tekst, genre, platformen, score, comfort, review, uitgelichte afbeelding en samenvatting → **Publiceren**.

### Stap 8 — Catalogus in de hoofdnavigatie
**Waar:** Weergave → Menu's → vak *VR-games* → *View All* → **VR-game Archives** → Add to Menu → label *Catalogus* → op plaats 2 → Save Menu.
**Resultaat:** het menu toont **Home · Catalogus · Reviews · About**.

## 6. Fouten onderzocht en opgelost

### Fout 1 — Review-link toonde altijd "Nog geen review beschikbaar." en gaf daarna een verbindingsfout
**Probleem:** bij alle drie de games verscheen eerst *"Nog geen review beschikbaar."*, ook bij Pavlov en Blade & Sorcery, waar we een link hadden ingevuld. Toen de link wel verscheen, gaf een klik erop de foutmelding dat er geen verbinding gemaakt kon worden.

**Onderzoek:** we controleerden of de veldwaarde echt was opgeslagen, en of de naam in de template overeenkwam met de naam van het veld. De ingevulde link bevatte een **vast adres** (`http://192.168.0.226:8080/...`). Dat werkt alleen zolang de laptop op dat netwerk dat IP-adres heeft, en `localhost` werkt alleen op de laptop zelf.

**Oplossing:** we veranderden het veld van een **Website**-veld (getypte URL) in een **Relationship**-veld naar een **bericht**. De review kies je nu uit een lijst, en de template maakt de link zelf met `{@review_link.permalink}`. Daardoor gebruikt WordPress altijd het juiste adres van de site, en zijn typfouten onmogelijk.

**Bewijs:** op Pavlov en Blade & Sorcery opent de link de juiste review; op Half-Life: Alyx staat *"Nog geen review beschikbaar."*

### Fout 2 — De score wordt afgerond op de publieke pagina (niet opgelost)
**Probleem:** tijdens de controle "Veld van invoer tot weergave" bleek dat de opgeslagen score niet gelijk was aan de getoonde score. Pavlov had `7,5` in de editor maar toonde **8/10**; Half-Life: Alyx had `9.5` maar toonde **10/10**. Een bezoeker die games vergelijkt, kreeg dus verkeerde waarden te zien.

**Vermoedelijke oorzaak:** het aantal decimalen van het veld Score staat op 0, waardoor Pods de waarde bij het tonen afrondt naar een geheel getal.

**Mogelijke oplossing (niet toegepast):** Pods Admin → Edit Pods → `vr_game` → Fields → Score → **Decimals** = `1` → Save Field → Save Pod, en daarna de items opnieuw bijwerken.

**Waarom niet opgelost:** voor deze drie testitems blijft de **rangorde** dezelfde (Half-Life: Alyx blijft de hoogst scorende shooter), dus de bezoekersvraag krijgt nog het juiste antwoord. Voor de weekmijlpaal met tien items wordt dit wel belangrijk: dan kunnen twee games met bv. 8.5 en 9.4 allebei als "9" verschijnen, en kan de bezoeker ze niet meer onderscheiden. Het staat daarom op de lijst om te herstellen.

Deze fout toont waarom een **vast formaat** voor een vergelijkingsveld belangrijk is: het formaat moet niet alleen bij de invoer, maar ook bij de weergave kloppen.

## 7. URL's

| Wat | URL |
| --- | --- |
| Archief (catalogus) | `/games/` |
| Termarchief | `/genre/shooter/` |
| Detailpagina 1 | `/game/pavlov/` |
| Detailpagina 2 | `/game/half-life-alyx/` |
| Detailpagina 3 | `/game/blade-sorcery/` |

## 8. Controles

### Veld van invoer tot weergave

| Item | Veld | Opgeslagen (editor) | Publiek (detailpagina) |
| --- | --- | --- | --- |
| Pavlov | Score | 7,5 | ❌ 8/10 (afgerond) |
| Half-Life: Alyx | Score | 9.5 | ❌ 10/10 (afgerond) |
| Pavlov | Review | review *Pavlov* | ✅ link "Lees onze volledige review →", die de review opent |
| Half-Life: Alyx | Review | **leeg** | ✅ *Nog geen review beschikbaar.* |

**Lege optionele waarde:** bij Half-Life: Alyx verschijnt geen lege regel of kapotte link, maar de zin *"Nog geen review beschikbaar."*, dankzij `[else]` in de template.

**Conclusie:** deze controle bracht fout 2 aan het licht: de score werd afgerond weergegeven (zie sectie 6).


### Dynamisch overzicht
**Werkwijze:** Blade & Sorcery op **Concept** gezet → `/games/` bekeken → opnieuw **gepubliceerd** → `/games/` opnieuw bekeken.

| Moment | Verwacht in `/games/` | Werkelijk |
| --- | --- | --- |
| Alle drie gepubliceerd | Pavlov, Half-Life: Alyx, Blade & Sorcery | ✅ Pavlov, Half-Life: Alyx, Blade & Sorcery |
| Blade & Sorcery = Concept | Pavlov, Half-Life: Alyx | ✅ Pavlov, Half-Life: Alyx; Blade & Sorcery verdween |
| Blade & Sorcery opnieuw gepubliceerd | alle drie | ✅ alle drie staan er weer |

Aan het einde zijn de drie items gepubliceerd.

### Indeling
**Vóór de test genoteerd:** in het termarchief `/genre/shooter/` horen **Pavlov** en **Half-Life: Alyx**. **Blade & Sorcery** hoort er niet in, want het genre daarvan is *Sword fighting*.

| Verwacht | Werkelijk |
| --- | --- |
| Pavlov, Half-Life: Alyx | ✅ beide staan in het termarchief |
| Blade & Sorcery ontbreekt | ✅ ontbreekt terecht |

**Item dat terecht ontbreekt:** Blade & Sorcery, met genre *Sword fighting*.

### Publieke route op een smal scherm
**Werkwijze:** Firefox → Responsive Design Mode (**Ctrl + Shift + M**) → 390 px breed → Home → menu → **Catalogus** → **Half-Life: Alyx**.

| Stap | Verwacht | Werkelijk |
| --- | --- | --- |
| Menu openen op gsm-breedte | knop "Menu" met daarin Catalogus | ✅ Catalogus staat in het uitklapmenu |
| Catalogus | lijst met drie games, geen horizontaal scrollen | ✅ alleen verticaal scrollen |
| Detailpagina Half-Life: Alyx | genre, platform, score en comfort leesbaar onder de tekst | ✅ alles leesbaar |

## 9. Antwoord op de bezoekersvraag

> *"Welke shooter scoort het hoogst, en hoe intens speelt hij?"*

In het termarchief **Shooter** staan Pavlov en Half-Life: Alyx. Op hun detailpagina's zie je:
- **Half-Life: Alyx:** score **9.5/10**, comfort **Gemiddeld**
- **Pavlov:** score **7.5/10**, comfort **Intens**

**Antwoord:** Half-Life: Alyx is de best scorende shooter, en ook de minst intense van de twee. Blade & Sorcery (8.5) scoort hoger dan Pavlov, maar telt niet mee, want het is geen shooter.

Let op: door fout 2 toont de site op dit moment 10/10 en 8/10. Het antwoord blijft hetzelfde, want de rangorde verandert niet, maar het verschil lijkt op de site groter dan het is.
