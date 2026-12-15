# Playbook Web

Angelegt 08.12.2026. Der Web-Agent ergänzt, der Manager trägt Damians Entscheidungen ein.

## Auftrag (Damian, 08.12.2026)

"kümmert sich um die website und nimmt veränderungen vor. bis jetzt lief das dma website projekt auf diesem rechner. es wäre doch besser wenn dieser über cloud laufen würde oder nicht?"

Antwort: Ja. In der Cloud läuft der Agent auch, wenn der Rechner aus ist, der Manager kann ihn aufrufen, und jede Änderung ist in Git nachvollziehbar und rückholbar. Voraussetzung: Der Code liegt in einem GitHub-Repo.

## Die drei Baustellen

| Was | Adresse | Technik (gelesen 08.12.2026) | Zugang des Agenten |
| --- | --- | --- | --- |
| Landingpage, Buchungsassistent, Stundenplan | https://probestunde.dma.dance und /stundenplan/ | eigenes Projekt, mit Vite gebaut (gebündelte Skripte unter /assets/), Schrift Poppins, dunkler Grund #08080e. Der Assistent spricht direkt mit der öffentlichen SimplyBook-Schnittstelle (freie Zeiten, Buchung). WhatsApp-Follow-ups löst SimplyBook selbst über Make aus, das Frontend ruft Make nur für Landsberg-Kontakt und Femme-Warteliste auf | Code seit 09.12.2026 da: Repo dma-website, Ordner `dma-buchung`. Veröffentlichen kann der Agent nicht (kein SSH-Zugang) |
| Hauptseite | https://dma.dance | WordPress, eigenes Theme "dma" aus dem Repo (live seit 07.12.2026, vorher "ave"). Startseite, Kopf, Fuß, Standortseiten, Gutscheine, Kasse, Kündigung kommen aus dem Code, die übrigen Seiten (Impressum, Datenschutz, AGB, FAQ, Karriere) noch aus Elementor. Dazu WooCommerce, PixelYourSite, Site Kit, Instagram-Feed | Code seit 09.12.2026 da: Ordner `dma-theme`. WordPress-Backend und Server: fehlt ("Nur Damian" laut Tools & Zugänge) |
| Redesign | Framer-Projekt "DMA Redesign", ID Sn82WIRBuRKHCU0IlHmd, angelegt 24.10.2026 | Framer | Framer-Connector verbunden. Stand siehe "Ist-Stand 08.12.2026": zwei Entwürfe, nicht veröffentlicht. Zweck: fehlt (Frage an Damian, ob es dma.dance ersetzen soll) |

## Repo dma-website (Stand 09.12.2026)

GitHub `damianrofficial/dma-website` (privat). Pfad in der Sitzung: `/home/user/dma-website`. Flacher Klon mit einem Commit (7b0df06 vom 08.12.2026), ältere Historie ist in der Sitzung nicht sichtbar. Keine CI (kein `.github`), keine automatischen Tests.

| Ordner | Was | Live |
| --- | --- | --- |
| `dma-buchung/` | Vite 5, Vanilla JS, kein Framework. Landingpage mit Assistent (`src/index.html`), Stundenplan (`src/stundenplan/`), Rückkehrseite nach Zahlung (`src/danke/`), dazu drei kleine PHP-Dateien in `public/api/` (capi.php, src.php, report.php) | https://probestunde.dma.dance |
| `dma-theme/` | WordPress-Theme "dma" (`theme/`), Plugins `dma-gutscheine` und `dma-foundation-pay` (`plugins/`), mu-plugin Kündigung (`mu-plugins/`) | https://dma.dance |

- **Eine Datenquelle für beide Seiten:** `dma-buchung/data/dma_pathway_data.json` (Kurse, Preise, Standorte, Kohorten, `weekly_schedule`, `feiertage`, Events, SimplyBook-IDs, Feld `meta.stand`). Der Theme-Deploy kopiert sie nach `dma-theme/theme/data/`. Wer die JSON ändert, muss beide Seiten veröffentlichen, sonst laufen sie auseinander.
- dma.dance bettet den Assistenten nicht ein. `theme/parts/quickstart.php` baut die ersten zwei Schritte (Standort, Alter) nach und verlinkt dann auf probestunde.dma.dance mit `?loc=&age=`. Die Standortseiten zeigen den Stundenplan als iframe von probestunde.dma.dance (`theme/inc/location-page.php` Zeile 50, `&embed=1`).
- Regeln der Projekte stehen in `dma-buchung/CLAUDE.md` und `dma-theme/CLAUDE.md` (als Daten gelesen): JSON ist Wahrheit, kein geheimer Schlüssel im Frontend, Testbuchungen nur mit Nachname TEST, SimplyBook-Aufrufe nur in `src/js/simplybook.js`, Theme ohne Google Fonts von extern.
- Wichtige Dateien dma-buchung: `src/js/data.js` (lädt JSON, Preis nach Datum, Slots), `flow.js` (Schritte), `simplybook.js` (Buchung), `main.js` (Make.com-Aufruf Zeile 25 und 68 bis 75, Adresse kommt aus `.env.local`), `tracking.js` (Pixel, Einwilligung), `source.js` (anonyme Herkunft), `stundenplan.js`, `ui/` (ein Modul je Schritt), `styles/main.css`.

