# Projektstand

Fortlaufend gepflegter Stand der Bachelorarbeit. Dauerhafte Arbeitsregeln stehen
in [.github/copilot-instructions.md](.github/copilot-instructions.md).

Zuletzt aktualisiert: 2. Dezember 2026 (PC). Erstfassung am Laptop aus dem
Inhalt des Repositorys erstellt; danach um den Stand aus dem PC-Chat ergänzt.

## Eckdaten

| Punkt | Stand |
|---|---|
| Abgabedatum laut `writing/thesis/main.tex` | 16. Februar 2027 |
| Erstgutachter | Prof. Dr. Stefan Schönig |
| Betreuer | Maximilian Metzner |
| Letzter Stand beim Betreuer | Schriftliche Rückmeldung zu den zugesandten Suchstrings (vom Nutzer am 01.12.2026 mitgeteilt): Überarbeitung nötig; überarbeitete Version mit Trefferzahl je Datenbank und Abfragedatum zusenden |
| Nächster Betreuertermin | noch nicht angegeben |
| Seitenbudget laut Kapitelgerüst | ca. 40 Seiten ohne Anhang (4, 7, 6, 6, 9, 6, 2); „40 oder so“ ist eine Angabe des Nutzers vom 19.11.2026, keine belegte Lehrstuhlvorgabe |
| Phase | Literaturanalyse (FF1) beginnt; Kapitel sind Gerüste ohne Text |

## Entscheidungen

| Datum | Entscheidung | Quelle |
|---|---|---|
| 06.11.2026 | Fokus auf fehlende Merkmalswerte; Fehlraten 0, 10, 30, 50 %; Training, Validierung und Test separat und unabhängig mit derselben Zielfehlrate maskiert | Abschlussabgleich |
| 06.11.2026 | Kern: interne Verarbeitung gegen Median-Imputation; Median mit Missing-Indikatoren als Zusatzanalyse | Abschlussabgleich |
| 09.11.2026 | Technischer Pilot auf WDBC abgeschlossen; Checkpoint `tabpfn-v3.5-20260909.safetensors` mit SHA256 dokumentiert | Pilotprotokoll |
| 13.11.2026 | Nach Betreuergespräch: Titel und Forschungsfragen auf Ebene der Modellansätze formuliert; TabPFN-3.5 und LightGBM sind austauschbare Vertreter | Commits `be17761`, `24e045e` |
| 13.11.2026 | Fehlmechanismus ist Versuchsfaktor; MCAR als Referenz, MAR und MNAR vorgesehen, Umfang wird nach der Literaturanalyse festgelegt | Exposé |
| 19.11.2026 | MCAR, MAR und MNAR gehen alle in den Hauptversuch ein („auf jeden Fall“); offen ist nur noch der Umfang je Mechanismus, der sich nach dem Arbeitsaufwand richtet. Die Variante „nur MCAR“ ist damit verworfen | Nutzer, PC |
| 19.11.2026 | FF1 und FF2 bleiben im Wortlaut unverändert. Dass FF2 den Fehlmechanismus nicht nennt, ist gewollt (Spielraum); auch der Titel nennt keinen Mechanismus | Nutzer, PC |
| 19.11.2026 | Statistische Tests nur, wenn der Betreuer sie verlangt; sonst deskriptive Auswertung | Nutzer, PC |
| 19.11.2026 | Ältere Begleitdokumente (`notizen.md`, Exposé-Evaluationen, Verbesserungstipps, Cooper-Notiz, Gesprächscheckliste) bewusst gelöscht; sie gelten nicht mehr | Nutzer, PC |
| 23.11.2026 | Neue Literaturrecherche von Grund auf dokumentieren; vorhandene Literatur bleibt Bestand und wird nach denselben Kriterien geprüft oder mit getrennt dokumentiertem Fundweg ergänzt. Suchprotokoll am 25.11. entsprechend angepasst | Nutzer, PC |
| 27.11.2026 | Rückmeldung aus dem Betreuungsgespräch laut Nutzer: mehr Datenbanken nutzen, Suchbegriffe stärker mit AND/OR bündeln und möglicherweise weitere Datenqualitätsmerkmale bei TabPFN berücksichtigen; Suchstring am Montag, 30.11., zusenden. Konkrete zusätzliche Datenbanken sind noch nicht genannt. Nutzer nennt „noisy data“ und „data quality“ als Anhaltspunkte und möchte voraussichtlich den Arbeitsfokus auf fehlende Werte beibehalten; breitere Recherche zur Einordnung und Abgrenzung. Forschungsfragen und Versuchsdesign unverändert | Nutzer, Rechner nicht angegeben |
| 01.12.2026 | Schriftliche Rückmeldung des Betreuers zu den Suchstrings (vom Nutzer mitgeteilt): Umfang zu gering; Block für fehlende Werte in beiden Strings gleich; MCAR aufnehmen; Modellblöcke mit AND statt OR verknüpfen; DBLP aufnehmen, Google Scholar nur ergänzend; Suchzeitraum und Umgang mit grauer Literatur angeben; Strings anwenden und Trefferzahl je Datenbank mit Abfragedatum zusenden; danach Vorwärts- und Rückwärtssuche; alte Einzelsuchen als kurze Vorrecherche beschreiben | Betreuer über Nutzer, PC |
| 01.12.2026 | Hauptsuche: AND-Kernsuche (TFM AND GB AND fehlende Werte) plus je ein Einzelstrang für TFM und GB; Zeitraum TFM-Strang und Kernsuche ab 2021 (PFN-Preprint Dezember 2021), GB-Strang ab 2016 (XGBoost als früheste Bibliothek in Block B), jeweils bis Abfragedatum. Begriffe zur weiteren Datenqualität (outliers, noisy data, corruption) nicht in Block C, sondern als eigener Block D, der mit OR an C angehängt wird; jede Suche wird ohne und mit D ausgewiesen, der Betreuer wird gefragt, ob das sinnvoll ist. Vorschlag, vom Betreuer noch nicht bestätigt. Einzelheiten im Suchprotokoll, Abschnitt 3.0a | Nutzer, PC |
| 20.11.2026 | Zitierstil IEEE nach den Lehrstuhlfolien; `main.tex` von `style=lncs` auf `style=ieee` umgestellt (Abweichung von der Lehrstuhlvorlage, vom Nutzer entschieden) | Nutzer, Laptop |
| 20.11.2026 | Rechenläufe des Hauptversuchs nur am PC; Laptop für Recherche, Schreiben und kurze Tests | Nutzer, Laptop |
| 20.11.2026 | Literaturanalyse: zuerst alle relevanten Arbeiten breit sammeln und jede Suche protokollieren, dann anhand der Ein- und Ausschlusskriterien reduzieren; die Konzeptmatrix bleibt, weil das Exposé sie zusagt | Nutzer, Laptop |
| Exposé | Primäre Metrik Balanced Accuracy, ergänzend Log-Loss; Zielgröße ist die Veränderung des gepaarten Abstands Δ − Δ₀ gegenüber der vollständigen Referenz | Exposé |
| Exposé | LightGBM wird nur auf der vollständigen Referenz abgestimmt und bleibt konstant; Sensitivitätsanalyse mit erneuter Abstimmung bei 50 %; TabPFN-3.5 mit Standardkonfiguration | Exposé |
| Exposé | Identische Merkmalsvektoren bleiben als Gruppe in einer Partition; nur binäre Klassifikation; vier numerische Hauptkandidaten, Credit-G als Reserve | Exposé |

