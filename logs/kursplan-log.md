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
