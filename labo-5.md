# Labo 5 — Bewijs dat je site herstelbaar is

**Platform:** VR Verdict — reviews en catalogus van VR-games
**Testdatum:** 7 december 2026
**Uitgevoerd door:** Daan Lybaert
**Omgeving:** Windows-laptop met Docker Desktop. De laptop vervult de rol van de LXC.

| | URL |
| --- | --- |
| **Bron** | `http://localhost:8080` |
| **Herstelkopie** | `http://localhost:8081` |
| Gekozen fiche (bron) | `http://localhost:8080/game/beat-saber/` |
| Gekozen fiche (herstel) | `http://localhost:8081/game/beat-saber/` |

## 1. Opdracht en keuze van het herstelbewijs

Scenario: de oorspronkelijke installatie gaat verloren. We moeten één actuele catalogusfiche met afbeelding terughalen en bewijzen dat de belangrijkste bezoekersroute werkt, in een **apart Compose-project**, terwijl de bron bereikbaar blijft.

**Gekozen fiche: Beat Saber.** Ze bevat een eigen afbeelding, ingevulde Pods-velden, twee taxonomieën, en een goedgekeurde testreactie uit labo 4. Zo tonen we met één item inhoud, bestanden, velden én interactie aan.

**Referentie op de bron, vastgelegd vóór de back-up:**

| Kenmerk | Waarde op de bron |
| --- | --- |
| Post-ID | 153 |
| Samenvatting | *Blokken doorhakken op het ritme van de muziek met twee lichtzwaarden.* |
| Genre / Platform | Ritme / Meta Quest, PC VR |
| Score (veld) | **9.5/10** |
| Comfort (veld) | Gemiddeld |
| Review (optioneel veld) | leeg: *"Nog geen review beschikbaar."* |
| Afbeelding | `wp-content/uploads/2026/12/lookaside.fbsbx_-1200x675.webp` |
| Reactie | *Jonas Test*, 2 december 2026 om 08:50, goedgekeurd: *"Leuke game, vooral op Expert+ word je echt moe!"* |

## 2. Opslagkaart: waar staat wat?

| Onderdeel | Oorspronkelijke locatie | Kopie of versie in de herstelset | Afgeschermd? |
| --- | --- | --- | --- |
| **Inhoud**: games, reviews, pagina's, reacties, gebruikers, menu's, instellingen, Extra CSS, Pods-configuratie en Pods Template | MariaDB-database `wordpress` in het volume **`wordpressproject_db_data`** (`/var/lib/mysql`) | `db.sql` (via `mariadb-dump`) | **Ja**: bevat e-mailadressen en wachtwoord-hashes van gebruikers en e-mailadressen van reageerders |
| **Bestanden**: uploads (`wp-content/uploads`), thema (Twenty Twenty), plugin (Pods), WordPress-kern, `wp-config.php` | volume **`wordpressproject_wp_data`** (`/var/www/html`) | `wp-files.tar.gz` | **Ja**: `wp-config.php` bevat de geheime sleutels (salts) van de site. Voor deze testomgeving aanvaardbaar in de repository, zie hieronder. |
| **Eigen code / configuratie**: `docker-compose.yaml`, `.gitignore`, `.env.example` | projectmap `...\OneDrive\Documenten\AppDev\wordpressProject`, gepusht naar GitHub: `https://github.com/projectredcoder/vr-verdict` | Git-commit **`4198b4b`** (`4198b4b5312a39bf67d2edb00c3f271b52a768da`) | Nee, er staan geen geheimen in |
| **Geheimen**: ingevulde `.env` (databasewachtwoorden) | projectmap (niet in Git) | **niet** in de herstelset; apart bewaard [INVULLEN: bv. wachtwoordbeheerder] | **Ja** |
| **Docker-images** | Docker Hub | `wordpress:php8.3-apache` (image-ID `344ca7cf3566`), `mariadb:11.4` (image-ID `a8992b5e5404`) | Nee |
| **Integriteit** | — | `SHA256SUMS.csv` met de SHA-256 van `db.sql` en `wp-files.tar.gz` | Nee |

