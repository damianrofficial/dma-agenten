# Protokoll Kursplan-Agent

Angelegt 08.12.2026. Ein Eintrag je Lauf, neueste unten.

### 2026-12-08 | Einrichtung (nur gelesen, durch die Einrichtungs-Sitzung) | Status: OK

- Konto, Anbieter, Standorte und 45 Services gelesen, IDs im Playbook.
- Woche 07.12. bis 13.12.: Augsburg 44 Buchungen, Landsberg 14 (mit Foundation-Terminen, nicht getrennt).
- Stichprobe 28.12.: Landsberg gesperrt, Augsburg offen.
- Foundation-Preis: SimplyBook 49 € mit Text "79 EUR, bis 31.10.2026 für 49 EUR", Notion 69 € ab 01.12.2026.
- Buchungsassistent liest freie Zeiten live aus SimplyBook (getStartTimeMatrix).
- Nichts geändert.

### 2026-12-08 | BESTANDSAUFNAHME | Stufe 1 | Status: OK

- Gelesen: Firma, 3 Anbieter, 4 Standorte, 47 Services (2 neu: 186 Urban Foundation Landsberg, 187 Femme Foundation Landsberg), Wochenplan aller 47 Services, Sondertage 24.12. bis 06.01. je Anbieter, Notion (Master Stundenplan, Kurssystem), Online-Stundenplan (Daten aus dem Skript der Seite).
- Augsburg: Wochenplan in SimplyBook deckt sich vollständig mit dem Master. Landsberg: 18 von 21 Services decken sich mit dem Online-Plan, Abweichung bei 174 (Teens Dance noch offen, online geschlossen) und 186, 187 (Foundation, laut Notion gibt es in Landsberg keine).
- Sondertage: Feiertage 25.12., 26.12., 01.01., 06.01. an beiden Standorten gesperrt. Betriebsurlaub offen in Augsburg am 27.12. bis 31.12. und 02.01. bis 05.01. (9 Tage), in Landsberg am 02.01. bis 05.01. (4 Tage). Landsberg 24.12. offen, Augsburg gesperrt. Buchungen auf diesen Tagen: 0.
- Zahlen: Woche 07.12. bis 13.12. Augsburg 44 (33 Probestunden, 11 Foundation-Termine), Landsberg 14. Folgewoche Augsburg 7, Landsberg 3. Neu angelegt 01.12. bis 08.12.: Augsburg 11, Landsberg 3.
- Foundation-Preis: Augsburg 49 € (Text 79 €, Frist 31.10.), Landsberg 69 €, Notion 69 € seit 01.12.
- Zählweise korrigiert: onPage 1 liefert trotzdem 10 Datensätze mit Personendaten. Ab jetzt zusätzlich page 999, dann kommt nur total. Einmal sind dadurch 10 Datensätze in den Verlauf des Laufs geraten, nichts davon steht in Bericht, Log oder Playbook.
- Playbook ergänzt (Services, Wochenplan, Zählweise, Ist-Stand). Nichts in SimplyBook geändert, nichts gesperrt.

### 2026-12-08 | BESTANDSAUFNAHME (Nachprüfung Schließzeit) | Stufe 1 | Status: OK

- Anlass: Damian, 08.12.2026: "wir haben von 24.12 bis 10.01 geschlossen". Länger als der Betriebsurlaub in Notion (27.12. bis 05.01.). Keine Freigabe zum Sperren.
- Gelesen: Konto geprüft (dmadancecenter), get_schedule je Tag 24.12.2026 bis 10.01.2027 für Anbieter 1 und 4 (36 Abfragen), get_bookings je Standort über den Zeitraum mit page 999 (nur total).
- Augsburg: 5 Tage gesperrt (24.12., 25.12., 26.12., 01.01., 06.01.), 13 Tage offen (27.12. bis 31.12., 02.01. bis 05.01., 07.01. bis 10.01.).
- Landsberg: 9 Tage gesperrt (25.12. bis 31.12., 01.01., 06.01.), 9 Tage offen (24.12., 02.01. bis 05.01., 07.01. bis 10.01.).
- Buchungen im Zeitraum: Augsburg 0, Landsberg 0. Gegenprobe 07.12. bis 13.12. Augsburg 44.
- Sperrliste mit 22 Sperren im Playbook, Abschnitt "Schließzeit 24.12.2026 bis 10.01.2027". Nichts gesperrt, nichts in SimplyBook geändert, keine Personendaten abgerufen.

### 2026-12-08 | SPERREN (Schließzeit 24.12.2026 bis 10.01.2027) | Stufe 1 mit Freigabe | Status: OK

- Freigabe Damian, 08.12.2026, wörtlich: "ja. alle 22 tage sperren." Liste vom Manager: Augsburg 13 Tage, Landsberg 9 Tage, je ganzer Standort.
- Konto geprüft (dmadancecenter, DMA Dance Studios).
- Buchungen im Zeitraum vor dem Sperren (get_bookings mit page 999, nur total): Augsburg 0, Landsberg 0.
- Gesetzt mit update_schedule (date, is_day_off true, 00:00 bis 00:00, keine Pausen): zuerst ein Tag zur Probe (Augsburg 27.12.), zurückgelesen, dann die übrigen 12 Tage Augsburg und 9 Tage Landsberg in je einem Aufruf.
- Augsburg (1): gesetzt 13 von 13, zurückgelesen 13 von 13 (27.12. bis 31.12.2026, 02.01. bis 05.01., 07.01. bis 10.01.2027).
- Landsberg (4): gesetzt 9 von 9, zurückgelesen 9 von 9 (24.12.2026, 02.01. bis 05.01., 07.01. bis 10.01.2027).
- Gegenprobe: Wochenplan beider Anbieter unverändert (Mo bis So 09:00 bis 23:30), Mo 11.01.2027 an beiden Standorten offen.
- Stichprobe get_first_available_time: 177 Augsburg ab 27.12. liefert Di 12.01.2027 19:00, 167 Landsberg ab 02.01. liefert Fr 15.01.2027 17:00.
- Buchungen im Zeitraum nach dem Sperren: Augsburg 0, Landsberg 0. Keine Buchung auf einem Sperrtag.
- Nichts gelöscht, keine Services, Preise oder Wochenpläne geändert, keine Personendaten abgerufen. Playbook ergänzt ("Gesetzte Sperren", Sperr-Regeln).
- Offen: Buchungsassistent auf der Seite selbst nicht nachgesehen. Notion (Onboarding Studioleitung) nennt weiter 27.12. bis 05.01.

