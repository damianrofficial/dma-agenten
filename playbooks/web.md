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
| Redesign | Framer-Projekt "DMA Redesign", ID Sn82WIRBuRKHCU0IlHmd, angelegt 24.10.2026 | Framer | Framer-Connector verbunden. Stand und Zweck des Projekts: fehlt (Frage an Damian, ob es dma.dance ersetzen soll) |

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

- probestunde.dma.dance: Schrift Poppins (400, 500, 600, 700), Grundfarbe #08080e. Rest bei der Bestandsaufnahme aus dem Code übernehmen.
- Ton: cool, urban, authentisch (Videoguidelines), per Du.

## Bekannte Punkte

- Auf probestunde.dma.dance verlinkt ein Angebot auf checkout.moresports.io mit dem Namen "new_season_deal". Ob das Angebot noch gilt, mit "Preise & Angebote" in Notion abgleichen.
- /stundenplan/ zeigt einen festen Wochenplan. Sperrtage aus SimplyBook erscheinen dort nicht, im Assistenten schon.

## Änderungen

(noch keine durch den Agenten)

## Notizen von Damian

(noch keine)
