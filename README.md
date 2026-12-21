# TB-Screening nach § 36 IfSG – Entscheidungshilfen

Interaktive Entscheidungshilfen des Tuberkulose-Zentrums Hamburg (Gesundheitsamt Hamburg-Mitte) für das risikoadaptierte TB-Screening neu zugewanderter Personen nach S3-Leitlinie TB-Risk 2025 (AWMF 020-029). Statische Seiten ohne Server; anonyme, cookiefreie Seitenaufrufstatistik mit GoatCounter (`pilotpirx.goatcounter.com`, nur bei https-Aufruf), keine Erfassung von Eingaben; Layout nach der Vorlage der Dachmarke Hamburg.

| Datei | Standort / Variante | Version | Stand |
|---|---|---|---|
| `index.html` | Auswahlseite | 1.52 | 21.12.2026 |
| `cmr.html` | Caffamacherreihe (CMR) | 2.37 | 20.12.2026 |
| `uma.html` | Gutachtendienst UMA (Gesundheitsamt Altona) | 5.46 | 21.12.2026 |
| `uma-notizen.html` | Besprechungsblatt zum UMA-Prozessschema: Schema anklickbar, Notizen/Status/Beschluss je Schritt (Speicherung im Browser, Export/Import als JSON) | 1.5 | 20.12.2026 |
| `laender.html` | Hilfsliste: Länder mit TB-Inzidenz über 100/100.000 (aus uma.html) | 1.2 | 16.12.2026 |
| `bks.html` | Ankunftszentrum Bargkoppelstieg (BKS) | 3.22 | 20.12.2026 |
| `praxis.html` | Ohne Indikation nach § 36 IfSG (Haus-, Betriebs- und weitere Ärzt(inn)en) | 2.19 | 20.12.2026 |

Jede Entscheidungshilfe enthält Risikoabfrage, Handlungsplan mit Zuständigkeiten, Prozessschema (SVG, durchlaufene Pfade hervorgehoben) und Zuständigkeitsmatrix. Der Änderungsverlauf steht jeweils in der Seite unter „Allgemeine Grundlagen und Grenzen“.

Fachliche Arbeitsversionen, keine automatisierte Diagnose, keine rechtsverbindliche Freigabe. Die Seiten sind mit `noindex` gekennzeichnet.

## Allgemeine Fassung (eigenes Projekt)

Die neutrale Fassung ohne Hamburg-Gestaltung und ohne Standortbezug ist ein eigenständiges Projekt in einem eigenen Repository (`tb-zentrum-hamburg/screening_tb-risk`, Pages-Adresse `https://tb-zentrum-hamburg.github.io/screening_tb-risk/`) und nicht mehr Unterseite dieser Hamburger Fassung. Fachliche Änderungen werden bei Bedarf in beiden Projekten mit jeweils eigener Version nachgeführt.

## Besprechungsblatt UMA

`uma-notizen.html` (Version 1.5, 20.12.2026): UMA-Prozessschema mit nummerierten Schritten; je Schritt Status, Notizen, Beschluss/Aufgabe und Verantwortlich. Die Eingaben liegen nur im Browser der eingebenden Person (localStorage, keine Übertragung); Weitergabe über „Notizen exportieren“ / „Notizen importieren“ (JSON), „Protokoll als PDF“ erzeugt im Browser ein Besprechungsprotokoll (Anlass, Teilnehmende, Statusübersicht, Beschlüsse, Notizen je Schritt) ohne externe Bibliothek. Änderungen: 1.5 (20.12.2026) Zoom-Knöpfe + / − / Auto größer und wie in der Entscheidungshilfe, Schalter „Zoom auf gewählten Schritt“, Verschieben mit gedrückter Maustaste, Strg + Mausrad; 1.4 (20.12.2026) Schritte nach Ablauf neu nummeriert (Gesundheitsuntersuchung 7, Inzidenz/Fluchtroute 8, Empfehlung QFT 9, Kein QFT-Angebot 10; gespeicherte Notizen und ältere Exportdateien werden automatisch umgeschrieben); 1.3 (20.12.2026) Gesundheitsuntersuchung (10) nach Zeugnis (6) vor Knoten 7; 1.2 (20.12.2026) Knoten 7 (Inzidenz/Fluchtroute) und 9 (Kein QFT-Angebot) in der Bahn des Gutachtendienstes; 1.1 (10.12.2026) PDF-Protokoll statt Text-Kopie, Felder Anlass und Teilnehmende; 1.0 (09.12.2026) erste Fassung. Das Schema entspricht UMA 5.29, ergänzt um die Verschiebung der Knoten 7 und 9 aus UMA 5.44 und die Gesundheitsuntersuchung nach Knoten 6 aus UMA 5.45, und wird bei Änderungen an `uma.html` nicht automatisch nachgeführt.