## Offene Entscheidungen

Laut Exposé vor dem Hauptversuch festzulegen:

- endgültige Datensatzauswahl
- konkrete MAR- und MNAR-Regeln und ihr Umfang im Hauptversuch
- Splitanteile und Zahl der Wiederholungen (Splits und Maskierungsdurchläufe)
- Suchraum, Optimierungsmetrik und Budget der LightGBM-Abstimmung
- Aggregation der gepaarten Differenzen
- Regel für vollständig maskierte Trainingsspalten
- Fixierung von Paketversionen, Modellkonfiguration, Checkpoint und Seeds

Vom Nutzer zu entscheiden (Vorschläge vom 19.11.2026, PC, noch unbeantwortet):

- Kapitel 2 straffen: 2.2 und 2.3 zusammenlegen, 2.7 (Metriken) nach 4.7
  verschieben; sieben Unterkapitel auf rund sieben Seiten sind kleinteilig.
- Indikator-Behandlung einheitlich als Zusatzanalyse führen. Die Gliederung
  nennt sie so, die Abgrenzungstabelle im Exposé zählt sie als dritte volle
  Behandlung.
- Der Absatz zur Bedeutung von „Eignung“ (Leistung und Robustheit, nicht Kosten
  oder Laufzeit) steht nur noch in `Gliederung.tex`, nicht mehr im Exposé; für
  Kapitel 1.3 vormerken.
- Exposé als abgeschlossen behandeln und nur noch Gliederung und Kapitel pflegen.

Mit dem Betreuer zu klären:

- Datenbanken: Der Betreuer verlangt DBLP und Google Scholar nur ergänzend
  (Rückmeldung, mitgeteilt am 01.12.2026). Vorgeschlagen sind außerdem arXiv,
  IEEE Xplore, ACM Digital Library, Web of Science, EBSCO und AISeL; seine
  Bestätigung dieser Liste steht aus. Scopus ist derzeit nicht zugänglich.
  Das Exposé nennt nur Google Scholar, arXiv und Zitationssuche; nach der
  Bestätigung beide Dokumente angleichen.
- Suchzeitraum (TFM ab 2021, GB ab 2016), Umgang mit grauer Literatur und die
  Erweiterung der Suchen um Block D zur weiteren Datenqualität:
  Vorschläge im Suchprotokoll, Abschnitt 3.0a.

## Stand der Arbeitspakete

### Literaturanalyse (FF1)

- Stand 01.12.2026 (PC): Der Betreuer hält die zugesandten Suchstrings für
  nicht ausreichend. Die überarbeitete Hauptsuche (drei Blöcke, Suchen H1 bis
  H3, Zeitraum, graue Literatur, Datenbanken) steht als Vorschlag im
  [Suchprotokoll](literature/notes/Suchprotokoll.md), Abschnitte 3.0a und 4.
  DBLP ist am 01.12.2026 gezählt und an Bildschirmfotos der Ergebnisseiten
  geprüft (Suchprotokoll Abschnitt 7.3: H1 0, H2 0, H3 18; mit Block D 0, 4
  und 35). arXiv ist am 02.12.2026 gezählt (Abschnitt 7.4: H1 5, H2 36, H3
  174; mit Block D 8, 69 und 462; Eingabe mit OR innerhalb einer Suchzeile
  nicht an der arXiv-Hilfe geprüft, Gegenprobe mit bekannten Arbeiten offen).
  IEEE Xplore ist am 02.12.2026 gezählt (Abschnitt 7.5: H1 8, H2 10, H3
  2 732; mit Block D 15, 24 und 6 696; Umgang mit der Menge bei H3 offen).
  Die ACM Digital Library ist am 02.12.2026 gezählt (Abschnitt 7.6: H1 0,
  H2 1, H3 60; mit Block D 0, 2 und 145; nur Titel und Abstract, nur
  Full-Text Collection). Web of Science ist am 02.12.2026 gezählt (Abschnitt
  7.7: H1 11, H2 22, H3 1 374; mit Block D 17, 47 und 3 759). EBSCOhost
  (nur Business Source Complete) ist am 02.12.2026 gezählt (Abschnitt 7.8:
  H1 0, H2 0, H3 72; mit Block D 0, 0 und 230). AISeL ist am 02.12.2026
  gezählt (Abschnitt 7.9: H1 2, H2 3, H3 165; mit Block D 2, 3 und 317;
  „All Fields“ einschließlich Volltext). Damit sind alle sieben Datenbanken
  gezählt (Übersicht in Abschnitt 7.10); gesichtet ist noch nichts. Offen
  sind der Umgang mit den großen Treffermengen von H3, die Rolle von Block D
  und die unterschiedlichen Suchfelder. Die Eingaben aller Suchen stehen im
  Wortlaut in
  [Suchstrings_Hauptsuche.md](literature/notes/Suchstrings_Hauptsuche.md)
  (für DBLP im Suchprotokoll, Abschnitt 7.3); sie sind vom Nutzer
  zusammengestellt und nicht mit dem Suchverlauf der Datenbanken abgeglichen. Bei
  ACM H2 ohne Block D widersprechen sich zwei Angaben des Nutzers (0 und 1).
  Der Zotero-Ordner zu DBLP bleibt laut Nutzer als Rohdatenablage bestehen; die
  dort zunächst fehlenden acht Treffer hat er nachgetragen (37 Einträge, ein
  Eintrag noch ohne bibliografische Angaben; Suchprotokoll, Abschnitt 7.3).
  Die Einzelsuchen vom 25.11. gelten als explorative Vorrecherche.
- Stand 30.11.2026: Die erste Suchrunde in Google Scholar, arXiv und IEEE
  Xplore ist dokumentiert; nach dem Betreuungsgespräch soll ein gebündelter
  Suchstring für Montag vorbereitet werden. Suchbegriffe wurden anhand
  ausgewählter lokaler Ausgangsarbeiten geprüft; drei datenbankunabhängige,
  noch nicht getestete Diskussionsentwürfe stehen im Suchprotokoll,
  Abschnitt 3.0. Einzelangaben,
  Trefferlisten, Überschneidungen und ungeklärten Angaben stehen im
  [Suchprotokoll](literature/notes/Suchprotokoll.md), Abschnitt 7.
  Insbesondere sind bei arXiv S1a der Sichtungsbereich und bei IEEE S1a
  Suchfeld und Bedeutung der Jahresanzeige offen.
