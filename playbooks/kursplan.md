# Playbook Kursplan

Angelegt 08.12.2026. Der Kursplan-Agent ergänzt Ist-Stand und IDs, der Manager trägt Damians Entscheidungen ein.

## Auftrag (Damian, 08.12.2026)

"schaut am anfang der woche wie viele probestunden die kommende woche kommen, sperrt tage für probestunden über simplybook mcp und probestunden buchungsassistenten."

## Konto

- SimplyBook Login `dmadancecenter`, Firma "DMA Dance Studios", Zeitzone Europe/Berlin, Verwaltung: https://dmadancecenter.secure.simplybook.it
- Anbieter = Standort: **1 DMA Augsburg** (Kapazität 99), **4 DMA Landsberg** (Kapazität 20). Anbieter 6 (Neu-Ulm) ist unsichtbar und stillgelegt.
- Standorte: 1 DMA Augsburg, 2 DMA Landsberg. 3 Lauingen und 4 Neu-Ulm sind unsichtbar.
- Am Standort 1 hängt neben Anbieter 1 auch eine Anbieter-ID 9, die in der Anbieterliste nicht vorkommt (gelesen 08.12.2026). Bedeutung fehlt, nicht anfassen.
- Jede Class ist ein Service mit eigenem Wochenplan (get_schedule mit service_id). Beispiel 177 Female Beginner Augsburg: Di 19:00 bis 21:15 mit Pause 20:00 bis 20:15, Mi 17:00, Do 17:00, So 15:00. Das deckt sich mit dem Master Stundenplan.

## Services (gelesen 08.12.2026 in der Bestandsaufnahme: 47 Stück, 26 Augsburg, 21 Landsberg, alle aktiv und sichtbar)

Augsburg (Anbieter 1):

| ID | Class | ID | Class |
| --- | --- | --- | --- |
| 139 | Urban Foundation (69 € seit 09.12.2026, 4 Termine, höchstens 30, Steuersatz fehlt) | 153 | Femme Foundation (69 € seit 09.12.2026, 4 Termine, höchstens 30, Steuersatz fehlt) |
| 183 | Urban Dance Beginner | 140 | Urban Dance Regular |
| 141 | Urban Dance Performer | 152 | Urban Dance Ü30 |
| 178 | K-Pop Beginner | 142 | K-Pop Regular |
| 143 | K-Pop Performer | 176 | Commercial Beginner |
| 144 | Commercial Regular | 145 | Commercial Performer |
| 177 | Female Beginner | 146 | Female Regular |
| 147 | Female Performer | 179 | Heels Beginner |
| 148 | Heels Regular | 149 | Heels Performer |
| 150 | Reggaeton Beginner | 151 | Reggaeton Regular |
| 182 | Contemporary Beginner | 158 | Minis Dance ab 4 J. |
| 154 | Kids Dance ab 6 J. | 155 | Kids Dance ab 9 J. |
| 156 | Kids Dance ab 9 J. Regular | 157 | K-Pop Kids ab 9 J. |

Landsberg (Anbieter 4):

| ID | Class | ID | Class |
| --- | --- | --- | --- |
| 167 | Urban Dance Beginner | 168 | Urban Dance Regular |
| 169 | Urban Dance Ü30 | 174 | Teens Dance Regular |
| 162 | K-Pop Beginner | 163 | K-Pop Regular |
| 164 | Commercial Beginner | 165 | Commercial Regular |
| 172 | Female Beginner | 173 | Female Regular |
| 175 | Heels Beginner | 166 | Contemporary Beginner |
| 170 | Reggaeton Beginner | 171 | Reggaeton Regular |
| 159 | Kids Dance ab 6 J. | 184 | Kids Dance ab 6 J. Regular |
| 160 | Kids Dance ab 9 J. | 185 | Kids Dance ab 9 J. Regular |
| 161 | K-Pop Kids ab 9 J. | 186 | Urban Foundation (69 €, neu, siehe Ist-Stand) |
| 187 | Femme Foundation (69 €, neu, siehe Ist-Stand) | | |

Crew, Kids Crew und Teens Crew sind nicht online buchbar und haben keinen Service.

## Wochenplan je Class in SimplyBook (get_schedule mit service_id, gelesen 08.12.2026)

Augsburg: 139 Di 19:00, Fr 18:00. 153 Mi 19:00. 183 Mo 17:00. 140 Mo 18:00, Do 17:00, So 16:00. 141 Mo 19:00, Do 18:00, So 17:00. 152 Di 20:15, Do 20:15. 178 Fr 17:00, Sa 16:00. 142 Di 17:00, Fr 18:00, Sa 17:00. 143 Di 18:00, Fr 19:00. 176 Di 17:00. 144 Di 18:00, Fr 19:00. 145 Fr 20:15. 177 Di 19:00 und 20:15, Mi 17:00, Do 17:00, So 15:00. 146 Mi 18:00, Do 19:00, So 17:00. 147 Do 20:15. 179 So 16:00. 148 Mi 18:00, So 18:00. 149 Mi 19:00. 150 Do 18:00. 151 Do 19:00. 182 Mo 20:15, Mi 20:15. 158 So 15:00. 154 Mo, Mi, Fr 16:00. 155 Mo, Mi, Fr 17:00. 156 Mo 18:00. 157 Sa 15:00.

