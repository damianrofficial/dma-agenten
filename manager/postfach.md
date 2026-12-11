# DMA Manager Postfach

Nur der Manager schreibt hier. Unteragenten geben ihre Einträge an den Manager zurück, er hängt sie unter "## Eingänge" an. Damian trägt hier nichts selbst ein. Angelegt 08.12.2026.

## Offene Fragen an Damian

Format: `- [offen|gestellt am TT.MM. HH:MM|beantwortet TT.MM.|abgelaufen] Agent | Frage | Frist | Antworten: A ... B ... | Quelle`

Startliste aus der Einrichtung am 08.12.2026 (Reihenfolge = Reihenfolge des Stellens, immer nur eine gleichzeitig):

- [offen, zurückgestellt 08.12. auf Damians Wort, erst wieder stellen, wenn er es anspricht] kommunikation | Welcher Kanal für die Leitungen? | ohne Frist | Antworten: A Telegram-Bot (Empfehlung: kostenlos, beide Richtungen, keine Prüfung durch Meta) B WhatsApp über die offizielle Cloud API (eigene Nummer, Prüfung durch Meta, wenige Cent je Nachricht außerhalb des 24-Stunden-Fensters) | Quelle: Einrichtung | Nachtrag 08.12.: Damian fragte nach "über Claude direkt", Antwort des Managers: nur mit eigenen Zugängen und ohne Meldung aufs Handy, dritte Möglichkeit C Notion-Briefkasten | Nachtrag 09.12.: Damians Idee "Leitungen kommunizieren mit ihrem Claude/ChatGPT über ein GitHub-Repo". Antwort des Managers: geht als vierte Möglichkeit D (eigenes privates Repo, Aufträge als Issues, am besten direkt über die GitHub-App statt über eine KI). Noch keine Entscheidung.
- [beantwortet 09.12.] ads | Freigabe: Gutschein-Anzeige (Entwurf, Kampagne 52545430177106) veröffentlichen? Was: 15 € je Tag, 10.12. bis 22.12., höchstens rund 195 €, Foto der Geschenkbox von der Gutschein-Seite, Ziel Seitenaufrufe. Warum: Karten und Boxen nur bis 23.12. abholbar. Risiko: Käufe im Pixel unzuverlässig messbar. Prüfen am 14.12. | Frist 10.12. 12:00 | Antworten: A ja, so veröffentlichen B erst ändern (Budget, Laufzeit, Text oder Motiv nennen) | Quelle: Eingang ads 09.12., Bilder in freigaben/2026-12-09-gutschein-ad/ | Antwort: "Gerne mehr Budget. Und veröffentlichen". Umgesetzt 09.12. 16:06 mit 30 € je Tag (Zahl vom Manager festgelegt, Damian nannte keine).
- [beantwortet 09.12.] kursplan | Nach welcher Regel wird ein Tag oder eine Class für Probestunden gesperrt? | Frist 13.12. 18:00 | Antworten: A feste Obergrenze Probeschüler je Class (Zahl nennen) B nur Feiertage, Betriebsurlaub und Classes, die die Leitung als voll meldet | Quelle: Einrichtung | war am 09.12. gestellt, zurück in die Reihe, weil die Freigabe der Gutschein-Anzeige die frühere Frist hat | Antwort: "B"
- [beantwortet 08.12.] kursplan, newsletter, social | Schließzeit 24.12.2026 bis 10.01.2027 (Damian 08.12.): 22 noch buchbare Tage in SimplyBook sperren (Augsburg 13: 27.12. bis 31.12., 02.01. bis 05.01., 07.01. bis 10.01. Landsberg 9: 24.12., 02.01. bis 05.01., 07.01. bis 10.01., je 0 Buchungen), Info-Mail und Story vorbereiten? | Frist 14.12. 12:00 | Antworten: A ja, sperren und beides zur Freigabe vorlegen B nur sperren | Quelle: Eingang kursplan 08.12. (Nachprüfung) | Antwort: "ja. alle 22 tage sperren." Umgesetzt 08.12., 22 von 22 bestätigt. Info-Mail und Story nicht beauftragt.
- [beantwortet 09.12.] kursplan | Foundation-Preis: SimplyBook verlangt 49 € und schreibt "79 EUR, bis 31.10.2026 für 49 EUR", Notion sagt 69 € ab 01.12.2026. Was gilt? | Frist 14.12. 12:00 | Antworten: A 69 € (dann SimplyBook-Preis und Text anpassen lassen) B 49 € bleibt (dann Notion anpassen) | Quelle: playbooks/kursplan.md | Antwort: "A" (69 € gilt). In SimplyBook noch nicht umgesetzt, siehe Folgefrage.
- [beantwortet 09.12.] kursplan | Wer stellt Urban Foundation (139) und Femme Foundation (153) in SimplyBook von 49 auf 69 EUR und den Satz auf "Einmalig 69 EUR."? Der Kursplan-Agent darf update_service laut seiner festen Regel nie nutzen, und das Tool kann die 4 Termine je Buchung, die Obergrenze 30 und den Steuersatz nicht mitgeben (Risiko, dass sie verloren gehen). | Frist 14.12. 12:00 | Antworten: A Damian oder eine Leitung ändert es von Hand in der Verwaltung (Empfehlung) B Agent darf update_service einmalig für 139 und 153 nutzen, erst 139, zurücklesen, dann 153 | Quelle: Eingang kursplan 09.12. | Antwort: "B". 139 umgesetzt (69 EUR, Text), dabei ging der Steuersatz verloren, 153 deshalb nicht angefasst, siehe Folgefrage.
- [beantwortet 09.12.] kursplan | Nach der Änderung über das Werkzeug steht bei Urban Foundation (139) kein Steuersatz mehr (vorher "0% (Bildungseinrichtung)"), das Werkzeug kann ihn nicht setzen. Femme Foundation (153) steht noch auf 49 EUR. Wie weiter? | Frist 11.12. 12:00 | Antworten: A Damian setzt in der Verwaltung bei 139 den Steuersatz zurück und stellt 153 von Hand auf 69 EUR und "Einmalig 69 EUR." (Empfehlung) B Manager stellt 153 auch über das Werkzeug um, Damian setzt danach bei beiden den Steuersatz von Hand | Quelle: Manager 09.12. | Antwort: "B". 153 umgestellt, Steuersatz bei beiden von Hand offen (Aufgabe für Damian).
- [offen] newsletter | Hat DMA ein eigenes Brevo-Konto? Der Brevo-Connector hängt am Siprego-Konto. | Frist: vor dem ersten Newsletter-Lauf | Antworten: A ja, eigenes DMA-Konto (dann API-Schlüssel als Netzwerk-Geheimnis hinterlegen) B nein, noch anlegen | Quelle: Einrichtung
- [offen] social | Wer postet künftig? Heute kommt werktags gegen 17:05 ein Reel und 7 Stories pro Tag, nicht über Metricool. | ohne Frist | Antworten: A Ralph und Theke bleiben, Agent füllt Lücken (Wochenende) und baut Info-Grafiken (Empfehlung) B Agent plant alle Feed-Beiträge in Metricool, Ralph liefert geschnittenes Material | Quelle: Eingang social 08.12., Videoguidelines
- [offen] social | Wo liegt das Rohmaterial (gemeinsamer Ordner laut Videoguidelines)? | ohne Frist | Antworten: A Google Drive (Ordner nennen) B anderer Ort | Quelle: Videoguidelines
- [offen] kommunikation | Welche Leitungen dürfen dem Agenten Aufträge geben (Vorname, Rolle, Standort)? | nach der Kanal-Entscheidung | Antworten: A Studioleitung und Stellvertretung beider Standorte B andere Liste | Quelle: Einrichtung
- [gestellt am 10.12. 20:29] Manager | Gibt es im Januar 2027 ein Angebot (im Vorjahr "New Years Deal")? | Frist 15.12. 12:00 | Antworten: A ja (Angebot nennen) B nein | Quelle: manager/strategie.md
- [offen] ads | Welche Obergrenze gilt für das Tagesbudget, und was darf eine Probestunde aus Werbung kosten? Im November waren es 220 € je Tag für die Lead-Kampagnen. | vor der ersten Maßnahme | Antworten: A 220 € je Tag, Zielkosten schlägt der Agent nach der ersten Montagsauswertung vor B andere Zahlen nennen | Quelle: Eingang ads 08.12. | Nachtrag 09.12.: Gutschein-Kampagne läuft mit 30 € je Tag bis 22.12., das ist kein allgemeines Tagesbudget
- [offen] newsletter | In welchem Rhythmus soll ein Newsletter kommen? | ohne Frist | Antworten: A einmal im Monat plus Info-Mails bei Anlass (Empfehlung) B nur Info-Mails bei Anlass | Quelle: Einrichtung
- [beantwortet 08.12.] kursplan | Landsberg ist an Heiligabend (Do 24.12.) buchbar, Augsburg gesperrt, 0 Buchungen. Auch sperren? | Frist 14.12. 12:00 | Antworten: A sperren (Empfehlung) B offen lassen | Quelle: Eingang kursplan 08.12. | erledigt durch "24.12 bis 10.01 geschlossen", 24.12. steht in der Sperrliste
- [beantwortet 10.12.] ads | Freigabe: drei Static Ads der Gutschein-Kampagne veröffentlichen (52545754868506 Teenager, 52545754881706 Bestie, 52545754885906 Tanzen schenken)? Bilder in freigaben/2026-12-10-gutschein-static/. Budget bleibt 50 € je Tag, verteilt sich dann auf 4 Anzeigen. | Frist 11.12. 12:00 | Antworten: A alle drei veröffentlichen B nur einzelne (nennen) oder erst ändern | Quelle: Eingang ads 10.12. | Antwort: "A". Veröffentlicht 20:27.
- [beantwortet 10.12.] ads | Seit 01.12. läuft keine Probestunden-Werbung, alle alten Texte nennen den Deal bis 30.11. (ab 10.12. läuft nur die Gutschein-Kampagne). Wie weiter? | Frist 15.12. 12:00 | Antworten: A Pause bleibt, bis du ein neues Angebot nennst B Agent bereitet eine Probestunden-Kampagne ohne Deal als Entwurf vor | Quelle: Eingang ads 08.12. | war am 09.12. gestellt, zurück in die Reihe, weil die Freigabe der Static Ads die frühere Frist hat | Antwort: "Keine ads bis 01.01."
- [offen] kursplan | Teens Dance Regular Landsberg (Service 174) ist Do 17:00 buchbar, der Online-Plan sagt seit 05.11. Teens Crew nur auf Einladung. | ohne Frist | Antworten: A Service unsichtbar schalten lassen (Empfehlung) B bleibt buchbar, Online-Plan korrigieren | Quelle: Eingänge kursplan und web 08.12.
- [offen] kursplan | Foundation in Landsberg (Services 186 und 187, Start 12.01. und 15.01.2027) steht in SimplyBook, Notion sagt "keine Foundation". Gewollt? | Frist 20.12. 12:00 | Antworten: A gewollt, Notion, Online-Plan und Einstellungen (4 Termine, Obergrenze) nachziehen B nicht gewollt, unsichtbar schalten | Quelle: Eingang kursplan 08.12.
- [offen] web | dma.dance lädt Google Tag Manager und Meta Pixel ohne Einwilligung, ein Einwilligungsfenster war im Test nicht zu sehen (probestunde.dma.dance ist sauber). Soll der Web-Agent einen Vorschlag ausarbeiten? | ohne Frist | Antworten: A ja, Vorschlag mit Bild vorlegen B nein, bleibt so | Quelle: Eingang web 08.12.
- [offen] social | Kinder im Bild (Reel Kids Crew vom 11.11.): Liegt das Einverständnis der Eltern vor? | vor dem ersten Entwurf mit Kindern | Antworten: A ja (Gruppe nennen, wird im Playbook vermerkt) B nein, Agent verwendet kein Material mit Kindern | Quelle: Eingang social 08.12.
- [offen] web | Abschnitt "Kurz erklärt" auf probestunde.dma.dance zeigt noch das Video zum Deal, der am 30.11. endete. | ohne Frist | Antworten: A durch das vorhandene Video "Urban Foundation erklärt" ersetzen B Abschnitt ausblenden, bis ein Probestunden-Video da ist | Quelle: Eingänge web 08.12. und 09.12.
- [offen] web | Freigabe: Zweig `claude/schliesszeit-2026` im Repo dma-website (Commit 16f401f) trägt die 14 fehlenden Tage der Schließzeit als "Betriebsferien" in die Kursdaten ein. Übernehmen und veröffentlichen? Bilder in freigaben/2026-12-09-schliesszeit/. | ohne Frist (SimplyBook sperrt schon) | Antworten: A ja, Damian führt Merge und beide Deploys am Rechner aus B nicht nötig, Zweig bleibt liegen | Quelle: Eingang web 09.12.
- [offen] web | Freigabe: Zweig `web/2026-12-09-gutschein-tracking` im Repo dma-website (Commit 2c298ed) entfernt einen nie laufenden, doppelten Purchase-Aufruf im Gutschein-Plugin. Keine sichtbare Wirkung, eilt nicht. Zusammen mit der Schließzeit in main übernehmen und veröffentlichen? | ohne Frist | Antworten: A ja, beide Zweige in main, dann beide Deploys B liegen lassen | Quelle: Eingang web 09.12.
- [offen] web, ads | Soll "Bezahlen bei Abholung" im Pixel als Kauf zählen? | ohne Frist | Antworten: A ja, wie heute, die verbindliche Bestellung zählt B nein, nur bezahlte Bestellungen (Purchase in PixelYourSite aus, eigener Server-Kauf bei Zahlungseingang, neue Anbindung an Meta) | Quelle: Eingang web 09.12.
- [offen] web | Veröffentlichen geht nur von Hand per SSH von Damians Rechner (zwei Deploys: probestunde und dma.dance). Wie soll es laufen? | ohne Frist | Antworten: A bleibt so, Agent liefert Zweige, Damian führt den Deploy aus (Empfehlung) B Deploy über GitHub Actions mit SSH-Schlüssel als GitHub-Geheimnis | Quelle: Eingang web 09.12.
- [offen] kursplan | Wortlaut nach außen: "deine ersten zwei Stunden sind kostenlos" (Anbietertext Augsburg in SimplyBook) oder "die erste Stunde ist gratis" (Kurssystem)? | ohne Frist | Antworten: A eine Stunde B zwei Stunden | Quelle: Eingang kursplan 08.12.
- [offen] web | Framer "DMA Redesign" (zwei Entwürfe, nicht veröffentlicht): Soll es dma.dance ersetzen? | ohne Frist | Antworten: A ja, Web-Agent arbeitet daran weiter B liegt auf Eis | Quelle: Eingang web 08.12.
- [offen] web | Zahl der Classes: Seite sagt "40+" und "bis zu 42 Kursen pro Woche", Notion Master zählt 49 (Augsburg). | ohne Frist | Antworten: A überall "40+" B genaue Zahl aus Notion | Quelle: Eingang web 08.12.

