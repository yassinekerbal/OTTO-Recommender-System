# OTTO – Multi-Objective Recommender System

## 1. Présentation du projet

Ce projet a été réalisé dans le cadre de la compétition Kaggle **OTTO – Multi-Objective Recommender System**.

L'objectif est de développer un système de recommandation capable de prédire les 20 articles les plus pertinents pour chaque session utilisateur, selon trois types d'interactions :

- **Clicks** : articles consultés.
- **Carts** : articles ajoutés au panier.
- **Orders** : articles commandés.

Le système combine des méthodes de recommandation basées sur les interactions, les matrices de co-visitation, la popularité et des modèles de Machine Learning.

## 2. Graphical Abstract

Le schéma suivant présente l'architecture globale du système, depuis le traitement des données jusqu'à la génération des recommandations finales.

![OTTO Graphical Abstract](results/Graphical%20Abstract.png)

## 3. Dataset

Le projet utilise le dataset officiel de la compétition OTTO, disponible sur Kaggle.

Les données comprennent les interactions des utilisateurs avec les articles, organisées par sessions :

- Données d'entraînement (Train).
- Données de test (Test).
- Identifiants de sessions, d'articles, timestamps et types d'interactions.

Les données volumineuses sont traitées principalement avec **Polars** afin d'améliorer les performances et de limiter la consommation mémoire.

## 4. Méthodologie

Le système est organisé en plusieurs étapes :

### 4.1. Préparation des données

- Chargement et traitement des données.
- Organisation des interactions par session.
- Préparation des données d'entraînement et de validation.

### 4.2. Candidate Generation

La génération des candidats combine plusieurs sources :

- Historique des interactions de la session.
- Matrices de co-visitation.
- Popularité des articles.

Trois matrices principales sont utilisées :

- Clicks.
- Carts & Orders.
- Buy2Buy.

### 4.3. Feature Engineering

Extraction de **24 caractéristiques** réparties en quatre catégories :

- History.
- Co-visitation.
- Session.
- Popularity.

Ces caractéristiques permettent de mesurer la pertinence des articles candidats.

### 4.4. Ranking et optimisation

Deux approches sont utilisées :

- **XGBoost Ranker avec GPU** pour le classement des candidats.
- **Heuristic Recommendation** comme approche complémentaire.

Après validation, les méthodes retenues sont :

| Objectif | Méthode retenue |
|---|---|
| Clicks | XGBoost Ranker |
| Carts | XGBoost Ranker |
| Orders | Heuristic |

### 4.5. Génération des recommandations

Le système génère les 20 meilleurs articles pour chaque session et chaque type d'interaction.

Les prédictions finales sont enregistrées dans `submission.csv`.

## 5. Évaluation

La compétition utilise la métrique **Weighted Recall@20**.

La formule officielle est :

Score = 0.10 × R_clicks + 0.30 × R_carts + 0.60 × R_orders

Les poids attribués sont :

- Clicks : 10 %.
- Carts : 30 %.
- Orders : 60 %.

Cette pondération donne une importance plus élevée aux interactions d'achat.

## 6. Résultats expérimentaux

### 6.1. Validation complète – Approche heuristique

| Objectif | Weighted Recall@20 |
|---|---:|
| Clicks | 0.5122 |
| Carts | 0.4056 |
| Orders | 0.6439 |
| **Score pondéré** | **0.5592** |

### 6.2. Évaluation Kaggle

La soumission finale a été évaluée par Kaggle avec les résultats suivants :

| Métrique | Score |
|---|---:|
| Public Score | **0.57802** |
| Private Score | **0.57730** |

**Statut de la soumission :** Complete (after deadline).

Le Private Score correspond au score utilisé par Kaggle pour l'évaluation finale de la compétition. Cependant, cette soumission ayant été enregistrée après la date limite, ces résultats ne constituent pas un classement final officiel.

## 7. Technologies utilisées

- Python
- Polars
- Pandas
- NumPy
- XGBoost
- PyTorch
- Scikit-learn
- Kaggle Notebooks

## 8. Structure du projet

```text
OTTO-Recommender-System/
│
├── notebooks/
│   └── OTTO_notebook.ipynb
│
├── results/
│   ├── Graphical Abstract.png
│   └── kaggle_screenshot.png
│
├── submission/
│   └── submission.csv
│
├── README.md
└── requirements.txt
```

## 9. Fichiers du projet

- `OTTO_notebook.ipynb` : notebook contenant l'implémentation du système.
- `Graphical Abstract.png` : représentation graphique de l'architecture.
- `kaggle_screenshot.png` : capture d'écran des résultats Kaggle.
- `submission.csv` : recommandations finales générées par le système.
- `requirements.txt` : dépendances Python du projet.

Les résultats expérimentaux détaillés seront également disponibles dans le dossier `results/`.

## 10. Compétition Kaggle

Lien officiel :

[OTTO – Multi-Objective Recommender System](https://www.kaggle.com/competitions/otto-recommender-system)

## 11. Présentation vidéo

Lien de la vidéo de présentation du projet :

[Voir la présentation vidéo](https://drive.google.com/file/d/1vT7Q5fArWH5CwxHa1AI-EfqUe00PY2MD/view?usp=sharing)

## 12. Auteur

Projet académique réalisé dans le cadre du cours consacré au Machine Learning et aux systèmes de recommandation.
