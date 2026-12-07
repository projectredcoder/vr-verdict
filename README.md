# VR Verdict

**VR Verdict** is een WordPress-platform met reviews en een catalogus van VR-games. Bezoekers vinden games per headset of genre, lezen de score en het comfortniveau, en kunnen een reactie achterlaten die eerst door de redactie wordt goedgekeurd.

| | |
| --- | --- |
| **Site** | `http://localhost:8080`, op een ander toestel in hetzelfde netwerk via `http://<IP-adres-computer>:8080` |
| **Beheer** | `http://localhost:8080/wp-admin` |
| **Repository** | https://github.com/projectredcoder/vr-verdict (publiek) |
| **Belangrijkste bezoekersroute** | Home → *Vind een game* → kies je headset → open een game |

---

## Snelstart op een nieuwe computer

Dit stappenplan zet de site op een computer die nog niets heeft. Getest op **Windows 11** met **PowerShell**.

### Wat je nodig hebt

| Wat | Waar je het krijgt |
| --- | --- |
| Windows 10/11 met virtualisatie aan in het BIOS | — |
| ± 3 GB vrije schijfruimte, poort **8080** vrij | — |
| **Back-upbestanden** `db.sql`, `wp-files.tar.gz`, `SHA256SUMS.csv` (alleen voor stap 6) | staan in deze repository, in `backup/2026-12-07/` |
| **Aanmeldgegevens** voor WordPress (alleen voor stap 6) | het testwachtwoord van het vak; vraag het aan de docent of de beheerder |

### Stap 1 — Docker Desktop installeren
```powershell
winget install --id Docker.DockerDesktop -e
```
Herstart de computer, open **Docker Desktop** en wacht tot onderaan *Engine running* staat. Vraagt Docker om **WSL 2** te installeren of bij te werken, volg dan de melding.

**Controle:**
```powershell
docker --version
docker compose version
```

### Stap 2 — Git installeren
```powershell
winget install --id Git.Git -e
```
Sluit PowerShell en open het opnieuw. **Controle:** `git --version`

### Stap 3 — De repository ophalen
Kies een map **buiten OneDrive**, bv. `C:\projecten`:
```powershell
mkdir C:\projecten; cd C:\projecten
git clone https://github.com/projectredcoder/vr-verdict.git
cd vr-verdict
```
De repository is publiek, dus je hoeft niet aangemeld te zijn om te clonen.

### Stap 4 — `.env` aanmaken
```powershell
copy .env.example .env
notepad .env
```
Vul eigen waarden in en sla op:
```
DB_NAME='wordpress'
DB_USER='appontwikkeling'
DB_PASSWORD='<kies een sterk wachtwoord>'
DB_ROOT_PASSWORD='<kies een ander sterk wachtwoord>'
```
Je mag **nieuwe** wachtwoorden kiezen, ook als je straks een back-up terugzet. MariaDB maakt de databasegebruiker aan met deze waarden, en WordPress leest dezelfde `.env`. `.env` blijft buiten Git (zie `.gitignore`).

### Stap 5 — Kies: lege site of de echte inhoud?
- **A. Lege site** (om WordPress te testen) → ga naar stap 5A.
- **B. VR Verdict met alle inhoud** (games, reviews, gebruikers, afbeeldingen) → sla 5A over en ga naar **stap 6**.

#### Stap 5A — Lege site starten
```powershell
docker compose up -d
docker compose ps
```
Open `http://localhost:8080`. Je krijgt de **installatiewizard** van WordPress: er is nog geen inhoud.

### Stap 6 — De echte inhoud terugzetten uit de back-up
Doe dit op een **nieuwe, lege** installatie, dus vóór je stap 5A uitvoert. Heb je 5A al gedaan, begin dan opnieuw met `docker compose down -v`. Dat wist de lege volumes.