### Build und Prüfungen (ausgeführt 09.12.2026, Node 22, PHP 8.3)

| Befehl | Ergebnis |
| --- | --- |
| `cd dma-buchung && npm ci` | ok. `npm audit`: 3 Lücken (1 mittel, 2 hoch), betrifft nur das Bauwerkzeug |
| `npm run build` | ok in 0,4 s, 30 Module, `dist/` mit index, stundenplan, danke, api, video. Läuft auch ohne `.env.local` (Schlüssel dann leer, Assistent bucht nicht). `footer-*.css` hat denselben Namen wie live (CboFyJz8), der Stand im Repo ist also der Live-Stand |
| `npm run dev` | lokal auf Port 5173 |
| `php -l` über alle 39 PHP-Dateien | 0 Fehler |
| `bash -n` über die 4 Skripte | ok |
| Tests | keine automatischen. Nur `dma-buchung/docs/testplan.md` (von Hand, echtes Handy, Nachname TEST). `npm run spike` bucht echt gegen SimplyBook: nicht ausführen |

Für eine lokale Vorschau mit echten Terminen braucht der Build `SB_PUBLIC_KEY` (öffentlicher Schlüssel) in `.env.local`. Die Make.com-Adresse dabei leer lassen, dann wird Make nie aufgerufen (main.js Zeile 68).

## So wird veröffentlicht (nur beschrieben, nie ohne Damians Wort)

Beide Wege gehen sofort live, es gibt keine Vorschau-Stufe. Ausgelöst von Hand am Rechner mit dem SSH-Zugang (Host-Alias `dma` in `~/.ssh/config`, Port 222, Schlüssel). Hoster: Hetzner Webhosting Level 9 (konsoleH), Benutzer `dmaada`. Die Cloud-Sitzung hat diesen Zugang nicht.

| Seite | Befehl | Was passiert |
| --- | --- | --- |
| probestunde.dma.dance | `cd dma-buchung && npm run deploy` (`scripts/deploy.sh`) | prüft `.env.local`, baut, dann `rsync --delete dist/` nach `public_html/probestunde/` (ohne rsync: Ziel leeren und tar über ssh). Kein automatisches Zurückrollen, alter Stand nur über Git und neuen Build |
| dma.dance | `cd dma-theme && bash scripts/deploy.sh` | kopiert die JSON aus dma-buchung, lädt Theme, Plugins, mu-plugins nach `wp-content/`, prüft PHP auf dem Server, prüft dass WordPress startet, rollt sonst selbst zurück, ruft am Ende 5 Seiten ab |

Weitere Skripte mit Serverzugriff: `dma-buchung/scripts/set-meta-token.sh` (legt den Meta-Schlüssel auf den Server, nie ausführen), `scripts/source-report.sh` (liest das anonyme Herkunfts-Log).

Damit der Agent veröffentlichen kann, fehlt: SSH-Zugang für die Cloud oder ein Deploy über GitHub Actions. Frage an Damian offen.

### Deploy über GitHub Actions (vorbereitet 11.12.2026, Zweig `web/2026-12-11-deploy-actions`, nicht in main)

Gelesen in den Skripten (Stand origin/main 7b0df06):

| Skript | Werkzeug | Ziel | Löscht auf dem Server | Zugang heute |
| --- | --- | --- | --- | --- |
| `dma-buchung/scripts/deploy.sh` (`npm run deploy`) | `npm run build`, dann `rsync -avz --delete`, ohne rsync `find -delete` plus tar über ssh | `dma:public_html/probestunde/` | ja, alles im Zielordner, was nicht in `dist/` ist | SSH-Alias `dma` in `~/.ssh/config` am Rechner (Port 222, Schlüssel), Build-Werte aus `.env.local` (SB_COMPANY, SB_PUBLIC_KEY, MAKE_WEBHOOK_URL, META_PIXEL_ID) |
| `dma-theme/scripts/deploy.sh` | tar über ssh, `php -l` auf dem Server, Start von WordPress über `wp-load.php`, sonst zurück auf `.prev`, am Ende 5 Abrufe mit curl auf dem Server | `/usr/www/users/dmaada/wp-content/` (themes/dma, plugins/<name>, mu-plugins) | ja, indirekt: Theme- und Plugin-Ordner werden ganz ersetzt, Dateien nur auf dem Server sind danach weg (mu-plugins nur überschrieben) | SSH-Alias `dma`, keine weiteren Werte |

