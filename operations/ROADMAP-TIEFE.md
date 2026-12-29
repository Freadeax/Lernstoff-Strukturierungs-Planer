# Einzelroadmaps

Zu jedem Punkt aus [ROADMAP.md](ROADMAP.md) steht hier eine eigene Roadmap in gleicher Tiefe. Reihenfolge wie in der
Übersicht. „[geprüft]“ heißt am 29.12.2026 im Code oder per Test nachgesehen, „[vermutet]“ heißt aus Notizen oder
Konfiguration geschlossen. Ein Schritt mit `→ ID.n` ist zu groß und hat einen eigenen Abschnitt.

Gemeinsame Regeln für alle Punkte: kurzer Zweig von `origin/main`, `npm run check` vor dem Merge, danach Zweig löschen
(AGENTS.md); Originalmaterial nur im privaten Material-Repo; neue Quellen ins Register `src/features/quellen/register-basis.ts`.

## QUEL-01 Restliche Quellen klären und Rechtsstand zum 1.1.2027 abgleichen
**Prio P1, Risiko mittel.** Nutzen: Wer lernt, sieht bei jeder Quelle einen belegten Stand und lernt zum Jahresbeginn 2027 keine überholten Regeln.

**Ausgangslage:** Ein Testlauf über `alleStaende()` mit heutigem Datum ergibt 1 Abgleich offen (`es.demenz`, Expertenstandard Demenz: Kriterien-Wortlaut der Fassung 2026 war am 20.11. nicht abrufbar), 3 nie geprüft (`aap.fieberkrampf`, `espghan.gastroenteritis`, `gnp.fieberkrampf`), 0 fällig, 94 aktuell, 19 fest [geprüft]. Zum 1.3.2027 wird zusätzlich `kdigo.aki` fällig [geprüft]. Gesetze stehen auf `AUDIT_GEPRUEFT = 2026-11-20` mit 6 Monaten Intervall; Änderungen, die zum 1.1.2027 in Kraft treten, wären also erst im Mai sichtbar [geprüft]. Ob es solche Änderungen gibt (PflBG, PflAPrV, SGB XI, Pflegefachassistenz), ist nicht nachgesehen [vermutet]. Lehrstände außerhalb ihrer Gültigkeit, aber bewusst weiter genutzt: AWMF Schlaganfall 030-046, DAS 001-012, DDG Alter [geprüft laut Notiz vom 20.11.].

1. **Gegenprobe Rechtsstand.** Für jedes Gesetz im Register (Gruppe `gesetz`) nachsehen, ob zum 1.1.2027 eine Änderung in Kraft tritt, die eine zitierte Stelle betrifft. Abnahme: Liste je Gesetz mit „betroffen: ja/nein“ und Fundstelle (gesetze-im-internet.de oder BGBl.); bei „nein überall“ endet der Schritt ohne Codeänderung, nur `geprueftAm` wird gesetzt.
2. **Betroffene Gesetzesstellen einarbeiten.** Nur wenn Schritt 1 „ja“ ergibt: Inhalte anpassen, `stand` erhöhen, `offen` entfernen. Abnahme: `npm run check` grün, `quellen.test` grün, Seite Quellen und Aktualität zeigt für diese Gesetze „aktuell“ mit neuem Datum.
3. **Expertenstandard Demenz 2026.** → QUEL-01.1 Abnahme: `es.demenz` steht nicht mehr auf „Abgleich“, oder der Grund steht als `offen`-Text mit Datum des letzten Versuchs.
4. **Drei Kinderquellen.** Für AAP, ESPGHAN und GNP je die aktuelle Fassung mit Jahr suchen. Gibt es keine auffindbare Fassung, die Aussage auf eine andere belegte Quelle (z. B. AWMF-Leitlinie oder DGKJ-Stellungnahme) umhängen. Abnahme: keine Quelle mehr „nie geprüft“; jede Änderung im Inhalt ist im PR je Aussage aufgeführt.
5. **Abgelaufene Lehrstände entscheiden.** Für Schlaganfall, DAS und DDG Alter nachsehen, ob eine Nachfolgefassung erschienen ist. Abnahme: je Quelle entweder neue Fassung eingearbeitet oder im Register ein Hinweis „Lehrstand, Nachfolger noch nicht erschienen (Stand Datum)“.
6. **Prüfrhythmus festhalten.** Eine Erinnerung für den nächsten Jahreswechsel und für `kdigo.aki` vor dem 1.3.2027. Abnahme: Termin steht in `docs/` oder im Projektgedächtnis mit Datum; die Seite Quellen und Aktualität zeigt heute 0 offen, 0 nie geprüft.

**Ums Eck:**
- Voraussetzungen: Netzzugang zu den Fundstellen (gesetze-im-internet.de, awmf.org, dnqp.de sind nicht alle in der Freigabeliste der Cloud-Umgebung [vermutet]); fehlt er, Philipp um Freigabe der Hosts oder um Auszüge bitten.
- Folgen: Jede Inhaltsänderung ändert den Fingerabdruck, und eine schon erteilte Freigabe verfällt. Darum steht QUEL-01 vor FREI-01 (dort nachgetragen). Betroffen sind auch Praxisfälle mit Kinder- und Demenzbezug (PRAX-01, PRAX-02).
- Randfälle: Fassung nur gegen Bezahlung oder als Bild-PDF; zwei gültige Fassungen gleichzeitig (Übergangsfrist); Jahreszahl im Stand wie „2024 (erstmals 2015)“ schreiben, weil `jahr()` die erste Zahl nimmt; Quelle zurückgezogen ohne Nachfolger.
- Scheitern: Bleibt eine Fassung unauffindbar, nicht raten: Stand bleibt sichtbar „Abgleich offen“ mit Grund. Fehlerhafte Anpassung lässt sich per Revert des PR zurücknehmen; Lernstände der Nutzer hängen nicht daran.
- Gegenprobe: Schritt 1 ist die Gegenprobe. Ergibt sie keine betroffene Stelle, schrumpft der Punkt auf die Schritte 3 bis 6.
- Betroffene: Philipp entscheidet, ob eine umgehängte Kinderquelle fachlich trägt; Lernende sehen den Stand auf den Trainer-Seiten.
- Danach: Halbjährlicher Abgleich bleibt Daueraufgabe; ein neuer Lehrplanstand der Schule (Landeslehrplan BW) wäre ein eigener Punkt.

**Risiken:** Eine Änderung wird falsch gelesen und ein richtiger Inhalt verschlechtert. Gegenmittel: jede Inhaltsänderung mit wörtlicher Fundstelle im PR, Philipp sieht sie in FREI-01 ohnehin.
**Nicht enthalten:** automatischer Abruf fremder Seiten (bewusst ausgeschlossen, offline und Datenschutz); neue Inhalte.
**Fertig, wenn** die Seite Quellen und Aktualität am Tag des Merges 0 „Abgleich“ und 0 „nie geprüft“ zeigt, oder jeder Rest einen datierten Grund trägt.

## QUEL-01.1 Expertenstandard Demenz 2026
**Prio P1, Risiko mittel.** Nutzen: Die Demenz-Inhalte folgen dem Standard, den Prüfende 2027 erwarten.

**Ausgangslage:** `es.demenz` in `src/features/dnqp/standards/versorgung.ts` beschreibt die Fassung 2018/2019; am 20.11. wurden nur die Schwerpunkte der Fassung 2026 eingearbeitet, der Wortlaut der Kriterien war nicht abrufbar [geprüft im Code und in der Notiz].

1. **Bezugsweg klären.** Nachsehen, ob die Kriterien inzwischen frei veröffentlicht sind (DNQP-Seite, Fachzeitschrift) oder ob Philipp den Auszug aus der Schule hat. Abnahme: ein Satz mit Weg und Datum; bei „nicht verfügbar“ endet QUEL-01.1 mit einem datierten `offen`-Text.
2. **Kriterien übernehmen.** Struktur-, Prozess- und Ergebniskriterien im Datenmodell des DNQP-Moduls nachtragen, ohne Wortlaut über das Zitatrecht hinaus. Abnahme: `dnqp`-Tests grün, Schnellsucher findet die neuen Kriterien.
3. **Nutzende Stellen nachziehen.** Alle Inhalte, die `es.demenz` zitieren (Nutzungsliste aus `alleNutzungen()`), auf Widerspruch prüfen. Abnahme: Liste der Stellen mit „passt/angepasst“.

**Ums Eck:**
- Voraussetzungen: Zugang zum Text (Schritt 1).
- Folgen: Praxisfall Demenz/Aspiration und der Heim-Demenz-Fall ändern ggf. ihren Fingerabdruck; FREI-01 prüft sie danach.
- Randfälle: nur Präambel und Kommentierung frei, Kriterien kostenpflichtig; Übergangszeit mit beiden Fassungen im Unterricht.
- Scheitern: Kein Zugang bis Ende Januar 2027: Stand bleibt sichtbar offen, kein Raten.
- Gegenprobe: Unterrichtet die Schule 2027 noch nach 2018/2019, reicht ein Hinweis statt eines Umbaus. Das fragt Schritt 1 mit ab.
- Betroffene: Philipp (Zugang, Unterrichtsstand).
- Danach: Standard bei der nächsten DNQP-Aktualisierung erneut abgleichen.

