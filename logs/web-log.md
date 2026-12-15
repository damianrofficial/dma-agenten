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

## 2026-12-09 | AENDERUNG (Schließzeit) | Stufe 1 | Status: OK

- Auftrag: Schließzeit 24.12.2026 bis 10.01.2027 in die Kursdaten der Website.
- Zweig `claude/schliesszeit-2026` von main (7b0df06), Commit 16f401f, nach origin gepusht. Kein Pull Request, kein Merge, kein Deploy.
- Geändert nur `dma-buchung/data/dma_pathway_data.json`: 14 Einträge "Betriebsferien" in `feiertage.tage` (20 auf 34, sortiert, keine doppelten, alle 18 Tage für beide Standorte gedeckt), `meta.stand` 2026-12-08 auf 2026-12-09. 113 Zeilen dazu, 1 Zeile geändert, nichts gelöscht.
- `npm run build`: ok, 14 mal "Betriebsferien" im Bündel.
- Geprüft lokal im Dev-Server ohne Schlüssel, Uhr gestellt, keine Anfrage an SimplyBook, Make oder Meta (nur Google Fonts und Bilder von dma.dance), Konsole ohne Fehler:
  - Uhr 22.12.2026, vorher: Augsburg Urban Beginner Mo 28.12. und Mo 04.01., Regular 24.12., 27.12., 28.12., 31.12., 03.01., 04.01., Landsberg 27.12., 29.12., 03.01., 05.01.
  - Uhr 22.12. und 23.12.2026, nachher: keine Termine (Augsburg Beginner und Regular, Landsberg), Hinweis "keinen freien Termin".
  - Uhr 08.01.2027, nachher: Augsburg Mo 11.01. und Mo 18.01. 17:00, Landsberg ab Fr 15.01.
  - Uhr 09.12.2026: unverändert Mo 14.12. und Mo 21.12.
- Bilder: `freigaben/2026-12-09-schliesszeit/` (vorher.png, nachher.png, nachher-ab-11-01.png, vorher-desktop.png, nachher-desktop.png). Ohne Personen.
- Auffällig: Kohorte UF-MO-2026-12-14 (geschlossen) hat Sitzungen am 28.12. und 04.01. /stundenplan/ und dma.dance zeigen die Schließzeit weiter nicht. Leerer Zustand nennt den Grund nicht.
- In `dma-agenten` nicht committet.

## 2026-12-09 | AENDERUNG (Gutschein-Tracking) | Stufe 1 | Status: OK

- Auftrag: Messung für https://dma.dance/gutscheine/ prüfen und nur ergänzen, was fehlt.
- Ist-Stand live (Chromium, Handy 390, bis zur Kassenseite, ohne Daten, nichts abgesendet): PageView auf der Seite (doppelt: fester Schnipsel plus PixelYourSite), bei der Auswahl nichts, nach "Jetzt kaufen" AddToCart (49, EUR) und InitiateCheckout (54 mit Box, EUR), alles von PixelYourSite mit event_id und Server-Kopie. Purchase laut Pixel-Zahlen ebenfalls von PixelYourSite (07.12.: 4, davon 3 auch vom Server). Kein Einwilligungsfenster. Zahlarten an der Kasse: Abholung, Kreditkarte, Pay by Bank.
- Befund zum Code: Der eigene Purchase in `checkout.php` lief nie (consent wird nie gesetzt). Die Lücke zu schließen hätte jeden Kauf doppelt gezählt. Deshalb entfernt statt aktiviert.
- Zweig `web/2026-12-09-gutschein-tracking` von main (7b0df06), Commit 2c298ed, gepusht. Eine Datei, 4 Zeilen dazu, 6 weg. `php -l` über alle PHP-Dateien im Theme: 0 Fehler. Kein Pull Request, kein Merge, kein Deploy. Keine Bilder, weil sich nichts Sichtbares ändert.
- Nicht gebaut: ViewContent auf der Gutscheinseite, eigener Purchase erst bei Zahlung, Server-Kopie. Grund: ohne Einwilligungsfenster kein neues Tracking, und PixelYourSite lässt sich nur im WordPress-Backend einstellen.
- Nebenwirkung des Tests: Im dritten Durchlauf gingen die Server-Kopien an `/wp-json/pys-facebook/v1/event` durch (meine Sperre griff nur für `/wp-json/pys/`). Möglich sind dadurch je 1 PageView, AddToCart, InitiateCheckout vom 09.12. gegen 16:11 Uhr im Pixel, ohne Personendaten. Im ersten und zweiten Durchlauf hat PixelYourSite den Besuch als Bot übersprungen. Drei Warenkörbe in Sitzungen angelegt, keine Bestellung.
- Meta nur gelesen (Ereigniszahlen des Pixels 553068528208679). Arbeitskopie des Website-Repos steht wieder auf `claude/schliesszeit-2026`.
- Playbook ergänzt (Abschnitt Gutschein-Tracking, Zeile in Änderungen). In `dma-agenten` nicht committet.

## 2026-12-11 | AENDERUNG (Deploy über GitHub Actions) | Stufe 1 | Status: OK