**Bind mounts**
- **Bron:** geen. Alle gegevens zitten in **named volumes**.
- **Herstelkopie:** één read-only bind mount: `./backup/db.sql` → `/docker-entrypoint-initdb.d/01-db.sql`. MariaDB importeert dat bestand automatisch bij de eerste start met een leeg volume.

**Eigen code:** de site gebruikt geen eigen thema of plugin. Alle maatwerk is **configuratie**: het compose-bestand (in Git), plus Extra CSS, Pods-instellingen en de Pods Template, die in de **database** staan en dus in `db.sql` zitten.

**De herstelset bestaat uit:** `db.sql` + `wp-files.tar.gz` + `SHA256SUMS.csv` + Git-commit `4198b4b` + de image-tags hierboven + de waarden van `.env` (apart en afgeschermd).

**Gegevens bewust buiten Git:** `.env` (zie `.gitignore`). Controle: `git status` toonde `.env` niet, ook niet onder *Untracked files*.

**Aanpassing na het labo:** tijdens het labo stonden ook `backup/`, `*.sql` en `*.tar.gz` in `.gitignore`. Op vraag van de docent staat de back-up van 7 december 2026 nu wél in de (publieke) repository, in `backup/2026-12-07/`, zodat de docent de site kan herbouwen. Dat is aanvaardbaar omdat dit een **testomgeving** is: alle accounts gebruiken het testwachtwoord van het vak en **fictieve e-mailadressen** (`admin@admin.com`, `…@example.com`), en de site draait alleen lokaal. Bij een echte site met echte gebruikers zou een back-up **nooit** in een repository komen. De ingevulde `.env` blijft ook nu buiten Git.

**Vaststelling:** de projectmap staat in OneDrive, dus de ingevulde `.env` wordt automatisch naar de (privé) OneDrive gesynchroniseerd. Daarom maakten we de back-up bewust **buiten** OneDrive (zie stap 2), zodat er niets ongecontroleerd naar de cloud gaat.

## 3. Back-up maken

### Stap 1 — Versies vastleggen
In PowerShell, in de projectmap:
```powershell
docker system df          # schijfruimte: volumes samen 327.9 MB
docker compose images     # wordpress:php8.3-apache (344ca7cf3566), mariadb:11.4 (a8992b5e5404)
docker volume ls          # wordpressproject_db_data, wordpressproject_wp_data
```
Git was nog niet geïnstalleerd en de projectmap was nog geen repository. **Opgelost met:**
```powershell
winget install --id Git.Git -e
git config --global user.name "Daan Lybaert"
git config --global user.email "daan.lybaert@student.vives.be"
git init
git add docker-compose.yaml .gitignore
git commit -m "Compose-configuratie VR Verdict"      # cd66715
git add .env.example
git commit -m "Voorbeeld van .env"                   # 4198b4b
git rev-parse HEAD                                    # 4198b4b5312a39bf67d2edb00c3f271b52a768da
```
Daarna gepusht naar GitHub, zodat ook de code buiten de laptop bewaard wordt:
```powershell
git branch -M main
git remote add origin https://github.com/projectredcoder/vr-verdict.git
git push -u origin main
```
**Controle:** op GitHub staan alleen `docker-compose.yaml`, `.gitignore` en `.env.example`, met 2 commits (laatste: `4198b4b`). De `.env` en de back-upbestanden staan er **niet** op.

Een eerste commit mislukte met *"Author identity unknown"*, omdat `user.name` per ongeluk twee keer was ingesteld en `user.email` ontbrak. Na het correct instellen van beide lukte de commit.

### Stap 2 — Database en bestanden kopiëren
De back-up komt in een map **buiten OneDrive**, zodat we zelf bepalen wanneer en waarheen er gekopieerd wordt.
```powershell
$bk = "C:\wp-backup\2026-12-07"
New-Item -ItemType Directory -Force $bk

# WordPress kort stoppen, zodat database en bestanden zeker bij elkaar passen
docker compose stop wordpress

# Consistente databasekopie (in de container gemaakt, dan gekopieerd)
docker compose exec -T db sh -c 'mariadb-dump -u root -p"$MARIADB_ROOT_PASSWORD" --single-transaction "$MARIADB_DATABASE" > /tmp/db.sql'
docker compose cp db:/tmp/db.sql "$bk\db.sql"

# Alle WordPress-bestanden uit het volume
docker run --rm --entrypoint tar -v wordpressproject_wp_data:/data:ro -v "${bk}:/backup" wordpress:php8.3-apache czf /backup/wp-files.tar.gz -C /data .

docker compose start wordpress
```