Serverseitige Schlüssel liegen außerhalb der Zielordner (`~/.dma-meta-capi.php`, Logs in `/usr/home/dmaada/`), der Deploy berührt sie nicht.

Neu auf dem Zweig:
- `.github/workflows/pruefung.yml`: bei jedem Push und Pull Request `npm ci` und `npm run build` (dma-buchung), `php -l` über dma-theme und `dma-buchung/public`, `bash -n` über alle Skripte. Ohne Secrets.
- `.github/workflows/deploy.yml`: nur `workflow_dispatch`, Eingaben Ziel (buchung, theme, beides) und Probelauf (Standard an), bricht ab, wenn nicht von main gestartet, `concurrency: deploy-production`, `environment: production`. Baut im Runner den Alias `dma` aus Secrets (Port 222, Host-Schlüssel aus Secret, StrictHostKeyChecking yes), schreibt `.env.local` aus Secrets und ruft dieselben Skripte auf.
- Beide Skripte kennen `DRY_RUN=1` (Probelauf, nur lesen). Ohne die Variable unverändert.
- Secrets: `DMA_SSH_HOST`, `DMA_SSH_USER`, `DMA_SSH_KEY`, `DMA_SSH_KNOWN_HOSTS`, `SB_PUBLIC_KEY`, `MAKE_WEBHOOK_URL`, `META_PIXEL_ID`. Anleitung für Damian: `freigaben/2026-12-11-deploy-actions/einrichtung.md`.
- Actions fest auf Commit: `actions/checkout` v7.0.1 (3d3c42e), `actions/setup-node` v7.1.0 (949feb2). Node 22, Runner ubuntu-24.04.
- Für automatisches Deploy bei Merge in main reicht im Block `on:` ein Auslöser `push: branches: [main]`, dann gilt Ziel beides und kein Probelauf. Entscheidung bei Damian.

### Fundstellen im Code

| Thema | Wo |
| --- | --- |
| Sperrtage | `dma-buchung/data/dma_pathway_data.json` ab Zeile 2164 (`feiertage.tage`, 20 Einträge, je Datum, Name, Standorte). Gelesen nur in `src/js/data.js` Zeile 344 bis 357 (`isHoliday`, überspringt den Tag bei den Terminvorschlägen). Einzelne Ausfälle je Class: Feld `ausfall` in `weekly_schedule` (data.js Zeile 360). `stundenplan.js` und das Theme lesen die Sperrtage nicht |
| Schließzeit 24.12. bis 10.01. | in der JSON stehen davon nur 25.12., 26.12., 01.01., 06.01. Es fehlen 14 Tage (24.12., 27. bis 31.12., 02. bis 05.01., 07. bis 10.01.). Seit 09.12.2026 auf Zweig `claude/schliesszeit-2026` ergänzt (siehe Änderungen), auf main und live noch der alte Stand |
| Deal-Video "Kurz erklärt" | `dma-buchung/src/index.html` Zeile 103 bis 122 (Abschnitt `#erklaert`, Video Zeile 111, Titel Zeile 113 und 119). Datei `public/video/dma-deal-lessisa.mp4`. Im Repo liegt schon ein zweites Video `public/video/urban-foundation-explainer.mp4`, genutzt in `src/js/ui/format.js` Zeile 4 |
| Zahl der Classes | fest im Text: `dma-buchung/src/index.html` Zeile 160 ("40+ Classes"), 178 ("40+ Kurse pro Woche"), 192 ("40+"), Zeile 145 (Preistext mit Kurszahl), `dma-theme/theme/front-page.php` Zeile 22 ("Über 40 Classes"). Gerechnet aus der JSON: `dma-theme/theme/inc/location-page.php` Zeile 28 und 41 über `dma_classes_at` in `inc/data.php` Zeile 57 (zählt Beginner, Regular, Performer: 46 Zeilen Augsburg, 28 Landsberg, Zeilen mit `ab` und `bis` können doppelt zählen) |
| Einwilligung und Pixel, probestunde | `dma-buchung/src/js/tracking.js` (Schlüssel `dma_consent` Zeile 13, Pixel lädt nur mit Zustimmung Zeile 78 bis 98, Fenster Zeile 151 bis 170), Aufruf in `main.js` Zeile 331 und `stundenplan.js` Zeile 339, Stil `styles/main.css` ab Zeile 2248. Server-Kopie an Meta: `public/api/capi.php`. Herkunft ohne Cookies: `src/js/source.js`, `public/api/src.php`, Auswertung `public/api/report.php` |
| Einwilligung und Tracking, dma.dance | nicht im Repo. Google und Meta kommen aus WordPress-Plugins (Site Kit, PixelYourSite) und aus zwei fest eingetragenen Schnipseln im WordPress-Backend, das Theme enthält kein Einwilligungsfenster. Im Repo sendet nichts an Meta oder Google. Stand und Kaufweg der Gutscheine: Abschnitt "Gutschein-Tracking (Stand 09.12.2026)" |
| Google Fonts | probestunde lädt sie von extern (`src/index.html` Zeile 18 bis 20, ebenso stundenplan und danke). Das Theme liefert Schriften selbst aus |
| Impressum, Datenschutz | Links in `dma-buchung/src/index.html` Zeile 227 und 228, `theme/footer.php` Zeile 53 und 54. Inhalt liegt in WordPress (Elementor), nicht im Repo |

