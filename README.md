"# Reverse — Reverse Engineering & Code Quality Analysis

**Progetto Universitario — Analisi e Metriche di Qualità del Software**

Autori: Gabriele Anteghini (859769), Federico Salvo (851620)

---

## Overview

**Reverse** è un progetto di analisi di qualità del software che si concentra sul reverse engineering e sulla valutazione quantitativa di metriche di qualità da molteplici tool di analisi statica. L'obiettivo è comparare e integrare metriche provenienti da tre diversi tool:

1. **ARCAN** (Architecture Analysis)
2. **JArchitect**
3. **SonarQube**

Il progetto include visualizzazioni, analisi comparative, e relazioni dettagliate sulla qualità architettonica e di manutenibilità del software.

---

## Contenuto del Progetto

### File Principali

- **`reverse.ipynb`** — Notebook Jupyter principale con analisi integrata dei dataset di metriche
- **`ESSRE_859769_851620_code.ipynb`** — Notebook aggiuntivo con esperimenti e codice complementare
- **`Relazione_859769_851620.pdf`** — Relazione dettagliata (in italiano) con findings e conclusioni
- **`Analisi Progetti.xlsx`** — Foglio di calcolo con dati sintetici e pivot tables

### Dataset di Metriche (CSV)

Tre file CSV contenenti metriche provenienti da tool diversi, tutti analizzanti il progetto **FudanSELab/Train-ticket** (41 moduli, ~51K LOC):

#### 1. **arcan.csv** — Metriche ARCAN (Architecture Analysis)
- **Colonne**: Project, MS, AS, CD, HL, UD, LOC, TDI, TDIxKLOC, Rating, TD Dispersion(%), TD Spread(%), TD Hours, Design Complexity(%), Rigidity(%)
- **Significato**:
  - MS: Module Size
  - AS: Architectural Style
  - CD: Component Dependencies
  - HL: Hierarchy Level
  - UD: Unused Design
  - TDI: Technical Debt Index
  - Rating: Valutazione architettura (A-D)
- **Record**: 9 progetti (10 righe totali con header)

#### 2. **jarchitect.csv** — Metriche JArchitect
- **Colonne**: Project, MS, LOC, Rating, MAINTAINABILITY, DEBT, COVERAGE(%), ISSUE
- **Significato**:
  - MS: Module Size
  - LOC: Lines of Code
  - Rating: Valutazione mantenibilità (0-100)
  - DEBT: Technical debt qualitativo (A-D)
  - COVERAGE: Test coverage percentuale
  - ISSUE: Numero issues rilevate
- **Record**: 9 progetti (10 righe totali con header)

#### 3. **sonarqube.csv** — Metriche SonarQube
- **Colonne**: Project, MS, BUGS, RELIABILITY RATING, CODE SMELL, MANTENABILITY RATING, LOC, DUPLICATIONS(%), DUPLICATED BLOCK, SECURITY REVIEW, SECURITY RATING, COVERAGE(%), EFFORT HOURS, CONSISTENCY, INTENTIONALITY, ADAPTABILITY, RESPONSIBILITY, SEVERITY (LOW/MEDIUM/HIGH), SECURITY, RELIABILITY, MANTENABILITY
- **Significato**:
  - BUGS: Numero bug rilevati
  - RELIABILITY RATING: Valutazione affidabilità (A-E)
  - CODE SMELL: Problemi di odore di codice
  - MANTENABILITY RATING: Valutazione mantenibilità (A-E)
  - SECURITY RATING: Valutazione sicurezza (A-E)
  - DUPLICATIONS(%): Percentuale codice duplicato
  - EFFORT HOURS: Ore stimate per remediation
- **Record**: 9 progetti (10 righe totali con header)

---

## Stack Tecnologico

- **Linguaggio**: Python 3
- **Environment**: Jupyter Notebook
- **Librerie principali**:
  - `pandas`: data manipulation e analisi
  - `numpy`: operazioni numeriche
  - `matplotlib` / `seaborn`: visualizzazioni
  - `plotly`: grafici interattivi (HTML output)

---

## Notebook: reverse.ipynb

Struttura e contenuti principali:

### 1. Import e Setup
- Importazione pandas, numpy, matplotlib, seaborn, plotly
- Caricamento dei tre file CSV (arcan, jarchitect, sonarqube)

### 2. Data Loading e Esplorazione
- Lettura dei CSV
- Descrizione della struttura dati
- Visualizzazione delle prime righe (head)

### 3. Analisi Comparativa ARCAN
- Filtraggio e visualizzazione metriche ARCAN
- Ranking progetti per Rating e TDI
- Analisi Technical Debt (TD Hours, TD Dispersion)
- Scatter plot: Architecture Complexity vs. Rigidity

### 4. Analisi Comparativa JArchitect
- Metriche di mantenibilità e debt
- Coverage analysis
- Issue count per progetto
- Heatmap: Maintainability vs. Coverage