## Aufgaben für Damian (keine Fragen, nur er kann sie erledigen)

- [erledigt 08.12.] SimplyBook-Connector neu verbinden.
- [offen] Brevo-Connector: Stand 09.12. wieder angemeldet, Firmenname im Konto ist "Siprego GbR". Das ist nicht DMA, der Newsletter-Agent fasst es nicht an. Für DMA weiter die Brevo-Frage oben klären.
- [offen] Metricool, Marke "DMA Augsburg": als TikTok-Konto hängt "siprego" dran. Trennen und das DMA-TikTok verbinden.
- [offen] SimplyBook-Verwaltung: Bei "Urban Foundation - DMA Augsburg" (139) und "Femme Foundation - DMA Augsburg" (153) den Steuersatz wieder auf "0% (Bildungseinrichtung)" setzen. Er ging am 09.12. bei der Preisänderung über das Werkzeug verloren. Bei der Gelegenheit prüfen, ob er bei den Landsberg-Kursen 186 und 187 auch fehlen soll.
- [offen] Meta-Connector in den Einstellungen von claude.ai neu verbinden und dabei die Instagram-Berechtigung (instagram_basic) für dmadancestudios erteilen. Ohne das kann kein bestehender Instagram-Beitrag (Reel DgxKzZCKTEO) als Anzeige genutzt werden. Dazu bestätigen, dass im Reel keine erkennbaren Minderjährigen zu sehen sind (aus der Cloud nicht prüfbar, Instagram-CDN gesperrt).
- [offen] GitHub: Repo `dma-agenten` ist öffentlich (Stand 09.12. 07:50 weiterhin), in EINRICHTUNG.md steht "privat". Auf privat stellen (Settings, Change visibility).
- [offen] Metricool, Marke "DMA Augsburg": Meta-Werbekonto 301180716 verbinden (optional, für Auswertungen in Metricool).
- [erledigt 08.12.] Website-Projekt nach GitHub: Repo `dma-website` (privat) hat seit 08.12. 21:07 Inhalt (Ordner dma-buchung und dma-theme), hängt an der Manager-Sitzung.

