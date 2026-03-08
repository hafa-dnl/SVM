# Stroke Prediction with Machine Learning

## 1. Introduction

L’objectif de ce projet est de prédire la probabilité qu’un patient subisse un AVC (stroke) à partir de différentes caractéristiques démographiques et médicales. Ce projet applique plusieurs méthodes de machine learning supervisé afin de comparer leurs performances et d’identifier le modèle le plus adapté à ce problème de classification.

L’analyse inclut également des méthodes d’interprétabilité des modèles afin de comprendre quelles variables influencent le plus les prédictions.

## 2. Dataset

Le dataset utilisé contient des informations médicales et démographiques sur plusieurs patients.

Variables principales :

gender : sexe du patient

age : âge

hypertension : présence d’hypertension

heart_disease : présence de maladie cardiaque

ever_married : statut marital

work_type : type d’emploi

Residence_type : zone de résidence

avg_glucose_level : niveau moyen de glucose dans le sang

bmi : indice de masse corporelle

smoking_status : statut tabagique

stroke : variable cible (1 = AVC, 0 = pas d’AVC)

Le dataset contient environ 5000 observations.

## 3. Méthodologie

Le projet suit les étapes classiques d’un pipeline de machine learning :

1. Exploration des données (EDA)

Analyse des distributions

Visualisations

Analyse des corrélations

2. Prétraitement des données

Gestion des valeurs manquantes

Encodage des variables catégorielles

Standardisation des variables numériques

3. Séparation des données

Les données sont divisées en :

80 % train

20 % test

## 4. Modèles testés

Trois modèles de classification ont été comparés :

Logistic Regression

Support Vector Machine (SVM)

Random Forest

Les hyperparamètres ont été optimisés à l’aide de GridSearchCV.

## 5. Résultats

Comparaison des modèles :

| Model | Accuracy | Recall AVC | F1 |
|------|------|------|------|
| Logistic Regression | 0.78 | 0.67 | 0.21 |
| SVM | 0.80 | 0.52 | 0.18 |
| Random Forest | 0.81 | 0.55 | 0.20 |

Même si la Random Forest obtient la meilleure accuracy, **la régression logistique** détecte davantage de cas d’AVC, ce qui est particulièrement important dans un contexte médical.

Le modèle final retenu est donc la régression logistique.

## 6. Interprétabilité

Afin de mieux comprendre le comportement du modèle, plusieurs méthodes d’interprétabilité ont été utilisées.

ICE plots

Les ICE plots permettent d’analyser l’effet individuel de certaines variables sur les prédictions.

Variables analysées :

- age

- avg_glucose_level

- bmi

Les résultats montrent notamment que le risque d’AVC augmente fortement avec l’âge.

LIME

La méthode LIME permet d’expliquer localement la prédiction pour un individu donné. Elle met en évidence les variables qui influencent le plus la décision du modèle pour un patient spécifique.

SHAP

Les méthodes SHAP permettent d’analyser :

Explication locale

- Waterfall plot

Importance globale des variables

- Beeswarm plot

Effet des variables

- Scatter plots

Les résultats montrent que les variables les plus influentes sont :

- age

- avg_glucose_level

- bmi

- hypertension

## 6. Limites

Plusieurs limites doivent être mentionnées :

- déséquilibre du dataset (peu de cas d’AVC)

- certaines variables médicales importantes ne sont pas présentes

- les méthodes d’explicabilité fournissent des approximations du comportement du modèle

Des améliorations futures pourraient inclure :

- l’utilisation de datasets plus riches

- l’application de techniques avancées de rééquilibrage des classes

- l’exploration d’autres modèles de machine learning.