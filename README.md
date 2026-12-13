# Projet M3-IML — Scoring de risque de crédit

**Objectif :** estimer la probabilité qu'un emprunteur subisse un incident grave de paiement (retard ≥ 90 jours) dans les deux ans, et justifier chaque refus (RGPD).

**Données :** [Give Me Some Credit (Kaggle)](https://www.kaggle.com/c/GiveMeSomeCredit/data) — 150 000 emprunteurs, 10 variables, cible `SeriousDlqin2yrs` (≈ 6,7 % de défauts).
Les données ne sont pas versionnées : télécharger `cs-training.csv` et le placer dans `data/` (ou l'importer dans Google Colab).

## Contenu

| Fichier | Contenu |
|---|---|
| `notebooks/projet_final.ipynb` | **Notebook complet**, exécuté de haut en bas : partie A (pré-analyse, EDA) et partie B (modélisation, SHAP, conclusion) |
| `models/pipeline_final.joblib` | Pipeline final sérialisé (préparation + modèle) |
| `requirements.txt` | Versions figées des bibliothèques |

## Reproduire

```bash
pip install -r requirements.txt
jupyter notebook notebooks/projet_final.ipynb   # puis « Run All »
```
Dans Google Colab : importer le notebook et `cs-training.csv`, puis *Exécution → Tout exécuter* (environ 3 à 5 minutes).

## Méthode

- Préparation entièrement dans un `Pipeline` scikit-learn (transformateur `CreditFeatures` + `ColumnTransformer`) : aucune fuite de données.
- Variables créées : `total_late`, `income_missing`, `late_code_9x`, `income_per_person`, `dependents_missing`.
- Protocole : test 20 % stratifié mis de côté ; validation croisée stratifiée à 5 plis ; hyperparamètres (`RandomizedSearchCV`) et seuil choisis en validation.

## Résultats clés (validation croisée, 5 plis)

| Modèle | ROC-AUC | PR-AUC |
|---|---|---|
| Baseline (Dummy) | 0,500 ± 0,000 | 0,067 |
| Régression logistique | 0,856 ± 0,002 | 0,383 |
| Random Forest | 0,862 ± 0,003 | 0,394 |
| Gradient Boosting | 0,864 ± 0,002 | 0,398 |
| **Gradient Boosting optimisé (retenu)** | **0,865 ± 0,002** | **0,401** |

**Score test : ROC-AUC = 0,865.** Au seuil 0,20 : 53,6 % des défauts détectés, 6,1 % de bons clients refusés à tort. Modèle bien calibré.
Variables les plus importantes (SHAP) : taux d'utilisation du crédit, nombre total de retards, âge.
