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
| Cloud-Umgebung "dma-agenten" (persönlich, Netz begrenzt auf dma.dance, www.dma.dance, probestunde.dma.dance, fonts.googleapis.com, fonts.gstatic.com, user-api.simplybook.it, seit 10.12. rupload.facebook.com für Anzeigenbilder, dazu Paketquellen und MCP-Server) | env_012io7aq7qA5nq72MEXXbQ2p | angelegt 08.12.2026, kein Setup-Skript, keine Geheimnisse |
| Sitzung "DMA Manager" | session_0147tbo4Hdc33yb9r1hXa8kj | angelegt 08.12.2026, erster Lauf gestartet |
| Geplante Aufgabe "DMA Manager" | trig_017jp7k7AYyPUotccpEqGL4A | CRON_TZ=Europe/Berlin 47 7 * * 1-6, feuert in die Sitzung, erster Lauf Mi 09.12.2026 07:47 |
| Geplante Aufgabe "DMA Abendbericht" | trig_01FqDWCwV7boYos3v125RTkm | CRON_TZ=Europe/Berlin 44 19 * * *, täglich, feuert in die Sitzung, angelegt 09.12.2026 auf Damians Wort ("jeden abend bitte Bericht über Verkäufe, Klicks, Impressionen etc."), Ablauf in manager/ablauf.md Schritt 10 |

## Connectoren (Selbsttest der Manager-Sitzung, 08.12.2026 20:30)

| Connector | Stand | Für |
| --- | --- | --- |
| Notion | ok, DMA Wiki lesbar | alle (Faktenquelle), kommunikation (Briefkasten) |
| SimplyBook MCP | ok, Konto "DMA Dance Studios" (Login dmadancecenter) | kursplan |
| Metricool | ok, Marke 8674590 sichtbar (Instagram dmadancestudios, Facebook 262952680387443, TikTok weiterhin falsch "siprego") | social |
| Meta MCP | ok, Konto 301180716 ACTIVE und abfragbar | ads |
| Brevo | Stand 09.12.: angemeldet, Konto "Siprego GbR", für DMA nicht nutzbar | newsletter: erst Konto-Frage klären, keine Bestandsaufnahme möglich |
| Framer | ok, Projekt "DMA Redesign" Sn82WIRBuRKHCU0IlHmd sichtbar | web |
| Gmail | ok (privates Konto von Damian, nur bei Bedarf) | bei Bedarf |
| Google Drive | ok | bei Bedarf, social (Rohmaterial, sobald Ordner genannt) |
| Canva | Tools vorhanden, nicht getestet | bei Bedarf |

## Offen

- [ ] Kanal für die Leitungen entscheiden und einrichten (playbooks/kommunikation.md)
- [ ] Brevo-Zugang für DMA (playbooks/newsletter.md, Abschnitt Zugang)
- [ ] Metricool: falsches TikTok-Konto ("siprego") an der Marke DMA Augsburg trennen
- [ ] Foundation-Preis: SimplyBook und Notion widersprechen sich
- [ ] Tagesbudget und Zielkosten je Probestunde (playbooks/ads.md)
- [ ] Bestandsaufnahme newsletter (wartet auf Brevo-Zugang) und kommunikation (wartet auf Kanal)
- [ ] Meta Ads: seit 01.12. läuft keine Werbung (wartet auf Damians Antwort)

## Erledigt

- [x] 08.12.2026 Repo angelegt (Damian), Grundgerüst gepusht
- [x] 08.12.2026 Umgebung, Sitzung "DMA Manager" und geplante Aufgabe angelegt
- [x] 08.12.2026 Fakten aus Notion, SimplyBook, Metricool, Meta, Framer und den öffentlichen Seiten gelesen und in die Playbooks eingetragen
- [x] 08.12.2026 Erster Lauf des Managers: Selbsttest der Connectoren, Bestandsaufnahme kursplan, social, ads, web (Berichte in manager/postfach.md)
- [x] 08.12.2026 Schließzeit 24.12. bis 10.01.: alle Tage an beiden Standorten in SimplyBook gesperrt (Damian: "ja. alle 22 tage sperren.")
- [x] 08.12.2026 Website-Code als privates Repo `dma-website` auf GitHub (Damian), an die Manager-Sitzung gehängt 09.12.
- [x] 09.12.2026 Sperr-Regel für Probestunden: Antwort B, keine Sperre wegen Auslastung (playbooks/kursplan.md)