Landsberg: 159 Di 16:00, Fr 15:00. 160 Di 17:00, Fr 16:00. 161 Mo 16:00. 162 Mo 17:00, So 16:00. 163 So 17:00. 164 Mo 18:00. 165 Mo 19:00. 166 Di 18:00. 167 Di 19:00, Fr 17:00, So 15:00. 168 Fr 18:00. 169 Di 20:15, Do 20:15. 170 Mi 17:00. 171 Mi 18:00. 172 Mi 19:00, Do 18:00, Fr 19:00. 173 Mi 20:15, Do 19:00. 174 Do 17:00. 175 Fr 20:15. 184 Do 15:00. 185 Do 16:00. 186 und 187: kein Wochentag, nur einzelne Daten als Sondertag (186 am Di 12.01. und 19.01.2027 um 19:00, 187 am Fr 15.01.2027 um 19:00 gesehen).

Der Online-Stundenplan (probestunde.dma.dance/stundenplan) wird per Skript geladen. Die Daten stehen in der Datei /assets/footer-*.js der Seite (Liste mit location, day, time, name, level, simplybook_service_id, dazu ab, bis, ausfall). WebFetch liefert die Seite leer, die Skriptdatei mit curl laden.

## Zählweise

- `get_bookings` mit filter `date_from`, `date_to`, `unit_group_id` (1 oder 4), `booking_type` "non_cancelled", `onPage` 1 und **`page` 999**. Die Zahl steht im Feld `total`, die Liste bleibt leer. Befund 08.12.2026: `onPage` 1 allein wird ignoriert, es kommen 10 volle Datensätze mit Personendaten zurück. Mit `page` 999 kommt nur die Zahl (geprüft: gleiche Summe 44).
- Je Tag: date_from = date_to = der Tag. Das sind 7 Abfragen je Standort.
- Foundation (Regel von Damian, 09.12.2026): Nur der **erste** Termin einer Foundation-Buchung zählt als Probestunde, die Folgetermine nicht. Services 139 und 153 (Augsburg, je Buchung 4 Termine) sowie 186 und 187 (Landsberg, Einzeltermine, erster Termin 12.01. bzw. 15.01.2027). Vorgehen: Foundation-Termine der Woche mit `event_id` getrennt zählen, davon nur die ersten Termine mitrechnen. Wie der erste Termin erkannt wird: Abschnitt "Erster Foundation-Termin erkennen" (festgelegt 14.12.2026, über das Anlagedatum). Das Startdatum der Kohorte taugt nicht: SimplyBook lässt jede Woche einen Start zu, die Gruppe 153 begann am 18.11., nicht im Vier-Wochen-Rhythmus aus Notion. Die alte Zählweise (alle Foundation-Termine abziehen) gilt nicht mehr.
- Eine Begleitung (+1) ist eine eigene Buchung und zählt mit.
- Zulauf: je Anlagetag eine Abfrage mit `created_date_from` = der Tag (dazu `unit_group_id`, `booking_type` "non_cancelled", `onPage` 1, `page` 999), 7 Abfragen je Standort. **Befund 14.12.2026:** `created_date_from` wirkt als genau ein Tag, `created_date_to` wird ignoriert (geprüft an Datensätzen mit bekannten Anlagetagen 04.11. bis 15.11.: Filter 04.11. bis 15.11. liefert 2, das sind genau die vom 04.11.; Filter ab 01.11. ohne Ende liefert 0). Die Zulaufzahl im Ist-Stand 08.12. ("01.12. bis 08.12.: Augsburg 11, Landsberg 3") zählt deshalb vermutlich nur den 01.12. Eine Foundation-Anmeldung erscheint im Zulauf als 4 Buchungen (alle 4 Termine haben dasselbe Anlagedatum), deshalb Foundation getrennt nennen (`event_id` 139, 153, 186, 187 mit demselben Tagesfilter).

### Erster Foundation-Termin erkennen (festgelegt 14.12.2026, Regel Damian 09.12.2026)

Grundlage: Eine Foundation-Buchung legt alle 4 Termine auf einmal an. Jeder Termin ist ein eigener Datensatz mit eigenem Buchungscode, alle 4 tragen dasselbe Anlagedatum (`record_date`, sekundengenau). Ein Feld für die Serie gibt es nicht (`batch_id` leer, `is_sequential` false). Ein Termin ist Folgetermin, wenn derselbe Service eine Woche vorher einen Termin mit demselben Anlagedatum hat. Die Folgetermine sind also auch über einen gezählten Termin erkennbar, ohne eine Person anzusehen.