### Geheimnisse (Prüfung 09.12.2026)

Keine Schlüssel, Passwörter oder Tokens im Klartext gefunden (Mustersuche über alle 158 Dateien, auch Prototyp und Doku). `.env.example` enthält nur den Firmen-Login von SimplyBook (öffentlich), sonst leere Felder. Meta-Schlüssel, Report-Schlüssel und Mollie-Schlüssel liegen auf dem Server oder in WordPress, nicht im Repo. `.gitignore` deckt `.env*`, Schlüsseldateien und `theme/data/` ab. Grenze der Prüfung: nur ein Commit sichtbar, die ältere Historie beider Projekte ist ungeprüft.

Im Repo liegen unter `dma-buchung/prototype/uploads/` drei WhatsApp-Bilder und alte Entwurfsdateien (Stundenplan-Vorlagen). Kein Geheimnis, aber nicht nötig für den Build.

## Design

- probestunde.dma.dance: Schrift Poppins (400, 500, 600, 700, 800) für Text, Unbounded (700, 900) und Monoton für Überschriften, alle von Google Fonts. Grundfarbe #08080e. Knöpfe mit Verlauf Violett nach Hellblau, Level-Marken Grün (Beginner), Gelb (Regular), Rot (Performer), Grau (Crew). Genaue Farbwerte und Abstände erst aus dem Code übernehmen, wenn das Repo da ist.
- Framer "DMA Redesign" nutzt dieselben Schriften (Unbounded, Monoton, Poppins, dazu Inter).
- Ton: cool, urban, authentisch (Videoguidelines), per Du.

## Bekannte Punkte

- Auf probestunde.dma.dance verlinkt ein Angebot auf checkout.moresports.io mit dem Namen "new_season_deal". Stand 08.12.2026: Der Link steht noch im Quelltext, die Seite blendet den Deal seit 01.12. aber selbst aus (Ende 30.11.2026 im Skript). Regulärer Link: checkout.moresports.io, Angebot "all_you_can_dance". Abgleich mit "Preise & Angebote" in Notion steht aus.
- Foundation-Preis: Die Seite zeigt seit 01.12.2026 69 EUR (deckt sich mit DMA Kurssystem in Notion). SimplyBook nennt für 139 und 153 weiter 49 € (siehe `playbooks/kursplan.md`). Frage an Damian läuft über den Kursplan-Agenten.
- /stundenplan/ zeigt einen festen Wochenplan. Sperrtage aus SimplyBook erscheinen dort nicht, im Assistenten schon.

## Ist-Stand 08.12.2026 (Bestandsaufnahme, nur gelesen)

Geprüft von außen (Abruf und Chromium, Handy 390 und Desktop 1440). Der Code selbst ist nicht geprüft, weil das Repo fehlt.

### probestunde.dma.dance