## Länderdaten (Inzidenz, MDR/RR)

Die Seiten enthalten eine eingebettete Länder-Tabelle (Inzidenz, MDR/RR-Anteil; Stand 22.11.2026) und laden keine externen Ressourcen (kein Knopf „Daten aktualisieren“, keine Reichweitenmessung). Zur Aktualisierung wird die Tabelle in den Dateien ersetzt. `daten.json`, `tools/` und die GitHub-Aktion `.github/workflows/daten.yml` (WHO-Schätzungen, `tools/update_daten.py`) werden von den Seiten nicht mehr benötigt und dienen nur noch als Datenquelle für die manuelle Pflege.

## Veröffentlichung

GitHub Pages: Branch `main`, Ordner `/` (Root). Lokal genügt das Öffnen von `index.html` im Browser.

## Versionspflege

Bei jeder Änderung an einer Entscheidungshilfe die Versionsnummer anheben, den Änderungsverlauf in der Seite ergänzen und die Tabelle oben sowie die Versionsangabe in `index.html` anpassen; auch die Auswahlseite selbst trägt eine Version (Kopf und Fußzeile). Änderungen an `index.html`: 1.52 (21.12.2026) UMA-Karte 5.46; 1.51 (21.12.2026) Hinweis unter der Tabelle entfernt, Satz zu personenbezogenen Daten in die Fußzeile; 1.50 (21.12.2026) Tabelle „Gemeinsame Grundlogik“: QFT bei Kindern nur nach Kriterium statt „für alle Kinder“ (UMA: alle Kinder); 1.49 (21.12.2026) Kopf von Fragebogen und Auswertung mit Hamburg-Logo und „Tuberkulose-Zentrum Hamburg“ (Fragebogen 1.5, Auswertung 1.2); 1.48 (21.12.2026) Kasten „Fragebogen und Auswertung“ verlinkt; 1.47 (20.12.2026) Versionsangaben der Karten nachgeführt (UMA 5.45: Gesundheitsuntersuchung nach dem Zeugnis des Tuberkulose-Zentrums); 1.46 (20.12.2026) Versionsangaben der Karten nachgeführt (UMA 5.44: Knoten Inzidenz/Fluchtroute wieder beim Gutachtendienst); 1.42 (20.12.2026) Versionsangaben der Karten nachgeführt (KANN-Kennzeichnung, Pfeil im Schema); 1.41 (20.12.2026) Versionsangaben der Karten nachgeführt; 1.40 (19.12.2026) Versionsangaben der Karten nachgeführt (Ergebnis-PDF); 1.39 (16.12.2026) Texte in der Fußleiste mittig (auch `laender.html` 1.2); 1.31 (09.12.2026) Link auf das Besprechungsblatt `uma-notizen.html`; 1.30 (09.12.2026) Versionsangaben der Karten nachgeführt (aufgeräumte Prozessschemata); 1.29 (08.12.2026) UMA-Karte mit Titel „Unbegleitete minderjährige Ausländer*innen (UMA)“ und beteiligten Stellen im Untertitel; 1.3 (01.12.2026) Versionsangaben der Karten nachgeführt; 1.2 (24.11.2026) GoatCounter-Seitenaufrufstatistik, Hinweis in der Fußzeile; 1.1 (22.11.2026) Versionsanzeige eingeführt, Kontakt-Fenster; zuvor ohne Zählung.

## Inzidenz in Deutschland

Zusätzlich zu den WHO-Werten ist die TB-Inzidenz nach Staatsangehörigkeit 2020–2024 (Domaszewska et al., J Infect 2026, doi:10.1016/j.jinf.2026.106914) eingebettet (Konstante `DE` in den Entscheidungshilfen; Liste in `laender.html`). Sie wirkt nur hochstufend und nur auf das Herkunftsland. Stand 16.12.2026: vorläufig, Artikel (Journal Pre-proof) und Dashboard sind noch nicht endgültig veröffentlicht.