**Waarom zo:**
- `--single-transaction` geeft een consistente momentopname van de database. Door WordPress even te stoppen, kan er tijdens de back-up ook geen nieuwe upload of reactie bijkomen, zodat database en bestanden bij elkaar passen.
- De dump wordt **in de container** naar een bestand geschreven en daarna gekopieerd. Een rechtstreekse omleiding (`>`) in Windows PowerShell zou de dump in een andere tekstcodering opslaan, en die is dan niet meer bruikbaar.
- Het wachtwoord staat niet in het commando: de container leest het uit zijn eigen omgevingsvariabele.

**Controle:**
```powershell
Get-ChildItem $bk
Get-Content "$bk\db.sql" -TotalCount 5
```
```
db.sql            1 603 913 bytes  (± 1,6 MB)
wp-files.tar.gz  57 418 245 bytes  (± 57,4 MB)

/*M!999999\- enable the sandbox mode */
-- MariaDB dump 10.19-11.4.13-MariaDB, for debian-linux-gnu (x86_64)
-- Host: localhost    Database: wordpress
```
Beide bestanden zijn niet leeg, en de dump begint met de verwachte kop van `mariadb-dump` voor de database `wordpress`. De eerste regel (*sandbox mode*) is standaard bij recente MariaDB-versies; omdat het herstel ook `mariadb:11.4` gebruikt, is dat geen probleem.

Na `docker compose start wordpress` startte de bron opnieuw (*Container wordpressproject-wordpress-1 Started*), en de site op 8080 was weer bereikbaar.

### Stap 3 — Checksums
```powershell
Get-FileHash "$bk\db.sql", "$bk\wp-files.tar.gz" -Algorithm SHA256 |
  Select-Object Hash, @{n='File';e={Split-Path $_.Path -Leaf}} |
  Export-Csv "$bk\SHA256SUMS.csv" -NoTypeInformation
Get-Content "$bk\SHA256SUMS.csv"
```
```
"Hash","File"
"FA2563698146EFDC656AC96A33F59D97D41DBD726164F53A0E90C0A1943C3072","db.sql"
"914280217B72CE73AACEB6A1E6B40C8872064CE6611EF6817F9B4D9873AE61C7","wp-files.tar.gz"
```

## 4. Afgeschermde kopie buiten de laptop

### Stap 4 — Kopiëren naar OneDrive
```powershell
$kopie = "$env:OneDrive\AppDev-backups\2026-12-07"
New-Item -ItemType Directory -Force $kopie
Copy-Item "$bk\*" $kopie
```
`$env:OneDrive` verwijst op deze laptop naar de **OneDrive van het schoolaccount**: `C:\Users\proje\OneDrive - Hogeschool VIVES\AppDev-backups\2026-12-07`. Die map synchroniseert naar de cloud van Microsoft 365, dus **buiten de laptop**. Gaat de laptop verloren, dan blijft de kopie bestaan.

```
Directory: C:\Users\proje\OneDrive - Hogeschool VIVES\AppDev-backups\2026-12-07
db.sql            1603913
SHA256SUMS.csv        178
wp-files.tar.gz  57418245
```

**Afscherming:**
- De map staat in de **school-OneDrive** (Hogeschool VIVES) van de student. Ze is niet gedeeld, en alleen bereikbaar na aanmelding met het schoolaccount. Let op: de **projectmap** staat in een **andere**, persoonlijke OneDrive (`C:\Users\proje\OneDrive`), dus back-up en project staan niet in dezelfde opslag.
- Tijdens het labo stond de back-up **niet in Git** (`.gitignore`). Na het labo is ze op vraag van de docent toegevoegd aan de repository (zie de opmerking bij de opslagkaart).
- De ingevulde `.env` zit **niet** in de back-upmap. De wachtwoorden worden apart bewaard [INVULLEN: bv. in een wachtwoordbeheerder].

