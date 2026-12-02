# Suchprotokoll zur Literaturanalyse (FF1)

Arbeitsdokument für Kapitel 3.1 und Anhang A. Jede Suche wird am selben Tag
eingetragen, auch wenn sie nichts Neues bringt. Die ausgewerteten Arbeiten
stehen in der [Konzeptmatrix](./Konzeptmatrix.csv).

## 1. Ziel und Reviewtyp

FF1: Welche Befunde und Grenzen berichtet die aktuelle Literatur zur
Klassifikation auf tabellarischen Daten mit fehlenden Merkmalswerten bei
Tabular Foundation Models und Gradient Boosting, und welcher empirische
Untersuchungsbedarf ergibt sich daraus?

Einordnung nach Cooper (Vorschlag, im Methodenteil begründen):

| Merkmal | Ausprägung |
|---|---|
| Fokus | Forschungsergebnisse und Evaluationsmethoden |
| Ziel | Integration der Befunde, Identifikation des offenen Untersuchungsbedarfs |
| Perspektive | neutral |
| Abdeckung | repräsentativ und auf zentrale Arbeiten gerichtet, nicht erschöpfend |
| Organisation | konzeptuell (Konzeptmatrix nach Webster und Watson) |
| Zielgruppe | Fachpublikum |

## 2. Vorgehen

Die Literaturrecherche wird neu durchgeführt und ab dem ersten Suchlauf
dokumentiert. Der bereits vorhandene Bestand aus Themenfindung und Exposé
(Abschnitt 6) bleibt erhalten, ist aber kein Ergebnis dieser Suche. Er wird
nicht automatisch in die Synthese aufgenommen.

Die **FF1-Suche** und die gezielte Ergänzung von **Grundlagen und Kontext**
werden getrennt dokumentiert (Abschnitte 7–10 bzw. 8a). Grundlagenquellen
können auch für FF1 relevant sein, wenn sie die Kriterien erfüllen. Vorhandene
Arbeiten dürfen für den Hintergrund genutzt werden; ihren früheren Fundweg
nicht als neue Datenbanksuche ausgeben. Konkrete Aussagen am Volltext prüfen.

1. **Datenbanksuche:** Suchstrings aus Abschnitt 3 an die jeweilige Datenbank
   anpassen; Datum, genaue Eingabe, Filter, Treffer und gesichteten Bereich
   in Abschnitt 7 festhalten.
2. **Auswahl:** Treffer erfassen, Dubletten prüfen und Titel und Abstracts
   anhand der Auswahlkriterien sichten; relevante oder unklare Volltexte prüfen.
3. **Zitationssuche:** Literaturverzeichnisse einschlägiger Arbeiten
   rückwärts und zitierende Arbeiten vorwärts durchsuchen; Ausgangsarbeit,
   gesichteten Bereich und neue Kandidaten in Abschnitt 8 dokumentieren.
4. **Bestand abgleichen:** Bereits vorhandene Arbeiten nach denselben Kriterien
   prüfen. Werden sie bei einer Suche oder Zitationssuche gefunden, den
   tatsächlichen Fundweg festhalten. Gezielt ergänzte Arbeiten getrennt als
   solche dokumentieren; Grundlagen und Kontext separat einordnen.
5. **Synthese:** Ausgewählte Arbeiten anhand der Volltexte und Fundstellen in
   die Konzeptmatrix eintragen. Vorbefüllte Angaben bleiben ungeprüft, bis sie
   am Volltext bestätigt wurden.
6. **Abbruch:** Nach den vereinbarten Suchläufen und einer weiteren
   dokumentierten Zitationsrunde ohne neue relevante Arbeiten kann die Suche
   vorläufig abgeschlossen werden. Das ist kein Vollständigkeitsnachweis.

## 3. Suchbegriffe und konkrete Suchläufe

**Rückmeldung vom 27.11.2026 (Nutzer, Rechner nicht angegeben):** Für den
Betreuer bis Montag, 30.11., einen gebündelten Suchstring mit AND/OR
vorbereiten und mehr Datenbanken nutzen; konkrete zusätzliche Datenbanken sind
noch offen. Der Nutzer nennt „noisy data“ und „data quality“ als mögliche
Anhaltspunkte für eine breitere Recherche zur Einordnung und Abgrenzung.
Der Fokus der Arbeit soll voraussichtlich auf fehlenden Merkmalswerten bleiben;
Forschungsfragen und Versuchsdesign sind unverändert. Historische Suchläufe
bleiben unverändert dokumentiert.

**Erster Diskussionsentwurf vom 27.11., nicht durchgeführt oder freigegeben:**

```text
("TabPFN" OR "tabular foundation model" OR "tabular foundation models")
AND
("missing values" OR "missing data" OR "missingness" OR "imputation"
 OR "data quality" OR "noisy data" OR "noise")
```

Die Begriffe zu Datenqualität und Rauschen sind keine Synonyme für fehlende
Werte; entsprechende Treffer werden zunächst als möglicher Kontext getrennt
geprüft. Der Entwurf ist an die jeweilige Datenbank und deren Suchfelder
anzupassen; seine Treffermenge und Syntax sind noch nicht getestet.

### 3.0 Abgleich der Suchbegriffe mit Ausgangsarbeiten

Stand 30.11.2026 (Rechner nicht angegeben): Titel und Abstracts ausgewählter
lokal vorliegender Ausgangsarbeiten wurden zur Begriffsfindung überprüft.
Das ist kein Test der Datenbanksuche und keine vollständige Auswertung der
Arbeiten. Seitenangaben beziehen sich auf die jeweils verlinkte lokale Fassung.

| Ausgangsarbeit und Fundstelle | Begriffe im Titel oder Abstract | Bedeutung für den Suchentwurf |
|---|---|---|
| [Zaimoğlu, S. 1](../07_Missing_Data_und_Imputation/Evaluation_of_TabPFNs_Performance_Consistency_Under_Controlled_MCAR_Conditions_A_Tabular_Classification_Analysis.pdf) | `TabPFN`, `missing values`, `missing data`, `missingness`, `imputation`, `MCAR` | Modell und mehrere Bezeichnungen beziehungsweise Behandlungen stützen den TFM- und Missingness-Block. |
| [Perez-Lebel et al., Author Accepted Manuscript, S. 1](../07_Missing_Data_und_Imputation/Perez-Lebel_2022_Benchmarking_missing-values_arXiv2202.10580v1.pdf) | `gradient-boosted trees`, `missing values`, `imputation`, `benchmark` | Der bisherige GB-Block deckt `gradient-boosted trees` nicht ausdrücklich ab; auch Bindestrichvarianten testen. |
| [Luo et al., TIME, S. 1–2](../07_Missing_Data_und_Imputation/2506.00813v1.pdf) | `TabPFN`, `tabular foundation model`, `missing values`, `missing data` | Stützt den Modellsuchblock; die Eignung der multimodalen Arbeit für FF1 ist getrennt zu prüfen. |
| [TabImpute, ältere anonyme Fassung, S. 1](../07_Missing_Data_und_Imputation/7944_TabImpute_Accurate_and_Fa.pdf) | `TabPFN`, `tabular foundation model`, `missing data`, `imputation`, `missingness` | Stützt den TFM-/Missingness-Block. Es ist nicht die im Exposé genannte Fassung v6; Rekonstruktionsgüte und nachgelagerte Vorhersage getrennt prüfen. |
| [Hollmann et al., TabPFN v1, S. 1](../02_TabPFN_Kernmodelle/3_TabPFN_A.pdf) | `TabPFN`, `Prior-Data Fitted Network`, `boosted trees`, `missing values` | Zeigt weitere Modellbezeichnungen; `missing values` allein kann auch Studien ohne fehlende Eingaben finden, hier „without missing values“. |
| [Hu und Ghelichi, S. 1](../04_Merkmalszahl_und_Selektion/8_Noise%20Immunity.pdf) | `TabPFN`, `tabular foundation models`, `data quality`, `label noise`, `noise` | Möglicher Kontext für die breitere Datenqualitätssuche; Labelrauschen ist nicht gleich fehlenden Merkmalswerten. |

`classification` und `benchmark` sind mögliche Zusatzfilter, aber keine
Synonyme für Modellansätze oder fehlende Werte. Würden sie verpflichtend
verknüpft, könnten passende Arbeiten ohne diese Wörter entfallen. MCAR, MAR
und MNAR sind Fehlmechanismen, keine Synonyme; insbesondere das kurze `MAR`
kann auch anders verwendet werden. Ihre zusätzliche Suche ist bei Bedarf
gezielt zu prüfen. Konkrete Datenbank-Syntax, Suchfelder, Wortformen und
Trefferzahlen bleiben vorläufig ungeprüft.

**Überarbeiteter Diskussionsvorschlag für den Betreuer, nicht durchgeführt:**
Die beiden Kernstränge trennen, um Arbeiten zu einem Modellansatz nicht durch
die Pflicht zur Nennung des anderen auszuschließen. Die Bindestrichvariante
bei `gradient-boosted trees` ist ausdrücklich aufgenommen; wie die jeweilige
Datenbank sie interpretiert, muss getestet werden.

TFM und fehlende Werte:

```text
("TabPFN" OR "tabular foundation model" OR "tabular foundation models"
 OR "prior-data fitted")
AND
("missing values" OR "missing data" OR "missingness"
 OR "incomplete data" OR "imputation")
```

Gradient Boosting und fehlende Werte:

```text
("gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees"
 OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost")
AND
("missing values" OR "missing data" OR "missingness"
 OR "incomplete data" OR "imputation")
```

Weitere Datenqualität als gesonderter Kontext:

```text
("TabPFN" OR "tabular foundation model" OR "tabular foundation models")
AND
("data quality" OR "noisy data" OR "noise" OR "label noise")
```

Die drei Vorschläge sind keine endgültige Auswahl und nicht als durchgeführte
Suchen im Log einzutragen. Bei der Erprobung bekannte Ausgangsarbeiten und
unerwünschte Treffer prüfen, Feldwahl und tatsächliche Eingabe dokumentieren
und Begriffe bei Bedarf begründet anpassen.

### 3.0a Überarbeitete Hauptsuche nach Rückmeldung des Betreuers

Stand 01.12.2026 (PC). Vorschlag, dem Betreuer noch nicht zugesandt und von
ihm nicht bestätigt. Keine der folgenden Suchen ist durchgeführt.

**Rückmeldung des Betreuers (schriftlich, vom Nutzer am 01.12.2026
mitgeteilt).** Zugesandt waren der TFM-String aus Abschnitt 3.0 mit zusätzlich
`"outliers"` und `"corruption"` im zweiten Block, der GB-String aus Abschnitt
3.0, der Hinweis auf eine mögliche OR-Verknüpfung beider Strings und die
Datenbanken Google Scholar, arXiv, IEEE Xplore, ACM DL, Web of Science, EBSCO
und AISeL. Die Rückmeldung:

- Für die Literaturrecherche ist das zu wenig.
- Die zweiten Blöcke unterscheiden sich; `"outliers"` und `"corruption"`
  stehen nur im TFM-String.
- MCAR fehlt.
- Eine OR-Verknüpfung der beiden Strings bringt nichts. Eine AND-Verknüpfung
  findet die Arbeiten, die der eigenen Arbeit am nächsten liegen.
- DBLP aufnehmen; Google Scholar nur ergänzend nutzen, weil die Suche dort
  nicht reproduzierbar ist.
- Es fehlen der Suchzeitraum und der Umgang mit grauer Literatur, die für
  Tabular Foundation Models sehr relevant sein kann.
- Die Suchstrings anwenden und eine überarbeitete Version mit der Zahl der
  Ergebnisse je Datenbank und dem Datum der Abfrage zusenden. Danach folgen
  Vorwärts- und Rückwärtssuche.
- Die alten Einzelsuchen als kurze Vorrecherche beschreiben.

**Entscheidungen des Nutzers vom 01.12.2026 (PC):** AND-Kernsuche plus zwei
Einzelstränge; Untergrenze 2021 für H1 und H2 und 2016 für H3; die Begriffe
zur Datenqualität kommen in einen eigenen Block D, der mit OR an Block C
angehängt wird; jede Suche wird ohne und mit Block D ausgewiesen.

**Suchblöcke.** Block C ist in allen Suchen identisch.

| Block | Begriffe |
|---|---|
| A Modellansatz TFM | `"TabPFN" OR "tabular foundation model" OR "tabular foundation models" OR "prior-data fitted"` |
| B Modellansatz GB | `"gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees" OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost"` |
| C Fehlende Merkmalswerte | `"missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random"` |

Das kurze `"MAR"` kann auch in anderer Bedeutung vorkommen. Beim Anwenden
prüfen, ob es unpassende Treffer erzeugt; eine Streichung im Log begründen.

**Suchen.**

| ID | Kombination | Zweck | Zeitraum |
|---|---|---|---|
| H1 | A AND B AND C | Kernsuche: Arbeiten, die beide Modellansätze und fehlende Merkmalswerte nennen | 2021 bis Abfragedatum |
| H2 | A AND C | Strang Tabular Foundation Models | 2021 bis Abfragedatum |
| H3 | B AND C | Strang Gradient Boosting | 2016 bis Abfragedatum |

Bei gleichen Suchfeldern ist jeder Treffer von H1 auch in H2 und H3
enthalten. H1 wird trotzdem getrennt ausgewiesen, weil es die Arbeiten mit
der größten Nähe zur eigenen Arbeit zeigt. H2 und H3 werden einzeln
durchgeführt, um wichtige Arbeiten nicht zu verpassen: H1 findet nur
Arbeiten, die beide Modellansätze nennen, FF1 fragt aber auch nach Befunden
zu jeweils einem Modellansatz. Für H3 ist eine hohe
Trefferzahl zu erwarten (die IEEE-Ergänzungssuche E2 der Vorrecherche ergab
laut Nutzer 2 525 Treffer). Ob H3 auf Titel, Abstract und Schlagwörter
begrenzt oder anders eingegrenzt wird, ist nach den ersten Trefferzahlen mit
dem Betreuer zu klären und zu begründen.

