# Projet M3-IML — Scoring de risque de crédit

**Objectif :** estimer la probabilité qu'un emprunteur subisse un incident grave de paiement (≥ 90 jours de retard) dans les deux ans.

**Données :** [Give Me Some Credit (Kaggle)](https://www.kaggle.com/c/GiveMeSomeCredit/data) — 150 000 emprunteurs, 10 variables, cible `SeriousDlqin2yrs` (≈ 6,7 % de défauts).
Les données ne sont pas versionnées : télécharger `cs-training.csv` et le placer dans `data/`.

## Reproduire

```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_pre_analyse.ipynb
```

## Contenu

- `notebooks/01_pre_analyse.ipynb` — Devoir 2 : audit qualité, analyse de la cible, visualisations, stratégie de préparation, métrique et protocole de validation.
- `notebooks/02_modelisation.ipynb` — à venir (Devoir 3).

**Métrique principale :** ROC-AUC — validation croisée stratifiée à 5 plis, test final 20 %.
