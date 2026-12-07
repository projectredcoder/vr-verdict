# Labo 1 — WordPress op je eigen server

> **Opmerking bij dit verslag:** labo 1 werd uitgevoerd met een eerste versie van het platform (*SLDb*). Bij de start van labo 2 werd de site met `docker compose down -v` volledig opnieuw opgezet als **VR Verdict**. De Docker-opstelling (services, volumes, poort 8080, `WORDPRESS_CONFIG_EXTRA`) bleef dezelfde.

**Student:** [naam]
**Datum:** 23/11/2026
**Testtoestel (tweede toestel):** [gsm-model], browser in privémodus, op hetzelfde wifi-netwerk als de laptop

## 1. Omgeving

| Onderdeel | Waarde |
| --- | --- |
| Host | Eigen Windows-laptop met Docker Desktop (vervult de rol van de LXC) |
| Projectmap | `Documents\AppDev\wordpressProject` |
| Compose-project | `wordpressproject` |
| Services | `wordpress` (image `wordpress:php8.3-apache`) en `db` (image `mariadb:11.4`) |
| Volumes | `db_data` → `/var/lib/mysql`, `wp_data` → `/var/www/html` |
| Gepubliceerde poort | alleen `wordpress`: `8080:80` |
| Adres van de site | `http://192.168.0.226:8080` |
| WordPress | versie 7.1.5, thema Twenty Twenty-Five |
| Testbeheerder | `student` |

**Afwijking van de opdracht:** in onze les werken we niet op een LXC maar op onze eigen laptop met Docker Desktop. De laptop speelt de rol van de server en is via zijn IP-adres op het wifi-netwerk bereikbaar. Dat adres vond ik met `ipconfig` (IPv4-adres van de Wi-Fi-adapter). De uitrol beheerde ik niet via SSH, maar via PowerShell op de laptop zelf.

## 2. Mijn platform: SLDb

**SLDb — Signal Lost Database** is een IMDb-achtige databank rond *Signal Lost Files*, een found-footage-mysterieserie op YouTube. Elke aflevering krijgt een fiche met synopsis, afleveringsinfo, cast, trivia en thumbnail. De hoofdpagina toont automatisch de nieuwste afleveringen.

- **Sitetitel:** SLDb — Signal Lost Database
- **Slogan:** *Every episode. Every file. Every 03:12.*
- **Testbericht:** *Episode 1 — The Hidden Room* (categorie *Season 1*)
- **Testafbeelding:** de thumbnail van aflevering 1. Ik herken ze meteen aan het rode "Please don't leave." op een computerscherm.

## 3. Schema

```mermaid
flowchart LR
    G["Gsm (tweede toestel)<br/>browser"] -->|"http://192.168.0.226:8080"| P
    subgraph L["Laptop — Docker Desktop"]
        P["Poort 8080 van de laptop"] -->|"8080 → 80"| W["service wordpress<br/>Apache + PHP, poort 80"]
        W -->|"db:3306<br/>intern netwerk wordpressproject_default"| D["service db<br/>MariaDB, poort 3306<br/>(niet gepubliceerd)"]
        W --- V1[("volume wp_data<br/>/var/www/html<br/>WordPress-bestanden + wp-content/uploads")]
        D --- V2[("volume db_data<br/>/var/lib/mysql<br/>berichten, pagina's, gebruikers, instellingen")]
    end
```

In tekstvorm:

```
[gsm] --http :8080--> [laptop:8080] --> [wordpress:80] --db:3306 (intern)--> [db:3306]
                                              |                                   |
                                        (wp_data)                            (db_data)
```

## 4. Stappen

### Stap 1 — Configuratie schrijven
**Waar:** in de projectmap op de laptop.

`docker-compose.yaml`:

```yaml
services:
  db:
    image: mariadb:11.4
    restart: unless-stopped
    environment:
      MARIADB_DATABASE: ${DB_NAME}
      MARIADB_USER: ${DB_USER}
      MARIADB_PASSWORD: ${DB_PASSWORD}
      MARIADB_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql

  wordpress:
    image: wordpress:php8.3-apache
    restart: unless-stopped
    depends_on:
      - db
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_NAME: ${DB_NAME}
      WORDPRESS_DB_USER: ${DB_USER}
      WORDPRESS_DB_PASSWORD: ${DB_PASSWORD}
      WORDPRESS_CONFIG_EXTRA: |
        define('WP_HOME', 'http://' . $$_SERVER['HTTP_HOST']);
        define('WP_SITEURL', 'http://' . $$_SERVER['HTTP_HOST']);
    volumes:
      - wp_data:/var/www/html

volumes:
  db_data:
  wp_data:
```

