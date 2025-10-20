# Communication-risk-classifier
# 💬 Communication Risk Classifier (Audit a Compliance)

## 💡 Prehľad Projektu

Tento projekt demonštruje komplexný prístup k **analýze rizika a auditu** neformálnej korporátnej komunikácie (simulované dáta z četov). Cieľom je identifikovať a kvantifikovať potenciálne rizikové správy (Security, Compliance, Procesné zlyhanie) a geograficky prioritizovať auditné zdroje.

**Kľúčový Výstup:** Transparentný model klasifikácie rizika (Logistická Regresia) a vizuálny audit pre rozhodovanie manažmentu.

---

## 🎯 Kľúčové Zistenia a Auditné Závery

Na základe procesu, Time-Series analýzy a NLP klasifikácie boli identifikované nasledujúce kľúčové zistenia:

1.  **Prioritizácia Rizika (NLP Klasifikácia):**
    * Model dosiahol **76% Precision** pri označovaní rizikových správ, čo poskytuje auditu vysokú dôveru v označené správy.
    * **TOP Rizikové Regióny:** Najväčšiu koncentráciu predikovaného rizika vykazujú regióny **Singapore**, **India** a **USA** (po zjednotení názvov).

2.  **Time-Series Anomálie (Security/Incident Management):**
    * Analýza denného objemu správ odhalila **tri masívne anomálne vrcholy** (spikes) v rokoch 2011 a 2012. Tieto dátumy vyžadujú okamžitú manuálnu kontrolu obsahu, pretože signalizujú krízovú komunikáciu alebo veľké incidenty.

3.  **Procesná Neefektívnosť:**
    * Regióny ako **Malaysia** a **Kanada** vykazujú najdlhšiu priemernú dĺžku správ, čo naznačuje potenciálnu **procesnú neefektívnosť** alebo nutnosť rozsiahlejšieho kontextu pri lokálnej regulácii.
    * Deň s najvyšším objemom komunikácie bol **Utorok (Tuesday)**, čo naznačuje úzke miesto v týždennom reportovacom cykle.

---

## ⚙️ Metodológia a Fázy Projektu

Projekt bol rozdelený do štyroch hlavných fáz:

### Fáza 1: Data Audit a Feature Engineering

* **Čistenie dát:** Spracovanie chýbajúcich hodnôt a zjednotenie nekonzistentných názvov krajín (napr. `SG` -> `Singapore`, `MY` -> `Malaysia`).
* **Time Features:** Vytvorenie stĺpcov `hodina_dna` (pozn. vylúčené z analýzy kvôli chybe dátovej integrity) a `den_v_tyzdni`.

### Fáza 2: Procesná Analýza a Vzory (EDA)

* **Time-Series Graf:** Detekcia anomálií a spikes (objem správ za deň).
* **Vizualizácia Efektivity:** Priemerná dĺžka správy podľa krajiny.
* **Vzor Týždňa:** Distribúcia komunikácie podľa dňa v týždni.

### Fáza 3: NLP Predspracovanie a Vektorizácia

* **Príprava Y (Cieľová Premenná):** Simulácia manuálneho označovania rizika na základe neformálnych rizikových slov (napr. 'urgent', 'fail', 'issue').
* **Čistenie Textu:** Tokenizácia, odstránenie stop words.
* **Word Embeddings:** Použitie **Word2Vec** na transformáciu textu na číselnú maticu (`X`) s 50 dimenziami (vektormi).

### Fáza 4: Klasifikácia Rizika

* **Model:** Použitá **Logistická Regresia** pre jej vysokú interpretovateľnosť (Audit-Friendly).
* **Riešenie Imbalance:** Použitá **stratifikácia** pre zachovanie pomeru rizikových/nerizikových správ ($7.1\%$ vs $92.9\%$).
* **Audit Krajín:** Aplikácia modelu na celé dáta a zistenie TOP krajín podľa predikovaného rizika.

---

## 🛠️ Použité Knižnice

* **Pandas, NumPy:** Spracovanie dát a maticové operácie.
* **Scikit-learn:** Modelovanie (Logistická Regresia, `train_test_split`, `classification_report`).
* **NLTK, Gensim:** NLP (Stop Words, Word2Vec).
* **Matplotlib, Seaborn:** Vizuálna auditná analytika.

---
