# TB-Screening nach § 36 IfSG – Entscheidungshilfen

Interaktive Entscheidungshilfen des Tuberkulose-Zentrums Hamburg (Gesundheitsamt Hamburg-Mitte) für das risikoadaptierte TB-Screening neu zugewanderter Personen nach S3-Leitlinie TB-Risk 2025 (AWMF 020-029). Statische Seiten ohne Server; anonyme, cookiefreie Seitenaufrufstatistik mit GoatCounter (`pilotpirx.goatcounter.com`, nur bei https-Aufruf), keine Erfassung von Eingaben; Layout nach der Vorlage der Dachmarke Hamburg.

| Datei | Standort / Variante | Version | Stand |
|---|---|---|---|
| `index.html` | Auswahlseite | 1.39 | 16.12.2026 |
| `cmr.html` | Caffamacherreihe (CMR) | 2.31 | 16.12.2026 |
| `uma.html` | Gutachtendienst UMA (Gesundheitsamt Altona) | 5.37 | 16.12.2026 |
| `uma-notizen.html` | Besprechungsblatt zum UMA-Prozessschema: Schema anklickbar, Notizen/Status/Beschluss je Schritt (Speicherung im Browser, Export/Import als JSON) | 1.1 | 10.12.2026 |
| `laender.html` | Hilfsliste: Länder mit TB-Inzidenz über 100/100.000 (aus uma.html) | 1.2 | 16.12.2026 |
| `bks.html` | Ankunftszentrum Bargkoppelstieg (BKS) | 3.16 | 16.12.2026 |
| `praxis.html` | Ohne Indikation nach § 36 IfSG (Haus-, Betriebs- und weitere Ärzt(inn)en) | 2.14 | 16.12.2026 |

Jede Entscheidungshilfe enthält Risikoabfrage, Handlungsplan mit Zuständigkeiten, Prozessschema (SVG, durchlaufene Pfade hervorgehoben) und Zuständigkeitsmatrix. Der Änderungsverlauf steht jeweils in der Seite unter „Allgemeine Grundlagen und Grenzen“.

Fachliche Arbeitsversionen, keine automatisierte Diagnose, keine rechtsverbindliche Freigabe. Die Seiten sind mit `noindex` gekennzeichnet.

## Allgemeine Fassung (eigenes Projekt)

Die neutrale Fassung ohne Hamburg-Gestaltung und ohne Standortbezug ist ein eigenständiges Projekt in einem eigenen Repository (`tb-zentrum-hamburg/screening_tb-risk`, Pages-Adresse `https://tb-zentrum-hamburg.github.io/screening_tb-risk/`) und nicht mehr Unterseite dieser Hamburger Fassung. Fachliche Änderungen werden bei Bedarf in beiden Projekten mit jeweils eigener Version nachgeführt.

## Besprechungsblatt UMA

`uma-notizen.html` (Version 1.1, 10.12.2026): UMA-Prozessschema mit nummerierten Schritten; je Schritt Status, Notizen, Beschluss/Aufgabe und Verantwortlich. Die Eingaben liegen nur im Browser der eingebenden Person (localStorage, keine Übertragung); Weitergabe über „Notizen exportieren“ / „Notizen importieren“ (JSON), „Protokoll als PDF“ erzeugt im Browser ein Besprechungsprotokoll (Anlass, Teilnehmende, Statusübersicht, Beschlüsse, Notizen je Schritt) ohne externe Bibliothek. Änderungen: 1.1 (10.12.2026) PDF-Protokoll statt Text-Kopie, Felder Anlass und Teilnehmende; 1.0 (09.12.2026) erste Fassung. Das Schema entspricht UMA 5.29 und wird bei Änderungen an `uma.html` nicht automatisch nachgeführt.

## Länderdaten (Inzidenz, MDR/RR)

Die Seiten enthalten eine eingebettete Länder-Tabelle (Inzidenz, MDR/RR-Anteil; Stand 22.11.2026) und laden keine externen Ressourcen (kein Knopf „Daten aktualisieren“, keine Reichweitenmessung). Zur Aktualisierung wird die Tabelle in den Dateien ersetzt. `daten.json`, `tools/` und die GitHub-Aktion `.github/workflows/daten.yml` (WHO-Schätzungen, `tools/update_daten.py`) werden von den Seiten nicht mehr benötigt und dienen nur noch als Datenquelle für die manuelle Pflege.

## Veröffentlichung

GitHub Pages: Branch `main`, Ordner `/` (Root). Lokal genügt das Öffnen von `index.html` im Browser.

## Versionspflege

Bei jeder Änderung an einer Entscheidungshilfe die Versionsnummer anheben, den Änderungsverlauf in der Seite ergänzen und die Tabelle oben sowie die Versionsangabe in `index.html` anpassen; auch die Auswahlseite selbst trägt eine Version (Kopf und Fußzeile). Änderungen an `index.html`: 1.39 (16.12.2026) Texte in der Fußleiste mittig (auch `laender.html` 1.2); 1.31 (09.12.2026) Link auf das Besprechungsblatt `uma-notizen.html`; 1.30 (09.12.2026) Versionsangaben der Karten nachgeführt (aufgeräumte Prozessschemata); 1.29 (08.12.2026) UMA-Karte mit Titel „Unbegleitete minderjährige Ausländer*innen (UMA)“ und beteiligten Stellen im Untertitel; 1.3 (01.12.2026) Versionsangaben der Karten nachgeführt; 1.2 (24.11.2026) GoatCounter-Seitenaufrufstatistik, Hinweis in der Fußzeile; 1.1 (22.11.2026) Versionsanzeige eingeführt, Kontakt-Fenster; zuvor ohne Zählung.

## Inzidenz in Deutschland

Zusätzlich zu den WHO-Werten ist die TB-Inzidenz nach Staatsangehörigkeit 2020–2024 (Domaszewska et al., J Infect 2026, doi:10.1016/j.jinf.2026.106914) eingebettet (Konstante `DE` in den Entscheidungshilfen; Liste in `laender.html`). Sie wirkt nur hochstufend und nur auf das Herkunftsland. Stand 16.12.2026: vorläufig, Artikel (Journal Pre-proof) und Dashboard sind noch nicht endgültig veröffentlicht.

## Handreichungen

Die Handreichungen zur präventiven Therapie liegen als PDF in `handreichungen/` (Erwachsene und Kinder, Version 1.1, Stand 16.12.2026). Bei einer neuen Fassung die Datei unter gleichem Namen ersetzen und Version/Stand in `index.html` und in `hrBox` der vier Entscheidungshilfen anpassen.
