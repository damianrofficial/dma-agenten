# Playbook Kommunikation

Angelegt 08.12.2026. Der Kommunikations-Agent ergänzt, der Manager trägt Damians Entscheidungen ein.

## Auftrag (Damian, 08.12.2026)

"kommuniziert und informiert die leitungen über einen kanal ihrer wahl. ginge whatsapp? am besten wenns halt kostenlos wäre und die leitungen auch mit dem agenten kommunizieren könnten um selber arbeiten / änderungen in auftrag zu geben. die kommunikation aber am besten nicht über claude sondern über eigene plattform?"

## Kanal

**nicht eingerichtet** (Entscheidung von Damian offen).

## Wege im Vergleich (Stand 08.12.2026)

| Weg | Kosten | Aufwand | Urteil |
| --- | --- | --- | --- |
| Telegram-Bot | 0 € | Bot in 5 Minuten angelegt, keine Prüfung, Einzelchat und Gruppe möglich | Empfehlung |
| WhatsApp über die offizielle Cloud API von Meta | Antworten innerhalb von 24 Stunden nach einer Nachricht der Leitung frei oder fast frei, Nachrichten von uns aus außerhalb dieses Fensters nur als geprüfte Vorlage, in Deutschland rund 0,05 € je Nachricht (Angabe von Drittseiten, an der Meta-Preisliste prüfen) | eigene Nummer nur für den Bot, Prüfung des Unternehmens durch Meta, Vorlagen einreichen | geht, aber nicht kostenlos und mehr Einrichtung |
| WhatsApp über Superchat (läuft schon für Kunden) | im Tarif enthalten oder Zusatzkosten, prüfen | Leitungen schreiben an die Kundennummer, vermischt sich mit Kundenchats | nicht empfohlen |
| WhatsApp über inoffizielle Programme, die WhatsApp Web fernsteuern | 0 € | | nicht machen: verstößt gegen die Nutzungsbedingungen, die Nummer kann gesperrt werden |
| Bestehende Management-WhatsApp-Gruppen | | ein Bot kann dort nicht mitlesen | bleibt für Menschen, der Agent ist nicht drin |

Die Leitungen brauchen in keinem Fall ein Claude-Konto. Sie schreiben in Telegram oder WhatsApp, der Agent liest und antwortet.

## Technik (Vorschlag, gilt für Telegram und für WhatsApp gleich)

Notion als Briefkasten in beide Richtungen, Make.com als Brücke. Make.com ist bei DMA schon im Einsatz, Notion ist verbunden. So liegt kein Bot-Schlüssel in der Claude-Umgebung.

1. Notion-Datenbank "Agenten-Postfach" (privat, nur Damian und die Verbindung von Make): Zeit, Richtung (ein, aus), Person, Standort, Chat-ID, Text, Status (neu, gelesen, zu senden, gesendet).
2. Make.com-Ablauf "Eingang": neue Nachricht im Bot, Absender gegen die erlaubten Chat-IDs prüfen, Zeile mit Richtung "ein" und Status "neu" anlegen.
3. Make.com-Ablauf "Ausgang": Zeilen mit Richtung "aus" und Status "zu senden" abholen, über den Bot senden, Status auf "gesendet" setzen.
4. Der Agent liest und schreibt nur diese Notion-Datenbank.
5. Reaktionszeit: Der Manager sieht neue Nachrichten in seinen Läufen. Für schnellere Reaktion kann der Ablauf "Eingang" zusätzlich eine geplante Aufgabe des Managers über deren API-Auslöser starten (jeder Aufruf startet eine eigene Sitzung, deshalb erst einrichten, wenn der Grundablauf stabil läuft).
6. Die bestehenden Make.com-Abläufe für die Probestunden-Follow-ups bleiben unberührt, die neuen Abläufe sind getrennt.

Einmalige Schritte für Damian bei Telegram: Bot bei @BotFather anlegen, Schlüssel in Make.com eintragen (nie in den Chat), jede Leitung schreibt dem Bot einmal "Start", Damian bestätigt, wer hinter welcher Chat-ID steckt.

## Leitungen (nur Vorname, Rolle, Standort; Telefonnummern stehen in der Kontaktliste in Notion, nie hier)

| Vorname | Rolle | Standort | Chat-ID | Darf Aufträge geben |
| --- | --- | --- | --- | --- |
| | Studioleitung | Augsburg | | |
| | stellv. Leitung | Augsburg | | |
| | Studioleitung | Landsberg | | |
| | stellv. Leitung | Landsberg | | |

Wer in der Liste steht, bestimmt Damian. Sonst niemand.

## Befugnisse der Leitungen (Quelle: Onboarding Studioleitung, dort frisch lesen)

- Entscheiden selbst: alles Operative (Trainer-Ausfall, Beschwerden, Kurs-Slots, Probestunden, Pausierungen).
- Müssen vorher fragen: neue Trainer, Preise und Verträge, Ausgaben über 200 €, Kooperationen.
- Sofort anrufen: Unfall, Rechtliches, Diebstahl, Eskalation auf Social Media.

Was daraus für Aufträge an den Agenten folgt, steht in `.claude/agents/kommunikation.md` (Einordnung).

## Feste Mitteilungen

- Montags Wocheninfo je Standort.
- Sperren und Schließtage, sobald sie gesetzt sind.
- Bis zum 3. jedes Monats: Bitte um die Kennzahlen des Vormonats (Abschlüsse aus Magicline).

## Notizen von Damian

(noch keine)
