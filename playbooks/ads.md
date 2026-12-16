# Playbook Ads

Angelegt 08.12.2026. Der Ads-Agent ergänzt, der Manager trägt Damians Entscheidungen ein.

## Auftrag (Damian, 08.12.2026)

"verwaltung von werbeanzeigen auf meta über meta mcp". Alles an Meta Ads läuft über den Meta-Connector.

## Konto

- Werbekonto "DMA Dance Studios", ID **301180716**, Business "DMA Dance Studios" 702163896807381, Währung EUR, Status aktiv, Zahlungsmittel hinterlegt, über den Connector lesbar und änderbar (Stand 08.12.2026).
- Nie anfassen: alle anderen Konten, die der Connector zeigt.
- In Metricool ist an der Marke 8674590 kein Werbekonto verbunden (Stand 08.12.2026). Zahlen kommen deshalb direkt aus dem Meta-Connector.
- Google Ads, TikTok Ads: für DMA nichts bekannt, nicht Teil des Auftrags.

## Ist-Stand 08.12.2026 (letzte 30 Tage, nur gelesen)

| Kampagne | ID | Status | Ausgaben 30 Tage |
| --- | --- | --- | --- |
| New Season Deal 2026 – RETARGETING | 52531368657106 | aktiv | 920,25 € |
| New Season Deal 2026-09 | 52525793572506 | pausiert | 4.259,14 € |
| New Dance Season Deal 2026-11 - Landsberg | 52537508894506 | pausiert | 1.528,42 € |
| ThruPlay Reels 2026-11 - Augsburg + Landsberg | 52537509757106 | pausiert | 392,82 € |

Summe 7.100,63 €. Im Konto liegen dazu rund 65 ältere, pausierte Kampagnen seit 2018 (darunter Neu-Ulm, Lauingen, Kaufering), ohne Ausgaben im Zeitraum. Die Kampagnennamen oben sind wörtlich aus dem Konto übernommen.

## Bestandsaufnahme 08.12.2026 (letzte 90 Tage, nur gelesen)

**Lieferung heute: nichts läuft.** Alle Anzeigengruppen hatten das Enddatum 30.11.2026. Letzte Abbuchung 01.12.2026. Die Kampagne RETARGETING steht zwar auf "aktiv", ihre Lieferung ist aber "completed" (beide Anzeigengruppen abgelaufen). Die Zeile "aktiv" in der Tabelle oben heißt also nicht, dass Geld ausgegeben wird.

Nur 4 Kampagnen hatten in 90 Tagen Ausgaben, Summe 15.729,66 €:

| Kampagne (ID) | Standort | Ziel | Tagesbudget | Laufzeit | Ausgaben | Reichweite | Frequenz | Link-Klicks | Seitenaufrufe (LPV) | Ergebnisse | Kosten je Ergebnis |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| New Season Deal 2026-09 (52525793572506) | Augsburg | OUTCOME_LEADS | 140 € | 14.09. bis 30.11. | 12.156,18 € | 139.030 | 6,71 | 9.257 | 628 | 95 Website-Leads | 127,96 € |
| New Dance Season Deal 2026-11 - Landsberg (52537508894506) | Landsberg | OUTCOME_LEADS | 50 € | 06.11. bis 30.11. | 1.592,84 € | 34.250 | 3,40 | 2.720 | 146 | 12 Website-Leads | 132,74 € |
| New Season Deal 2026 RETARGETING (52531368657106) | Augsburg (Name), Gebiet ganz DE | OUTCOME_LEADS | 30 € | 10.10. bis 30.11. | 1.543,90 € | 12.656 | 8,15 | 496 | 54 | 15 Website-Leads | 102,93 € |
| ThruPlay Reels 2026-11 - Augsburg + Landsberg (52537509757106) | beide | OUTCOME_ENGAGEMENT | 30 € | 06.11. bis 30.11. | 436,74 € | 31.494 | 3,01 | 99 | fehlt | 68.825 ThruPlays | 0,01 € |

Budget liegt auf Kampagnenebene (Tagesbudget, Gebotsstrategie "Highest volume"). Stand November zusammen 250 € je Tag (Lead-Kampagnen 220 €, ThruPlay 30 €).

Je Standort (90 Tage): Augsburg 13.700,08 € (Cold plus Retargeting, 110 Leads, 124,55 € je Lead), Landsberg 1.592,84 € (12 Leads, 132,74 €), gemischt 436,74 € (ThruPlay). Alle Lead-Kampagnen zusammen: 15.292,92 €, 122 Leads, 125,35 € je Lead.

### Anzeigengruppen

| Anzeigengruppe (ID) | Kampagne | Optimierung | Zielgruppe | Ausgaben | Frequenz | Ergebnisse |
| --- | --- | --- | --- | --- | --- | --- |
| Augsburg Cold (52525793572706) | New Season Deal 2026-09 | OFFSITE_CONVERSIONS, Ereignis LEAD | Augsburg plus 25 km, 18 bis 65, Advantage-Zielgruppe an, ohne Interessen | 12.156,18 € | 6,71 | 95 |
| Landsberg Cold (52537508895906) | Landsberg | OFFSITE_CONVERSIONS, Ereignis LEAD | Landsberg plus 25 km, Stadt Augsburg ausgeschlossen, 18 bis 65, Interessen Tanz/Hip-Hop, Eltern von 9 bis 17-Jährigen, Advantage an | 1.592,84 € | 3,40 | 12 |
| Augsburg Retargeting (52531368657906) | RETARGETING | OFFSITE_CONVERSIONS, Ereignis LEAD | ganz DE, Video Views 50 % 90 T, IG- und FB-Interaktionen 90 T, LP-Besucher 60 T; ausgeschlossen: Schedule 180 T und Mitgliederliste | 1.272,39 € | 6,85 | 13 |
| Online Vertrag (52534714481706) | RETARGETING | OFFSITE_CONVERSIONS, Ereignis LEAD | wie Augsburg Retargeting | 271,51 € | 3,92 | 2 |
| Reels ThruPlay - Augsburg + Landsberg 25km (52537509757306) | ThruPlay | THRUPLAY | Augsburg und Landsberg je 25 km, 18 bis 65, Advantage an | 436,74 € | 3,01 | 68.825 |

Zuordnung (Attribution) der Lead-Gruppen: 7 Tage Klick, 1 Tag View, 1 Tag Engaged View. ThruPlay: 7 Tage Klick, 1 Tag View.

### Anzeigen mit Ausgaben (90 Tage)

| Anzeige (ID) | Gruppe | Status | Ausgaben | Frequenz | Leads | Kosten je Lead |
| --- | --- | --- | --- | --- | --- | --- |
| Urban Foundation 2026-09 - Jonas (52526280650106) | Augsburg Cold | pausiert | 3.195,31 € | 3,89 | 29 | 110,18 € |
| NDSD 2026-11 - Reel Dance The Night (52537517912706) | Augsburg Cold | an (Kampagne aus) | 2.584,53 € | 3,07 | 19 | 136,03 € |
| New Season 2026-09 - Jonas (52525793572306) | Augsburg Cold | pausiert | 2.268,21 € | 3,69 | 28 | 81,01 € |
| New Season 2026-09 - Lessisa (52528682776906) | Augsburg Cold | pausiert | 2.193,53 € | 3,02 | 12 | 182,79 € |
| New Season 2026-09 - Jonas Kopie (52537506934306) | Augsburg Cold | an (Kampagne aus) | 1.068,49 € | 2,30 | 6 | 178,08 € |
| NDSD 2026-11 - Reel Kiss Kiss (52537517912906) | Augsburg Cold | pausiert | 306,19 € | 2,17 | 1 | 306,19 € |
| New Season Deal Static Ad 2026 (52534784196506) | Augsburg Cold | pausiert | 252,53 € | 2,31 | 0 | fehlt |
| New Season 2026-09 - Jonas Kopie 2 (52537517913106) | Augsburg Cold | pausiert | 160,65 € | 1,99 | 0 | fehlt |
| New Season 2026-09 - Jonas Kopie (52537506934506) | Augsburg Cold | pausiert | 126,74 € | 1,93 | 0 | fehlt |
| LL 2026-11 - Reel Dance The Night (52537518535106) | Landsberg Cold | an (Kampagne aus) | 909,51 € | 2,47 | 6 | 151,59 € |
| New Season 2026-09 - Jonas Kopie (52537508895506) | Landsberg Cold | an (Kampagne aus) | 466,40 € | 2,14 | 5 | 93,28 € |
| LL 2026-11 - Reel Kiss Kiss (52537518534906) | Landsberg Cold | pausiert | 104,67 € | 1,69 | 1 | 104,67 € |
| New Season 2026-09 - Jonas Kopie 2 (52537518535306) | Landsberg Cold | pausiert | 48,51 € | 1,94 | 0 | fehlt |
| New Season 2026-09 - Jonas Kopie (52537508895706) | Landsberg Cold | pausiert | 33,55 € | 1,82 | 0 | fehlt |
| New Season Deal Static Ad 2026 (52537508895306) | Landsberg Cold | pausiert | 30,20 € | 2,42 | 0 | fehlt |
| News Season Static Ad 2026-10-10 (52531368657306) | Augsburg Retargeting | an (abgelaufen) | 1.272,39 € | 6,85 | 13 | 97,88 € |
| News Season Static Ad 2026-10-26 (52534714481906) | Online Vertrag | an (abgelaufen) | 271,51 € | 3,92 | 2 | 135,76 € |
| Neue Anzeige für Interaktionen Kopie (52537510230106) | ThruPlay | an (Kampagne aus) | 168,06 € | 9,20 | 27.632 ThruPlays | 0,01 € |
| Neue Anzeige für Interaktionen (52537509757506) | ThruPlay | an (Kampagne aus) | 167,59 € | 5,29 | 27.575 ThruPlays | 0,01 € |
| ThruPlay - Reel Heels Beautiful Liar (52537510229706) | ThruPlay | an (Kampagne aus) | 98,76 € | 1,27 | 13.309 ThruPlays | 0,01 € |
| ThruPlay - Reel Dance The Night (52537510229906) | ThruPlay | an (Kampagne aus) | 2,33 € | 1,45 | 309 ThruPlays | 0,01 € |