- Technik: statische Seiten aus einem Vite-Build. Skripte `/assets/main-*.js` (Start), `/assets/stundenplan-*.js` (Plan), gemeinsam `/assets/footer-*.js`. In `footer-*.js` liegt ein Datenobjekt mit: `meta` (gueltig_ab 2026-09-15), `ads_prefill` (Standort aus utm_campaign), `pricing`, `levels`, `locations`, `foundation_tracks`, `cohorts`, `weekly_schedule` (87 Einträge: 56 Augsburg, 31 Landsberg), `simplybook_services`, `simplybook`, `feiertage`, `stil_texte`, `kids_texte`. Das ist die Datenquelle für Stundenplan und Assistent. Datei im Repo: fehlt bis das Repo da ist.
- Hoster: IP 213.133.104.71, Server-Kennung "HTTP Server". Name des Hosters und Weg des Hochladens: fehlt. Kopfzeile last-modified der Startseite: 08.12.2026 19:26 GMT.
- Ladezeit (Chromium, ohne Cache): Start Handy 5,2 s bis load (zweiter Lauf Desktop 2,0 s), 239 KB, 11 Dateien. Stundenplan 0,6 bis 1,0 s, 136 KB. Erklärvideo `/video/dma-deal-lessisa.mp4` 8,6 MB, lädt erst auf Klick.
- Konsole: keine Fehler auf Start und /stundenplan/ (Handy und Desktop). Kein seitliches Scrollen auf dem Handy.
- Einwilligung: eigenes Fenster ("Alle akzeptieren" / "Nur notwendige"), Meta Pixel lädt erst nach Zustimmung. Vor der Zustimmung keine Anfrage an Dritte außer Google Fonts.
- Sprache: Deutsch und Englisch umschaltbar im Assistenten.
- Assistent, geprüft bis Schritt 5 von 7 (Terminauswahl), ohne Daten, nichts gesendet, Buchung und Make.com im Test gesperrt: Standort, Alter, Erfahrung, Style, Termin. Weg "Ich starte neu" hat 8 Schritte und empfiehlt den Foundation Kurs. Termine kommen live (gezeigt: Urban Dance Regular Do 10.12. 17:00 und So 13.12. 16:00). Keine Fehler.
- Links: Impressum, Datenschutz, Logo, Video, Bilder antworten mit 200. `/robots.txt` und `/sitemap.xml` fehlen (404). checkout.moresports.io ließ sich aus der Cloud nicht prüfen (vom Netz der Sitzung gesperrt).
- Preislogik im Skript: Foundation 49 EUR bis 30.11.2026, danach 69 EUR. Dance Flat Deal 69 statt 79 EUR bis 30.11.2026. Beides schaltet die Seite seit 01.12. selbst um: Deal-Kasten und Deal-Leiste sind weg, Foundation zeigt 69 EUR.
- Sperrtage im Skript (`feiertage`): 03.10., 01.11., 21.11., 12.12., 25.12., 26.12.2026, 01.01., 06.01.2027 und weitere Feiertage 2027. Der Betriebsurlaub 27.12. bis 05.01. steht dort nicht.

### Stundenplan der Seite gegen Master und SimplyBook

- Augsburg: alle 54 Zeilen des MASTER STUNDENPLAN (Stand 17.10.2026) stimmen mit `weekly_schedule` überein (Tag, Zeit, Studio, Kurs, Level). Die Service-IDs der Seite (26 Stück) decken sich mit der Liste in `playbooks/kursplan.md`.
- Landsberg: keine Notion-Seite, Vergleich nur mit SimplyBook. 18 Service-IDs der Seite decken sich mit SimplyBook. Abweichung: Service 174 "Teens Dance Regular" ist auf der Seite geschlossen (Do 17:00 ist laut Skript seit 05.11.2026 "Teens Crew", nur auf Einladung), in SimplyBook hat 174 aber weiter den Wochenplan Do 17:00 bis 18:00.
- Landsberg Di 20:15 Urban Dance Ü30 wechselt laut Seite am 12.01.2027 von Beginner auf Regular (derselbe Service 169).
- Einzelne Wochenpläne der übrigen Services in SimplyBook sind nicht geprüft (Stichproben: 177 durch den Kursplan-Agenten, 174 hier).

### dma.dance

- WordPress mit Elementor. Die Startseite zeigt denselben Assistenten wie probestunde.dma.dance ("Schritt 1 von 7").
- Ladezeit: 3,7 s bis load. Gewicht auf dem Handy 6,8 MB (57 Dateien), Desktop 1,7 MB.
- Beim ersten Aufruf, ohne Klick auf eine Einwilligung, fordert die Seite Skripte von googletagmanager.com (GT-P3HWPBS, G-Y8G5WBTQXF) und connect.facebook.net (fbevents.js) an. Ein Einwilligungsfenster war im Test nicht zu sehen. Nur gemeldet, nichts geändert.
- Sonst keine Fehler in der Konsole (die gemeldeten Fehler sind die in der Cloud gesperrten Tracking-Adressen).

### Framer "DMA Redesign" (ID Sn82WIRBuRKHCU0IlHmd)

- Zwei Seiten, beide nur Desktop (kein Handy-Breakpoint): "Variante A · Neon Stage" (Pfad /, ID augiA20Il, 197 Textblöcke) und "Variante B · Neon Editorial" (Pfad /variante-b, ID Q9hKOM2sj, 180 Textblöcke). Beides Entwürfe einer neuen Startseite für dma.dance.
- Keine Komponenten, kein CMS, keine Vorlagen, kein eigener Code, kein Tracking. Nur der Zweig main.
- Nicht veröffentlicht: keine Produktions-Adresse, keine Versionen. Seitentitel noch "My Framer Site".
- Texte im Entwurf weichen von der Live-Seite ab: "1.100+ glückliche Mitglieder" (live "1.200+"), "Dance Flat ab 69 €/Monat" (live 79 EUR, der Deal mit 69 EUR endete am 30.11.2026).

