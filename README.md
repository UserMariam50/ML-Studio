# ML Studio — Apprentissage Supervisé

> Application interactive de Data Science qui automatise le pipeline Machine Learning, de l'import des données jusqu'à la prédiction en temps réel.

**Auteure :** Meriem Nakbi
**Établissement :** Institut Supérieur d'Informatique et de Mathématiques de Monastir (ISIM) — Université de Monastir

> 📌 **Statut :** ce dépôt présente pour le moment le projet (présentation et aperçus). Le code source de l'application sera ajouté prochainement.

---

## Sommaire

1. [Introduction](#1-introduction)
2. [Le pipeline ML](#2-le-pipeline-ml)
3. [Jeux de données disponibles](#3-jeux-de-données-disponibles)
4. [Prétraitement des données](#4-prétraitement-des-données)
5. [Algorithmes implémentés](#5-algorithmes-implémentés)
6. [Résultats](#6-résultats)
7. [Prédiction en temps réel](#7-prédiction-en-temps-réel)
8. [Conclusion et perspectives](#8-conclusion-et-perspectives)

---

## 1. Introduction

**ML Studio** est une application interactive de Data Science dont l'objectif est d'**automatiser le pipeline Machine Learning**.

Elle permet à l'utilisateur de :

- 📂 charger ses données ;
- 🧪 tester plusieurs modèles ;
- 📊 comparer les performances.

## 2. Le pipeline ML

L'application suit cinq étapes, présentées sous forme d'onglets :

| Étape | Description |
|-------|-------------|
| 1. Données | Chargement du dataset (CSV ou démo) |
| 2. Prétraitement | Nettoyage, normalisation, encodage, split |
| 3. Modèle | Choix des algorithmes et entraînement |
| 4. Résultats | Évaluation et comparaison des modèles |
| 5. Prédiction | Prédiction sur de nouvelles données |

## 3. Jeux de données disponibles

### Datasets par défaut

| Dataset | Description | Lignes | Colonnes | Valeurs manquantes |
|---------|-------------|--------|----------|--------------------|
| Iris | Classification d'espèces de fleurs | 150 | 5 | 0 |
| Wine | Classification de cépages | 178 | 14 | 0 |
| Diabète | Prédiction de l'évolution du diabète | 442 | 11 | 0 |
| Titanic | Prédiction de survie des passagers | 891 | 12 | Présentes (Age, Cabin, Embarked) |

### Dataset téléchargeable

| Jeu de données | Lignes | Colonnes | Valeurs manquantes |
|----------------|--------|----------|--------------------|
| BankChurners.csv | 10 127 | 23 | 0 |

L'utilisateur peut aussi **importer son propre fichier CSV** (avec en-têtes en première ligne) et choisir la **variable cible** à prédire. L'application affiche un aperçu des données et le taux de valeurs manquantes par colonne.

## 4. Prétraitement des données

Les options sont configurables depuis l'interface et appliquées par le backend Python.

- **Gestion des valeurs manquantes :** imputation par la moyenne, imputation par la médiane, ou suppression des lignes.
- **Normalisation :** `StandardScaler` (z-score), `MinMaxScaler` [0, 1], ou aucune normalisation (utile pour les arbres de décision).
- **Encodage catégoriel :** One-Hot Encoding ou Label Encoding.
- **Séparation train/test :** taille du jeu de test réglable et *random state* (seed) pour la reproductibilité.
- **Suppression de colonnes :** exclusion d'identifiants ou de colonnes redondantes, avec possibilité de définir une stratégie par colonne (valeurs manquantes / encodage).

## 5. Algorithmes implémentés

Six algorithmes de classification sont disponibles, sélectionnables un ou plusieurs à la fois :

1. Random Forest
2. SVM
3. Régression Logistique
4. KNN
5. Naive Bayes
6. Arbre de décision

Chaque modèle correspond à un fichier Python dans le dossier `models/`, avec des hyperparamètres configurables selon l'algorithme.

## 6. Résultats

Illustration sur le dataset **BankChurners** (prédiction de l'attrition des clients) :

### Évaluation du meilleur modèle (Random Forest)

| Accuracy | Précision | Rappel | F1-Score |
|----------|-----------|--------|----------|
| 96,2 % | 97,0 % | 98,5 % | 97,8 % |

Jeu de données après prétraitement : 20 features — 8 101 lignes d'entraînement / 2 026 de test.

### Matrice de confusion

|  | Prédit : Attrited | Prédit : Existing |
|--|:-----------------:|:-----------------:|
| **Réel : Attrited** | 273 | 52 |
| **Réel : Existing** | 25 | 1 676 |

### Importance des features (principales)

`Total_Trans_Amt` (25 %) · `Total_Trans_Ct` (21 %) · `Total_Ct_Chng_Q4_Q1` (14 %) · `Total_Revolving_Bal` (12 %) · `Avg_Utilization_Ratio` (9 %) · `Total_Relationship_Count` (9 %) · `Total_Amt_Chng_Q4_Q1` (7 %) · `Customer_Age` (4 %)

### Comparaison des modèles

| Modèle | Accuracy | Précision | Rappel | F1-Score | CV (k=5) | Temps |
|--------|----------|-----------|--------|----------|----------|-------|
| **Random Forest** (meilleur) | 96,2 % | 97,0 % | 98,5 % | 97,8 % | 96,0 % ±0,004 | 558,8 ms |
| K-Nearest Neighbors | 90,1 % | 91,6 % | 97,1 % | 94,3 % | 90,1 % ±0,0035 | 2,8 ms |
| Naive Bayes | 87,8 % | 92,9 % | 92,6 % | 92,7 % | 88,8 % ±0,0112 | 6,4 ms |

Un graphique de **distribution des prédictions** par classe complète la comparaison.

## 7. Prédiction en temps réel

- Saisie des valeurs d'un nouvel enregistrement (nouveau client).
- Le backend applique le **même pipeline de prétraitement** et renvoie la classe prédite.
- Affichage des **probabilités par classe**.

➡️ Permet de **simuler des cas réels**.

## 8. Conclusion et perspectives

**Points forts**

- Application complète de pipeline d'apprentissage supervisé
- Comparaison simultanée de plusieurs modèles
- Simulation du comportement de nouveaux clients
- Facile à utiliser, même pour les débutants

**Perspectives**

- Gestion du déséquilibre des classes
- Déploiement en conditions réelles
- Recherche automatique d'hyperparamètres
- Enrichissement des visualisations

---

## Technologies

- **Backend :** Python (scikit-learn, pandas)
- **Frontend :** interface web interactive

## Auteure

**Meriem Nakbi** — ISIM Monastir

## Licence

À définir.
