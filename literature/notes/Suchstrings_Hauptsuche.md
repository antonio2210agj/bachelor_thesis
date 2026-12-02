# Suchstrings der Hauptsuche im Wortlaut

Ergänzung zum [Suchprotokoll](./Suchprotokoll.md), Abschnitte 7.4 bis 7.6.
Material für Anhang A.

Stand 02.12.2026 (PC). Die folgenden Eingaben und Zahlen hat der Nutzer am
02.12.2026 als zusammengestellten Text mitgeteilt. Sie sind nicht aus dem
Suchverlauf der Datenbanken kopiert und nicht an den Datenbanken geprüft.
Übernommen ist der Text unverändert, entfernt wurden nur Formatierungsreste.

Hinweise:

- arXiv: In der erweiterten Suche stand laut Nutzer jeder geklammerte Block
  in einer eigenen Suchzeile, die Zeilen waren mit AND verknüpft. Die
  Darstellung unten als ein zusammenhängender String gibt die Logik wieder,
  nicht die Eingabemaske.
- ACM Digital Library, H2 ohne Block D: Unten stehen 0 Treffer. Auf Nachfrage
  hat der Nutzer am 02.12.2026 1 Treffer ohne und 2 mit Block D genannt;
  diese Zahl steht im Suchprotokoll und in der Übersicht. Der Widerspruch ist
  an der Datenbank zu klären.
- DBLP: Die Teilsuchen stehen im Suchprotokoll, Abschnitt 7.3.
- Web of Science, EBSCOhost und AISeL: Im Wortlaut liegt bisher nur die
  Eingabe für H1 ohne Block D vor (Suchprotokoll, Abschnitte 7.7 bis 7.9).

---

## 1. arXiv

- **Abfragedatum:** 02.12.2026
- **Suchfelder / Modus:** Advanced Search – *All fields* (Titel, Abstract, Comments)
- **Zeitraum:** H1 & H2: `2021–2026` | H3: `2016–2026`
- **Treffer (`ohne D (mit D)`):** H1: `5 (8)` | H2: `36 (69)` | H3: `174 (462)`

### H1 (2021–2026)

- **Ohne Block D (5 Treffer):**

```
("TabPFN" OR "tabular foundation model" OR "tabular foundation models" OR "prior-data fitted") AND ("gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees" OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost") AND ("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random")
```

- **Mit Block D (8 Treffer):**

```
("TabPFN" OR "tabular foundation model" OR "tabular foundation models" OR "prior-data fitted") AND ("gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees" OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost") AND ("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random" OR "data quality" OR "noisy data" OR "noise" OR "outliers" OR "corruption")
```

### H2 (2021–2026)

- **Ohne Block D (36 Treffer):**

```
("TabPFN" OR "tabular foundation model" OR "tabular foundation models" OR "prior-data fitted") AND ("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random")
```

- **Mit Block D (69 Treffer):**

```
("TabPFN" OR "tabular foundation model" OR "tabular foundation models" OR "prior-data fitted") AND ("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random" OR "data quality" OR "noisy data" OR "noise" OR "outliers" OR "corruption")
```

### H3 (2016–2026)

- **Ohne Block D (174 Treffer):**

```
("gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees" OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost") AND ("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random")
```

- **Mit Block D (462 Treffer):**

```
("gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees" OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost") AND ("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random" OR "data quality" OR "noisy data" OR "noise" OR "outliers" OR "corruption")
```

## 2. IEEE Xplore

- **Abfragedatum:** 02.12.2026
- **Suchfelder / Modus:** Command Search – `"All Metadata"` (Titel, Abstract, Keywords)
- **Zeitraum:** H1 & H2: `2021–2026` | H3: `2016–2026`
- **Treffer (`ohne D (mit D)`):** H1: `8 (15)` | H2: `10 (24)` | H3: `2.732 (6.696)`

### H1 (2021–2026)

- **Ohne Block D (8 Treffer):**

