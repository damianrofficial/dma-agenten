# Protokoll Web-Agent

Angelegt 08.12.2026. Ein Eintrag je Lauf, neueste unten.

## 2026-12-08 | BESTANDSAUFNAHME | Stufe 1 | Status: TEILWEISE

- Repo `dma-website` fehlt in der Sitzung (bekannt, Aufgabe für Damian im Postfach). Schritt 1 (Aufbau, Build, Veröffentlichen, Tests) deshalb offen. Nichts aus dem öffentlichen Skript nachgebaut, nur als Daten gelesen.
- Live geprüft mit Abruf und Chromium (Handy 390, Desktop 1440): probestunde.dma.dance Start und /stundenplan/ (Augsburg, Landsberg), dma.dance. Keine Konsolenfehler auf probestunde.dma.dance. Ladezeiten und Gewichte im Playbook.
- Assistent bis Schritt 5 von 7 durchgeklickt, ohne Daten, nichts gesendet. Buchung und Make.com waren im Test gesperrt, es ging keine Anfrage dorthin.
- Stundenplan: Augsburg 54 von 54 Zeilen gleich mit MASTER STUNDENPLAN. Landsberg: Service 174 auf der Seite geschlossen, in SimplyBook Do 17:00 weiter im Wochenplan.
- Framer "DMA Redesign": nur gelesen, 2 Seiten (Variante A und B), nur Desktop, nicht veröffentlicht. Nichts geschrieben (changedNodeCount 0).
- Auffällig: Deal-Video noch auf der Startseite, Betriebsurlaub nicht in den Sperrtagen der Seite, dma.dance lädt Tracking ohne sichtbare Einwilligung, Foundation 69 EUR auf der Seite gegen 49 € in SimplyBook.
- Playbook ergänzt: Design, Bekannte Punkte, Ist-Stand, Liste der 5 Verbesserungen.
- Bilder (flüchtig, nur diese Sitzung): /tmp/claude-0/s/679363750646/scratchpad/shots/
- Nichts geändert, nichts veröffentlicht, nicht committet.

## 2026-12-09 | BESTANDSAUFNAHME (Nachtrag Repo) | Stufe 1 | Status: OK

- Repo `/home/user/dma-website` gelesen (Commit 7b0df06, flacher Klon, 158 Dateien). `dma-buchung` = probestunde.dma.dance (Vite), `dma-theme` = dma.dance (WordPress-Theme "dma", zwei Plugins, ein mu-plugin). Eine gemeinsame JSON: `dma-buchung/data/dma_pathway_data.json`.
- Ausgeführt: `npm ci`, `npm run build` (ok, 0,4 s, ohne `.env.local`), `php -l` über 39 Dateien (0 Fehler), `bash -n` über 4 Skripte (ok). Keine automatischen Tests im Repo. `npm audit`: 3 Lücken im Bauwerkzeug. Nicht ausgeführt: deploy, spike, set-meta-token, source-report.
- Veröffentlichen laut Repo: beide Seiten von Hand per SSH (Host `dma`, Hetzner), gehen sofort live. Nur beschrieben.
- Geheimnisse: keine im Klartext gefunden. Ältere Historie nicht prüfbar (ein Commit).
- Fundstellen für Sperrtage, Deal-Video, Zahl der Classes, Einwilligung und Tracking ins Playbook.
- Schließzeit 24.12. bis 10.01.: in der JSON fehlen 14 der 18 Tage. Nichts geändert.
- Live nur zwei Abrufe der Startseite probestunde (Dateinamen, last-modified). Stilblatt live und lokal gleich.
- Website-Repo unverändert (git status leer, `node_modules` und `dist` sind ignoriert). Nichts committet, nichts veröffentlicht.