## Entscheidungen von Damian

- 08.12.2026 | "ich kommuniziere ausschließlich mit ihm" | Der Manager ist die einzige Stimme gegenüber Damian.
- 08.12.2026 | Auftrag Einrichtung | Agenten: Manager, kursplan, social, ads, newsletter, kommunikation, web. Leitungen sollen über einen eigenen Kanal außerhalb von Claude informiert werden und selbst Arbeiten in Auftrag geben können, möglichst kostenlos.
- 08.12.2026 | "Ich überlege es mir noch. Erstmal überspringen" | Kanal-Frage für die Leitungen zurückgestellt. Bis dahin kein Kanal, nichts geht an die Leitungen.
- 08.12.2026 | "wir haben von 24.12 bis 10.01 geschlossen" | Schließzeit beider Standorte 24.12.2026 bis 10.01.2027. Notion (Onboarding Studioleitung) nennt 27.12. bis 05.01., das ist damit überholt. Noch keine Freigabe zum Sperren.
- 08.12.2026 | "ja. alle 22 tage sperren. in zukunft nicht doppelt nachfragen." | 22 Sperren freigegeben und gesetzt. Regel (Auslegung des Managers): Nennt Damian eine Tatsache, aus der die Maßnahme eindeutig folgt (z. B. "wir haben von X bis Y geschlossen"), wird sie ohne zweite Bestätigungsfrage umgesetzt und danach gemeldet. Keine Änderung der Autonomie-Stufen.
- 09.12.2026 | "Bei den Probestunden nur die erste Foundation Stunde mitrechnen. Die folgetermine nicht" | Zählregel für kursplan und logs/kennzahlen.md: erster Foundation-Termin zählt als Probestunde, Folgetermine nicht. Gilt ab der nächsten Zählung. Die Zahl vom 08.12. (Augsburg 33, alle 11 Foundation-Termine abgezogen) ist nach dieser Regel eine Untergrenze.
- 09.12.2026 | "Erstelle eine ad für unsere Gutscheine: https://dma.dance/gutscheine/" | Auftrag an ads, als Entwurf angelegt, nichts live. Freigabe offen.
- 09.12.2026 | "Gerne mehr Budget. Und veröffentlichen" | Gutschein-Anzeige freigegeben. Budget vom Manager auf 30 € je Tag festgelegt (vorher Vorschlag 15 €), 10.12. 06:00 bis 22.12. 23:59, höchstens rund 390 €. Prüfen am 14.12., nächste Budgetänderung frühestens 16.12.
- 09.12.2026 | "Außerdem Tracking einbauen falls noch nicht gemacht" | Auftrag an web: Messung der Gutschein-Käufe prüfen und Fehlendes auf einem Zweig bauen. Veröffentlichen erst mit Damians Deploy.
- 09.12.2026 | "jeden abend bitte Bericht über Verkäufe, Klicks, Impressionen etc." | Geplante Aufgabe "DMA Abendbericht" täglich 19:44 angelegt (trig_01FqDWCwV7boYos3v125RTkm), Ablauf in manager/ablauf.md Schritt 10. Verkäufe vorerst nur als Käufe laut Pixel, Zugang zu WooCommerce fehlt.
- 09.12.2026 | "B" (Sperr-Regel) | Keine Sperre wegen Auslastung. Gesperrt wird nur bei Feiertagen, Schließzeiten und Classes, die eine Leitung als voll meldet. Der Kursplan-Agent zählt und meldet volle Classes nur.
- 09.12.2026 | "A" (Foundation-Preis) | Foundation Kurs Augsburg kostet 69 €. Preis und Text in SimplyBook (139, 153) sollen angepasst werden, Umsetzung offen (Folgefrage).
- 09.12.2026 | "B" (Umsetzung Foundation-Preis) | Einmalige Ausnahme von der Regel "nie update_service": nur Services 139 und 153, nur Preis 69 EUR und der Satz "Einmalig 69 EUR.", erst einen Kurs, zurücklesen, dann den zweiten. Vom Manager selbst ausgeführt. Nach 139 abgebrochen, weil der Steuersatz verloren ging. Die Ausnahme gilt für nichts anderes.
- 09.12.2026 | "B" (Femme Foundation) | 153 ebenfalls über das Werkzeug auf 69 EUR gestellt, Damian setzt den Steuersatz bei 139 und 153 von Hand.
- 09.12.2026 | "Starte die Kampagne schon heute" | Start der Gutschein-Kampagne von 10.12. 06:00 auf 09.12. 19:55 vorgezogen. Budget 30 € je Tag und Ende 22.12. unverändert.
- 10.12.2026 | "Nimm dieses Video in die Gutschein Sales Kampagne. Außerdem baue neue Static ads mit tanzbildern im Hintergrund (gerne von der Website nehmen) mit unterschiedlichen hooks" (Teenager, Bestie, Tanzen schenken) | Reel DgxKzZCKTEO als zusätzliche Anzeige in die Gutschein-Kampagne, darf live (nur wenn keine erkennbaren Minderjährigen). Static Ads je Hook als Entwurf, Veröffentlichen erst nach Damians Freigabe. Umgebung: rupload.facebook.com freigegeben (Damian hat die Änderung bestätigt).
- 10.12.2026 | "Kampagnenbudget gerne auf 50-100€ Stellen" | Manager hat das untere Ende gewählt: Gutschein-Kampagne 52545430177106 von 30 € auf 50 € je Tag, veröffentlicht 20:11 (nur die Kampagne, keine Entwürfe darunter). Rahmen bis 100 € von Damian freigegeben, nächste Erhöhung innerhalb dieses Rahmens ohne neue Frage, wenn Käufe oder Kasse-Ereignisse kommen.
- 10.12.2026 | "Unteragenten Opus 5.5 high. Manager fable 5.2 high" | Alle sechs Dateien in .claude/agents/ auf model claude-opus-5-5, effort high, ablauf.md angepasst. Manager-Sitzung umstellen kann nur Damian (/model), Stand beim Eintrag: Sitzung läuft auf claude-opus-5-5.
- 10.12.2026 | "Ads mit fable 5.2 high." | .claude/agents/ads.md auf model claude-fable-5-2, effort high. Übrige fünf Unteragenten bleiben claude-opus-5-5, effort high.
- 10.12.2026 | "A" (Static Ads) | Drei Static Ads der Gutschein-Kampagne veröffentlicht.
- 10.12.2026 | "Keine ads bis 01.01." (Antwort auf die Frage zur Probestunden-Werbung) | Keine Probestunden-Werbung bis 01.01.2027, kein Entwurf. Auslegung des Managers: Die Gutschein-Kampagne, die Damian am selben Abend erhöht und erweitert hat, läuft wie geplant bis 22.12. weiter. Manager-Sitzung seit 10.12. abends auf claude-fable-5-2.

## Aufträge der Leitungen

Format: `- TT.MM. HH:MM | Standort | Rolle | Stichwort | Einordnung | Status`

(noch keine)

## Eingänge

### 2026-12-08 20:45 | social | BESTANDSAUFNAHME | Status: OK
Frage an Damian: (1) Wer postet was? A Ralph und Theke bleiben, Agent füllt Lücken (Wochenende) und baut Info-Grafiken (Empfehlung) B Agent plant alle Feed-Beiträge. (2) Wo liegt der Ordner mit Rohmaterial? (3) Kinder im Bild: liegt das Einverständnis der Eltern vor (Reel Kids Crew 11.11.)? (4) TikTok: DMA-Konto verbinden oder gesperrt lassen?
Freigabe nötig: keine
Erledigt: Marke 8674590 geprüft, Instagram 08.11. bis 07.12. ausgewertet, Playbook und Log ergänzt. Nichts angelegt.
Zahlen: 23 Feed-Beiträge in 30 Tagen (21 Reels, 2 Karussells), 9 leere Tage, davon 8 am Wochenende. 213 Stories (7,1 pro Tag). Follower 8.558 auf 9.435 (plus 877). Reichweite der 21 Reels 342.278, davon 231.199 aus zwei Reggaeton-Reels, Median 3.023. Mischung 87 % Tanzvideos, 9 % Sonstiges, 4 % Werbung (Ziel 70/20/10). Facebook 6.575 Follower. Geplante Beiträge in Metricool bis 31.12.: keine.
Bericht: 17 von 21 Reels gingen um 17:03 bis 17:13 online, Empfehlung für eigene Entwürfe 18 bis 20 Uhr. Auffällig: Reichweite je Tag fiel ab 30.11. (Instagram von rund 13.000 auf rund 4.000, Facebook von 12.000 bis 19.000 auf unter 600), zeitgleich mit pausierten Kampagnen, Ursache nicht bestätigt (an ads). K-Pop-Reel 01.12. trägt Reggaeton-Hashtags. Captions sagen "Female Foundation", strategie.md "Femme Foundation" (vor dem ersten Foundation-Post klären). Kein Werbekonto an der Marke.
Bearbeitet vom Manager: ja (08.12.)

