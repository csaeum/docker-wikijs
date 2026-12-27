<!-- README.md - Wiki.js - START -->
# Wiki.js 3 – Stack-Template

Selbst gehostetes [Wiki.js 3](https://github.com/requarks/wiki) mit PostgreSQL 17 hinter dem
zentralen Traefik-Proxy (Let's Encrypt, HTTP→HTTPS-Redirect, Security-Header, Kompression).

> **Template-Hinweis:** `.env` enthält nur Platzhalter (`CHANGE_ME`, `example.*`).
> Vor dem Einsatz anpassen, Passwörter gemäß Anleitung im `.env`-Kopf erzeugen
> (`openssl rand -hex 32`). Werte, die je in Git lagen, gelten als kompromittiert → **rotieren**.

---

## 1. Voraussetzungen

- Docker + Docker Compose v2
- Externes Netz **`traefik_proxy_network`** (Traefik-Stack `docker-traefik-proxy`)
- Traefik mit den Entrypoints **`web-http`** (Port 80) und **`websecure-https`** (Port 443),
  dem Zertifikats-Resolver `letsEncrypt` und den Middlewares `security-headers`, `compression`
  und `redirect-to-https` (alle `@file`)
- DNS: Jede Domain aus der Host-Regel zeigt auf den Server (A bzw. AAAA-Eintrag)

---

## 2. Einrichten und starten

> **Wichtig:** `docker compose` **immer aus diesem Stack-Verzeichnis** starten (relative Bind-Mounts).

```bash
# 1. Echte Werte in .env.local anlegen (steht in .gitignore, nie committen)
cp .env .env.local
chmod 600 .env.local
# -> in .env.local alle CHANGE_ME ersetzen (Anleitung steht im Kopf der .env)

# 2. Volume-Ordner anlegen (Wiki.js läuft im Container als UID 1000)
install -d -o 1000 -g 1000 -m 750 volumes/wiki-data/cache volumes/wiki-data/content volumes/wiki-data/repo

# 3. Konfiguration prüfen und starten
docker compose --env-file .env --env-file .env.local config -q
docker compose --env-file .env --env-file .env.local up -d
```

Der Ordner `volumes/db` wird von PostgreSQL beim ersten Start selbst angelegt (UID 999).
Beim allerersten Start wird der Admin-Account aus `ADMIN_EMAIL` / `ADMIN_PASS` angelegt.
Danach das Passwort im Wiki ändern.

---

## 3. Persistente Daten

| Pfad | Inhalt | Eigentümer |
|------|--------|------------|
| `volumes/db` | PostgreSQL-Daten (Seiten, Benutzer, Einstellungen) | UID 999 |
| `volumes/wiki-data` | `/wiki/data` im Container: Cache, lokale Inhalte, Git-Sync-Repo | UID 1000 |

Beide Ordner gehören **nicht** ins Git (`volumes/` ist in `.gitignore`).

### Backup der Datenbank

Der DB-Container trägt die Labels `docker-backup.*`. Der Stack `docker-docker-backup-backups`
(Image `shyim/docker-backup`) liest sie und zieht **alle 6 Stunden** einen Dump, aufbewahrt
werden **8 Generationen**. Die Dumps liegen auf dem Server im zentralen Backup-Verzeichnis,
im Unterordner `mein-wikijs-db-1/db/<Datum>/`. Voraussetzung ist, dass der Backup-Stack läuft.

Wiederherstellen: den Dump (`*.tar.zst`) entpacken, er enthält die Datei `wiki.sql`. Der Dump
enthält `DROP DATABASE wiki` und `CREATE DATABASE wiki`. Er muss sich deshalb mit der Datenbank
`postgres` verbinden (nicht mit `wiki`), sonst bricht er mit „cannot drop the currently open
database“ ab. Die Wiki.js-Tabellen liegen im Schema `wiki` (nicht in `public`).

```bash
docker compose stop wiki
docker compose exec -T db psql -U wikijs -d postgres < wiki.sql
docker compose start wiki
```

Den Dump zuerst in einer Wegwerf-Datenbank prüfen (eigener `postgres:17`-Container ohne Netz). Das
wurde am 2026-12-27 mit einem Dump getestet: 66 Tabellen, ohne Fehler. Die Ordner `volumes/wiki-data`
sind kein Teil des DB-Backups.

---

## 4. Domains

Die Domains stehen in der Variable `HOSTRULE` (`.env.local`, Vorlage in `.env`) und gelten für
den HTTP-Router (Redirect) und den HTTPS-Router. Weitere Domains dort mit `|| Host(...)`
ergänzen, danach `docker compose --env-file .env --env-file .env.local up -d`.

---

## 5. Updates

```bash
docker compose --env-file .env --env-file .env.local pull wiki
docker compose --env-file .env --env-file .env.local up -d
```

`WIKI_VERSION` in `.env` steuert den Tag: `3` (neuestes 3.x), `3.11` (nur Patches) oder
`3.11.0` (exakt). Vor einem Update ein DB-Backup ziehen.

---

## 6. Hinweise / Stolpersteine

- **Entrypoint-Namen:** In diesem Traefik heißen sie `web-http` und `websecure-https`. Ein Label
  mit `websecure` legt keinen Router an → Traefik antwortet mit **404**.
- **`DB_PASS`** wird nur beim ersten Start der Datenbank gesetzt. Eine spätere Änderung in der
  `.env` ändert das Passwort in der bestehenden DB **nicht** (dort per `ALTER USER` ändern).
- **`ADMIN_EMAIL` / `ADMIN_PASS`** wirken nur beim ersten Start. Existiert der Admin, werden sie ignoriert.
- **PostgreSQL bleibt bei 17.** Die Wiki.js-Doku nutzt 18 mit anderem Datenverzeichnis
  (`/var/lib/postgresql`); ein Wechsel braucht eine Migration der Daten.
- **DNS:** Zeigt eine Domain noch auf einen anderen Host, kommt das Zertifikat nicht und die
  Seite ist nicht erreichbar.

---

## 7. Nützliche Befehle

```bash
docker compose --env-file .env --env-file .env.local config -q   # Konfiguration validieren
docker compose --env-file .env --env-file .env.local ps          # Status
docker compose logs -f wiki                                      # Wiki.js-Log
docker compose logs -f db                                        # Datenbank-Log
docker compose down                                              # Stoppen (Daten bleiben erhalten)
```

---

## 8. CI/CD & Releases

Die Pipeline (`.forgejo/workflows/ci.yml`) läuft self-hosted auf Forgejo, ganz ohne externe Actions (Checkout per `git clone`):

- **`security`**: Gitleaks (Historie), Trivy und Semgrep.
- **`validate`**: `docker compose config -q` und `yamllint` (relaxed).
- **`release`** (nur Tag `vJJJJ-MM-X`): baut ein schlankes Deploy-ZIP und legt ein **Forgejo-Release** mit Änderungsliste an. Die Liste kommt aus den Commits seit dem vorigen Release.

Release auslösen (nach dem Merge in `main`):

```bash
git tag -a v2026-12-1 -m "Release v2026-12-1"
git push origin v2026-12-1
```

Details siehe `CICD-Actions.md`.

<!-- README.md - Wiki.js - ENDE -->

## Lizenz

Copyright (C) 2026 Christian Säum – web-seo-consulting.eu

Dieses Projekt steht unter der GNU Affero General Public License, Version 3
oder (nach deiner Wahl) einer späteren Version (`AGPL-3.0-or-later`). Der
vollständige Lizenztext steht in der Datei [`LICENSE`](LICENSE).

Du darfst die Software nutzen, weitergeben und – auch kommerziell – verkaufen.
Gibst du eine veränderte Fassung weiter oder betreibst du sie über ein
Netzwerk (z. B. als Dienst), muss deren vollständiger Quellcode ebenfalls
unter der `AGPL-3.0-or-later` verfügbar sein. Der Copyright-Hinweis und die
Nennung des ursprünglichen Autors dürfen nicht entfernt werden.

Diese Angabe betrifft nur die in diesem Repository enthaltenen eigenen
Dateien (Konfiguration, Skripte, Anpassungen). Eingebundene Fremdsoftware und
Container-Images unterliegen weiterhin ihren eigenen Lizenzen.