**Begriffe zur Datenqualität: Block D als Erweiterung (angedacht).** Laut
Nutzer hat der Betreuer im Gespräch am 27.11. Begriffe wie „outliers“,
„noisy data“ und „corruption“ genannt. Sie bezeichnen keine fehlenden
Merkmalswerte und kommen deshalb nicht in Block C, sondern in einen eigenen
Block D, der für beide Modellansätze gleich ist:

| Block | Begriffe |
|---|---|
| D Weitere Datenqualität | `"data quality" OR "noisy data" OR "noise" OR "outliers" OR "corruption"` |

| ID | Ohne Block D | Erweitert um Block D |
|---|---|---|
| H1 | A AND B AND C | A AND B AND (C OR D) |
| H2 | A AND C | A AND (C OR D) |
| H3 | B AND C | B AND (C OR D) |

Block D wird mit OR an Block C angehängt, weil eine zusätzliche
AND-Verknüpfung nur Arbeiten fände, die fehlende Werte und ein weiteres
Datenqualitätsmerkmal zugleich nennen. Jede Suche wird ohne und mit Block D
durchgeführt und getrennt ausgewiesen; die Differenz zeigt, wie viele Treffer
Block D zusätzlich bringt. Für H3 mit Block D ist eine hohe Zahl themenfremder
Treffer zu erwarten. Treffer, die nur über Block D gefunden werden, betreffen
keine fehlenden Merkmalswerte und erfüllen das Einschlusskriterium E1 aus
Abschnitt 5 nicht; ihre Rolle (Einordnung und Abgrenzung oder mehr) ist mit
dem Betreuer zu klären. Ob er Block D so möchte, wird in der Mail gefragt.
Verworfen wurden die Aufnahme der Begriffe in Block C, getrennte
Kontextsuchen (A AND D und so weiter) und das ersatzlose Streichen.

**Zeitraum (Vorschlag, mit dem Betreuer zu bestätigen).** Geprüft am
01.12.2026 über die arXiv-API und an `writing/references.bib`, nicht am
Volltext und nicht in anderen Datenbanken. Die Grenzen gelten jeweils ohne
und mit Block D.

- H1 und H2 ab 2021: Der früheste arXiv-Treffer zu
  `"prior-data fitted"` (alle Felder) ist der PFN-Preprint 2112.10510,
  eingereicht am 20.12.2021 (Eintrag `muller_transformers_2024`). Der erste
  TabPFN-Preprint 2207.01848 folgte am 05.07.2022. Zu
  `"tabular foundation model"` beziehungsweise `"tabular foundation models"`
  liegen die frühesten arXiv-Treffer im Juli 2023. Da H1 den Block A
  verlangt, gilt die Grenze auch dort.
- H3 ab 2016: XGBoost ist die früheste der in Block B genannten
  Bibliotheken (arXiv 1603.02754, eingereicht am 09.03.2016, dort als KDD'16
  vermerkt, DOI 10.1145/2939672.2939785). LightGBM folgte 2017 (Eintrag
  `ke2017lightgbm`). Das Erscheinungsjahr von CatBoost ist nicht geprüft.
  XGBoost hat noch keinen Eintrag in `references.bib`. Ältere Arbeiten zu
  Gradient Boosting werden bei Bedarf als Grundlage gezielt ergänzt
  (Abschnitte 3.3 und 8a).
- Obergrenze ist jeweils das Abfragedatum, das je Datenbank im Log steht.

**Graue Literatur (Vorschlag).** arXiv-Preprints und technische Berichte
werden gesucht und aufgenommen, wenn sie die Kriterien aus Abschnitt 5
erfüllen und keine publizierte Fassung existiert. Sie werden als nicht
begutachtet gekennzeichnet. Existiert eine begutachtete Fassung, wird diese
verwendet. Berichte der Modellentwickler werden getrennt von unabhängigen
Studien eingeordnet. Weitere Regeln ohne Quelle (Softwaredokumentation,
Ausschluss von Abschlussarbeiten, Blogbeiträgen und Foliensätzen) hat der
Nutzer am 01.12.2026 gestrichen.

Grundlage dieser Regeln (geprüft am 01.12.2026 an den PDFs in `Methodik/`):
Die Lehrstuhlfolien „Präsentation wiss Arbeiten“ führen auf Folie 3 („Welche
Literatur?“) Preprints (arXiv) als nicht begutachtet mit dem Zweck „nur wenn
es keine publizierte Fassung gibt“ und Reports als teilweise begutachtet. Die
getrennte Einordnung von Entwicklerberichten ist eine Arbeitsregel dieses
Projekts. Die Beispieltabelle
in „Forschungsmethoden der Wirtschaftsinformatik“, Folie 17, schließt
„Preprints ohne Begutachtung“ aus und begründet ihren Zeitraum mit der ersten
Verwendung des Begriffs im Feld; die Aufnahme von Preprints weicht davon ab
und stützt sich auf den Hinweis des Betreuers, graue Literatur könne für
Tabular Foundation Models sehr relevant sein. Eine methodische Quelle zum
Umgang mit grauer Literatur ist nicht geprüft. Ob die Regeln dem Betreuer
genügen, wird in der Mail gefragt.

**Trefferübersicht (vom Nutzer auszufüllen).** Je Datenbank die tatsächliche
Eingabe, die Suchfelder und den Zeitraumfilter im Such-Log (Abschnitt 7)
festhalten. Nulltreffer ebenfalls eintragen.

| Datenbank | Abfragedatum | Suchfelder | H1 | H1 mit D | H2 | H2 mit D | H3 | H3 mit D |
|---|---|---|---|---|---|---|---|---|
| DBLP | 01.12.2026 | bibliografische Angaben | 0 | 0 | 0 | 4 | 18 | 35 |
| arXiv | 02.12.2026 | All fields | 5 | 8 | 36 | 69 | 174 | 462 |
| IEEE Xplore | 02.12.2026 | All Metadata | 8 | 15 | 10 | 24 | 2 732 | 6 696 |
| ACM Digital Library | 02.12.2026 | Titel und Abstract | 0 | 0 | 1 | 2 | 60 | 145 |
| Web of Science | 02.12.2026 | Topic (TS=), Core Collection | 11 | 17 | 22 | 47 | 1 374 | 3 759 |
| EBSCO | 02.12.2026 | TI, AB, KW; Business Source Complete | 0 | 0 | 0 | 0 | 72 | 230 |
| AISeL | 02.12.2026 | All Fields | 2 | 2 | 3 | 3 | 165 | 317 |

**Einordnung der bisherigen Suchläufe.** Die Einzelsuchen vom 25.11.2026 in
Google Scholar, arXiv und IEEE Xplore (Abschnitte 3.1 bis 3.2 und Such-Log in
Abschnitt 7) gelten als explorative Vorrecherche. Sie bleiben unverändert
dokumentiert und sind kein Teil der Hauptsuche. Wird eine dort gefundene
Arbeit in der Hauptsuche erneut gefunden, zählt der Fund der Hauptsuche.

**Danach:** Rückwärts- und Vorwärtssuche zu den ausgewählten Arbeiten
(Abschnitt 8).

### 3.1 Start in Google Scholar

Jede Zeile ist eine eigene Suchanfrage. Die Beispiele mit Anführungszeichen
sind nicht zwingend identisch mit bereits durchgeführten Anfragen; maßgeblich
für die tatsächlichen Eingaben ist das Such-Log in Abschnitt 7.

| ID | Beispiel für Google Scholar | Zweck |
|---|---|---|
| S1a | `"TabPFN" "missing values"` | Einstieg: TabPFN und fehlende Werte |
| S1b | `"tabular foundation models" "missing data"` | Breiterer Ansatz über TabPFN hinaus |
| S1c | `"TabPFN" "imputation"` | Weitere Arbeiten zur Behandlung fehlender Werte |
| S2a | `"TabPFN" "gradient boosting" "missing values"` | Mögliche direkte Vergleiche |
| S3a | `"gradient boosting" "missing values"` | Fehlende Werte bei Gradient Boosting |
| S4a | `"missing data" "imputation" "classification" "benchmark"` | Vergleichsstudien zu Behandlungen |

S3b wurde explorativ ausprobiert, aber aus dem weiteren Suchplan entfernt;
der Versuch bleibt in Abschnitt 7 dokumentiert. S4a wurde ohne `tabular`
durchgeführt; eine zweite Variante ist ohne konkreten Bedarf nicht vorgesehen.

Für jeden Suchlauf eine Zotero-Untersammlung anlegen und tatsächlich
aufgenommene Treffer zuordnen; ein Eintrag kann mehreren Sammlungen angehören.
Die [RIS-Anleitung](../recherche/exporte/README.md) beschreibt den Export.
Gesichteter Bereich, gespeicherte Treffer und spätere Auswahl sind getrennt
zu erfassen; keine einzelne Anfrage liefert einen vollständigen Grundbestand.

### 3.1a Suchanfragen für IEEE Xplore

Kopiervorlagen für einzelne Suchläufe. Die Suchfelder und Einstellungen sowie
die tatsächlich eingegebene Anfrage je Lauf in Abschnitt 7 festhalten; die
Liste allein belegt keine durchgeführte Suche. Viele AND-Bedingungen können
passende Treffer ausschließen.

**S1a** (bereits durchgeführt)

```text
"TabPFN" AND "missing values"
```

**S1b** (bereits durchgeführt; keine Treffer)

```text
"tabular foundation models" AND "missing data"
```

**S1c** (bereits durchgeführt)

```text
"TabPFN" AND "imputation"
```

**S2a** (RIS-Export vorhanden; genaue Eingabe noch zu bestätigen)

```text
"TabPFN" AND "gradient boosting" AND "missing values"
```

**S3a** (bereits durchgeführt)

```text
"gradient boosting" AND "missing values"
```

**S4a** (RIS-Export vorhanden; genaue Eingabe noch zu bestätigen)

```text
"missing data" AND "imputation" AND "classification" AND "benchmark"
```

### 3.1b Geplante Ergänzungssuchen

Stand 25.11.2026 (PC): Die erste Suchrunde ist vorläufig beendet; weitere
Ergänzungen sind bis zur Rücksprache zurückgestellt. Die bisherigen Anfragen
bleiben unverändert dokumentiert. Die folgenden Vorschläge erweitern Begriffe innerhalb
eines Themenblocks mit OR und verbinden Modellansatz und fehlende Werte mit
AND. Der jeweilige Durchführungsstand steht beim Eintrag und im Such-Log.
Ziel ist eine ergänzende Suche, kein Nachweis vollständiger Abdeckung.

**IEEE E1: Tabular Foundation Models** (bereits durchgeführt)

```text
("TabPFN" OR "tabular foundation model" OR "tabular foundation models") AND ("missing values" OR "missing data" OR "missingness" OR "imputation")
```

Diese Anfrage ergänzt S1b-erweitert um `missingness` und `imputation`.

**IEEE E2: Gradient Boosting** (bereits durchgeführt)

```text
("gradient boosting" OR "LightGBM" OR "XGBoost") AND ("missing values" OR "missing data" OR "missingness")
```

**arXiv:** Dieselben Themen zusätzlich mit getrennten, einfacheren Anfragen
über die erweiterte Suche abdecken. Je zwei Suchfelder auf „All fields“
setzen und mit AND verbinden:

| ID | Erstes Feld | Zweites Feld | Ergänzung zu |
|---|---|---|---|
| E1 | `TabPFN` | `missingness` | S1a und S1c |
| E2 | `LightGBM` | `"missing values"` | S3a |
| E3 | `XGBoost` | `"missing data"` | S3a |

Die arXiv-Einzelanfragen decken nicht exakt dieselben Begriffe wie die
IEEE-Anfragen ab. Bei vielen Treffern Sortierung und tatsächlich gesichteten
Bereich dokumentieren; eine Begrenzung auf die ersten 50 ist eine pragmatische
Vorauswahl, kein Vollständigkeitsnachweis. Ein- und Ausschlussentscheidungen
an Abschnitt 5 orientieren und Unklares für die Volltextprüfung offenhalten.
Die Suche nach direkten Vergleichen bleibt ergänzend; Arbeiten über einen
einzelnen Modellansatz werden dadurch nicht ausgeschlossen.

### 3.2 Suchbausteine für weitere Datenbanken

Die folgenden Bausteine helfen beim Erweitern der Suche. Sie sind keine
Eingabe, die unverändert in Google Scholar übernommen werden muss;
Schreibweise und Operatoren sind an die jeweilige Datenbank anzupassen.

| Block | Begriffe |
|---|---|
| A Modell (TFM) | "TabPFN" OR "tabular foundation model*" OR "prior-data fitted network*" OR "TabICL" |
| B Modell (GB) | "gradient boosting" OR "LightGBM" OR "XGBoost" OR "CatBoost" OR "gradient boosted trees" |
| C Fehlende Werte | "missing values" OR "missing data" OR "missingness" OR "imputation" OR "missing indicator*" OR "MCAR" OR "MAR" OR "MNAR" |
| D Aufgabe | "classification" OR "prediction" OR "supervised learning" |

| ID | Kombination | Zweck |
|---|---|---|
| S1 | A AND C | Fehlende Werte bei Tabular Foundation Models (Kern); S1a–c sind erste Varianten |
| S2 | A AND B AND C | Direkter Vergleich beider Modellansätze |
| S3 | B AND C AND D | Fehlende Werte bei Gradient Boosting; bei vielen Treffern gezielt eingrenzen und Eingrenzung begründen |
| S4 | C AND D AND ("benchmark" OR "comparison") AND ("tabular") | Vergleichsstudien zu Behandlungen |

Eine Jahresbegrenzung ab 2018 war für S3 vorgeschlagen, ist aber keine
automatische Voraussetzung: Sie kann ältere Grundlagen und relevante Arbeiten
ausschließen und muss vor Anwendung begründet und protokolliert werden.

### 3.3 Grundlagen gezielt ergänzen

Für Kapitel 2 werden Quellen zu den jeweils zu erklärenden Themen benötigt,
nicht zwingend eine einzelne umfassende Datenbanksuche. Zuerst den vorhandenen
Bestand und das Exposé prüfen, dann Lücken gezielt suchen:

