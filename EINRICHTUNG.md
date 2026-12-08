# Einrichtung DMA Agenten

Stand der Einrichtung. Der Manager hakt ab und ergänzt. Angelegt 08.12.2026.

## Aufbau

- Repo: github.com/damianrofficial/dma-agenten (privat, Branch main).
- Hauptsitzung "DMA Manager": ein fortlaufender Chat, Damian antwortet immer dort. ID und Umgebung siehe unten.
- Geplante Aufgabe "DMA Manager": Montag bis Samstag 07:47 (Europe/Berlin), feuert in die Hauptsitzung. Prompt: "Lies CLAUDE.md und manager/ablauf.md und führe den heutigen Lauf aus."
- Unteragenten: `.claude/agents/` (kursplan, social, ads, newsletter, kommunikation, web). Sie haben keine tools-Einschränkung und erben die Connectoren der Hauptsitzung.
- Alle Agenten starten auf Stufe 1 (nichts geht nach außen ohne Damians Wort), Tabelle in CLAUDE.md.

## Sitzung, Umgebung, Aufgabe

| Was | ID | Stand |
| --- | --- | --- |
| Cloud-Umgebung | siehe unten | |
| Sitzung "DMA Manager" | siehe unten | |
| Geplante Aufgabe "DMA Manager" | siehe unten | |

## Connectoren (Stand 08.12.2026 in der Einrichtungs-Sitzung)

| Connector | Stand | Für |
| --- | --- | --- |
| Notion | verbunden | alle (Faktenquelle), kommunikation (Briefkasten) |
| SimplyBook MCP | verbunden (am 08.12. neu angemeldet) | kursplan |
| Metricool | verbunden, Marke 8674590 sichtbar | social |
| Meta MCP | verbunden, Konto 301180716 lesbar | ads |
| Brevo | Anmeldung abgelaufen, gehört zu Siprego | newsletter: erst Konto-Frage klären |
| Framer | verbunden, Projekt "DMA Redesign" sichtbar | web |
| Gmail, Google Drive, Canva | verbunden | bei Bedarf |

In der Manager-Sitzung im ersten Lauf erneut prüfen (Schritt 1 in manager/ablauf.md).

## Offen

- [ ] Kanal für die Leitungen entscheiden und einrichten (playbooks/kommunikation.md)
- [ ] Brevo-Zugang für DMA (playbooks/newsletter.md, Abschnitt Zugang)
- [ ] Website-Code als Repo `dma-website` nach GitHub (playbooks/web.md)
- [ ] Metricool: falsches TikTok-Konto ("siprego") an der Marke DMA Augsburg trennen
- [ ] Sperr-Regel für Probestunden (playbooks/kursplan.md)
- [ ] Betriebsurlaub 27.12. bis 05.01.: Augsburg war am 08.12. für den 28.12. noch buchbar
- [ ] Foundation-Preis: SimplyBook und Notion widersprechen sich
- [ ] Tagesbudget und Zielkosten je Probestunde (playbooks/ads.md)
- [ ] Bestandsaufnahme je Agent (erster Lauf des Managers)

## Erledigt

- [x] 08.12.2026 Repo angelegt (Damian), Grundgerüst gepusht
- [x] 08.12.2026 Fakten aus Notion, SimplyBook, Metricool, Meta, Framer und den öffentlichen Seiten gelesen und in die Playbooks eingetragen