Ablauf je Foundation-Tag d (nur Tage, an denen `event_id` 139, 153, 186 oder 187 überhaupt Termine hat):
1. N(d) zählen: `event_id`, date_from = date_to = d, page 999. Ist N(d) 0: fertig.
2. Vortermin p = d minus 7 Tage. N(p) zählen. Ist N(p) 0: alle N(d) sind erste Termine, fertig (nur Zahlen, kein Datensatz gelesen).
3. Sonst die Datensätze von d lesen (`event_id`, Tag d, `page` 1, `onPage` bis 50). Ausgewertet wird nur `record_date` (Anlagetag), zur Kontrolle `start_datetime` und `code`. Nichts davon wird notiert, ausgegeben oder gespeichert. Ergebnis: Zahl der Termine je Anlagetag c, N(d, c).
4. Je Anlagetag c eine Zählabfrage für p: `event_id`, Tag p, `created_date_from` c, page 999, ergibt N(p, c).
5. Erste Termine an d = Summe über alle c von max(0, N(d, c) minus N(p, c)). Liegt der Anlagetag aller Datensätze nach p, sind alle Termine erste Termine (Schritt 4 entfällt).
6. Probestunden = Buchungen gesamt minus Foundation-Termine plus erste Foundation-Termine. Im Bericht stehen beide Zahlen (Damians Zählweise und Rohzahl mit allen Foundation-Terminen).

Grenzen: Fällt p auf einen Sperrtag (Schließzeit), hat die Serie dort keinen Termin (`recurring_settings` mode "skip", Verhalten über Sperrtage ungeprüft). Dann p = letzter Kurstag des Service vor d und den Fall im Bericht nennen. Storniert jemand nur einen Einzeltermin, kann ein Folgetermin als erster zählen; das ist selten und bleibt sichtbar, weil die Rohzahl mitgemeldet wird.

Erstanwendung 14.12.2026: 153 am Mi 09.12. (10 Termine, Anlagetage 04.11. bis 15.11.), Vortermin 02.12.: alle 10 Anlagetage dort ebenso vorhanden, also 0 erste Termine (Gruppe ab 18.11., 4. Termin). 139 am Mo 07.12. (1 Termin, Anlagetag 19.09.), am 30.11. derselbe Anlagetag vorhanden, also 0 erste Termine. Gelesen wurden dafür 11 Datensätze, nichts davon steht im Repo.
- Die Antwort einer vollen Liste ist sehr groß (rund 3.000 Zeichen je Buchung, mit Personendaten). Nur für eine einzelne Class und mit kleinem onPage abrufen.
- Buchungen tragen ein Feld user_status_id (gesehen: 2 und 4). Bedeutung fehlt, vermutlich der Status für die WhatsApp-Follow-ups über Make.com. Nie ändern.

## Sperren

- Ganzer Standort an einem Datum: `update_schedule` mit `provider_id` 1 oder 4 und einem Eintrag `{date, is_day_off: true, start_time: "00:00", end_time: "00:00", breaks: []}`.
- Eine Class an einem Datum: dasselbe mit `service_id`.
- Aufheben: `delete_special_day` mit derselben ID und dem Datum.
- Prüfen: `get_schedule` mit ID und Datum liefert is_day_off 1 und is_special_day 1. Ein offener Tag ohne Sondertag liefert is_day_off 0 und is_special_day 0. Die Abfrage gibt immer nur einen Tag zurück, eine Liste aller Sondertage gibt es nicht.
- Es gibt auch Sondertage, die öffnen statt sperren (is_special_day 1, is_day_off 0 mit Uhrzeit). So sind die Foundation-Termine in Landsberg angelegt.
- Nie ohne ID aufrufen (träfe die ganze Firma). Nie day_of_week benutzen (ändert den Dauerplan).

## Buchungsassistent (probestunde.dma.dance)

- Befund 08.12.2026 aus dem öffentlichen Skript der Seite: Der Assistent meldet sich an der öffentlichen SimplyBook-Schnittstelle an (user-api.simplybook.it) und holt die freien Zeiten live mit getStartTimeMatrix, gebucht wird mit book. Eine Sperre in SimplyBook nimmt den Termin also auch im Assistenten aus der Auswahl. Bei der ersten echten Sperre einmal auf der Seite nachsehen und hier bestätigen.
- Die Seite /stundenplan/ zeigt einen festen Wochenplan aus dem Website-Projekt. Einzelne Sperrtage erscheinen dort nicht. Änderungen am Wochenplan selbst macht der Agent `web`.
- Nach der Buchung geht ein Aufruf an Make.com (WhatsApp-Follow-ups). Nicht anfassen.