Achtung beim Wiedereinschalten: In den pausierten Kampagnen stehen Anzeigen und Anzeigengruppen noch auf "an". Wer nur die Kampagne aktiviert und das Enddatum verlängert, schaltet diese Anzeigen sofort mit. Alle Deal-Texte nennen "nur bis 30.11." und sind damit abgelaufen.

### Letzte Änderungen im Konto (Aktivitätsprotokoll, zählt für die 7-Tage-Regel)

- 30.11.2026 07:12: Kampagne New Season Deal 2026-09 pausiert (Ads Manager App).
- 29.11.2026 09:58: Kampagne Landsberg pausiert (Ads Manager App).
- 17.11.2026 20:06 bis 20:09: 9 Anzeigen in Augsburg Cold und Landsberg Cold pausiert, Kampagne ThruPlay pausiert (über den Meta-Connector, frühere Sitzung).
- 06.11.2026: Landsberg und ThruPlay angelegt, neue Anzeigen in Augsburg, letzte wesentliche Bearbeitung aller Anzeigengruppen.
- Seit 30.11. keine Änderung. Die 7-Tage-Sperre ist für alle Kampagnen abgelaufen.

## Ziele und Budget

- Tagesbudget gesamt: fehlt (Frage an Damian). Letzter Stand im Konto: 250 € je Tag im November, seit 01.12. 0 €, ab 10.12.2026 30 € je Tag, seit 10.12. 20:11 50 € je Tag, seit 16.12. 10:51 30 € je Tag (nur Gutschein-Kampagne, bis 22.12.).
- Zielkosten je Probestunde: fehlt (Frage an Damian).
- Kennzahl des Geschäfts: Abschlussquote mindestens 50 %. Eine billige Probestunde, die nicht abschließt, ist nichts wert. Sobald Abschlüsse je Standort vorliegen, zusätzlich Kosten je Abschluss rechnen.

## Messung

Bekannt: Buchung über probestunde.dma.dance (SimplyBook), Online-Vertrag über checkout.moresports.io, PixelYourSite auf dma.dance.

Stand 08.12.2026 (gelesen über den Connector):

- **Pixel (Dataset): "DMA Pixel", ID 553068528208679**, aktiv, feuert im Browser und über den Server, zuletzt 08.12.2026. Zweites Dataset "Shopify" 1213566848808737: zuletzt 2019 gefeuert, ohne Bedeutung.
- **Alle Lead-Kampagnen optimieren auf das Standardereignis Lead** dieses Pixels (promoted_object custom_event_type LEAD). Ergebnisfeld in Meta: `actions:offsite_conversion.fb_pixel_lead` ("Website leads").
- Lead feuert auf der URL `https://probestunde.dma.dance/` (Startseite). Was genau es auslöst (Formular abgeschickt, Buchung fertig, Klick), ist über den Connector nicht zu sehen: fehlt, Prüfung durch den Web-Agenten nötig.
- Ereignisse des Pixels 11.11. bis 08.12.2026 (28 Tage): PageView rund 28.000, ViewContent rund 6.300, InitiateCheckout rund 1.050, **Lead 307**, Contact 14, **Schedule 2**, AddToCart 23 und Purchase 4 (beide erst ab 07.12.). Hosts: probestunde.dma.dance und dma.dance, wenige Treffer von dmadancecenter.simplybook.it und www.dma-dancecenter.de, am 02.12. 22 Treffer von "localhost" (Testbetrieb).
- Lead ohne Werbung: 01.12. bis 08.12. rund 60 bis 70 Lead-Ereignisse bei 0 € Ausgaben. Meta schreibt den Anzeigen in 90 Tagen nur 122 Leads zu. Lead im Pixel ist also nicht gleich "Probestunde durch Werbung".
- Schedule ("Probestunde gebucht") feuert fast nie (2 in 28 Tagen). Die Zielgruppe "DMA Schedule (Probestunde gebucht) 180T" ist deshalb fast leer und der Ausschluss von Buchern im Retargeting greift kaum (Lead ist in der LP-Zielgruppe zusätzlich ausgeschlossen).
- Abschluss wird über eigene Conversions gemessen (Seitenaufruf der Danke-Seite), nicht über Purchase: "DMA Mitglied Augsburg" 743895218773043 (URL enthält danke-mitglied-augsburg, zuletzt 30.11.), "DMA Mitglied LL" 1539035840549334 (danke-mitglied-landsberg, zuletzt 06.11.), "DMA Mitglied Landsberg" 1343684853906042 (URL enthält nur danke-mitglied, zählt also beide Standorte, Name irreführend). Keine Kampagne optimiert darauf. Ob der Checkout auf checkout.moresports.io den Pixel trägt: fehlt.
- Klicks gegen Seitenaufrufe: 12.473 Link-Klicks, aber nur 828 Landing-Page-Views in den Lead-Kampagnen (6,6 %). Entweder gehen die meisten Klicks nicht auf die Website (Profil, "Link in Bio" im Text) oder der Pixel lädt nach dem Klick meist nicht (Einwilligung, Ladezeit). Ursache fehlt.
- Zielseiten je Anzeige: liefert der Connector nicht (link_url und object_story_spec kommen leer zurück): fehlt. UTM-Anhang der neueren Anzeigen: `utm_source=meta&utm_medium=paid&utm_campaign={{campaign.name}}&utm_content={{ad.name}}`.
- Seite und Profil der Anzeigen: Facebook-Seite 262952680387443, Instagram-Konto 17841402085789478.
- Nachtrag 14.12.2026: Der Pixel meldet jedes Ereignis rund dreifach (1 Browser, 2 Server, bei allen Ereignisarten). Rohzahlen sind "Ereignisse". Für echte Zahlen den Filter event_source WEB_ONLY nehmen. ViewContent feuert nur auf probestunde.dma.dance, auf dma.dance feuern PageView, AddToCart, InitiateCheckout, Purchase. Details im Abschnitt "Auswertung 14.12.2026".

### Zielgruppen (Custom Audiences, nur Namen und IDs, keine Personendaten gelesen)

| Zielgruppe | ID | Art | Verwendung |
| --- | --- | --- | --- |
| Video Views 50% - 90 Tage - Ads / Organic | 6921283772102 | Engagement | Retargeting, eingeschlossen |
| DMA Augsburg - Instagram Interaktionen - 90 Tage | 6921284432902 | Engagement, 19.300 bis 22.800 | Retargeting, eingeschlossen |
| DMA Augsburg - Facebook Interaktionen - 90 Tage | 6921286024902 | Engagement | Retargeting, eingeschlossen |
| DMA LP Probestunde 60T - ohne Schedule 180T | 52530652755706 | Website | Retargeting, eingeschlossen |
| DMA Schedule (Probestunde gebucht) 180T | 52530652955106 | Website | Retargeting, ausgeschlossen |
| dma_mitglieder_meta.csv | 52530653307506 | Kundenliste | Retargeting, ausgeschlossen. Stand der Liste 07.10.2026, neuere Mitglieder fehlen |
| DMA Website 30 Tage | 6921282912902 | Website | seit 11.12.2026 eingeschlossen in "Warm" 52545828844306 (vorher ungenutzt, Größe laut Meta am 11.12. nur 20, füllt sich vermutlich erst) |
| 4 Lookalikes DE 1 % vom 10.10.2026 | 52531371958106, 52531371957506, 52531371957306, 52531371957106 | Lookalike | ungenutzt |
| 4 Lookalikes vom 11.12.2026 08:56 (von Meta selbst angelegt, siehe Abschnitt "Warm") | 52545828885706, 52545828886106, 52545828885906, 52545828886306 | Lookalike | ungenutzt, hängen an keiner Anzeigengruppe |

Dazu ältere Zielgruppen von 2018 bis 2024, ungenutzt. Die Retargeting-Zielgruppen heißen und sind "Augsburg": für Landsberg gibt es kein eigenes Retargeting.

### Feldnamen im Connector (mit ads_get_field_context geprüft 08.12.2026)

amount_spent (Alias spend), impressions, reach, frequency, link_click, clicks, landing_page_view, results, cost_per_result, lead, omni_purchase, cpm, ctr, status, effective_status, delivery, objective, daily_budget, lifetime_budget, start_time, stop_time (Kampagne), end_time (Anzeigengruppe), updated_time, optimization_goal, promoted_object, targeting, learning_stage_info, attribution_setting, creative_id. Filter auf Kampagne: `campaign.id` mit IN. Sortierung als ein Wort, zum Beispiel `amount_spent_descending`. ads_get_dataset_stats: Zeit als Unix-Sekunden, höchstens 28 Tage zurück.

