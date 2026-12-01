# Applied Machine Learning -- Themenfindung

**Master Artificial Intelligence \| WS 2026/27 \| Zweierprojekt**

> Arbeitsstand: Diskussionsgrundlage zur gemeinsamen Themenauswahl. Der Datensatz ist mit dem Professor abgestimmt. Die Forschungsfragen und Methoden sind Vorschläge, keine bereits bestätigten Ergebnisse.

## 1. Datensatz und Rahmenbedingungen

**Productivity Prediction of Garment Employees** -- reale Produktionsdaten aus der Bekleidungsfertigung (Nähen und Endbearbeitung), 1.197 Beobachtungen, 14 Eingangsvariablen und eine kontinuierliche Zielvariable (`actual_productivity`). Die Beobachtungen beziehen sich auf Produktionsteams, nicht auf einzelne Beschäftigte.

-   [Kaggle-Datensatz](https://www.kaggle.com/datasets/ishadss/productivity-prediction-of-garment-employees)
-   [UCI -- Originaldatenquelle und Variablenbeschreibung](https://archive.ics.uci.edu/dataset/597/productivity+prediction+of+garment+employees)
-   Modulvorgabe: wissenschaftliche Bearbeitung, Literaturrecherche, CRISP-DM und funktionsfähiger Demonstrator. Abschlussvortrag: maximal 30 Minuten, Diskussion: 10 Minuten.

## 2. Mögliche Projektthemen

### Thema 1 -- Verbesserung der Produktivitätsplanung durch ML (Favorit)

**Forschungsfrage:** Inwiefern kann Supervised Machine Learning die Genauigkeit der Produktivitätsprognose gegenüber einfachen Referenzverfahren verbessern und dadurch die Produktionsplanung unterstützen?

**Untersuchungsgrößen:** Soll- und Ist-Produktivität, Teamgröße, Standardzeit (SMV), Abteilung, Produktwechsel und historische Teamproduktivität. Vergleich der Prognosefehler verschiedener Modelle und Feature-Sets.

**ML-Methodik:** Regression (Ridge, Random Forest, Gradient Boosting), Feature Engineering, chronologische Validierung.

**Demonstrator:** Eingabe geplanter Produktionsparameter; Ausgabe der erwarteten Produktivität und Soll-Abweichung.

**Aufwand:** Mittel \| **Praxisbezug:** Sehr hoch.

### Thema 2 -- KI-basiertes Frühwarnsystem für Produktionszielverfehlungen

**Forschungsfrage:** Wie zuverlässig lassen sich drohende Unterschreitungen der geplanten Produktivität anhand vorab verfügbarer Produktionsdaten erkennen?

**Untersuchungsgrößen:** Zielerreichung (`actual_productivity < targeted_productivity`), Teamgröße, SMV, Abteilung, historische Zielverfehlungen; Precision, Recall und Fehlalarme.

**ML-Methodik:** Binäre Klassifikation (logistische Regression, Random Forest, Gradient Boosting), Schwellenwertoptimierung und Prüfung des Klassenungleichgewichts.

**Demonstrator:** Warnsystem mit geschätztem Risiko einer Zielverfehlung.

**Aufwand:** Mittel \| **Praxisbezug:** Sehr hoch.

### Thema 3 -- Produktivitätsrelevante Einflussfaktoren mittels Explainable AI

**Forschungsfrage:** Welche Produktionsparameter besitzen die höchste prädiktive Bedeutung für die tatsächliche Produktivität, und wie stabil sind diese Ergebnisse zwischen Modellen und Abteilungen?

**Untersuchungsgrößen:** Teamgröße, SMV, Soll-Produktivität, Produktwechsel, WIP, Überstunden, Anreize und Stillstände; globale und lokale Feature-Bedeutung.

**ML-Methodik:** Regression, SHAP, Permutation Importance; Vergleich der Erklärungen auf ungesehenen Daten.

**Demonstrator:** Produktivitätsprognose mit Visualisierung der wichtigsten Beiträge zur jeweiligen Vorhersage.

**Aufwand:** Mittel \| **Praxisbezug:** Hoch. Prädiktive Bedeutung ist kein Kausalnachweis.

### Thema 4 -- Datenbasierte Unterstützung der Personaleinsatzplanung

**Forschungsfrage:** Wie gut lassen sich Zusammenhänge zwischen Personalbesetzung, Arbeitsbedingungen und erreichbarer Produktivität durch ML modellieren?

**Untersuchungsgrößen:** Teamgröße, Überstunden pro Mitarbeiter, SMV, Abteilung, Produktwechsel und Ist-Produktivität; plausible Personalszenarien.

**ML-Methodik:** Regression, Feature Engineering und explorative Szenarioanalyse.

**Demonstrator:** Vergleich prognostizierter Produktivität bei unterschiedlichen plausiblen Personalbesetzungen.

**Aufwand:** Hoch \| **Praxisbezug:** Hoch. Ohne zusätzliche Daten zu Kosten, Kapazitätsgrenzen und kausalen Effekten keine belastbare Personaloptimierung.

### Thema 5 -- Analyse von Produktionsstörungen und Materialfluss

**Forschungsfrage:** Welchen zusätzlichen Prognosewert besitzen Informationen über Produktionsunterbrechungen, unfertige Erzeugnisse und Produktwechsel?

**Untersuchungsgrößen:** `idle_time`, `idle_men`, `wip`, `no_of_style_change`, WIP pro Mitarbeiter, Anteil unbeschäftigter Mitarbeiter und Ist-Produktivität.

**ML-Methodik:** Regression, Feature Engineering, Ablationsstudie (Modelle mit und ohne Störungs- und Materialflussmerkmale).

**Demonstrator:** Vergleich von Produktivitätsschätzungen mit unterschiedlichen Informationsständen.

**Aufwand:** Mittel \| **Praxisbezug:** Hoch. Ohne Erfassungszeitpunkte ist die Analyse mit Tagesendwerten keine nachgewiesene Echtzeitprognose.

### Thema 6 -- Generalisierbarkeit über Produktionsbereiche und Teams

**Forschungsfrage:** Inwiefern lassen sich Produktivitätsmodelle auf andere Produktionsteams oder Produktionsabteilungen übertragen?

**Untersuchungsgrößen:** Abteilung, Teamnummer, SMV, Teamgröße, Produktivitätsverteilungen und gruppenspezifische Prognosefehler.

**ML-Methodik:** Regression, Vergleich globaler und abteilungsspezifischer Modelle, gruppenbasierte und chronologische Validierung; separate Tests auf unbekannten Teams.

**Demonstrator:** Vergleich der Modellgüte für unterschiedliche Teams und Abteilungen.

**Aufwand:** Mittel bis hoch \| **Praxisbezug:** Hoch. Kleine Teilstichproben und Unterschiede zwischen Abteilungen können die Aussagekraft begrenzen.

## 3. Themenvergleich

  --------------------------------------------------------------------------------------------------------------------------------
  Thema                       ML-Aufgabe         Wissenschaftlicher Schwerpunkt      Aufwand        Demonstrator
  --------------------------- ------------------ ----------------------------------- -------------- ------------------------------
  1\. Produktivitätsplanung   Regression         Prognosegüte, Feature Engineering   Mittel         Planungsassistent

  2\. Frühwarnsystem          Klassifikation     Zielverfehlung, Schwellenwerte      Mittel         Risikowarnung

  3\. Explainable AI          Regression + XAI   Erklärbarkeit                       Mittel         SHAP-Dashboard

  4\. Personaleinsatz         Regression         Szenarioanalyse                     Hoch           Personal-Simulator

  5\. Produktionsstörungen    Regression         Zusätzlicher Informationswert       Mittel         Prozessanalyse

  6\. Generalisierbarkeit     Regression         Modelltransfer                      Mittel--hoch   Modellvergleich nach Gruppen
  --------------------------------------------------------------------------------------------------------------------------------

**Empfehlung:** Thema 1 als Kernprojekt, Thema 3 als optionale Vertiefung und Thema 2 als optionale Demonstratorfunktion. Die Aufwandsbewertung ist eine qualitative Einschätzung, noch keine empirische Bewertung.

## 4. Vertiefung: Produktivitätsplanung (Top-Idee)

### 4.1 Arbeitstitel und Problemstellung

**Machine-Learning-basierte Produktivitätsprognose zur Unterstützung der Produktionsplanung in der Bekleidungsindustrie**

*Machine Learning-Based Productivity Forecasting for Improved Production Planning in the Garment Manufacturing Industry*

Schwankungen der tatsächlichen Produktivität erschweren die Kapazitäts- und Produktionsplanung. Ein ML-Modell soll die erwartete Teamproduktivität unter bekannten Produktionsbedingungen schätzen und mögliche Abweichungen vom Produktionsziel sichtbar machen.

### 4.2 Forschungsfragen

  ----------------------------------------------------------------------------------------------------------------------------
  ID                                  Forschungsfrage
  ----------------------------------- ----------------------------------------------------------------------------------------
  RQ0                                 Inwiefern verbessert ML die Prognosegenauigkeit gegenüber einfachen Referenzverfahren?

  RQ1                                 Welchen Mehrwert liefern Datenaufbereitung und Feature Engineering?

  RQ2                                 Welche Regressionsmodelle eignen sich am besten für die Produktivitätsprognose?

  RQ3 (optional)                      Welche Merkmale besitzen die höchste prädiktive Bedeutung?
  ----------------------------------------------------------------------------------------------------------------------------

### 4.3 Hypothesen

-   H1: ML-Modelle erzielen einen niedrigeren MAE als einfache Referenzmodelle.
-   H2: Nichtlineare Ensemble-Modelle erzielen eine höhere Prognosegüte als lineare Modelle.
-   H3: Historische Teammerkmale verbessern die Prognose gegenüber ausschließlich aktuellen Planungsmerkmalen.
-   H4: Zusätzliche Prozessinformationen verbessern die retrospektive Schätzgüte; ihr Nutzen für eine echte Vorabprognose hängt von ihrer Verfügbarkeit ab.

### 4.4 Vorgehen nach CRISP-DM

  -----------------------------------------------------------------------------------------------------------------------------------------------------
  Phase                               Arbeitsschritte
  ----------------------------------- -----------------------------------------------------------------------------------------------------------------
  Business Understanding              Prognosezeitpunkt, Forschungsfragen, betrieblicher Nutzen und Erfolgskriterien definieren.

  Data Understanding                  Datenqualität, fehlende Werte, Soll-Ist-Abweichungen, zeitliche und abteilungsspezifische Muster untersuchen.

  Data Preparation                    Kategorien bereinigen, fehlende Werte behandeln, Encoding, historische Features und zeitliche Splits erstellen.

  Modeling                            Baselines und Regressionsmodelle trainieren, Feature-Sets vergleichen, Hyperparameter optimieren.

  Evaluation                          Ungesehene Testdaten, Prognosefehler, Vergleich mit Baselines, Fehleranalyse nach Abteilung; optional SHAP.

  Deployment                          Streamlit-Demonstrator mit trainierter Pipeline und dokumentierten Eingabegrenzen.
  -----------------------------------------------------------------------------------------------------------------------------------------------------

### 4.5 Feature-Sets und Prognosezeitpunkt

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Feature-Set               Inhalt                                                                                                         Zweck
  ------------------------- -------------------------------------------------------------------------------------------------------------- --------------------------------------
  A -- Planungsdaten        Datum, Abteilung, Team, Soll-Produktivität, SMV, geplante Teamgröße und Produktwechsel, soweit vorab bekannt   Realistische Vorabprognose

  B -- Planung + Historie   A plus vergangene Teamproduktivität, historische Zielerreichung und Trends                                     Mehrwert historischer Daten

  C -- Prozessdaten         B plus WIP, Stillstände, Überstunden und Anreize, sofern vorhanden                                             Retrospektiver Informationsvergleich
  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

**Data Leakage:** Die Datenbeschreibung belegt nicht für alle Variablen, wann sie verfügbar sind. Tagesendwerte dürfen nicht als vorab bekannte Informationen behandelt werden. Feature-Set C ist daher zunächst nur eine retrospektive Analyse, keine operative Frühprognose. Historische Merkmale dürfen ausschließlich aus früheren Tagen berechnet werden. Fehlende WIP-Werte sind auf strukturelle Ursachen zu prüfen.

### 4.6 Experimentdesign

1.  **Referenzmodelle:** Historischer Mittelwert (Dummy Regressor), historische Teamproduktivität und Soll-Produktivität als zusätzliche Referenz. Ein Sollwert ist nicht zwingend eine Prognose; deshalb ist der Soll-Ist-Vergleich allein kein Beweis verbesserter Planung.
2.  **Modellvergleich:** Ridge Regression, Random Forest und Gradient Boosting auf identischen Splits und Feature-Sets; optional SVR oder XGBoost.
3.  **Feature-Experimente:** Vergleich A/B/C unter gleichen Validierungsbedingungen. Zusätzliche Features nur übernehmen, wenn sie einen nachweisbaren Nutzen liefern.
4.  **Optimierung:** Hyperparameter der besten Kandidaten ausschließlich anhand chronologischer Validierungsdaten auswählen.
5.  **Finale Evaluation:** Einmalige Bewertung auf zurückgehaltenen, zeitlich späteren Testdaten. Beobachtungen desselben Tages gemeinsam zuordnen. Vorverarbeitung ausschließlich auf Trainingsdaten fitten.

### 4.7 Evaluationsmetriken

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Metrik                              Bedeutung
  ----------------------------------- ------------------------------------------------------------------------------------------------------------------------------
  MAE (primär)                        Mittlere absolute Prognoseabweichung; bei Produktivitätswerten als Anteil ergibt MAE × 100 die Abweichung in Prozentpunkten.

  RMSE                                Bestraft größere Fehler stärker.

  R²                                  Modellgüte gegenüber der Mittelwertreferenz; kann auf Testdaten negativ sein.

  Planning Accuracy                   Anteil der Prognosen innerhalb einer vorab definierten Toleranz, z. B. ±5 Prozentpunkte (Vorschlag, kein Industriestandard).

  Precision / Recall (optional)       Qualität der aus der Regression abgeleiteten Warnung bei Zielverfehlung.
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------

### 4.8 Demonstrator

Streamlit-Anwendung mit folgenden Funktionen:

-   Eingabe der zum Prognosezeitpunkt verfügbaren Produktionsparameter.
-   Ausgabe der prognostizierten Produktivität und Abweichung vom Sollwert.
-   Optional: Warnhinweis bei erwarteter Zielverfehlung und SHAP-Erklärung.
-   Darstellung der Modellgüte auf Testdaten und Hinweis auf Grenzen der Prognose.

**Illustratives Beispiel (keine Modellergebnisse):** Soll-Produktivität 80 %, prognostizierte Produktivität 74 %, erwartete Abweichung −6 Prozentpunkte. Hinweis: mögliche Zielverfehlung.

### 4.9 Grenzen und wissenschaftliche Abgrenzung

Die Stichprobe ist relativ klein und die Übertragbarkeit auf andere Unternehmen ist nicht nachgewiesen. Beobachtungsdaten erlauben keine sicheren kausalen Aussagen. Die wissenschaftliche Abgrenzung soll insbesondere durch realistische Informationsverfügbarkeit, chronologische Validierung und Vergleich mit einfachen Referenzverfahren erfolgen. Ob diese Kombination bereits in der Literatur untersucht wurde, ist noch zu recherchieren.

## 5. Gemeinsame Entscheidungen vor Projektstart

-   [ ] Übergeordnetes Projektthema auswählen.
-   [ ] CSV laden und explorative Datenanalyse durchführen.
-   [ ] Prognosezeitpunkt und tatsächlich verfügbare Merkmale klären.
-   [ ] Forschungsfragen anhand der Daten und Literatur finalisieren.
-   [ ] Modelle, Metriken und Teststrategie festlegen.
-   [ ] Optionale Erweiterungen (XAI / Frühwarnung) nach Aufwand priorisieren.
-   [ ] Aufgabenverteilung im Zweierteam abstimmen.

## 6. Quellen und methodische Orientierung

-   [UCI Machine Learning Repository -- Productivity Prediction of Garment Employees](https://archive.ics.uci.edu/dataset/597/productivity+prediction+of+garment+employees), inklusive Verweis auf die Originalpublikation.
-   [Kaggle -- Productivity Prediction of Garment Employees](https://www.kaggle.com/datasets/ishadss/productivity-prediction-of-garment-employees).
-   Vorlesungsunterlagen: *VL01 Projektthemen und Rahmenbedingungen*, insbesondere Folien 3--4 und 27.
-   Beispielprojekt des Moduls: *AI Estimated Assembly Time Forecasting for Engineering-to-Order Manufacturing* (methodische Orientierung für Forschungsfragen und Referenzvergleich).

**Status:** Konzeptphase. Die CSV wurde für diese Themenübersicht noch nicht empirisch ausgewertet. Modelle, Hypothesen, Aufwand und Demonstrator sind vorläufige Vorschläge.
