# Playbook Newsletter

Angelegt 08.12.2026. Der Newsletter-Agent ergänzt, der Manager trägt Damians Entscheidungen ein.

## Auftrag (Damian, 08.12.2026)

"erstellung und verschicken von newsletter / info mails über brevo".

## Zugang

**Offen, vor dem ersten Lauf zu klären.**

- Der Brevo-Connector dieses Claude-Kontos wurde am 08.11.2026 für Siprego verbunden. Ein Connector hängt an genau einem Brevo-Konto. Am 08.12.2026 stand er auf "Anmeldung abgelaufen".
- Weg A (Empfehlung, wenn DMA ein eigenes Brevo-Konto hat oder bekommt): API-Schlüssel des DMA-Kontos als Netzwerk-Geheimnis der Cloud-Umgebung für den Host api.brevo.com hinterlegen (Kopfzeile `api-key`). Der Agent ruft dann die Brevo-Schnittstelle mit curl und Platzhalter auf: `curl -s https://api.brevo.com/v3/account -H "api-key: proxy-injected"`. Der Siprego-Connector bleibt unberührt, eine Verwechslung ist technisch ausgeschlossen. Der Manager fordert den Schlüssel über das sichere Formular an (request_credential), nie im Chat.
- Weg B: DMA als Unterkonto oder eigene Listen im selben Brevo-Konto wie Siprego. Nicht empfohlen: gemeinsame Absender, gemeinsame Sperrliste, Verwechslungsgefahr.
- Kontoprüfung: Firmenname im Konto muss zu DMA gehören. Erwarteter Wert: fehlt, bei der Bestandsaufnahme eintragen.

## Absender, Listen, Segmente

fehlt, kommt mit der Bestandsaufnahme.

| Liste oder Segment | ID | Größe | Zweck | Wofür erlaubt |
| --- | --- | --- | --- | --- |
| | | | | |

## Testmail

An info@dma.dance (Annahme, wie bei Siprego an die zentrale Adresse; Damian kann eine andere nennen).

## Rhythmus

Offen (Frage an Damian). Empfehlung: ein Newsletter im Monat plus Info-Mails bei Anlass.

## Anstehende Anlässe

- Schließzeit 24.12.2026 bis 10.01.2027 (Damian 08.12.2026, Notion nennt noch 27.12. bis 05.01.): Info-Mail an Mitglieder, Versand spätestens eine Woche vorher. Auftrag kommt vom Manager nach Damians Antwort.

## Design

fehlt, kommt mit der Bestandsaufnahme. Anhaltspunkt: probestunde.dma.dance nutzt die Schrift Poppins und einen dunklen Grund (#08080e).

## Gesendete und geplante Mails

(noch keine durch den Agenten)

## Notizen von Damian

(noch keine)