Zusätzlich geprüft 12.12.2026: omni_add_to_cart (Warenkorb), omni_initiated_checkout (Kasse), omni_view_content, unique_link_click, delivery_sub_status, bid_strategy, bid_amount, billing_event, budget_remaining, daily_min_spend_target, daily_spend_cap, pacing_type, created_time (alle Anzeigengruppe, teils auch Kampagne). `campaign.id` meldet ads_get_field_context als unbekannt, der Filter mit IN funktioniert trotzdem. Breakdowns, die funktionieren: publisher_platform mit platform_position, hourly_stats_aggregated_by_advertiser_time_zone (mit time_increment "1"). Zielgruppen: ads_get_custom_audience (Größe, delivery_status, operation_status_code), ads_get_custom_audience_adsets (wo eine Liste hängt). Aktivitätsprotokoll liefert kleine Seiten, auch leere mit next_cursor: mit event_category (budget, targeting, ad_set) oder object_id filtern.

Zusätzlich geprüft 14.12.2026: website_ctr (Klickrate auf Link-Klicks, ctr zählt alle Klicks), cost_per_link_click, cost_per_omni_landing_page_view, omni_purchase_values, offsite_conversion_fb_pixel_purchase, offsite_conversion_fb_pixel_purchase_values. `action_attribution_windows` wirkt nur auf results und cost_per_result, nicht auf omni_purchase. ads_get_dataset_stats: `event_source` WEB_ONLY oder SERVER_ONLY (nur mit aggregation event), `aggregation` host mit `event_name`, Zeitstempel in Pazifik-Zeit (minus 8 Stunden UTC).

### Offene Punkte an den Anzeigentexten (vor jedem Neustart gegen Notion "Preise & Angebote" prüfen)

- Alle Deal-Anzeigen: "nur bis 30.11." abgelaufen.
- Anzeige News Season Static Ad 2026-10-26 (Online Vertrag): Text sagt "NUR NOCH BIS ZUM 31.10.26", Überschrift sagt "nur bis zum 30.11.2026". Lief so bis 30.11.
- Wert des Foundation Kurses: ältere Texte "Wert 79€", neuere "Wert 69€".
- Urban Foundation 2026-09 - Jonas: Streichpreis "49€ statt 79€, ohne Vertrag". Gegen Notion noch nicht geprüft.
- ThruPlay-Texte nennen Kurszeiten (Mittwoch und Sonntag Heels, Donnerstag Choreo). Gegen Stundenplan noch nicht geprüft.

## Regeln für Maßnahmen

Übernommen aus dem Siprego-Playbook, gelten bis Damian für DMA anderes sagt:
- Eine Änderung auf einmal je Kampagne.
- Budget höchstens plus 20 % je Schritt.
- Mindestens 7 Tage Abstand zwischen zwei Änderungen an derselben Kampagne.
- Nie in der Lernphase.
- Nichts löschen, nur pausieren.
- Stufe 1: jede Maßnahme einzeln mit Damians Freigabe.

## Gutschein-Anzeige (Entwurf vom 09.12.2026, veröffentlicht am 09.12.2026 16:06)

**Stand 09.12.2026 16:10: LIVE (veröffentlicht), Auslieferung geplant ab 10.12.2026 06:00.** Freigabe Damian 09.12.2026, wörtlich: "Gerne mehr Budget. Und veröffentlichen".

| Objekt | ID | Status live (zurückgelesen 09.12. 16:10) |
| --- | --- | --- |
| Kampagne | 52545430177106 | status ACTIVE, effective_status ACTIVE, Lieferung pending (has_ad_set_scheduled), Ziel OUTCOME_TRAFFIC, Highest volume |
| Anzeigengruppe | 52545430206506 | status ACTIVE, Lieferung pending (scheduled), Start 10.12.2026 06:00, Ende 22.12.2026 23:59 |
| Anzeige | 52545430286506 | status ACTIVE, effective_status PENDING_REVIEW (bei Meta in Prüfung, noch nicht genehmigt, Stand 16:12), Creative 4145171675618193 |

- **Tagesbudget: alt 15 € (Vorschlag im Entwurf), neu 30 € je Tag** auf Kampagnenebene. Zahl 30 € vom Manager festgelegt (Damian sagte "mehr", ohne Zahl). Höchstens rund 390 € bis 22.12. (13 Tage).
- **Enddatum 22.12.2026 23:59** (stop_time der Kampagne und end_time der Anzeigengruppe). Kein offenes Ende.
- **Prüfdatum 14.12.2026:** Prüfstatus der Anzeige, Ausgaben, Seitenaufrufe (LPV), Kosten je Seitenaufruf, Frequenz, Purchase und AddToCart im Pixel, Bestellungen mit utm_source=meta in WooCommerce.
- **Startzeit vorgezogen am 09.12.2026 19:51: alt 10.12.2026 06:00, neu 09.12.2026 19:55** (Damian: "Starte die Kampagne schon heute"). Die Tabelle oben zeigt den Stand von 16:10.
- Nächste Änderung an dieser Kampagne frühestens 16.12.2026 (7-Tage-Regel ab 09.12.), nicht in der Lernphase.
- Text, Link, Bild, Button, Zielgruppe beim Veröffentlichen unverändert gegenüber dem Entwurf (vorher und nachher zurückgelesen). KI-Kennzeichnung nicht gesetzt, wie im Entwurf.
- Live zeigt Meta bei den Standort-Arten zusätzlich "frequently_in" (im Entwurf: home, recent) und bei den Platzierungen auch Audience Network (Advantage-Platzierungen). Vom Agenten nicht gesetzt, von Meta beim Veröffentlichen so ausgegeben.
- **Achtung, fremder Entwurf im Konto:** An der Anzeigengruppe "Landsberg Cold" 52537508895906 (Kampagne 52537508894506, pausiert) liegt seit Mitte November 2026 eine unveröffentlichte Targeting-Änderung (Alter 18 bis 55 statt 18 bis 65) aus einer früheren Connector-Sitzung. Nicht veröffentlicht, nicht verworfen. Wer künftig etwas veröffentlicht, gibt bei ads_activate_entity immer `object_ids` mit genau den eigenen Objekten an, sonst kann diese Änderung mitgehen.

### Entwurf (Stand vor dem Veröffentlichen)

Auftrag Damian 09.12.2026: "Erstelle eine ad für unsere Gutscheine: https://dma.dance/gutscheine/". Stand damals: Entwurf im Werbeanzeigenmanager, nichts live, 0 € Ausgaben.

| Objekt | ID | Stand |
| --- | --- | --- |
| Kampagne "Gutscheine 2026-12 - Augsburg + Landsberg" | 52545430177106 | Entwurf (DRAFT, geprüft ohne Fehler) |
| Anzeigengruppe "Gutscheine - Augsburg + Landsberg 25km" | 52545430206506 | Entwurf |
| Anzeige "Gutscheine 2026-12 - Geschenkbox Weihnachten" | 52545430286506 | Entwurf |
| Creative | 4145171675618193 | angelegt, hängt an keiner laufenden Anzeige |
| Bild (Geschenkbox Weihnachten, von der Gutschein-Seite) | Hash b27459306f13a4e4cefffb65974d2a43 | in der Bildbibliothek |

- **Achtung Entwurfsmodus:** Der Connector legt neue Objekte in diesem Konto nicht als PAUSED an, sondern als Entwurf (DRAFT). Ein Entwurf ist nicht live und kann nichts ausgeben. Veröffentlichen geht über ads_activate_entity auf der Kampagne, und dann geht alles sofort auf ACTIVE (kein Zwischenschritt "pausiert"). Veröffentlichen also erst nach Damians Freigabe von Text, Budget und Laufzeit.
- Ziel: OUTCOME_TRAFFIC, Optimierung LANDING_PAGE_VIEWS, Ziel Website. Grund: Purchase im Pixel nur 4 Ereignisse (alle am 07.12., seither 0), AddToCart 23 (20 am 07.12., 3 am 08.12.). Für Kauf-Optimierung zu wenig. Umstellen auf Kauf erst, wenn Purchase verlässlich feuert.
- Budget (Vorschlag, von Damian nicht bestätigt): 15 € je Tag auf Kampagnenebene, Highest volume. Laufzeit (Vorschlag): 10.12.2026 06:00 bis 22.12.2026 23:59, höchstens rund 195 €.
- Zielgruppe: Augsburg plus 25 km und Landsberg am Lech plus 25 km (Wohnort oder kürzlich dort), 18 bis 65 als Vorschlag, Advantage-Zielgruppe an, Advantage-Platzierungen, keine Interessen, keine Custom Audiences.
- Seite 262952680387443, Instagram 17841402085789478. Link https://dma.dance/gutscheine/ mit `utm_source=meta&utm_medium=paid&utm_campaign={{campaign.name}}&utm_content={{ad.name}}`. Button SHOP_NOW. Advantage+ Creative Anpassungen alle aus.
- Text nennt "bis 23.12. im Studio abholen": deshalb Ende 22.12. Wer verlängert, muss den Text ändern (PDF ist bis 31.12.2026 bestellbar).
- Dateien: `freigaben/2026-12-09-gutschein-ad/` (eigenes Motiv 1080x1350 und 1080x1920, Vorschau Feed und Story).
- Eigenes Motiv ist NICHT in der Anzeige: der Upload aus der Sitzung scheitert, weil die Cloud-Umgebung den Host rupload.facebook.com sperrt (Proxy 403). In der Anzeige steckt das Foto von der Gutschein-Seite (per URL-Upload).