| Thema | Ausgangspunkt beziehungsweise Beispiel für eine gezielte Suche |
|---|---|
| PFN und TabPFN | PFN-Grundlage und TabPFN-Originalarbeit aus dem Exposé; bei Bedarf `"prior data fitted networks"` |
| TabPFN-Versionen | vorhandene Nature-Arbeit und Modellberichte; die jeweils relevante Version prüfen |
| Gradient Boosting und LightGBM | vorhandener LightGBM-Eintrag; bei Bedarf `"gradient boosting" classification` und `"LightGBM"` |
| Fehlende Werte, MCAR/MAR/MNAR und Behandlungen | vorhandener Rubin-Eintrag; bei Bedarf `"missing data" MCAR MAR MNAR` und `"missing values" imputation classification` |

Das sind Such- und Lesestartpunkte, keine bereits geprüften Aussagen und keine
automatische Auswahl für FF1. Treffer aus einer gezielten Grundlagensuche
können in Zotero unter `04 Grundlagen` gesammelt werden; bei FF1-Relevanz
zusätzlich entsprechend zuordnen. Die tatsächlich verwendeten Quellen und
Fundwege in Abschnitt 8a festhalten. Aussagen später am Volltext mit
Fundstellen belegen.

## 4. Datenbanken

Stand 01.12.2026 (PC), Vorschlag nach der Rückmeldung des Betreuers: Die
Hauptsuche (Abschnitt 3.0a) läuft in DBLP, arXiv, IEEE Xplore, ACM Digital
Library, Web of Science, EBSCO und AISeL. DBLP hat der Betreuer verlangt; die
übrigen Datenbanken hat der Nutzer vorgeschlagen. Der Zugang zu Web of
Science, EBSCO und AISeL ist hier nicht geprüft und vor der Suche über das
DBIS zu klären.

Google Scholar wird nur ergänzend genutzt, weil die Suche dort laut Betreuer
nicht reproduzierbar ist. Was „ergänzend“ genau umfasst (nur Vorwärtssuche
oder auch eine zusätzliche Suche mit denselben Suchstrings), wird in der Mail
gefragt und ist offen. Trefferzahlen aus Google Scholar gehen nicht in die
Übersicht der Hauptsuche ein.

DBLP unterscheidet sich von den anderen Datenbanken. Die Suchsyntax stammt
aus dem Suchmaschinen-Auszug der DBLP-Hilfe „How to use the dblp search?“
(https://dblp.org/faq/1474589, abgerufen am 01.12.2026 nur als Auszug, die
Seite selbst war automatisiert nicht abrufbar): Standard ist eine
Präfixsuche ohne Beachtung der Groß- und Kleinschreibung; ein angehängtes `$`
erzwingt das exakte Wort; Leerzeichen bedeuten AND; der senkrechte Strich `|`
bedeutet OR; Phrasensuche und NOT sind abgeschaltet, Phrasen werden als
Präfixsuche behandelt. Nicht geprüft ist, welche Felder DBLP durchsucht
(angenommen: bibliografische Angaben wie Titel, Autoren und Publikationsort,
keine Abstracts oder Volltexte) und wie `|` und Leerzeichen zusammen
ausgewertet werden. Die Suchstrings lassen sich deshalb nicht unverändert
eingeben und müssen in einfachere Anfragen zerlegt werden. Die tatsächlichen
Eingaben im Such-Log festhalten.

