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

### 2026-12-09 19:58 | Ads-Agent | UMSETZEN (Gutschein-Kampagne: Startzeit vorgezogen) | Status: OK

- Freigabe Damian 09.12.2026: "Starte die Kampagne schon heute".
- Vorher gelesen 19:51: Kampagne 52545430177106 ACTIVE, Lieferung pending (has_ad_set_scheduled), 30 € je Tag, Start 10.12.2026 06:00, Ende 22.12.2026 23:59, letzte Änderung 09.12. 16:07. Anzeigengruppe 52545430206506 ACTIVE, pending (scheduled), Start 10.12.2026 06:00, Ende 22.12.2026 23:59. Anzeige 52545430286506 ACTIVE, effective_status ACTIVE, pending (ad_set_scheduled). Ausgaben und Impressionen heute: keine.
- Die Startzeit steht an der Anzeigengruppe. An der Kampagne ist start_time nur lesbar (abgeleitet aus den Anzeigengruppen).
- Geändert: nur start_time der Anzeigengruppe 52545430206506, alt 10.12.2026 06:00, neu 09.12.2026 19:55. Über ads_update_entity gestaged (is_draft true, keine Fehler), dann 19:51 veröffentlicht über ads_activate_entity mit object_ids genau dieser Anzeigengruppe. Meta hat die Zeit ohne Fehler angenommen.
- Zurückgelesen live: Anzeigengruppe Start 09.12.2026 19:55, Ende 22.12.2026 23:59 unverändert, Zielgruppe und Platzierungen feldgleich mit vorher. Kampagne Start 09.12.2026 19:55 (abgeleitet), Ende 22.12.2026 23:59, Tagesbudget 30 € unverändert. Anzeige unverändert (updated_time weiter 16:10, Creative 4145171675618193).
- Lieferstatus 19:56 und 19:58: Kampagne, Anzeigengruppe und Anzeige jeweils status ACTIVE, Lieferung pending mit Unterstatus "preparing" (vorher "scheduled"). Ausgaben und Impressionen heute bis 19:58: der Connector liefert noch keine Werte (0). Auslieferung also noch nicht sichtbar angelaufen.
- Restbudget heute laut Connector (budget_remaining der Kampagne): 5,10 € (vor der Änderung 30 €). Meta kürzt das Tagesbudget am ersten Tag offenbar anteilig auf die Reststunden.
- Gegenprobe: Aktivitätsprotokoll seit 16:30 enthält genau einen Eintrag (Ad set schedule updated, 52545430206506, alt 10.12. 06:00, neu 09.12. 19:55, Ende gleich). Zuletzt geänderte Kampagnen, Anzeigengruppen und Anzeigen: außer Gutschein-Kampagne und Gutschein-Anzeigengruppe trägt nichts ein Datum von heute. Entwurf an Landsberg Cold 52537508895906 liegt unverändert als Entwurf (gleicher Zeitstempel, nicht veröffentlicht, nicht verworfen).
- Regelhinweis: zweite Änderung an derselben Kampagne am selben Tag, die 7-Tage-Regel ist damit nicht eingehalten. Ausgeführt auf Damians ausdrückliches Wort und weil die Kampagne noch nie geliefert hat. Nächste Änderung frühestens 16.12.2026, Prüfdatum bleibt 14.12.2026.

### 2026-12-10 19:15 | Ads-Agent | UMSETZEN (Gutschein-Kampagne: Reel und Static Ads) | Status: TEILWEISE

