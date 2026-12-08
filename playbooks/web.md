# Playbook Web

Angelegt 08.12.2026. Der Web-Agent ergänzt, der Manager trägt Damians Entscheidungen ein.

## Auftrag (Damian, 08.12.2026)

"kümmert sich um die website und nimmt veränderungen vor. bis jetzt lief das dma website projekt auf diesem rechner. es wäre doch besser wenn dieser über cloud laufen würde oder nicht?"

Antwort: Ja. In der Cloud läuft der Agent auch, wenn der Rechner aus ist, der Manager kann ihn aufrufen, und jede Änderung ist in Git nachvollziehbar und rückholbar. Voraussetzung: Der Code liegt in einem GitHub-Repo.

## Die drei Baustellen

| Was | Adresse | Technik (gelesen 08.12.2026) | Zugang des Agenten |
| --- | --- | --- | --- |
| Landingpage, Buchungsassistent, Stundenplan | https://probestunde.dma.dance und /stundenplan/ | eigenes Projekt, mit Vite gebaut (gebündelte Skripte unter /assets/), Schrift Poppins, dunkler Grund #08080e. Der Assistent spricht direkt mit der öffentlichen SimplyBook-Schnittstelle (freie Zeiten, Buchung) und ruft danach Make.com auf | fehlt: Code liegt auf Damians Rechner (Damian-PC-NZXT), noch nicht in GitHub |
| Hauptseite | https://dma.dance | WordPress mit Elementor, Theme "dma", dazu WooCommerce, PixelYourSite, Site Kit, Instagram-Feed | fehlt ("Nur Damian" laut Tools & Zugänge). Für Schreibzugriff: WordPress-Anwendungspasswort als Netzwerk-Geheimnis, wie bei siprego.de |
| Redesign | Framer-Projekt "DMA Redesign", ID Sn82WIRBuRKHCU0IlHmd, angelegt 24.10.2026 | Framer | Framer-Connector verbunden. Stand siehe "Ist-Stand 08.12.2026": zwei Entwürfe, nicht veröffentlicht. Zweck: fehlt (Frage an Damian, ob es dma.dance ersetzen soll) |

## Repo dma-website

**fehlt.** Schritte für Damian, einmalig am Rechner Damian-PC-NZXT in Claude Code im Website-Projekt:

1. Prüfen, dass keine Geheimnisse im Projekt liegen (`.env` und Ähnliches in `.gitignore`).
2. Privates GitHub-Repo `dma-website` anlegen und das Projekt pushen.
3. Dem Manager sagen "dma-website ist oben". Der Manager hängt das Repo an seine Sitzung, der Web-Agent macht die Bestandsaufnahme.

Der Rechner selbst lässt sich nicht aus der Cloud ansteuern: Der Ordner "Claude Code" steht zwar in der Liste für Remote Control, wird aber Cloud-Sitzungen nicht angeboten (Stand 08.12.2026).

Pfad in der Sitzung nach dem Anhängen: fehlt.

## So wird veröffentlicht

fehlt (steht im Projekt auf dem Rechner). Bei der Bestandsaufnahme eintragen: Build-Befehl, Ziel (Hoster, Ordner), wer auslöst.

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

## Änderungen

(noch keine durch den Agenten)

## Notizen von Damian

(noch keine)