### Stap 5 — Integriteitscontrole op de kopie
```powershell
foreach ($e in Import-Csv "$kopie\SHA256SUMS.csv") {
  $h = (Get-FileHash "$kopie\$($e.File)" -Algorithm SHA256).Hash
  "$($e.File): " + $(if ($h -eq $e.Hash) {'OK'} else {'AFWIJKING'})
}
```
```
db.sql: OK
wp-files.tar.gz: OK
```

**Wat deze controle wel en niet bewijst:** gelijke hashes tonen dat de bestanden in OneDrive **bit voor bit gelijk** zijn aan de originele back-up, dus niet beschadigd of half gekopieerd. Dat ze ook **bruikbaar** zijn, bewijst een aparte controle: het **herstel** in stap 6–8 gebeurt met de bestanden **uit OneDrive**, niet met die uit `C:\wp-backup`.

## 5. Terugzetten in een apart Compose-project

### Stap 6 — Herstelmap voorbereiden
```powershell
New-Item -ItemType Directory -Force C:\wp-herstel\backup
cd C:\wp-herstel
$kopie = "$env:OneDrive\AppDev-backups\2026-12-07"      # = C:\Users\proje\OneDrive - Hogeschool VIVES\...
Copy-Item "$kopie\db.sql", "$kopie\wp-files.tar.gz", "$kopie\SHA256SUMS.csv" .\backup\
Copy-Item "C:\Users\proje\OneDrive\Documenten\AppDev\wordpressProject\.env" .\.env
```
In `C:\wp-herstel` staat een eigen `docker-compose.yaml`, gebaseerd op het compose-bestand uit commit `4198b4b`, met deze verschillen:

| | Bron | Herstelkopie |
| --- | --- | --- |
| Projectnaam | `wordpressproject` (mapnaam) | `vrverdict-herstel` (`name:` in compose) |
| Webpoort | `8080:80` | `8081:80` |
| Volumes | `wordpressproject_db_data`, `wordpressproject_wp_data` | `vrverdict-herstel_db_data`, `vrverdict-herstel_wp_data` |
| Database | eigen MariaDB-container | eigen MariaDB-container, gevuld uit `db.sql` |
| Netwerk | `wordpressproject_default` | `vrverdict-herstel_default` |
| Extra | — | bind mount `db.sql` (read-only); hulpdienst `wpcli` (alleen op aanvraag) |

De herstelkopie gebruikt dezelfde waarden uit `.env` als de bron. Dat is nodig, omdat de gebruiker en het wachtwoord van de database in `db.sql` en `wp-config.php` daarop afgestemd zijn. De databases zelf zijn wel volledig gescheiden.

### Stap 7 — Bestanden terugzetten en starten
```powershell
docker compose create
docker run --rm --entrypoint tar -v vrverdict-herstel_wp_data:/data -v "${PWD}\backup:/backup:ro" wordpress:php8.3-apache xzf /backup/wp-files.tar.gz -C /data
docker compose up -d
docker compose ps
docker compose logs db --tail 20
```
```
✔ Network vrverdict-herstel_default       Created
✔ Volume vrverdict-herstel_db_data        Created
✔ Volume vrverdict-herstel_wp_data        Created
✔ Container vrverdict-herstel-db-1        Created
✔ Container vrverdict-herstel-wordpress-1 Created

NAME                            IMAGE                     STATUS   PORTS
vrverdict-herstel-db-1          mariadb:11.4              Up       3306/tcp
vrverdict-herstel-wordpress-1   wordpress:php8.3-apache   Up       0.0.0.0:8081->80/tcp

[Entrypoint]: /usr/local/bin/docker-entrypoint.sh: running /docker-entrypoint-initdb.d/01-db.sql
mariadbd: ready for connections.
```
- Compose maakte een **eigen netwerk, eigen volumes en eigen containers** onder de projectnaam `vrverdict-herstel`.
- WordPress luistert op **8081**. Bij de database staat `3306/tcp` **zonder** `0.0.0.0:`, dus die poort is niet gepubliceerd.
- De log van MariaDB toont dat `01-db.sql` uit de back-up werd uitgevoerd bij de eerste start. De databasekopie is dus ingeladen in de **nieuwe** database van de herstelkopie.

