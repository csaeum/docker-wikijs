<!-- Projekt.md - Wiki.js - START -->
# Docker Stack: Wiki.js

Wiki.js 3 ist eine quelloffene Wiki-Software (Node.js) mit Markdown- und visuellem Editor,
Benutzer- und Rechteverwaltung und Suche. Dieser Stack betreibt Wiki.js zusammen mit einer
PostgreSQL-Datenbank hinter dem zentralen Traefik-Proxy (Let's Encrypt, HTTP→HTTPS-Redirect).

Ein Stack bedient mehrere Domains (Host-Regel in der Variable `HOSTRULE`), siehe `.env`.

Die Datenbank wird über Labels (`docker-backup.*`) vom Stack `docker-docker-backup-backups`
gesichert (alle 6 Stunden, 8 Generationen).

## Projektseite auf GitHub

<https://github.com/requarks/wiki>

## Doku (Installation, Docker, Umgebungsvariablen)

<https://docs.js.wiki/setup/installation>
<!-- Projekt.md - Wiki.js - ENDE -->
