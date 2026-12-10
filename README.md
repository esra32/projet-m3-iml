# Projet M3-IML — Scoring de risque de crédit

**Objectif :** estimer la probabilité qu'un emprunteur subisse un incident grave de paiement (≥ 90 jours de retard) dans les deux ans.

**Données :** [Give Me Some Credit (Kaggle)](https://www.kaggle.com/c/GiveMeSomeCredit/data) — 150 000 emprunteurs, 10 variables, cible `SeriousDlqin2yrs` (≈ 6,7 % de défauts).
Les données ne sont pas versionnées : télécharger `cs-training.csv` et le placer dans `data/`.

## Reproduire

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```
Exécuter les notebooks dans l'ordre, de haut en bas (ou dans Google Colab, en important `cs-training.csv`). Résultats obtenus avec l'environnement de Google Colab.

## Contenu

| Fichier | Contenu |
|---|---|
| `notebooks/01_pre_analyse.ipynb` | Devoir 2 : audit qualité, cible, 6 visualisations, stratégie de préparation, métrique |
| `notebooks/02_modelisation.ipynb` | Devoir 3 : pipeline, baseline, 3 modèles en validation croisée, optimisation, courbes, score test, SHAP |

## Méthode

- Préparation entièrement dans un `Pipeline` scikit-learn (feature engineering personnalisé + `ColumnTransformer`) : pas de fuite de données.
- Variables créées : `income_missing`, `dependents_missing`, `late_code_9x`, `total_late`, `income_per_person`.
- Protocole : test 20 % stratifié mis de côté ; validation croisée stratifiée à 5 plis sur le train.

## Résultats clés (ROC-AUC, validation croisée 5 plis)

| Modèle | ROC-AUC | PR-AUC |
|---|---|---|
| Baseline (Dummy) | 0,500 ± 0,000 | 0,067 |
| Régression logistique | 0,856 ± 0,002 | 0,383 |
| Random Forest | 0,862 ± 0,003 | 0,394 |
| Gradient Boosting | 0,864 ± 0,002 | 0,398 |
| **Gradient Boosting optimisé (retenu)** | **0,865 ± 0,002** | **0,401** |

**Score test : ROC-AUC = 0,865.** Au seuil 0,20 : 53,6 % des défauts détectés, 6,1 % de bons clients refusés à tort.
Variables les plus importantes (SHAP) : taux d'utilisation du crédit, nombre total de retards, âge.

*Code préparé avec l'aide d'une IA générative (Claude), relu et vérifié par l'auteure.*