**6.1 — Back-up controleren**
De back-up staat in de repository, in `backup\2026-12-07\`. Controleer eerst of de bestanden onbeschadigd zijn:
```powershell
$bk = ".\backup\2026-12-07"
foreach ($e in Import-Csv "$bk\SHA256SUMS.csv") {
  $h = (Get-FileHash "$bk\$($e.File)" -Algorithm SHA256).Hash
  "$($e.File): " + $(if ($h -eq $e.Hash) {'OK'} else {'AFWIJKING'})
}
```
Je verwacht `db.sql: OK` en `wp-files.tar.gz: OK`. Bij **AFWIJKING** ga je niet verder, want dan is het bestand beschadigd.

**6.2 — Volumes aanmaken en de bestanden terugzetten**
```powershell
docker compose create
docker compose run --rm --no-deps --entrypoint tar -v "${PWD}\backup\2026-12-07:/backup:ro" wordpress xzf /backup/wp-files.tar.gz -C /var/www/html
```
Dit pakt de uploads, het thema, de plugins en `wp-config.php` uit in het volume van de service `wordpress`.

**6.3 — Database starten en de dump inladen**
```powershell
docker compose up -d db
Start-Sleep -Seconds 20
docker compose cp .\backup\2026-12-07\db.sql db:/tmp/db.sql
docker compose exec -T db sh -c 'mariadb -u root -p"$MARIADB_ROOT_PASSWORD" "$MARIADB_DATABASE" < /tmp/db.sql'
```
Geeft het laatste commando *Can't connect*, dan was MariaDB nog niet klaar: wacht nog 10 seconden en herhaal het.

**6.4 — WordPress starten**
```powershell
docker compose up -d
docker compose ps
```

**6.5 — Controleren**
- `http://localhost:8080` toont VR Verdict met logo en menu.
- `http://localhost:8080/game/beat-saber/` toont Beat Saber met score **9.5/10** en de afbeelding.
- Aanmelden op `/wp-admin` lukt met de gegevens van de beheerder.