## Sperr-Regeln

| Regel | Quelle | Stand |
| --- | --- | --- |
| Gesetzliche Feiertage in Bayern: geschlossen, beide Standorte sperren | Onboarding Studioleitung ("Feiertage geschlossen") | Stufe 1: Vorschlag, Sperre erst nach Damians Wort |
| Schließzeit 24.12.2026 bis 10.01.2027: beide Standorte sperren | Damian 08.12.2026 ("wir haben von 24.12 bis 10.01 geschlossen"), Notion nennt noch 27.12. bis 05.01. | Freigegeben und gesperrt am 08.12.2026, siehe "Gesetzte Sperren" |
| Volle Classes sperren | Tools & Zugänge ("volle Kurse und Feiertage sperren") | Damian 09.12.2026, Antwort B: keine Sperre wegen Auslastung, nur wenn eine Leitung die Class als voll meldet. Sonst nur zählen und melden |
| Kein Probeschüler in Performer-Classes ohne Erfahrung, Crew nie | DMA Kurssystem | regelt der Assistent, nichts zu sperren |

## Ist-Stand 08.12.2026 (Einrichtung, nur gelesen)

- Woche Mo 07.12. bis So 13.12.: Augsburg 44 Buchungen (darin Foundation-Termine, noch nicht getrennt gezählt), Landsberg 14 Buchungen.
- Stichprobe Mo 28.12. (Betriebsurlaub): Landsberg ist als Sondertag gesperrt. **Augsburg ist offen** (Regelzeit 09:00 bis 23:30, kein Sondertag). Die übrigen Tage vom 27.12. bis 05.01. und die Feiertage sind noch nicht geprüft.
- **Abweichung Foundation-Preis:** In SimplyBook kosten Urban Foundation (139) und Femme Foundation (153) 49 €, der Text nennt "Einmalig 79 EUR, bis 31.10.2026 für 49 EUR". Notion (DMA Kurssystem, Stand 02.11.2026) nennt 49 € bis 30.11.2026 und ab 01.12.2026 regulär 69 €. Drei Angaben, die sich widersprechen. Frage an Damian, was gilt.
- Text am Standort Augsburg: "deine ersten zwei Stunden sind kostenlos". DMA Kurssystem: "Die erste Stunde ... ist gratis". Tools & Zugänge nennt eine zweite Probestunde nach der ersten. Klären, welche Formulierung nach außen gilt.

## Ist-Stand 08.12.2026 (Bestandsaufnahme, nur gelesen)

Zahlen:
- Woche Mo 07.12. bis So 13.12.: Augsburg 44 Buchungen, davon 11 Foundation-Termine (139: 1, 153: 10), also 33 Probestunden. Landsberg 14 Buchungen, alles Probestunden.
- Folgewoche 14.12. bis 20.12.: Augsburg 7, Landsberg 3. 21.12. bis 26.12.: Augsburg 0.
- Neu angelegte Buchungen 01.12. bis 08.12.: Augsburg 11, Landsberg 3.

Sondertage (geprüft 24.12.2026 bis 06.01.2027 je Anbieter, andere Tage der 60 Tage nicht einzeln geprüft):

| Datum | Augsburg (1) | Landsberg (4) |
| --- | --- | --- |
| Do 24.12. | gesperrt | **offen** |
| Fr 25.12., Sa 26.12. (Feiertage) | gesperrt | gesperrt |
| So 27.12. bis Do 31.12. (Betriebsurlaub) | **offen** | gesperrt |
| Fr 01.01. (Feiertag) | gesperrt | gesperrt |
| Sa 02.01. bis Di 05.01. (Betriebsurlaub) | **offen** | **offen** |
| Mi 06.01. (Feiertag) | gesperrt | gesperrt |

Buchungen auf den offenen Tagen: Augsburg 27.12. bis 05.01.: 0. Landsberg 24.12. bis 06.01.: 0. Der nächste Feiertag danach ist Karfreitag, 26.03.2027 (außerhalb der 60 Tage).