### 2026-12-09 | Sonderauftrag Foundation-Preis Augsburg (139, 153) | Stufe 1 | Status: TEILWEISE

- Auftrag des Managers: Preis 49 auf 69 EUR und Preisangabe im Text ändern, mit Damians Antwort "A" vom 09.12.2026.
- Nicht geschrieben. Grund: update_service steht in den festen Regeln des Agenten unter "Nie", der Auftrag liegt außerhalb der drei Modi. In manager/postfach.md stand die Frage beim Lesen noch als "gestellt", nicht als beantwortet.
- Gelesen: Konto (dmadancecenter, DMA Dance Studios), Services 139, 153, 186, 187 vollständig, Buchungszahlen 139: 122, 153: 89 (nicht storniert, nur total, keine Personendaten).
- Stand vorher und Soll-Text im Playbook, Abschnitt "Foundation-Preis Augsburg". Preisangabe steht je Service an einer Stelle.
- Befund: update_service kann recurring_settings, limit_booking und tax_id nicht mitgeben, Erhalt beim Schreiben ungeprüft.
- Nichts in SimplyBook geändert.

### 2026-12-14 | WOCHE | Stufe 1 | Status: OK

- Konto geprüft (dmadancecenter, DMA Dance Studios). Nur gelesen, nichts gesperrt, nichts geändert.
- KW 50 (07.12. bis 13.12.): Augsburg 43 Buchungen, davon 11 Foundation-Termine, erste Foundation-Termine 0, Probestunden 32. Landsberg 17.
- KW 51 (Stand 14.12. früh): Augsburg 21, Landsberg 10, keine Foundation. Stärkste Class 182 Contemporary Beginner Augsburg mit 6. KW 52 bis 23.12.: je Standort 1.
- Zulauf Anlagetag 07.12. bis 13.12.: Augsburg 33 (darin 1 Foundation-Anmeldung mit 4 Terminen), Landsberg 17.
- Methode erster Foundation-Termin festgelegt (über das Anlagedatum, Playbook). Dafür 11 Datensätze gelesen (153 am 09.12., 139 am 07.12.), nur Anlagetag ausgewertet, nichts notiert.
- Befund: created_date_to wird ignoriert, created_date_from zählt genau einen Tag. Zulauf ab jetzt je Tag. Die Zulaufzahl vom 08.12. war vermutlich nur der 01.12.
- Schließzeit: 36 von 36 Sperren stehen, 0 Buchungen. Steuersatz 139 und 153 weiter leer.
- Notion und Online-Stundenplan unverändert. Neu: Foundation in SimplyBook jede Woche buchbar (Notion: nur Starttermin alle vier Wochen), Starts 15.12. bis 23.12. möglich mit Folgeterminen in der Schließzeit.
- Playbook ergänzt (Zählweise, Methode Foundation, Ist-Stand 14.12.).

### 2026-12-14 | SPERREN (Foundation-Starts Augsburg 15.12. bis 23.12.) | Stufe 1 mit Freigabe | Status: OK

- Freigabe Damian, 14.12.2026, Antwort "A" (über den Manager). Liste: 139 am 15.12., 18.12., 22.12., 153 am 16.12., 23.12.
- Konto geprüft (dmadancecenter, DMA Dance Studios). Buchungen je Service und Tag vorher (page 999, nur total): alle 5 Tage 0.
- Stand vorher gelesen: get_service_item 139 und 153, Wochenplan beider, Anbieter 1 am 15.12., 177 und 176 am 15.12. buchbar.
- Probe: 139 am 15.12. mit service_id gesperrt, zurückgelesen (is_day_off 1, is_special_day 1). Anbieter 1 am 15.12. offen, 177 (19:00) und 176 (17:00) weiter buchbar, 139 Service-Daten und Wochenplan unverändert. Dann 139 am 18.12. und 22.12., 153 am 16.12. und 23.12. gesetzt.
- Alle 5 zurückgelesen: is_day_off 1, is_special_day 1. Anbieter 1 an allen 5 Tagen offen. Stichproben 149, 142, 177, 146 an den Sperrtagen buchbar.
- get_first_available_time ab 15.12.: 139 Fr 15.01.2027 18:00, 153 Di 12.01.2027 19:00.
- Buchungen vorher und nachher gleich: 139 gesamt 126, 153 gesamt 89, Augsburg ab 14.12. 27.
- Schließzeit: 36 von 36 Sperren stehen, Buchungen 0 / 0.
- Neu gesehen, nicht angefasst: am Di 12.01.2027 ist 139 als Sondertag gesperrt und 153 als Sondertag geöffnet (19:00). Nicht von diesem Agenten gesetzt.
- Nichts gelöscht, kein update_service, kein Wochenplan geändert, keine Personendaten abgerufen. Playbook ergänzt ("Gesetzte Sperren").