### 2026-12-08 20:55 | ads | BESTANDSAUFNAHME | Status: TEILWEISE
WARNUNG: Seit 01.12. läuft im Konto 301180716 keine Werbung mehr (0 € Ausgaben). Alle Anzeigengruppen hatten das Enddatum 30.11.2026. Die Kampagne RETARGETING steht auf "aktiv", liefert aber nicht.
Frage an Damian: (1) Wie weiter mit der Werbung? A Pause bleibt, bis du ein neues Angebot nennst B Agent bereitet eine Probestunden-Kampagne ohne Deal als Entwurf vor. (2) Obergrenze Tagesbudget: A 220 € je Tag wie im November (Augsburg 140, Landsberg 50, Retargeting 30) B andere Zahl. (3) Zielkosten je Probestunde: A Vorschlag nach der ersten Montagsauswertung mit SimplyBook-Zahlen B Zahl jetzt.
Freigabe nötig: keine
Erledigt: Nur Konto 301180716 gelesen (4 Kampagnen, 5 Anzeigengruppen, 24 Anzeigen, 16 Creatives, Pixel, Zielgruppen, Aktivitätsprotokoll ab 01.11.). Playbook und Log ergänzt. Nichts geändert.
Zahlen: Ausgaben 90 Tage 15.729,66 €, davon Lead-Kampagnen 15.292,92 €, 122 Leads laut Meta, 125,35 € je Lead. Augsburg 13.700,08 €, 110 Leads, 124,55 € je Lead. Landsberg 1.592,84 €, 12 Leads, 132,74 € je Lead. ThruPlay 436,74 €, 68.825 ThruPlays. Tagesbudgets im November zusammen 250 €. Kosten je Probestunde: fehlt (braucht SimplyBook-Zahlen).
Bericht: Messung unsicher: Pixel zählt 307 Lead-Ereignisse in 28 Tagen, davon rund 60 bis 70 in der Woche ohne Werbung, Meta schreibt den Anzeigen in 90 Tagen nur 122 zu. Ereignis "Probestunde gebucht" (Schedule) feuert fast nie (2 in 28 Tagen). Nur 6,6 % der Link-Klicks werden als Seitenaufruf gezählt (12.473 Klicks, 828 Aufrufe). Frequenz 90 Tage: Augsburg Cold 6,71, Retargeting 8,15. Retargeting zielt auf ganz Deutschland, Landsberg ohne eigenes Retargeting, Mitgliederliste vom 07.10.2026. Texte: eine Anzeige lief bis 30.11. mit "NUR NOCH BIS ZUM 31.10.26", Foundation mal "Wert 79€", mal "Wert 69€". Risiko: In den pausierten Kampagnen stehen 8 Anzeigen und alle Anzeigengruppen auf "an", Wiedereinschalten würde abgelaufene Deal-Texte ausspielen. Fehlt: Zielseiten je Anzeige, Auslöser des Lead-Ereignisses (Auftrag an web). Wochenausgaben 30.11. bis 06.12. kommen mit der ersten AUSWERTUNG.
Bearbeitet vom Manager: ja (08.12.)

### 2026-12-08 21:00 | kursplan | BESTANDSAUFNAHME | Status: OK
WARNUNG: Betriebsurlaub 27.12. bis 05.01. ist in SimplyBook nur teilweise gesperrt. Augsburg ist an 9 Tagen offen (27.12. bis 31.12., 02.01. bis 05.01.), Landsberg an 4 Tagen (02.01. bis 05.01.). Auf diesen Tagen 0 Buchungen.
Frage an Damian: (1) Betriebsurlaub sperren: A ja, Augsburg 27.12. bis 31.12. und 02.01. bis 05.01., Landsberg 02.01. bis 05.01. (Empfehlung) B offen lassen. (2) Landsberg an Heiligabend (Do 24.12.) offen, Augsburg gesperrt: A auch sperren (Empfehlung) B offen lassen. (3) Foundation-Preis Augsburg: SimplyBook 49 € mit Text "bis 31.10.2026", Notion 69 € seit 01.12., Landsberg 69 €. (4) Foundation in Landsberg (Services 186, 187, Start 12.01. und 15.01.2027): Notion sagt "keine Foundation", gewollt? (5) Teens Dance Regular Landsberg (174) Do 17:00 buchbar, Online-Plan sagt seit 05.11. Teens Crew nur auf Einladung: A unsichtbar schalten (Empfehlung) B bleibt buchbar. (6) Obergrenze Probeschüler je Class: A feste Zahl B vorerst nur melden. (7) Wortlaut: "erste zwei Stunden kostenlos" (Anbietertext Augsburg) oder "erste Stunde gratis" (Kurssystem)?
Sperre nötig (Vorschlag, nichts gesperrt): Augsburg (Anbieter 1) 27.12. bis 31.12.2026 und 02.01. bis 05.01.2027, Landsberg (Anbieter 4) 02.01. bis 05.01.2027, Landsberg 24.12.2026 nur bei Antwort A auf Frage 2. Schon gesperrt an beiden Standorten: 25.12., 26.12., 01.01., 06.01., dazu Augsburg 24.12., Landsberg 27.12. bis 31.12.
Erledigt: Firma, 3 Anbieter, 4 Standorte, 47 Services (neu 186, 187), Wochenplan aller Services, Sondertage 24.12. bis 06.01., Notion und Online-Stundenplan gelesen. Playbook und Log ergänzt. In SimplyBook nichts geändert.
Zahlen: Probestunden Woche 07.12. bis 13.12.: Augsburg 33 (44 Buchungen minus 11 Foundation-Termine), Landsberg 14. Vorschau 14.12. bis 20.12.: Augsburg 7, Landsberg 3. Neu angelegt 01.12. bis 08.12.: Augsburg 11, Landsberg 3. Augsburg 26 von 26 Services ohne Abweichung zum Master, Landsberg 18 von 21 ohne Abweichung zum Online-Plan.
Bericht: Abweichungen: Teens Dance Regular Landsberg (174) offen trotz Schließung, Urban Foundation Augsburg (139) Di 19:00 offen, Online-Plan führt sie seit 20.10. nicht mehr, Foundation Landsberg nicht in Notion und nicht im Online-Plan, Urban Dance Ü30 Landsberg (169) heißt Beginner, Online-Plan ab 12.01.2027 Regular. Foundation Landsberg ohne automatische 4 Termine und ohne Obergrenze (Augsburg 30). K-Pop Performer 08.12. 18:00 stand online als Ausfall, in SimplyBook nicht gesperrt (0 Buchungen). Firmenbeschreibung nennt Breakdance, Kurssystem nicht. Anbieter-ID 9 am Standort Augsburg ohne Eintrag in der Anbieterliste. Zählweise: get_bookings lieferte einmal volle Datensätze mit Personendaten, nichts davon gespeichert, neue Regel im Playbook (nur Summen abfragen). Notion-Seite Stundenplan Landsberg fehlt weiter.
Für die Leitungen (noch nicht gesendet, Kanal fehlt): Ausfälle bitte melden, damit die Class gesperrt wird. Landsberg: Teens Dance Do 17:00 noch buchbar, Foundation ab Januar bisher 0 Anmeldungen.
Bearbeitet vom Manager: ja (08.12.)