Wochenplan:
- Augsburg: alle 26 Services decken sich mit dem MASTER STUNDENPLAN (Notion, Stand 17.10.2026). Keine Abweichung in Tag oder Zeit.
- Augsburg, Online-Stundenplan: Urban Foundation Di 19:00 trägt dort "bis 20.10.2026", Femme Foundation Di 19:00 "bis 17.11.2026". Seitdem zeigt der Online-Plan am Di 19:00 in Studio 2 nichts. SimplyBook (139) und Master führen Di 19:00 weiter.
- Augsburg, Online-Stundenplan: Ausfall K-Pop Regular Di 01.12. und K-Pop Performer Di 08.12. eingetragen. In SimplyBook ist 143 am 08.12. nicht gesperrt (0 Buchungen).
- Landsberg: 18 Services decken sich mit dem Online-Stundenplan. Eine Notion-Seite für Landsberg fehlt weiter.
- **Landsberg 174 Teens Dance Regular:** SimplyBook Do 17:00 offen und sichtbar. Online-Stundenplan: geschlossen, "Do 17:00 ist seit 05.11.2026 Teens Crew (nur auf Einladung)". Künftige Buchungen: 0.
- **Landsberg 186 und 187 (Foundation, neu):** je 69 €, sichtbar, kein Wochentag, Termine als einzelne Sondertage Di 19:00 ab 12.01.2027 (186) und Fr 19:00 ab 15.01.2027 (187). Dazu passend sind 167 (Urban Dance Beginner) am Di 12.01. und 172 (Female Beginner) am Fr 15.01. gesperrt, der Online-Plan nennt Ausfall Di 12.01. bis 02.02. und Fr 15.01. bis 05.02.2027. Notion (DMA Kurssystem, Stand 02.11.2026) sagt: "Landsberg: keine Foundation". Anders als in Augsburg fehlen die Einstellung "4 Termine je Buchung" (recurring_settings leer) und die Obergrenze (limit_booking 0, Augsburg 30). Der Folgetermin 19.01. ist einzeln buchbar. Im Online-Stundenplan stehen die beiden Kurse nicht. Buchungen bisher: 0.
- Landsberg, Online-Stundenplan: Urban Dance Ü30 Di 20:15 wird dort ab 12.01.2027 als Regular geführt, Service 169 heißt weiter Beginner.

Preise und Texte Foundation:
- Augsburg 139 und 153: Preis 49 €, Text "Einmalig 79 EUR, bis 31.10.2026 für 49 EUR". Notion: 49 € statt 69 € bis 30.11.2026, ab 01.12.2026 regulär 69 €. Landsberg 186 und 187: 69 €, Text "Einmalig 69 EUR". Drei verschiedene Regelpreise (79, 69, 49), Frage an Damian offen.
- Inhalte der Texte (Stile, 4 Wochen, ab 16 bei Femme) decken sich mit Notion.
- Firmenbeschreibung in SimplyBook: "DIE HipHop & Breakdance Tanzschule in Augsburg!". Breakdance steht nicht im Kurssystem.

## Foundation-Preis Augsburg (Sonderauftrag 09.12.2026, nur gelesen, nichts geändert)

Entscheidung Damian laut Manager, 09.12.2026, Antwort "A": 69 € gilt, Preis und Text in SimplyBook anpassen lassen. **Nicht umgesetzt:** Die festen Regeln des Kursplan-Agenten (`.claude/agents/kursplan.md`) verbieten update_service ausdrücklich, und eine Nachricht kann diese Regel nicht aufheben. Der Agent hat nur gelesen und die Änderung vorbereitet.

Stand vorher (get_service_item, 09.12.2026), 139 und 153 gleich bis auf Name und Text:

| Feld | 139 Urban Foundation | 153 Femme Foundation |
| --- | --- | --- |
| price, currency | 49, EUR | 49, EUR |
| deposit_price | leer | leer |
| tax_id | 1 (0% Bildungseinrichtung) | 1 (0% Bildungseinrichtung) |
| duration, buffer_time_after | 60, 0 | 60, 0 |
| recurring_settings | days 7, repeat_count 4, type fixed, mode skip, price_per_session false | gleich |
| limit_booking, min_group_booking | 30, leer | 30, leer |
| is_active, is_visible | true, true | true, true |
| providers | [1] | [1] |
| picture, memberships | leer, keine | leer, keine |
| Kategorie | kein Feld in der Antwort | kein Feld in der Antwort |

- Preisangabe im Text, bei beiden nur an einer Stelle (es gibt nur ein Feld description, keine getrennte Kurzbeschreibung): "Einmalig 79 EUR, bis 31.10.2026 für 49 EUR." Soll: "Einmalig 69 EUR." So steht es wörtlich in 186 und 187 (Landsberg, Preis 69). Der übrige Text von 139 ist zeichengleich mit 186, der von 153 zeichengleich mit 187.
- Nicht stornierte Buchungen gesamt (event_id, page 999, nur total), 09.12.2026: 139: 122, 153: 89.
- Risiko bei update_service über den Connector: Das Tool kennt nur id, name, duration, is_visible (Pflicht), description, price, deposit_price, providers. recurring_settings (4 Termine), limit_booking (30) und tax_id lassen sich nicht mitgeben. Ob sie beim Schreiben erhalten bleiben, ist ungeprüft. Hinweis: Bei 186 und 187 sind genau diese drei Felder leer. Wer ändert, liest danach alle Felder zurück. Sicherer Weg: in der Verwaltung von Hand (Service bearbeiten, Preis und ein Satz im Text).