### Messung Gutschein-Kauf (Stand 09.12.2026)

- Kauf läuft über WooCommerce auf dma.dance (Plugin dma-gutscheine), nicht über SimplyBook oder moresports.
- Einzige eigene Tracking-Stelle: `dma-gutscheine/inc/checkout.php` Zeile 226 bis 230, Purchase mit Wert und eventID auf der Danke-Seite, aber nur wenn die Bestellung das Merkmal `_dma_gs_consent` trägt. Das kommt aus dem URL-Parameter `consent` beim Sprung in die Kasse. Im Klon setzt `theme/page-gutscheine.php` diesen Parameter nirgends (nur utm, fbclid, gclid werden durchgereicht). Folge laut Code: Purchase aus dem Plugin feuert nie. Die 4 Purchase und 23 AddToCart im Pixel (URL dma.dance/) kommen vermutlich aus der WooCommerce-Anbindung von PixelYourSite. Prüfung durch den Web-Agenten nötig.
- Purchase feuert laut Code auch bei "Bezahlen bei Abholung" (Danke-Seite), also bevor Geld geflossen ist.
- UTM-Werte werden vom Plugin bis in die Bestellung durchgereicht (DMA_GS_UTM), Auswertung je Bestellung ist also in WooCommerce möglich.

## Gutschein-Kampagne: Reel und Static Ads (10.12.2026)

Auftrag Damian 10.12.2026: "Nimm dieses Video in die Gutschein Sales Kampagne" (Reel DgxKzZCKTEO) und "baue neue Static ads mit tanzbildern im Hintergrund (gerne von der Website nehmen) mit unterschiedlichen hooks".

**Reel (nicht angelegt, nicht live):**
- Reel gefunden über ads_get_ig_media im Konto dmadancestudios (IG 17841402085789478): Medien-ID 18135817177685564, veröffentlicht 10.12.2026, Caption zum Tanzgutschein (Fakten decken sich mit der Gutschein-Seite, nennt "Link in der Bio").
- Anlegen scheitert: ads_create_creative und ads_create_ad mit source_instagram_media_id melden "instagram_basic permission has not been granted for Instagram account 17841402085789478" (Subcode 5152012). Lesen der Medien geht, bewerben nicht. Abhilfe laut Meta: Meta-Connector neu verbinden und instagram_basic für dmadancestudios erteilen.
- Inhalt des Videos nicht prüfbar: die Videodatei liegt auf scontent-*.cdninstagram.com, der Host ist in der Cloud-Umgebung gesperrt (Proxy 403). Prüfung auf erkennbare Minderjährige deshalb offen. Ohne diese Prüfung nicht veröffentlichen.
- Bei einem bestehenden Instagram-Beitrag als Creative gilt die Caption des Beitrags als Anzeigentext, ein eigener Text ist dann nicht möglich (nur Link und Button).

**Static Ads (Entwurf in Anzeigengruppe 52545430206506, nicht live):**

| Anzeige | Anzeigen-ID | Creative | Bild Feed (Hash) | Bild Story (Hash) |
| --- | --- | --- | --- | --- |
| Gutscheine 2026-12 - Static Teenager | 52545754868506 | 1657219819474547 | d03724fa19008dbf39ad759a2a62c3b6 | e5df5cc4909a3707ff587049f3a3bd86 |
| Gutscheine 2026-12 - Static Bestie | 52545754881706 | 2249470892275354 | ac6491bd1463dffc9f351a4c5c9933fa | a04d7e9dca6a0052c77975d2368a7be1 |
| Gutscheine 2026-12 - Static Tanzen schenken | 52545754885906 | 1532149962099209 | 9bbb29e993a55afc46dabeda1734e40a | a3cc018506e37ebbf55df88c9d3ed15b |

- Je Creative zwei Bilder über Platzierungsvarianten: 1080x1350 als Standard, 1080x1920 für Story und Reels (Facebook, Instagram) und Messenger Story.
- Link https://dma.dance/gutscheine/, UTM wie bisher, Button SHOP_NOW, Advantage+ Creative Anpassungen aus, Seite 262952680387443, Instagram 17841402085789478.
- **KI-Kennzeichnung gesetzt (OPT_IN)** bei allen drei Creatives: die Stil-Bilder von dma.dance (Hip-Hop, K-Pop, Commercial) wirken KI-erzeugt. Die Kennzeichnung lässt sich nachträglich nicht ändern. Sagt Damian, die Bilder sind echte Fotos, müssen die Creatives neu angelegt werden.
- Bilder: dma.dance/wp-content/uploads/2025/09/hiphop-dance-tanzkurse-dma-2025.jpg (Teenager), k-pop-dance-tanzkurs-dma-2025.jpg (Bestie), commercial-dance-tanzkurse-dma-2025.jpg (Tanzen schenken). Alle zeigen Erwachsene, keine erkennbaren Kinder oder Jugendlichen. Nicht verwendet: female-dance (Person wirkt jung, im Zweifel nicht), heels (für Geschenk-Anzeige unpassend), reggaeton und contemporary (nur 500 bis 600 Pixel).
- Entwurf heißt: status im Entwurf "ACTIVE", Veröffentlichen über ads_activate_entity mit object_ids genau dieser Anzeigen schaltet sie sofort live. Erst nach Damians Freigabe.
- Texte nennen "bis 23.12. im Studio abholen": gilt nur bis Kampagnenende 22.12.
- Motive und Vorschau-Links: `freigaben/2026-12-10-gutschein-static/`.
- Upload eigener Bilder geht seit 10.12.2026 (rupload.facebook.com freigegeben): ads_create_upload_url, curl, ads_finalize_upload.
- Vorschau als Bild geht nicht: business.facebook.com ist gesperrt, ads_get_ad_preview liefert nur Links.

## Gutschein-Werbung Vorjahr (gelesen 11.12.2026, nichts geändert)

Auftrag Damian 11.12.2026: "Schau nach wie wir die Gutscheine letztes Jahr beworben haben. Wir hatten ziemlich schnell viele Verkäufe".

**Ergebnis: Im Werbekonto 301180716 gab es im Vorjahr keine bezahlte Gutschein-Werbung.** Weder im Dezember 2025 noch im Dezember 2024. Die einzigen Gutschein-Kampagnen im ganzen Konto sind von 2018 und 2016.

So gesucht:
- Namen (Kampagne, Anzeigengruppe, Anzeige, ganzer Zeitraum, auch archiviert): Gutschein, Voucher, Geschenk, Weihnacht, Xmas, Christmas, X-Mas, Nikolaus, Advent, Gift, Santa. Treffer aus 2025 oder 2024: keine.
- Zeitraum 15.11.2025 bis 10.01.2026: 5 Kampagnen mit Ausgaben, Summe 2.474,25 €. Das ist exakt die Summe auf Kontoebene, es fehlt also keine gelöschte oder archivierte Kampagne. Käufe laut Meta im Zeitraum: 0.
- Zeitraum 15.11.2024 bis 10.01.2025: 0 € Ausgaben, keine Kampagne.
- Texte aller Creatives mit Datum 26.11.2025 bis 20.01.2026 gelesen (20 Stück): keiner nennt Gutscheine. Creatives mit Datum November oder Dezember 2024: keine.
- Instagram-Beiträge und Reels von dmadancestudios 06.11.2025 bis 08.01.2026 (18 Stück, über ads_get_ig_media): keiner nennt Gutscheine. Stories sind nicht mehr lesbar.

| Kampagne 15.11.2025 bis 10.01.2026 (ID) | Ziel, Optimierung | Tagesbudget heute | Ausgaben | Reichweite | Link-Klicks | Ergebnis laut Meta |
| --- | --- | --- | --- | --- | --- | --- |
| Saisonstart 2025 Leads Cold Audience (6858773125702) | Leads, Pixel-Ereignis Schedule | 60 € (bis 06.01. 30 €) | 976,53 € | 51.198 | 843 | 40 Termine, 24,41 € |
| Reach Baustellen Deal Landsberg (6876124168502) | Awareness, Reichweite | 20 € | 561,52 € | 144.935 | 327 | Reichweite |
| Baustellen Deal Landsberg Mitglied (6893720478902) | Sales, eigene Conversion "DMA Mitglied Landsberg" (Seitenaufruf, Adresse enthält danke-mitglied) | 70 € (05.01. von 36 auf 43 €) | 477,56 € | 22.699 | 1.174 | 20 Abschlüsse, 23,88 € |
| New Years Deal 2026 Sales (6896429804902) | Leads, eigene Conversion danke-mitglied-augsburg | 50 € | 253,05 € | 26.444 | 330 | 0 |
| Landsberg Opening 10.01.26 (6895981177902) | Engagement, Beitragsinteraktionen | 40 € | 205,59 € | 8.569 | 189 | 830 Interaktionen |