### 2026-12-08 21:05 | web | BESTANDSAUFNAHME | Status: TEILWEISE
WARNUNG: dma.dance lädt beim ersten Aufruf Skripte von googletagmanager.com und connect.facebook.net ohne Klick auf eine Einwilligung, ein Einwilligungsfenster war im Test nicht zu sehen. probestunde.dma.dance ist sauber (Pixel erst nach "Alle akzeptieren"). Nichts geändert.
Frage an Damian: (1) Video zum abgelaufenen Deal in "Kurz erklärt": A ausblenden B lassen. (2) Framer "DMA Redesign": A soll dma.dance ersetzen B liegt auf Eis. (3) Betriebsurlaub in die Sperrtage der Seite (hängt an der Sperr-Frage und am Repo). (4) Zahl der Classes: A "40+" B genaue Zahl.
Freigabe nötig: keine
Erledigt: Live-Seiten auf Handy und Desktop geprüft, Assistent bis Schritt 5 von 7 ohne Daten durchgeklickt (nichts gesendet), Stundenplan gegen Notion und SimplyBook verglichen, Framer nur gelesen. Playbook und Log ergänzt. Repo dma-website fehlt weiter, deshalb TEILWEISE.
Zahlen: probestunde.dma.dance Start 5,2 s auf dem Handy (Desktop 2,0 s), 239 KB, 0 Konsolenfehler. Stundenplan 0,6 bis 1,0 s. dma.dance 3,7 s, Handy 6,8 MB. Augsburg 54 von 54 Zeilen des Master gleich mit der Seite. 26 Service-IDs Augsburg und 18 Landsberg decken sich mit SimplyBook, einzige Abweichung Service 174.
Bericht: Seite zeigt Foundation seit 01.12. mit 69 EUR, SimplyBook 49 € (Preisfrage steht schon in der Liste). Sperrtage der Seite enthalten nur 25.12., 26.12., 01.01., 06.01., nicht den Betriebsurlaub. robots.txt und sitemap.xml fehlen. Framer: 2 Varianten, nur Desktop, nicht veröffentlicht, nennt "1.100+ Mitglieder" und "ab 69 €/Monat", live stehen "1.200+" und 79 EUR. Im öffentlichen Skript steht eine Make.com-Adresse (bei dieser Bauweise öffentlich, Wert nicht notiert). checkout.moresports.io aus der Cloud nicht prüfbar. Erste Verbesserungen: Deal-Video, Zahl der Classes, Betriebsurlaub, Ladezeit Handy unter 2,5 s, robots.txt und sitemap.xml.
Bearbeitet vom Manager: ja (08.12.)

### 2026-12-08 21:40 | kursplan | BESTANDSAUFNAHME (Nachprüfung Schließzeit) | Status: OK
WARNUNG: Von den 36 Standort-Tagen der Schließzeit 24.12. bis 10.01. sind 22 in SimplyBook noch buchbar (Augsburg 13, Landsberg 9). Buchungen im Zeitraum: Augsburg 0, Landsberg 0.
Frage an Damian: keine neue, offen ist die Freigabe der Sperrliste.
Sperre nötig (nichts gesperrt): Augsburg (Anbieter 1) 27.12., 28.12., 29.12., 30.12., 31.12.2026, 02.01., 03.01., 04.01., 05.01., 07.01., 08.01., 09.01., 10.01.2027. Landsberg (Anbieter 4) 24.12.2026, 02.01., 03.01., 04.01., 05.01., 07.01., 08.01., 09.01., 10.01.2027. Schon gesperrt: Augsburg 24.12., 25.12., 26.12., 01.01., 06.01. Landsberg 25.12. bis 01.01., 06.01.
Bericht: Vor dem Sperren die Buchungszahl noch einmal lesen. Sondertage einzelner Classes im Zeitraum nicht geprüft. Notion nennt weiter 27.12. bis 05.01.
Bearbeitet vom Manager: ja (08.12.)

### 2026-12-08 22:05 | kursplan | SPERREN | Status: OK
Frage an Damian: keine
Erledigt: 22 freigegebene Sperren gesetzt und einzeln zurückgelesen. Augsburg 13 von 13, Landsberg 9 von 9. Angelegt wie die Feiertags-Sperren (geschlossener Sondertag je Anbieter). Wochenpläne, Services, Preise unverändert, nichts gelöscht.
Zahlen: Buchungen 24.12.2026 bis 10.01.2027: Augsburg 0, Landsberg 0 (vor und nach dem Sperren). Beide Standorte sind an allen 18 Tagen geschlossen, erster buchbarer Tag Mo 11.01.2027.
Bericht: Buchungsassistent nur über die SimplyBook-Schnittstelle geprüft, nicht auf der Seite selbst. Die Seite /stundenplan/ zeigt die Schließzeit nicht an (Sache von web). Notion nennt weiter 27.12. bis 05.01.
Für die Leitungen (nicht gesendet, Kanal fehlt): Probestunden 24.12. bis 10.01. nicht buchbar, keine Buchung betroffen.
Bearbeitet vom Manager: ja (08.12.)

### 2026-12-09 07:50 | Manager | Stichproben | Status: OK
Zahlen: SimplyBook Buchungen (mit Foundation-Terminen, nicht storniert): heute Mi 09.12. Augsburg 25, Landsberg 1. Morgen Do 10.12. Augsburg 5, Landsberg 1. Schließzeit 24.12. bis 10.01.: 0 Buchungen. Metricool: 0 geplante Beiträge 09.12. bis 19.12. Meta: gestern keine Ausgaben im Konto 301180716 (Tagesbudget von Damian fehlt noch).
Bericht: Brevo-Connector ist wieder angemeldet, Konto gehört "Siprego GbR", nichts angefasst. Repo dma-website hat Inhalt, Web-Agent holt die Bestandsaufnahme nach. dma-agenten ist weiter öffentlich.
Bearbeitet vom Manager: ja (09.12.)

### 2026-12-09 08:00 | web | BESTANDSAUFNAHME (Nachtrag Repo) | Status: OK
Frage an Damian: (1) Schließzeit auf der Seite: 14 der 18 Tage fehlen in den Kursdaten (vom Manager ohne Frage als Zweig beauftragt, folgt aus Damians Ansage). (2) Veröffentlichen: A bleibt von Hand bei Damian B GitHub Actions. (3) Deal-Video: A durch "Urban Foundation erklärt" ersetzen B ausblenden.
Freigabe nötig: keine
Erledigt: Repo dma-website gelesen, gebaut und geprüft, nichts geändert. dma-buchung ist probestunde.dma.dance (Vite 5), dma-theme ist dma.dance (WordPress-Theme "dma", live seit 07.12.2026). Eine gemeinsame Datenquelle (dma-buchung/data/dma_pathway_data.json), zwei getrennte Deploys.
Zahlen: 158 Dateien, npm run build ok in 0,4 s, php -l über 39 Dateien 0 Fehler, npm audit 3 Lücken im Bauwerkzeug (1 mittel, 2 hoch), keine automatischen Tests, keine Geheimnisse im Klartext (geprüft ist nur der eine sichtbare Commit).
Bericht: Veröffentlichen nur von Hand per SSH von Damians Rechner (Hetzner), geht sofort live ohne Vorschau. probestunde ohne Zurückrollen, dma.dance mit. Sperrtage stehen nur in der JSON und werden nur vom Assistenten gelesen, der Stundenplan zeigt sie nicht. dma.dance: kein Einwilligungsfenster im Theme, Tracking kommt aus WordPress-Plugins, über das Repo nicht zu beheben. probestunde lädt Google Fonts vor der Einwilligung. Jede echte Buchung über den Assistenten löst WhatsApp aus (SimplyBook-Callback), deshalb nie echt testen. robots.txt und sitemap.xml fehlen. Unter dma-buchung/prototype/uploads/ liegen alte Entwürfe und drei Bilder, für den Build unnötig.
Bearbeitet vom Manager: ja (09.12.)

