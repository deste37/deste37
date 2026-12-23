## Ciao, sono Deste👋

<div align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&pause=1000&color=2E9EF7&center=true&vCenter=true&width=480&lines=+Business+Data+Analyst;Match+%26+Football+Analyst;Studente+di+Economia;Google+AI+Certified" alt="Typing SVG" />
</div>

<p align="center">
  <a href="https://www.linkedin.com/in/marco-de-stefano-413514413/"><img src="https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin"></a>
  <a href="mailto:marcodeste37@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-green?style=for-the-badge&logo=gmail"></a>
</p>

## 🚀 Chi Sono 
Sono uno studente di **Economia e Management presso l'Università di Salerno** e un **Business Data Analyst in formazione** attraverso il corso IFTS presso MCG Consulting. Ho conseguito la certificazione **Google AI Professional Certificate**, mosso dal desiderio di unire l'intelligenza artificiale, le reti neurali e la modellazione quantitativa all'analisi dei dati per supportare decisioni di business strategiche e complesse.

Il mio percorso analitico spazia dal **Machine Learning & Explainable AI (R)** al **clustering non supervisionato sul rischio creditizio e sul player profiling in Serie A**, dall'**inferenza statistica ed esperimenti controllati (Python)**, fino alle **pipeline di streaming analytics e alerting in tempo reale (Python, SQLite, Streamlit & Plotly)**, all'**Agentic AI per l'audit di qualità dati e la diagnostica automatizzata delle metriche** e a una specializzazione verticale nella **Match Analysis & Football Analytics** tramite dati spaziali di evento, **simulazioni stocastiche Monte Carlo** e sviluppo di **Web App interattive**.

Sto costruendo questo spazio su GitHub per condividere il mio percorso di apprendimento, i miei progetti accademici e personali, e i tool che sperimento giorno dopo giorno.

---

## 📌 Progetti in Evidenza (Featured Projects)