Was im Dezember 2025 im Konto schnell verkauft hat, war der Baustellen Deal Landsberg (Mitgliedschaft, kein Gutschein): Start 28.12.2025, erste 2 Tage 37,23 € und 2 Abschlüsse, erste 7 Tage 192,63 € und 8 Abschlüsse (24,08 € je Abschluss), bis 10.01. 20 Abschlüsse. Video, Text "DANCE FLATRATE nur 49€/Monat (statt 99€/Mo.) + 0€ Anmeldegebühr (statt 29€). Nur bis 10.01.2026.", Klick direkt auf checkout.moresports.io (Landing vvk_deal_landsberg), Button "Mehr dazu", Landsberg plus 25 km ohne Augsburg, Interessen Tanz und Hip-Hop, Eltern von 9 bis 17-Jährigen. Achtung: die Conversion zählt jede Adresse mit danke-mitglied, also beide Standorte.

Frühere Gutschein-Kampagnen (archiviert, Zahlen nicht mehr abrufbar, Meta liefert 0 und leer):

| Kampagne (ID) | Laufzeit | Ziel, Optimierung | Budget | Zielgruppe | Anzeige |
| --- | --- | --- | --- | --- | --- |
| Weihnachtsgutscheine Augsburg, Landsberg & Lauingen (6114579183702), Anzeigengruppe 6114579184102, Anzeige 6114579184702, Creative 6114579198902 | 10.12. bis 21.12.2018 | Conversions, Pixel-Ereignis Purchase | 10 € je Tag | Augsburg, Landsberg, Lauingen je 17 km, 18 bis 65, keine Interessen, nur Feed Facebook und Instagram | Karussell mit 2 Karten, Button "Jetzt einkaufen", Klick direkt auf die Produktseite im damaligen Shopify-Shop (shop.dma-dancecenter.de). Karte 1: "3 Monate ALL YOU CAN DANCE Gutschein", "Nur 89€ statt 207€!". Karte 2: gleiche Überschrift, "Nur 39€ statt 69€!" (Bilddatei heißt 1-monat). Kein Fließtext |
| Beitrag "Verschenke einen Tanzgutschein an deine Liebsten!..." (6062050147702), Creative 6062050145102 | 13.12. bis 24.12.2016 | Beitragsinteraktionen (beworbener Facebook-Beitrag) | 50 € Laufzeitbudget | Augsburg plus 35 km, 13 bis 50, Musik- und Tanz-Interessen, Eltern, nur Facebook Feed | Foto-Beitrag, "Schon ab 39€", Anfrage per Telefon, kein Shop-Link |

Motive von 2018 und 2016 nicht ansehbar: Bild-Host fbcdn.net ist in der Cloud-Umgebung gesperrt.

Vergleichswerte laufende Kampagne 52545430177106 (Stand 11.12.2026 08:45): 60,64 € seit 09.12. 19:55, 17.089 Impressionen, 190 Link-Klicks, 167 Seitenaufrufe (0,36 €), Meta schreibt 0 Warenkorb, 0 Kasse, 0 Käufe zu. Geschenkbox 55,89 € (92 %), Teenager 2,33 €, Bestie 1,69 €, Tanzen schenken 0,73 €. Pixel auf dma.dance: 07.12. (ohne Anzeigen) 20 Warenkorb, 25 Kasse, 4 Käufe. 08.12. 3 Warenkorb. 09.12. 0. 10.12. 3 Warenkorb, 3 Kasse, 0 Käufe. Ob die 4 Käufe vom 07.12. echte Bestellungen oder Tests waren: fehlt (WooCommerce).

Auffällig: Audience Network zeigt 2.433 Impressionen an nur 176 Konten (Frequenz 13,82, 1,40 €). Daher die Frequenz 4,60 (Teenager) und 4,41 (Tanzen schenken) nach einem halben Tag.

Gutschein-Seite am 11.12.2026 gelesen: Pakete 49 €, 99 €, 199 €, 399 €, Wertgutschein 20 bis 500 €. Die Seite zeigt beim Paket 99 € "Du sparst 59 €". Die Anzeigentexte nennen keine Ersparnis. In Notion "Preise & Angebote" (Stand 02.11.2026) stehen keine Gutscheine, dort steht All You Can Dance 79 € je Monat und Foundation 69 € ab 01.12.2026.

## Gutschein-Kampagne: Anzeigengruppe "Warm" und überarbeitete Fassungen (11.12.2026)

Freigabe Damian 11.12.2026 08:52, wörtlich: "überarbeite die anzeigen. und ja." (ja = Anzeigengruppe "Warm" live, überarbeiten = neue Fassungen als Entwurf).

**Anzeigengruppe "Warm" (LIVE seit 11.12.2026 08:56):**

| Objekt | ID | Stand zurückgelesen 11.12. 09:02 |
| --- | --- | --- |
| Anzeigengruppe "Gutscheine - Warm - Augsburg + Landsberg 25km" | 52545828844306 | status ACTIVE, effective_status ACTIVE, Start 11.12.2026 08:56, Ende 22.12.2026 23:59, Optimierung LANDING_PAGE_VIEWS, Ziel Website, kein eigenes Budget (Kampagnenbudget) |
| Anzeige "Gutscheine 2026-12 - Geschenkbox Weihnachten - Warm" | 52545828856106 | ACTIVE, von Meta genehmigt 08:59, Creative 4145171675618193 |
| Anzeige "Gutscheine 2026-12 - Static Teenager - Warm" | 52545828859506 | ACTIVE, genehmigt 09:01, Creative 1657219819474547 |
| Anzeige "Gutscheine 2026-12 - Static Bestie - Warm" | 52545828862906 | ACTIVE, genehmigt 08:59, Creative 2249470892275354 |
| Anzeige "Gutscheine 2026-12 - Static Tanzen schenken - Warm" | 52545828863706 | ACTIVE, genehmigt 08:59, Creative 1532149962099209 |

- Zielgruppe: Augsburg plus 25 km und Landsberg am Lech plus 25 km, 18 bis 65, eingeschlossen 6921284432902 (Instagram-Interaktionen 90 Tage, 19.600 bis 23.100), 6921286024902 (Facebook-Interaktionen 90 Tage, 1.000 bis 1.100), 6921283772102 (Video Views 50 %, 1.000), 6921282912902 (Website 30 Tage, 20), 52530653307506 (Mitgliederliste, 1.000). Keine Ausschlüsse. Größen sind die Angaben von Meta je Liste, Überschneidungen und der Ortsfilter sind nicht abgezogen. Eine Reichweitenschätzung für die Anzeigengruppe liefert der Connector nicht: fehlt.
- Advantage-Zielgruppe AUS (advantage_audience 0, Grund CUSTOM_AUDIENCE_ONLY) und Advantage Custom Audience AUS (targeting_relaxation_types custom_audience 0, lookalike 0). Sonst liefert Meta auch an Leute außerhalb der Listen und die Gruppe wäre nicht warm. Die kalte Gruppe 52545430206506 hat die Advantage-Zielgruppe weiter an.
- Achtung: Meta setzt beim Anlegen "Advantage+ custom audience" von selbst auf An. Deshalb gab es um 08:56 eine zweite Veröffentlichung nur für die Anzeigengruppe (Aus). In der Minute dazwischen hat Meta 4 Lookalike-Zielgruppen selbst angelegt (52545828885706, 52545828886106, 52545828885906, 52545828886306). Sie hängen an nichts, nicht gelöscht.
- Platzierungen: Facebook, Instagram, Threads, alle Positionen. Audience Network ist nicht dabei (in der kalten Gruppe Frequenz 13,82). Folge: manuelle Platzierungen statt Advantage-Platzierungen.
- Standort-Arten: gesendet home und recent, live zeigt Meta zusätzlich frequently_in (wie bei der kalten Gruppe).
- UTM: gleiche Creatives, `utm_content={{ad.name}}`. Die Anzeigennamen enden auf "- Warm", in WooCommerce sind warme Käufe also am utm_content erkennbar.
- Kampagnenbudget unverändert 50 € je Tag für beide Gruppen zusammen, Meta verteilt selbst. Ende unverändert 22.12.2026 23:59.
- Neue Gruppe ist in der Lernphase. Prüfen am 14.12.2026: Verteilung der Ausgaben kalt gegen warm, Frequenz warm (Startwert für Retargeting 6,0), Warenkorb, Kasse, Käufe, Bestellungen mit utm_content "Warm".

**Überarbeitete Fassungen (ENTWURF, nicht live, je Hook eine Anzeige in der kalten und eine in der warmen Gruppe):**

| Hook | Creative | Anzeige kalt (52545430206506) | Anzeige warm (52545828844306) | Bild Feed (Hash) | Bild Story (Hash) |
| --- | --- | --- | --- | --- | --- |
| V2 Geschenkbox Preisanker | 2481120522297421 | 52545829353106 | 52545829385306 | 60b7bc21f4edb6e94964450056969f52 | 23f9cd3d5e099ca2638660302c07594e |
| V2 Teenager Preisanker | 1695927788775378 | 52545829360706 | 52545829385506 | ef4b265ed3ef650d398cea093d7246a3 | 4862a28954f08747d9f28fa2e0d13fbb |
| V2 Bestie Friend Pass | 2681050468992579 | 52545829363506 | 52545829385706 | 09e4547891c8c7714a328f90584198a4 | 28fb2e143b360638b0fcdb3b5f384c5a |
| V2 Sofort per Mail (ersetzt den Hook "Tanzen schenken!") | 1124466787080520 | 52545829374506 | 52545829385906 | 3c9115637027dc1bb3c0f6d1b5877fd9 | 4b7dbd38d89e356743759bc9a6a549bc |

