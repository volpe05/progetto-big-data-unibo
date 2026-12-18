\# Analisi delle Recensioni Amazon Fine Food



Progetto per l'esame di Big Data: pulizia dati, analisi esplorativa (EDA), test statistico e classificazione binaria del sentiment su recensioni reali di prodotti alimentari.



\## Risultati principali

\- \*\*Sbilanciamento delle classi:\*\* il 78% delle recensioni è positivo (4–5 stelle), gestito nel modello con `class\_weight="balanced"`.

\- \*\*Lunghezza delle recensioni:\*\* le recensioni non positive sono significativamente più lunghe rispetto a quelle positive (mediana 66 vs 54 parole, test di Mann-Whitney U con `p < 0.001`).

\- \*\*Performance del modello (TF-IDF + Logistic Regression):\*\* \*\*ROC-AUC di 0.926\*\* e \*\*Recall di 0.83\*\* sulla classe negativa.



\## Struttura del repository

\- `progetto.ipynb`: notebook completo (Data Cleaning, EDA, test statistico di Mann-Whitney U, Pipeline ML con `scikit-learn` e conclusioni).

\- `data/reviews\_sample.csv`: campione riproducibile di 20.000 recensioni estratto dal dataset originale.

\- `requirements.txt`: librerie Python necessarie.

\- `.gitignore`: esclude file pesanti (`data/Reviews.csv`) e l'ambiente virtuale (`.venv`).



\## Dataset

Il dataset completo \*\*Amazon Fine Food Reviews\*\* (568.454 righe, \~300 MB) è scaricabile da Kaggle. Per rispettare i limiti di GitHub, nel repository è incluso solo il campione `data/reviews\_sample.csv`.



\## Come eseguire il progetto

1\. Crea e attiva l'ambiente virtuale:

&#x20;  ```powershell

&#x20;  # Windows (PowerShell)

&#x20;  python -m venv .venv

&#x20;  .\\.venv\\Scripts\\Activate.ps1

&#x20;  ```

&#x20;  ```bash

&#x20;  # macOS / Linux

&#x20;  python3 -m venv .venv

&#x20;  source .venv/bin/activate

&#x20;  ```

2\. Installa le dipendenze e avvia Jupyter:

&#x20;  ```bash

&#x20;  pip install -r requirements.txt

&#x20;  jupyter notebook

&#x20;  ```