### 2026-12-09 08:10 | web | AENDERUNG (Schließzeit in den Kursdaten) | Status: OK
Frage an Damian: keine
Freigabe nötig: Zweig `claude/schliesszeit-2026` (Repo dma-website, Commit 16f401f). Veröffentlichen kann nur Damian am Rechner: `git fetch && git checkout main && git merge claude/schliesszeit-2026 && git push`, dann `cd dma-buchung && npm run deploy` und `cd dma-theme && bash scripts/deploy.sh`.
Erledigt: 14 fehlende Tage (24.12., 27.12. bis 31.12.2026, 02.01. bis 05.01., 07.01. bis 10.01.2027) als "Betriebsferien" in dma-buchung/data/dma_pathway_data.json ergänzt (20 auf 34 Einträge), meta.stand auf 2026-12-09. Nur diese Datei, 113 Zeilen dazu, 1 geändert. Kein Pull Request, kein Merge, kein Deploy.
Zahlen: Build ok. Lokal geprüft mit gestellter Uhr: vorher bot der Assistent am 22.12. Termine an 10 Tagen der Schließzeit an, nachher keine, ab 11.01.2027 wieder Termine. Nichts an SimplyBook, Make oder Meta gesendet.
Bericht: Live ändert sich vermutlich nichts Sichtbares, weil der Assistent zusätzlich gegen SimplyBook prüft und dort schon gesperrt ist, die JSON ist die zweite Sicherung. Der leere Zustand nennt den Grund nicht ("kein freier Termin"), ein Hinweis auf Betriebsferien mit Wiedereröffnung wäre eine eigene Änderung. /stundenplan/ und dma.dance zeigen die Schließzeit weiter nicht. Foundation-Kohorte UF-MO-2026-12-14 (Augsburg, geschlossen) hat laut JSON Sitzungen am 28.12. und 04.01., mitten in der Schließzeit (an kursplan). Eine erste Fassung von nachher.png mit dem Vorschaubild des Videos (erkennbare Person, Bild stammt von der öffentlichen Seite) ging mit einem Zwischenstand ins Repo und liegt in der Historie, die gültige Fassung zeigt keine Person.
Bearbeitet vom Manager: ja (09.12.)

### 2026-12-09 16:03 | ads | UMSETZEN (Gutschein-Anzeige als Entwurf) | Status: TEILWEISE
WARNUNG: Der Connector legt in diesem Konto nichts als PAUSED an, nur als Entwurf im Werbeanzeigenmanager. Veröffentlichen schaltet Kampagne, Anzeigengruppe und Anzeige sofort auf ACTIVE. Das eigene Motiv steckt nicht in der Anzeige, weil die Cloud-Umgebung den Upload-Host rupload.facebook.com sperrt. In der Anzeige ist das Foto der Geschenkbox von der Gutschein-Seite.
Frage an Damian: Gutschein-Anzeige so veröffentlichen? A ja, 15 € je Tag bis 22.12. mit dem Foto der Geschenkbox B erst ändern.
Freigabe nötig: Kampagne 52545430177106 veröffentlichen (Anzeigengruppe 52545430206506, Anzeige 52545430286506, Creative 4145171675618193).
Erledigt: Seite und Gutschein-Plugin gelesen, Messung geprüft, Motiv in zwei Formaten gebaut, Entwurf mit 1 Kampagne, 1 Anzeigengruppe, 1 Anzeige angelegt und zurückgelesen (geprüft, keine Fehler), Vorschau Feed und Story abgelegt. An Bestehendem nichts geändert.
Zahlen: Ausgaben 0 €. Vorschlag 15 € je Tag, 10.12. 06:00 bis 22.12. 23:59, höchstens rund 195 €. Pixel: 4 Purchase (alle 07.12.), 23 AddToCart, deshalb Ziel Traffic mit Optimierung auf Seitenaufrufe statt Kauf.
Bericht: Fakten der Seite: Pakete für Neue 49 €, 99 €, 199 €, 399 €, Wertgutschein 20 € bis 500 € auch für Mitglieder, PDF sofort per Mail (bis 31.12. bestellbar), Karte ohne Aufpreis oder Geschenkbox plus 5 €, Abholung bis 23.12., 3 Jahre gültig, beide Standorte. Nicht übernommen: "Du sparst 59 €" und "einlösbar auch schon im Dezember" (Studios 24.12. bis 10.01. zu). Zielgruppe Augsburg und Landsberg je plus 25 km, 18 bis 65, Advantage-Platzierungen, Anpassungen am Creative aus. Messung: Das Purchase-Ereignis des Plugins feuert laut Code nur mit dem Parameter consent, den die Gutschein-Seite nirgends setzt, die 4 Purchase kommen vermutlich aus PixelYourSite, Purchase würde auch bei Zahlung bei Abholung zählen (an web). UTM-Werte landen in der Bestellung, Käufe sind in WooCommerce zählbar. Das Foto der Geschenkbox wirkt gerendert oder KI-erzeugt, KI-Kennzeichnung nicht gesetzt. Im Story-Format füllt Meta das quadratische Foto oben und unten auf. Seite: eine am 23.12. bestellte Karte ist vor Weihnachten nicht mehr abholbar (an web).
Bearbeitet vom Manager: ja (09.12.)

### 2026-12-09 16:15 | ads | UMSETZEN (Gutschein-Anzeige veröffentlicht) | Status: OK
Frage an Damian: keine
Freigabe nötig: keine
Erledigt: Entwurf vor dem Veröffentlichen geprüft (unverändert), Tagesbudget der Kampagne 52545430177106 von 15 € auf 30 € gesetzt, veröffentlicht 16:06, beschränkt auf Kampagne, Anzeigengruppe 52545430206506 und Anzeige 52545430286506. Zurückgelesen: alle drei ACTIVE, Start 10.12.2026 06:00, Ende 22.12.2026 23:59, Lieferung geplant. Prüfstatus bei Meta 16:12: in Prüfung.
Zahlen: Ausgaben 0 €. Budget alt 15 € (nur Entwurf), neu 30 € je Tag, höchstens rund 390 € bis 22.12.
Bericht: Gegenprobe ohne Befund, keine andere Kampagne hat Status oder Änderungszeit gewechselt. Regel plus 20 % nicht verletzt, weil die 15 € nie live waren, nächste Änderung frühestens 16.12. Meta ergänzt live bei den Standort-Arten "häufig dort" und liefert über die Advantage-Platzierungen auch im Audience Network. Fremder Entwurf im Konto: An der Anzeigengruppe "Landsberg Cold" 52537508895906 liegt eine unveröffentlichte Änderung (Alter 18 bis 55 statt 18 bis 65) von Mitte November, weder veröffentlicht noch verworfen. RETARGETING 52531368657106 steht weiter auf ACTIVE mit 30 € je Tag, liefert aber nicht. KI-Kennzeichnung nicht gesetzt.
Erinnerung für den Lauf am 10.12.: Prüfstatus der Anzeige und erste Auslieferung lesen. 14.12.: Seitenaufrufe, Kosten je Aufruf, Bestellungen mit utm_source=meta.
Bearbeitet vom Manager: ja (09.12.)

### 2026-12-09 16:25 | web | AENDERUNG (Gutschein-Tracking) | Status: OK
WARNUNG: Der Live-Test des Agenten hat wahrscheinlich je 1 PageView, AddToCart und InitiateCheckout als Server-Kopie in den DMA Pixel geschrieben (09.12. gegen 16:11, Wert 49 und 54 EUR, ohne Personendaten). Keine Bestellung angelegt, nichts abgesendet. Für die Auswertung am 14.12. beachten.
Frage an Damian: Soll "Bezahlen bei Abholung" im Pixel als Kauf zählen? A ja, wie heute B nein, nur bezahlte Bestellungen.
Freigabe nötig: Zweig `web/2026-12-09-gutschein-tracking` (Commit 2c298ed), eilt nicht.
Erledigt: Kaufweg live bis zur Kassenseite geprüft (ohne Daten), Code gelesen, Pixel-Zahlen gegengeprüft. Ergebnis: Das Nötige wird schon gemessen, von PixelYourSite (WordPress-Plugin), nicht vom Repo. AddToCart, InitiateCheckout und Purchase kommen mit Wert, EUR, event_id und Server-Kopie im Pixel 553068528208679 an. Neues Tracking nicht gebaut. Auf dem Zweig nur den toten Purchase-Aufruf in dma-theme/plugins/dma-gutscheine/inc/checkout.php entfernt (4 Zeilen dazu, 6 weg), weil er bei gesetztem consent doppelt zählen würde.
Zahlen: Pixel: Purchase 4 (alle 07.12.), AddToCart 20 am 07.12. und 3 am 08.12. php -l 0 Fehler.
Bericht: Fehlt: ViewContent für die Gutscheinseite, Unterscheidung bezahlt oder Abholung, Käufer, die nach Mollie nicht auf die Danke-Seite zurückkehren, Kauf-Schritte für Google. Nicht im Repo lösbar: Einstellungen von PixelYourSite, doppelter PageView (fester Pixel-Schnipsel und fester Google-Schnipsel im WordPress-Backend), fehlendes Einwilligungsfenster auf dma.dance (WP Consent API meldet alles als erlaubt, Meta läuft ab dem ersten Aufruf). Derselbe Pixel hängt an probestunde.dma.dance, für die Gutschein-Kampagne deshalb Ereignisse mit Adresse dma.dance/kasse auswerten (an ads). UTM-Werte stehen an der Bestellung, sind im Backend aber unsichtbar, Vorschlag: Herkunft als Bestellnotiz (nicht gebaut). Die zwei Zweige enthalten einander nicht, sauber ist: beide in main, dann einmal veröffentlichen. Prüfplan für Damian steht in playbooks/web.md (Events Manager, "Events testen", Testbestellung mit Abholung, danach stornieren).
Bearbeitet vom Manager: ja (09.12.)

