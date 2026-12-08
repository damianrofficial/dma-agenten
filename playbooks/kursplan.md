# Playbook Kursplan

Angelegt 08.12.2026. Der Kursplan-Agent ergänzt Ist-Stand und IDs, der Manager trägt Damians Entscheidungen ein.

## Auftrag (Damian, 08.12.2026)

"schaut am anfang der woche wie viele probestunden die kommende woche kommen, sperrt tage für probestunden über simplybook mcp und probestunden buchungsassistenten."

## Konto

- SimplyBook Login `dmadancecenter`, Firma "DMA Dance Studios", Zeitzone Europe/Berlin, Verwaltung: https://dmadancecenter.secure.simplybook.it
- Anbieter = Standort: **1 DMA Augsburg** (Kapazität 99), **4 DMA Landsberg** (Kapazität 20). Anbieter 6 (Neu-Ulm) ist unsichtbar und stillgelegt.
- Standorte: 1 DMA Augsburg, 2 DMA Landsberg. 3 Lauingen und 4 Neu-Ulm sind unsichtbar.
- Jede Class ist ein Service mit eigenem Wochenplan (get_schedule mit service_id). Beispiel 177 Female Beginner Augsburg: Di 19:00 bis 21:15 mit Pause 20:00 bis 20:15, Mi 17:00, Do 17:00, So 15:00. Das deckt sich mit dem Master Stundenplan.

## Services (gelesen 08.12.2026, 45 Stück)

Augsburg (Anbieter 1):

| ID | Class | ID | Class |
| --- | --- | --- | --- |
| 139 | Urban Foundation (49 €, 4 Termine, höchstens 30) | 153 | Femme Foundation (49 €, 4 Termine, höchstens 30) |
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
| 161 | K-Pop Kids ab 9 J. | | |

Crew und Kids Crew sind nicht online buchbar und haben keinen Service.

## Zählweise

- `get_bookings` mit filter `date_from`, `date_to`, `unit_group_id` (1 oder 4), `booking_type` "non_cancelled" und `onPage` 1. Die Zahl steht im Feld `total`. So kommt keine Personenliste in den Verlauf.
- Je Tag: date_from = date_to = der Tag. Das sind 7 Abfragen je Standort.
- Foundation abziehen: dieselbe Abfrage mit `event_id` 139 und 153. Jede Foundation-Buchung legt 4 Termine an, die zählen als Kurs, nicht als Probestunde.
- Eine Begleitung (+1) ist eine eigene Buchung und zählt mit.
- Zulauf: `created_date_from` und `created_date_to` für die letzten 7 Tage.
- Die Antwort einer vollen Liste ist sehr groß (rund 3.000 Zeichen je Buchung, mit Personendaten). Nur für eine einzelne Class und mit kleinem onPage abrufen.
- Buchungen tragen ein Feld user_status_id (gesehen: 2 und 4). Bedeutung fehlt, vermutlich der Status für die WhatsApp-Follow-ups über Make.com. Nie ändern.

## Sperren

- Ganzer Standort an einem Datum: `update_schedule` mit `provider_id` 1 oder 4 und einem Eintrag `{date, is_day_off: true, start_time: "00:00", end_time: "00:00", breaks: []}`.
- Eine Class an einem Datum: dasselbe mit `service_id`.
- Aufheben: `delete_special_day` mit derselben ID und dem Datum.
- Prüfen: `get_schedule` mit ID und Datum liefert is_day_off 1 und is_special_day 1.
- Nie ohne ID aufrufen (träfe die ganze Firma). Nie day_of_week benutzen (ändert den Dauerplan).

## Buchungsassistent (probestunde.dma.dance)

- Befund 08.12.2026 aus dem öffentlichen Skript der Seite: Der Assistent meldet sich an der öffentlichen SimplyBook-Schnittstelle an (user-api.simplybook.it) und holt die freien Zeiten live mit getStartTimeMatrix, gebucht wird mit book. Eine Sperre in SimplyBook nimmt den Termin also auch im Assistenten aus der Auswahl. Bei der ersten echten Sperre einmal auf der Seite nachsehen und hier bestätigen.
- Die Seite /stundenplan/ zeigt einen festen Wochenplan aus dem Website-Projekt. Einzelne Sperrtage erscheinen dort nicht. Änderungen am Wochenplan selbst macht der Agent `web`.
- Nach der Buchung geht ein Aufruf an Make.com (WhatsApp-Follow-ups). Nicht anfassen.

## Sperr-Regeln

| Regel | Quelle | Stand |
| --- | --- | --- |
| Gesetzliche Feiertage in Bayern: geschlossen, beide Standorte sperren | Onboarding Studioleitung ("Feiertage geschlossen") | Stufe 1: Vorschlag, Sperre erst nach Damians Wort |
| Betriebsurlaub 27.12. bis 05.01.: beide Standorte sperren | Onboarding Studioleitung | Stufe 1: Vorschlag |
| Volle Classes sperren | Tools & Zugänge ("volle Kurse und Feiertage sperren") | Obergrenze fehlt, Frage an Damian offen |
| Kein Probeschüler in Performer-Classes ohne Erfahrung, Crew nie | DMA Kurssystem | regelt der Assistent, nichts zu sperren |

## Ist-Stand 08.12.2026 (Einrichtung, nur gelesen)

- Woche Mo 07.12. bis So 13.12.: Augsburg 44 Buchungen (darin Foundation-Termine, noch nicht getrennt gezählt), Landsberg 14 Buchungen.
- Stichprobe Mo 28.12. (Betriebsurlaub): Landsberg ist als Sondertag gesperrt. **Augsburg ist offen** (Regelzeit 09:00 bis 23:30, kein Sondertag). Die übrigen Tage vom 27.12. bis 05.01. und die Feiertage sind noch nicht geprüft.
- **Abweichung Foundation-Preis:** In SimplyBook kosten Urban Foundation (139) und Femme Foundation (153) 49 €, der Text nennt "Einmalig 79 EUR, bis 31.10.2026 für 49 EUR". Notion (DMA Kurssystem, Stand 02.11.2026) nennt 49 € bis 30.11.2026 und ab 01.12.2026 regulär 69 €. Drei Angaben, die sich widersprechen. Frage an Damian, was gilt.
- Text am Standort Augsburg: "deine ersten zwei Stunden sind kostenlos". DMA Kurssystem: "Die erste Stunde ... ist gratis". Tools & Zugänge nennt eine zweite Probestunde nach der ersten. Klären, welche Formulierung nach außen gilt.

## Gesetzte Sperren

(noch keine durch den Agenten)

## Notizen von Damian

(noch keine)