De back-up werd gemaakt op een site op poort **8080**. Gebruik je dezelfde poort, dan hoeven er geen adressen aangepast te worden. Bij een **andere poort**, zie [Herstel naast de bestaande site](#herstel-naast-de-bestaande-site).

### Stap 7 — Stoppen en later opnieuw starten
```powershell
docker compose down      # containers weg, inhoud (volumes) blijft
docker compose up -d     # weer starten
```
Gebruik **nooit** `docker compose down -v` op een site die je wilt houden: de `-v` wist de volumes met alle inhoud.

### Problemen oplossen
| Probleem | Oplossing |
| --- | --- |
| `docker` of `git` wordt niet herkend | PowerShell sluiten en opnieuw openen na de installatie |
| *failed to fetch anonymous token … EOF* bij het downloaden van een image | netwerkprobleem met Docker Hub: ander netwerk proberen (bv. hotspot) of Docker Desktop herstarten |
| *Error establishing a database connection* | `docker compose ps`: draait `db`? Kloppen de waarden in `.env`? Kort na het starten even wachten |
| Poort 8080 bezet | ander programma stoppen, of in `docker-compose.yaml` `"8080:80"` wijzigen (dan ook de adressen in de inhoud aanpassen) |
| Pagina's openen op een ander toestel niet | IP-adres zoeken met `ipconfig`, en de Windows Firewall poort 8080 laten toestaan |

---

## Hoe is het opgebouwd?

| Service | Image | Poort | Opslag (volume) | Wat staat erin |
| --- | --- | --- | --- | --- |
| `wordpress` | `wordpress:php8.3-apache` | **8080** → 80 | `<project>_wp_data` → `/var/www/html` | WordPress-kern, thema **Twenty Twenty**, plugin **Pods**, **uploads**, `wp-config.php` |
| `db` | `mariadb:11.4` | **geen** (alleen intern) | `<project>_db_data` → `/var/lib/mysql` | alle **inhoud**: games, reviews, pagina's, reacties, gebruikers, menu's, instellingen, Extra CSS, Pods-configuratie |

`<project>` is de naam van de map, bv. `vr-verdict_wp_data`. Controleer met `docker volume ls`.

- WordPress bereikt de database via `db:3306` op het interne Compose-netwerk. MariaDB heeft bewust **geen gepubliceerde poort**.
- `WORDPRESS_CONFIG_EXTRA` zet `WP_HOME` en `WP_SITEURL` op het adres waarmee de bezoeker binnenkomt, zodat de site via `localhost`, via het IP-adres en op een andere poort werkt.
- Geen bind mounts; alle gegevens zitten in named volumes.

### Inhoudsmodel (plugin Pods)
- Post type **VR-game** (`vr_game`): archief `/games/`, detail `/game/<naam>/`
- Taxonomieën **Genre** (`/genre/…`) en **Platform** (`/platform/…`)
- Velden **Score** (0–10, 1 decimaal), **Comfort** (Comfortabel / Gemiddeld / Intens), **Review** (optionele koppeling)
- Beheer: *Pods Admin → Edit Pods* en *Pods Admin → Templates*

### Rollen
| Rol | Gebruik op het platform |
| --- | --- |
| Administrator | volledig beheer |
| Editor (`test-redacteur`) | games en reviews publiceren, reacties modereren |
| Contributor (`test-gastschrijver`) | nieuwe games schrijven en ter beoordeling indienen; kan niet publiceren of media uploaden |

Reacties moeten **handmatig goedgekeurd** worden (*Settings → Discussion*).

---

## Back-up maken
Volledige procedure en bewijs: [`labo-5.md`](labo-5.md). In de projectmap:
```powershell
$bk = "C:\wp-backup\$(Get-Date -Format yyyy-MM-dd)"
New-Item -ItemType Directory -Force $bk
docker compose stop wordpress
docker compose exec -T db sh -c 'mariadb-dump -u root -p"$MARIADB_ROOT_PASSWORD" --single-transaction "$MARIADB_DATABASE" > /tmp/db.sql'
docker compose cp db:/tmp/db.sql "$bk\db.sql"
docker compose run --rm --no-deps --entrypoint tar -v "${bk}:/backup" wordpress czf /backup/wp-files.tar.gz -C /var/www/html .
docker compose start wordpress
Get-FileHash "$bk\db.sql", "$bk\wp-files.tar.gz" -Algorithm SHA256 |
  Select-Object Hash, @{n='File';e={Split-Path $_.Path -Leaf}} |
  Export-Csv "$bk\SHA256SUMS.csv" -NoTypeInformation
```
Kopieer de map daarna naar `OneDrive - Hogeschool VIVES\AppDev-backups\` en controleer daar de checksums opnieuw.

Back-ups bevatten e-mailadressen, wachtwoord-hashes en de geheime sleutels uit `wp-config.php`. Deze repository bevat op vraag van de docent een back-up van de **testomgeving**: alle accounts gebruiken een testwachtwoord en fictieve e-mailadressen. Bij een echte site horen back-ups **nooit** in Git. De ingevulde `.env` staat ook hier niet in de repository.

## Herstel naast de bestaande site
Om een back-up te testen **zonder** de draaiende site te raken, gebruik je een apart project met een eigen naam, poort en volumes: `name: vrverdict-herstel`, poort `8081:80`, en `db.sql` als read-only bind mount in `/docker-entrypoint-initdb.d/`. Omdat de inhoud links naar `localhost:8080` bevat, vervang je die daarna door `localhost:8081` (zelfde lengte, dus veilig). Volledige procedure: [`labo-5.md`](labo-5.md), stap 6 tot 8.

Laatst getest: **7 december 2026**. De fiche *Beat Saber*, haar afbeelding (identieke SHA-256) en de goedgekeurde testreactie werden correct hersteld.

### Heraanmaak ≠ herstel
- **Heraanmaak** (`docker compose down` + `up -d`): nieuwe containers, **dezelfde volumes**, dus de inhoud blijft. Dat helpt als een container stuk is, niet als de volumes of de computer verloren gaan.
- **Herstel uit een aparte kopie**: nieuwe containers **én** nieuwe, lege volumes, gevuld uit de back-up buiten de computer. Dat helpt ook als de hele installatie verloren is.

---

## Documentatie
| Verslag | Onderwerp |
| --- | --- |
| [`labo-1.md`](labo-1.md) | WordPress en MariaDB met Docker Compose, persistente opslag |
| [`labo-2.md`](labo-2.md) | bezoekersroute, thema, gedeelde onderdelen, CSS |
| [`labo-3.md`](labo-3.md) | catalogus met custom post type, taxonomieën en velden |
| [`labo-4.md`](labo-4.md) | filteren, reacties met moderatie, rollen |
| [`labo-5.md`](labo-5.md) | back-up, herstel en beveiliging |
| [`labo-6.md`](labo-6.md) | tests, verbetering en overdracht |