## Schließzeit 24.12.2026 bis 10.01.2027 (Nachprüfung 08.12.2026, nur gelesen)

Entscheidung Damian, 08.12.2026, wörtlich: "wir haben von 24.12 bis 10.01 geschlossen". Das ist länger als der Betriebsurlaub in Notion (Onboarding Studioleitung: 27.12. bis 05.01.). Freigabe zum Sperren: **noch keine**. Nichts gesperrt.

Stand je Tag (get_schedule mit provider_id und Datum, alle 18 Tage je Standort einzeln gelesen):

| Tag | Augsburg (1) | Landsberg (4) | Buchungen A / L |
| --- | --- | --- | --- |
| Do 24.12. | gesperrt | **offen** | 0 / 0 |
| Fr 25.12. | gesperrt | gesperrt | 0 / 0 |
| Sa 26.12. | gesperrt | gesperrt | 0 / 0 |
| So 27.12. | **offen** | gesperrt | 0 / 0 |
| Mo 28.12. | **offen** | gesperrt | 0 / 0 |
| Di 29.12. | **offen** | gesperrt | 0 / 0 |
| Mi 30.12. | **offen** | gesperrt | 0 / 0 |
| Do 31.12. | **offen** | gesperrt | 0 / 0 |
| Fr 01.01. | gesperrt | gesperrt | 0 / 0 |
| Sa 02.01. | **offen** | **offen** | 0 / 0 |
| So 03.01. | **offen** | **offen** | 0 / 0 |
| Mo 04.01. | **offen** | **offen** | 0 / 0 |
| Di 05.01. | **offen** | **offen** | 0 / 0 |
| Mi 06.01. | gesperrt | gesperrt | 0 / 0 |
| Do 07.01. | **offen** | **offen** | 0 / 0 |
| Fr 08.01. | **offen** | **offen** | 0 / 0 |
| Sa 09.01. | **offen** | **offen** | 0 / 0 |
| So 10.01. | **offen** | **offen** | 0 / 0 |

Buchungen: get_bookings über den ganzen Zeitraum 24.12. bis 10.01. je Standort liefert total 0 (nicht storniert), damit ist jeder einzelne Tag 0. Gegenprobe derselben Abfrage für 07.12. bis 13.12. Augsburg: 44, die Zählweise greift also.

Sperrliste (wartet auf Damians Freigabe, 22 Sperren, je ganzer Standort, Buchungen auf allen Tagen 0):

- Augsburg, provider_id 1, 13 Tage: 27.12., 28.12., 29.12., 30.12., 31.12.2026, 02.01., 03.01., 04.01., 05.01., 07.01., 08.01., 09.01., 10.01.2027.
- Landsberg, provider_id 4, 9 Tage: 24.12.2026, 02.01., 03.01., 04.01., 05.01., 07.01., 08.01., 09.01., 10.01.2027.

Hinweise:
- Vor dem Sperren die Buchungszahl noch einmal lesen, bis dahin können neue Buchungen auf den offenen Tagen eingehen.
- Nicht geprüft: Sondertage einzelner Services im Zeitraum (Öffnungen wie bei 186 und 187). Bekannte Foundation-Termine in Landsberg beginnen erst am 12.01.2027, also nach der Schließzeit.
- Die vorhandenen Sperren sind unterschiedlich angelegt (Feiertage 00:00 bis 00:00, andere 09:00 bis 23:30 mit is_day_off 1). Beides zählt als gesperrt.
- Notion (Onboarding Studioleitung) nennt weiter 27.12. bis 05.01. Anpassen ist Sache des Managers.

## Gesetzte Sperren

### 08.12.2026: Schließzeit 24.12.2026 bis 10.01.2027 (22 Sperren)

Freigabe Damian, 08.12.2026, wörtlich: "ja. alle 22 tage sperren." Grund: "wir haben von 24.12 bis 10.01 geschlossen".

Gesetzt mit update_schedule je Anbieter (ganzer Standort), je Datum `is_day_off` true, 00:00 bis 00:00, keine Pausen. Angelegt wie die vorhandenen Feiertags-Sperren (25.12., 26.12.).

| Standort | Gesperrte Tage | Gesetzt | Zurückgelesen (is_day_off 1, is_special_day 1) |
| --- | --- | --- | --- |
| Augsburg (provider_id 1) | 27.12., 28.12., 29.12., 30.12., 31.12.2026, 02.01., 03.01., 04.01., 05.01., 07.01., 08.01., 09.01., 10.01.2027 | 13 von 13 | 13 von 13 |
| Landsberg (provider_id 4) | 24.12.2026, 02.01., 03.01., 04.01., 05.01., 07.01., 08.01., 09.01., 10.01.2027 | 9 von 9 | 9 von 9 |