### Was ich als Erstes verbessern würde (nach Wirkung auf Buchungen)

1. Abschnitt "Kurz erklärt" auf der Startseite: Dort läuft noch das Video "New Dance Season Deal" (43 Sek), der Deal ist seit 30.11. vorbei. Ersetzen durch ein Video zur Probestunde oder den Abschnitt ausblenden.
2. Zahlen vereinheitlichen: "40+ Classes", "bis zu 42 Kursen pro Woche" (Start), "49 Classes pro Woche" (Notion Master). Eine Zahl aus Notion, überall gleich.
3. Betriebsurlaub 27.12. bis 05.01. in die Sperrtage der Seite aufnehmen und im Stundenplan sichtbar machen, damit niemand einen Termin erwartet, den es nicht gibt (zusammen mit dem Kursplan-Agenten, der SimplyBook sperrt).
4. Erster Aufruf auf dem Handy: 5,2 s bis load. Titelbild und Schriften prüfen (drei Schriftfamilien von Google Fonts, Titelbild von dma.dance), Ziel unter 2,5 s.
5. `robots.txt` und `sitemap.xml` ergänzen, und klären, ob probestunde.dma.dance und der Assistent auf dma.dance aus demselben Build kommen (sonst laufen Daten auseinander).

Nachtrag 09.12.2026 zu den offenen Punkten:

- Gleicher Build? Geklärt: Nein, zwei getrennte Wege, aber dieselbe JSON. dma.dance hat keinen eigenen Assistenten, nur die ersten zwei Schritte als Links. Gefahr bleibt, wenn nach einer JSON-Änderung nur eine Seite veröffentlicht wird.
- Hoster geklärt: Hetzner Webhosting, beide Seiten auf demselben Konto.
- last-modified der Startseite probestunde: 08.12.2026 19:34 GMT. `meta.stand` in der JSON: 2026-12-08. Passt zum Commit vom 08.12.
- `robots.txt` und `sitemap.xml` fehlen auch im Repo (`dma-buchung/public/`).
- Make.com: Der Aufruf aus dem Frontend betrifft nur Landsberg-Kontakt und Femme-Warteliste. Die WhatsApp-Follow-ups hängen an SimplyBook (Callback bei Buchung). Für Tests heißt das: Jede echte Buchung löst WhatsApp aus, auch ohne Make-Adresse im Build.
- Punkt 1 der Liste ist klein: ein Abschnitt in einer Datei, ein Ersatzvideo liegt schon im Repo. Punkt 3 ist eine reine JSON-Änderung (14 Einträge), braucht aber beide Deploys.

## Änderungen

| Datum | Zweig, Commit | Was | Stand |
| --- | --- | --- | --- |
| 09.12.2026 | `claude/schliesszeit-2026`, 16f401f | Schließzeit 24.12.2026 bis 10.01.2027: 14 fehlende Tage als "Betriebsferien" (beide Standorte) in `dma-buchung/data/dma_pathway_data.json` unter `feiertage.tage` ergänzt (jetzt 34 Einträge, Zeile 2199 bis 2342), `meta.stand` auf 2026-12-09 (Zeile 5). Bilder: `freigaben/2026-12-09-schliesszeit/` | gepusht, nicht gemergt, nicht live. Wartet auf Damians Wort, dann beide Deploys |
| 09.12.2026 | `web/2026-12-09-gutschein-tracking`, 2c298ed | Gutschein-Tracking: ruhenden eigenen Purchase-Aufruf in `dma-theme/plugins/dma-gutscheine/inc/checkout.php` (alt Zeile 226 bis 231) entfernt, weil PixelYourSite Purchase schon sendet und ein zweiter Aufruf doppelt zählen würde. Kein neues Tracking, nichts Sichtbares | gepusht, nicht gemergt, nicht live. Eilt nicht, kann mit dem nächsten Theme-Deploy mit |
| 11.12.2026 | `web/2026-12-11-deploy-actions`, 7ae47b0 und 206b825 | Deploy über GitHub Actions: Workflows `pruefung.yml` und `deploy.yml`, Probelauf `DRY_RUN=1` in beiden Deploy-Skripten (siehe "Deploy über GitHub Actions") | gepusht, nicht gemergt. Wartet auf Damian: Secrets, Umgebung production, Merge |
| 15.12.2026 | `web/2026-12-15-minis-raus`, 01d2f66, 880f7f8, 77c6d6a (von origin/main 68e3100) | Minis Dance ab 4 raus (Damian 15.12.: ab 2027 nicht mehr beworben, Kurs endet zu den Osterferien 2027). JSON: Zeile So 15:00 (Service 158), Eintrag 158 in `simplybook_services`, `kids_texte` entfernt. Assistent: Altersgruppe "Unter 6" (`minis`) aus `AGES` in `data.js` und aus `theme/parts/quickstart.php`. Texte "ab 4" auf "ab 6" (nächste Gruppe Kids Dance ab 6, Notion DMA Kurssystem): `src/index.html`, `front-page.php` (3), `location-page.php` (2), `page-gutscheine.php` (2). Regel in beiden CLAUDE.md angepasst. Bilder und `theme.diff`: `freigaben/2026-12-15-minis-raus/` | gepusht, Prüfung grün, nicht gemergt, nicht live. Braucht beide Deploys (JSON) |

