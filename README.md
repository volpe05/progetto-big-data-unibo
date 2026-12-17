\# Analisi delle Recensioni Amazon Fine Food



Progetto per l'esame di Big Data: esplorazione, test statistico e classificazione binaria del sentiment su recensioni reali di prodotti alimentari.



\## Struttura del repository

\- `progetto.ipynb`: notebook completo (Data Cleaning, EDA, test statistico di Mann-Whitney U, Pipeline ML con scikit-learn e conclusioni).

\- `data/reviews\_sample.csv`: campione riproducibile di 20.000 recensioni estratto dal dataset originale.

\- `requirements.txt`: librerie Python necessarie.

\- `.gitignore`: esclude file pesanti (`data/Reviews.csv`) e l'ambiente virtuale (`.venv`).



\## Dataset

Il dataset completo \*\*Amazon Fine Food Reviews\*\* (568.454 righe, \~300 MB) è scaricabile da Kaggle. Per rispettare il limite di GitHub, nel repository è incluso solo il campione `data/reviews\_sample.csv`.



\## Come eseguire il progetto

python -m venv .venv

.\\.venv\\Scripts\\Activate.ps1

pip install -r requirements.txt

jupyter notebook

