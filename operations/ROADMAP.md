# Roadmap Lernstoff-Planer

Stand 29.12.2026, ausgehend von `main` bei #310. Gesammelt aus den Plänen und offenen Punkten seit Oktober 2026
(Ausbauplan A–I, Audit 20.11. und Nach-Audit 21.11., Neuaufbau Praxissimulator, KI ohne Schlüssel, Modul-Notizen)
und am Code nachgesehen. Erledigte Pläne stehen nicht mehr hier, sondern in der Git-Historie.

| ID | Priorität | Ziel | Abhängigkeit | Stand |
|---|---|---|---|---|
| QUEL-01 | P1 | Restliche Quellen klären und Rechtsstand zum 1.1.2027 abgleichen | keine | geplant |
| FREI-01 | P1 | Die 91 prüfpflichtigen Inhalte fachlich freigeben, gefährlichste zuerst | QUEL-01 (nur Demenz- und Kinderinhalte) | geplant |
| ZUS-01 | P1 | Zusammenfasser und Import einmal Ende-zu-Ende mit echter KI und echtem Unterrichtsmaterial prüfen | keine | geplant |
| TEST-01 | P1 | Wackelnde Browserprüfungen festigen, Safari-Prüflauf und VoiceOver-Abnahme auf Philipps Geräten | keine | geplant |
| GIT-01 | P2 | Liegen gebliebene Arbeitszweige auf GitHub aufräumen | keine | geplant |
| MAT-01 | P2 | Bilder der Runde 3 liefern lassen und die Bestellliste wieder vollständig machen | keine | geplant |
| PRAX-01 | P2 | Praxissimulator: Drittel-Unterschiede (Karte 14) und Bildmängel abschließen | MAT-01 | geplant |
| NUTZ-01 | P2 | Erste echte Rückmeldung von Einsteigern einholen und auswerten | TEST-01 | geplant |
| KI-01 | P2 | Antwort-Katalog offline auf die übrigen KI-Stellen ausweiten | keine | geplant |
| AKTE-01 | P2 | Fallakten von 3 auf alle 11 CE ausbauen | FREI-01 | geplant |
| PRAX-02 | P3 | Neue Praxisfälle (Antibiotika, Diabetische Ketoazidose, chronischer Schmerz) und Handlungsvideos | FREI-01, PRAX-01 | geplant |
| LEHR-01 | P3 | Praxisanleitung als eigene Rolle und Einsatz-Paket per Link | keine | geplant |
| PLAN-01 | P3 | Lernplan mit Uhrzeiten und Lernblöcken; FSRS später aus eigenen Daten | keine | geplant |
| IMP-01 | P3 | Merkkästen in PDFs auch über Rahmen erkennen | ZUS-01 | geplant |
| FACH-01 | P3 | Übertragbarkeit beweisen: ein zweites, kleines Fachgebiet andocken | keine | geplant |

P0: Sicherheit, Datenverlust oder harter Blocker (derzeit keiner bekannt). P1: Kernfunktion oder fachliche Richtigkeit.
P2: spürbare Verbesserung. P3: Ausbau und Zukunft. Die Priorität bestimmt nur die Reihenfolge, nicht die Tiefe.

Jeder Punkt hat eine eigene Roadmap in [ROADMAP-TIEFE.md](ROADMAP-TIEFE.md): Ausgangslage, Schritte mit Abnahme,
sieben Blickwinkel „ums Eck“, Risiken, Abgrenzung und Abschluss. Formprüfung: `paief roadmap-check`.
Ob Ausgangslagen und Randfälle stimmen, prüft das Programm nicht; das beurteilt Philipp.