- Texte, Quellen jeder Zahl, Motive und Vorschau-Links: `freigaben/2026-12-11-gutschein-ueberarbeitet/` (Datei `texte-und-vorschau.md`).
- Aufbau: Kaufgrund im ersten Satz, 3 kurze Blöcke, Preisanker, Frist Weihnachten und Abholtag 23.12. Link, UTM, Button, Seite, Instagram wie bisher. KI-Kennzeichnung OPT_IN bei allen vier, Advantage+ Creative Anpassungen aus.
- Ersparnis nur im Wortlaut der Gutschein-Seite (Preisfeld, Attribut data-save): Paket 49 € "Du sparst bis zu 30 €", Paket 99 € "Du sparst 59 €", Paket 199 € "Du sparst 196 €, Friend Pass inklusive", Paket 399 € "Du sparst 312 €, Friend Pass inklusive". Verwendet: 59 € und 196 €. Ein Statt-Preis steht nicht auf der Seite, nur das Musterbild des PDF zeigt "Wert 158 €". In Notion steht keine dieser Zahlen.
- Nicht verwendet: "einlösbar auch schon im Dezember" (Studios 24.12.2026 bis 10.01.2027 zu).
- Veröffentlichen nur mit object_ids genau der gewünschten Anzeigen. Beim Veröffentlichen einer neuen Fassung die alte Fassung desselben Hooks pausieren, sonst teilen sich 8 Anzeigen je Gruppe 50 € je Tag.
- Entwürfe im Konto am 11.12. 09:02: diese 8 Anzeigen und der alte Entwurf an Landsberg Cold 52537508895906 (unverändert, Zeitstempel gleich).
- Nachtrag 12.12.2026: Die 8 Fassungen V2 sind seit 11.12. 09:47 live (Manager, Damian: "A"), die 8 alten Fassungen pausiert. Die 4 warmen V2-Anzeigen tragen live eigene Creatives, nicht die aus der Tabelle: 52545829385306 Creative 1054210534387956 (Geschenkbox), 52545829385506 Creative 3812126715610100 (Teenager), 52545829385706 Creative 1198429382744523 (Bestie), 52545829385906 Creative 1133412962905504 (Sofort per Mail). Überschrift, Link, Button und UTM gleich. Die kalten V2-Anzeigen tragen die Creatives aus der Tabelle.

### Auswertung 12.12.2026 07:55: "Warm" liefert kaum (nur gelesen, nichts geändert)

Zahlen (Konto-Zeitzone, 12.12. bis 07:55):

| Zeitraum | Gruppe | Ausgaben | Impressionen | Reichweite | Frequenz | Link-Klicks | Seitenaufrufe |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 11.12. | Kampagne | 49,40 € | 13.162 | 9.359 | 1,41 | 156 | 133 |
| 11.12. | Kalt 52545430206506 | 48,82 € | 12.941 | 9.216 | 1,40 | 155 | 132 |
| 11.12. | Warm 52545828844306 | 0,58 € | 221 | 179 | 1,23 | 1 | 1 |
| 12.12. bis 07:55 | Kalt | 10,03 € | 2.430 | 2.151 | 1,13 | 25 | 23 |
| 12.12. bis 07:55 | Warm | 0,05 € | 14 | 14 | 1,00 | 1 | 1 |
| 09.12. bis 12.12. 07:55 | Kampagne | 108,47 € | 28.810 | 18.830 | 1,53 | 329 | 290 (0,37 €) |

Warenkorb, Kasse, Käufe laut Meta: in allen Zeilen 0. Tage: 09.12. 10,63 €, 10.12. 38,32 €, 11.12. 49,40 €.

Belegt:
- Kein Fehler, keine Sperre: ads_get_errors leer. Warm status ACTIVE, Lieferung active, Unterstatus in_learning_phase, learning_stage_info LEARNING mit 2 Ergebnissen, letzte wesentliche Änderung laut Meta 11.12. 08:57:07 (der Anzeigentausch 09:47 zählt dort nicht). Alle 4 warmen V2-Anzeigen 09:49 bis 09:50 genehmigt, je ein Eintrag "Started delivery" (10:10, 10:36, 18:35, 19:44).
- Budget: Kampagnenbudget 50 € je Tag, Gebot "Highest volume", kein Gebotslimit, an beiden Anzeigengruppen weder Mindestausgabe (daily_min_spend_target) noch Obergrenze (daily_spend_cap). Die Kampagne hat am 11.12. 49,40 € von 50 € ausgegeben, davon 98,8 % kalt. Warm ist also nicht blockiert, es bekommt keinen Anteil.
- Stundenwerte 11.12.: höchster Wert Warm 46 Impressionen (22 Uhr). Von 10:00 bis 13:59 gab Kalt nach dem Anzeigentausch nur 1,64 € aus (bis 09:59 waren erst 14,92 € weg), Warm in derselben Zeit 0,09 € und 32 Impressionen. Freies Budget allein hat Warm also nicht anlaufen lassen.
- Listen (alle Lieferstatus ACTIVE): Instagram-Interaktionen 19.900 bis 23.400 (Code 200), Facebook-Interaktionen 1.000 bis 1.100 (200), Video Views 50 % 1.000 (Code 441 ohne Text, zuletzt aktualisiert 11.12. 16:58), Website 30 Tage 20 (200, zuletzt aktualisiert 08.03.2026, hängt nur an Warm), Mitgliederliste 1.000 (200, Stand 07.10.2026). Bei 1.000 und 20 sind Unter- und Obergrenze gleich. Der Pixel zählt rund 28.000 PageViews in 28 Tagen, die 20 können also nicht die echte Besucherzahl sein.
- Platzierungen Warm 11. und 12.12. (235 Impressionen): Facebook Reels Overlay 167 (71 %), Facebook Reels 46 (20 %), Instagram zusammen 13 (5,5 %). Kalt im selben Zeitraum: Instagram 7.593 von 15.371 (49 %). Warm erreicht auf Instagram fast niemanden, obwohl die größte Liste eine Instagram-Liste ist.
- Aktivitätsprotokoll seit 11.12. 08:50: 08:56 Warm angelegt, Advantage Custom Audience aus, 08:57 aktiv, Gebot automatisch. 09:47 bis 09:53 Tausch der 8 Anzeigen. Danach nur Liefermeldungen von Meta und 23:43 eine Abbuchung 38,21 €. Kategorien budget, targeting, ad_set vollständig gelesen: keine weitere Änderung.
- Meta-Hilfe zum Kampagnenbudget: Anzeigengruppen mit der größten Zielgruppe bekommen voraussichtlich das meiste Budget, ohne Mindestausgabe geht es dorthin, wo es kurzfristig am günstigsten ist. Eine Mindestausgabe ist ein Zielwert, keine Garantie.
- Opportunity Score Konto 96, einzige Empfehlung betrifft Kalt (Bild und Video mischen). Zu Warm nichts.

Vermutung (nicht belegbar über den Connector):
- Die nutzbare Zielgruppe (Listen, davon nur 25 km um Augsburg und Landsberg, 18 bis 65) ist deutlich kleiner als die Summe der Listen (höchstens rund 26.500 vor Überschneidung und Ortsfilter).
- Kalt deckt dieselben Personen ab (gleiche Region, Advantage-Zielgruppe an, Lernphase fertig). Meta lässt je Person nur eine Anzeige des Kontos in die Auktion, Kalt gewinnt. Die warmen Personen sehen die Gutscheine dann vermutlich trotzdem, nur über Kalt.
- Code 441 heißt nach meiner Kenntnis "Liste wird gerade befüllt". Der Connector liefert dazu keinen Text.
- Website 30 Tage war seit 03/2026 ungenutzt und füllt sich erst seit 11.12.

Nicht prüfbar: geschätzte Größe der Anzeigengruppe (keine Reichweitenschätzung im Connector), Überschneidung der Listen untereinander und mit Kalt, Anteil der Listen im Ortsfilter, aus welcher Liste die 179 erreichten Personen stammen.

Vorschläge (nicht umgesetzt, Freigabe nötig):
1. Mindestausgabe für Warm 10 € je Tag (Feld daily_min_spend_target an 52545828844306, sonst nichts, Kampagnenbudget bleibt 50 €). Ob ads_update_entity das Feld schreibend annimmt, ist nicht geprüft.
2. Nur wenn Warm 24 Stunden nach 1 unter 3 € bleibt: die 5 Listen in Kalt 52545430206506 ausschließen. Startet bei Kalt vermutlich die Lernphase neu.