- Auftrag Damian: "Deploy über GitHub Actions einrichten". Zweig `web/2026-12-11-deploy-actions` von origin/main 7b0df06, Commits 7ae47b0 (Skripte) und 206b825 (Workflows), nach origin gepusht. Kein Pull Request, kein Merge, kein Deploy, kein Workflow von Hand gestartet.
- Gelesen: beide Deploy-Skripte. Buchung: build plus `rsync --delete` nach `public_html/probestunde/`. Theme: tar über ssh, ersetzt Theme- und Plugin-Ordner ganz, PHP-Prüfung und Zurückrollen auf dem Server. Zugang heute nur über SSH-Alias `dma` am Rechner und `.env.local`.
- Neu: `.github/workflows/pruefung.yml`, `.github/workflows/deploy.yml`. Geändert: beide `deploy.sh` um `DRY_RUN=1` ergänzt (61 Zeilen dazu, nichts entfernt).
- Lokal geprüft: actionlint 1.7.12 mit shellcheck ohne Befund, YAML lädt, `npm ci` und `npm run build` ok, `php -l` 39 Dateien ohne Fehler, `bash -n` alle 4 Skripte ok. Probelauf beider Skripte gegen nachgebautes ssh und rsync in einer Kopie: Theme listet neu, geändert, weg; Buchung ruft rsync mit `--dry-run` auf; ohne DRY_RUN unverändert.
- Nicht prüfbar: echter Deploy, SSH zum Server, ob der Runner die Secrets bekommt, Ergebnis des Prüfungs-Laufs in GitHub (gh-Zugriff in der Sitzung gesperrt), ob die Pflicht-Freigabe im GitHub-Tarif verfügbar ist.
- Anleitung: `freigaben/2026-12-11-deploy-actions/einrichtung.md`. Playbook ergänzt. In `dma-agenten` nicht committet.

## 2026-12-14 | BESTANDSAUFNAHME (Purchase doppelt) | Stufe 1 | Status: TEILWEISE

- Auftrag: Woher kommt die zweite Server-Meldung Purchase vom 13.12. (1 Verkauf, 3 Meldungen: 1 Browser, 2 Server)?
- Repo: `git fetch`, gelesen auf origin/main 7b0df06, keine Zweige verändert, Arbeitskopie sauber. Im Repo sendet nichts einen Purchase an den Server. `capi.php` (probestunde) nimmt nur probestunde.dma.dance an. Zweig `web/2026-12-09-gutschein-tracking` berührt die Server-Meldungen nicht.
- Meta gelesen (Pixel 553068528208679, je Tag): 07.12. und 13.12. je 1 Browser plus 2 Server in derselben Stunde, 07.12. dazu 1 Server um 20 Uhr. Keine Kampagne optimiert auf Purchase, keine Käufe Anzeigen zugeordnet (09. bis 13.12.).
- Live: 1 Abruf der HTML von dma.dance/gutscheine/ um 07:52 Uhr (curl, Kennzeichen steht auf der Bot-Liste von PixelYourSite, kein Skript ausgeführt) und 1 Abruf von `pixelyoursite/dist/scripts/public.js`. Kein Durchlauf bis zur Kasse, kein Warenkorb, keine Test-Ereignisse ausgelöst. PixelYourSite ist jetzt 11.4.9.
- Ergebnis: Ursache liegt in WordPress (PixelYourSite oder ein zweites Meta-Plugin), nicht im Repo. Vermutung, nicht belegt. Kein Zweig angelegt, weil die Behebung nicht im Repo liegt.
- Playbook ergänzt (Gutschein-Tracking, Abschnitt "Purchase doppelt vom Server"). In `dma-agenten` nicht committet.

## 2026-12-15 | AENDERUNG Minis raus | Stufe 1 | Status: OK

- Auftrag Damian 15.12.: Minis Dance ab 4 ab 2027 nicht mehr bewerben, Kurs endet zu den Osterferien. Zweig `web/2026-12-15-minis-raus` von origin/main 68e3100, Commits 01d2f66 (buchung), 880f7f8 (theme), 77c6d6a (CLAUDE.md). Gepusht, Prüfung auf GitHub grün. Kein PR, kein Merge, kein Deploy.
- Fundstellen im gebauten Teil des Repos: dma-buchung 7 (JSON 3, data.js 2, stundenplan.js 1, index.html 1), dma-theme 8 (quickstart 1, front-page 3, location-page 2, gutscheine 2), dazu 2 Regeln in CLAUDE.md. Ausnahmen: report.php (alte Herkunftsdaten), prototype/ (Archiv), api-notes.md (Verlauf).
- Neue Untergrenze "ab 6" belegt durch JSON (Kids Dance ab 6, beide Standorte) und Notion DMA Kurssystem.
- Geprüft: npm ci, npm run build (ok), php -l (0 Fehler), Suche im Build nach Minis, ab 4, Unter 6: 0 Treffer außer dist/api/report.php. Assistent lokal bis Terminwahl (Kids Dance ab 6), alte Links mit age=minis oder style=minis landen bei der Altersfrage, Englisch ok, Konsole ohne Fehler. SimplyBook und Make im Test gesperrt, nichts gebucht.
- Live: Minis steht nur an Stellen aus dem Repo. Im WordPress-Backend keine Fundstelle (FAQ, Karriere, AGB, Meta-Texte von Yoast geprüft).
- Bilder: `freigaben/2026-12-15-minis-raus/` (vorher live, nachher lokaler Build für probestunde, für dma.dance Simulation auf der Live-Seite, weil sich WordPress lokal nicht rendern lässt), `theme.diff`.