- De geheimen staan in `.env`, die Compose automatisch inleest. In Git staat alleen `.env.example` met voorbeeldwaarden:
  ```
  DB_NAME=wordpress
  DB_USER=wpuser
  DB_PASSWORD=verander-mij
  DB_ROOT_PASSWORD=verander-mij-ook
  ```
- `.gitignore` bevat `.env`.
- `db` heeft bewust geen `ports:`, zodat MariaDB alleen intern bereikbaar is.

**Hoe ik wist dat het lukte:** `git status` toont `.env` niet, `.env.example` wel.

### Stap 2 — Containers starten
**Waar:** PowerShell in de projectmap.

```powershell
docker compose up -d
docker compose ps
```

**Hoe ik wist dat het lukte:** Docker Desktop toont de groep `wordpressproject` met `wordpress-1` (image `wordpress:php8.3-apache`, poort `8080:80`) en `db-1` (image `mariadb:11.4`, geen poort). Beide containers draaien.

### Stap 3 — WordPress installeren
**Waar:** browser op de laptop, `http://localhost:8080`.

Ik doorliep de installatiewizard en maakte de testbeheerder `student` aan.

**Hoe ik wist dat het lukte:** ik kon aanmelden op `/wp-admin` en zag het dashboard ("Welcome to WordPress!", versie 7.1.5).

### Stap 4 — Bereikbaarheid vanaf de gsm
**Waar:** gsm op hetzelfde wifi-netwerk.

Ik zocht het IP van de laptop met `ipconfig` en opende `http://192.168.0.226:8080` op de gsm.

**Hoe ik wist dat het lukte:** de homepage laadde op de gsm. Het beheer werkte toen nog niet via het IP-adres (zie fout 1).

### Stap 5 — Site opbouwen
**Waar:** `http://192.168.0.226:8080/wp-admin`, alles in de blokeditor.

1. **Instellingen → Algemeen:** sitetitel en slogan ingesteld.
2. **Instellingen → Permalinks:** *Berichtnaam* gekozen, voor leesbare URL's.
3. **Voorbeeldinhoud verwijderd:** het bericht "Hello world!" en de "Sample Page" naar de prullenbak.
4. **Uiterlijk:** Twenty Twenty-Five met een donkere stijl. Header en footer opgekuist via *Weergave → Editor → Patronen*: de voorbeeldlinks (Blog, Events, About, Shop) verwijderd.
5. **Testbericht** *Episode 1 — The Hidden Room*, met daarin:
   - een korte synopsis;
   - een tabel *Episode info* (S01E01, duur 1:41, genre, locatie);
   - een lijst *Cast* (Lucy, Sam, ECHO) en *Trivia*;
   - de thumbnail als **uitgelichte afbeelding**;
   - de categorie *Season 1*.
6. **Pagina "Home"** met een intro, een **querylus** "Latest episodes" die automatisch alle berichten als kaarten met thumbnail toont, en de template *Page No Title*.
7. **Instellingen → Lezen:** *Een statische pagina*, met als homepage **Home**.

**Hoe ik wist dat het lukte:** op `http://192.168.0.226:8080` verschijnt de pagina Home met de kaart van aflevering 1. Een klik op de kaart opent de volledige fiche met de thumbnail.

## 5. Fouten onderzocht en opgelost

### Fout 1 — Beheer niet bereikbaar via het IP-adres
**Probleem:** de site was bereikbaar via `http://192.168.0.226:8080`, maar via `/wp-admin` kon ik niet aanmelden.

**Onderzoek:** het adres in de browser veranderde naar `localhost:8080/...`. Ik had WordPress geïnstalleerd via `http://localhost:8080`, en WordPress bewaart dat adres als `siteurl` en `home` in de databank. Daarom stuurt WordPress na de installatie elke aanvraag voor het beheer door naar `localhost`. Op een ander toestel verwijst `localhost` naar dat toestel zelf.

