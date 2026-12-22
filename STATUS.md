---
name: docker-wikijs-status
description: "Stack läuft und ist über Traefik erreichbar; Repo-Dateien liegen lokal, noch nicht committet; CI und DB-Backup fehlen"
updated: 2026-12-21
---

## Aktueller Stand — 2026-12-21

**Aktives Issue:** keines
**Nächster Schritt:** CI-Dateien (`.forgejo/`, `.github/`, `CICD-Actions.md`) auf `feature/ci-setup` committen und pushen, den Forgejo-Lauf prüfen, dann per Pull Request nach `main` mergen und den ersten Release-Tag `vJJJJ-MM-X` setzen. Danach DB-Backup.
**Blocker / Offene Fragen:** keine. Die Domains sind von außen erreichbar (HTTP→HTTPS-Redirect, gültiges Zertifikat, HTTP/2 200).
**Stolperfallen:**
- Traefik kennt nur die Entrypoints `web-http` und `websecure-https`. Ein Label mit `websecure` erzeugt keinen Router und ergibt 404.
- Der DNS-Eintrag einer Domain muss auf den Server zeigen (A und AAAA). Ein alter A-Eintrag auf einen anderen Host führt dort ins Leere. Nach einer DNS-Änderung liefern lokale Resolver noch bis zu zwei Stunden (TTL) den alten Eintrag; öffentliche Resolver wie Cloudflare zeigen den neuen Stand früher.
- Das Image `ghcr.io/requarks/wiki:3` ist ein beweglicher Tag; Pinning auf `3.11` oder `3.11.0` ist möglich.

## Offene Themen

### Datenbank-Backup

Es gibt noch kein Backup der PostgreSQL-Daten (`volumes/db`).

**Warum:** Wiki.js speichert die Inhalte in der DB; ohne Backup geht bei einem Datenträgerfehler alles verloren.
**Anwenden:** Backup nach dem Muster von `docker-docker-backup-backups` ergänzen (Label am DB-Container).

### Server auf Template umstellen

Auf dem Server liegen die echten Werte noch direkt in der `.env`.

**Warum:** Im Repo ist `.env` ein Template mit Platzhaltern; echte Werte gehören in `.env.local`.
**Anwenden:** Beim Deploy die echten Werte in `.env.local` übernehmen und mit `--env-file .env --env-file .env.local` starten. Die bisherigen Werte gelten als nicht im Git und müssen nicht rotiert werden.

## Streng beachten (prüft kein Test)

- `.env` ist ein Template mit Platzhaltern. Echte Zugangsdaten gehören nur in `.env.local` auf dem Server.
- `volumes/` ist in `.gitignore` und darf nie ins Git.
- Die Postgres-Version bleibt bei 17 (Mount `/var/lib/postgresql/data`). Ein Wechsel auf 18 ändert das Datenverzeichnis und braucht eine Migration.
- Das Repo bleibt auf GitHub **privat**, solange es nicht ausdrücklich veröffentlicht wird.