### 2026-12-09 16:38 | kursplan | Sonderauftrag Foundation-Preis Augsburg | Status: TEILWEISE
WARNUNG: Preis und Text sind nicht geändert, in SimplyBook steht weiter 49 EUR. Der Agent hat nur gelesen.
Frage an Damian: Wer ändert den Preis? A von Hand in der Verwaltung (Empfehlung) B Agent darf einmalig update_service nutzen.
Erledigt: Services 139, 153, 186, 187 vollständig gelesen. Soll-Text steht fest: "Einmalig 69 EUR." statt "Einmalig 79 EUR, bis 31.10.2026 für 49 EUR." (so steht es wörtlich bei 186 und 187, der übrige Text ist zeichengleich). Playbook und Log ergänzt.
Zahlen: 139 und 153 je 49 EUR, 60 Minuten, 4 Termine je Buchung (alle 7 Tage), Obergrenze 30, Steuer 0 % Bildungseinrichtung. Nicht stornierte Buchungen gesamt: 139 hat 122, 153 hat 89.
Bericht: Grund für das Nicht-Schreiben: Die feste Regel des Agenten (.claude/agents/kursplan.md) nennt update_service unter "Nie", und eine Nachricht des Managers ändert keine Regel. Dazu ein Befund am Tool: update_service nimmt nur Name, Dauer, Sichtbarkeit, Beschreibung, Preis, Anzahlung und Anbieter. Die 4 Termine je Buchung, die Obergrenze und der Steuersatz lassen sich nicht mitgeben. Ob sie beim Schreiben erhalten bleiben, ist ungeprüft. Auffällig: Bei 186 und 187 (Landsberg) sind genau diese drei Felder leer. Andere Stellen (Mails, SBPay, Bestätigungstexte) nicht geprüft.
Bearbeitet vom Manager: ja (09.12.)

### 2026-12-09 16:49 | Manager | Foundation-Preis in SimplyBook (Ausnahme auf Damians Wort) | Status: TEILWEISE
WARNUNG: Service 139 (Urban Foundation Augsburg) hat nach der Änderung keinen Steuersatz mehr: tax_id vorher 1 ("0% (Bildungseinrichtung)", Standard des Kontos), nachher leer. Das Werkzeug kann den Steuersatz nicht setzen, zurückholen geht nur von Hand in der Verwaltung.
Erledigt: 139 von 49 auf 69 EUR, Satz "Einmalig 79 EUR, bis 31.10.2026 für 49 EUR." ersetzt durch "Einmalig 69 EUR.", übriger Text zeichengleich. Zurückgelesen: Name, Dauer 60, 4 Termine je Buchung (alle 7 Tage), Obergrenze 30, Anbieter [1], aktiv und sichtbar unverändert. 153 nicht angefasst (weiter 49 EUR, alter Satz, Steuersatz vorhanden).
Zahlen: Nicht stornierte Buchungen für 139 vorher 122, nachher 122.
Bericht: Der Befund erklärt vermutlich, warum bei den Landsberg-Kursen 186 und 187 kein Steuersatz steht. Ob ein leerer Steuersatz auf Rechnungen oder in SBPay etwas ändert, ist ungeprüft (der Satz war 0 %). Regel für später: update_service löscht den Steuersatz, für Preisänderungen nicht mehr verwenden.
Bearbeitet vom Manager: ja (09.12.)

### 2026-12-09 17:22 | Manager | Foundation-Preis in SimplyBook, zweiter Kurs | Status: OK
Erledigt: 153 (Femme Foundation Augsburg) von 49 auf 69 EUR, Satz auf "Einmalig 69 EUR.", übriger Text zeichengleich. Zurückgelesen: 4 Termine je Buchung, Obergrenze 30, Dauer 60, Anbieter [1], aktiv und sichtbar unverändert. Steuersatz wie erwartet leer (vorher tax_id 1).
Zahlen: Nicht stornierte Buchungen für 153 vorher 89, nachher 89. Damit stehen 139, 153, 186, 187, Notion und die Website einheitlich auf 69 EUR.
Bericht: Steuersatz bei 139 und 153 muss Damian von Hand zurücksetzen (Aufgabe eingetragen). Die Ausnahme für update_service ist damit verbraucht. Weiter abweichend: alte, pausierte Anzeigentexte ("Wert 79€", "Wert 69€", Frist 31.10.) und die Gutschein-Seite (Paket 49 € für den Foundation Kurs, das ist der Gutscheinpreis).
Bearbeitet vom Manager: ja (09.12.)

### 2026-12-09 19:45 | Manager | Abendbericht | Status: OK
Zahlen: Heute keine Auslieferung, Ausgaben 0 €. Gutschein-Kampagne 52545430177106 aktiv, Lieferung geplant, Start 10.12. 06:00, Ende 22.12. 23:59, 30 € je Tag. Anzeige 52545430286506 steht auf aktiv (um 16:12 noch in Prüfung). RETARGETING 52531368657106 unverändert aktiv ohne Auslieferung (abgelaufen).
Bearbeitet vom Manager: ja (09.12.)

### 2026-12-09 20:00 | ads | UMSETZEN (Start vorgezogen) | Status: OK
Frage an Damian: keine
Erledigt: Startzeit der Anzeigengruppe 52545430206506 von 10.12.2026 06:00 auf 09.12.2026 19:55 geändert und veröffentlicht (nur dieses Feld, nur dieses Objekt). Ende 22.12. 23:59, Tagesbudget 30 €, Zielgruppe, Platzierungen und Anzeige unverändert.
Zahlen: Ausgaben heute bis 19:58 0 €, Impressionen 0. Lieferung bei Kampagne, Anzeigengruppe und Anzeige "pending (preparing)", vorher "geplant". Restbudget heute laut Connector 5,10 € (vorher 30 €).
Bericht: Drei Minuten nach der Startzeit war noch keine Auslieferung sichtbar. Aktivitätsprotokoll seit 16:30: genau ein Eintrag (Zeitplan der Anzeigengruppe). Entwurf an "Landsberg Cold" unverändert. Zweite Änderung an der Kampagne am selben Tag auf Damians Wort, nächste Änderung frühestens 16.12., Prüfdatum 14.12. Im Morgenlauf 10.12. Ausgaben und Impressionen vom 09.12. lesen.
Bearbeitet vom Manager: ja (09.12.)

### 2026-12-10 07:50 | Manager | Stichproben | Status: OK
Zahlen: Gutschein-Kampagne 52545430177106 liefert aus (Status aktiv). 09.12. ab 19:55: 10,61 € Ausgaben, 2.351 Impressionen, Reichweite 2.110, 41 Link-Klicks, CTR 2,17 %, 0,26 € je Klick, 35 Seitenaufrufe, 0 Warenkorb, 0 Kasse, 0 Käufe laut Pixel. 10.12. bis 07:50: 8,84 €, 1.984 Impressionen, 21 Klicks, 20 Seitenaufrufe, 0 Käufe laut Pixel. SimplyBook Buchungen (nicht storniert, mit Foundation-Terminen): heute Do 10.12. Augsburg 6, Landsberg 1, morgen Fr 11.12. Augsburg 0, Landsberg 2. Schließzeit 24.12. bis 10.01.: 0. Metricool: 0 geplante Beiträge 10.12. bis 20.12.
Bericht: dma-agenten weiter öffentlich. Im Repo dma-website liegen die Zweige claude/schliesszeit-2026 und web/2026-12-09-gutschein-tracking weiter unveröffentlicht, main unverändert. Kanal für die Leitungen fehlt, deshalb kein EINGANG.
Bearbeitet vom Manager: ja (10.12.)