- ⚡ **[E-Commerce Real-Time Analytics & Alerting Pipeline (Python, SQLite, Streamlit & Plotly)](https://github.com/deste37/ecommerce-realtime-analytics):** Pipeline end-to-end di monitoraggio e anomaly detection in tempo reale su flussi di eventi e-commerce:
  - *Stream Producer (`producer.py`):* Simulatore di sessioni utente coerenti lungo il funnel (`page_view → add_to_cart → checkout_start → payment_success / payment_failed`) con iniezione casuale pesata di anomalie (frode, sottoscorta e abbandono al checkout).
  - *Alerting Engine (`consumer.py`):* Consumer su finestre temporali scorrevoli con cooldown di 120 secondi e tre tipologie di alert automatici (`FRAUD_ALERT`, `LOW_STOCK_ALERT`, `CHECKOUT_DROP_ALERT`), con stima dell'impatto economico basata sul singolo ordine bloccato per le frodi.
  - *Dashboard Interattiva (`dashboard.py`):* Web App in **Streamlit** e **Plotly** con storage **SQLite**, KPI dinamici su finestre temporali configurabili (*Tutto lo storico*, *Ultimi 5 min*, *Ultimi 2 min*), funnel di conversione, performance per canale UTM, monitoraggio stock e pulsanti demo in sidebar per simulare anomalie live.
- 🤖 **[Metric Diagnostics & Data Quality AI Agents (Agentic AI & Business Analytics)](https://github.com/deste37/metric-diagnostics-agent):** Suite di due agenti AI locali costruiti con **Codex CLI** e skill personalizzate (`SKILL.md`) per certificare l'affidabilità dei dati e diagnosticare le variazioni delle metriche di business in modo riproducibile:
  - *Data Quality Audit (`analyze-data-quality`):* Ispezione in 8 step di schema, grana, nulli, duplicati esatti, coerenza aritmetica, *freshness* e rischi analitici con assegnazione di severità e raccomandazioni di test automatici.
  - *Root-Cause Diagnostics (`metric-diagnostics`):* Analisi YoY/MoM con scomposizione additiva per cliente, segmento e categoria prodotto, contributi assoluti/percentuali, separazione tra *mix shift* ed effetto interno e verifica del residuo.
  - *Reporting Riproducibile:* Generazione automatica di report in Markdown (`reports/`) completi di codice Python/Pandas eseguito, evidenze verificate, ipotesi plausibili e domande aperte.
  - *Caso di test:* Validati su dataset vendite simulato (`vendite_test.csv`, nov 2025 vs nov 2026) con rilevamento automatico del duplicato `order_id=2008` (sovrastima di 4.800 sul dato grezzo) e del prezzo mancante su `order_id=2009`, e diagnosi riconciliata del calo di fatturato (−€17.700, −25,1%).
- 🚀 **[Venture Capital Startup Screening: Decision Tree vs ANN & XAI (R)](https://github.com/deste37/vc-startup-success-ann-xai):** Pipeline analitica end-to-end per lo screening precoce di startup e PMI ad alto potenziale (M&A / IPO):
  - *Data Simulation & NLP:* Generazione di dati economico-finanziari/Unit Economics e Text Mining (`tidytext`) dell'Executive Summary dei Pitch Deck per l'estrazione di segnali di trazione e rischio.
  - *Modellazione Comparativa:* Benchmarking tra **Decision Tree (`rpart`)** e **Artificial Neural Network (`nnet`)** ad un hidden layer, con preprocessing esente da data leakage e valutazione tramite curve ROC-AUC.
  - *Explainable AI (XAI):* Calcolo dei **Valori SHAP (`kernelshap`)** per l'interpretabilità globale dei driver di successo e la diagnosi locale sul punteggio di rischio di singole startup.
- ⚽ **[Football Event Data & Stochastic Match Modeling (Python)](https://github.com/deste37/football-event-data-analytics):** Suite modulare di match analysis avanzata su open data ufficiali StatsBomb:
  - *Modulo 1 (World Cup 2022 Final):* Spatial analytics con $xG$ Shot Maps, Passing Networks sui titolari e mappe di densità difensiva (KDE).
  - *Modulo 2 (Euro 2024 Final):* Simulazione stocastica Monte Carlo (100.000 iterazioni vettorizzate) shot-by-shot, matrice di probabilità dei risultati esatti e stima degli Expected Points ($xPTS$).
  - 🎰 **[Monte Carlo Euro 2024 Web App (Streamlit)](https://montecarlosimulationeuro2024.streamlit.app/):** Web Application interattiva a tema *Monte Carlo Casino* per la simulazione 1X2 in tempo reale e Sandbox *"What If..."* per la modifica dinamica delle occasioni da gol.
- 🏃 **[Serie A 2025/26 — K-Means Player Profiling & Tactical Clustering (Python)](https://github.com/deste37/serie-a-kmeans-player-profiling):** Analisi di clustering non supervisionato (`K-Means`) e riduzione dimensionale (`PCA`) sui giocatori di movimento più impiegati della Serie A 2025/26 (soglia minima 900 minuti, portieri esclusi), sviluppata con `scikit-learn`, `pandas` e `seaborn`:
  - *Superamento dei Ruoli Nominali:* Classificazione basata sul contributo reale espresso per 90 minuti su 5 metriche normalizzate (`G-PK / 90'`, `Ast / 90'`, `CrdY / 90'`, `PKatt`, `Min / 90'`) tramite `StandardScaler` e `MinMaxScaler`.
  - *Dimensionality Reduction & Identikit:* Proiezione in 2 componenti principali (`PCA 2D Scatter Plot`) per mappare visivamente le distanze tattiche e `Radar Chart` per confrontare le firme statistiche medie dei 4 cluster individuati (*Pilastri Titolari*, *Decisivi su Azione*, *Jolly & Agonismo* e *Specialisti & Rigoristi*).
- 📊 **[Corporate Financial Health & Credit Risk Segmentation (R)](https://github.com/deste37/pmi-credit-risk-clustering):** Clustering non supervisionato (K-Means) e PCA su 10.000 PMI per individuare 4 profili economico-finanziari, con validazione ex-post della Probabilità di Default (PD) a 12 mesi per logiche di Early Warning.
- 🧪 **[E-Commerce A/B Testing & Causal Inference (Python)](https://github.com/deste37/ecommerce-ab-testing-analysis):** Studio di causalità su oltre 290.000 sessioni utente con Power Analysis preliminare, verifica di Sample Ratio Mismatch (SRM) e Two-Proportion Z-Test per la valutazione del tasso di conversione.

---

## ⚽ Match Analysis & Football Analytics

- **Spatial Event Data & xG Modeling:** Estrazione, pulizia e visualizzazione di eventi di gioco con coordinate spaziali $(x, y)$ tramite le API aperte di StatsBomb.
- **Player Profiling & Tactical Clustering:** Segmentazione non supervisionata (`K-Means` + `PCA`) su metriche per 90 minuti per identificare profili tattici reali oltre il ruolo nominale.
- **Passing Networks & Struttura Tattica:** Mappatura dei flussi di trasmissione della palla, identificazione dei nodi di regia e asimmetrie di posizionamento medio prima delle sostituzioni.
- **Modellazione Stocastica & Monte Carlo:** Simulazione probabilistica match shot-by-shot per disaccoppiare la prestazione strutturale dalla varianza dei gol e calcolare gli Expected Points ($xPTS$).
- **Web App Development (Streamlit):** Sviluppo di dashboard analitiche e simulatori di scenario "What If" fruibili da browser con visualizzazione di heatmap di rischio e probabilità.
- **Analisi Tattica & Video-Analisi:** Integrazione tra metrica quantitativa e analisi video per report pre/post gara sulla contrapposizione tattica e le transizioni.

---

## 🛠️ Competenze Tecniche (In costante aggiornamento)

#### Linguaggi & Ambienti di Analisi
<p>
  <img src="https://img.shields.io/badge/Python-Intermedio-3776AB?style=flat&logo=python&logoColor=white" alt="Python Intermedio">
  <img src="https://img.shields.io/badge/Streamlit-Avanzato-FF4B4B?style=flat&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/R-Intermedio-276DC3?style=flat&logo=r&logoColor=white" alt="R Intermedio">
  <img src="https://img.shields.io/badge/RStudio-Intermedio-75AADB?style=flat&logo=rstudio&logoColor=white" alt="RStudio Intermedio">
  <img src="https://img.shields.io/badge/SQL-Intermedio-4479A1?style=flat&logo=mysql&logoColor=white" alt="SQL Intermedio">
  <img src="https://img.shields.io/badge/PostgreSQL-Intermedio-4169E1?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL Intermedio">
  <img src="https://img.shields.io/badge/SQLite-Intermedio-003B57?style=flat&logo=sqlite&logoColor=white" alt="SQLite Intermedio">
</p>

#### Machine Learning, Artificial Intelligence & XAI
<p>
  <img src="https://img.shields.io/badge/scikit--learn-Applicato-F7931E?style=flat&logo=scikit-learn&logoColor=white" alt="scikit-learn Applicato">
  <img src="https://img.shields.io/badge/Artificial%20Neural%20Networks%20(ANN)-Applicato-red?style=flat" alt="Artificial Neural Networks">
  <img src="https://img.shields.io/badge/Explainable%20AI%20(SHAP)-Applicato-orange?style=flat" alt="Explainable AI SHAP">
  <img src="https://img.shields.io/badge/Decision%20Trees%20(rpart)-Applicato-forestgreen?style=flat" alt="Decision Trees">
  <img src="https://img.shields.io/badge/Text%20Mining%20%26%20NLP-tidytext-blueviolet?style=flat" alt="Text Mining NLP">
  <img src="https://img.shields.io/badge/K--Means%20Clustering-Applicato-blue?style=flat" alt="K-Means Clustering">
  <img src="https://img.shields.io/badge/PCA-Riduzione%20Dimensionalit%C3%A0-informational?style=flat" alt="PCA">
</p>

#### Agentic AI, Streaming & Analytics Automation
<p>
  <img src="https://img.shields.io/badge/Agentic%20AI-Workflow%20Design-orange?style=flat" alt="Agentic AI Workflow Design">
  <img src="https://img.shields.io/badge/Codex%20CLI-Custom%20Skills-black?style=flat" alt="Codex CLI Custom Skills">
  <img src="https://img.shields.io/badge/Data%20Quality-Automated%20Checks-blue?style=flat" alt="Data Quality Automated Checks">
  <img src="https://img.shields.io/badge/Real--Time%20Analytics-Anomaly%20Detection-critical?style=flat" alt="Real-Time Analytics Anomaly Detection">
</p>

#### Match Analysis & Football Analytics Skills
<p>
  <img src="https://img.shields.io/badge/StatsBomb%20Data-Avanzato-red?style=flat" alt="StatsBomb Data">
  <img src="https://img.shields.io/badge/mplsoccer-Avanzato-101010?style=flat" alt="mplsoccer">
  <img src="https://img.shields.io/badge/Expected%20Goals%20(xG)-Applicato-orange?style=flat" alt="Expected Goals">
  <img src="https://img.shields.io/badge/Monte%20Carlo%20Simulation-Applicato-blueviolet?style=flat" alt="Monte Carlo Simulation">
  <img src="https://img.shields.io/badge/Expected%20Points%20(xPTS)-Applicato-purple?style=flat" alt="Expected Points">
  <img src="https://img.shields.io/badge/Passing%20Networks-Applicato-blue?style=flat" alt="Passing Networks">
  <img src="https://img.shields.io/badge/Video%20Analysis-Studio--Base-green?style=flat" alt="Video Analysis">
</p>

#### Metodologie & Statistica
<p>
  <img src="https://img.shields.io/badge/A%2FB%20Testing-Statistica%20Inferenziale-informational?style=flat" alt="A/B Testing">
  <img src="https://img.shields.io/badge/Simulazione%20Stocastica-Monte%20Carlo-blue?style=flat" alt="Simulazione Stocastica">
  <img src="https://img.shields.io/badge/Credit%20Risk%20%26%20VC%20Analytics-Applicato-success?style=flat" alt="Credit Risk & VC Analytics">
  <img src="https://img.shields.io/badge/Google%20AI-Certificato-4285F4?style=flat&logo=google&logoColor=white" alt="Google AI Certificato">
</p>

#### Data Analysis & Visualization (BI Tools & Web App)
<p>
  <img src="https://img.shields.io/badge/Streamlit-Web%20Apps-FF4B4B?style=flat&logo=streamlit&logoColor=white" alt="Streamlit Web Apps">
  <img src="https://img.shields.io/badge/Plotly-Interattivo-3F4F75?style=flat&logo=plotly&logoColor=white" alt="Plotly Interattivo">
  <img src="https://img.shields.io/badge/Excel-Avanzato-217346?style=flat&logo=microsoft-excel&logoColor=white" alt="Excel Avanzato">
  <img src="https://img.shields.io/badge/Grafana-Avanzato-F46800?style=flat&logo=grafana&logoColor=white" alt="Grafana Avanzato">
  <img src="https://img.shields.io/badge/PowerPoint-Avanzato-B7472A?style=flat&logo=microsoft-powerpoint&logoColor=white" alt="PowerPoint Avanzato">
  <img src="https://img.shields.io/badge/Tableau-Intermedio-E97627?style=flat&logo=tableau&logoColor=white" alt="Tableau Intermedio">
  <img src="https://img.shields.io/badge/Orange%20Data%20Mining-Avanzato-F15A24?style=flat&logo=orange&logoColor=white" alt="Orange Data Mining Avanzato">
  <img src="https://img.shields.io/badge/Power%20BI-Base-F2C811?style=flat&logo=powerbi&logoColor=black" alt="Power BI Base">
</p>