Daarna toonde `http://localhost:8081` de volledige site VR Verdict.

### Stap 8 — Oude URL's in de inhoud vervangen
Dankzij `WP_HOME` en `WP_SITEURL` op basis van `HTTP_HOST` (uit labo 1) gebruikt de herstelkopie automatisch `localhost:8081` voor menu's, permalinks en afbeeldingen. Links die **letterlijk in de inhoud** zijn opgeslagen, wijzen echter nog naar de bron.

**Eerste poging met WP-CLI mislukt:** `docker compose run --rm wpcli search-replace …` faalde, omdat Docker het image `wordpress:cli-php8.3` niet kon downloaden (*failed to fetch anonymous token … EOF*, hetzelfde netwerkprobleem als bij `alpine`). Daarom deden we het rechtstreeks in de database van de herstelkopie, met de MariaDB-container die al draaide. Daarvoor was geen internet nodig.

**a) Eerst kijken waar het oude adres staat.** De SQL schreven we naar een bestand, kopieerden we in de container en voerden we daar uit, zodat PowerShell de aanhalingstekens niet kon verminken:
```powershell
# check-urls.sql
SELECT ID, post_type, post_title FROM wp_posts WHERE post_content LIKE '%localhost:8080%';
SELECT COUNT(*) AS aantal_postmeta FROM wp_postmeta WHERE meta_value LIKE '%localhost:8080%';
SELECT option_name FROM wp_options WHERE option_value LIKE '%localhost:8080%';

docker compose cp check-urls.sql db:/tmp/check-urls.sql
docker compose exec -T db sh -c 'mariadb -u root -p"$MARIADB_ROOT_PASSWORD" "$MARIADB_DATABASE" < /tmp/check-urls.sql'
```
**Resultaat:** **22 rijen** in `wp_posts` bevatten `localhost:8080`: de pagina's Home (*VR Verdict*) en About, beide reviews, het navigatiemenu, het gesynchroniseerde patroon *Hoe we scoren*, enkele bijgesneden afbeeldingen en revisies. `wp_postmeta`: 0. `wp_options`: `siteurl` en `home`.

Zonder aanpassing zouden die links een bezoeker van de herstelkopie **terugsturen naar de bron**.

**b) Vervangen.** `http://localhost:8080` en `http://localhost:8081` zijn **even lang**, zodat ook gegevens waarin WordPress de lengte bijhoudt (geserialiseerde waarden) niet beschadigd raken.
```sql
-- fix-urls.sql
UPDATE wp_posts   SET post_content = REPLACE(post_content, 'http://localhost:8080', 'http://localhost:8081') WHERE post_content LIKE '%localhost:8080%';
UPDATE wp_posts   SET post_excerpt = REPLACE(post_excerpt, 'http://localhost:8080', 'http://localhost:8081') WHERE post_excerpt LIKE '%localhost:8080%';
UPDATE wp_options SET option_value = REPLACE(option_value, 'http://localhost:8080', 'http://localhost:8081') WHERE option_name IN ('siteurl','home');
```
**Controle:** `nog_met_8080 = 0`; `home` en `siteurl` = `http://localhost:8081`.

**c) Het oude IP-adres.** Er bleven **3 rijen** over met `http://192.168.0.226:8080`, van de periode in labo 1 toen de site via het IP-adres werd beheerd. Dat adres heeft een **andere lengte**. In `post_content` is dat geen probleem (gewone tekst, geen opgeslagen lengte); in instellingen en metagegevens wel. Daarom eerst gecontroleerd, en alleen `post_content` aangepast:
```sql
-- fix-ip.sql
UPDATE wp_posts SET post_content = REPLACE(post_content, 'http://192.168.0.226:8080', 'http://localhost:8081') WHERE post_content LIKE '%192.168.0.226:8080%';
```
**Controle:** `nog_met_ip = 0`, `ip_in_postmeta = 0`, `ip_in_options = 0`.