```
("All Metadata":"TabPFN" OR "All Metadata":"tabular foundation model" OR "All Metadata":"tabular foundation models" OR "All Metadata":"prior-data fitted") AND ("All Metadata":"gradient boosting" OR "All Metadata":"gradient boosted trees" OR "All Metadata":"gradient-boosted trees" OR "All Metadata":"GBDT" OR "All Metadata":"LightGBM" OR "All Metadata":"XGBoost" OR "All Metadata":"CatBoost") AND ("All Metadata":"missing values" OR "All Metadata":"missing data" OR "All Metadata":"missingness" OR "All Metadata":"incomplete data" OR "All Metadata":"imputation" OR "All Metadata":"MCAR" OR "All Metadata":"MAR" OR "All Metadata":"MNAR" OR "All Metadata":"missing completely at random" OR "All Metadata":"missing at random" OR "All Metadata":"missing not at random")
```

- **Mit Block D (15 Treffer):**

```
("All Metadata":"TabPFN" OR "All Metadata":"tabular foundation model" OR "All Metadata":"tabular foundation models" OR "All Metadata":"prior-data fitted") AND ("All Metadata":"gradient boosting" OR "All Metadata":"gradient boosted trees" OR "All Metadata":"gradient-boosted trees" OR "All Metadata":"GBDT" OR "All Metadata":"LightGBM" OR "All Metadata":"XGBoost" OR "All Metadata":"CatBoost") AND ("All Metadata":"missing values" OR "All Metadata":"missing data" OR "All Metadata":"missingness" OR "All Metadata":"incomplete data" OR "All Metadata":"imputation" OR "All Metadata":"MCAR" OR "All Metadata":"MAR" OR "All Metadata":"MNAR" OR "All Metadata":"missing completely at random" OR "All Metadata":"missing at random" OR "All Metadata":"missing not at random" OR "All Metadata":"data quality" OR "All Metadata":"noisy data" OR "All Metadata":"noise" OR "All Metadata":"outliers" OR "All Metadata":"corruption")
```

### H2 (2021–2026)

- **Ohne Block D (10 Treffer):**

```
("All Metadata":"TabPFN" OR "All Metadata":"tabular foundation model" OR "All Metadata":"tabular foundation models" OR "All Metadata":"prior-data fitted") AND ("All Metadata":"missing values" OR "All Metadata":"missing data" OR "All Metadata":"missingness" OR "All Metadata":"incomplete data" OR "All Metadata":"imputation" OR "All Metadata":"MCAR" OR "All Metadata":"MAR" OR "All Metadata":"MNAR" OR "All Metadata":"missing completely at random" OR "All Metadata":"missing at random" OR "All Metadata":"missing not at random")
```

- **Mit Block D (24 Treffer):**

```
("All Metadata":"TabPFN" OR "All Metadata":"tabular foundation model" OR "All Metadata":"tabular foundation models" OR "All Metadata":"prior-data fitted") AND ("All Metadata":"missing values" OR "All Metadata":"missing data" OR "All Metadata":"missingness" OR "All Metadata":"incomplete data" OR "All Metadata":"imputation" OR "All Metadata":"MCAR" OR "All Metadata":"MAR" OR "All Metadata":"MNAR" OR "All Metadata":"missing completely at random" OR "All Metadata":"missing at random" OR "All Metadata":"missing not at random" OR "All Metadata":"data quality" OR "All Metadata":"noisy data" OR "All Metadata":"noise" OR "All Metadata":"outliers" OR "All Metadata":"corruption")
```

### H3 (2016–2026)

- **Ohne Block D (2.732 Treffer):**

```
("All Metadata":"gradient boosting" OR "All Metadata":"gradient boosted trees" OR "All Metadata":"gradient-boosted trees" OR "All Metadata":"GBDT" OR "All Metadata":"LightGBM" OR "All Metadata":"XGBoost" OR "All Metadata":"CatBoost") AND ("All Metadata":"missing values" OR "All Metadata":"missing data" OR "All Metadata":"missingness" OR "All Metadata":"incomplete data" OR "All Metadata":"imputation" OR "All Metadata":"MCAR" OR "All Metadata":"MAR" OR "All Metadata":"MNAR" OR "All Metadata":"missing completely at random" OR "All Metadata":"missing at random" OR "All Metadata":"missing not at random")
```

- **Mit Block D (6.696 Treffer):**