- Buchungen im Zeitraum 24.12. bis 10.01. (nicht storniert), gelesen vor und nach dem Sperren: Augsburg 0, Landsberg 0. Keine Buchung auf einem Sperrtag.
- Zusammen mit den schon vorhandenen Sperren (Augsburg 24.12., 25.12., 26.12., 01.01., 06.01., Landsberg 25.12. bis 31.12., 01.01., 06.01.) sind damit an beiden Standorten alle 18 Tage vom 24.12. bis 10.01. gesperrt.
- Wochenplan unverändert (beide Anbieter Mo bis So 09:00 bis 23:30). Mo 11.01.2027 ist an beiden Standorten offen.
- Stichprobe get_first_available_time: 177 Female Beginner Augsburg ab 27.12. liefert Di 12.01.2027 19:00. 167 Urban Dance Beginner Landsberg ab 02.01. liefert Fr 15.01.2027 17:00 (Di 12.01. ist für 167 wegen der Foundation gesperrt). Kein freier Termin in der Schließzeit.
- Aufheben einer Sperre: delete_special_day mit provider_id und Datum, nur auf Damians Wort.
- Offen: Ansicht im Buchungsassistenten auf der Seite selbst ist noch nicht nachgesehen (nur über die Schnittstelle geprüft). Die Seite /stundenplan/ zeigt Sperrtage nicht an.

### 14.12.2026: Foundation-Starts Augsburg 15.12. bis 23.12. (5 Sperren, je ein Service)

Freigabe Damian, 14.12.2026, Antwort "A" (über den Manager). Grund: Folgetermine eines Starts in diesem Zeitraum fielen in die Schließzeit 24.12.2026 bis 10.01.2027.

Gesetzt mit update_schedule und `service_id` (nicht Anbieter), je Datum `is_day_off` true, 00:00 bis 00:00, keine Pausen. Zuerst 139 am 15.12. allein, geprüft, dann die übrigen vier in je einem Aufruf je Service.

| Service | Datum | Buchungen vorher | Gesetzt | Zurückgelesen (is_day_off 1, is_special_day 1) |
| --- | --- | --- | --- | --- |
| 139 Urban Foundation | Di 15.12. | 0 | ja | ja (Sondertag 2024) |
| 139 Urban Foundation | Fr 18.12. | 0 | ja | ja (2025) |
| 139 Urban Foundation | Di 22.12. | 0 | ja | ja (2026) |
| 153 Femme Foundation | Mi 16.12. | 0 | ja | ja (2027) |
| 153 Femme Foundation | Mi 23.12. | 0 | ja | ja (2028) |

- Befund: Eine Sperre mit `service_id` trifft nur diesen Service. Anbieter 1 bleibt am 15.12., 16.12., 18.12., 22.12. und 23.12. offen (09:00 bis 23:30, kein Sondertag). Andere Classes weiter buchbar: 177 Di 15.12. 19:00 (gleiche Uhrzeit wie 139), 176 Di 15.12. 17:00, 149 Mi 16.12. 19:00 (gleiche Uhrzeit wie 153), 142 Fr 18.12. 18:00, 177 Di 22.12. 19:00, 146 Mi 23.12. 18:00.
- 139 und 153 nach dem Sperren unverändert (get_service_item, Feld für Feld gleich wie vorher): Preis 69 EUR, Text gleich, recurring_settings 7 Tage, 4 Termine, fixed, skip, limit_booking 30, sichtbar und aktiv, tax_id weiter leer. Wochenplan 139 Di 19:00 und Fr 18:00, 153 Mi 19:00, unverändert.
- get_first_available_time ab 15.12.: 139 liefert Fr 15.01.2027 18:00, 153 liefert Di 12.01.2027 19:00. Kein Foundation-Start mehr vor der Schließzeit.
- Bestehende Buchungen unberührt: 139 gesamt 126, 153 gesamt 89, Augsburg 14.12.2026 bis 31.03.2027 gesamt 27, je vor und nach dem Sperren gleich. Künftige Foundation-Termine: 139: 4 (Gruppe ab 15.01.2027), 153: 0. Keine laufende Gruppe hatte Termine an den gesperrten Tagen.
- Schließzeit: alle 36 Sperren stehen weiter (je Standort 18 von 18), Buchungen 0 / 0.
- Neu gesehen, nicht von diesem Agenten, nicht angefasst: Sondertage am Di 12.01.2027, 139 gesperrt (Sondertag 1987), 153 geöffnet 19:00 bis 20:00 (Sondertag 1983). 153 ist damit Di 12.01. und Mi 13.01. buchbar. Herkunft und Absicht fehlen.
- Aufheben: delete_special_day mit service_id und Datum, nur auf Damians Wort.

## Ist-Stand 14.12.2026 (WOCHE, nur gelesen)

