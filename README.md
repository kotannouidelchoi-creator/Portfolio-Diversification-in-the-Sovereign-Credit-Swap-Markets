# Réplication de Consiglio, Lotfi et Zenios (2018) : diversification de portefeuille sur les marchés des CDS souverains

Réplication et extension en Python de l'article :

> Consiglio, A., Lotfi, S. & Zenios, S. A. (2018). *Portfolio diversification in the sovereign credit swap markets*. **Annals of Operations Research**, 266, 5-33.

Le projet reprend toute la chaîne de l'article, des données brutes jusqu'aux tableaux et figures, et la compare aux valeurs publiées et complète l'inclusion des transaction costs.

## Ce que fait le projet

1. **Données** : spreads de CDS souverains à 5 ans de 18 pays européens (exports Datastream), avec l'indice benchmark, le VSTOXX et le taux sans risque. Rendement de spread : `100 * ln(s_t / s_{t-1})`.
2. **Ruptures structurelles** : test de Bai-Perron pays par pays (programmation dynamique, nombre de ruptures choisi par BIC) et test multivarié de Qu-Perron pour les ruptures communes, avec le VSTOXX comme régresseur.
3. **Frontières efficientes Moyenne-CVaR** : programmes linéaires (formulation de Rockafellar-Uryasev) pour trois stratégies : Long (L), Long-Short (LS) et Net-Zero (NZ), sur la période complète et par régime.
4. **Gestion active** : backtest sur fenêtre glissante de 500 jours (1442 pas quotidiens), quatre niveaux de risque (R_min, R_mid, R_up, R_max), coûts de transaction de 0,5 %.
5. **Mesures de performance** : rendement annualisé, ratios de Sharpe et de Ziemba, comparaison avec l'article.
6. **Prolongements** : coûts intégrés au programme linéaire, portefeuille de variance minimale, Sortino, STARR, Rachev, perte maximale, test d'égalité des ratios de Sharpe (Jobson-Korkie-Memmel), backtesting de la VaR (test de Kupiec).

## Structure du dossier

```
Projet_CDS_KOTANNOU/
├── Code/Replication_CDS.ipynb   # carnet unique : tout le code + affichage des résultats
├── data/                        # Idelchoi_CDS.xlsx, Idelchoi_benchmark.xlsx (non publiés, voir ci-dessous)
└── outputs/                     # tableaux (CSV/LaTeX), figures (PDF/PNG) et cache de calcul
```

Les sorties existent en français (`tables/`, `figures/`) et en anglais (`tables_en/`, `figures_en/`).

## Données

Les séries viennent de **Datastream** (licence payante) et ne sont donc **pas publiées** dans ce dépôt.
Pour utiliser tes propres données, dépose dans `data/` :

- `Idelchoi_CDS.xlsx` : spreads CDS souverains 5 ans (mid, en points de base)
- `Idelchoi_benchmark.xlsx` : feuilles `CDS` (indice DS Europe Sovereign 5Y CDS), `Index` (VSTOXX, Euro Stoxx 50) et `Rf` (taux AAA 3 mois de la zone euro)

Sans ces fichiers, le carnet bascule sur une **simulation calibrée** sur les moments publiés dans l'article. Elle permet de vérifier que le code tourne, mais les chiffres ne sont pas comparables à ceux de l'article.

## Installation et exécution

Python 3 avec les bibliothèques suivantes :

```
pip install numpy pandas scipy matplotlib openpyxl jupyter
```

Ensuite :

1. Ouvrir `Code/Replication_CDS.ipynb` dans Jupyter (ou VS Code).
2. Vérifier le paramètre `CACHED` dans la section 10 :
   - `CACHED = True` : réutilise les calculs déjà faits (`outputs/*.pkl`), environ 1 minute ;
   - `CACHED = False` : recalcule tout, environ 45 minutes sur un seul cœur.
3. Lancer **Run All**. Les tableaux et figures sont écrits dans `outputs/` puis affichés dans la section 11, dans l'ordre du rapport.

## Organisation du carnet

0. Imports, 1. Paramètres, 2. Valeurs publiées par l'article, 3. Chargement des données, 4. Ruptures (Bai-Perron, Qu-Perron), 5. Modèles CVaR (L, LS, NZ), 6. Gestion active, 7. Performance et backtesting de la VaR, 8. Figures, 9. Enchaînement complet, 10. Exécution, 11. Résultats.

## Auteur
## Auteur

**Idelchoi Bénice Kotannou**
*Financial Engineer | Economic and Financial Researcher*

Master Ingénierie Financière , Africa Business School, Université Mohammed VI Polytechnique (UM6P), Rabat, Maroc
Spécialisation *Financial Engineering and Risk Management*, Columbia University

LinkedIn : [idelchoi-bénice-kotannou](https://www.linkedin.com/in/idelchoi-bénice-kotannou)