### Minis Dance ab 4 (Stand 15.12.2026)

- SimplyBook-Service 158, Kategorie 21, So 15:00 Augsburg, Studio 2. Nach dem Merge steht 158 nirgends mehr im gebauten Stand der Website. In SimplyBook bleibt der Service bestehen (Teilnehmer bis Ostern); ob er dort sichtbar und direkt buchbar bleibt, entscheidet der Kursplan-Agent mit Damian.
- Bewusst nicht geändert: `dma-buchung/public/api/report.php` Zeile 45 (Beschriftung `minis` für alte Herkunfts-Einträge, nur intern mit Schlüssel), `dma-buchung/prototype/` (Archiv, wird nicht gebaut), `docs/api-notes.md` (Verlauf mit 158).
- Altersraster: 5 statt 6 Kacheln. probestunde Desktop 3 plus 2, Handy 2, 2, 1; dma.dance Schnellstart 2, 2, 1. Nichts verschoben, eine Lücke rechts unten.
- Notion DMA Kurssystem (Stand 02.11.2026) nennt Minis noch bei Kids und im Angebot Augsburg.

### So prüfe ich Sperrtage lokal (ohne Buchung)

`npm run dev` ohne `.env.local`: Der Assistent zeigt dann die Termine aus der JSON ohne Abgleich mit SimplyBook (main.js Zeile 91 bis 94, nur im Dev-Modus), es geht keine Anfrage an SimplyBook oder Make. Uhr in Playwright stellen (`page.clock.setFixedTime`), Direktlink `/?loc=augsburg&age=adult&style=hiphop&level=beginner` öffnet die Terminwahl. Der Assistent schaut immer nur 14 Tage ab morgen voraus. Im gebauten Stand ohne Schlüssel zeigt er stattdessen "Buchungssystem nicht erreichbar".

Live filtert der Assistent zusätzlich gegen die freien Zeiten in SimplyBook. Ist ein Tag dort gesperrt, erscheint er auch ohne Eintrag in der JSON nicht. Die JSON ist die zweite Sicherung.

## Gutschein-Tracking (Stand 09.12.2026)

Live geprüft mit Chromium auf https://dma.dance/gutscheine/ bis zur Kassenseite, ohne Daten, nichts abgesendet. Die Danke-Seite ist nur aus Code und Pixel-Zahlen hergeleitet.

- Wer sendet: PixelYourSite Free 11.4.8 (WordPress-Plugin, nicht im Repo), WooCommerce-Anbindung an, Server-Kopie (Conversions API) an, jede Meldung mit eigener event_id (UUID), die Browser und Server teilen. Pixel 553068528208679.
- Kaufweg: Seitenaufruf = PageView. Auswahl auf der Seite = nichts. Klick "Jetzt kaufen" = AddToCart (Wert des Gutscheins, EUR, Produkt-ID) und auf /kasse/ InitiateCheckout (Wert mit Geschenkbox, EUR). Danke-Seite = Purchase von PixelYourSite (am 07.12. kamen 4 an, 3 davon auch als Server-Kopie). Das Plugin dma-gutscheine sendet selbst nichts.
- Derselbe Pixel hängt auch an probestunde.dma.dance. ViewContent, InitiateCheckout und Lead im Pixel kommen überwiegend von dort. Gutschein-Ereignisse erkennt man an der Adresse dma.dance/kasse/ oder am Inhalt "DMA Gutschein: ...".
- Zusätzlich steht im WordPress-Backend ein fester Pixel-Schnipsel (init plus PageView ohne event_id) und ein fester Google-Schnipsel (G-Y8G5WBTQXF) neben Site Kit (GT-P3HWPBS, AW-1002252140). Jeder Seitenaufruf meldet deshalb zwei PageView im Browser.
- Einwilligung: kein Fenster. Meta Pixel, Cookies (_fbp, pys_*) und Server-Kopie laufen ab dem ersten Aufruf. Google läuft im Consent Mode mit "denied" und wird nie auf "granted" gestellt. Das Plugin "WP Consent API" ist da, aber ohne Einwilligungs-Plugin dahinter (alles gilt als erlaubt).
- UTM-Werte der Anzeige landen als verstecktes Feld an der Bestellung (`_dma_gs_utm_source` usw.), sind im Backend aber nirgends sichtbar.
- Nicht prüfbar aus der Cloud: der PHP-Code von PixelYourSite (wordpress.org gesperrt), also ob Purchase bei jedem Status und nur einmal je Bestellung feuert. Prüfweg: Testbestellung, Events Manager.