- KW 50 (07.12. bis 13.12.), gelesen 14.12.: Augsburg 43 Buchungen (Mo 8, Di 3, Mi 23, Do 5, Fr 0, Sa 0, So 4), davon 11 Foundation-Termine (139 Mo 07.12.: 1, 153 Mi 09.12.: 10), erste Foundation-Termine 0. Probestunden nach Damians Regel 32. Landsberg 17 (Mo 3, Di 7, Mi 1, Do 1, Fr 3, Sa 0, So 2), keine Foundation. Am 08.12. gelesen waren es 44 und 14.
- KW 51 (14.12. bis 20.12.), Stand 14.12. früh: Augsburg 21 (Mo 3, Di 3, Mi 9, Do 3, Fr 0, Sa 3, So 0), Landsberg 10 (Mo 0, Di 4, Mi 4, Do 2, Fr 0, Sa 0, So 0). Keine Foundation-Termine. Je Class Augsburg: 182: 6, 183: 3, 177: 3, 157: 3, je 1: 140, 142, 146, 148, 151, 155, Rest 0. Landsberg: 172: 3, 159: 2, 185: 2, je 1: 160, 169, 170, Rest 0.
- KW 52 bis 23.12.: Augsburg 1 (Mo 21.12.), Landsberg 1 (Mo 21.12.).
- Zulauf (Anlagetag 07.12. bis 13.12.): Augsburg 33 (2, 7, 11, 7, 0, 2, 4), darin 1 Foundation-Anmeldung 139 mit 4 Terminen (angelegt 10.12., Start Fr 15.01.2027). Landsberg 17 (1, 4, 1, 5, 3, 0, 3).
- Schließzeit 24.12. bis 10.01.: alle 36 Sperren stehen (je Standort 18 von 18, is_day_off 1, is_special_day 1), Buchungen 0 / 0.
- Foundation Augsburg 139 und 153: Preis 69 EUR, Steuersatz weiter leer (tax_id null). Nächster Start: 139 Fr 15.01.2027 mit 1 Anmeldung, 153 keine Anmeldung nach der Schließzeit. Landsberg 186 und 187: 0.
- Foundation in SimplyBook jede Woche buchbar: get_first_available_time liefert 139 Di 15.12. 19:00 und 153 Mi 16.12. 19:00. Notion (DMA Kurssystem): "Alle vier Wochen startet eine neue Gruppe. Buchbar ist nur der Starttermin." Ein Start 15.12. bis 23.12. hätte Folgetermine in der Schließzeit.
- Augsburg Freitag: KW 50 und KW 51 je 0 Buchungen, obwohl Fr 18.12. offen und buchbar ist (Stichprobe 142 Fr 18:00, 154 Fr 16:00).
- 139 hatte bis Mo 07.12. eine Serie montags 17:00 (Anlagetag 19.09.), obwohl Master und Online-Plan Montags-Foundation nur bis 12.10. führen und der Service-Plan montags geschlossen ist. Danach keine Montagstermine mehr.
- Master Stundenplan Augsburg (zuletzt bearbeitet 11.11.2026), DMA Kurssystem (02.11.2026) und Online-Stundenplan (87 Einträge, Skript footer-BTTc0LO-.js) unverändert gegenüber 08.12.

## Notizen von Damian

- (über Manager, 09.12.) Foundation Kurs Augsburg kostet 69 € (Antwort "A"). Einmalige Ausnahme für update_service nur bei 139 und 153 (Antwort "B"), vom Manager ausgeführt. Stand 09.12. abends: 139 und 153 stehen auf 69 EUR mit "Einmalig 69 EUR.", bei beiden ging der Steuersatz verloren (vorher tax_id 1, "0% (Bildungseinrichtung)", jetzt leer), Damian setzt ihn von Hand zurück. Befund: update_service löscht den Steuersatz und kann ihn nicht setzen, die 4 Termine je Buchung und die Obergrenze bleiben erhalten. Das Verbot von update_service für den Kursplan-Agenten gilt unverändert.
- (über Manager, 09.12.) Sperr-Regel, Antwort B: Keine Sperre wegen Auslastung, keine Obergrenze je Class. Gesperrt wird nur bei Feiertagen, Schließzeiten und Classes, die eine Leitung als voll meldet. Volle Classes im Modus WOCHE nur zählen und melden.
- (über Manager, 09.12.) "Bei den Probestunden nur die erste Foundation Stunde mitrechnen. Die folgetermine nicht"
- (über Manager, 08.12.) "in zukunft nicht doppelt nachfragen": Nennt Damian eine Tatsache, aus der die Sperre eindeutig folgt (z. B. Schließzeit von X bis Y), wird ohne zweite Bestätigungsfrage gesperrt und danach gemeldet.

(noch keine)
