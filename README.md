# VR Verdict

**VR Verdict** is een WordPress-platform met reviews en een catalogus van VR-games. Bezoekers vinden games per headset of genre, lezen de score en het comfortniveau, en kunnen een reactie achterlaten die eerst door de redactie wordt goedgekeurd.

| | |
| --- | --- |
| **Site (bron)** | `http://localhost:8080`, op een ander toestel in hetzelfde netwerk via `http://<IP-adres-laptop>:8080` |
| **Beheer** | `http://localhost:8080/wp-admin` |
| **Herstelkopie (test)** | `http://localhost:8081` (zie [Herstel](#herstel)) |
| **Repository** | https://github.com/projectredcoder/vr-verdict |
| **Begin van de belangrijkste route** | Home → *Vind een game* → kies je headset → open een game |

## Wat heb je nodig?

- **Docker Desktop** (getest op Windows 11) met Docker Compose
- deze repository (`docker-compose.yaml`, `.env.example`)
- de **waarden voor `.env`**: databasenaam, gebruiker en wachtwoorden. Die staan **niet** in Git; vraag ze aan de beheerder.
- voor herstel: de back-upmap `AppDev-backups/<datum>` in de OneDrive van de beheerder (zie [Herstel](#herstel))

## Starten

```powershell
git clone https://github.com/projectredcoder/vr-verdict.git
cd vr-verdict
copy .env.example .env      # vul daarna de echte waarden in
docker compose up -d
docker compose ps           # beide services "Up"
```
Open `http://localhost:8080`. Bij een **lege** installatie verschijnt de installatiewizard van WordPress; zet de inhoud dan terug uit een back-up (zie [Herstel](#herstel)).

Stoppen zonder gegevens te verliezen: `docker compose down`. Gebruik **nooit** `docker compose down -v`, want dat verwijdert de volumes met alle inhoud.

## Hoe is het opgebouwd?

| Service | Image | Poort | Opslag (volume) | Wat staat erin |
| --- | --- | --- | --- | --- |
| `wordpress` | `wordpress:php8.3-apache` | **8080** → 80 | `wordpressproject_wp_data` → `/var/www/html` | WordPress-kern, thema **Twenty Twenty**, plugin **Pods**, **uploads** (`wp-content/uploads`), `wp-config.php` |
| `db` | `mariadb:11.4` | **geen** (alleen intern) | `wordpressproject_db_data` → `/var/lib/mysql` | alle **inhoud**: games, reviews, pagina's, reacties, gebruikers, menu's, instellingen, Extra CSS, Pods-configuratie |

- WordPress bereikt de database via de servicenaam `db:3306` op het interne Compose-netwerk. MariaDB heeft bewust **geen gepubliceerde poort**.
- `WORDPRESS_CONFIG_EXTRA` zet `WP_HOME` en `WP_SITEURL` op het adres waarmee de bezoeker binnenkomt. Daardoor werkt de site zowel via `localhost` als via het IP-adres, en ook op een andere poort.
- Er zijn **geen bind mounts** in de bron; alle gegevens zitten in named volumes.

### Inhoudsmodel (plugin Pods)
- Post type **VR-game** (`vr_game`), archief `/games/`, detailpagina `/game/<naam>/`
- Taxonomieën **Genre** (`/genre/…`) en **Platform** (`/platform/…`)
- Velden **Score** (0–10, 1 decimaal), **Comfort** (Comfortabel / Gemiddeld / Intens), **Review** (optionele koppeling naar een review)
- Beheer: *Pods Admin → Edit Pods* en *Pods Admin → Templates* (weergave van de velden)

### Rollen
| Rol | Gebruik op het platform |
| --- | --- |
| Administrator | volledig beheer |
| Editor (`test-redacteur`) | games en reviews publiceren, reacties modereren |
| Contributor (`test-gastschrijver`) | nieuwe games schrijven en **ter beoordeling** indienen; kan niet publiceren en geen media uploaden |

Reacties moeten **handmatig goedgekeurd** worden (*Settings → Discussion*).

## Back-up

Volledige procedure en bewijs: [`labo-5.md`](labo-5.md). Kort:

1. `docker compose stop wordpress`
2. database: `mariadb-dump --single-transaction` in de container → `db.sql`
3. bestanden: het volume `wordpressproject_wp_data` als `wp-files.tar.gz`
4. `docker compose start wordpress`
5. SHA-256-checksums in `SHA256SUMS.csv`
6. kopie naar `OneDrive - Hogeschool VIVES\AppDev-backups\<datum>` en de checksums daar opnieuw controleren

Back-ups bevatten persoonsgegevens (e-mailadressen, wachtwoord-hashes) en de geheime sleutels uit `wp-config.php`. Ze staan **niet** in Git (`.gitignore`: `backup/`, `*.sql`, `*.tar.gz`, `.env`).

## Herstel

Volledige procedure: [`labo-5.md`](labo-5.md), stap 6 tot 8. Kort, in een **aparte map** en met een **eigen projectnaam en poort**, zodat de bron blijft draaien:

1. `db.sql` en `wp-files.tar.gz` uit OneDrive halen en controleren met `SHA256SUMS.csv`
2. een compose-bestand met `name: vrverdict-herstel`, poort `8081:80`, en een read-only bind mount `./backup/db.sql:/docker-entrypoint-initdb.d/01-db.sql`
3. `.env` met dezelfde waarden als de bron
4. `docker compose create` → `wp-files.tar.gz` uitpakken in het nieuwe `wp_data`-volume → `docker compose up -d`. MariaDB importeert `db.sql` automatisch bij de eerste start.
5. oude adressen in de inhoud vervangen (`localhost:8080` → `localhost:8081`) met SQL in de database-container

Laatst getest: **7 december 2026**. De fiche *Beat Saber*, haar afbeelding (identieke SHA-256) en de goedgekeurde testreactie werden correct hersteld.

**Heraanmaak ≠ herstel**
- *Heraanmaak* (`docker compose down` + `up -d`): nieuwe containers, **dezelfde volumes**, dus de inhoud blijft. Dat helpt als een container stuk is, niet als de volumes of de laptop verloren gaan.
- *Herstel uit een aparte kopie*: nieuwe containers **én** nieuwe, lege volumes, gevuld uit de back-up buiten de laptop. Dat helpt ook als de hele installatie verloren is.

## Documentatie
| Verslag | Onderwerp |
| --- | --- |
| [`labo-1.md`](labo-1.md) | WordPress en MariaDB met Docker Compose, persistente opslag |
| [`labo-2.md`](labo-2.md) | bezoekersroute, thema, gedeelde onderdelen, CSS |
| [`labo-3.md`](labo-3.md) | catalogus met custom post type, taxonomieën en velden |
| [`labo-4.md`](labo-4.md) | filteren, reacties met moderatie, rollen |
| [`labo-5.md`](labo-5.md) | back-up, herstel en beveiliging |
| [`labo-6.md`](labo-6.md) | tests, verbetering en overdracht |
