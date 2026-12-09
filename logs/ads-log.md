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

### 2026-12-09 16:10 | Ads-Agent | UMSETZEN (Gutschein-Anzeige: Budget und Veröffentlichen) | Status: OK

- Freigabe Damian 09.12.2026: "Gerne mehr Budget. Und veröffentlichen". Zahl 30 € je Tag vom Manager festgelegt.
- Vorher gelesen (Entwurf): Kampagne 52545430177106, Anzeigengruppe 52545430206506, Anzeige 52545430286506, Creative 4145171675618193. Unverändert gegenüber dem Anlegen: Text, Überschrift, Link https://dma.dance/gutscheine/, Bild, Button SHOP_NOW, Zielgruppe Augsburg und Landsberg je 25 km, 18 bis 65, Laufzeit 10.12.2026 06:00 bis 22.12.2026 23:59, Budget 15 €.
- Geändert: Tagesbudget der Kampagne im Entwurf 15 € auf 30 €. Sonst nichts.
- Veröffentlicht 16:06 über ads_activate_entity mit object_ids genau dieser drei Objekte.
- Zurückgelesen live: Kampagne ACTIVE, 30 € je Tag, Start 10.12.2026 06:00, Ende 22.12.2026 23:59, Lieferung pending (geplant). Anzeigengruppe ACTIVE, geplant, Ende 22.12.2026 23:59. Anzeige ACTIVE, effective_status zuerst IN_PROCESS, um 16:12 PENDING_REVIEW (bei Meta in Prüfung, noch nicht genehmigt).
- Gegenprobe: Liste aller Kampagnen, Anzeigengruppen und Anzeigen mit laufendem Status vor und nach dem Veröffentlichen verglichen. Neu sind nur die drei Gutschein-Objekte, alle anderen mit gleichem Status und gleicher updated_time. Aktivitätsprotokoll 09.12.: nur Einträge zu den drei Gutschein-Objekten.
- Auffällig: Im Konto liegt ein älterer, unveröffentlichter Entwurf an der Anzeigengruppe Landsberg Cold 52537508895906 (Targeting, Alter 18 bis 55), Stand Mitte November. Nicht mitveröffentlicht, nicht verworfen, liegt weiter als Entwurf.
- Auffällig: Live nennt Meta bei den Standort-Arten zusätzlich "frequently_in" und liefert auch im Audience Network (Advantage-Platzierungen).
- Regelhinweis: plus 100 % statt höchstens plus 20 %. Ausgeführt, weil die 15 € nie live waren (Startbudget eines Entwurfs, kein Schritt an einer laufenden Kampagne) und der Manager die Zahl ausdrücklich vorgab. An den Manager gemeldet.
- Prüfdatum 14.12.2026. Nächste Änderung an der Kampagne frühestens 16.12.2026.