```
("All Metadata":"gradient boosting" OR "All Metadata":"gradient boosted trees" OR "All Metadata":"gradient-boosted trees" OR "All Metadata":"GBDT" OR "All Metadata":"LightGBM" OR "All Metadata":"XGBoost" OR "All Metadata":"CatBoost") AND ("All Metadata":"missing values" OR "All Metadata":"missing data" OR "All Metadata":"missingness" OR "All Metadata":"incomplete data" OR "All Metadata":"imputation" OR "All Metadata":"MCAR" OR "All Metadata":"MAR" OR "All Metadata":"MNAR" OR "All Metadata":"missing completely at random" OR "All Metadata":"missing at random" OR "All Metadata":"missing not at random" OR "All Metadata":"data quality" OR "All Metadata":"noisy data" OR "All Metadata":"noise" OR "All Metadata":"outliers" OR "All Metadata":"corruption")
```

## 3. ACM Digital Library

- **Abfragedatum:** 02.12.2026
- **Suchfelder / Modus:** Advanced Search – `Title` und `Abstract` (*The ACM Full-Text Collection*)
- **Zeitraum:** H1 & H2: `Jan 2021 – Dec 2026` | H3: `Jan 2016 – Dec 2026`
- **Treffer (`ohne D (mit D)`):** H1: `0 (0)` | H2: `0 (2)` | H3: `60 (145)`

### H1 (Jan 2021 – Dec 2026)

- **Ohne Block D (0 Treffer):**

```
(Title:("TabPFN" OR "tabular foundation model" OR "tabular foundation models" OR "prior-data fitted") OR Abstract:("TabPFN" OR "tabular foundation model" OR "tabular foundation models" OR "prior-data fitted")) AND (Title:("gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees" OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost") OR Abstract:("gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees" OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost")) AND (Title:("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random") OR Abstract:("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random"))
```

- **Mit Block D (0 Treffer):**

```
(Title:("TabPFN" OR "tabular foundation model" OR "tabular foundation models" OR "prior-data fitted") OR Abstract:("TabPFN" OR "tabular foundation model" OR "tabular foundation models" OR "prior-data fitted")) AND (Title:("gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees" OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost") OR Abstract:("gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees" OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost")) AND (Title:("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random" OR "data quality" OR "noisy data" OR "noise" OR "outliers" OR "corruption") OR Abstract:("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random" OR "data quality" OR "noisy data" OR "noise" OR "outliers" OR "corruption"))
```

### H2 (Jan 2021 – Dec 2026)

- **Ohne Block D (0 Treffer):**

```
(Title:("TabPFN" OR "tabular foundation model" OR "tabular foundation models" OR "prior-data fitted") OR Abstract:("TabPFN" OR "tabular foundation model" OR "tabular foundation models" OR "prior-data fitted")) AND (Title:("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random") OR Abstract:("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random"))
```

- **Mit Block D (2 Treffer):**

```
(Title:("TabPFN" OR "tabular foundation model" OR "tabular foundation models" OR "prior-data fitted") OR Abstract:("TabPFN" OR "tabular foundation model" OR "tabular foundation models" OR "prior-data fitted")) AND (Title:("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random" OR "data quality" OR "noisy data" OR "noise" OR "outliers" OR "corruption") OR Abstract:("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random" OR "data quality" OR "noisy data" OR "noise" OR "outliers" OR "corruption"))
```

### H3 (Jan 2016 – Dec 2026)

- **Ohne Block D (60 Treffer):**

```
(Title:("gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees" OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost") OR Abstract:("gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees" OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost")) AND (Title:("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random") OR Abstract:("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random"))
```

- **Mit Block D (145 Treffer):**

```
(Title:("gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees" OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost") OR Abstract:("gradient boosting" OR "gradient boosted trees" OR "gradient-boosted trees" OR "GBDT" OR "LightGBM" OR "XGBoost" OR "CatBoost")) AND (Title:("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random" OR "data quality" OR "noisy data" OR "noise" OR "outliers" OR "corruption") OR Abstract:("missing values" OR "missing data" OR "missingness" OR "incomplete data" OR "imputation" OR "MCAR" OR "MAR" OR "MNAR" OR "missing completely at random" OR "missing at random" OR "missing not at random" OR "data quality" OR "noisy data" OR "noise" OR "outliers" OR "corruption"))
```