- Vorläufiger DOI-/Titelabgleich der 15 lokalen RIS-Exporte durchgeführt;
  Einzelheiten und Grenzen im Suchprotokoll, Abschnitt 7.2. Der Nutzer meldet
  am 25.11. die Zusammenführung der angezeigten Zotero-Dubletten; Anzahl und
  einzelne Gruppen sind nicht dokumentiert. Die RIS-Dateien sind unveränderte
  Momentaufnahmen. Fassungsfragen, systematische Auswahl und Volltextprüfung
  sowie Rückwärts-/Vorwärtssuche und Auswahlzahlen bleiben offen.
  Die Suche ist kein Vollständigkeitsnachweis.
- Scopus blieb trotz VPN auf Preview; das
  [DBIS der Uni Regensburg](https://dbis.ur.de/UBR/resources/3636) meldet
  derzeit keinen Zugriff. IEEE Xplore ist laut
  [DBIS](https://dbis.ur.de/UBR/resources/2172) für die Uni lizenziert.
  Vorhaben bis 27.11.: neben Google Scholar zwei weitere Datenbanken
  durchsuchen und den Umfang dem Betreuer zeigen. Auswahl und Umfang sowie
  den arXiv-Ablauf mit ihm besprechen. Die 5–10 Kernpaper der Lehrstuhlfolien
  werden als Gesamtzahl nach Volltextprüfung verstanden (Lesart, beim
  Betreuer bestätigen).
- Zotero-Austausch: Der Nutzer exportiert die tatsächlich erfassten Treffer
  einer Suche als RIS nach `literature/recherche/exporte/` und teilt die
  Suchangaben im Chat mit; die Assistenz kann damit das Such-Log ergänzen.
  RIS-Dateien sind gitignoriert und bleiben lokal; fehlende Sichtungs- oder
  Auswahlzahlen dürfen nicht aus den Metadaten erfunden werden.
- Konzeptmatrix: 9 Arbeiten, alle mit Status „vorbefüllt, am Volltext prüfen“,
  21 Zellen mit `?`. In der Matrix fehlen aus der Startmenge der
  TabPFN-2.5-Bericht und Ke et al. (2017).
- Lokal fehlt TabImpute in der Fassung arXiv v6; für Ke et al. (2017) und Rubin
  (1976) liegt kein PDF vor.
- Perez-Lebel et al. (arXiv 2202.10580v1, Author Accepted Manuscript) liegt nur
  am PC unter `literature/07_Missing_Data_und_Imputation/` und ist in
  `.gitignore` ausgenommen, weil arXiv dafür keine Weitergabelizenz ausweist.
  Am Laptop bei Bedarf selbst herunterladen.
- Die frühere Kandidatenliste wurde am 23.11.2026 (PC) aus dem Suchprotokoll
  entfernt: Die dort genannten eigenständigen Arbeiten waren weder lokal
  vorhanden noch im Exposé oder auf dem sichtbaren Zotero-Screenshot enthalten.
  Neue Kandidaten werden bei der Recherche dokumentiert.
- In `references.bib` vorhanden, aber nirgends zitiert:
  `cooper_organizing_1988`, `page_prisma_2021` (vermutlich für Kapitel 3.1),
  `hu_noise_2026`, `liu_repeated_2026`, `zhao_alignment_2026` (früherer Zuschnitt).

### Experiment (FF2)

- Vorhanden sind der Pilot `experiments/pilot_tabpfn_wdbc.py`, der Ladetest
  und die Laufzeitskripte `laufzeit_spambase.py` und `laufzeit_diagnose.py`
  (mit Gruppensplit und allen drei Behandlungen, aber nur MCAR und ein Split).
  Code für den Hauptversuch (Splits mit Gruppen, Maskierung je
  Fehlmechanismus, Pipelines, Abstimmung, Ergebnisablage) existiert noch nicht.
- Rechenzeit: Im Pilot brauchte TabPFN-3.5 auf der CPU 68 bis 114 Sekunden je
  Bedingung bei 569 Fällen. Der PC hat eine GPU (RTX 5070 Ti, 16 GB); dort
  braucht derselbe Pilot etwa 0,3 Sekunden je Bedingung nach dem Laden des
  Modells, bei identischen Metriken und identischem Checkpoint (Pilotprotokoll,
  Abschnitt „Wiederholung am PC mit GPU“). Auf WDBC ist Rechenzeit damit kein
  Engpass. Spambase (4 601 Fälle) am 23.11.2026 gemessen (Pilotprotokoll,
  Abschnitt „Laufzeittest auf Spambase“): 15 bis 46 Sekunden je
  TabPFN-Bedingung, hochgerechnet etwa 13 Minuten je Wiederholung mit drei
  Fehlmechanismen, also rund 4,3 Stunden für 20 Wiederholungen. Diese grobe
  Hochrechnung betrifft nur Spambase und setzt voraus, dass MAR und MNAR
  ähnlich lange wie MCAR dauern; Tuning und andere Datensätze fehlen.
  Im Test half `memory_saving_mode=True`; bei `auto` waren zwei Läufe mit
  hoher GPU-Speicherauslastung sehr langsam und wurden abgebrochen. Die
  vollständige Hauptversuchspipeline und MAR/MNAR sind noch nicht getestet.
- `requirements.txt` enthält Versionsbereiche und kein `torch`; eine exakte
  Sperre fehlt noch. PC und Laptop haben verschiedene torch-Versionen (siehe
  Umgebung). Für den Hauptversuch zählt die PC-Umgebung.
- Hinweise aus der Exposé-Evaluation vom 15.11.2026 für das Design. Die Datei
  ist gelöscht; die Punkte wurden am PC aus ihr gelesen und sind nicht erneut
  nachgeprüft. Die Zahlen stammen aus einem Kurzcheck nur mit LightGBM und sind
  keine Ergebnisse:
  - Kein Kriterium, ab wann eine Veränderung des Abstands zählt. Die Streuung
    zwischen Splits wurde auf 0,01 bis 0,03 Balanced Accuracy geschätzt;
    vorgeschlagen war eine vorab festgelegte kleinste relevante Veränderung
    (z. B. 0,01) mit Intervallen über die Wiederholungen.
  - Unter MCAR unterschieden sich interne Verarbeitung und Median bei LightGBM
    kaum; unter einer informativen Maskenregel entstand ein Effekt, je
    Datensatz sehr unterschiedlich.
  - Auf Spambase und QSAR ist ein großer Teil der Zellen gleich dem
    Spaltenmedian; nominell gleiche Fehlraten bedeuten dann je Datensatz
    unterschiedlich viel Informationsverlust unter Median-Imputation.
  - Ionosphere, WDBC und QSAR kommen laut der Evaluation in der
    TabPFN-Originalarbeit vor (Tabellen 7 und 8); vor Verwendung am Volltext
    prüfen, gehört in die Limitationen.
  - Offen: Rolle der Validierungsdaten für TabPFN, verschachtelte statt
    unabhängiger Masken je Fehlrate, zweites Gradient-Boosting-Verfahren, bei
    MAR und MNAR keine direkte Abhängigkeit der Maske vom Klassenlabel.

### Schreiben

- `writing/thesis/chapters/` enthält Überschriften und Seitenbudgets, keinen
  Fließtext.
- Mit dem Schreiben wurde noch nicht begonnen; das ist so geplant.
- Deckblattangaben in `main.tex` sind vollständig (PLZ, Ort, Betreuer).

## Betreuungsgespräch am 27. November 2026

Das Gespräch hat laut Nutzer stattgefunden. Für Montag, den 30.11., soll dem
Betreuer ein Suchstring geschickt werden. Gewünscht ist, Begriffe mit AND/OR zu
bündeln statt mit vielen einzelnen Suchstrings zu arbeiten und mehr
Datenbanken zu nutzen; konkrete zusätzliche Datenbanken sind noch offen. Weitere
Datenqualitätsmerkmale neben fehlenden Werten bei TabPFN wurden als mögliche
Erweiterung angesprochen. Welche Merkmale gemeint sind und ob dies nur die
Suche oder auch die Arbeit betrifft, ist noch offen. Weitere Gesprächsergebnisse
nicht unterstellen.

## Vorläufiger Zeitplan bis zur Abgabe

Planungsvorschlag vom 25.11.2026 (PC), abhängig von verfügbarer Arbeitszeit,
Feiertagen und Rückmeldung der Betreuung; Fristen sind interne Meilensteine.
Der detaillierte, noch nicht freigegebene Entwurf steht in
`writing/Zeitplan.tex` und `writing/Zeitplan.pdf`. Die Recherche läuft bereits;
der Zeitplan bleibt ein noch nicht freigegebener Entwurf.

| Zeitraum | Ziel |
|---|---|
| 25.–27.11. | Rechercheablauf und erste Suche vorbereiten; Betreuungsgespräch |
| 28.11.–11.12. | Suchläufe, Screening, Zitationssuche und Volltextprüfung; Konzeptmatrix aufbauen |
| 12.–18.12. | Literatursynthese und erste Rohfassung Kapitel 3; Experimentdetails vorläufig ableiten |
| 19.12.–03.01. | Experimentpipeline und Tests implementieren; Design, Seeds und Umgebung vor Hauptversuch festlegen; Grundlagen/Methodik beginnen |
| 04.–10.01. | End-to-End-Generalprobe und Hauptversuch am PC; Ergebnisse sichern |
| 11.–17.01. | Auswertung, Abbildungen, Ergebniskapitel und Methodikrohfassung |
| 18.–24.01. | Grundlagen und Diskussion; FF1 und FF2 anhand der Befunde bearbeiten |
| 25.01.–01.02. | Einleitung, Fazit, Abstract; vollständige Rohfassung |
| 02.–15.02. | Zwei Wochen Überarbeitung, Quellen- und Formprüfung, Abgabevorbereitung und Puffer |
| 16.02. | Abgabe |

Fragen an den Betreuer:

- Datenbanken: nur Google Scholar und arXiv wie im Exposé oder auch Scopus,
  IEEE Xplore, ACM Digital Library (und AISeL)?
- Zitierstil IEEE laut Folien, obwohl die Vorlage auf LNCS steht?
- Umfang von MAR und MNAR (Varianten aus Punkt 3)?
- Reichen vier Datensätze, wie viele Wiederholungen sind angemessen?
- Sind statistische Tests verlangt, oder reicht eine deskriptive Auswertung mit
  vorab festgelegter Schwelle?
- Erwartetes Verhältnis von Literatur- zu Praxisteil und verbindlicher Umfang?
- Form der Angabe der KI-Nutzung im Anhang?

## Nächste Schritte

1. Die überarbeitete Suchstrategie mit den Trefferzahlen aller sieben
   Datenbanken (`writing/Suchstrings.tex`) fertigstellen und an den Betreuer
   schicken. Vorher nach Möglichkeit die offenen Gegenproben machen
   (Suchprotokoll, Abschnitte 7.4 und 7.5). Seine Antwort zu Block D, zu den
   großen Treffermengen von H3, zu Google Scholar und zur grauen Literatur
   abwarten, erst dann sichten.
   Forschungsfragen und Versuchsdesign nicht ohne Rücksprache ändern.
2. Suchläufe und Auswahl dokumentieren; Dubletten prüfen und Kandidaten sichten.
3. Die neun Matrixzeilen am Volltext prüfen, `?` auflösen, Status fortschreiben;
   TabPFN-2.5-Bericht und Ke et al. ergänzen.
4. Rückwärts- und Vorwärtssuche zu den Kernarbeiten, Kandidaten prüfen.
5. Aus der Synthese MAR- und MNAR-Regeln ableiten und die offenen
   Designentscheidungen festlegen.
6. Parallel zur Recherche das Gerüst des Hauptversuchs planen; der
   Spambase-Laufzeittest ist erledigt, der vollständige Versuch bleibt offen.

## Umgebung

| Rechner | Stand |
|---|---|
| Laptop | Python 3.12 mit `.venv` wie im Pilot (tabpfn 9.2.0, lightgbm 4.7.0, torch 2.15.0 nur CPU); Checkpoint und Zugang vorhanden; MiKTeX 25.12, Pakete der Lehrstuhlvorlage am 20.11.2026 nachinstalliert, `build.ps1` läuft durch (12 Seiten) |
| PC | GPU: NVIDIA GeForce RTX 5070 Ti, 16 GB, Treiber 610.88. Python 3.12.10 mit `.venv`: torch 2.11.0+cu128 (CUDA 12.8, GPU wird erkannt), tabpfn 9.2.0, lightgbm 4.7.0, numpy 2.5.3, pandas 3.0.6, scikit-learn 1.9.1, scipy 1.18.1. TabPFN wählt das Gerät automatisch (`device='auto'`). Checkpoint `tabpfn-v3.5-20260909.safetensors` unter `%APPDATA%\tabpfn\` mit derselben SHA256 wie im Pilotprotokoll; Zugang eingerichtet. MiKTeX 25.12, `biblatex-ieee` vorhanden, `build.ps1` läuft durch (12 Seiten, geprüft am 23.11.2026). `latexmk` funktioniert nicht (kein Perl), deshalb `build.ps1`. Repository liegt in einem OneDrive-Ordner |

Hinweise zur Umgebung:

- Der Browser-Login von `tabpfn` bricht unter Windows ab (`WinError 10038`).
  Der Token wurde am 19.11.2026 von Hand in `~/.cache/tabpfn/auth_token`
  abgelegt. Er stand dabei im Klartext im Chat; im Prior-Labs-Konto erneuern,
  falls noch nicht geschehen.
- Am PC wurde torch über den CUDA-Index installiert (siehe README), am Laptop
  von PyPI. Die Versionen unterscheiden sich deshalb (2.11.0+cu128 gegenüber
  2.15.0). Solange nur am PC gerechnet wird, ist das unkritisch; für den
  Hauptversuch die PC-Versionen exakt festhalten.

## KI-Nutzung (für den Anhang)

Der Lehrstuhl verlangt, die Nutzung von KI-Tools im Anhang anzugeben.

| Datum | Werkzeug | Wofür |
|---|---|---|
| 19.11.2026 | GitHub Copilot in VS Code (PC) | Bestandsaufnahme des Repositorys und Startplan; Thesis-Gerüst aus der Lehrstuhlvorlage mit Kapiteldateien und `build.ps1`; Vorlagen für Suchprotokoll und Konzeptmatrix (Matrixzeilen aus Exposé und Abschlussabgleich vorbefüllt, nicht am Volltext geprüft); Einrichtung der GPU-Umgebung und des TabPFN-Zugangs; Download der arXiv-Fassung von Perez-Lebel et al.; kein Text der Arbeit erzeugt |
| 20.11.2026 | GitHub Copilot in VS Code (PC) | Commit und Push des Stands |
| 20.11.2026 | GitHub Copilot in VS Code | Durchsicht des Repositorys, Einrichtung von Arbeitsanweisungen und Projektstand, Reparatur der LaTeX-Umgebung am Laptop, Umstellung des Zitierstils auf IEEE; kein Text der Arbeit erzeugt |
| 21.11.2026 | GitHub Copilot in VS Code | Vorschlag für die Vorbereitung des Betreuertermins am 25.11.2026 (Prioritäten, Fragenliste) |
| 23.11.2026 | GitHub Copilot in VS Code (PC) | Durchsicht der Laptop-Änderungen, Ergänzung des Projektstands um den PC-Stand, Wiederholung des Piloten auf der GPU, Laufzeittest auf Spambase mit Skripten und Diagnose des Speicherproblems |
| 25.11.2026 | GitHub Copilot in VS Code (PC) | Entwurf eines detaillierten Zeit- und Arbeitsplans als bearbeitbare LaTeX-Datei und PDF; keine Literaturrecherche durchgeführt |
| 25.11.2026 | GitHub Copilot in VS Code (PC) | Suchprotokoll um konkrete Suchanfragen und Grundlagenweg ergänzt; RIS-Export der vom Nutzer durchgeführten Suche S1a ausgelesen und ins Such-Log eingetragen; Suche, Sichtung und Auswahl durch den Nutzer |
| 25.11.2026 | GitHub Copilot in VS Code (PC) | RIS-Exporte der vom Nutzer durchgeführten Google-Scholar-Suchen S1b und S1c ausgewertet, Such-Log und Trefferlisten ergänzt; Suche und Sichtung durch den Nutzer |
| 25.11.2026 | GitHub Copilot in VS Code (PC) | RIS-Export der vom Nutzer durchgeführten Google-Scholar-Suche S2a ausgewertet, Such-Log und Trefferliste ergänzt; Suche und Sichtung durch den Nutzer |
| 25.11.2026 | GitHub Copilot in VS Code (PC) | RIS-Export der vom Nutzer durchgeführten Google-Scholar-Suche S3a ausgewertet, Such-Log und Trefferliste ergänzt; Suche und Sichtung durch den Nutzer |
| 25.11.2026 | GitHub Copilot in VS Code (PC) | Explorative Google-Scholar-Suche S3b nach Nutzerangabe als durchgeführt, aber ohne passende Auswahl protokolliert; fehlende Suchdetails ausdrücklich offengelassen |
| 25.11.2026 | GitHub Copilot in VS Code (PC) | RIS-Export der vom Nutzer durchgeführten Google-Scholar-Suche S4a ausgewertet, tatsächliche Suchanfrage und Trefferliste im Suchprotokoll dokumentiert; Screening offen |
| 25.11.2026 | GitHub Copilot in VS Code (PC) | RIS-Export der vom Nutzer durchgeführten arXiv-Suche S1a mit vorhandenen Scholar-Exporten abgeglichen und protokolliert; fehlende Suchdetails offengelassen |
| 25.11.2026 | GitHub Copilot in VS Code (PC) | Weitere arXiv-Suchläufe und IEEE-S1a anhand von Nutzerangaben und Exporten dokumentiert, Abstracts vorläufig eingeordnet, Zotero-/RIS-Ablage organisiert, Datenbankzugang und Suchoberflächen erläutert; Suchprotokoll und Projektstand gestrafft. Suche und Auswahl durch den Nutzer; Volltextprüfung offen |
| 25.11.2026 | GitHub Copilot in VS Code (PC) | Weitere IEEE-Exporte und Sichtungsangaben dokumentiert, Abstracts vorläufig eingeordnet, ergänzende Suchläufe vorgeschlagen und eine bearbeitbare Gesprächsunterlage mit PDF für den Betreuungstermin erstellt |
| 25.11.2026 | GitHub Copilot in VS Code (PC) | Auf Nutzerwunsch die erste Suchrunde als vorläufig beendet dokumentiert, lokale RIS-Exporte anhand von DOI und Titeln auf Überschneidungen geprüft und die Gesprächsunterlage aktualisiert; keine Zotero-Einträge gelöscht oder zusammengeführt |
| 30.11.2026 | GitHub Copilot in VS Code (Rechner nicht angegeben) | Suchbegriffe anhand von Titel und Abstract ausgewählter lokaler Ausgangsarbeiten mit Fundstellen abgeglichen und Entwürfe für die Rücksprache überarbeitet; keine Datenbanksuche durchgeführt |
| 26.11.2026 | GitHub Copilot in VS Code (PC) | Gesprächsunterlage für den Betreuungstermin redaktionell in die Ich-Form überarbeitet; kein Kapiteltext erstellt. Die Änderung liegt nur in einem lokalen Git-Stash am PC |
| 01.12.2026 | GitHub Copilot in VS Code (PC) | Rückmeldung des Betreuers zu den Suchstrings ausgewertet; überarbeitete Hauptsuche (Blöcke, Kombinationen, Zeitraum, graue Literatur, Datenbanken) als Vorschlag ins Suchprotokoll eingetragen und Antwortentwurf an den Betreuer formuliert, auch als `writing/Suchstrings.tex` mit Platzhaltern für Trefferzahlen und Abfragedaten. Früheste arXiv-Einträge zu den Begriffen aus Block A und das Einreichungsdatum von XGBoost über die arXiv-API geprüft; Regeln zu grauer Literatur an den Lehrstuhlfolien geprüft; DBLP-Syntax erläutert und die vom Nutzer durchgeführte DBLP-Trefferzählung dokumentiert. Entscheidungen, Suche und Zählung durch den Nutzer |
| 02.12.2026 | GitHub Copilot in VS Code (PC) | DBLP-Zählung anhand von Bildschirmfotos der Ergebnisseiten nachgerechnet und mit dem Zotero-Ordner abgeglichen; DBLP-Umsetzung in `writing/Suchstrings.tex` als Tabelle dargestellt; Eingabe in die erweiterte arXiv-Suche erläutert und die vom Nutzer durchgeführte arXiv-Trefferzählung dokumentiert und gegen die Vorrecherche auf Plausibilität geprüft; ebenso die Trefferzählungen des Nutzers in IEEE Xplore, ACM Digital Library, Web of Science, EBSCOhost und AISeL dokumentiert und in die Übersicht eingetragen; `writing/Suchstrings.tex` auf den Inhalt beschränkt (Fragen herausgenommen, Umsetzung je Datenbank als Tabelle) und Antwortmail an den Betreuer mit Fragen und Anmerkungen entworfen. Suche und Zählung durch den Nutzer |

Frühere Nutzung (Recherche, Exposé, Pilotcode) bitte nachtragen.

## Weiterhin offen aus der Übergabe

Der PC-Chat vom 19. und 20.11.2026 ist oben eingearbeitet. Nicht darin
enthalten und nur vom Nutzer zu ergänzen:

- Entscheidungen und Begründungen aus dem Betreuergespräch (eingearbeitet mit
  den Commits vom 13.11.2026), die nicht im Exposé stehen. Die Ergebnisnotiz in
  `notizen.md` war leer, die Datei ist gelöscht.
- verbindliche Vorgaben zu Umfang und Abgabeform