Weitere Beobachtungen:
- Meta legt zu Anzeigen mit zwei Bildformaten eigene Unterobjekte an ("<Anzeigenname>_Group_1", zum Beispiel 52545839547506). Sie tauchen nur im Aktivitätsprotokoll auf, nicht in der Anzeigenliste.
- Audience Network in Kalt läuft weiter: 11. und 12.12. 1.946 Impressionen an 149 Konten für 1,58 € (Frequenz rund 13,6).
- Frequenz je Anzeige seit 09.12.: alle aktiven Anzeigen 1,02 bis 1,23. Über 3,0 nur zwei pausierte alte Fassungen (Tanzen schenken 4,90, Teenager 4,24).
- Entwürfe im Konto 12.12.: nur der alte an Landsberg Cold 52537508895906 (unverändert).

### Auswertung 14.12.2026 07:52 (KW 50, nur gelesen, nichts geändert)

Fakten vom Manager: Echte Verkäufe seit Kampagnenstart laut Damian (13.12.): 1, über 399 €. Purchase im Pixel sind "Ereignisse", nicht Verkäufe. Die Frage "Mindestausgabe 10 € je Tag für Warm" ist am 13.12. 12:00 ohne Antwort abgelaufen, nichts geändert.

**Konto KW 50 (07.12. bis 13.12.):** 07.12. 0 €, 08.12. 0 €, 09.12. 10,63 €, 10.12. 38,32 €, 11.12. 49,56 €, 12.12. 48,74 €, 13.12. 63,32 €. Summe 210,57 €, alles Gutschein-Kampagne 52545430177106 (Kampagnensumme gleich Kontosumme). Probestunden-Werbung 0 €. Nach Standort nicht trennbar (eine Kampagne für Augsburg und Landsberg). 54.366 Impressionen, Reichweite 31.067, Frequenz 1,75, 580 Link-Klicks, 525 Seitenaufrufe, 0,40 € je Seitenaufruf. Der 13.12. lag 27 % über dem Tagesbudget von 50 € (Meta gleicht über die Woche aus). 4 Wochen davor: KW 46 2.360,36 €, KW 47 2.279,58 €, KW 48 2.118,78 €, KW 49 65,26 €.

**Gutschein-Kampagne 09.12. 19:55 bis 14.12. 07:52:** 216,06 €, 55.783 Impressionen, Reichweite 31.679, Frequenz 1,76, 594 Link-Klicks (559 Personen), Klickrate 1,06 %, 0,36 € je Klick, 540 Seitenaufrufe, 0,40 € je Seitenaufruf. Warenkorb, Kasse, Käufe, Kaufwert laut Meta: 0 auf jeder Ebene (Kampagne, Anzeigengruppe, Anzeige).

| Gruppe oder Anzeige (ID) | Ausgaben | Impressionen | Reichweite | Frequenz | Link-Klicks | Klickrate | je Klick | Seitenaufrufe | je Seitenaufruf |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Kalt 52545430206506 | 214,41 € | 55.227 | 31.568 | 1,75 | 588 | 1,06 % | 0,36 € | 534 | 0,40 € |
| Warm 52545828844306 | 1,65 € | 556 | 346 | 1,61 | 6 | 1,08 % | 0,28 € | 6 | 0,28 € |
| Kalt alt: Geschenkbox Weihnachten 52545430286506 | 58,09 € | 14.276 | 11.781 | 1,21 | 178 | 1,25 % | 0,33 € | 164 | 0,35 € |
| Kalt alt: Static Teenager 52545754868506 | 2,94 € | 2.192 | 517 | 4,24 | 17 | 0,78 % | 0,17 € | 9 | 0,33 € |
| Kalt alt: Static Bestie 52545754881706 | 1,98 € | 860 | 471 | 1,83 | 8 | 0,93 % | 0,25 € | 6 | 0,33 € |
| Kalt alt: Static Tanzen schenken 52545754885906 | 0,86 € | 965 | 197 | 4,90 | 0 | 0 % | | 0 | |
| Kalt V2 Geschenkbox Preisanker 52545829353106 | 81,03 € | 20.545 | 13.895 | 1,48 | 203 | 0,99 % | 0,40 € | 185 | 0,44 € |
| Kalt V2 Bestie Friend Pass 52545829363506 | 65,35 € | 15.390 | 11.923 | 1,29 | 170 | 1,10 % | 0,38 € | 158 | 0,41 € |
| Kalt V2 Teenager Preisanker 52545829360706 | 3,93 € | 932 | 855 | 1,09 | 11 | 1,18 % | 0,36 € | 11 | 0,36 € |
| Kalt V2 Sofort per Mail 52545829374506 | 0,23 € | 67 | 66 | 1,02 | 1 | 1,49 % | 0,23 € | 1 | 0,23 € |
| Warm V2 Bestie Friend Pass 52545829385706 | 1,31 € | 428 | 272 | 1,57 | 6 | 1,40 % | 0,22 € | 6 | 0,22 € |
| Warm V2 Sofort per Mail 52545829385906 | 0,25 € | 83 | 70 | 1,19 | 0 | | | 0 | |
| Warm V2 Geschenkbox 52545829385306 | 0,05 € | 22 | 18 | 1,22 | 0 | | | 0 | |
| Warm V2 Teenager 52545829385506 | 0,00 € | 2 | 2 | 1,00 | 0 | | | 0 | |
| Warm alt, 4 Anzeigen zusammen | 0,04 € | 21 | | | 0 | | | 0 | |

Kauf vom 13.12.: Meta schreibt ihn Stand 14.12. 07:52 keiner Anzeige zu. Attribution der Kampagne ist 7 Tage Klick plus 1 Tag Ansicht (1d_view_7d_click), Käufe darin 0, also in beiden Fenstern 0. Getrennt je Fenster liefert der Connector nur "Ergebnisse" (hier Seitenaufrufe), dort "Not available". Auf Kontoebene 07.12. bis 14.12. schreibt Meta 4 ViewContent, 2 Kassenbeginne und 1 Lead Anzeigen zu, keinen davon der Gutschein-Kampagne (also älteren, pausierten Anzeigen).

**Alt gegen V2 (nur Kalt):**

| Fassung | Zeitraum | Ausgaben | Impressionen | Link-Klicks | Klickrate | je Klick | Seitenaufrufe | je Seitenaufruf | CPM |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Alt, 4 Anzeigen | 09.12. 19:55 bis 11.12. 09:47 (rund 38 Stunden) | 63,87 € | 18.293 | 203 | 1,11 % | 0,31 € | 179 | 0,36 € | 3,49 € |
| V2, 4 Anzeigen | 11.12. 09:47 bis 14.12. 07:52 (rund 70 Stunden) | 150,54 € | 36.934 | 385 | 1,04 % | 0,39 € | 355 | 0,42 € | 4,08 € |

- Belegt: V2 klickt nicht besser (1,04 % gegen 1,11 %, Unterschied im Zufallsbereich). Der Seitenaufruf kostet mit V2 19 % mehr, davon 17 Punkte durch den höheren Preis je 1.000 Impressionen. Geschenkbox allein: alt 1,25 % und 0,35 €, V2 0,99 % und 0,44 €. Verkäufe laut Meta: beide 0.
- Nicht belegbar: ob V2 besser oder schlechter verkauft (1 Verkauf insgesamt, keiner Anzeige zugeschrieben), und ob der Unterschied am Text liegt. Kein paralleler Test: nacheinander, andere Wochentage (Mi und Do gegen Fr bis So), Budget am 10.12. von 30 auf 50 €, näher an Weihnachten, Meta verteilt selbst.
- Meta verschiebt innerhalb von V2 zu Bestie Friend Pass: 11.12. 4,90 €, 12.12. 13,98 €, 13.12. 41,00 € von 62,42 €, 14.12. bis 07:52 5,47 € von 5,47 €. Geschenkbox V2: 26,22 €, 33,79 €, 21,02 €, 0 €.

**Warm seit 12.12.:** 11.12. 0,58 € (221 Impressionen), 12.12. 0,15 € (44), 13.12. 0,90 € (285), 14.12. bis 07:52 0,02 € (6). Zusammen 1,65 € (0,76 % der Kampagne), weiter Lernphase (6 Ergebnisse), Einstellungen unverändert seit 11.12. 08:57. 542 von 556 Impressionen auf Facebook, Instagram 13 (seit 12.12. keine neue). Fast nur eine Anzeige liefert (Bestie Friend Pass Warm, 428 Impressionen). Auslieferung hat sich nicht geändert. Neue Zahlen, die eine Mindestausgabe stützen: keine (6 Seitenaufrufe sind zu wenig).

**Pixel 553068528208679, 07.12. bis 13.12. (Tage in unserer Zeit, aus Stundenwerten umgerechnet, Summe Browser plus Server):**

| Tag | PageView | ViewContent | AddToCart | InitiateCheckout | Purchase |
| --- | --- | --- | --- | --- | --- |
| 07.12. | 1.001 | 221 | 20 | 65 | 4 |
| 08.12. | 1.026 | 218 | 3 | 32 | 0 |
| 09.12. | 841 | 187 | 0 | 36 | 0 |
| 10.12. | 1.113 | 144 | 3 | 32 | 0 |
| 11.12. | 1.419 | 182 | 0 | 24 | 0 |
| 12.12. | 1.110 | 182 | 0 | 33 | 0 |
| 13.12. | 1.467 | 183 | 3 | 39 | 3 |
| Summe | 7.977 | 1.317 | 29 | 261 | 7 |