**Vaststelling:** die 3 rijen waren **oude revisies van "Episode 1 — The Hidden Room"**, de testpost uit labo 1, die nergens meer op de site zichtbaar was. Een back-up bevat dus ook vergeten gegevens. Dat is een reden om de inhoud van een back-up als vertrouwelijk te behandelen, en om oude revisies af en toe op te ruimen.

Deze aanpassingen gebeurden **alleen in de database van de herstelkopie** (`vrverdict-herstel_db_data`); de bron bleef ongewijzigd.

## 6. Controles

### Kopie buiten de laptop

| Verwacht | Werkelijk |
| --- | --- |
| `db.sql`, `wp-files.tar.gz` en `SHA256SUMS.csv` staan in `OneDrive\AppDev-backups\2026-12-07` | ✅ alle drie aanwezig, met dezelfde grootte als het origineel |
| integriteitscontrole: twee keer **OK** | ✅ `db.sql: OK`, `wp-files.tar.gz: OK` |
| bruikbaarheid: herstel met de OneDrive-bestanden lukt | ✅ de herstelkopie werd volledig opgebouwd met `db.sql` en `wp-files.tar.gz` uit OneDrive en werkt op 8081 |

### Inhoud en bestanden
Beat Saber op bron en herstelkopie:

| Kenmerk | Bron (8080) | Herstel (8081) |
| --- | --- | --- |
| Titel | Beat Saber | ✅ Beat Saber |
| Score (veld) | 9.5/10 | ✅ 9.5/10 |
| Comfort (veld) | Gemiddeld | ✅ Gemiddeld |
| Afbeelding zichtbaar | ✅ | ✅ |
| SHA-256 van `lookaside.fbsbx_-1200x675.webp` | `9dcf77557db291b1fe0e54d6f442622d4375cc58b9e38a469bd2dc2b8e2ec112` | `9dcf77557db291b1fe0e54d6f442622d4375cc58b9e38a469bd2dc2b8e2ec112` |

Commando voor de hash van het beeldbestand, in beide projectmappen:
```powershell
docker compose exec wordpress sha256sum wp-content/uploads/2026/12/lookaside.fbsbx_-1200x675.webp
```
**Verwacht:** twee identieke hashes. **Werkelijk:** ✅ identiek. Het beeldbestand is bit voor bit hetzelfde als op de bron; het kwam uit `wp-files.tar.gz` in OneDrive.

### Werkende herstel-URL
In een privévenster, zodat de sessies van bron en herstel niet door elkaar lopen.

| Stap | Verwacht | Werkelijk |
| --- | --- | --- |
| `http://localhost:8081/wp-admin` | aanmeldscherm; aanmelden met een bestaand account van de bron lukt | ✅ aangemeld; de accounts zaten in de databasekopie |
| Home → **Vind een game** | URL blijft `localhost:8081/vind-een-game/` | ✅ |
| Dropdown **Meta Quest** | `localhost:8081/platform/meta-quest/` met Beat Saber in de lijst | ✅ |
| Klik op **Beat Saber** | `localhost:8081/game/beat-saber/` | ✅ |
| Geen redirect naar 8080 | nergens in de route verschijnt `:8080` in de adresbalk | ✅ alle links en redirects bleven op 8081, ook de knop op Home en het menu |

Zonder stap 8 zou dit niet gelukt zijn: 22 rijen in de inhoud (o.a. Home, About, het menu en het patroon *Hoe we scoren*) verwezen nog rechtstreeks naar `localhost:8080`.

### Gescheiden omgevingen
**Testwijziging op de herstelkopie:** sitetitel aangepast via Settings → General naar **"VR Verdict (Herstel)"**.

| | Verwacht | Werkelijk |
| --- | --- | --- |
| Herstel (8081) | wijziging zichtbaar | ✅ tabblad toont **VR Verdict (Herstel)** |
| Bron (8080) | ongewijzigd, nog "VR Verdict" | ✅ tabblad toont **VR Verdict**; de bron bleef de hele tijd bereikbaar |

**Waarom ze gescheiden zijn:** elk project heeft eigen containers, een eigen netwerk en eigen volumes. De herstelkopie schrijft naar `vrverdict-herstel_db_data`, de bron naar `wordpressproject_db_data`.

## 7. Beveiligingsmaatregel