Scopus war trotz VPN nur als Preview zugänglich; das
[DBIS der Uni Regensburg](https://dbis.ur.de/UBR/resources/3636) meldet
derzeit keinen Zugriff. Der Umgang mit grauer Literatur steht in Abschnitt
3.0a. In der Vorrecherche wurden bei Google Scholar nur die ersten 50 Treffer
je Suche gesichtet.

## 5. Ein- und Ausschlusskriterien (Vorschlag)

Einschluss:

- E1: Überwachtes Lernen auf tabellarischen Daten mit fehlenden Merkmalswerten.
- E2: Mindestens ein Tabular Foundation Model oder ein Gradient-Boosting-Verfahren.
- E3: Bewertet wird die Vorhersageleistung, oder die Arbeit beschreibt, wie das
  Modell fehlende Werte verarbeitet.
- E4: Deutsch oder Englisch, Volltext zugänglich.

Ausschluss:

- A1: Nur Rekonstruktionsgüte der Imputation ohne nachgelagerte Vorhersage
  (wird als Kontext genannt, nicht in die Synthese aufgenommen).
- A2: Fehlende Zielwerte statt fehlender Merkmalswerte.
- A3: Zeitreihen, Bilder oder Text ohne tabellarischen Vorhersageteil.
- A4: Keine nachvollziehbare Methodenbeschreibung.

## 6. Vorhandener Bestand

Die folgende Liste dokumentiert bereits vorhandene beziehungsweise im Exposé
verwendete Arbeiten. Sie gilt weder als Ergebnis der neuen Recherche noch als
Liste automatisch eingeschlossener Studien.

| Arbeit | BibTeX-Schlüssel | PDF lokal | In Matrix |
|---|---|---|---|
| Zaimoğlu (2026) | zaimoglu_tabpfn_2026 | ja | vorbefüllt |
| Perez-Lebel et al. (2022) | perez_benchmarking_2022 | ja (arXiv-Fassung) | vorbefüllt |
| Luo et al. (2025), TIME | luo_time_2025 | ja | vorbefüllt |
| Feitelberg et al. (2026), TabImpute | feitelberg_pipeline_2026 | nur ältere Fassung, v6 fehlt | vorbefüllt |
| Tran und Byeon (2024) | tran_predicting_2024 | ja | vorbefüllt |
| Hollmann et al. (2025), Nature | hollmann_accurate_2025 | ja | vorbefüllt |
| Hollmann et al. (2023), TabPFN | hollmann_tabpfn_2023 | ja | vorbefüllt |
| TabPFN-2.5-Bericht | grinsztajn_tabpfn-25_2026 | ja | offen |
| TabPFN-3.5-Bericht | jager_tabpfn-35_2026 | ja | vorbefüllt |
| Grinsztajn et al. (2022) | grinsztajn_why_2022 | ja | vorbefüllt |
| Ke et al. (2017), LightGBM | ke2017lightgbm | nein | offen |
| Rubin (1976) | rubin_inference_1976 | nein | Grundlage, nicht in Matrix |

## 7. Such-Log

Pro Suchlauf eine Zeile führen. Bei Google Scholar die angezeigte Trefferzahl
als Schätzung kennzeichnen und den tatsächlich gesichteten Bereich eintragen.
Die Zahl im RIS-Export ist nicht automatisch die Zahl der gesichteten oder
nach Titel-/Abstractprüfung behaltenen Arbeiten. Überschneidungen zwischen
Suchläufen getrennt erfassen und erst beim Abgleich bereinigen.

Zotero-RIS-Dateien können unter
[`literature/recherche/exporte/`](../recherche/exporte/README.md) für den
Abgleich abgelegt werden. Eine Anleitung liegt dort; die RIS-Dateien bleiben
lokal und werden nicht mit Git übertragen. Fehlende Angaben im Log offen
lassen und nicht aus einem Export erraten. Die unten aufgeführten RIS-Dateien
der Google-Scholar-Suchläufe liegen im Unterordner `exporte/Google Scholar/`.

Für die arXiv-Suchen S1a und S1b und die folgenden Suchen werden laut Nutzer
dieselben Einstellungen verwendet: Suchfelder „All fields“, alle
Fachgebiete und Daten, Cross-Listings eingeschlossen, ältere Versionen nicht
eingeschlossen, 50 Ergebnisse pro Seite, Abstracts eingeblendet und
unveränderte Standardsortierung (konkrete Reihenfolge nicht dokumentiert).
Der Nutzer ändert die Suchbegriffe über „Refine query“. Falls Einstellungen
später verändert werden, wird die Abweichung beim jeweiligen Suchlauf notiert.
Suchbegriffe, Trefferzahl und Sichtungsbereich bleiben für jeden Lauf separat
zu dokumentieren.

| Datum | Datenbank | Suchstring (ID und genaue Eingabe) | Felder, Filter und Sortierung | Angezeigte Treffer | Gesichtet (Bereich/Anzahl) | RIS-Datei und enthaltene Auswahl | Nach Titel/Abstract behalten | Neu gegenüber Bestand |
|---|---|---|---|---|---|---|---|---|
| 25.11.2026 | Google Scholar | S1a: `"TabPFN" "missing values"` | Standardsuche, keine Filter, Sortierung nach Relevanz | ungefähr 1 310 (Schätzung von Google Scholar) | Ergebnisseiten 1 bis 5 mit je 10 Treffern, also Treffer 1 bis 50 | `S1a--TabPFN- -missing values-.ris`, 16 Einträge; nur die als passend oder unklar gespeicherten Treffer | 16 als passend oder unklar gespeichert; Titel-/Abstractscreening noch offen | 9 (siehe 7.1) |
| 25.11.2026 | Google Scholar | S1b: `"tabular foundation models" "missing data"` | Standardsuche, keine Filter, Sortierung nach Relevanz | ungefähr 236 (Schätzung von Google Scholar) | Ergebnisseiten 1 bis 5 mit je 10 Treffern, also Treffer 1 bis 50 | `S1b--tabular foundation models- -missing data-.ris`, 8 Einträge; nur die als passend oder unklar gespeicherten Treffer | 8 als passend oder unklar gespeichert; Titel-/Abstractscreening noch offen | 5 neu gegenüber Bestand und S1a (siehe 7.1); 2 Überschneidungen mit S1a |
| 25.11.2026 | Google Scholar | S1c: `"TabPFN" imputation` | Standardsuche, keine Filter, Sortierung nach Relevanz | ungefähr 1 350 (Schätzung von Google Scholar) | Ergebnisseiten 1 bis 5 mit je 10 Treffern, also Treffer 1 bis 50 | `S1c--TabPFN- imputation.ris`, 16 Einträge; nur die als passend oder unklar gespeicherten Treffer | 16 als passend oder unklar gespeichert; Titel-/Abstractscreening noch offen | 5 Titel neu gegenüber S1a/S1b (siehe 7.1); 11 Überschneidungen |
| 25.11.2026 | Google Scholar | S2a: `"TabPFN" "gradient boosting" "missing values"` | Standardsuche, keine Filter, Sortierung nach Relevanz | ungefähr 771 (Schätzung von Google Scholar) | Ergebnisseiten 1 bis 5 mit je 10 Treffern, also Treffer 1 bis 50 | `S2a--TabPFN- -gradient boosting- -missing values-.ris`, 9 Einträge; nur die als passend oder unklar gespeicherten Treffer | 9 als passend oder unklar gespeichert; Titel-/Abstractscreening noch offen | 3 Titel neu gegenüber S1a–S1c (siehe 7.1); 6 Überschneidungen |
| 25.11.2026 | Google Scholar | S3a: `"gradient boosting" "missing values"` | Standardsuche, keine Filter, Sortierung nach Relevanz | ungefähr 62 900 (Schätzung von Google Scholar) | Ergebnisseiten 1 bis 5 mit je 10 Treffern, also Treffer 1 bis 50 | `S3a--gradient boosting- -missing values-.ris`, 18 RIS-Einträge; eine Arbeit doppelt exportiert (17 unterschiedliche Titel) | 18 gespeichert; Titel-/Abstractscreening noch offen | Perez-Lebel et al. ist bereits im Bestand; übrige Treffer mit früheren Exporten abgleichen (siehe 7.1) |
| 25.11.2026 | Google Scholar | S3b: `"LightGBM" "missing values"` | Sortierung und Filter nicht dokumentiert | nicht dokumentiert | Sichtungsbereich nicht dokumentiert | Kein RIS-Export im Exportordner | Laut Nutzer keine passende Arbeit zur Aufnahme identifiziert; Umfang des Screenings nicht dokumentiert | nicht quantifiziert |
| 25.11.2026 | Google Scholar | S4a: `"missing data" imputation classification benchmark` | Standardsuche, keine Filter, Sortierung nach Relevanz | ungefähr 45 000 (Schätzung von Google Scholar) | Ergebnisseiten 1 bis 5 mit je 10 Treffern, also Treffer 1 bis 50 | `S4a--missing data- imputation classification benchmark.ris`, 22 Einträge; enthält mögliche Dubletten und Versionsüberschneidungen (siehe 7.1) | 22 als passend oder unklar gespeichert; systematisches Titel-/Abstractscreening noch offen | Perez-Lebel et al. bereits in S3a und im Bestand; weitere Überschneidungen prüfen (siehe 7.1) |
| 25.11.2026 | arXiv | S1a: `TabPFN` AND `"missing values"` | Beide Suchfelder: All fields; alle Fachgebiete und Daten, Cross-Listings eingeschlossen; ältere Versionen nicht eingeschlossen; Sortierung: Standardeinstellung | 7 | Nicht angegeben | `Arxiv/S1a--TabPFN- -missing values-.ris`, 3 als passend oder unklar gespeicherte Einträge | Endgültige Auswahl offen | Zwei Einträge bereits in Scholar-Exporten; Seldon bisher nicht darin (siehe 7.1) |
| 25.11.2026 | arXiv | S1b: `"tabular foundation models"` AND `"missing data"` | Beide Suchfelder: All fields; alle Fachgebiete und Daten, Cross-Listings eingeschlossen; ältere Versionen nicht eingeschlossen; Sortierung: Standardeinstellung, konkrete Reihenfolge nicht dokumentiert | 3 | Alle 3 Treffer | `Arxiv/S1b--tabular foundation models- -missing data-.ris`, 1 als passend oder unklar gespeicherter Eintrag | Endgültige Auswahl offen | Xia et al. im bisherigen Exportabgleich nicht nachgewiesen (siehe 7.1) |
| 25.11.2026 | arXiv | S1c: `TabPFN` AND `imputation` | Beide Suchfelder: All fields; gemeinsame arXiv-Einstellungen wie oben | 10 | Alle 10 Treffer | `Arxiv/S1c--TabPFN- imputation.ris`, 2 RIS-Einträge mit identischem Titel und identischer DOI; eine Arbeit | Endgültige Auswahl offen | TabPFGen in S1a/S1b und bisherigen Scholar-Exporten nicht nachgewiesen; übrigen Bestand prüfen |
| 25.11.2026 | arXiv | S2a: Felder `"TabPFN"`, `"gradient boosting"`, AND `"missing values"`; Verknüpfung des zweiten Feldes auf Screenshot nicht ersichtlich | Drei Suchfelder: All fields; gemeinsame arXiv-Einstellungen wie oben | 0 laut Nutzer | 0 | Kein RIS-Export (keine Treffer) | 0 | 0 |
| 25.11.2026 | arXiv | S3a: `"gradient boosting"` AND `"missing values"` | Beide Suchfelder: All fields; gemeinsame arXiv-Einstellungen wie oben | 34 | Alle 34 Treffer | `Arxiv/S3a--gradient boosting- -missing values-.ris`, 1 als passend oder unklar gespeicherter Eintrag | Endgültige Auswahl offen | Vo et al. im bisherigen Exportabgleich nicht nachgewiesen; übrigen Bestand prüfen |
| 25.11.2026 | arXiv | S4a: `"missing data"` AND `imputation` AND `classification` AND `benchmark` | Suchfelder: All fields; gemeinsame arXiv-Einstellungen wie oben | 0 laut Nutzer | 0 | Kein RIS-Export (keine Treffer) | 0 | 0 |
| 25.11.2026 | arXiv | S5a: `"missing data"` AND `classification` AND `benchmark` | Suchfelder: All fields; gemeinsame arXiv-Einstellungen wie oben | 24 | Alle 24 Treffer laut Nutzer | Kein RIS-Export im Exportordner; Zotero-Auswahl nicht bestätigt | Laut Nutzer keine passenden Treffer gefunden; endgültige Auswahl offen | Nicht quantifiziert |
| 25.11.2026 | IEEE Xplore | S1a: `"TabPFN"` AND `"missing values"` | Suchfeld nicht angegeben; „All Results“, Sortierung „Relevance“; Jahresanzeige 2026–2026 (aktive Einschränkung nicht geklärt) | 4 | Alle 4 Treffer | `IEEE Xplore/S1a--TabPFN- -missing values-.ris`, 3 als passend oder unklar gespeicherte Einträge | Endgültige Auswahl offen | Zwei Einträge bereits in Scholar-S1a; Jang et al. im bisherigen Exportabgleich nicht nachgewiesen (siehe 7.1) |
| 25.11.2026 | IEEE Xplore | S1b: `("All Metadata":"tabular foundation models") AND ("All Metadata":"missing data")` | Beide Suchfelder: All Metadata; Filter und Sortierung nicht angegeben | 0 laut Nutzer | 0 | Kein Treffer zum Exportieren | 0 | 0 |
| 25.11.2026 | IEEE Xplore | S1b-erweitert: `("TabPFN" OR "tabular foundation model" OR "tabular foundation models") AND ("missing data" OR "missing values")` laut Nutzer | Suchfelder, Filter und Sortierung nicht angegeben | Gesamtzahl nicht sichtbar; Screenshot zeigt 6 Treffer | Sichtungsbereich nicht angegeben | Nicht angegeben | Offen | Vier sichtbare Titel bereits in IEEE S1a oder S1c; zwei weitere nicht in bisherigen RIS-Exporten nachgewiesen |
| 25.11.2026 | IEEE Xplore | S1c: `"TabPFN" AND "imputation"` laut Nutzer | Keine Filter laut Nutzer; Suchfelder und Sortierung nicht angegeben | 6 laut Nutzer | Nicht angegeben | `IEEE Xplore/S1c--TabPFN- imputation.ris`, 4 Einträge | Endgültige Auswahl offen | Drei Einträge bereits in IEEE S1a; Shakir in bisherigen RIS-Exporten nicht nachgewiesen (siehe 7.1) |
| 25.11.2026 | IEEE Xplore | E1: `("TabPFN" OR "tabular foundation model" OR "tabular foundation models") AND ("missing values" OR "missing data" OR "missingness" OR "imputation")` laut Nutzer | Suchfelder, Filter und Sortierung nicht angegeben | 10 laut Nutzer | Alle 10 auf Screenshots sichtbar; systematischer Sichtungsumfang nicht angegeben | `IEEE Xplore/E!.ris`: 1 Eintrag (Kaysi); E1-Zuordnung anhand des Inhalts und des Gesprächs | Offen; Abstracts von Kaysi, Campana et al. und Bellarmino vorgelegt | Zaimoğlu, Bi, Jang und Shakir bereits in IEEE-Exporten; Kaysi und Campana et al. vorläufig prüfen |
| 25.11.2026 | IEEE Xplore | E2: `("gradient boosting" OR "LightGBM" OR "XGBoost") AND ("missing values" OR "missing data" OR "missingness")` laut Nutzer | Suchfelder, Filter und Sortierung nicht angegeben | 2 525 laut Nutzer | Nicht angegeben | Nicht angegeben | Offen | Nicht quantifiziert |
| Nicht bestätigt; Export vom 25.11.2026 | IEEE Xplore | S2a: geplante Vorlage `"TabPFN" AND "gradient boosting" AND "missing values"`; tatsächliche Eingabe nicht bestätigt | Suchfelder, Filter und Sortierung nicht angegeben | 36 laut Nutzer | Alle 36 laut Nutzer | `IEEE Xplore/S2a--TabPFN- -gradient boosting- -missing values-.ris`, 2 Einträge | Endgültige Auswahl offen | Beide bereits in IEEE S1a (siehe 7.1) |
| 25.11.2026 | IEEE Xplore | S3a: `"gradient boosting" AND "missing values"` laut Nutzer | Suchfelder, Filter und Sortierung nicht angegeben | 1 142 laut Nutzer | Erste 50 laut Nutzer | Nicht angegeben | Laut Nutzer keine interessanten Arbeiten gefunden | Nicht quantifiziert |
| 25.11.2026 | IEEE Xplore | S4a: geplante Vorlage `"missing data" AND "imputation" AND "classification" AND "benchmark"`; tatsächliche Eingabe nicht bestätigt | Suchfelder, Filter und Sortierung nicht angegeben | 36 laut Nutzer | Alle 36 laut Nutzer | `IEEE Xplore/S4a--missing data- imputation classification benchmark.ris`, 1 Eintrag | Endgültige Auswahl offen | Shakir bereits in IEEE S1c (siehe 7.1) |

### 7.1 Gespeicherte Treffer je Suchlauf

Angaben aus den Metadaten des RIS-Exports, nicht am Volltext geprüft. „Bestand“
heißt: Die Arbeit lag schon vor dem Neustart vor (Abschnitt 6 oder Zotero-Sammlung
„00 Vorhandener Bestand“) und stand laut Nutzer zusätzlich in der Trefferliste
dieser Suche.

**S1a (25.11.2026)**

| Nr. | Arbeit laut Export | Ort laut Export | Bestand oder neu |
|---|---|---|---|
| 1 | Hollmann et al. (2025), Accurate predictions on small data with a tabular foundation model | Nature | Bestand |
| 2 | Tran und Byeon (2024), Predicting dementia in Parkinson's disease … hybrid LightGBM–TabPFN and SHAP | im Export ohne Autor-, Jahres- und Ortsfeld | Bestand |
| 3 | Luo et al. (2025), TIME: TabPFN-Integrated Multimodal Engine … | arXiv | Bestand |
| 4 | Luo et al. (2026), TIMF: TabPFN-integrated multimodal framework for robust tabular-image learning | Neurocomputing | neu; vermutlich publizierte Fassung von Nr. 3, zu prüfen |
| 5 | Zhou et al. (2026), Prediction of cognitive impairment in Parkinson’s disease using TabPFN … | Frontiers in Aging Neuroscience | neu |
| 6 | Sepin (2026), Multiple Imputation of a Continuous Outcome with Fully Observed Predictors Using TabPFN | Stats | Bestand |
| 7 | Hollmann et al. (2023), TabPFN: A Transformer That Solves Small Tabular Classification Problems in a Second | arXiv | Bestand |
| 8 | van Leeuwen (2025), Conformal Prediction for Tabular Prior-Data Fitted Networks with Missing data | EurIPS 2025 Workshop: AI for Tabular Data | neu |
| 9 | Zaimoğlu (2026), Evaluation of TabPFN’s Performance Consistency Under Controlled MCAR Conditions … | IDAP 2026 | Bestand |
| 10 | Sepin (2026), Multiple Imputation Using Pretrained Foundation Models: A TabPFN-Based Approach | Preprints | neu; Verhältnis zu Nr. 6 zu prüfen |
| 11 | Bi et al. (2026), Missing-Aware Imbalanced Learning Pathways for Manufacturing Process Quality Assessment | METMS 2026 | neu |
| 12 | Neunhoeffer, Learning from Small Data: Tabular Foundation Models for Political Science | im Export ohne Jahr und Ort | neu |
| 13 | Rawat et al. (2025), A Fast and Reliable Transformer-Based TabPFN Model for Liver Disease Diagnosis | Cureus Journal of Computer Science | neu |
| 14 | Zhou et al. (2027 laut Export), Predicting fatal helicopter accidents with missing data … | Reliability Engineering & System Safety | neu |
| 15 | Grinsztajn et al. (2026), TabPFN-2.5: Advancing the State of the Art in Tabular Foundation Models | arXiv | Bestand |
| 16 | Grinsztajn et al. (2026), TabPFN-3: Technical Report | arXiv | neu; nicht identisch mit dem TabPFN-3.5-Bericht im Bestand |

Offen zu S1a: unvollständige Metadaten bei
Nr. 2 und Nr. 12 in Zotero ergänzen; Entscheidung je Treffer nach Titel und
Abstract.

**S1b (25.11.2026)**

| Nr. | Arbeit laut Export | Ort laut Export | Bestand oder neu |
|---|---|---|---|
| 1 | Yang et al. (2024), UniTabE: A Universal Pretraining Protocol for Tabular Foundation Model in Data Science | International Conference on Learning Representations | neu |
| 2 | Ren et al. (2025), Deep Learning within Tabular Data: Foundations, Challenges, Advances and Future Directions | arXiv | neu |
| 3 | Jha et al. (2026), A Survey of Large Language Models for Tabular Data Imputation: Tuning Paradigms and Challenges | Springer Nature Switzerland (Konferenzband, Titel fehlt im Export) | neu |
| 4 | Feitelberg et al. (2026), One Pipeline, Many Transformers: Pattern-Specific Imputation Specialists for Tabular Missing Data | arXiv | Bestand |
| 5 | Hollmann et al. (2025), Accurate predictions on small data with a tabular foundation model | Nature | Bestand; auch in S1a |
| 6 | Jiang et al. (2026), Representation Learning for Tabular Data: A Comprehensive Survey | IEEE Transactions on Pattern Analysis and Machine Intelligence | neu |
| 7 | Delouee et al. (2026), A Comparative Framework for Evaluating Foundation Models on Tabular Data: A Case Study in Healthcare | arXiv | neu |
| 8 | Grinsztajn et al. (2026), TabPFN-2.5: Advancing the State of the Art in Tabular Foundation Models | arXiv | Bestand; auch in S1a |

Anmerkung des Nutzers zu S1b: viele Treffer ohne Bezug zu fehlenden Werten,
deshalb wenige gespeichert. Offen: Entscheidung je Treffer nach Titel und
Abstract; Übersichtsarbeiten (Nr. 2, 3, 6) eher Kontext als FF1-Studie, zu
prüfen.

**S1c (25.11.2026)**

| Nr. | Arbeit laut Export | Ort laut Export | Status gegenüber früheren Exporten/Bestand |
|---|---|---|---|
| 1 | Sepin (2026), Multiple Imputation of a Continuous Outcome with Fully Observed Predictors Using TabPFN | Stats | Überschneidung mit S1a |
| 2 | Feitelberg et al. (2026), One Pipeline, Many Transformers: Pattern-Specific Imputation Specialists for Tabular Missing Data | arXiv | Überschneidung mit S1b; Bestand |
| 3 | Feitelberg et al. (2025), TabImpute: Accurate and Fast Zero-Shot Missing-Data Imputation with a Pre-Trained Transformer | im Export ohne Erscheinungsort | Neuer Titel im Export; möglicher Zusammenhang mit TabImpute/Einreichung 7944 im Bestand prüfen |
| 4 | Hollmann et al. (2025), Accurate predictions on small data with a tabular foundation model | Nature | Überschneidung mit S1a und S1b |
| 5 | Zhang et al. (2026), TabPFN: One Model to Rule Them All? | arXiv | Neuer Titel im Export |
| 6 | Zaimoğlu (2026), Evaluation of TabPFN’s Performance Consistency Under Controlled MCAR Conditions … | IDAP 2026 | Überschneidung mit S1a |
| 7 | Luo et al. (2026), TIMF: TabPFN-integrated multimodal framework for robust tabular-image learning | Neurocomputing | Überschneidung mit S1a |
| 8 | Ye et al. (2026), Evaluating TabPFN for Mild Cognitive Impairment to Alzheimer's Disease Conversion in Data Limited Settings | arXiv | Neuer Titel im Export |
| 9 | Hollmann et al. (2025), Accurate predictions on small data with a tabular foundation model | Nature | Duplikat von Nr. 4 und Überschneidung mit S1a/S1b |
| 10 | Liu et al. (2026), Causal Pre-training Under the Fairness Lens: An Empirical Study of TabPFN | ACM | Neuer Titel im Export |
| 11 | Luo et al. (2025), TIME: TabPFN-Integrated Multimodal Engine … | arXiv | Überschneidung mit S1a |
| 12 | Hollmann et al. (2023), TabPFN: A Transformer That Solves Small Tabular Classification Problems in a Second | arXiv | Überschneidung mit S1a |
| 13 | Tran und Byeon (2024), Predicting dementia in Parkinson's disease … hybrid LightGBM–TabPFN and SHAP | im Export ohne Autor-, Jahres- und Ortsfeld | Überschneidung mit S1a |
| 14 | Rametta et al. (2026), Are Random Forests Still ‘Good Enough’? Tabular Prior-Data Fitted Networks for Predictive and Causal Tasks | SocArXiv | Neuer Titel im Export |
| 15 | Grinsztajn et al. (2026), TabPFN-2.5: Advancing the State of the Art in Tabular Foundation Models | arXiv | Überschneidung mit S1a und S1b |
| 16 | Grinsztajn et al. (2026), TabPFN-3: Technical Report | arXiv | Überschneidung mit S1a |

Die Markierung „neuer Titel“ bedeutet nur, dass der Eintrag in S1a/S1b nicht
vorkam; sie ist keine Aussage zur Relevanz oder dazu, ob dieselbe Arbeit schon
im übrigen Bestand liegt. Offen: Screening der 16 Einträge nach Titel/Abstract,
Prüfung der möglichen TabImpute-Fassung und tatsächliche Auswahl.

**S2a (25.11.2026)**

| Nr. | Arbeit laut Export | Ort laut Export | Status gegenüber S1a–S1c |
|---|---|---|---|
| 1 | Hollmann et al. (2025), Accurate predictions on small data with a tabular foundation model | Nature | Überschneidung |
| 2 | Zaimoğlu (2026), Evaluation of TabPFN’s Performance Consistency Under Controlled MCAR Conditions … | IDAP 2026 | Überschneidung |
| 3 | Tran und Byeon (2024), Predicting dementia in Parkinson's disease … hybrid LightGBM–TabPFN and SHAP | im Export ohne Autor-, Jahres- und Ortsfeld | Überschneidung |
| 4 | Hollmann et al. (2023), TabPFN: A Transformer That Solves Small Tabular Classification Problems in a Second | arXiv | Überschneidung |
| 5 | Sepin (2026), Multiple Imputation Using Pretrained Foundation Models: A TabPFN-Based Approach | Preprints | Überschneidung |
| 6 | Grinsztajn et al. (2026), TabPFN-2.5: Advancing the State of the Art in Tabular Foundation Models | arXiv | Überschneidung |
| 7 | Ye et al. (2025), A Closer Look at Deep Learning Methods on Tabular Datasets | arXiv | Neuer Titel |
| 8 | Milosheski et al. (2026), Comparative Analysis of Neural Network Based Algorithms Against Tree Ensemble Algorithms on Tabular Data | ETAI International Conference | Neuer Titel |
| 9 | Zabërgja et al. (2025), Tabular Data: Is Deep Learning all you need? | arXiv | Neuer Titel |

Die Markierung „neuer Titel“ bedeutet nur, dass der Eintrag in den früheren
S1-Exporten nicht vorkam; sie ist keine Aussage zur Relevanz oder zum
Vorhandensein im übrigen Bestand. Screening nach Titel/Abstract steht aus.

**S3a (25.11.2026)**

RIS-Metadaten; Titel und Erscheinungsorte sind noch nicht am Volltext geprüft.
Der Export enthält eine doppelte Zotero-Aufnahme von Aydin und Öztürk.

| Nr. | Arbeit laut Export | Ort laut Export | Hinweis |
|---|---|---|---|
| 1 | Zhang et al. (2020), Predicting Missing Values in Medical Data Via XGBoost Regression | Journal of Healthcare Informatics Research | Imputation, trotz XGBoost im Titel keine Klassifikation aus dem Export ableitbar |
| 2 | Perez-Lebel et al. (2022), Benchmarking missing-values approaches for predictive models on health databases | GigaScience | Bereits im Bestand (Abschnitt 6); jetzt tatsächlich über S3a gefunden |
| 3 | Samad et al. (2022), Missing value estimation using clustering and deep learning within multiple imputation framework | Knowledge-Based Systems | — |
| 4 | Rusdah und Murfi (2020), XGBoost in handling missing values for life insurance risk prediction | SN Applied Sciences | — |
| 5 | Madhu et al. (2019), A Novel Algorithm for Missing Data Imputation on Machine Learning | ICSSIT | — |
| 6 | Batra et al. (2022), A Pragmatic Ensemble Strategy for Missing Values Imputation in Health Records | Entropy | — |
| 7 | Kurniadi et al. (2023), Local mean imputation for handling missing value to provide more accurate facies classification | Procedia Computer Science | — |
| 8 | Gorshenin et al. (2019), Application of Machine Learning Algorithms to Handle Missing Values in Precipitation Data | Springer conference volume | — |
| 9 | Kurucz et al., Methods for large scale SVD with missing values | Im Export ohne Erscheinungsort | — |
| 10 | Josse et al. (2024), On the consistency of supervised learning with missing values | Statistical Papers | — |
| 11 | Aydin und Öztürk, Performance Analysis of XGBoost Classifier with Missing Data | Im Export ohne Erscheinungsort | Doppelt im RIS-Export (Nr. 12); PDF liegt in Downloads |
| 12 | Aydin und Öztürk, Performance Analysis of XGBoost Classifier with Missing Data | Im Export ohne Erscheinungsort | Doppelt im RIS-Export (Nr. 11) |
| 13 | Ramosaj et al. (2019), Predicting missing values: a comparative study on non-parametric approaches for imputation | Computational Statistics | — |
| 14 | Rios et al. (2022), Handling missing values in machine learning to predict patient-specific risk of adverse cardiac events | Computers in Biology and Medicine | — |
| 15 | Chen et al. (2024), Missing values handling for machine learning portfolios | Journal of Financial Economics | — |
| 16 | Kuchen (2026), MIBoost: A gradient boosting algorithm for variable selection after multiple imputation | arXiv | — |
| 17 | Alabadla et al. (2022), Systematic Review of Using Machine Learning in Imputing Missing Values | IEEE Access | Review |
| 18 | Rabit, Handling Missing Values and Prediction of Waste Pile Data Based on Machine Learning | Im Export ohne vollständige Metadaten | — |

Der Nutzer hatte die Arbeiten von Aydin und Öztürk sowie Perez-Lebel zusätzlich
als Abstract beziehungsweise Volltext vorgelegt. Diese Sichtung wird separat
protokolliert und ersetzt nicht das spätere systematische Titel-/Abstractscreening
aller S3a-Treffer.

**S4a (25.11.2026)**

RIS-Metadaten; Relevanz und Volltexte noch nicht systematisch geprüft.

| Nr. | Arbeit laut Export | Ort laut Export | Hinweis |
|---|---|---|---|
| 1 | Jäger et al. (2021), A Benchmark for Data Imputation Methods | Frontiers in Big Data | Review/Benchmark; Aufgaben und Modellfamilien prüfen |
| 2 | Bertsimas et al. (2018), From Predictive Methods to Missing Data Imputation: An Optimization Approach | Journal of Machine Learning Research | — |
| 3 | Poulos und Valle (2018), Missing Data Imputation for Supervised Learning | Applied Artificial Intelligence | — |
| 4 | Woźnica et al. (2020), Does imputation matter? Benchmark for predictive models | arXiv | Vermutlich gleiche Arbeit wie Nr. 10; Fassung prüfen |
| 5 | Shadbahr et al. (2023), The impact of imputation quality on machine learning classifiers for datasets with missing values | Communications Medicine | Gleiche DOI wie Nr. 9; vermutlich Dublette |
| 6 | Perez-Lebel et al. (2022), Benchmarking missing-values approaches for predictive models on health databases | GigaScience | Bestand; auch in S3a |
| 7 | Farhangfar et al. (2008), Impact of imputation of missing values on classification error for discrete data | Pattern Recognition | — |
| 8 | Sun et al. (2025), Benchmarking Missing Data Imputation Methods in Socioeconomic Surveys | Transactions on Machine Learning Research | Aufgaben/Modelle prüfen |
| 9 | Shadbahr et al. (2023), Classification of datasets with imputed missing values: does imputation quality matter? | Communications Medicine | Gleiche DOI wie Nr. 5; vermutlich Dublette |
| 10 | Woźnica et al. (2020), Does imputation matter? Benchmark for real-life classification problems | ICML Workshop on the Art of Learning with Missing Values | Vermutlich gleiche Arbeit wie Nr. 4; Fassung prüfen |
| 11 | Lee et al. (2024), Evaluating missing data handling methods for developing building energy benchmarking models | Energy | — |
| 12 | Gendre, Benchmarking imputation methods for categorical biological data | Wiley Online Library | Metadaten im Export unvollständig |
| 13 | Gabr et al. (2023), Effect of Missing Data Types and Imputation Methods on Supervised Classifiers: An Evaluation Study | Big Data and Cognitive Computing | — |
| 14 | Pereira et al. (2024), Imputation of data Missing Not at Random: Artificial generation and benchmark analysis | Expert Systems with Applications | — |
| 15 | Ishaq et al. (2024), Machine Learning Based Missing Data Imputation in Categorical Datasets | IEEE Access | Klassifikationsbezug und Modelle prüfen |
| 16 | de Souto et al. (2015), Impact of missing data imputation methods on gene expression clustering and classification | BMC Bioinformatics | — |
| 17 | Garciarena et al. (2017), An extensive analysis of the interaction between missing data types, imputation methods, and supervised classifiers | Expert Systems with Applications | — |
| 18 | Gama et al. (2025), Imputation in well log data: A benchmark for machine learning methods | Computers & Geosciences | — |
| 19 | Liang et al. (2026), Nearly Optimal Bayesian Inference for Structural Missingness | arXiv | Aufgabenbezug prüfen |
| 20 | Seu, An Intelligent Missing Data Imputation Techniques: A Review | JOIV | Unvollständige Metadaten; vermutlich Dublette von Nr. 21 |
| 21 | Seu et al. (2022), An Intelligent Missing Data Imputation Techniques: A Review | JOIV | Vermutlich Dublette von Nr. 20 |
| 22 | Pereira Barata et al. (2019), Imputation Methods Outperform Missing-Indicator for Data Missing Completely at Random | ICDM Workshops | — |

**arXiv S1a (25.11.2026)**

Die drei RIS-Einträge stammen laut Nutzer aus der tatsächlichen Suche und
sind zunächst Kandidaten; die Auswahl ist nicht durch den Export belegt.

| Arbeit laut Export | Abgleich mit bisherigen Scholar-Exporten |
|---|---|
| Angebault et al. (2026), Seldon TFM family: Seldon-Mini, Seldon and Seldon+ | Nicht in den bisherigen Scholar-Exporten; übrigen Bestand und Relevanz noch prüfen |
| Luo et al. (2025), TIME: TabPFN-Integrated Multimodal Engine for Robust Tabular-Image Learning | Bereits in S1a und S1c |
| Hollmann et al. (2023), TabPFN: A Transformer That Solves Small Tabular Classification Problems in a Second | Bereits in S1a, S1c und S2a |

Offen ist der tatsächlich gesichtete Bereich. Drei gespeicherte Einträge
bedeuten nicht automatisch, dass alle sieben Treffer gesichtet wurden.

**arXiv S1b (25.11.2026)**

Der RIS-Export enthält Xia et al. (2026), *Tabular Foundation Models for
Weighted Regression and Classification* (arXiv:2611.29789). Relevanz für FF1
und ein möglicher Abgleich mit dem übrigen Bestand sind noch offen.
Der Screenshot zeigt 50 Ergebnisse pro Seite und eingeblendete Abstracts. Der
Nutzer hat die Sortierung nicht verändert; die konkrete Standardsortierung ist
nicht dokumentiert. „Submission date (most recent)“ bezeichnet die
Datumsfilterung, nicht nachweislich die Sortierung.

**arXiv S1c (25.11.2026)**

Der RIS-Export enthält zweimal Ma et al. (2024), *TabPFGen — Tabular Data
Generation with TabPFN* (arXiv:2406.05216). Titel und DOI sind identisch;
die Zotero-Einträge sind auf eine mögliche Dublette zu prüfen. Nach dem im
Chat vorgelegten Abstract zunächst eher Kontext zu generativer Imputation;
eine nachgelagerte Klassifikation und die endgültige FF1-Einordnung sind am
Volltext zu prüfen.

**arXiv S2a (25.11.2026)**

Laut Nutzer ergab die Anfrage keine Treffer. Der Screenshot zeigt vor dem
dritten Feld `AND`, aber keine sichtbare Operatorauswahl vor dem zweiten Feld;
dessen Verknüpfung wird daher nicht ergänzt oder erraten. Keine Treffer für
diese Eingabe belegen nicht, dass keine einschlägigen Arbeiten existieren.

**arXiv S3a (25.11.2026)**

Der RIS-Export enthält Vo et al. (2025), *Explainability of Machine Learning
Models under Missing Data* (arXiv:2407.00411). Der vorgelegte Abstract setzt
den Schwerpunkt auf SHAP und Erklärbarkeit; ein Bezug zur Klassifikationsleistung
bei fehlenden Merkmalswerten ist noch am Volltext zu prüfen. Der Export hieß
anfangs S2a und wurde vom Nutzer auf S3a korrigiert.

**arXiv S5a (25.11.2026)**

Laut Nutzer wurden alle 24 Treffer gesichtet und keine passenden Arbeiten
gefunden. Der Exportordner enthält keinen RIS-Export für diesen Lauf; ob
Einträge in Zotero gespeichert wurden, ist nicht bestätigt. Der Nutzer möchte
die arXiv-Suche vorläufig abschließen und den Ablauf mit dem Betreuer
besprechen. Das ist kein Nachweis einer vollständigen Abdeckung.

**IEEE Xplore S1a (25.11.2026)**

| Arbeit laut RIS-Export | Abgleich mit bisherigen Exporten |
|---|---|
| Zaimoğlu (2026), *Evaluation of TabPFN’s Performance Consistency Under Controlled MCAR Conditions* | Bereits in Google Scholar S1a |
| Bi et al. (2026), *Missing-Aware Imbalanced Learning Pathways for Manufacturing Process Quality Assessment* | Bereits in Google Scholar S1a |
| Jang et al. (2026), *When Does Train-Time Masking Help? A Leakage-Controlled Robustness Audit of Tabular Classifiers Under Feature Missingness* | In bisherigen Such-Exporten noch nicht nachgewiesen; übrigen Bestand und Volltext prüfen |

Der Screenshot zeigt „All Results“, Sortierung nach „Relevance“ und den
Jahresbereich 2026–2026. Der Nutzer berichtet, dass der Jahresbereich nach
einer Änderung automatisch zurückspringt. Ob dies die Jahre der Treffer
widerspiegelt oder eine aktive Einschränkung darstellt, ist noch ungeklärt;
aus der Anzeige allein wird keine Jahresfilterung abgeleitet.

**IEEE Xplore S1c (25.11.2026)**

| Arbeit laut RIS-Export | Abgleich mit bisherigen Exporten |
|---|---|
| Zaimoğlu (2026), *Evaluation of TabPFN’s Performance Consistency Under Controlled MCAR Conditions* | Bereits in IEEE S1a |
| Bi et al. (2026), *Missing-Aware Imbalanced Learning Pathways for Manufacturing Process Quality Assessment* | Bereits in IEEE S1a |
| Jang et al. (2026), *When Does Train-Time Masking Help? A Leakage-Controlled Robustness Audit of Tabular Classifiers Under Feature Missingness* | Bereits in IEEE S1a |
| Shakir (2024), *Benchmarking TabLM: Evaluating the Performance of Language Models Against Traditional Machine Learning in Structured Data Tasks* | In bisherigen RIS-Exporten nicht nachgewiesen; übrigen Bestand und FF1-Relevanz prüfen |

**IEEE Xplore S2a und S4a**

S2a enthält Zaimoğlu und Jang, beide bereits in IEEE S1a. S4a enthält Shakir,
bereits in IEEE S1c. Die Angaben beruhen auf RIS-Metadaten; die FF1-Relevanz
und die tatsächlichen Suchanfragen bleiben zu prüfen.

**IEEE Xplore E1: vorgelegte Abstracts**

Kaysi, *Temporal and Robustness-Aware Evaluation of Tabular Foundation, Deep
Tabular, and Tree-Based Models for Kidney Dysfunction Screening Using NHANES*,
ist ein vorläufig interessanter Kandidat: Laut Abstract werden TabPFN und
baumbasierte Modelle unter anderem bei testseitiger Missingness verglichen.
Campana et al., *TabHealth: Towards a Self-Supervised Tabular Foundation Model
for Smart Healthcare*, erwähnen Missingness im Kontext des Vortrainings; ob
deren Einfluss auf die Vorhersageleistung untersucht wird, ist offen.
Bellarmino behandelt laut Abstract unter anderem fehlende Labels; fehlende
Merkmalswerte sind daraus nicht erkennbar. Diese Einschätzungen beruhen
ausschließlich auf Abstracts; Aufnahme und Volltextprüfung sind offen.

### 7.2 Vorläufiger Dublettenabgleich der RIS-Exporte

Stand 25.11.2026 (PC): Die 15 lokal vorhandenen RIS-Dateien enthalten
zusammen 107 Einträge. Verglichen wurden DOI-Werte und normalisierte Titel,
ergänzend ähnliche Titel. 18 Einträge enthalten kein DOI-Feld. Der Abgleich
umfasst nur die vorhandenen Exporte, nicht die gesamte Zotero-Bibliothek oder
den übrigen Bestand; RIS-Dateien bleiben lokal. Eine eindeutige Gesamtzahl
der Arbeiten und die Auswahlzahlen werden daraus nicht abgeleitet.

Die folgende Tabelle nennt Gruppen gleicher DOI-Werte aus den Exporten.
G = Google Scholar, A = arXiv, I = IEEE Xplore; die Kürzel dahinter sind
Suchlauf-IDs. Wiederholte IDs zeigen mehrere Einträge in demselben Export.
Gleiche DOI-Werte sprechen für denselben bibliografischen Datensatz, ersetzen
aber nicht die Prüfung in Zotero; Fundwege dort erhalten.

| Arbeit laut Export | DOI | Vorkommen |
|---|---|---|
| TIMF | `10.1016/j.neucom.2026.134975` | G S1a, S1c |
| Hollmann et al., Accurate predictions on small data | `10.1038/s41586-024-08328-6` | G S1a, S1b, S1c (zweimal), S2a |
| Shadbahr et al., The impact of imputation quality | `10.1038/s43856-023-00356-z` | G S4a (zweimal) |
| Perez-Lebel et al., Benchmarking missing-values approaches | `10.1093/gigascience/giac013` | G S3a, S4a |
| Jang et al., When Does Train-Time Masking Help? | `10.1109/ACCESS.2026.3695538` | I S1a, S1c, S2a |
| Shakir, Benchmarking TabLM | `10.1109/ICETI63946.2024.10777155` | I S1c, S4a |
| Zaimoğlu, Evaluation of TabPFN’s Performance Consistency | `10.1109/IDAP71869.2026.11727906` | G S1a, S1c, S2a; I S1a, S1c, S2a |
| Bi et al., Missing-Aware Imbalanced Learning Pathways | `10.1109/METMS70800.2026.11706171` | G S1a; I S1a, S1c |
| Sepin, Multiple Imputation Using Pretrained Foundation Models | `10.20944/preprints202602.1666.v1` | G S1a, S2a |
| Sepin, Multiple Imputation of a Continuous Outcome | `10.3390/stats9020038` | G S1a, S1c |
| TabPFN: A Transformer That Solves Small Tabular Classification Problems in a Second | `10.48550/arXiv.2207.01848` | A S1a; G S1a, S1c, S2a |
| TabPFGen | `10.48550/arXiv.2406.05216` | A S1c (zweimal) |
| TIME | `10.48550/arXiv.2506.00813` | A S1a; G S1a, S1c |
| One Pipeline, Many Transformers | `10.48550/arXiv.2510.02625` | G S1b, S1c |
| TabPFN-2.5: Advancing the State of the Art in Tabular Foundation Models | `10.48550/arXiv.2511.08667` | G S1a, S1b, S1c, S2a |
| TabPFN-3: Technical Report | `10.48550/arXiv.2605.13986` | G S1a, S1c |

Weitere Titelüberschneidungen ohne DOI: Tran und Byeon, *Predicting dementia
in Parkinson's disease*, in G S1a, S1c und S2a; Aydin und Öztürk,
*Performance Analysis of XGBoost Classifier with Missing Data*, zweimal in
G S3a. Metadaten vor einer Zusammenführung prüfen.

TIME und TIMF haben sehr ähnliche Titel, aber unterschiedliche DOI-Werte;
ob es sich um verwandte Fassungen handelt, ist offen. Weitere bereits
markierte mögliche Fassungen, insbesondere TabImpute und Woźnica et al.,
bleiben ebenfalls zu prüfen. Gleiche Suchtreffer in verschiedenen Zotero-
Sammlungen sind nicht automatisch doppelte Bibliothekseinträge. Nichts wurde
gelöscht oder zusammengeführt. Die Angaben spiegeln die RIS-Exporte zum
Zeitpunkt des Abgleichs wider.

Der Nutzer meldet am 25.11.2026 anschließend die Zusammenführung der
angezeigten Zotero-Dubletten. Welche Gruppen zusammengeführt wurden und wie
viele Einträge danach verbleiben, ist nicht dokumentiert; die vorhandenen
RIS-Exporte wurden dadurch nicht automatisch geändert. Fassungsfragen und
nicht erkannte Dubletten bleiben gegebenenfalls offen.

**Zwischenstand der Suche:** Die erste Datenbanksuchrunde wird am 25.11.2026
vorläufig beendet. Über weitere Ergänzungen und den Umfang der Sichtung soll
der Betreuer mitentscheiden. Die bestehenden Suchläufe und ihre Grenzen
bleiben dokumentiert; Titel-/Abstractauswahl, Volltextprüfung sowie Rückwärts-
und Vorwärtssuche sind weiterhin offen. Der Zwischenstand ist kein
Vollständigkeitsnachweis.

### 7.3 Hauptsuche: Trefferzählung in DBLP

Stand 01.12.2026 (PC). Suche und Zählung durch den Nutzer in `dblp.org` am
01.12.2026; Eingaben und Zahlen nach seiner Angabe. Es wurde nur gezählt,
nicht nach den Kriterien aus Abschnitt 5 gesichtet.

DBLP erlaubt keine Phrasensuche. Die Suchen aus Abschnitt 3.0a wurden deshalb
in angenäherte Teilsuchen zerlegt (Leerzeichen = AND, `|` = OR, Präfixsuche,
`$` = exaktes Wort). Sie sind den Originalstrings nicht logisch gleichwertig:
Aus Phrasen werden Einzelwörter, die an beliebiger Stelle stehen können.

| Suche | Eingabe | Treffer |
|---|---|---|
| H2, Teil 1 | `TabPFN missing\|incomplete\|imputation\|MCAR$\|MAR$\|MNAR$` | 0 |
| H2, Teil 2 | `tabular foundation missing\|incomplete\|imputation\|MCAR$\|MAR$\|MNAR$` | 0 |
| H2, Teil 3 | `prior-data fitted missing\|incomplete\|imputation\|MCAR$\|MAR$\|MNAR$` | 0 |
| H2 mit D, Teil 1 | wie H2 Teil 1, ergänzt um `\|noisy\|noise\|outlier\|corruption` | 1 |
| H2 mit D, Teil 2 | wie H2 Teil 2, ergänzt um `\|noisy\|noise\|outlier\|corruption` | 2 |
| H2 mit D, Teil 3 | wie H2 Teil 3, ergänzt um `\|noisy\|noise\|outlier\|corruption` | 1 |
| H3, Teil 1 | `GBDT\|LightGBM\|XGBoost\|CatBoost missing\|incomplete\|imputation\|MCAR$\|MAR$\|MNAR$` | 14 |
| H3, Teil 2 | `gradient boosting\|boosted missing\|incomplete\|imputation\|MCAR$\|MAR$\|MNAR$` | 5 |
| H3 mit D, Teil 1 | wie H3 Teil 1, ergänzt um `\|noisy\|noise\|outlier\|corruption` | 23 |
| H3 mit D, Teil 2 | wie H3 Teil 2, ergänzt um `\|noisy\|noise\|outlier\|corruption` | 14 |

Die Zahlen der Teilsuchen sind an 14 Bildschirmfotos der DBLP-Ergebnisseiten
geprüft, die der Nutzer am 01.12.2026 geliefert hat (Abrufvermerke der Seiten:
20:48 und 21:17 Uhr). Dort sind auch die Jahresverteilungen und die Titel
sichtbar. Gezählt werden DBLP-Datensätze im Zeitraum, ohne Mehrfachtreffer
zwischen den Teilsuchen.

| Suche | Ergebnis | Herleitung |
|---|---|---|
| H1 | 0 | Nicht abgefragt, abgeleitet: Jeder Treffer von H1 muss auch Treffer von H2 sein, H2 hat 0 Treffer |
| H1 mit D | 0 | Nicht abgefragt, abgeleitet: Keiner der 4 Titel aus H2 mit D enthält einen Begriff aus Block B |
| H2 | 0 | Alle drei Teilsuchen ohne Treffer |
| H2 mit D | 4 | 1 + 2 + 1, keine Mehrfachtreffer, Jahre 2024 bis 2026 |
| H3 | 18 | Teil 1: 14 (Jahre 2018 bis 2026); Teil 2: 5, davon 1 aus 2015 außerhalb des Zeitraums; keine Mehrfachtreffer |
| H3 mit D | 35 | Teil 1: 23 (Jahre 2017 bis 2026); Teil 2: 14, davon 1 aus 2015 außerhalb des Zeitraums; 1 Mehrfachtreffer in beiden Teilen; 23 + 14 - 1 - 1 = 35 |

Von den 35 Treffern von H3 mit D entfallen 18 auf H3 ohne D; 17 kommen nur
über Block D hinzu. Alle 4 Treffer von H2 mit D kommen nur über Block D.
Treffer, die nur über Block D kommen, betreffen keine fehlenden Merkmalswerte.

Einzelheiten zu den Treffern:

- Der Treffer aus 2015 ist „Gradient-based boosting for statistical
  relational learning: the Markov logic network and missing data cases“
  (Mach. Learn. 100(1), 2015).
- Der Mehrfachtreffer ist „Robust-GBDT: A Novel Gradient Boosting Model for
  Noise-Robust Classification“ (CoRR abs/2310.05067, 2023); der Titel enthält
  „GBDT“ und „Gradient Boosting“.
- Die 4 Treffer von H2 mit D: „Noise Immunity in In-Context Tabular Learning
  …“ (CoRR 2026), „From Zero to Hero: Advancing Zero-Shot Foundation Models
  for Tabular Outlier Detection“ (CoRR 2026), „FoMo-0D: A Foundation Model for
  Zero-shot Tabular Outlier Detection“ (Trans. Mach. Learn. Res. 2025) und
  „Zero-shot Outlier Detection via Prior-data Fitted Networks: Model
  Selection Bygone!“ (CoRR abs/2409.05672, 2024).
- Mögliche Fassungen derselben Arbeit sind als getrennte DBLP-Datensätze
  gezählt und nicht geprüft: der CoRR-Eintrag 2409.05672 und FoMo-0D
  (gleiche Autoren) sowie die beiden Robust-GBDT-Einträge (CoRR 2023 und
  Knowl. Inf. Syst. 2025). Das ist beim Sichten zu klären.

Abweichungen von Abschnitt 3.0a und offene Angaben:

- Block C: `imputation` statt eines Wortanfangs wie `imput`; Formen wie
  „imputed“ oder „imputing“ werden nicht gefunden. `missing` deckt als
  Präfix auch „missingness“ ab. Die ausgeschriebenen Fehlmechanismen wurden
  nicht eigens abgefragt.
- Block D: `"data quality"` wurde nicht abgefragt; `corruption` findet
  „corrupted“ nicht.
- Block B: „gradient boosted trees“ ist über `gradient boosting|boosted`
  angenähert.
- Suchfelder: Welche Felder DBLP durchsucht, ist nicht an der DBLP-Hilfe
  geprüft. Der Nutzer gibt „ausschließlich Titel“ an; in den Bildschirmfotos
  sind die Suchwörter nur in Titeln markiert. In der Übersicht steht
  vorsichtiger „bibliografische Angaben“. Abstracts und Volltexte werden
  nicht durchsucht.
- Zeitraum: Es wurde kein Jahresfilter gesetzt; die Jahre wurden an den
  Ergebnislisten geprüft. Bei H2 liegen alle Treffer ab 2024, bei H3 liegt
  ein Treffer (2015) vor 2016 und ist abgezogen.
- Dass DBLP keine geklammerten Ausdrücke verarbeitet, ist eine Angabe des
  Nutzers und nicht an der DBLP-Hilfe geprüft.
- Gegenproben des Nutzers: Die Arbeit von Zaimoğlu wurde in DBLP nicht
  gefunden. `prior-data fitted` und `prior fitted` liefern dieselben Treffer.

**Zotero-Ordner `001_Rohdaten / DBLP`.** Der Ordner taugt nicht als
Zählgrundlage. Laut Nutzer enthält er 29 Einträge; eine nur lesend
ausgewertete Kopie der Zotero-Datenbank zeigte 29 verschiedene Titel. Nach
den Bildschirmfotos fehlen dort die nur über Block D gefundenen Treffer der
Teilsuche `gradient boosting|boosted`. Außerdem trägt mindestens ein Eintrag
in Zotero einen anderen Titel als in DBLP („STRATA: A Name-and-Geography Race
Inference Model …“ gegenüber „LSTM+Geo with xgBoost Filtering …“, CoRR
abs/2504.21259; die Zuordnung ist vermutet, nicht geprüft). Frühere
Zwischenstände dieses Abschnitts mit den Zahlen 19, 30 und 37 sind damit
überholt.

Entscheidung des Nutzers vom 01.12.2026: Der Ordner bleibt als Rohdatenablage
unverändert, die Suche wird nicht wiederholt. Abgleich der Titel aus den
Bildschirmfotos mit dem Ordner (Stand der ausgewerteten Kopie): Alle 18
Treffer von H3 ohne Block D und die Treffer von H2 mit D liegen im Ordner,
teils unter anderem Titel. Es fehlen acht Treffer, die nur über Block D
kommen (Teilsuche `gradient boosting|boosted` mit D):

- Prediction of airfoil self-noise using polynomial regression, multivariate
  adaptive regression splines, gradient boosting technique and deep learning
  technique (2025)
- Training Gradient Boosted Decision Trees on Tabular Data Containing Label
  Noise for Classification Tasks (CoRR abs/2409.08647, 2024)
- Deep learning and gradient boosting for urban environmental noise
  monitoring in smart cities (2023)
- On a Robust Gradient Boosting Scheme Based on Aggregation Functions
  Insensitive to Outliers (2022)
- Birdcall Identification Using CNN and Gradient Boosting Decision Trees with
  Weak and Noisy Supervision (2021)
- Improving Supervised Outlier Detection by Unsupervised Representation
  Learning and Generative Adversarial Networks: An Extension of Extreme
  Gradient Boosting Outlier Detection by GANs (2021)
- A Unified Framework for Knowledge Intensive Gradient Boosting: Leveraging
  Human Experts for Noisy Sparse Domains (2020)
- A Novel Reject Inference Model Using Outlier Detection and Gradient
  Boosting Technique in Peer-to-Peer Lending (2019)

Von den beiden Robust-GBDT-Einträgen liegt im Ordner nur einer. Die fehlenden
Treffer werden nur gebraucht, wenn Block D in der Suche bleibt.

Nachtrag vom 01.12.2026, etwa 21:35 Uhr: Der Nutzer hat Treffer nachgetragen;
der Ordner enthält jetzt 35 Einträge (erneut nur lesend geprüft). Fünf der
acht Titel sind vorhanden. Es fehlen weiterhin „On a Robust Gradient Boosting
Scheme Based on Aggregation Functions Insensitive to Outliers“ (2022) und
„Improving Supervised Outlier Detection … An Extension of Extreme Gradient
Boosting Outlier Detection by GANs“ (2021). Ein neuer Eintrag heißt nur
`paper-136.pdf` und hat keine bibliografischen Angaben; vermutlich ist das
der Birdcall-Beitrag (CLEF Working Notes 2021), geprüft ist das nicht.

Stand etwa 21:40 Uhr: Der Ordner enthält 37 Einträge; die beiden fehlenden
Titel sind nachgetragen. Damit liegen alle acht Treffer im Ordner. Der
Eintrag `paper-136.pdf` ist laut Nutzer der Birdcall-Beitrag; Titel, Autoren
und Jahr sind dort noch nicht eingetragen. 37 entspricht den 39
DBLP-Datensätzen im Zeitraum (4 aus H2 mit D, 35 aus H3 mit D) abzüglich der
zwei Paare, die in Zotero je ein Eintrag sind.

### 7.4 Hauptsuche: Trefferzählung in arXiv

Stand 02.12.2026 (PC). Suche und Zählung durch den Nutzer in der erweiterten
Suche (`arxiv.org/search/advanced`) am 02.12.2026; Eingaben, Einstellungen
und Zahlen nach seiner Angabe, ohne Bildschirmfotos. Es wurde nur gezählt,
nicht nach den Kriterien aus Abschnitt 5 gesichtet.

Einstellungen laut Nutzer: Suchfeld „All fields“ in jeder Zeile,
Cross-Listings eingeschlossen, Zeitraum als Datumsbereich 2021-01-01 bis
2026-12-31 für H1 und H2 und 2016-01-01 bis 2026-12-31 für H3. Nicht
angegeben sind die Datumsart (Einreichung oder Ankündigung), der Umgang mit
älteren Versionen und die Sortierung.

Eingabe laut Nutzer: Jeder Block steht vollständig in einer eigenen
Suchzeile, mit Anführungszeichen um die Phrasen und OR zwischen den
Begriffen; die Zeilen sind mit AND verknüpft. Die Blöcke A, B und C
entsprechen wörtlich Abschnitt 3.0a. Für die Suchen mit Block D steht in der
Zeile von Block C zusätzlich
`OR "data quality" OR "noisy data" OR "noise" OR "outliers" OR "corruption"`.

Alle sechs Eingaben (H1 bis H3, jeweils ohne und mit Block D) stehen im Wortlaut in [Suchstrings_Hauptsuche.md](./Suchstrings_Hauptsuche.md), so wie der Nutzer sie am 02.12.2026 zusammengestellt hat.

| Suche | Zeilen | Zeitraum | Treffer ohne D | Treffer mit D |
|---|---|---|---|---|
| H1 | A, AND B, AND C | 2021 bis 2026 | 5 | 8 |
| H2 | A, AND C | 2021 bis 2026 | 36 | 69 |
| H3 | B, AND C | 2016 bis 2026 | 174 | 462 |

Die 5 Treffer von H1 ohne D nach Angabe des Nutzers (Titel und Nummern nicht
an arXiv geprüft): 2611.23779 (TabBioMed: A Large-Scale Benchmark for
Biomedical Tabular Learning), 2605.12852 (Multitask Multimodal Fusion with
Tabular Foundation Models for Peak and Durability Prediction of Pertussis
Booster Response), 2605.06290 (Data Language Models: A New Foundation Model
Class for Tabular Data), 2603.21033 (TabPFN Extensions for Interpretable
Geotechnical Modelling), 2407.05593 (Unmasking Trees for Tabular Data). Die
drei zusätzlichen Treffer von H1 mit D sind nicht angegeben.

Plausibilitätsprüfung gegen die Vorrecherche vom 25.11.2026 (Abschnitt 7,
alle Jahre): Die neuen Suchen sind breiter und müssen mindestens so viele
Treffer haben. Das trifft zu: H2 mit 36 gegenüber 10 (`TabPFN` AND
`imputation`), 7 (`TabPFN` AND `"missing values"`) und 3; H3 mit 174
gegenüber 34 (`"gradient boosting"` AND `"missing values"`); H1 mit 5
gegenüber 0. Das stützt die Eingabe, belegt sie aber nicht.

Offen:

- Dass arXiv ein OR innerhalb einer Suchzeile als Verknüpfung auswertet, ist
  an der arXiv-Hilfe nicht geprüft. Die Seite der erweiterten Suche nennt nur
  Zeilen mit Operator, Phrasen in Anführungszeichen und Platzhalter. Die
  Angabe „keine Abweichungen“ des Nutzers ist damit nicht belegt.
- Gegenprobe mit bekannten Arbeiten steht aus: In H2 müssten 2506.00813
  (Luo et al., TIME) und 2207.01848 (TabPFN) enthalten sein.
- Die arXiv-Schnittstelle (`export.arxiv.org/api/query`) lieferte am
  02.12.2026 vom PC aus nur „403 Forbidden“ und konnte nicht zur Gegenprüfung
  genutzt werden.
- Bekannte Arbeiten, die nicht auf arXiv liegen (etwa Zaimoğlu, IEEE IDAP
  2026), kann diese Suche nicht finden. H1 findet zudem nur Arbeiten, die
  Begriffe aus allen drei Blöcken in den durchsuchten Feldern nennen.

### 7.5 Hauptsuche: Trefferzählung in IEEE Xplore

Stand 02.12.2026 (PC). Suche und Zählung durch den Nutzer in IEEE Xplore
(Command Search) am 02.12.2026; Eingaben, Einstellungen und Zahlen nach
seiner Angabe, ohne Bildschirmfotos. Es wurde nur gezählt, nicht gesichtet.

Einstellungen laut Nutzer: Feld „All Metadata“ vor jedem einzelnen
Suchbegriff; Klammern, AND, OR und Phrasen in Anführungszeichen wie in
Abschnitt 3.0a; Zeitraum über den Jahresfilter der Seitenleiste, 2021 bis
2026 für H1 und H2 und 2016 bis 2026 für H3. Der Nutzer beschreibt „All
Metadata“ als Titel, Abstract und Keywords ohne Volltext; das ist nicht an
der IEEE-Hilfe geprüft.

Mitgeteilte Eingabe für H1 ohne Block D:

```text
("All Metadata":"TabPFN" OR "All Metadata":"tabular foundation model" OR "All Metadata":"tabular foundation models" OR "All Metadata":"prior-data fitted")
AND ("All Metadata":"gradient boosting" OR "All Metadata":"gradient boosted trees" OR "All Metadata":"gradient-boosted trees" OR "All Metadata":"GBDT" OR "All Metadata":"LightGBM" OR "All Metadata":"XGBoost" OR "All Metadata":"CatBoost")
AND ("All Metadata":"missing values" OR "All Metadata":"missing data" OR "All Metadata":"missingness" OR "All Metadata":"incomplete data" OR "All Metadata":"imputation" OR "All Metadata":"MCAR" OR "All Metadata":"MAR" OR "All Metadata":"MNAR" OR "All Metadata":"missing completely at random" OR "All Metadata":"missing at random" OR "All Metadata":"missing not at random")
```

Alle sechs Eingaben (H1 bis H3, jeweils ohne und mit Block D) stehen im Wortlaut in [Suchstrings_Hauptsuche.md](./Suchstrings_Hauptsuche.md), so wie der Nutzer sie am 02.12.2026 zusammengestellt hat.

| Suche | Zeitraum | Treffer ohne D | Treffer mit D |
|---|---|---|---|
| H1 | 2021 bis 2026 | 8 | 15 |
| H2 | 2021 bis 2026 | 10 | 24 |
| H3 | 2016 bis 2026 | 2 732 | 6 696 |

Plausibilität: H1 liegt wie erwartet nicht über H2 (8 und 10, mit D 15 und
24). H3 liegt über der Ergänzungssuche E2 der Vorrecherche (laut Nutzer
2 525 Treffer mit weniger Begriffen und ohne dokumentierten Jahresfilter).

Offen:

- H3 ist mit 2 732 beziehungsweise 6 696 Treffern nicht sichtbar. Der Nutzer
  schlägt vor, H3 bei Bedarf auf „Document Title“ und „Abstract“
  einzugrenzen; das wird den Betreuer gefragt und ist nicht entschieden.
- Wirkung des Kürzels `"MAR"`: Es kann in den Metadaten in anderer Bedeutung
  vorkommen. Probe: H3 ohne `"All Metadata":"MAR"` zählen und vergleichen.
- Gegenprobe mit einer bekannten Arbeit: Zaimoğlu (IEEE IDAP 2026) müsste
  unter den 10 Treffern von H2 sein.
- Die Treffer sind nicht aufgelistet.

### 7.6 Hauptsuche: Trefferzählung in der ACM Digital Library

Stand 02.12.2026 (PC). Suche und Zählung durch den Nutzer in `dl.acm.org` am
02.12.2026; Eingaben, Einstellungen und Zahlen nach seiner Angabe, ohne
Bildschirmfotos. Es wurde nur gezählt, nicht gesichtet.

Einstellungen laut Nutzer: Sammlung „The ACM Full-Text Collection“, nicht
der „ACM Guide to Computing Literature“; Suche über die Feldpräfixe `Title:`
und `Abstract:`; Zeitraum über „Publication Date – Custom Range“, Januar
2021 bis Dezember 2026 für H1 und H2 und Januar 2016 bis Dezember 2026 für
H3. Klammern, AND, OR und Phrasen wurden laut Nutzer wie in Abschnitt 3.0a
verwendet. Seine Angaben, ACM suche standardmäßig im Volltext und
unterstütze die Operatoren unverändert, sind nicht an der ACM-Hilfe geprüft.

Mitgeteilte Eingabe für H1 ohne Block D (jeder Block einmal für `Title:` und
einmal für `Abstract:`, mit OR verbunden):

```text
(Title:("TabPFN" OR "tabular foundation model" OR "tabular foundation models" OR "prior-data fitted")
 OR Abstract:("TabPFN" OR "tabular foundation model" OR "tabular foundation models" OR "prior-data fitted"))
AND (Title:("gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees" OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost")
 OR Abstract:("gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees" OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost"))
AND (Title:("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random")
 OR Abstract:("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random"))
```

Alle sechs Eingaben (H1 bis H3, jeweils ohne und mit Block D) stehen im Wortlaut in [Suchstrings_Hauptsuche.md](./Suchstrings_Hauptsuche.md), so wie der Nutzer sie am 02.12.2026 zusammengestellt hat.

| Suche | Zeitraum | Treffer ohne D | Treffer mit D |
|---|---|---|---|
| H1 | 2021 bis 2026 | 0 | 0 |
| H2 | 2021 bis 2026 | 1 | 2 |
| H3 | 2016 bis 2026 | 60 | 145 |

Die Zahl für H2 war zunächst uneindeutig mitgeteilt; der Nutzer hat am
02.12.2026 auf Nachfrage 1 ohne und 2 mit Block D bestätigt.

Abweichungen und offene Punkte:

- Suchfelder: Titel und Abstract, ohne Schlagwörter. Das ist enger als „All
  Metadata“ in IEEE Xplore und „All fields“ in arXiv; die Trefferzahlen der
  Datenbanken sind deshalb nicht direkt vergleichbar.
- Sammlung: Laut Nutzer (Nachtrag vom 02.12.2026) hat ACM die Suche von sich
  aus auf die Full-Text Collection begrenzt; er hat diese Voreinstellung
  beibehalten und den ACM Guide nicht zusätzlich einbezogen. Nachweise
  anderer Verlage im ACM Guide sind damit nicht erfasst. Dass dies die
  Voreinstellung ist, ist nicht an der ACM-Hilfe geprüft.
- Suchfelder im Vergleich: In IEEE Xplore wurde „All Metadata“ durchsucht,
  in ACM nur Titel und Abstract. Eine Wiederholung der IEEE-Suchen mit Titel
  und Abstract würde beide vergleichbar machen; sie ist nicht durchgeführt.
- Die Treffer sind nicht aufgelistet.

### 7.7 Hauptsuche: Trefferzählung in Web of Science

Stand 02.12.2026 (PC). Suche und Zählung durch den Nutzer in Web of Science
am 02.12.2026; Eingaben, Einstellungen und Zahlen nach seiner Angabe, ohne
Bildschirmfotos. Es wurde nur gezählt, nicht gesichtet.

Einstellungen laut Nutzer: Core Collection, alle Editionen; Feld `TS=`
(Topic); Zeitraum über „Publication Years“, 2021 bis 2026 für H1 und H2 und
2016 bis 2026 für H3. Klammern, AND, OR und Phrasen wie in Abschnitt 3.0a.

Mitgeteilte Eingabe für H1 ohne Block D:

```text
TS=(("TabPFN" OR "tabular foundation model" OR "tabular foundation models" OR "prior-data fitted")
AND ("gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees" OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost")
AND ("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random"))
```

Alle sechs Eingaben (H1 bis H3, jeweils ohne und mit Block D) stehen im Wortlaut in [Suchstrings_Hauptsuche.md](./Suchstrings_Hauptsuche.md), so wie der Nutzer sie am 02.12.2026 zusammengestellt hat.

| Suche | Zeitraum | Treffer ohne D | Treffer mit D |
|---|---|---|---|
| H1 | 2021 bis 2026 | 11 | 17 |
| H2 | 2021 bis 2026 | 22 | 47 |
| H3 | 2016 bis 2026 | 1 374 | 3 759 |

Plausibilität: H1 liegt wie erwartet nicht über H2 (11 und 22, mit D 17 und
47).

Abweichungen und offene Punkte:

- Angaben des Nutzers, nicht an der Hilfe von Web of Science geprüft: `TS=`
  durchsucht Titel, Abstract, Author Keywords und Keywords Plus, nicht den
  Volltext; Anführungszeichen schalten die automatische Lemmatisierung ab.
- Keywords Plus sind von der Datenbank erzeugte Schlagwörter. Treffer können
  deshalb auch Arbeiten sein, die einen Suchbegriff weder im Titel noch im
  Abstract nennen.
- H3 ist mit 1 374 beziehungsweise 3 759 Treffern nicht sichtbar; der Umgang
  damit ist wie bei IEEE Xplore offen.
- Der Zugang des Nutzers zu Web of Science ist damit belegt; über welchen
  Weg (Campusnetz, VPN), ist nicht angegeben.
- Die Treffer sind nicht aufgelistet.

### 7.8 Hauptsuche: Trefferzählung in EBSCOhost

Stand 02.12.2026 (PC). Suche und Zählung durch den Nutzer in EBSCOhost am
02.12.2026; Eingaben, Einstellungen und Zahlen nach seiner Angabe, ohne
Bildschirmfotos. Es wurde nur gezählt, nicht gesichtet.

Einstellungen laut Nutzer: Einzeldatenbank Business Source Complete; Felder
Titel (`TI`), Abstract (`AB`) und Schlagwörter (`KW`); Zeitraum über
„Publication Date“, 01/2021 bis 12/2026 für H1 und H2 und 01/2016 bis
12/2026 für H3; kein Volltextfilter, kein Filter auf begutachtete Arbeiten.

Mitgeteilte Eingabe für H1 ohne Block D (jeder Block je einmal für `TI`,
`AB` und `KW`, mit OR verbunden):

```text
(TI ("TabPFN" OR "tabular foundation model" OR "tabular foundation models" OR "prior-data fitted")
 OR AB ("TabPFN" OR "tabular foundation model" OR "tabular foundation models" OR "prior-data fitted")
 OR KW ("TabPFN" OR "tabular foundation model" OR "tabular foundation models" OR "prior-data fitted"))
AND (TI ("gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees" OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost")
 OR AB ("gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees" OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost")
 OR KW ("gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees" OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost"))
AND (TI ("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random")
 OR AB ("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random")
 OR KW ("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random"))
```

Alle sechs Eingaben (H1 bis H3, jeweils ohne und mit Block D) stehen im Wortlaut in [Suchstrings_Hauptsuche.md](./Suchstrings_Hauptsuche.md), so wie der Nutzer sie am 02.12.2026 zusammengestellt hat.

| Suche | Zeitraum | Treffer ohne D | Treffer mit D |
|---|---|---|---|
| H1 | 2021 bis 2026 | 0 | 0 |
| H2 | 2021 bis 2026 | 0 | 0 |
| H3 | 2016 bis 2026 | 72 | 230 |

Abweichungen und offene Punkte:

- EBSCOhost ist eine Plattform mit mehreren Datenbanken. Durchsucht wurde
  nur Business Source Complete. Welche weiteren EBSCO-Datenbanken über die
  Universität zugänglich sind, ist nicht geprüft.
- Die Erklärung des Nutzers für die Nulltreffer bei H1 und H2 (Business
  Source Complete als wirtschaftswissenschaftliche Fachdatenbank ohne
  aktuelle Grundlagenarbeiten zu Tabular Foundation Models) ist eine
  Deutung und nicht geprüft.
- Die Bedeutung der Feldkürzel `TI`, `AB` und `KW` ist nicht an der
  EBSCO-Hilfe geprüft.
- Die Treffer sind nicht aufgelistet.

### 7.9 Hauptsuche: Trefferzählung in AISeL

Stand 02.12.2026 (PC). Suche und Zählung durch den Nutzer in der AIS
Electronic Library am 02.12.2026; Eingaben, Einstellungen und Zahlen nach
seiner Angabe, ohne Bildschirmfotos. Es wurde nur gezählt, nicht gesichtet.

Einstellungen laut Nutzer: Sammlung „AIS Electronic Library (AISeL)“, alle
Repositories, ohne Filter „Peer-reviewed only“; Advanced Search, Feld „All
Fields“; je Block eine Suchzeile, die Zeilen mit AND verknüpft; Zeitraum
über „Date Range“, 01.01.2021 bis 31.12.2026 für H1 und H2 und 01.01.2016
bis 31.12.2026 für H3.

Mitgeteilte Eingabe für H1 ohne Block D:

```text
("TabPFN" OR "tabular foundation model" OR "tabular foundation models" OR "prior-data fitted")
AND ("gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees" OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost")
AND ("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random")
```

Alle sechs Eingaben (H1 bis H3, jeweils ohne und mit Block D) stehen im Wortlaut in [Suchstrings_Hauptsuche.md](./Suchstrings_Hauptsuche.md), so wie der Nutzer sie am 02.12.2026 zusammengestellt hat.

| Suche | Zeitraum | Treffer ohne D | Treffer mit D |
|---|---|---|---|
| H1 | 2021 bis 2026 | 2 | 2 |
| H2 | 2021 bis 2026 | 3 | 3 |
| H3 | 2016 bis 2026 | 165 | 317 |

Plausibilität: H1 liegt wie erwartet nicht über H2 (2 und 3).

Abweichungen und offene Punkte:

- Suchfeld: „All Fields“ schließt laut Nutzer den Volltext ein, weil AISeL
  kein gemeinsames Feld für Titel, Abstract und Schlagwörter anbietet. Die
  Suche ist damit breiter als in den übrigen Datenbanken; Treffer, die einen
  Begriff nur im Volltext nennen, sind möglich und beim Sichten von Titel und
  Abstract auszusortieren. Nicht an der AISeL-Hilfe geprüft.
- Angabe des Nutzers, nicht geprüft: Feldpräfixe wie `title:(…)` in einer
  Suchzeile führten zu null Treffern oder zu einer zu langen Adresse.
- Wie die Oberfläche ein OR innerhalb einer Suchzeile auswertet, ist nicht an
  der Hilfe geprüft (wie bei arXiv, Abschnitt 7.4).
- Die Treffer sind nicht aufgelistet.

### 7.10 Stand der Trefferzählung über alle Datenbanken

Stand 02.12.2026 (PC). Alle sieben Datenbanken der Hauptsuche sind gezählt
(Übersicht in Abschnitt 3.0a). Die Zahlen sind nicht addierbar: Dieselbe
Arbeit kann in mehreren Datenbanken vorkommen, und die durchsuchten Felder
unterscheiden sich.

| Datenbank | Durchsuchte Felder |
|---|---|
| DBLP | bibliografische Angaben, keine Abstracts |
| arXiv | All fields |
| IEEE Xplore | All Metadata |
| ACM Digital Library | Titel und Abstract, nur Full-Text Collection |
| Web of Science | Topic (Titel, Abstract, Author Keywords, Keywords Plus), Core Collection |
| EBSCOhost | Titel, Abstract, Schlagwörter, nur Business Source Complete |
| AISeL | All Fields, laut Nutzer einschließlich Volltext |

Vor dem Sichten zu klären: der Umgang mit den großen Treffermengen von H3
in IEEE Xplore (2 732) und Web of Science (1 374), die Rolle von Block D und
ob die Suchfelder angeglichen werden.
Die Eingaben aller Suchen stehen im Wortlaut in
[Suchstrings_Hauptsuche.md](./Suchstrings_Hauptsuche.md), für DBLP in
Abschnitt 7.3. Sie sind vom Nutzer zusammengestellt und nicht aus dem
Suchverlauf der Datenbanken kopiert.

**Vorgaben des Lehrstuhls zu Suchfeldern (geprüft am 02.12.2026 am PDF
„Forschungsmethoden der Wirtschaftsinformatik“ in `Methodik/`, Poss und
Kern).** Eine Vorgabe, ob im Volltext zu suchen ist, enthalten die Folien
nicht. Sie enthalten:

- Folie 14: „Suchfelder festlegen“ ist ein eigener Schritt des Vorgehens.
  Jede Einschränkung des Suchraums (Quellen, Jahrgänge, Sprache) und jeder
  Ausschluss ist eine methodische Entscheidung und wird mit Anzahl und Grund
  dokumentiert.
- Folie 16: „TI/AB/KW“ als Feldsuche in Titel, Abstract und Keywords; die
  Syntax ist je Datenbank anzupassen. Der Beispielsuchterm ist mit „Felder:
  Titel, Abstract, Keywords – Zeitraum: 2010–2026 – Sprache: Englisch,
  Deutsch“ dokumentiert. Dokumentiert wird der finale Term mit dem Hinweis,
  dass er iterativ entwickelt wurde.
- Folie 19: Das Beispiel eines Such-Logs hat die Spalten Datum, Datenbank,
  Suchterm (gekürzt), Felder, Treffer und Übernommen. Die Felder
  unterscheiden sich dort je Datenbank: Scopus „TI/AB/KW“, AISeL „Volltext“,
  IEEE Xplore „TI/AB“. Dokumentiert wird die methodische Entscheidung
  (Suchterm, Felder, Datum, Trefferzahl, Auswahl), nicht die
  werkzeugtechnische Umsetzung; die vollständige Tabelle gehört in den
  Anhang.

Folgerungen für die eigene Suche: Die Suche in Titel, Abstract und
Schlagwörtern entspricht dem Beispiel der Folien. Unterschiedliche Felder je
Datenbank und eine Volltextsuche in AISeL kommen im Beispiel der Folien
selbst vor. In der Unterlage für den Betreuer fehlt bisher die Angabe der
Sprache. Berichtigung: AISeL bietet laut Nutzer mehrere Suchfelder, aber kein
gemeinsames Feld für Titel, Abstract und Schlagwörter; die frühere
Formulierung, es gebe nur „All Fields“, war falsch.

## 8. Rückwärts- und Vorwärtssuche

| Datum | Ausgangsarbeit | Richtung | Geprüft | Neue Kandidaten |
|---|---|---|---|---|
| | | | | |

## 8a. Grundlagen und gezielte Ergänzungen

Getrennt von den FF1-Suchläufen festhalten, wofür eine Quelle benötigt wird
und wie sie tatsächlich verfügbar wurde. Für Bestand aus der Zeit vor dem
Neustart genügt etwa „vorhandener Bestand/Exposé; ursprünglicher Fundweg
nicht dokumentiert“. Bei neuer Suche Datenbank und genaue Eingabe angeben,
bei Zitationssuche die Ausgangsarbeit und Richtung. Keine nachträglichen
Suchdaten erfinden. Für eine Aufnahme in die FF1-Synthese gelten zusätzlich
die Kriterien aus Abschnitt 5; die entsprechenden Auswahlzahlen stehen in
Abschnitt 9.

| Datum der Zuordnung | Quelle | Thema/Zweck | Tatsächlicher Fundweg oder Bestand | Volltext/Fundstelle geprüft? | FF1-relevant? |
|---|---|---|---|---|---|
| | | | | | |

## 9. Auswahlzahlen

| Stufe | Anzahl |
|---|---|
| Treffer aus Datenbanken | |
| Zusätzlich aus Rückwärts- und Vorwärtssuche | |
| Zusätzlich gezielt aus vorhandenem Bestand ergänzt | |
| Nach Entfernen von Dubletten | |
| Nach Titel- und Abstractscreening | |
| Nach Volltextprüfung in der Synthese | |

## 10. Ausgeschlossene Volltexte

| Arbeit | Kriterium | Begründung |
|---|---|---|
| | | |