- Auftrag Damian 10.12.2026: Reel DgxKzZCKTEO in die Gutschein-Kampagne, dazu neue Static Ads mit Tanzbildern und Hooks (Teenager, Bestie, Tanzen schenken).
- Vorher gelesen: Kampagne 52545430177106 ACTIVE, 30 € je Tag, Ende 22.12.2026 23:59, letzte Änderung 09.12. 19:52. Anzeigengruppe 52545430206506 ACTIVE, liefert, Lernphase laut Connector abgeschlossen (SUCCESS). Anzeige 52545430286506 ACTIVE, letzte Änderung 09.12. 16:10.
- Reel: gefunden im Konto dmadancestudios (Medien-ID 18135817177685564, vom 10.12.2026, Caption zum Tanzgutschein). NICHT angelegt und nicht live. Grund 1: Connector verweigert das Bewerben des Beitrags, Berechtigung instagram_basic für das Instagram-Konto fehlt (Subcode 5152012). Grund 2: Videodatei nicht abrufbar (cdninstagram in der Cloud-Umgebung gesperrt), Prüfung auf erkennbare Minderjährige deshalb nicht möglich.
- Static Ads: 6 Motive gebaut (je Hook 1080x1350 und 1080x1920), hochgeladen (Upload geht jetzt), 3 Creatives mit Platzierungsvarianten, 3 Anzeigen als Entwurf in Anzeigengruppe 52545430206506: 52545754868506 (Teenager), 52545754881706 (Bestie), 52545754885906 (Tanzen schenken). Alle geprüft ohne Fehler. KI-Kennzeichnung gesetzt, weil die Website-Bilder KI-erzeugt wirken.
- Fakten: Gutschein-Seite am 10.12. frisch gelesen, textgleich mit 09.12. Notion DMA Kurssystem gelesen (Stand 02.11.2026): die meisten Styles ab 12, Female und Heels ab 16, Kids ab 4, Teens Dance 12 bis 15 nur Landsberg. Friend Pass nur in den Paketen 199 € und 399 €.
- Gegenprobe: Aktivitätsprotokoll 10.12. leer. Live-Anzeige unverändert (updated_time 09.12. 16:10). Entwürfe im Konto: die drei neuen Anzeigen und der alte Entwurf an Landsberg Cold 52537508895906 (unverändert, gleicher Zeitstempel).
- Vorschau als Bild nicht möglich (business.facebook.com gesperrt, Connector liefert nur Links). Links in freigaben/2026-12-10-gutschein-static/vorschau-links.txt, gültig bis etwa 17.12.
- Regelhinweis: Veröffentlichen der neuen Anzeigen wäre eine Änderung an der Kampagne vor dem 16.12.2026 (7-Tage-Regel) und kann die Lernphase neu starten.

### 2026-12-11 08:50 | Ads-Agent | AUSWERTUNG (Gutschein-Werbung Vorjahr) | Status: TEILWEISE

- Auftrag Damian: "Schau nach wie wir die Gutscheine letztes Jahr beworben haben. Wir hatten ziemlich schnell viele Verkäufe". Nur gelesen, nur Konto 301180716. Nichts geändert, nichts angelegt.
- Ergebnis: keine bezahlte Gutschein-Werbung im Vorjahr. 15.11.2025 bis 10.01.2026: 5 Kampagnen, 2.474,25 € (gleich Kontosumme, also nichts Gelöschtes mit Ausgaben), alle zu Probestunde, Baustellen Deal Landsberg, Neujahrs-Deal, Eröffnung. 0 Käufe laut Meta. 15.11.2024 bis 10.01.2025: 0 €.
- Gegenproben: Namenssuche über alle Ebenen und den ganzen Zeitraum, 244 archivierte Kampagnen durchgesehen, 20 Creative-Texte von 26.11.2025 bis 20.01.2026 gelesen, 18 Instagram-Beiträge von 06.11.2025 bis 08.01.2026 gelesen, Aktivitätsprotokoll 05.01. bis 10.01.2026 gelesen. Kein Gutschein.
- Einzige Gutschein-Kampagnen im Konto: 6114579183702 (10.12. bis 21.12.2018, Optimierung auf Purchase, 10 € je Tag, Karussell in den Shopify-Shop, "Nur 89€ statt 207€", "Nur 39€ statt 69€") und 6062050147702 (13.12. bis 24.12.2016, beworbener Facebook-Beitrag, 50 €, "Schon ab 39€"). Zahlen dazu liefert Meta nicht mehr.
- Schnell verkauft hat im Dezember 2025 der Baustellen Deal Landsberg 6893720478902 (Mitgliedschaft): 2 Abschlüsse in 2 Tagen für 37,23 €, 8 in 7 Tagen für 192,63 €, 20 bis 10.01. für 477,56 €.
- Laufende Kampagne 52545430177106 Stand 08:45: 60,64 €, 190 Link-Klicks, 167 Seitenaufrufe, 0 Käufe. Geschenkbox 92 % der Ausgaben. Pixel dma.dance: 07.12. ohne Anzeigen 20 Warenkorb und 4 Käufe, seit Kampagnenstart 3 Warenkorb und 0 Käufe.
- Auffällig: Audience Network 2.433 Impressionen an 176 Konten (Frequenz 13,82). Frequenz Teenager 4,60 und Tanzen schenken 4,41 (über dem Startwert 3,0).
- TEILWEISE, weil: Zahlen der Kampagnen von 2018 und 2016 nicht mehr abrufbar, Motive nicht ansehbar (fbcdn.net gesperrt), Stories vom Vorjahr nicht lesbar, Aktivitätsprotokoll 10.11.2025 bis 04.01.2026 nicht durchgeblättert, Pixel-Ereignisse vom Vorjahr nicht abrufbar (höchstens 28 Tage zurück).
- Playbook ergänzt: Abschnitt "Gutschein-Werbung Vorjahr". Drei Maßnahmen als "Freigabe nötig" an den Manager, nichts umgesetzt.