- **Risico:** iemand op hetzelfde netwerk (bv. het schoolnetwerk) maakt rechtstreeks verbinding met de database en probeert wachtwoorden te raden of gegevens uit te lezen, buiten WordPress om.
- **Maatregel:** MariaDB heeft in de bron **en** in de herstelkopie **geen gepubliceerde poort**. De database is alleen bereikbaar voor de WordPress-container, via het interne Compose-netwerk.
- **Bewijs:**
```powershell
docker compose ps                          # bij db staat geen poortkoppeling
Test-NetConnection localhost -Port 3306
Test-NetConnection localhost -Port 8080    # ter vergelijking
```

| Test | Verwacht | Werkelijk |
| --- | --- | --- |
| poort 3306 | `TcpTestSucceeded : False` | ✅ `TCP connect to (127.0.0.1 : 3306) failed` → `TcpTestSucceeded : False` |
| poort 8080 | `TcpTestSucceeded : True` | ✅ `TcpTestSucceeded : True` |

Ook `docker compose ps` van de herstelkopie toont bij de database alleen `3306/tcp` (intern), terwijl WordPress `0.0.0.0:8081->80/tcp` heeft. De databank is dus alleen via WordPress bereikbaar; een aanvaller op het netwerk kan er niet rechtstreeks mee verbinden.

## 8. Extra uitdaging: de testreactie als herstelbewijs

| | Verwacht | Werkelijk |
| --- | --- | --- |
| Publiek, op `localhost:8081/game/beat-saber/` | reactie van *Jonas Test* zichtbaar, "One reply on Beat Saber" | [INVULLEN] |
| Beheer, Comments op de herstelkopie | reactie staat als **Approved** | [INVULLEN] |

Dat de reactie ook in de herstelkopie goedgekeurd is, bewijst dat niet alleen de inhoud maar ook de **moderatiestatus** in de back-up zat.

## 9. Afwijkingen en oplossingen

| Probleem | Oplossing |
| --- | --- |
| Git niet geïnstalleerd, geen repository | Git geïnstalleerd met `winget`, repository aangemaakt, compose-bestand gecommit |
| Commit mislukte: *Author identity unknown* | `user.name` en `user.email` correct ingesteld |
| `.gitignore` bestond nog niet; `.env` zou in Git kunnen komen | `.gitignore` aangemaakt met `.env`, `backup/`, `*.sql`, `*.tar.gz` |
| Projectmap staat in OneDrive: een back-up daarin zou ongecontroleerd syncen | Back-up en herstelproject buiten OneDrive (`C:\wp-backup`, `C:\wp-herstel`); bewuste kopie naar `OneDrive\AppDev-backups` |
| Bestandskopie mislukte: Docker kon het hulp-image `alpine` niet downloaden (*failed to fetch anonymous token … EOF*) | `tar` uit het al aanwezige image `wordpress:php8.3-apache` gebruikt (`--entrypoint tar`); zo is voor back-up en herstel geen internet nodig |
| WP-CLI-image kon niet gedownload worden (zelfde netwerkfout) | URL's vervangen met SQL in de bestaande MariaDB-container (stap 8) |
| 22 rijen met links naar `localhost:8080`, 3 met het oude IP-adres | Vervangen en gecontroleerd tot 0 treffers; rekening gehouden met de lengte van geserialiseerde gegevens |

## 10. De procedure herhalen
Iemand met toegang tot de OneDrive-map, de GitHub-repository en de waarden van `.env` kan de site herstellen met de stappen 6 tot 8:
1. `db.sql` en `wp-files.tar.gz` uit `OneDrive\AppDev-backups\<datum>` halen en controleren met `SHA256SUMS.csv`;
2. het compose-bestand uit Git-commit `4198b4b` nemen, met een eigen projectnaam en poort;
3. een `.env` aanmaken met de bewaarde waarden;
4. `docker compose create` → bestanden terugzetten → `docker compose up -d` → oude URL's vervangen met `check-urls.sql`, `fix-urls.sql` en `fix-ip.sql` (stap 8). Kies bij een andere poort een vervangadres van **dezelfde lengte**, of beperk de vervanging tot `post_content`.