**Risiken:** Urheberrecht beim Übernehmen langer Passagen. Gegenmittel: nur Kriterien kurz und mit Quelle, Volltext nie im öffentlichen Repo.
**Nicht enthalten:** andere Expertenstandards.
**Fertig, wenn** `es.demenz` auf „aktuell“ steht oder ein datierter Grund das Gegenteil belegt.

## FREI-01 Die 91 prüfpflichtigen Inhalte fachlich freigeben
**Prio P1, Risiko mittel.** Nutzen: Lernende sehen bei Notfall-, Medikamenten- und Kinderinhalten „fachlich geprüft“ und können sich darauf verlassen; Fachinhalte steigen im Audit von Note 2 auf 1.

**Ausgangslage:** `ERTEILT` in `src/ui/sim/freigabe-erteilt.ts` ist leer [geprüft]. `alleInhalte()` liefert 91 Inhalte, alle in `zuPruefen()`: Praxissimulator 35, Fallsimulator 29, Diagnostik 10, Wissenstrainer 9, Reanimation 3, ABCDE 3, Handlungsvideos 2 [geprüft per Test]. Risikomerkmale: Medikament 65, Notfall 37, Kinder 16, Gerät 7. Nach Risikogewicht: 24 Inhalte mit Gewicht 12 bis 15 (z. B. Kinder-Reanimation, Asthma-Kind, Sepsis-Schock, ACS), 41 mit 8 bis 10, 26 mit 0 bis 6 [geprüft]. Ablauf und Prüfbogen sind fertig (#305, #307); Philipps eigene Prüfung zählt als volle Fachfreigabe [geprüft laut Entscheidung vom 20.11.]. Ein Bogen dauert geschätzt 15 bis 30 Minuten [vermutet].

1. **Reihenfolge und Takt festlegen.** Drei Runden nach Risikogewicht (≥ 12, 8 bis 10, darunter); je Sitzung höchstens 6 Bögen. Abnahme: Philipp hat die Runden und einen Rhythmus (z. B. zwei Sitzungen pro Woche) bestätigt.
2. **Runde 1, die 24 gefährlichsten Inhalte.** → FREI-01.1 Abnahme: 24 Erteilungen mit Urteil in `ERTEILT`, oder je abgelehntem Inhalt ein Änderungsauftrag.
3. **Änderungswünsche aus den Bögen umsetzen.** Jedes „Ändern“ und „Unklar“ wird ein eigener kleiner PR, danach neuer Bogen nur für diesen Inhalt. Abnahme: kein Bogen mit offenem „Ändern“ ohne verlinkten PR.
4. **Runde 2 (41 Inhalte) und Runde 3 (26 Inhalte).** Gleiches Verfahren wie FREI-01.1, mit eigener Liste. Abnahme: `zuPruefen()` liefert 0, geprüft per Test.
5. **Sichtbarkeit prüfen.** Abnahme: auf einem zweiten Gerät nach dem Update zeigen drei zufällig gewählte Inhalte „fachlich geprüft“ mit Datum; ein absichtlich geänderter Inhalt in einem Testzweig zeigt „Inhalt seit dieser Prüfung geändert“.

**Ums Eck:**
- Voraussetzungen: QUEL-01 für die Demenz- und Kinderinhalte (sonst verfällt die Freigabe gleich wieder); Philipps Unterrichtsmaterial als Maßstab; Zeit von Philipp, die eigentliche Engstelle.
- Folgen: Jede spätere Inhaltsänderung (PRAX-01, PRAX-02, AKTE-01, KI-01 bei Fallsimulator-Antworten) setzt den betroffenen Inhalt zurück auf „geändert“. Darum hängen AKTE-01 und PRAX-02 an FREI-01. Für neue Inhalte gilt ab jetzt: Bogen gehört zum Abschluss.
- Randfälle: Bogen halb ausgefüllt und Gerät gewechselt (Bögen liegen nur in `lernstoff.freigabe.boegen` auf dem Gerät, Sicherung nimmt sie mit [vermutet, in FREI-01.1 prüfen]); Code beim Kopieren abgeschnitten; derselbe Code zweimal eingefügt; Inhalt ändert sich zwischen Bogen und Übernahme (Fingerabdruck passt nicht, Übernahme muss das melden); Urteil „nicht freigegeben“.
- Scheitern: Kommt nach zwei Wochen weniger als eine Sitzung zustande, Takt mit Philipp neu planen statt Inhalte ungeprüft als geprüft zu zeigen. Eine fehlerhaft übernommene Erteilung wird durch Entfernen aus `ERTEILT` zurückgenommen.
- Gegenprobe: Wenn eine Lehrkraft oder Praxisanleitung die Prüfung übernehmen kann, ist der Engpass Philipps Zeit weg; das fragt Schritt 1 mit ab. Ein einfacherer Weg (alles pauschal freigeben) widerspricht dem Zweck und scheidet aus.
- Betroffene: Philipp (prüft), Lernende in der Testphase (sehen den Stand).
- Danach: Freigaben altern nicht von selbst, aber jede Quellenänderung kann sie aufheben; QUEL-01 und FREI-01 laufen künftig paarweise.

**Risiken:** Ermüdung führt zu oberflächlichen Bögen. Gegenmittel: höchstens 6 Bögen je Sitzung, gefährlichste zuerst, „Unklar“ ist ausdrücklich erlaubt.
**Nicht enthalten:** inhaltliche Neuentwicklung; Freigabe der Wissenstrainer-Fragen einzeln (sie werden als Fragensatz geprüft).
**Fertig, wenn** die Seite Fachliche Freigabe 0 offene Inhalte zeigt und jeder Inhalt mit „fachlich geprüft“ oder einem verlinkten Änderungsauftrag dasteht.

## FREI-01.1 Runde 1: die 24 gefährlichsten Inhalte
**Prio P1, Risiko mittel.** Nutzen: Die Inhalte, bei denen ein Fehler am meisten schadet, sind zuerst abgesichert.

**Ausgangslage:** Liste aus `zuPruefen()` mit Risikogewicht ≥ 12, angeführt von `rea:kinder` (15), `diagnostik:asthma-kind`, `rea:neugeborene`, `fall:asthma-kind`, `fall:demo-asthma`, `trainer:notfall` (je 14) [geprüft].

1. **Bogen-Speicher prüfen.** Nachsehen, ob `lernstoff.freigabe.boegen` in der Sicherung enthalten ist und ob ein Bogen nach Neuladen erhalten bleibt. Abnahme: beides ja, sonst wird es vor Schritt 2 behoben.
2. **Sitzungspakete schneiden.** Vier Pakete à 6 Inhalte, thematisch gebündelt (Kinder-Notfall, Erwachsenen-Reanimation, Schock und Sepsis, Medikamente). Abnahme: Paketliste mit Links `#/system/freigabe?id=…` an Philipp geschickt.
3. **Je Paket: Philipp prüft, Claude übernimmt.** Freigabe-Codes in `ERTEILT` eintragen (`erteilungsQuelltext`), Test grün, PR gemergt. Abnahme: je Paket ein PR; Fingerabdruck jeder Erteilung passt zum aktuellen Inhalt.

**Ums Eck:**
- Voraussetzungen: QUEL-01.1 und QUEL-01 Schritt 4 für die Kinderinhalte erledigt.
- Folgen: Erst nach Runde 1 lohnt PRAX-01 Bildmängel nicht mehr den Fingerabdruck zu ändern; Bildwechsel ändern den Fingerabdruck nicht, Textänderungen schon [vermutet, in Schritt 1 nachsehen].
- Randfälle: Inhalt in zwei Bereichen (Asthma-Kind in Diagnostik und Fallsimulator) wird zweimal geprüft; das ist gewollt, weil die Inhalte verschieden sind.
- Scheitern: Ein Paket bleibt liegen: nächstes Paket trotzdem beginnen, Reihenfolge bleibt sichtbar.
- Gegenprobe: Sind Inhalte doppelt (z. B. `fall:demo-asthma` und `fall:asthma-kind`), lieber einen entfernen als beide prüfen. Das klärt Schritt 2.
- Betroffene: Philipp.
- Danach: Runde 2 und 3 nach demselben Muster.

**Risiken:** Code enthält einen Namen oder persönliche Notiz. Gegenmittel: Name im Bogen ist freiwillig; vor dem Eintragen den dekodierten Inhalt ansehen.
**Nicht enthalten:** Runden 2 und 3.
**Fertig, wenn** alle 24 Inhalte „fachlich geprüft“ oder mit Änderungsauftrag dastehen.

## ZUS-01 Zusammenfasser und Import Ende-zu-Ende mit echter KI prüfen
**Prio P1, Risiko mittel.** Nutzen: Die Kernfunktion aus Philipps erstem Auftrag (Material einlesen, belegt zusammenfassen) ist nicht nur gebaut, sondern an echtem Material erprobt.

**Ausgangslage:** Der Zusammenfasser (`src/features/zusammenfasser`, fünf Modi, KI-Prüfer, eine Reparaturrunde) läuft nur mit eigenem Anthropic-Schlüssel (`apiKey` in `ki.ts`, `aufgaben.ts`) [geprüft]; das KI-Tor bedient ihn nicht [geprüft laut Plan vom 20.11.]. Laut Notiz wurde er nie gegen die echte API getestet [vermutet, keine gegenteilige Spur gefunden]. Modell ist `claude-opus-5-5` in `src/core/ki/claude.ts` [geprüft]; inzwischen gibt es Opus 5.6 [geprüft laut Umgebung]. Die Cloud-Umgebung erreicht `api.anthropic.com` nicht, der Lauf muss auf Philipps Gerät stattfinden [geprüft an der Freigabeliste].

1. **Modellstand prüfen.** Aktuelle Modellnamen und Preise in der Anthropic-Dokumentation nachsehen und `KI_MODELL` sowie die Kostenliste anpassen, falls nötig. Abnahme: Modell und Preis im Code entsprechen der Doku mit Datum; `npm run check` grün.
2. **Testmaterial festlegen.** Drei echte Dokumente aus dem privaten Material-Repo: ein PDF mit Textebene, ein Word-Dokument mit Fußnoten, ein Scan. Abnahme: Liste mit Pfaden; keine Patientendaten darin.
3. **Durchlauf je Modus.** → ZUS-01.1 Abnahme: Protokoll je Modus mit Ergebnis, Kosten und Belegprüfung.
4. **Befunde beheben.** Jeder Fehler aus dem Protokoll wird ein PR mit Test, der den Fehler ohne KI nachstellt (aufgezeichnete Antwort). Abnahme: kein offener Befund ohne PR oder Begründung.
5. **Gegenprobe KI-Tor.** Prüfen, ob ein kurzer Modus (Lernmodus für eine Seite) über das KI-Tor im Gratis-Kontingent ausreicht. Abnahme: Ja/Nein mit Messwert (Neurons je Aufruf); bei Ja wird das ein eigener Punkt.

**Ums Eck:**
- Voraussetzungen: Philipps Schlüssel und Remote-Control-Sitzung auf seinem Rechner (wie TEST-01; beide in einer Sitzung möglich); Material im privaten Repo.
- Folgen: Ändert sich das Antwortformat, betrifft das `qualitaet/deterministisch.ts` und gespeicherte Zusammenfassungen (`summaries`); alte Einträge müssen lesbar bleiben. IMP-01 baut auf dem Ergebnis auf.
- Randfälle: sehr großes PDF (Seitengrenze in `GRENZEN`), Scan ohne Text, Abbruch mitten im Lauf, Netz weg, Schlüssel ungültig, Kostenwarnung überschritten, eingeschleuste Anweisungen im Dokument.
- Scheitern: Kosten steigen über die Schätzung: Lauf abbrechen (Abbruch-Knopf), Schätzung in `kosten.ts` korrigieren. Kaputte Speicherung: Rückfallstand aus der Sicherung.
- Gegenprobe: Nutzt Philipp den Zusammenfasser im Alltag gar nicht, weil er Inhalte über Thieme-Textblöcke und Skripte bekommt, sinkt der Punkt auf P2. Das fragt Schritt 2 mit ab.
- Betroffene: Philipp (Schlüssel, Kosten, Material).
- Danach: Bei jedem Modellwechsel einen kurzen Rauchtest mit denselben drei Dokumenten.

**Risiken:** Material mit personenbezogenen Daten geht an die API. Gegenmittel: Testmaterial vorher sichten; Personenwarnung ist eingebaut.
**Nicht enthalten:** Zusammenfasser auf das KI-Tor umstellen (nur Gegenprobe); neue Modi.
**Fertig, wenn** alle fünf Modi an echtem Material ein Ergebnis mit gültigen Belegen liefern und kein Befund offen ist.

## ZUS-01.1 Durchlauf je Modus
**Prio P1, Risiko mittel.** Nutzen: Für jeden Modus ist belegt, ob er tut, was er verspricht.

**Ausgangslage:** Modi originalgetreu, Lernmodus, Arbeitsauftrag, Prüfung, Vergleich; Lernzielübersicht seit #35 [geprüft laut Notiz]. `PipelineRun` protokolliert Läufe in der Tabelle `pipelineRuns` [vermutet, im Lauf ansehen].

1. **Originalgetreu und Lernmodus** am PDF. Abnahme: jede Aussage hat eine Belegstelle mit Seite; originalgetreu enthält keine `<ergaenzung>`.
2. **Arbeitsauftrag** am Word-Dokument mit Aufgabenblatt. Abnahme: alle Aufgaben in Reihenfolge bearbeitet, Punktzahl eingehalten.
3. **Prüfung und Lernzielübersicht.** Abnahme: Fragen mit eindeutiger Lösung; Fragen-Prüfer meldet keinen Fehler oder benennt ihn.
4. **Vergleich** zwischen PDF und Scan. Abnahme: Widersprüche und fehlende Themen mit beiden Belegstellen.

**Ums Eck:**
- Voraussetzungen: ZUS-01 Schritte 1 und 2.
- Folgen: Befunde gehen in ZUS-01 Schritt 4.
- Randfälle: Scan mit unleserlichen Stellen muss `⟦?⟧` zeigen und darf nichts erfinden.
- Scheitern: Bricht ein Modus ab, Protokoll sichern und mit dem nächsten Modus weitermachen.
- Gegenprobe: keine, weil die Modi bereits gebaut sind und nur erprobt werden.
- Betroffene: Philipp.
- Danach: Protokolle als Vergleichsmaßstab aufheben (privat).

**Risiken:** Ergebnisse wirken plausibel, sind aber falsch belegt. Gegenmittel: je Modus drei Belege von Hand mit dem Original vergleichen.
**Nicht enthalten:** Verbesserungen an Prompts außer bei Befunden.
**Fertig, wenn** fünf Protokolle vorliegen.

## TEST-01 Safari-Prüflauf und VoiceOver-Abnahme auf Philipps Geräten
**Prio P1, Risiko niedrig.** Nutzen: Die App ist dort geprüft, wo sie wirklich benutzt wird: Safari auf iPhone und iPad.

**Ausgangslage:** In der Cloud gibt es kein WebKit; `npm run check` zeigt den Safari-Teil als übersprungen („Grün, aber nicht vollständig“) [geprüft laut Nach-Audit vom 21.11.]. Die VoiceOver-Abnahme am echten iPhone (Audit A-08) steht seit 11.11. aus [geprüft laut Notiz]. Lange Läufe sind für Philipps Rechner per Remote Control vorgesehen [geprüft laut Notiz `lange-laeufe`]. Mindeststand der App: iOS 16.4 [geprüft laut Notiz `browser-kompatibilitaet`]. Der volle Check vom 29.12. in der Cloud war bis auf zwei Browserprüfungen grün: `check-barrierefreiheit` meldete einmal zu kleine Tippfläche bei „Raumübersicht“ im Kurzfall (beim Wiederholen grün), `check-arbeitsplatz` meldete zweimal zu wenig Kontrast am Knopf „1×“ der Uhr im Fall `p19-paed-rausch-jugendliche` (einmal bei 1180, einmal bei 390 px) [geprüft]. Vermutlich misst axe während eines Farbübergangs [vermutet].

1. **Wackelnde Browserprüfungen festigen.** Ursache für die beiden Befunde finden (Übergang, Zeitpunkt der Messung oder echter Kontrastfehler) und an der Ursache beheben, ohne die Prüfung abzuschwächen. Abnahme: drei volle Läufe hintereinander ohne diese Befunde.
2. **WebKit-Lauf auf dem Rechner.** In einer Remote-Control-Sitzung `npx playwright install webkit`, dann `npm run check`. Abnahme: Übersicht zeigt WebKit ohne „übersprungen“; Ergebnis je Prüfung mit Laufzeit.
3. **Befunde aus WebKit beheben.** Abnahme: je Befund ein PR mit Prüfung, die ihn künftig fängt; erneuter WebKit-Lauf grün.
4. **VoiceOver am iPhone.** Philipp geht eine kurze Liste durch (Heute, Lernplan, eine Übung, Praxissimulator-Fall starten, Sicherung). Abnahme: je Seite „bedienbar ja/nein“ und eine Notiz bei Nein.
5. **Echte Geräte kurz durchklicken.** iPad hoch und quer, iPhone mit großer Schrift, als App vom Home-Bildschirm. Abnahme: Liste mit Gerät, iOS-Version und Befund.

**Ums Eck:**
- Voraussetzungen: Philipps Rechner ist erreichbar und hat Node 22; für Schritt 4 etwa 30 Minuten Zeit von Philipp.
- Folgen: Gefundene Fehler können Seiten betreffen, die in FREI-01 gerade geprüft werden; reine Darstellungsänderungen ändern den Fingerabdruck nicht [vermutet]. NUTZ-01 wartet auf TEST-01, damit Einsteiger keine bekannten Safari-Fehler sehen.
- Randfälle: Rechner ist Windows (WebKit unter Playwright läuft dort, aber anders als echtes Safari); alter iOS-Stand auf einem Gerät; App im Home-Bildschirm mit altem Service Worker.
- Scheitern: Playwright-WebKit lässt sich nicht installieren: Schritt 5 am echten Gerät ersetzt ihn teilweise; das wird so vermerkt.
- Gegenprobe: Hat Philipp seit dem 21.11. keine Safari-Probleme bemerkt, bleibt der Lauf trotzdem nötig, weil die Note „1–“ nur daran hängt; Schritt 5 kann dann kürzer ausfallen.
- Betroffene: Philipp (Rechner, Geräte, Zeit).
- Danach: WebKit-Lauf vor größeren Oberflächen-Änderungen wiederholen.

**Risiken:** Remote-Sitzung ändert Dateien auf Philipps Rechner. Gegenmittel: Lauf in einem frischen Klon, nicht in seiner Arbeitskopie auf F:. Wackelnde Prüfungen gewöhnen daran, Rot zu übergehen. Gegenmittel: Schritt 1 zuerst.
**Nicht enthalten:** Firefox-Lauf (nachrangig); neue Barrierefreiheits-Funktionen.
**Fertig, wenn** drei volle Läufe ohne Wackler und ein WebKit-Lauf grün sind und die VoiceOver-Liste ohne offenes „Nein“ vorliegt.

## GIT-01 Liegen gebliebene Arbeitszweige aufräumen
**Prio P2, Risiko niedrig.** Nutzen: Auf GitHub ist wieder auf einen Blick klar, dass `main` der einzige Stand ist, wie es die Projektregel verlangt.

**Ausgangslage:** Auf GitHub liegen neben `main` 47 Zweige, einer davon für diese Roadmap (`claude/project-thread-*`, `claude/p17a-katalog`, `claude/p17b-katalog`, `claude/p18-katalog`), angelegt zwischen 13. und 21.11.2026 [geprüft]. Einer davon (`project-thread-kel5q4`) ist vollständig in `main` enthalten; die übrigen 46 zeigen 1 bis 363 Commits, die nicht in `main` liegen. Bei 40 davon sind es fast 300 Commits, was auf Squash-Merges und Neustarts hindeutet [vermutet]. Claude darf Zweige nicht löschen, Philipp muss es selbst tun [geprüft laut Projektregel].

1. **Je Zweig belegen, dass nichts verloren geht.** Für jeden Zweig den zugehörigen PR über die GitHub-API suchen (merged ja/nein) und bei nicht gemergten die Unterschiede zu `main` ansehen. Abnahme: Tabelle Zweig, PR, gemergt, „sicher zu löschen ja/nein“ mit Grund.
2. **Nicht gemergte Reste retten.** Enthält ein Zweig Arbeit, die nicht in `main` ist und noch gebraucht wird, wird sie als eigener PR übernommen oder als Punkt in diese Roadmap aufgenommen. Abnahme: kein Zweig mit „nein“ ohne Entscheidung.
3. **Philipp löscht.** Liste mit Links zur Branch-Seite auf GitHub. Abnahme: `git ls-remote --heads origin` zeigt nur `main` (und höchstens laufende Zweige).
4. **Wiederholung verhindern.** Prüfen, ob in den GitHub-Einstellungen „Automatically delete head branches“ an ist. Abnahme: Einstellung an, von Philipp bestätigt.

**Ums Eck:**
- Voraussetzungen: Lesezugriff auf PRs über die API (vorhanden).
- Folgen: Laufende Threads, deren Zweig gelöscht wird, verlieren ihren Push-Ort; deshalb nur Zweige löschen, die älter als 14 Tage und ohne offenen PR sind.
- Randfälle: Zweig mit offenem PR; Zweig, auf den ein Remote-Control-Lauf zeigt; Zweig mit gleichem Namen wie ein künftiger Thread.
- Scheitern: Versehentlich gelöschter Zweig: GitHub bietet nach dem Löschen eine Wiederherstellung auf der PR-Seite; die Commits bleiben über den PR erreichbar.
- Gegenprobe: Stört die Liste Philipp nicht, könnte der Punkt entfallen; er widerspricht aber seiner ausdrücklichen Regel vom 28.10. und bleibt deshalb.
- Betroffene: Philipp (löscht und stellt um).
- Danach: Mit Schritt 4 fällt die Pflege weg.

**Risiken:** Ein Rest guter Arbeit geht verloren. Gegenmittel: Schritt 1 und 2 vor jedem Löschen.
**Nicht enthalten:** Aufräumen im Material-Repo (eigener Punkt, falls nötig).
**Fertig, wenn** auf GitHub nur `main` als dauerhafter Zweig steht und neue Zweige nach dem Merge von selbst verschwinden.

## MAT-01 Bilder der Runde 3 liefern lassen und die Bestellliste wieder vollständig machen
**Prio P2, Risiko niedrig.** Nutzen: Neun Praxisfälle zeigen ihren eigenen Raum statt eines Ausweichbilds, und die Bestellliste sagt verlässlich, was fehlt.

**Ausgangslage:** `docs/MATERIAL-BEDARF.md` Abschnitt 2.3 bestellt seit 19.11. neun Bilder als P1 (`10b_pflegeheim_nacht_sterbend`, `22z_psychiatrie_zimmer`, `22f_psychiatrie_flur`, `09h_ambulant_kueche_herzschwaeche`, `07s_ambulant_wohnzimmer_sturz`, `34_aufwachraum`, `15a_intensiv_beatmung_alarm`, `27r_station_zweibett_nacht_reanimation`, `na_pflegetasche_offen`) [geprüft]. Keines davon steht im Raumkatalog, im Material-Repo oder in einer Lieferung unter `material-lieferungen/` [geprüft]. Die automatische Bestellliste `docs/BESTELLUNG.md` meldet trotzdem „0 Positionen“, weil `src/features/assetstatus/bestellung.ts` nur Mängel, Zustandsvarianten und Porträts aus vorhandenen Räumen ableitet und Runde 3 nicht kennt [geprüft]. Fälle wie `kh-sterbephase-nacht` nutzen Beispielbilder (`27_station_zweibett_nacht_ohne_monitor`) [geprüft]. Das ChatGPT-Paket mit Prompts liegt unter `material-bedarf/gpt-bilderpaket-runde3/` [geprüft].

1. **Bestellliste reparieren.** `bestellung.ts` liest zusätzlich die Wunsch-Raum-IDs der Praxisfälle (Raum, der fehlt, oder ausdrücklich als Beispielbild markiert) und listet sie als P1. Abnahme: `npm run assets:status` erzeugt eine `BESTELLUNG.md` mit genau den neun Positionen; ein Test schlägt fehl, wenn ein Fall einen nicht vorhandenen Wunschraum nennt und die Liste ihn nicht führt.
2. **Philipp lässt liefern.** Paket aus dem Projektordner, Ablauf wie bei Lieferung 3. Abnahme: Ordner `material-lieferungen/<Datum>_Runde3/` mit `ASSET_KATALOG.json` und neun Dateien.
3. **Einbauen.** Katalogeinträge in `src/ui/sim/raeume/katalog.ts`, Fälle auf die neuen IDs umstellen, Originale ins Material-Repo. Abnahme: Bestellliste wieder 0; Bildprüfung zeigt die neuen Bilder ohne Mangel; Startgröße und Vorab-Cache unter Budget (`check-bundle`).
4. **Bildprüfung durch Philipp.** Abnahme: je Bild „passt“ oder ein eingetragener Mangel in `assetstatus/freigaben.ts`.

**Ums Eck:**
- Voraussetzungen: Philipp erzeugt die Bilder (ChatGPT) oder liefert Fotos; Claude erzeugt keine Fotos.
- Folgen: PRAX-01 schließt mit den neuen Bildern die Bildmängel ab. Neue Räume ändern keine Fall-Texte, Freigaben nach FREI-01 bleiben gültig [vermutet: Fingerabdruck über Text, nicht über Bild-ID; in Schritt 3 prüfen, sonst FREI-01 informieren].
- Randfälle: Lieferung mit falschen Dateinamen, PNG statt WebP, zu groß (über 1,5 MB), erkennbare echte Personen oder Markenlogos, nur ein Teil geliefert.
- Scheitern: Teillieferung: eingebaute Bilder nehmen, Rest bleibt in der jetzt verlässlichen Liste. Falsches Bild: Katalogeintrag zurück auf das Beispielbild.
- Gegenprobe: Reicht für einen Fall ein vorhandener Raum mit Variante (z. B. `_nacht`), entfällt dessen Position; Schritt 1 nennt solche Fälle.
- Betroffene: Philipp (liefert, prüft).
- Danach: Jeder neue Fall mit eigenem Raum landet automatisch in der Bestellliste.

**Risiken:** Bilder vergrößern den Vorab-Cache. Gegenmittel: Räume liegen nicht im Vorab-Cache (`NICHT_VORAB_PAKETE`), nur Titelbilder.
**Nicht enthalten:** Handlungsvideos (PRAX-02); Porträts außerhalb von Runde 3.
**Fertig, wenn** alle neun Fälle ihren eigenen Raum zeigen und die Bestellliste 0 Positionen meldet, weil wirklich nichts fehlt.

## PRAX-01 Praxissimulator: Drittel-Unterschiede (Karte 14) und Bildmängel abschließen
**Prio P2, Risiko mittel.** Nutzen: Wer im 1. oder 2. Drittel übt, bekommt nur die Aufgaben, die er in diesem Ausbildungsabschnitt wirklich übernehmen darf, und sieht keine fehlerhaften Bilder.

**Ausgangslage:** Die Befugnis-Matrix (`befugnisMatrix()` in `src/features/praxis/kern/matrix.ts`) führt 193 Maßnahmen; 151 sind für alle drei Drittel ausdrücklich im Landeslehrplan BW belegt, 25 nur über allgemeine Kompetenzen, 17 haben für mindestens ein Drittel keinen Beleg [geprüft per Test]. Der Lehrplan unterscheidet 1. und 2. Drittel kaum („1./2.“) [geprüft in `lehrplan-belege.ts`]; offen ist laut Notiz Philipps Entscheidung zu den Unterschieden zwischen 1. und 2. Drittel („Karte 14“) [vermutet: Karte nicht mehr auffindbar]. Bekannte Bildmängel: Säugling lächelt (`20n…fall_bronchiolitis`), Kabel über dem Boden (`27…sensor_an`), Kopf sichtbar (`18…nacht sensor_an/ab`) [geprüft laut Notiz, im Code noch nicht nachgesehen].

1. **Entscheidungsvorlage 1. gegen 2. Drittel.** Die 17 nicht belegten und 25 abgeleiteten Maßnahmen als Liste mit heutigem Grundwert je Drittel. Abnahme: Philipp hat je Maßnahme „so lassen“ oder einen neuen Wert gewählt.
2. **Werte einarbeiten.** Grundwerte in der Befugnis-Engine anpassen, Begründung „Entscheidung Philipp, Datum“ in `lehrplan-belege.ts`. Abnahme: Matrix-Test grün; `befugnisMatrix()` zeigt die neuen Werte; die Musterwege aller 35 Fälle bestehen weiter (`gefuehrt.test.ts`, `pilot-a.test.ts`).
3. **Bildmängel prüfen und beheben.** Die drei Mängel in der Bildprüfung nachsehen; Ersatz aus MAT-01 oder Neubestellung. Abnahme: Bildprüfung zeigt für die drei Bilder keinen offenen Mangel.
4. **Kurzer Rundgang.** Je Drittel einen Fall starten und prüfen, dass gesperrte Maßnahmen gesperrt und erklärte Grenzen sichtbar sind. Abnahme: drei Bildschirmfotos mit kurzem Befund.

**Ums Eck:**
- Voraussetzungen: MAT-01 für Ersatzbilder; Philipps Zeit für Schritt 1 (geschätzt 30 Minuten).
- Folgen: Geänderte Befugnisse können Musterwege und Auswertungen (KB I–V) ändern und damit Fingerabdrücke freigegebener Fälle in FREI-01; darum Schritt 2 vor FREI-01 Runde 2 ansetzen oder Runde-1-Fälle neu vorlegen. PRAX-02 baut auf den neuen Werten auf.
- Randfälle: Einrichtungsprofil (`kern/einrichtung.ts`) überschreibt Grundwerte; gespeicherte Sitzungen mit alten Befugnissen beim Fortsetzen; Rolle „Pflegefachperson“ bleibt unberührt.
- Scheitern: Ein Musterweg bricht: die Änderung für diese Maßnahme zurücknehmen und als Einzelfrage an Philipp geben.
- Gegenprobe: Will Philipp 1. und 2. Drittel bewusst gleich behandeln, schrumpft Schritt 1 auf eine Bestätigung und Schritt 2 auf einen Vermerk.
- Betroffene: Philipp; später Praxisanleitungen (LEHR-01), die das Einrichtungsprofil nutzen.
- Danach: Neue Maßnahmen brauchen ab dann einen Beleg oder eine datierte Entscheidung.

**Risiken:** Zu strenge Werte machen Fälle im 1. Drittel unspielbar. Gegenmittel: Schritt 4 je Drittel.
**Nicht enthalten:** neue Fälle (PRAX-02); Änderungen an Spur B.
**Fertig, wenn** jede der 42 abgeleiteten oder unbelegten Maßnahmen einen belegten oder entschiedenen Wert hat und keine bekannten Bildmängel offen sind.

## NUTZ-01 Erste echte Rückmeldung von Einsteigern einholen und auswerten
**Prio P2, Risiko niedrig.** Nutzen: Die Oberfläche wird nach dem beurteilt, was Mitschüler ohne Erklärung finden, nicht nach dem, was die Entwickler kennen.

**Ausgangslage:** Die Seite Testphase (`#/system/test`, `src/features/testphase`) bietet geführte Testaufträge und erzeugt Rückmeldungen als Code mit dem Anfang `LSP-RUECKMELDUNG` [geprüft]. Im Nach-Audit steht die Oberfläche auf „1–“, weil keine echte Einsteiger-Rückmeldung vorliegt [geprüft]. Ob seither Rückmeldungen kamen, ist hier nicht sichtbar, weil sie nur auf den Geräten der Tester liegen [vermutet].

1. **Testauftrag schärfen.** Drei Aufgaben für zehn Minuten (z. B. „Lege eine Prüfung an“, „Übe fünf Fragen zu einem Thema“, „Starte einen Praxisfall“) als Testauftrag auf der Seite. Abnahme: Auftrag ist ohne Vorwissen verständlich, von Philipp gelesen.
2. **Zwei bis drei Mitschüler testen lassen.** Abnahme: mindestens zwei Rückmelde-Codes bei Philipp angekommen.
3. **Auswerten.** Codes dekodieren, Befunde nach „hat nicht gefunden“, „falsch verstanden“, „Fehler“ ordnen. Abnahme: Liste mit Häufigkeit; jeder Befund mit mehr als einer Nennung wird ein Roadmap-Punkt oder ein PR.
4. **Nachtest.** Abnahme: Wer zuerst gescheitert ist, schafft die Aufgabe nach der Änderung.

**Ums Eck:**
- Voraussetzungen: TEST-01 (keine bekannten Safari-Fehler mehr); Mitschüler mit iPhone.
- Folgen: Menüänderungen betreffen `src/ui/shell/nav.ts` und die Prüfung `check-ui`; Weiterleitungen alter Pfade müssen bleiben.
- Randfälle: Tester gibt Namen oder Patientendaten in die Rückmeldung ein; Code wird abgeschnitten; Tester nutzt Android oder einen alten iOS-Stand.
- Scheitern: Niemand testet: Philipp selbst macht den Testauftrag mit einem frischen Gerät ohne Lerndaten; der Befund wird als „nur Eigenprüfung“ gekennzeichnet.
- Gegenprobe: Zeigen alle Tester sofort Erfolg, ist die Note 1 belegt und Schritte 3 und 4 entfallen.
- Betroffene: Philipp, Mitschüler (freiwillig, ohne Daten).
- Danach: Testphase vor größeren Umbauten wiederholen.

**Risiken:** Rückmeldungen mit persönlichen Angaben. Gegenmittel: DatenHinweis auf der Seite, beim Auswerten nur Befunde übernehmen.
**Nicht enthalten:** Umfragen oder Nutzungsstatistik (bewusst keine Telemetrie).
**Fertig, wenn** mindestens zwei echte Rückmeldungen ausgewertet und ihre wiederholten Befunde behoben sind.

## KI-01 Antwort-Katalog offline auf die übrigen KI-Stellen ausweiten
**Prio P2, Risiko mittel.** Nutzen: Lernende bekommen bei Fallsimulator, Übergabe, SIS, Pflegeplanung, Pflegebericht und Examen eine Rückmeldung ohne eigenen Schlüssel und ohne Kosten, wie Philipp es am 20.11. wollte.

**Ausgangslage:** Der Offline-Abgleich (`src/core/abgleich`) und das KI-Tor (`src/core/ki/tor.ts`, live) werden nur vom Gesprächssimulator genutzt [geprüft]. Sechs Bereiche rufen KI nur über den eigenen Schlüssel (`frageClaude` in `src/core/ki/claude.ts`): `bericht`, `examen`, `fall`, `pflegeplanung`, `sis`, `uebergabe` [geprüft]. Das KI-Tor kennt drei Aufgaben (`rolle`, `zuordnen`, `rueckmeldung`) mit Limit 20 je Gerät und 300 je Tag [geprüft]. Ohne Schlüssel gibt es dort heute nur die feste Offline-Bewertung (z. B. Grundkriterien) [vermutet].

1. **Gegenprobe Bedarf.** Je Bereich nachsehen, was die KI dort leistet und ob die vorhandene Offline-Bewertung schon reicht. Abnahme: Tabelle Bereich, KI-Zweck, Offline-Ersatz vorhanden ja/nein, Empfehlung (Katalog, KI-Tor-Aufgabe, so lassen).
2. **Fallsimulator zuerst.** → KI-01.1 Abnahme: Fallsimulator-Probefälle beantworten freie Eingaben offline mit „sicher/unsicher/keiner“ und fallen bei „keiner“ auf das KI-Tor zurück.
3. **Übergabe und Pflegebericht.** Rückmeldung zu freiem Text über die vorhandenen Grundkriterien plus KI-Tor-Aufgabe `rueckmeldung` mit fester Vorlage. Abnahme: Rückmeldung ohne Schlüssel; Test mit aufgezeichneter Antwort; Datenschutz: Personenwarnung greift vor dem Senden.
4. **SIS, Pflegeplanung, Examen.** Wie Schritt 3, je Bereich ein PR. Abnahme: kein Bereich mehr, der ohne Schlüssel nur „KI nicht verfügbar“ zeigt.
5. **Kontingent beobachten.** Abnahme: Seite KI-Status zeigt Verbrauch; nach zwei Wochen Nutzung liegt der Tagesverbrauch unter 50 % des Gratis-Kontingents, sonst Limits anpassen.

**Ums Eck:**
- Voraussetzungen: KI-Tor läuft (ja, seit #309); neue Aufgaben im Worker brauchen ein neues Deploy mit Philipps ausdrücklichem Ja (wie am 20.11.).
- Folgen: Neue Aufgaben im Worker ändern `ki-tor/src/aufgaben.ts` und die CSP nicht; Fallsimulator-Antworten sind freigabepflichtige Inhalte (FREI-01), ein neuer Katalog ändert ihren Fingerabdruck.
- Randfälle: Kontingent erschöpft (Meldung statt Fehler), Netz weg (nur Katalog), Eingabe mit Patientendaten, sehr lange Eingabe (Kürzung auf 800 Zeichen wie beim Gespräch), Missbrauch des Tors von fremden Seiten (Origin-Prüfung).
- Scheitern: Ergebnisse des Katalogs schlechter als erwartet: Grenze in `GRENZEN` des Abgleichs anheben, sonst Bereich bei „so lassen“.
- Gegenprobe: Schritt 1. Zeigt er, dass die Offline-Bewertung schon trägt, schrumpft der Punkt auf den Fallsimulator.
- Betroffene: Philipp (Deploy-Freigabe, Kosten bleiben 0), Lernende.
- Danach: Kataloge wachsen mit jedem neuen Fall; neue KI-Stellen nur über den gemeinsamen Baustein.

**Risiken:** Workers-AI-Modell liefert fachlich schwache Rückmeldungen. Gegenmittel: Rückmeldung als „KI-Hinweis, ungeprüft“ kennzeichnen und die feste Offline-Bewertung immer zuerst zeigen.
**Nicht enthalten:** Zusammenfasser und OCR (bleiben beim eigenen Schlüssel, siehe ZUS-01); Bedeutungsmodell im Browser (erst wenn Wortabgleich nicht reicht).
**Fertig, wenn** alle sechs Bereiche ohne eigenen Schlüssel eine Rückmeldung geben und das Kontingent im Alltag reicht.

## KI-01.1 Fallsimulator-Probefälle mit Antwort-Katalog
**Prio P2, Risiko mittel.** Nutzen: Der meistgenutzte freie Simulator funktioniert ohne Schlüssel.

**Ausgangslage:** Der Text-Fallsimulator (`src/features/fall`) hat 29 freigabepflichtige Fälle [geprüft] und verzweigte Probefälle ohne KI seit #117 [geprüft laut Notiz]; freie Eingaben gehen nur an `frageClaude` [geprüft].

1. **Katalogformat festlegen.** Wie beim Gespräch: je Knoten mindestens drei Varianten und erwartete Schlüsselbegriffe, Synonyme aus `src/modules/pflege/abgleich.ts`. Abnahme: Format beschrieben, ein Test erzwingt ≥ 3 Varianten je Knoten.
2. **Katalog für die zehn häufigsten Fälle schreiben.** Abnahme: Test über alle Knoten grün; Stichprobe von 20 eigenen Formulierungen wird zu mindestens 80 % richtig zugeordnet.
3. **Rückfall aufs KI-Tor.** Bei „keiner“ die Aufgabe `zuordnen` mit den Knoten als Kontext. Abnahme: aufgezeichneter Test; ohne Netz erscheint „Meintest du …“ statt eines Fehlers.

**Ums Eck:**
- Voraussetzungen: KI-01 Schritt 1.
- Folgen: Fingerabdruck der zehn Fälle ändert sich, FREI-01 legt sie neu vor, wenn sie schon freigegeben waren.
- Randfälle: Tippfehler, Abkürzungen (RR, SpO2), Mehrfachantworten in einem Satz, Spracheingabe.
- Scheitern: Zuordnung unter 80 %: Varianten ergänzen, nicht die Grenze senken.
- Gegenprobe: Werden freie Eingaben kaum genutzt (Probefälle mit Auswahl reichen), entfällt Schritt 2 für seltene Fälle.
- Betroffene: Philipp (Freigabe der Fälle).
- Danach: restliche 19 Fälle nach Bedarf.

**Risiken:** Katalog rät falsch und lobt eine gefährliche Antwort. Gegenmittel: „unsicher“ nie als richtig werten; gefährliche Antworten als eigene Variante mit Warnung.
**Nicht enthalten:** neue Fälle.
**Fertig, wenn** die zehn Fälle ohne Schlüssel spielbar sind.

## AKTE-01 Fallakten von 3 auf alle 11 CE ausbauen
**Prio P2, Risiko mittel.** Nutzen: Zu jeder curricularen Einheit gibt es einen durchgehenden Fall von SIS bis Evaluation, passend zum Unterrichtsblock, in dem man gerade sitzt.

**Ausgangslage:** Die Fallakte (`#/lernen/fallakte`, `src/features/fallakte`) hat drei Akten: Albers (ambulant, COPD mit Sauerstoff), Demir (Kurzzeitpflege nach Schlaganfall), Lindner (Langzeitpflege, Einzug mit Herzschwäche), zusammen rund 1.150 Zeilen [geprüft]. Die Akten haben kein Feld für die CE; die Zuordnung zu CE01 bis CE11 ist nicht maschinenlesbar [geprüft in `typen.ts`]. Der Praxissimulator deckt alle CE01 bis CE11 ab (`ABDECKUNG_OFFEN` leer) [geprüft laut Notiz]; die Fallakten sind kein Freigabe-Bereich in `alleInhalte()` [geprüft: Bereiche ohne Fallakte].

1. **Gegenprobe und CE-Feld.** Feld `ce` (eine oder mehrere CE) in `typen.ts` ergänzen, die drei Akten zuordnen und prüfen, welche CE schon über Praxisfälle mit Akte (P13) gut genug abgedeckt sind. Abnahme: Test zeigt je CE „Akte vorhanden ja/nein“; Liste der CE, für die eine neue Akte wirklich Mehrwert hat, von Philipp bestätigt.
2. **Fallakten in die Freigabe aufnehmen.** Bereich „Fallakte“ in `src/features/freigabe/inhalte.ts` mit Risikomerkmalen. Abnahme: die drei Akten erscheinen auf der Seite Fachliche Freigabe.
3. **Neue Akten schreiben.** → AKTE-01.1 Abnahme: jede bestätigte CE hat eine Akte, Tests grün.
4. **Einbindung in CE-Übersicht und Lernpfade.** Abnahme: `#/lernen/ce` zeigt je CE die passende Akte; Lernplan schlägt sie vor, wenn die CE ansteht.

**Ums Eck:**
- Voraussetzungen: FREI-01 Ablauf, damit neue Akten gleich geprüft werden; Landeslehrplan BW für die CE-Inhalte (liegt vor).
- Folgen: Neue Personen in Akten können vorhandene Porträts brauchen (MAT-01 erweitert die Bestellliste); Assessments (Barthel, Braden, NRS) bekommen neue Fallbeispiele.
- Randfälle: gespeicherter Akten-Stand alter Fassung (`stand.ts`) beim Laden einer geänderten Akte; CE mit Kinderbezug (CE10) braucht Kinder-Assessments; Akte mitten im Schritt abgebrochen.
- Scheitern: Akte fachlich unstimmig: bleibt im Entwurf (nicht im Menü), bis der Bogen „freigegeben“ ist.
- Gegenprobe: Schritt 1. Zeigt er, dass Praxisfälle mit Patientenakte den Bedarf decken, schrumpft der Punkt auf die CE ohne passenden Fall.
- Betroffene: Philipp (bestätigt Auswahl, prüft Akten).
- Danach: Jede neue Akte braucht Bogen und Quellen wie jeder Inhalt.

**Risiken:** Umfang wächst über acht neue Akten auf über 3.000 Zeilen Inhalt ohne Prüfung. Gegenmittel: eine Akte je PR, Bogen vor der nächsten.
**Nicht enthalten:** neue Assessment-Instrumente.
**Fertig, wenn** jede CE, für die Philipp eine Akte bestätigt hat, eine geprüfte Akte hat.

## AKTE-01.1 Neue Akten schreiben
**Prio P2, Risiko mittel.** Nutzen: Jede bestätigte CE bekommt einen Fall in der Tiefe der bisherigen Akten.

**Ausgangslage:** Vorbild sind die drei Akten mit SIS, Assessment, Planung, Bericht, Übergabe und Evaluation [geprüft].

1. **Vorlage aus einer bestehenden Akte ableiten.** Pflichtteile je Schritt als Test (z. B. jede Akte hat Evaluation und mindestens ein Assessment). Abnahme: Test schlägt fehl, wenn eine Akte einen Pflichtteil auslässt.
2. **Je CE eine Akte, ein PR.** Mit Quellen aus dem Register und Belegstufe je Aussage. Abnahme: Akte spielbar von Anfang bis Ende; `akten.test.ts` grün; Bogen an Philipp.
3. **Personen und Bilder.** Abnahme: jede Person hat ein vorhandenes Porträt oder steht in der Bestellliste.

**Ums Eck:**
- Voraussetzungen: AKTE-01 Schritte 1 und 2.
- Folgen: FREI-01 bekommt je Akte einen neuen Inhalt.
- Randfälle: Name zufällig gleich einer echten Person aus Philipps Praxis; Akte mit Kind und Eltern als Gesprächspartner.
- Scheitern: Akte zieht sich über mehr als eine Sitzung: in zwei PRs teilen (Schritte bis Planung, dann Rest).
- Gegenprobe: keine, weil die Auswahl in AKTE-01 Schritt 1 schon begründet ist.
- Betroffene: Philipp.
- Danach: Akten bei Quellenänderungen über QUEL-01 mitprüfen.

**Risiken:** Erfundene Werte widersprechen Normwerten im Planer. Gegenmittel: Werte aus `normwerte`-Daten statt frei geschrieben.
**Nicht enthalten:** Änderungen an den drei vorhandenen Akten außer CE-Feld.
**Fertig, wenn** alle bestätigten Akten gemergt und vorgelegt sind.

## PRAX-02 Neue Praxisfälle und Handlungsvideos
**Prio P3, Risiko mittel.** Nutzen: Der Praxissimulator übt auch Antibiotikagabe, eine Ketoazidose und den Umgang mit chronischem Schmerz, und Handgriffe sind als kurzes Video zu sehen.

**Ausgangslage:** Der neue Kern hat 35 Fälle, alle CE abgedeckt [geprüft: 35 Falldateien in `src/features/praxis/kern/faelle`]. Antibiotika kommen bereits in Sepsis-, Pneumonie- und Anaphylaxie-Fällen vor [geprüft per Suche]; eine Ketoazidose gibt es in der Diagnostik (`diagnostik:ketoazidose`), nicht als Praxisfall [geprüft]; chronischer Schmerz fehlt als eigener Fall [geprüft per Suche]. „Antibiotika G1“ meinte laut Notiz ein Wirkstoffmodell im Physiologie-Kern, nicht nur einen Fall [vermutet]. Handlungsvideos liegen in `public/sim-videos/`, zwei sind freigabepflichtig [geprüft].

1. **Gegenprobe Bedarf.** Mit Philipp prüfen, welche der drei Ideen der Unterricht 2027 wirklich braucht. Abnahme: bestätigte Liste; nicht bestätigte Ideen werden gestrichen.
2. **Wirkstoffmodell Antibiotika.** Nur wenn bestätigt: Spiegel, Zeitpunkt, Allergie und Nierenfunktion im Kern (G1, G2). Abnahme: Kern-Tests mit festen Werten; vorhandene Sepsis-Fälle bestehen weiter.
3. **Je bestätigtem Fall ein PR** nach den Regeln neuer Fälle (Platzhalter-Befunde, SBAR ohne Zahlen, `weiterlernen.ts`, `npm run faelle:katalog`). Abnahme: Musterweg und gefährlicher Weg im Test; Katalog neu erzeugt; Bogen an Philipp.
4. **Handlungsvideos.** Liste der Handgriffe, für die ein Video fehlt, und Lieferweg (Philipp filmt oder liefert). Abnahme: Liste in `docs/MATERIAL-BEDARF.md`; eingebaute Videos unter dem Cache-Budget.

**Ums Eck:**
- Voraussetzungen: FREI-01 Ablauf (neue Fälle gleich prüfen) und PRAX-01 (Befugniswerte stehen).
- Folgen: Neue Fälle und Wirkstoffe ändern ggf. vorhandene Fälle (Fingerabdruck, FREI-01); neue Räume gehen in die Bestellliste (MAT-01); `ABDECKUNG` je CE bleibt vollständig.
- Randfälle: Fall nur für 3. Drittel; Kinder-Ketoazidose mit anderem Profil; Video ohne Ton, mit Untertitel; Video auf altem iPhone.
- Scheitern: Wirkstoffmodell bricht vorhandene Fälle: Modell hinter Schalter, bis alle Tests grün.
- Gegenprobe: Schritt 1.
- Betroffene: Philipp.
- Danach: Pflege wie bei allen Fällen über QUEL-01 und FREI-01.

**Risiken:** Dosierungsangaben in Antibiotika-Fällen. Gegenmittel: Dosis nur als ärztliche Anordnung im Fall, nie als Empfehlung; Bogen vor Freischaltung.
**Nicht enthalten:** Fälle außerhalb der bestätigten Liste.
**Fertig, wenn** jede bestätigte Idee als geprüfter Fall oder Video vorliegt.

## LEHR-01 Praxisanleitung als eigene Rolle und Einsatz-Paket per Link
**Prio P3, Risiko niedrig.** Nutzen: Eine Praxisanleitung kann Lernenden einen Einsatz mit passenden Übungen per Link geben und deren Nachweis sehen, ohne Konto und ohne Server.

**Ausgangslage:** Der Lehrermodus (`src/features/lehrer`) kennt Klassen, Aufgaben, Abgaben und Bewertung, aber keine Rolle Praxisanleitung [geprüft per Suche]. Der Praxiseinsatz (`src/features/einsatz`) hat Einsatzarten, Tagebuch und Ausbildungsnachweis, aber keinen Teilen-Link [vermutet, keine Teilen-Funktion gefunden]. Das Klassenmodus-Linkformat (Fall per Link, Abgabe als Code, Format v:1) ist vorhanden und abwärtskompatibel zu halten [geprüft laut Notiz].

1. **Gegenprobe mit Philipp.** Gibt es eine Praxisanleitung, die das nutzen würde? Abnahme: Ja mit Person/Einrichtung oder Nein; bei Nein wird der Punkt zurückgestellt.
2. **Einsatz-Paket als Link.** Format `#/lernen/einsatz/paket?d=` mit Einsatzart, Zeitraum, Übungen, Lernzielen, versioniert. Abnahme: Link öffnet auf einem frischen Gerät den Einsatz vorbefüllt; ungültiger Link zeigt eine Erklärung; Test für Format und Grenzen (`GRENZEN`).
3. **Rolle Praxisanleitung im Lehrermodus.** Eigene Startseite: Pakete erstellen, Nachweis-Codes der Lernenden einlesen und abzeichnen. Abnahme: Ablauf Paket senden, Nachweis zurück, abzeichnen ohne Fehler in `check-ui`.
4. **Datenschutz.** Abnahme: DatenHinweis erklärt, was im Link steht; keine Namen von Patienten möglich (Personenwarnung).

**Ums Eck:**
- Voraussetzungen: keine technischen; Schritt 1 braucht Philipps Einschätzung.
- Folgen: Das Einrichtungsprofil der Befugnisse (PRAX-01) könnte später mit dem Paket kommen; das ist hier nicht enthalten.
- Randfälle: Link zu lang für QR; altes Paketformat nach Update; zwei Pakete für denselben Zeitraum; Nachweis-Code doppelt eingelesen.
- Scheitern: Format falsch gewählt: Version im Link erlaubt einen zweiten Leser ohne Bruch.
- Gegenprobe: Schritt 1.
- Betroffene: Philipp, später Praxisanleitungen.
- Danach: Formate nur additiv ändern.

**Risiken:** Lernende verwechseln Lehrer- und Lernansicht. Gegenmittel: Rolle nur hinter dem vorhandenen Schalter für den Lehrermodus.
**Nicht enthalten:** Konten, Server, Synchronisation.
**Fertig, wenn** eine Praxisanleitung ein Paket schicken und einen Nachweis zurückbekommen kann, oder der Punkt nach Schritt 1 begründet zurückgestellt ist.

## PLAN-01 Lernplan mit Uhrzeiten und Lernblöcken; FSRS später aus eigenen Daten
**Prio P3, Risiko mittel.** Nutzen: Der Plan sagt nicht nur „heute“, sondern „17:30 bis 18:15“, passend zu Dienst und Schule; später passen sich die Wiederholungsabstände an das eigene Vergessen an.

**Ausgangslage:** Der Lernplan rechnet auf Tagesebene (`scheduler.ts`, `replan.ts`); „Uhrzeiten und Lernblöcke im Kalender“ und „FSRS-Parameter aus eigenen Daten (ab ca. 1000 Abfragen)“ stehen als offene Punkte in `src/features/lernplan/README.md` [geprüft]. FSRS-5 läuft mit Standardgewichten (`FSRS5_DEFAULT_WEIGHTS`) [geprüft]. Der Dienstplan kann per `.ics` eingelesen werden (`dienstplan.ts`, `ics.ts`), mit Schonregeln [geprüft]. Wie viele Abfragen Philipp schon hat, ist nur auf seinem Gerät sichtbar [vermutet].

1. **Gegenprobe Uhrzeiten.** Mit Philipp klären, ob feste Uhrzeiten helfen oder eher stören (Schichtdienst). Abnahme: Entscheidung „Blöcke mit Uhrzeit“, „nur Tageszeit (früh/spät)“ oder „so lassen“.
2. **Lernblöcke im Modell.** Nur nach Ja: Block mit Beginn und Dauer aus freien Zeiten des Dienstplans, Pausenregel. Abnahme: reine Funktionstests für Früh-, Spät-, Nachtdienst und freien Tag; bestehende Tagesplanung unverändert, wenn keine Uhrzeiten gesetzt sind.
3. **Ansicht und Export.** Woche mit Blöcken; Export als `.ics` in den iPhone-Kalender. Abnahme: Export öffnet sich in Apple Kalender mit richtiger Zeitzone (Europe/Berlin, auch über die Zeitumstellung).
4. **FSRS-Optimierung vorbereiten.** Zähler „Abfragen bis zur Anpassung“ auf der Fortschrittsseite; Optimierung erst ab 1000 Abfragen. Abnahme: Zähler sichtbar; Test, dass unter 1000 nichts geändert wird.

**Ums Eck:**
- Voraussetzungen: keine; DB-Änderung nur nach `docs/ENTWICKLUNG.md` (nächste Version 9, Migrationstest).
- Folgen: Sicherung und Übertragung müssen neue Felder mitnehmen; Heute-Seite und Wochenvorschlag zeigen Blöcke.
- Randfälle: Zeitumstellung Ende März und Oktober; Dienst über Mitternacht; Krankheit (Plan neu verteilen); Block verpasst; zwei Geräte mit unterschiedlichem Stand.
- Scheitern: Plan wird unruhig (Blöcke springen täglich): Blöcke für den laufenden Tag festhalten, nur ab morgen neu planen.
- Gegenprobe: Schritt 1. Bei „so lassen“ bleibt nur Schritt 4.
- Betroffene: Philipp.
- Danach: Optimierung einmal pro Quartal anbieten, nie still im Hintergrund.

**Risiken:** DB-Migration beschädigt Lernstände. Gegenmittel: Migrationstest mit Beispielzeilen, Rückfallstand vor dem Update (vorhanden).
**Nicht enthalten:** Erinnerungen per Push (PWA auf iOS eingeschränkt).
**Fertig, wenn** die Entscheidung aus Schritt 1 umgesetzt ist und der FSRS-Zähler sichtbar ist.

## IMP-01 Merkkästen in PDFs auch über Rahmen erkennen
**Prio P3, Risiko niedrig.** Nutzen: Merkkästen aus Lehrbuch-PDFs werden auch ohne Signalwort als „wichtig“ erkannt und im Zusammenfasser hervorgehoben.

**Ausgangslage:** `src/features/dokumente/import/extract/merkkasten.ts` erkennt Kästen in PDFs nur über Signalwörter (Merke, Cave, Definition …); Word erkennt zusätzlich Rahmen und Textfelder [geprüft]. pdf.js läuft als Legacy-Build wegen iOS [geprüft laut Notiz].

1. **Gegenprobe an echtem Material.** In drei Lehrbuch-PDFs zählen, wie viele Kästen kein Signalwort haben. Abnahme: Zahl je PDF; unter 10 % aller Kästen wird der Punkt gestrichen.
2. **Rahmen aus der Zeichenebene.** Rechtecke aus `getOperatorList` (Pfade, Füllfarbe) mit Textblöcken schneiden. Abnahme: Test mit einem selbst erzeugten PDF mit Kasten ohne Signalwort; vorhandene Tests grün.
3. **Einordnung im Zusammenfasser.** Abnahme: Kasten erscheint mit Herkunft „box“ im Abschnittskopf.

**Ums Eck:**
- Voraussetzungen: ZUS-01 (echte Läufe zeigen, ob Kästen fehlen); Lehrbuch-PDFs im privaten Repo.
- Folgen: Mehr „box“-Treffer ändern Zusammenfassungen; alte Zusammenfassungen bleiben, nur neue Importe sind betroffen.
- Randfälle: farbige Tabellen statt Kästen; ganze Seite mit Hintergrundfarbe; gescannte PDFs (keine Zeichenebene); sehr viele Pfade (Leistung, Grenze in `GRENZEN`).
- Scheitern: Fehltreffer: Erkennung hinter Schalter, Standard aus.
- Gegenprobe: Schritt 1.
- Betroffene: keine außer Philipp als Nutzer.
- Danach: Schwellenwerte bei neuem Lehrbuch prüfen.

**Risiken:** Längere Importzeit auf dem iPhone. Gegenmittel: nur auf Seiten mit Textebene, abbrechbar.
**Nicht enthalten:** Kästen in Scans (bräuchte Bildanalyse).
**Fertig, wenn** der Kasten-Test besteht und bei echtem Material keine Fehltreffer auffallen, oder der Punkt nach Schritt 1 gestrichen ist.

## FACH-01 Übertragbarkeit beweisen: ein zweites, kleines Fachgebiet andocken
**Prio P3, Risiko niedrig.** Nutzen: Philipps Ziel aus dem ersten Auftrag, das System später für andere Fachbereiche zu nutzen, ist an einem echten Beispiel bewiesen statt nur angelegt.

**Ausgangslage:** Die Registry (`src/modules/registry.ts`) enthält nur `pflege` [geprüft]. Die Anleitung „Neues Fachgebiet andocken“ steht in `docs/ENTWICKLUNG.md` [geprüft]. 16 Dateien dürfen `modules/pflege` noch direkt laden (`DIREKT_ERLAUBT` in `registry.test.ts`), die Liste darf nur kleiner werden [geprüft]. Viele Trainer und Simulatoren sind fachspezifisch für Pflege gebaut [vermutet].

1. **Fach wählen.** Ein kleines Fach mit eigenem Material, das Philipp kennt (z. B. ein allgemeinbildendes Fach der Berufsfachschule). Abnahme: Fach, Umfang (höchstens 20 Themen) und Materialquelle stehen fest.
2. **Direkte Pflege-Importe abbauen.** Die 16 Dateien auf `getModule()` umstellen, soweit sie fachneutral sein sollen. Abnahme: `DIREKT_ERLAUBT` ist kürzer, jede verbleibende Datei hat einen Grund im Kommentar.
3. **Modul anlegen.** YAML-Katalog, `build-module.py`, Registry-Eintrag. Abnahme: `registry.test.ts` und `check:katalog` grün.
4. **Rundgang im zweiten Fach.** Abnahme: Themen, Lernplan, Karteikarten, Zusammenfasser und Fortschritt funktionieren im zweiten Fach; Liste der Seiten, die bewusst nur für Pflege sind.

**Ums Eck:**
- Voraussetzungen: keine; Material für das zweite Fach von Philipp.
- Folgen: Fachwechsel in den Einstellungen muss Lernstände je Fach trennen (Sicherung prüfen); Startgröße steigt, wenn der Katalog im Startpaket landet (Budget 320 KB, Katalog per `import()`).
- Randfälle: Thema mit gleichem Namen in beiden Fächern; Fachwechsel mitten in einer Übung; Sicherung von einem Gerät mit nur einem Fach.
- Scheitern: Umstellung in Schritt 2 bricht Seiten: Datei zurück in `DIREKT_ERLAUBT`, Grund notieren.
- Gegenprobe: Hat Philipp kein zweites Fach in Aussicht, genügt Schritt 2 als Vorbereitung; der Rest wird zurückgestellt.
- Betroffene: Philipp.
- Danach: Jede neue Seite holt Fachinhalte nur über die Registry.

**Risiken:** Pflege-Funktionen werden beim Verallgemeinern verschlechtert. Gegenmittel: alle Pflege-Tests und Browserprüfungen bleiben Pflicht.
**Nicht enthalten:** Fachspezifische Simulatoren für das zweite Fach.
**Fertig, wenn** ein zweites Fach in der App wählbar ist und die Kernfunktionen darin laufen, oder Schritt 2 erledigt und der Rest begründet zurückgestellt ist.
