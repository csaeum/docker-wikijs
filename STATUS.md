---
name: docker-wikijs-status
description: "Stack läuft über .env.local mit HOSTRULE hinter Traefik, Release v2026-12-1 ist auf Forgejo und GitHub veröffentlicht, die DB wird per Labels gesichert"
updated: 2026-12-27
---

## Aktueller Stand — 2026-12-27

**Aktives Issue:** keines
**Nächster Schritt:** Im Wiki das temporäre Admin-Passwort ändern (`ADMIN_PASS` wirkt nur beim ersten Start). Danach optional die Wiederherstellung eines Dumps in einer Wegwerf-Datenbank testen.
**Blocker / Offene Fragen:** keine. Die Domains sind von außen erreichbar (HTTP→HTTPS-Redirect, gültiges Zertifikat, HTTP/2 200).
**Stolperfallen:**
- Traefik kennt nur die Entrypoints `web-http` und `websecure-https`. Ein Label mit `websecure` erzeugt keinen Router und ergibt 404.
- Die Host-Regel steht in der Variable `HOSTRULE`. Die echten Domains gehören in die `.env.local` auf dem Server. Ein `docker compose up` ohne `--env-file .env.local` verwendet die Platzhalter (`example.com`) aus `.env` und legt das Wiki auf die falschen Domains.
- Der DNS-Eintrag einer Domain muss auf den Server zeigen (A und AAAA). Ein alter A-Eintrag auf einen anderen Host führt dort ins Leere. Nach einer DNS-Änderung liefern lokale Resolver noch bis zu zwei Stunden (TTL) den alten Eintrag; öffentliche Resolver wie Cloudflare zeigen den neuen Stand früher.
- Das Backup sichert nur die Datenbank. `volumes/wiki-data` (Cache, lokale Inhalte, Git-Sync-Repo) ist nicht Teil davon, und 8 Generationen im 6-Stunden-Takt reichen nur zwei Tage zurück.
- Das Image `ghcr.io/requarks/wiki:3` ist ein beweglicher Tag; Pinning auf `3.11` oder `3.11.0` ist möglich.

## Offene Themen

### Backup-Umfang

Die PostgreSQL-Daten werden über die Labels `docker-backup.*` am DB-Container vom Stack `docker-docker-backup-backups` gesichert (alle 6 Stunden, 8 Generationen). Die Dumps sind geprüft und lassen sich entpacken. Eine echte Wiederherstellung wurde noch nicht getestet.

**Warum:** Wiki.js speichert die Inhalte in der DB; ohne Backup geht bei einem Datenträgerfehler alles verloren.
**Anwenden:** Vor größeren Änderungen am Wiki den neuesten Dump prüfen. Eine Wiederherstellung zuerst in einer Test-Datenbank ausprobieren (siehe README).

## Streng beachten (prüft kein Test)

- `.env` ist ein Template mit Platzhaltern. Echte Zugangsdaten und die echten Domains (`HOSTRULE`) gehören nur in `.env.local` auf dem Server.
- Die Labels `docker-backup.*` am DB-Container nicht entfernen, sonst entfällt das Backup stillschweigend.
- `volumes/` ist in `.gitignore` und darf nie ins Git.
- Die Postgres-Version bleibt bei 17 (Mount `/var/lib/postgresql/data`). Ein Wechsel auf 18 ändert das Datenverzeichnis und braucht eine Migration.
- Das Repo ist auf GitHub öffentlich. Es darf keine Secrets, IP-Adressen oder Server-Zugangswege enthalten.
