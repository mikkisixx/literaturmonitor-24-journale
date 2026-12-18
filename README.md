# Literaturmonitor – 24 Fachzeitschriften

Monatliche DOI-Recherche mit Crossref, ergänzenden Verlagsprüfungen und einem **eigenständigen HTML-Bericht**. Die Erfassung aller erschienenen Artikel ist **nicht** als vollständig verifiziert. Ein erfolgreicher GitHub-Actions-Lauf bestätigt die technische Verarbeitung, nicht die bibliografische Vollständigkeit.

## Monat auswählen und HTML herunterladen

1. In GitHub **Actions → Monatsrecherche und Bericht → Run workflow** öffnen.
2. Branch `main` und den gewünschten Monat im Format `YYYY-MM` eingeben (z. B. `2026-09`), dann **Run workflow** wählen. Ohne Eingabe wird der vorherige Kalendermonat verwendet. Zukünftige Monate werden abgewiesen.
3. Nach Abschluss den Workflow-Lauf öffnen und unter **Artifacts** `Literaturbericht-YYYY-MM-HTML` herunterladen. Das ZIP entpacken und `Literaturbericht-YYYY-MM.html` im Browser öffnen. Das HTML benötigt keinen Webserver.
4. Ein grüner Workflow-Lauf ist **keine** redaktionelle Freigabe: die Quellen- und Vollständigkeitstabelle im Bericht prüfen.

Der Workflow ist unter [monthly-report.yml](.github/workflows/monthly-report.yml) definiert. Die Ausgabe wird von [export_html.py](scripts/export_html.py) erstellt. Ein manueller End-to-End-Lauf für **August 2026** ist belegt ([Run 42648802202](https://github.com/mikkisixx/literaturmonitor-24-journale/actions/runs/42648802202), Artefakt 13692656117). Das heruntergeladene ZIP enthält eine eigenständige HTML-Datei mit **579 Artikeln**, **579 eindeutigen DOI-Links**, **24 Journal-Prüfzeilen**, **keinem Suchfeld** und **keinem Rechercheentwurf-Hinweis**. Für **Oktober 2026** ist ein erfolgreicher produktiver Lauf belegt ([Run 42776085078](https://github.com/mikkisixx/literaturmonitor-24-journale/actions/runs/42776085078), Artefakt 13747954794). Diese Nachweise belegen die technische Monatsauswahl und HTML-Ausgabe für zwei Monate, **nicht** die unabhängige bibliografische Vollständigkeit aller 24 Zeitschriften.

## Aktueller überprüfter Oktober-Lauf (17. November 2026)

- [Monatsrecherche und Bericht – Run 44089991911](https://github.com/mikkisixx/literaturmonitor-24-journale/actions/runs/44089991911): erfolgreich; HTML-Artefakt `Literaturbericht-2026-10-HTML` (ID `14333745097`) über den GitHub-Connector heruntergeladen und ZIP-Inhalt geprüft.
- `Literaturbericht-2026-10.html` enthält 563 DOI-Links, die Titelangabe `Literaturbericht 2026-10`, 24 Journal-Prüfzeilen sowie weder Suchfeld noch Rechercheentwurf-Hinweis. Das HTML ist eine eigenständige Datei.
- [Regressionstests – Run 44089991657](https://github.com/mikkisixx/literaturmonitor-24-journale/actions/runs/44089991657) und [Monat auswählen und sammeln – Run 44089991622](https://github.com/mikkisixx/literaturmonitor-24-journale/actions/runs/44089991622) waren ebenfalls erfolgreich.
- **Wissenschaftliche Einschränkung:** `data/coverage/2026-10.json` weist 24 abgefragte Journale, 4 Null-Treffer-Journale und 0 unabhängig vollständig verifizierte Journale aus. Drei Titel-Fallback-Abfragen waren abgeschnitten. Dies ist ausdrücklich **kein** Nachweis einer vollständigen Erfassung aller Online-Erstveröffentlichungen.

## Datenherkunft und Einschränkungen

- **Crossref** liefert DOI und Online-Publikationsmetadaten; nur Einträge mit zum gewählten Monat passendem `online_date` und ausgewiesener Datumsbasis (`crossref_online` oder `publisher_online`) werden im Leser-HTML ausgegeben. Ein Print-/Heftdatum ist kein Ersatz.
- Ergänzende Verlagsdaten und Datumsabweichungen werden gesondert geprüft. Das bedeutet **nicht**, dass jede Verlagsartikelliste vollständig durchsucht wurde.
- `data/coverage/YYYY-MM.json` dokumentiert die Abdeckung der 24 Journale. `data/publisher-inventory/YYYY-MM.json` kann dagegen unvollständig sein: die überprüfte Oktober-Datei enthält nur drei Springer-Nature-Journale, jeweils ohne auswertbare DOI-Liste; die übrigen 21 sind dort nicht inventarisiert. Prüfinformationen stehen in `data/quality/YYYY-MM.json` und `data/publisher-checks/`. Fehlende Inventurzeilen sind keine Nulltreffer und kein Vollständigkeitsnachweis.
- **Null Treffer** bedeutet nur, dass keine entsprechend datierten und bestätigten Artikel erfasst wurden. Es beweist nicht, dass keine Artikel erschienen sind.
- Bekannte, anhand von Verlagsdaten belegte, aber im Monatsbestand fehlende Artikel werden als Lücken ausgewiesen, **nicht** stillschweigend als vollständig recherchiert deklariert.
- `publication_ready: false` und `release_status: review_required` sind absichtliche redaktionelle Sperren, solange die Vollständigkeit nicht unabhängig nachgewiesen ist.

## Technische Prüfungen

Lokal mit Python 3.12 im Repository:

```sh
python -m unittest discover -s tests -v
python scripts/validate_report.py 2026-10
python scripts/export_html.py 2026-10 --output exports
```

Der letzte Befehl erzeugt `exports/Literaturbericht-2026-10.html` aus den bereits gespeicherten Monatsdaten; **er recherchiert nicht erneut**. Eine vollständige Recherche benötigt den oben beschriebenen GitHub-Actions-Workflow und Netzwerkzugang. Die Datenvalidierung und HTML-Erzeugung ersetzen keine stichprobenweise DOI-/Verlagskontrolle.

## Reproduzierbarkeit

Für jede Ausgabe sollten der gewählte Monat, die Workflow-Run-ID, der Commit, die Artefakt-ID sowie die Anzahl bestätigter Artikel, Null-Treffer-Journale und nicht verifizierter Verlagsinventuren festgehalten werden. Bis eine unabhängige Inventur aller 24 Zeitschriften abgeschlossen ist, darf aus einem grünen Workflow-Status keine vollständige Monatsbibliografie abgeleitet werden.