### 2026-12-11 09:05 | Ads-Agent | UMSETZEN (Gutschein-Kampagne: Anzeigengruppe Warm live, überarbeitete Anzeigen als Entwurf) | Status: OK

- Freigabe Damian 11.12.2026 08:52: "überarbeite die anzeigen. und ja." (im Postfach geprüft: ja = Anzeigengruppe "Warm" anlegen und live schalten).
- Vorher gelesen 08:50: Kampagne 52545430177106 ACTIVE, 50 € je Tag, Ende 22.12.2026 23:59, letzte Änderung 10.12. 20:11, 61,33 € Ausgaben, 190 Link-Klicks, 167 Seitenaufrufe, 0 Käufe. Anzeigengruppe 52545430206506 ACTIVE, Lernphase SUCCESS, letzte Änderung 09.12. 19:51. 4 Anzeigen ACTIVE (letzte Änderung 10.12. 20:31). Entwürfe im Konto: nur der alte an Landsberg Cold 52537508895906. Alle 5 Listen bei Meta "ACTIVE".
- Teil 1, live: Anzeigengruppe "Gutscheine - Warm - Augsburg + Landsberg 25km" 52545828844306 mit 4 Anzeigen (52545828856106 Geschenkbox, 52545828859506 Teenager, 52545828862906 Bestie, 52545828863706 Tanzen schenken) angelegt und 08:56 veröffentlicht über ads_activate_entity mit object_ids genau dieser 5 Objekte. Gleiche Creatives wie die kalte Gruppe, Anzeigennamen enden auf "- Warm" (utm_content unterscheidbar).
- Zielgruppe: 5 Listen eingeschlossen (Instagram-Interaktionen 19.600 bis 23.100, Facebook-Interaktionen 1.000 bis 1.100, Video Views 1.000, Website 30 Tage 20, Mitglieder 1.000), Augsburg und Landsberg je 25 km, 18 bis 65, Advantage-Zielgruppe aus. Platzierungen Facebook, Instagram, Threads, ohne Audience Network.
- Nachbesserung 08:56: Meta hatte "Advantage+ custom audience" von selbst auf An gesetzt (Auslieferung auch außerhalb der Listen). Auf Aus gestellt (targeting_relaxation_types), veröffentlicht nur mit der object_id der neuen Anzeigengruppe. Zu dem Zeitpunkt 0 Impressionen, Anzeigen noch in Prüfung.
- Zurückgelesen 09:02: Anzeigengruppe status ACTIVE, effective_status ACTIVE, Start 11.12. 08:56, Ende 22.12. 23:59, Zielgruppe wie gesetzt, beide Advantage-Schalter aus. Alle 4 Anzeigen ACTIVE, von Meta 08:59 bis 09:01 genehmigt, Lieferung "preparing", noch 0 Impressionen. Kampagne: 50 € je Tag, Ende und updated_time unverändert. Kalte Gruppe und ihre 4 Anzeigen: gleiche Zeitstempel wie vorher.
- Gegenprobe Aktivitätsprotokoll 11.12.: nur Einträge zur neuen Anzeigengruppe und ihren 4 Anzeigen, dazu 4 von Meta selbst angelegte Lookalike-Zielgruppen (52545828885706, 52545828886106, 52545828885906, 52545828886306, 08:56, Folge des Schalters "Advantage+ custom audience"). Sie hängen an nichts, nicht gelöscht.
- Teil 2, nur Entwurf: Gutschein-Seite 11.12. frisch gelesen. 8 Motive gebaut (4 Hooks, Feed und Story), hochgeladen, 4 Creatives (2481120522297421, 1695927788775378, 2681050468992579, 1124466787080520), 8 Anzeigen als Entwurf: kalt 52545829353106, 52545829360706, 52545829363506, 52545829374506, warm 52545829385306, 52545829385506, 52545829385706, 52545829385906. Alle ohne Fehler geprüft, keine veröffentlicht (Live-Liste der Kampagne zeigt weiter nur 8 Anzeigen).
- Texte: Kaufgrund im ersten Satz, 3 Blöcke, "Du sparst 59 €" (Paket 99 €) und "Du sparst 196 €, Friend Pass inklusive" (Paket 199 €) wörtlich aus dem Preisfeld der Seite, Frist nur Weihnachten und Abholtag 23.12. "Tanzen schenken!" (754 Impressionen, 0 Klicks) ersetzt durch "Noch kein Geschenk? Kommt sofort per Mail" mit Produktfoto statt Tänzerin.
- Entwurf an Landsberg Cold 52537508895906: unverändert, gleicher Zeitstempel, nicht veröffentlicht, nicht verworfen.
- Fehlt: Reichweitenschätzung für die warme Gruppe (Connector liefert keine). Vorschau als Bild (business.facebook.com gesperrt), nur Links, gültig bis etwa 18.12.
- Regelhinweis: dritte Änderung an der Kampagne in 3 Tagen (7-Tage-Regel nicht eingehalten, auf Damians Wort). Die neue Gruppe ist in der Lernphase. Prüfdatum 14.12.2026.
- Dateien: freigaben/2026-12-11-gutschein-ueberarbeitet/ (8 Motive, uebersicht-motive.jpg, texte-und-vorschau.md). Playbook ergänzt.