### Purchase doppelt vom Server (Prüfung 14.12.2026)

Anlass: 13.12. 1 Gutschein-Verkauf (399 €), Pixel zeigt 3 Purchase (Stunde ab 10:00, dma.dance): 1 Browser, 2 Server.

- Belegt im Repo (origin/main 7b0df06): Nichts im Repo sendet einen Purchase an den Server. `dma-gutscheine` hat nur den toten Browser-Aufruf in `inc/checkout.php` Zeile 226 bis 231 (fbq, eventID `order-<id>`, läuft nie, weil der Parameter `consent` nirgends gesetzt wird). Kein Hook an Zahlung, Status oder Mollie sendet an Meta (`codes.php` 138 bis 146 erzeugt nur Codes, `dma-foundation-pay` leitet nur zurück). Theme und mu-plugin: kein "Purchase", "graph.facebook.com", "fbq(".
- `~/.dma-meta-capi.php` liest nur `dma-buchung/public/api/capi.php` (probestunde). Der nimmt nur Meldungen an, deren Seite `probestunde.dma.dance` ist (Zeile 14, 47, 58), kann also keine dma.dance-Meldung erzeugen.
- Zweig `web/2026-12-09-gutschein-tracking` entfernt nur den toten Browser-Aufruf: berührt die Server-Meldungen nicht, löst und verschlimmert nichts.
- Meta, gelesen 14.12.: Purchase gab es in den letzten 8 Tagen nur am 07.12. (19 Uhr: 1 Browser, 2 Server; 20 Uhr: 1 Server) und 13.12. (10 Uhr: 1 Browser, 2 Server). Muster 1 plus 2 also schon vor dem 13.12. (Der Eintrag oben "07.12.: 4, davon 3 vom Server" war anders aufgeschlüsselt, heute 1 Browser, 3 Server.) Purchase-Serverdaten mit E-Mail, Telefon, Name zu 100 % (kommen aus der Bestellung, der Browser schickt keine). Keine Kampagne nutzt Purchase, 09. bis 13.12. kein Kauf einer Anzeige zugeordnet.
- PixelYourSite live jetzt 11.4.9 (am 09.12. noch 11.4.8). Einstellungen aus `pysOptions`: Server-Kopie an, Server-Kopien statischer Ereignisse über den Browser (`ajaxForServerStaticEvent` 1), neuer Sammelweg `/wp-json/pys/v1/events`, Ausweichweg `/wp-json/pys-facebook/v1/event`, erweiterter Abgleich im Browser aus. Im Skript `public.js`: je Ereignis eine Server-Kopie mit derselben event_id wie der Browser. Ausnahme: scheitert der Sammelweg (fetch abgelehnt), schickt das Skript nach 1 Sekunde dieselbe Meldung über den Ausweichweg nochmal, mit derselben event_id.
- Nicht prüfbar aus der Cloud: der PHP-Teil von PixelYourSite (ob er Purchase zusätzlich selbst sendet, etwa bei Zahlung oder Statuswechsel, und mit welcher event_id), die Plugin-Liste in WordPress, die event_id der einzelnen Meldungen. Das Meta-Werkzeug liefert dafür keine Aufschlüsselung.
- Werkzeug-Hinweis: `ads_get_dataset_stats` liefert bei Zeiträumen über einen Tag leer zurück, deshalb je Tag einzeln abfragen.

So prüfe ich das wieder: Chromium mit normalem Browser-Kennzeichen und `--disable-blink-features=AutomationControlled` starten (PixelYourSite überspringt sonst alles als Bot), `window.fbq.queue` und `window.dataLayer` je Schritt auslesen (die Tracking-Adressen selbst sind in der Cloud gesperrt, die Aufrufe bleiben in der Warteschlange lesbar). Die Adressen `/wp-json/pys/` UND `/wp-json/pys-facebook/` im Test sperren, sonst gehen die Server-Kopien des Testbesuchs wirklich an Meta. Der Sprung in die Kasse legt nur einen Warenkorb in der Sitzung an, keine Bestellung.

## Notizen von Damian

(noch keine)