- **Jedes Ereignis kommt rund dreifach an (1 Browser, 2 Server), nicht nur Purchase.** Browser gegen Server 07.12. bis 14.12.: PageView 2.582 gegen 5.464, ViewContent 416 gegen 902, InitiateCheckout 84 gegen 177, AddToCart 8 gegen 21, Purchase 2 gegen 5, Lead 18 gegen 36. Die echte Zahl liegt nahe an der Browser-Zahl (Filter event_source WEB_ONLY). Alle Rohzahlen aus dem Pixel in diesem Playbook (auch die 307 Lead vom 08.12.) sind deshalb rund dreimal zu hoch.
- InitiateCheckout nach Adresse (Ereignisse, 07.12. bis 13.12.): dma.dance 34 (07.12. 25, 08.12. 3, 10.12. 3, 13.12. 3), probestunde.dma.dance 172 (35, 27, 28, 22, 20, 18, 22), ohne Adresse 55. Seit Kampagnenstart auf dma.dance: 6 Ereignisse, also rund 2 Kassenbeginne (10.12. 18 Uhr, 13.12. 10 Uhr).
- AddToCart und Purchase nur auf dma.dance. AddToCart: 07.12. 20 (Browser 5), 08.12. 3 (1), 10.12. 3 (1), 13.12. 3 (1). Purchase: 07.12. 19 und 20 Uhr 4 (Browser 1), 13.12. 10 Uhr 3 (Browser 1). Seit Kampagnenstart also rund 2 Warenkörbe und 1 Kauf bei 540 Seitenaufrufen aus Anzeigen.
- ViewContent feuert nur auf probestunde.dma.dance (und dmadancecenter.simplybook.it), nie auf dma.dance. PageView nach Adresse (nur 4.296 von 8.046 Ereignissen tragen eine Adresse): dma.dance 3.566, probestunde.dma.dance 715, simplybook 13, www.dma-dancecenter.de 2.
- Grenzen des Connectors: Tageswerte von ads_get_dataset_stats laufen in Pazifik-Zeit (Tag gleich 09:00 bis 09:00 bei uns), für unsere Tage Stundenwerte holen und 9 Stunden addieren. Aufteilung nach Adresse (host) deckt nicht alle Ereignisse ab. Aufteilung nach URL kam leer zurück, ob ein InitiateCheckout auf dma.dance die Gutschein-Kasse ist, zeigt nur die gleiche Stunde wie AddToCart.

**Rechnung:** 216,06 € Ausgaben gegen 1 belegten Verkauf über 399 € (399 € ist auf der Gutschein-Seite, gelesen 14.12., der Preis des Pakets "8 Monate Dance Flat", ein Wertgutschein über 399 € wäre auch möglich, das zeigt nur WooCommerce). Käme der Verkauf aus der Werbung (nicht belegt): 216 € je Verkauf, Umsatz 1,85 € je Werbe-Euro. Laut Meta: 0 Verkäufe. Kosten je Seitenaufruf 0,40 €. Rest bei 50 € je Tag: 44,51 € heute plus 8 Tage zu 50 €, rund 445 €, Endstand rund 660 €.

**Frequenz:** alle aktiven Anzeigen 1,02 bis 1,57. Audience Network in Kalt: 3.726 Impressionen an 298 Konten, Frequenz 12,50, 1,89 € (0,9 % der Ausgaben), 16 Klicks, 8 Seitenaufrufe. Über dem Startwert 3,0, wegen 1,89 € keine Maßnahme.

**Aktivitätsprotokoll 12.12. 07:00 bis 14.12. 07:52:** nur zwei Abbuchungen (12.12. 49,49 €, 13.12. 48,86 €), keine Änderung.

Vorschläge (nicht umgesetzt, Freigabe nötig, zuerst die Bestellung vom 13.12. in WooCommerce auf utm_source prüfen):
1. Trägt die Bestellung nicht utm_source=meta: Tagesbudget der Kampagne von 50 € auf 30 €. Regelhinweis: vor dem 18.12. (7-Tage-Regel), und Warm ist in der Lernphase.
2. Trägt sie utm_source=meta: nichts ändern bis 22.12.

## Änderungen

- 09.12.2026: Entwurf Kampagne 52545430177106 mit Anzeigengruppe 52545430206506 und Anzeige 52545430286506 angelegt (nicht veröffentlicht), Creative 4145171675618193, 1 Bild hochgeladen. An bestehenden Kampagnen, Zielgruppen und am Pixel nichts geändert.
- 09.12.2026 16:06: Kampagne 52545430177106 "Gutscheine 2026-12 - Augsburg + Landsberg": Tagesbudget im Entwurf von 15 € auf 30 € gesetzt, danach Kampagne, Anzeigengruppe 52545430206506 und Anzeige 52545430286506 veröffentlicht (ACTIVE). Laufzeit 10.12.2026 06:00 bis 22.12.2026 23:59. Freigabe Damian: "Gerne mehr Budget. Und veröffentlichen", Zahl 30 € vom Manager. Prüfdatum 14.12.2026. Nächste Änderung frühestens 16.12.2026. Alle anderen Kampagnen unverändert.

- 09.12.2026 19:51: Anzeigengruppe 52545430206506 (Kampagne 52545430177106 "Gutscheine 2026-12 - Augsburg + Landsberg"): **Startzeit alt 10.12.2026 06:00, neu 09.12.2026 19:55**. Nur die Startzeit. Ende 22.12.2026 23:59, Tagesbudget 30 €, Zielgruppe, Text, Bild, Platzierungen unverändert (zurückgelesen). Freigabe Damian 09.12.2026: "Starte die Kampagne schon heute". Die Startzeit steht an der Anzeigengruppe, an der Kampagne ist sie nur lesbar (abgeleitet). Weg: ads_update_entity (gestaged), dann ads_activate_entity mit object_ids genau dieser Anzeigengruppe. Zweite Änderung an dieser Kampagne am selben Tag (7-Tage-Regel nicht eingehalten, auf Damians ausdrückliches Wort, Kampagne hatte noch nie geliefert). Nächste Änderung frühestens 16.12.2026. Prüfdatum bleibt 14.12.2026. Alle anderen Kampagnen unverändert.

- 10.12.2026 19:10: Kampagne 52545430177106 "Gutscheine 2026-12 - Augsburg + Landsberg": drei Anzeigen als ENTWURF in Anzeigengruppe 52545430206506 angelegt (52545754868506 Static Teenager, 52545754881706 Static Bestie, 52545754885906 Static Tanzen schenken), 3 Creatives, 6 Bilder hochgeladen. Nichts veröffentlicht, live nichts geändert (Aktivitätsprotokoll 10.12. leer). Reel DgxKzZCKTEO nicht angelegt (Berechtigung instagram_basic fehlt). Zählt nicht für die 7-Tage-Regel, solange nichts veröffentlicht ist. Das Veröffentlichen neuer Anzeigen wäre eine Änderung an der Kampagne vor dem 16.12.2026.

- 10.12.2026 20:11 und 20:27 (Nachtrag am 11.12. aus Postfach und Konto, vom Manager umgesetzt): Kampagne 52545430177106 Tagesbudget alt 30 €, neu 50 € (Damian: "Kampagnenbudget gerne auf 50-100€ Stellen"). Drei Static Ads 52545754868506, 52545754881706, 52545754885906 veröffentlicht (Damian: "A").

- 11.12.2026 08:56: Kampagne 52545430177106 "Gutscheine 2026-12 - Augsburg + Landsberg": **neue Anzeigengruppe "Gutscheine - Warm - Augsburg + Landsberg 25km" 52545828844306 mit 4 Anzeigen (52545828856106, 52545828859506, 52545828862906, 52545828863706) angelegt und veröffentlicht (ACTIVE).** Alt: 1 Anzeigengruppe, 4 Anzeigen. Neu: 2 Anzeigengruppen, 8 Anzeigen. Gleiche Creatives, Zielgruppe nur die 5 vorhandenen Listen, Audience Network nicht dabei, Advantage-Zielgruppe und Advantage Custom Audience aus (zweite Veröffentlichung 08:56 nur für die neue Anzeigengruppe). Kampagnenbudget 50 € je Tag, Ende 22.12.2026 23:59, kalte Anzeigengruppe 52545430206506 und ihre 4 Anzeigen unverändert (zurückgelesen, gleiche Zeitstempel). Freigabe Damian 11.12.2026: "überarbeite die anzeigen. und ja.". Regelhinweis: dritte Änderung an dieser Kampagne in 3 Tagen, 7-Tage-Regel nicht eingehalten, auf Damians ausdrückliches Wort. Nächste Änderung nach der Regel frühestens 18.12.2026, Prüfdatum 14.12.2026.
- 11.12.2026 09:00: 4 Creatives und 8 Anzeigen als ENTWURF angelegt (überarbeitete Fassungen, IDs im Abschnitt oben), 8 Bilder hochgeladen. Nichts davon veröffentlicht. Zählt nicht für die 7-Tage-Regel, solange nichts veröffentlicht ist.

## Notizen von Damian

- (über Manager, 10.12.) "Keine ads bis 01.01.": keine Probestunden-Werbung bis 01.01.2027, auch kein Entwurf. Die Gutschein-Kampagne läuft bis 22.12. weiter.

(noch keine)