### 2026-12-11 09:48 | Manager | Tausch der Gutschein-Anzeigen (Damian: A)
- Veröffentlicht 09:47: 8 Fassungen V2 (4 kalt, 4 warm). Pausiert: die 8 alten Fassungen. Nichts gelöscht, Budget und Laufzeit unverändert.

### 2026-12-12 08:00 | Ads-Agent | AUSWERTUNG (Gutschein-Kampagne: "Warm" liefert kaum) | Status: TEILWEISE

- Auftrag Manager: Zahlen 11.12. und 12.12. je Anzeigengruppe und Anzeige, Ursache für die schwache Auslieferung von "Warm" 52545828844306, höchstens 2 Vorschläge, Stichprobe Konto. Nur gelesen, nur Konto 301180716. Nichts geändert, nichts angelegt.
- Zahlen 11.12.: Kampagne 49,40 € (13.162 Impressionen, 156 Link-Klicks, 133 Seitenaufrufe), davon Kalt 48,82 €, Warm 0,58 € (221 Impressionen, Reichweite 179, 1 Klick). 12.12. bis 07:55: Kalt 10,03 €, Warm 0,05 € (14 Impressionen). Seit 09.12.: 108,47 €, 28.810 Impressionen, Reichweite 18.830, 329 Link-Klicks, 290 Seitenaufrufe (0,37 €), 0 Warenkorb, 0 Kasse, 0 Käufe laut Meta.
- Belegt: kein Fehler, Warm ACTIVE und in der Lernphase (2 Ergebnisse). Kampagnenbudget ohne Mindestausgabe je Gruppe, 98,8 % gingen an Kalt, Tagesbudget voll verbraucht. Alle 5 Listen ACTIVE (Video Views Code 441, Website 30 Tage zeigt 20). Warm lief zu 91 % in Facebook Reels, auf Instagram 13 Impressionen in zwei Tagen. Seit 11.12. 09:53 keine Änderung im Aktivitätsprotokoll.
- Vermutung: nutzbare Zielgruppe nach Ortsfilter klein, Kalt deckt dieselben Personen ab und gewinnt. Nicht prüfbar: Größe der Anzeigengruppe, Überschneidung, Wirkung des Ortsfilters (Connector liefert keine Schätzung). Deshalb TEILWEISE.
- Vorschläge an den Manager (Freigabe nötig): 1. Mindestausgabe Warm 10 € je Tag. 2. Nur falls das nach 24 Stunden unter 3 € bleibt: die 5 Listen in Kalt ausschließen.
- Stichprobe Konto: gestern 49,40 € im ganzen Konto, gleich der Gutschein-Kampagne. Sonst läuft nichts (RETARGETING 52531368657106 steht auf aktiv, Lieferung "completed" seit 30.11.). Entwürfe: nur der alte an Landsberg Cold 52537508895906.
- Auffällig: die 4 warmen V2-Anzeigen tragen andere Creative-IDs als im Playbook notiert (gleiche Überschrift, Link, UTM). Audience Network in Kalt weiter mit Frequenz rund 13,6. Aktivitätsprotokoll ungefiltert nicht bis zum Ende durchgeblättert (kleine Seiten), dafür nach budget, targeting, ad_set und nach der warmen Gruppe gefiltert gelesen.
- Playbook ergänzt: Abschnitt "Auswertung 12.12.2026", Nachtrag zu den Creative-IDs, Feldnamen.

