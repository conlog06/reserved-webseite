# reserved.social – Hinweise für KI-Assistenten

Webseite der Social-Media-Agentur **reserved.social** von Victoria Franz (Osnabrück). Gebaut und betreut von Constantin Loggen (LoggX). Kommunikation, Texte und Commit-Nachrichten auf **Deutsch**.

## Technik

- PHP 8.1+ ohne Datenbank (Flat-File-CMS), Ziel-Hosting IONOS. Ohne PHP (GitHub Pages: conlog06.github.io/reserved-webseite) läuft die Seite statisch mit den Standardtexten.
- Seiten sind statische HTML-Dateien mit Platzhaltern, die `_reserved/gate.php` live füllt:
  - Blöcke: `<!--cms:name-->…<!--/cms:name-->` (ersetzt mit `rs_block()`)
  - Attribute: `data-cms`, `data-cms-ig`, `data-cms-img`, `data-cms-href`, `data-cms-ug` …
- `_reserved/lib.php`: `rs_defaults()` (alle Standardtexte und Einstellungen), `rs_config()`, Mail, Hilfsfunktionen.
- `_reserved/render.php`: Rendering aller Seiten. Weitere Module: leads, booking (Termine mit .ics), funnel (Content-Plan), ugc, instagram, stats, twofa (2FA).
- `admin/index.php`: Admin-Bereich (Tabs: Übersicht, Anfragen, Termine, UGC, Inhalte, Instagram, Funnel, Seiten, Statistik, Einstellungen).
- `_reserved/data/`: Laufzeitdaten (Passwort, Anfragen, Statistik) – gesperrt und **nie ins Repo**.
- JS ohne Build: `assets/js/main.js`, `effects.js` (GSAP, ScrollTrigger, SplitText, Lenis), `check.js` (Fit-Check), `ugc.js`, `termin.js`.

## Lokal testen

```
php -S localhost:8123 _reserved/testserver.php
```
Seite: http://localhost:8123 · Admin: /admin/ (Einrichtungscode wird lokal angezeigt). Mails landen in `_reserved/data/mail-test.log`. Windows: `Test starten.bat`.

## Wichtige Regeln

- **Keine erfundenen Inhalte**: keine Fake-Zahlen, Kundenstimmen, Referenzen oder Preise. Nur verwenden, was Victoria geliefert hat oder was schon auf der Seite steht.
- Nach Änderungen an den Leistungs-Standardtexten in `rs_defaults()`: `php _reserved/build-leistungen.php` ausführen (erzeugt `leistungen/*/index.html` und die Leistungszeilen in `index.html` für die statische Version).
- Farbwelt: Standard ist **Rosa** (`data-palette="rosa"` auf `<html>`). Original/Hellblau/Rosa + Blau sind im Admin wählbar; Vorschau mit `?farbe=…`.
- **Coaching & Content-Plan (PDF)** startet erst später: ist `site.coaching` aus, ist alles mit `data-coaching` ausgeblendet. Die Leistung „Coaching“, `/plan/` und die FAQ-Frage dazu sind dann ebenfalls weg. Einschalten: Admin → Einstellungen → Coaching.
- Kein Model-Portfolio auf der Seite (bewusst wieder entfernt).
- Handy zuerst denken: Safe-Area, 16-px-Eingabefelder, große Touch-Flächen, keine horizontale Scrollleiste.
- Animationen nur mit `transform`/`opacity`. Bei „Bewegung reduzieren“ oder ohne JS muss alles normal sichtbar sein.

## Farben

Creme #F4F1EA · Sand #EFE9DC · Terrakotta #B8593F · Kohle #2B2622 · Hellblau #A9BFD4 · Rostbraun #984619 · Mokka #6B4A3A · Warmgrau #7A7269 · Trennlinie #DCD5C8 · Rosa-Variante: #FBEFED / #F7E1DD

## Für Suchmaschinen und KI

- `llms.txt`: Kurzbeschreibung der Agentur für KI-Assistenten. Bei neuen Leistungen oder Seiten mit anpassen.
- `robots.txt`: sperrt Admin und interne Seiten.