## Ergebnis als PDF

Unter dem Ergebnis jeder Entscheidungshilfe (`cmr.html`, `bks.html`, `uma.html`, `praxis.html`) erzeugt der Knopf „Ergebnis als PDF speichern“ im Browser ein PDF im Hamburg-Design (dunkelblaues Kopfband mit Wappen aus dem Seitenkopf, Schiffsbug, Fußband; Schrift Helvetica statt Hamburg Sans) (Skript `pdfmodul` am Ende der Seite, ohne externe Bibliothek, ohne Übertragung): Kopf mit Version, Angaben der Abfrage, Länderdaten-Hinweise, Ergebnis (rechtlicher Rahmen bzw. Rahmen der Empfehlung, Ablauf mit Zuständigkeiten, nächster Schritt, Zusatzhinweis) und Fußzeile mit Seitenzahl. Name, Vorname und Geburtsdatum sind im PDF ausfüllbare Felder (Acrobat, Vorschau, Browser-Viewer) und als Kästchen zum handschriftlichen Eintragen gedruckt; die Abfrage selbst erfasst keine personenbezogenen Daten. Der Knopf ist erst nach Eingabe des Alters aktiv. Bei unvollständiger Abfrage trägt das PDF einen Hinweis. Das Prozessschema ist nicht enthalten. Das Drucken der gesamten Seite (Knopf „Drucken / PDF“, Druckansicht mit Prozessschema) ist entfallen; gedruckt wird das Ergebnis-PDF. Der Baustein liest Angaben und Ergebnis aus der Seite (`#f`, `#out`) und ist in allen vier Seiten identisch; bei Änderungen am Aufbau des Ergebnisses (`.result`, `ul.steps`) das PDF mitprüfen. Einfügen in eine Seite: Knopf-Leiste `#pdfbar` unter `#out`, Skript `pdfmodul` vor `</html>`.

## Handreichungen

Die Handreichungen zur präventiven Therapie liegen als PDF in `handreichungen/` (Erwachsene und Kinder, Version 1.1, Stand 16.12.2026). Bei einer neuen Fassung die Datei unter gleichem Namen ersetzen und Version/Stand in `index.html` und in `hrBox` der vier Entscheidungshilfen anpassen.

## Fragebogen und Auswertung (`bogen/`)

Patientenfragebogen für neu zugewanderte Personen (Deutsch, einfache Sprache, Ja/Nein/Ich weiß nicht, Fragen nummeriert 1.1 bis 4.4, damit sie nach der Übersetzung für die Auswertung identifizierbar bleiben) und ärztliche Auswertungsseiten je Standort. Grundlage: S3-Leitlinie TB-Risk (AWMF 020-029) und die Entscheidungshilfen in diesem Repository.

| Datei | Inhalt | Version | Stand |
|---|---|---|---|
| `bogen/Fragebogen_Tuberkulose-Untersuchung_Deutsch.docx` / `.pdf` | Patientenfragebogen, Hamburg-Design; Teil 4 nur bei Freiwilligem Screening | 1.5 | 21.12.2026 |
| `bogen/Auswertung_BKS.docx`, `_CMR.docx`, `_UMA.docx`, `_Freiwilliges_Screening.docx` | Ablaufschema je Standort zum Ankreuzen (Fragenverweise 1.1 bis 4.4), Stand der Entscheidungshilfen 20.12.2026 (bks 3.22, cmr 2.37, uma 5.43, praxis 2.19) | 1.2 | 21.12.2026 |
| `bogen/Auswertung_alle_Standorte.pdf` | alle vier Auswertungsseiten mit Übersichtsseite zum Drucken | 1.2 | 21.12.2026 |

Der Arzt oder die Ärztin kann den Fragebogen mit der Person durchgehen und die Auswertung des Standorts direkt danach ausfüllen. Ändert sich eine Entscheidungshilfe fachlich, die Auswertungsseite des Standorts und deren Version nachführen. Der Fragebogen liegt bisher nur auf Deutsch vor; für Übersetzungen die Nummerierung unverändert lassen.