**Oplossing:** in `docker-compose.yaml` voegde ik `WORDPRESS_CONFIG_EXTRA` toe met `WP_HOME` en `WP_SITEURL` op basis van `$_SERVER['HTTP_HOST']`. Zo gebruikt WordPress altijd het adres waarmee je binnenkomt, dus `localhost` en het IP werken allebei. Het dubbele `$$` is nodig omdat Compose een enkele `$` als variabele ziet. Mijn eerste versie had een verkeerde inspringing: `WORDPRESS_CONFIG_EXTRA` moet op hetzelfde niveau staan als de andere variabelen, en de `define`-regels moeten verder inspringen. Die verbeterde ik eerst. Daarna paste ik de wijziging toe:

```powershell
docker compose up -d
```

Compose maakte alleen `wordpress-1` opnieuw aan. De inhoud bleef bewaard, want die staat in de volumes.

**Bewijs:** `http://192.168.0.226:8080/wp-admin` toont nu de aanmeldpagina met het IP-adres in de adresbalk, en ik kan aanmelden.

### Fout 2 — Querylus toonde "Home" in plaats van de afleveringen
**Probleem:** onder "Latest episodes" op de hoofdpagina stond de titel "Home" in plaats van aflevering 1.

**Oorzaak:** de querylus stond op *query van sjabloon overnemen*. Op een pagina neemt hij dan de pagina zelf als resultaat.

**Oplossing:** die optie uitgezet en het berichttype op **Bericht** gezet.

**Bewijs:** de kaart van aflevering 1 met thumbnail verschijnt op de hoofdpagina.

### Fout 3 — Startpagina toonde nog "Blog"
**Probleem:** na het maken van de pagina Home toonde `/` nog de standaardlijst "Blog".

**Oplossing:** onder *Instellingen → Lezen* de homepage op de statische pagina **Home** gezet.

### Fout 4 — Afbeelding twee keer zichtbaar in het bericht
**Probleem:** de thumbnail stond twee keer op de fiche van aflevering 1.

**Oorzaak:** ze zat in het bericht als Afbeelding-blok én als uitgelichte afbeelding, en die laatste plaatst het thema automatisch bovenaan.

**Oplossing:** het Afbeelding-blok uit de inhoud verwijderd. De uitgelichte afbeelding blijft, zodat de foto ook op de kaart op de hoofdpagina staat. Het blijft hetzelfde bestand in `wp-content/uploads`.

## 6. Controles

| Controle | Verwacht | Werkelijk |
| --- | --- | --- |
| Publieke toegang | Homepage en bericht openen op de gsm zonder aanmelden, beide via `http://192.168.0.226:8080` | Homepage en fiche van aflevering 1 laden op de gsm in een privétabblad, zonder aanmelden |
| Beheer | `student` kan aanmelden en ziet het bericht onder Berichten en de thumbnail onder Media | Aanmelden lukt via het IP, het bericht en de thumbnail zijn zichtbaar en bewerkbaar |
| Verbindingspad | Alleen `wordpress` heeft een poortkoppeling (`8080->80`). `db` heeft er geen en is alleen intern bereikbaar als `db:3306` | Docker Desktop en `docker compose ps` tonen alleen `8080:80` bij `wordpress-1`, geen poort bij `db-1` |
| Persistente opslag | Na heraanmaak andere container-ID's, maar bericht en afbeelding zijn er nog | Zie hieronder |

### Publieke toegang
- Homepage: `http://192.168.0.226:8080/`
- Bericht: `http://192.168.0.226:8080/episode-1-the-hidden-room/`

Beide adressen verwijzen naar de laptop op poort 8080.

### Beheer: wat ziet een bezoeker?
De beheerder ziet in het dashboard het bericht met bewerkopties, de status, de categorie en de mediabibliotheek met het originele bestand. Een bezoeker ziet alleen de gepubliceerde versie: de titel, de inhoud en de thumbnail via haar publieke URL onder `/wp-content/uploads/`. Hij ziet geen dashboard, geen concepten en geen bewerkknoppen. Opent hij `/wp-admin`, dan krijgt hij alleen de aanmeldpagina.

### Verbindingspad
```powershell
docker compose ps
docker compose port wordpress 80     # 0.0.0.0:8080
docker compose port db 3306          # geen koppeling
netstat -ano | findstr :8080         # de laptop luistert op 8080
netstat -ano | findstr :3306         # niets: MariaDB is niet gepubliceerd
docker compose exec wordpress getent hosts db   # intern IP van db
```

