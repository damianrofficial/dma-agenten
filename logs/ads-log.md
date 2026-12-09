# Protokoll Ads-Agent

Angelegt 08.12.2026. Ein Eintrag je Lauf, neueste unten.

### 2026-12-08 | Einrichtung (nur gelesen, durch die Einrichtungs-Sitzung) | Status: OK

- Konto 301180716 über den Meta-Connector gelesen: 1 Kampagne aktiv, Ausgaben letzte 30 Tage 7.100,63 € (Tabelle im Playbook).
- Nichts geändert.

### 2026-12-08 | Ads-Agent | BESTANDSAUFNAHME | Status: TEILWEISE

- Gelesen (nur Konto 301180716): Kampagnen, Anzeigengruppen, Anzeigen der letzten 90 Tage, Creatives (Texte), Pixel, Pixel-Ereignisse 28 Tage, eigene Conversions, Zielgruppen (nur Namen), Aktivitätsprotokoll ab 01.11.
- Ergebnis: 4 Kampagnen mit Ausgaben, 15.729,66 € in 90 Tagen. Lead-Kampagnen 15.292,92 €, 122 Website-Leads, 125,35 € je Lead (Augsburg 124,55 €, Landsberg 132,74 €).
- Seit 01.12. läuft nichts: alle Anzeigengruppen endeten am 30.11., RETARGETING steht auf "aktiv", liefert aber nicht.
- Messung: alle Lead-Kampagnen optimieren auf Pixel-Ereignis Lead (DMA Pixel 553068528208679), das auf probestunde.dma.dance/ feuert. 307 Lead-Ereignisse in 28 Tagen, davon rund 60 bis 70 in der Woche ohne Werbung. Schedule feuert fast nie (2 in 28 Tagen).
- Auffällig: nur 6,6 % der Link-Klicks werden als Seitenaufruf gezählt. Frequenz 90 Tage Augsburg Cold 6,71, Retargeting 8,15.
- Fehlt: Zielseiten je Anzeige (Connector liefert link_url nicht), Auslöser des Lead-Ereignisses, Pixel im Checkout. Deshalb TEILWEISE.
- Playbook ergänzt (Bestandsaufnahme, Messung, Zielgruppen, Feldnamen, offene Punkte an Texten).
- Nichts geändert, nichts angelegt.

### 2026-12-09 | Ads-Agent | UMSETZEN (Gutschein-Anzeige als Entwurf) | Status: TEILWEISE

- Auftrag Damian: "Erstelle eine ad für unsere Gutscheine: https://dma.dance/gutscheine/". Fakten nur von der Seite und aus dem Plugin dma-gutscheine (gelesen).
- Angelegt im Konto 301180716 als Entwurf (DRAFT, nicht live, 0 €): Kampagne 52545430177106, Anzeigengruppe 52545430206506, Anzeige 52545430286506, Creative 4145171675618193, Bild b27459306f13a4e4cefffb65974d2a43.
- Der Connector arbeitet in diesem Konto im Entwurfsmodus: kein PAUSED möglich, Veröffentlichen schaltet sofort ACTIVE. Zurückgelesen: alle drei Objekte Entwurf, geprüft, ohne Fehler. Live gibt es keine Kampagne mit "Gutschein" im Namen.
- Ziel Traffic mit Optimierung auf Seitenaufrufe, weil Purchase nur 4 Ereignisse (07.12.) und seither 0.
- Vorschlag (nicht bestätigt): 15 € je Tag, 10.12. bis 22.12.2026, Augsburg und Landsberg je 25 km.
- TEILWEISE, weil das eigene Motiv nicht hochgeladen werden konnte (rupload.facebook.com in der Cloud-Umgebung gesperrt). In der Anzeige steckt das Geschenkbox-Foto von der Gutschein-Seite. Motive und Vorschauen: freigaben/2026-12-09-gutschein-ad/.
- Auffällig: Der Parameter `consent` für das Kauf-Ereignis des Plugins wird von der Gutschein-Seite nicht gesetzt (laut Klon). Kauf-Messung prüfen lassen (Web-Agent).
- An Bestehendem nichts geändert, nichts aktiviert, nichts gelöscht.