### 2026-12-10 17:15 | Manager | Nachfrage Damian "Verkäufe?" | Status: OK
Zahlen: Gutschein-Kampagne 09.12. ab 19:55 bis 10.12. 17:12: 29,33 € Ausgaben, 6.901 Impressionen, 82 Link-Klicks, 73 Seitenaufrufe, 0 Warenkorb, 0 Kasse, 0 Käufe laut Pixel. Pixel 553068528208679 gesamt seit 07.12.: Purchase 4 (alle 07.12.), AddToCart 20 am 07.12. und 3 am 08.12., am 09.12. und 10.12. keines. Ereignisse von dma.dance in der Auswertung nach Adresse nur am 07.12. (25) und 08.12. (3).
Bericht: Seit dem 09.12. kommt von dma.dance kein Warenkorb-Ereignis mehr im Pixel an, obwohl 73 Besucher aus der Anzeige auf der Seite waren und der Web-Agent am 09.12. gegen 16:11 selbst einen Warenkorb ausgelöst hat. Entweder hat niemand auf "Jetzt kaufen" geklickt, oder die Messung hat eine Lücke. Echte Bestellungen sieht nur Damian in WooCommerce. Bei Bestellungen seit 09.12. abends ohne Pixel-Kauf: Auftrag an web (Messung prüfen).
Bearbeitet vom Manager: ja (10.12.)

### 2026-12-10 19:45 | Manager | Abendbericht | Status: OK
Zahlen: Gutschein-Kampagne 52545430177106, 10.12. bis 19:45: 22,63 € Ausgaben (Budget 30 €), 5.606 Impressionen, Reichweite 4.884, 58 Link-Klicks, CTR 1,43 %, 0,39 € je Klick, 52 Seitenaufrufe, der Anzeige zugeschrieben 0 Warenkorb, 0 Kasse, 0 Käufe. Seit Start 09.12. 19:55: 33,25 €, 7.965 Impressionen, 99 Klicks, 87 Seitenaufrufe, 0 Käufe laut Pixel. Pixel gesamt am 10.12.: 3 AddToCart (die ersten seit 08.12.), 0 Purchase.
Bericht: Die Warenkorb-Messung liefert wieder Ereignisse, der Verdacht einer Messlücke von 17:15 ist damit schwächer, aber nicht ausgeräumt (am 09.12. keines). Die 3 Warenkörbe sind der Anzeige nicht zugeschrieben. RETARGETING unverändert aktiv ohne Auslieferung.
Bearbeitet vom Manager: ja (10.12.)

### 2026-12-10 20:12 | Manager | Budget Gutschein-Kampagne | Status: OK
Erledigt: Tagesbudget 52545430177106 von 30 € auf 50 € (Damian: "50-100€"), veröffentlicht mit object_ids nur der Kampagne. Zurückgelesen: 50 €, Ende 22.12. 23:59 unverändert, Status kurz "in Bearbeitung" nach der Änderung, Restbudget heute 26,39 €.
Zahlen: Ausgaben heute bis 20:11: 23,61 €. Höchstbetrag bis 22.12. damit rund 12 Tage mal 50 € plus Rest heute, etwa 630 €.
Bericht: Dritte Änderung an der Kampagne seit 09.12. (Budget 15 auf 30, Start vorgezogen, Budget 30 auf 50), jeweils auf Damians Wort. Lernphase startet neu. Der Ads-Agent legt parallel Reel und Static Ads in derselben Anzeigengruppe an.
Bearbeitet vom Manager: ja (10.12.)

### 2026-12-10 20:12 | ads | UMSETZEN (Reel und Static Ads Gutscheine) | Status: TEILWEISE
WARNUNG: Reel DgxKzZCKTEO nicht in der Kampagne. Der Meta-Connector darf bestehende Instagram-Beiträge nicht bewerben (Berechtigung instagram_basic fehlt, Subcode 5152012), und das Video war aus der Cloud nicht abrufbar (Instagram-CDN gesperrt), Prüfung auf Minderjährige deshalb nicht möglich. Nichts live geändert.
Frage an Damian: Sind die Tanzbilder auf dma.dance KI-erzeugt? Ohne Antwort bleibt die KI-Kennzeichnung (vom Manager zurückgestellt, Kennzeichnung ist die vorsichtige Variante).
Freigabe nötig: drei Static Ads (Entwürfe) 52545754868506 Teenager, 52545754881706 Bestie, 52545754885906 Tanzen schenken, Creatives 1657219819474547, 2249470892275354, 1532149962099209.
Erledigt: Reel im Konto dmadancestudios gefunden (Medien-ID 18135817177685564, 10.12. 13:37, rund 35 s, Caption deckt sich mit der Gutschein-Seite). 6 Motive (Feed und Story je Hook) mit Tanzbildern von dma.dance gebaut, hochgeladen (rupload geht jetzt), 3 Creatives mit KI-Kennzeichnung, 3 Anzeigen als Entwurf in Anzeigengruppe 52545430206506, ohne Fehler geprüft.
Zahlen: Bilder: hiphop-dance (Teenager), k-pop-dance (Bestie), commercial-dance (Tanzen schenken), alle Erwachsene, keine erkennbaren Minderjährigen.
Bericht: Faktenprüfung: Teenager stimmt (kein Mindestalter auf der Gutschein-Seite, Classes ab 12 laut Notion, Pakete nur für Neue). Bestie nur mit Friend Pass, und den gibt es erst ab dem 199 € Gutschein (4 Wochen gratis für eine Begleitung), steht so auf Motiv und Text. Vorschau als Bild nicht möglich (business.facebook.com gesperrt), Links in vorschau-links.txt. ads_get_ig_accounts zeigt für dieses Werbekonto auch fremde Instagram-Konten (Siprego u. a.), nicht angefasst. Lernphase der Anzeigengruppe laut Connector "SUCCESS", Connector-Zahlen hängen nach. Das Teenager-Motiv zeigt ein erwachsen wirkendes Paar, Frau im kurzen Top, für Eltern eventuell nicht das passendste Bild.
Bearbeitet vom Manager: ja (10.12.)

### 2026-12-10 20:30 | Manager | Static Ads veröffentlicht | Status: OK
Erledigt: Anzeigen 52545754868506 (Teenager), 52545754881706 (Bestie), 52545754885906 (Tanzen schenken) mit object_ids genau dieser drei veröffentlicht, 20:27. Zurückgelesen: alle drei Status aktiv, Lieferung "in Bearbeitung" (Prüfung durch Meta läuft). Geschenkbox-Anzeige 52545430286506 unverändert aktiv. Entwurf an Landsberg Cold nicht mitveröffentlicht.
Zahlen: Kampagne 50 € je Tag, jetzt 4 Anzeigen.
Bericht: Prüfstatus und erste Auslieferung im Morgenlauf 11.12. lesen. Auswertung je Anzeige am 14.12.
Bearbeitet vom Manager: ja (10.12.)

### 2026-12-11 07:50 | Manager | Stichproben | Status: OK
Zahlen: Gutschein-Kampagne 10.12. ganzer Tag: 38,18 € Ausgaben, 10.815 Impressionen, 105 Link-Klicks, 98 Seitenaufrufe, 0 Warenkorb, 0 Kasse, 0 Käufe laut Pixel. Je Anzeige: Geschenkbox 36,96 €, 102 Klicks, 97 Seitenaufrufe. Teenager 0,57 €, 670 Impressionen, 1 Klick. Bestie 0,12 €, 98 Impressionen, 2 Klicks. Tanzen schenken 0,53 €, 568 Impressionen, 0 Klicks. 11.12. bis 07:50: 8,34 €, 2.389 Impressionen, 25 Klicks, 21 Seitenaufrufe. Seit Start 09.12.: 57,14 €, 171 Klicks, 154 Seitenaufrufe, 0 Käufe laut Pixel. Pixel gesamt 10.12.: 3 AddToCart, 0 Purchase. SimplyBook Buchungen (nicht storniert, mit Foundation): heute Fr 11.12. Augsburg 0, Landsberg 3, morgen Sa 12.12. Augsburg 1, Landsberg 0. Schließzeit: 0. Metricool: 0 geplante Beiträge bis 21.12.
Bericht: Alle 4 Anzeigen aktiv und in Auslieferung, die drei Static Ads sind durch die Prüfung. Meta gibt fast alles für die Geschenkbox aus. 154 Seitenaufrufe aus der Anzeige ohne ein zugeschriebenes Warenkorb-Ereignis. dma-agenten weiter öffentlich, Website-Zweige unveröffentlicht, Reel wartet auf die Instagram-Berechtigung.
Bearbeitet vom Manager: ja (11.12.)