### 2026-12-14 08:10 | Ads-Agent | AUSWERTUNG (Montag, KW 50, Gutschein-Kampagne) | Status: TEILWEISE

- Auftrag Manager: KW 50 im Konto, Gutschein-Kampagne je Gruppe und Anzeige, alt gegen V2, Warm, Pixel je Tag und Adresse, Rechnung gegen 1 belegten Verkauf (399 €), höchstens 2 Vorschläge. Nur gelesen, nur Konto 301180716. Nichts geändert, nichts angelegt.
- KW 50 Konto: 210,57 € (09.12. 10,63 €, 10.12. 38,32 €, 11.12. 49,56 €, 12.12. 48,74 €, 13.12. 63,32 €, 07. und 08.12. 0 €), alles Gutschein-Kampagne 52545430177106, Probestunden-Werbung 0 €. 525 Seitenaufrufe, 0,40 €. Standorte nicht trennbar. KW 46 bis 49: 2.360,36 €, 2.279,58 €, 2.118,78 €, 65,26 €.
- Kampagne 09.12. bis 14.12. 07:52: 216,06 €, 55.783 Impressionen, Reichweite 31.679, Frequenz 1,76, 594 Link-Klicks, 1,06 %, 540 Seitenaufrufe, 0,40 €. Kalt 214,41 €, Warm 1,65 €. Warenkorb, Kasse, Käufe laut Meta auf jeder Ebene 0. Der Kauf vom 13.12. ist keiner Anzeige zugeschrieben (Fenster 7 Tage Klick plus 1 Tag Ansicht).
- Alt gegen V2 (Kalt): alt 63,87 €, 1,11 % Klickrate, 0,36 € je Seitenaufruf, CPM 3,49 €. V2 150,54 €, 1,04 %, 0,42 €, CPM 4,08 €. Kein belegbarer Vorteil von V2 bei Klicks, Verkäufe laut Meta beide 0. Kein paralleler Test.
- Warm: 0,58 €, 0,15 €, 0,90 €, 0,02 € je Tag, zusammen 1,65 € (0,76 %), Lernphase, 97 % Facebook. Unverändert schwach. Mindestausgabe nicht erneut vorgeschlagen (keine neuen Zahlen).
- Pixel 07.12. bis 13.12. (Ereignisse, unsere Tage): PageView 7.977, ViewContent 1.317, AddToCart 29, InitiateCheckout 261, Purchase 7. Neu: jedes Ereignis kommt rund dreifach (Browser 1, Server 2). InitiateCheckout dma.dance 34, probestunde.dma.dance 172, ohne Adresse 55. Seit Kampagnenstart auf dma.dance rund 2 Warenkörbe, 2 Kassenbeginne, 1 Kauf.
- Rechnung: 216,06 € gegen 399 € (Paket "8 Monate Dance Flat" kostet laut Gutschein-Seite 399 €, Paket oder Wertgutschein zeigt nur WooCommerce). Rest bei 50 € je Tag rund 445 €, Endstand rund 660 €.
- Vorschläge an den Manager (Freigabe nötig): zuerst Bestellung vom 13.12. auf utm_source prüfen. Ohne meta: Tagesbudget 50 auf 30 € (Regelhinweis 7-Tage-Regel und Lernphase Warm). Mit meta: nichts ändern.
- Aktivitätsprotokoll seit 12.12. 07:00: nur zwei Abbuchungen, keine Änderung. Frequenz aktive Anzeigen 1,02 bis 1,57, Audience Network 12,50 bei 1,89 €.
- TEILWEISE, weil: Käufe je Attributionsfenster getrennt liefert der Connector nicht, Pixel nach URL kam leer, Aufteilung nach Adresse deckt nicht alle Ereignisse ab, PageView und ViewContent nach Adresse nur als Summe, Herkunft des Verkaufs nur in WooCommerce prüfbar.
- Playbook ergänzt: Abschnitt "Auswertung 14.12.2026", Nachtrag Messung, Feldnamen.

### 2026-12-16 10:51 | Manager | Budget Gutschein-Kampagne (Damian: ja)
- Kampagne 52545430177106: Tagesbudget alt 50 €, neu 30 €. Warum: 309,76 € Ausgaben, 790 Seitenaufrufe, 1 Verkauf ohne Zuordnung zur Werbung. Zurückgelesen: 30 €, Ende 22.12. 23:59 unverändert.