### 5. Analisi Comparativa SonarQube
- Bugs, Code Smells, Duplications
- Security rating analysis
- Severity distribution (Low/Medium/High)
- Temporal analysis: Effort Hours vs. Bug count

### 6. Correlazione Cross-Tool
- Comparazione Rating tra tool (ARCAN vs JArchitect vs SonarQube)
- Analisi correlazione: TDI (ARCAN) vs DEBT (JArchitect) vs Code Smell (SonarQube)
- Visualization: Matrix di correlazione

### 7. Visualizzazioni Finali
- Heatmaps e scatter plots
- Bar charts per ranking progetti
- Pie charts per distribuzione severity

---

## Notebook: ESSRE_859769_851620_code.ipynb

Notebook complementare contenente:
- Esperimenti aggiuntivi e testing
- Variazioni di visualizzazioni
- Code snippets riusabili
- Validazione cross-tool

---

## Esecuzione

### Prerequisiti
- Python 3.7+
- Jupyter Notebook o JupyterLab
- Pip/Conda per gestione dipendenze

### Setup e Run

#### Opzione 1: Jupyter Notebook (interfaccia web)
```bash
cd Reverse-main
jupyter notebook reverse.ipynb
```
Poi apri il link fornito nel browser (di solito `http://localhost:8888`).

#### Opzione 2: JupyterLab (più moderno)
```bash
cd Reverse-main
jupyter lab reverse.ipynb
```

#### Opzione 3: VSCode + Jupyter Extension
- Apri il file `reverse.ipynb` direttamente in VSCode
- Seleziona il kernel Python corretto
- Run celle una per una o tutte

#### Installazione Dipendenze
Se mancano le librerie, esegui:
```bash
pip install pandas numpy matplotlib seaborn plotly jupyter
```

---

## Struttura Dati Analizzata

### Dataset Unificato
Tutti e tre i tool analizzano lo stesso progetto:
- **Nome**: FudanSELab/Train-ticket
- **Moduli**: 41 (MS = 41 in tutti e tre i CSV)
- **LOC**: ~51K linee di codice (ARCAN: 18.6K, JArchitect: 9.2K, SonarQube: 51.8K — variazioni dovute a metodologie diverse)

### Metriche Chiave Comparate
- **Architettura**: TDI (ARCAN) → DEBT (JArchitect) → Code Smell (SonarQube)
- **Mantenibilità**: Design Complexity → MAINTAINABILITY → MANTENABILITY RATING
- **Qualità**: Rating (A-D) da ARCAN e Rating (A-E) da SonarQube
- **Test**: COVERAGE(%) da JArchitect vs SonarQube
- **Sicurezza**: SECURITY RATING (SonarQube)

---

## Output Attesi

Le celle Jupyter producono:
- **Tabelle**: dataframe con metriche aggregate e ranking
- **Grafici HTML**: scatter plots, heatmaps, bar charts (salvabili come HTML standalone)
- **Statistiche**: correlation coefficients, descriptive stats
- **PNG/SVG**: visualizzazioni per report e presentazioni

---

## Risultati e Findings

(Da leggere in **Relazione_859769_851620.pdf**)

Punti chiave attesi:
- **Correlazione tra tool**: quali metriche concordano/divergono
- **Risk assessment**: progetti con highest technical debt
- **Quality gaps**: metriche dove il progetto Train-ticket scarseggia
- **Recommendations**: azioni per mitigare problemi di qualità

---

## Estensioni Future

1. **Time-series Analysis**: se disponibili più snapshot, analizzare trend
2. **ML Classification**: predire rating futura basato su metriche
3. **Tool Integration**: integrazione con CI/CD pipelines
4. **Automated Reporting**: generazione report PDF automatici
5. **Multi-Project Benchmark**: comparare Train-ticket con altri progetti
6. **Custom Metrics**: derivare metriche sintetiche da quelle base

---

## Cartella img/

Contiene:
- Screenshot delle visualizzazioni principali
- Diagrammi e flowchart (se presenti)
- Riferimenti visivi per la relazione

---

## Licenza e Attribution

Questo progetto è fornito per scopi didattici nell'ambito del corso di Ingegneria del Software.

---

## Contatti

Per chiarimenti o ulteriori informazioni:
- **Gabriele Anteghini** (859769)
- **[Co-author]** (851620)

Riferimento: ESSRE (Empirical Studies on Software Reverse Engineering)

---

## Note Finali

- Tutti i dati provengono da tool di analisi statica su uno stesso progetto (Train-ticket)
- Le varianze nelle metriche riflettono diverse metodologie e definizioni da parte di ARCAN, JArchitect e SonarQube
- La relazione PDF fornisce un'interpretazione dettagliata e conclusioni empiriche
- I notebook sono fully reproducible: eseguili per rigenerare grafici e statistiche