**Uitleg:**
- **Via de gepubliceerde webpoort:** gsm → laptop:8080 → container `wordpress`:80. Docker koppelt poort 8080 van de laptop aan poort 80 van de container (`8080:80`).
- **Intern:** `wordpress` → `db:3306`. Compose zet beide services in het netwerk `wordpressproject_default`. Daar is de servicenaam `db` via de ingebouwde DNS te vinden. Daarvoor hoeft geen poort gepubliceerd te worden.
- **Verschil:** `wordpress` heeft `ports: "8080:80"` en is dus van buitenaf bereikbaar. `db` heeft geen `ports:`, dus de databank is alleen bereikbaar voor containers in hetzelfde Compose-netwerk en niet vanaf de gsm of het netwerk.

### Persistente opslag
```powershell
docker compose ps -q > voor.txt
docker compose down            # zonder -v, volumes blijven bestaan
docker compose up -d
docker compose ps -q > na.txt
Compare-Object (gc voor.txt) (gc na.txt)
docker volume ls
```

**Resultaat:**
- `Compare-Object` toont dat beide container-ID's veranderd zijn. Het zijn dus echt nieuwe containers.
- `docker volume ls` toont nog `wordpressproject_db_data` en `wordpressproject_wp_data`.
- Op de gsm staan de titel en inhoud van *Episode 1 — The Hidden Room* er nog, en de thumbnail laadt nog.

**Uitleg:**
- De **titel en inhoud** van het bericht staan in de MariaDB-databank (tabel `wp_posts`). Die bestanden staan in het volume `db_data` (`/var/lib/mysql`), dus ze overleven de heraanmaak van `db`.
- Het **afbeeldingsbestand** staat in `wp-content/uploads` binnen `/var/www/html`, en dat is het volume `wp_data`. In de databank staat alleen een verwijzing naar het bestand. Zonder `wp_data` zou het bericht nog zichtbaar zijn, maar zou de afbeelding een 404 geven.
- Ook de configuratie van WordPress (`wp-config.php`) staat in `wp_data`.
- De containers zelf zijn vervangbaar, want alle blijvende gegevens zitten in de volumes.

## 7. Diagnosevraag

> De browser krijgt een antwoord van WordPress met de melding dat de databaseverbinding mislukt.

**Welke laag werkt al?** Het hele pad tot en met WordPress werkt: de browser bereikt de laptop op poort 8080, Docker stuurt het verkeer door naar `wordpress-1`, en Apache en PHP draaien en sturen een antwoord. Het probleem zit tussen `wordpress` en `db`.

**Wat controleer ik?**

1. **Draait de service `db`?**
   `docker compose ps db`, met als verwacht resultaat `db-1` met status `Up`. Daarna `docker compose logs db`, met als verwacht resultaat `ready for connections`. Staat `db-1` op `Exited`, dan ligt daar de oorzaak.

2. **Kan `wordpress` de databank vinden en kloppen de gegevens?**
   `docker compose exec wordpress getent hosts db`, met als verwacht resultaat een intern IP-adres in `wordpressproject_default`. Daarnaast controleer ik dat `WORDPRESS_DB_HOST` `db:3306` is en dat `WORDPRESS_DB_USER`, `WORDPRESS_DB_PASSWORD` en `WORDPRESS_DB_NAME` dezelfde waarden uit `.env` gebruiken als `MARIADB_USER`, `MARIADB_PASSWORD` en `MARIADB_DATABASE`. Let op: MariaDB stelt die gebruiker alleen in bij de eerste start met een leeg volume `db_data`. Wijzig je het wachtwoord in `.env` later, dan houdt de databank het oude wachtwoord en krijg je deze foutmelding.

**Nabootsen:** met `docker compose stop db` verschijnt "Error establishing a database connection" op de site. Na `docker compose start db` werkt de site weer.

## 8. Extra uitdaging: bericht of pagina

Op SLDb gebruik ik beide:

- **Bericht** — *Episode 1 — The Hidden Room*. Een bericht is gedateerd en chronologisch, heeft categorieën (*Season 1*) en verschijnt in de RSS-feed en in de querylus op de hoofdpagina. Ik kies voor een bericht bij elke nieuwe aflevering: afleveringen verschijnen na elkaar, en bezoekers willen de nieuwste bovenaan zien.
- **Pagina** — *Home*. Een pagina is statisch en tijdloos en verschijnt niet in de berichtenlijst. Ik kies voor een pagina bij vaste inhoud die niet "nieuw" wordt: de hoofdpagina, en later bv. een beschrijving van de serie of een overzicht van de personages.

Het verschil zie je op de site: het bericht verschijnt automatisch als kaart op de hoofdpagina, de pagina Home zelf niet.
