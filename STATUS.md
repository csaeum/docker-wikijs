---
name: docker-wikijs-status
description: "Stack läuft über .env.local mit HOSTRULE hinter Traefik, Release v2026-12-1 ist auf Forgejo veröffentlicht; GitHub-Release und DB-Backup fehlen"
updated: 2026-12-23
---

## Aktueller Stand — 2026-12-23

**Aktives Issue:** keines
**Nächster Schritt:** GitHub-Release für `v2026-12-1` nachholen (GitHub → Actions → „Release-Checks“ → *Run workflow*, `tag` = `v2026-12-1`), danach das DB-Backup ergänzen (Label am DB-Container, Muster `docker-docker-backup-backups`).
**Blocker / Offene Fragen:** keine. Die Domains sind von außen erreichbar (HTTP→HTTPS-Redirect, gültiges Zertifikat, HTTP/2 200).
**Stolperfallen:**
- Traefik kennt nur die Entrypoints `web-http` und `websecure-https`. Ein Label mit `websecure` erzeugt keinen Router und ergibt 404.
- Die Host-Regel steht in der Variable `HOSTRULE`. Die echten Domains gehören in die `.env.local` auf dem Server. Ein `docker compose up` ohne `--env-file .env.local` verwendet die Platzhalter (`example.com`) aus `.env` und legt das Wiki auf die falschen Domains.
- Der DNS-Eintrag einer Domain muss auf den Server zeigen (A und AAAA). Ein alter A-Eintrag auf einen anderen Host führt dort ins Leere. Nach einer DNS-Änderung liefern lokale Resolver noch bis zu zwei Stunden (TTL) den alten Eintrag; öffentliche Resolver wie Cloudflare zeigen den neuen Stand früher.
- Das Image `ghcr.io/requarks/wiki:3` ist ein beweglicher Tag; Pinning auf `3.11` oder `3.11.0` ist möglich.

## Offene Themen

### Datenbank-Backup

Es gibt noch kein Backup der PostgreSQL-Daten (`volumes/db`).

**Warum:** Wiki.js speichert die Inhalte in der DB; ohne Backup geht bei einem Datenträgerfehler alles verloren.
**Anwenden:** Backup nach dem Muster von `docker-docker-backup-backups` ergänzen (Label am DB-Container).

## Streng beachten (prüft kein Test)

- `.env` ist ein Template mit Platzhaltern. Echte Zugangsdaten und die echten Domains (`HOSTRULE`) gehören nur in `.env.local` auf dem Server.
- `volumes/` ist in `.gitignore` und darf nie ins Git.
- Die Postgres-Version bleibt bei 17 (Mount `/var/lib/postgresql/data`). Ein Wechsel auf 18 ändert das Datenverzeichnis und braucht eine Migration.
- Das Repo ist auf GitHub öffentlich. Es darf keine Secrets, IP-Adressen oder Server-Zugangswege enthalten.
