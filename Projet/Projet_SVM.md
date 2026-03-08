# Stroke Prediction with Machine Learning

## Ce qu'on a fait

### 1. Analyse exploratoire des données

Le dataset utilisé vise à prédire la probabilité qu’un patient subisse un AVC en fonction de différentes caractéristiques démographiques et médicales.

Les variables du jeu de données sont correctement codées et seules quelques valeurs manquantes étaient présentes dans la variable **bmi**, qui ont été traitées lors du prétraitement.

Après une analyse descriptive et des visualisations graphiques, plusieurs observations ont été faites :

- Le dataset est **fortement déséquilibré**, avec beaucoup plus de patients n’ayant pas eu d’AVC que de patients ayant eu un AVC.
- Certaines variables semblent avoir un lien potentiel avec le risque d’AVC, notamment :
  - l’âge
  - l’hypertension
  - les maladies cardiaques
  - le niveau moyen de glucose
  - l’IMC

Cependant, aucune variable seule ne permet d’expliquer parfaitement la présence d’un AVC.

→ Cela justifie l’utilisation de **méthodes de machine learning multivariées** afin de capturer les interactions entre les variables.

---

### 2. Modélisation

#### Séparation des données

Les données ont été divisées en :

- **80 % pour l’entraînement**
- **20 % pour le test**

La séparation a été réalisée avec une **stratification sur la variable cible** afin de conserver la proportion de cas d’AVC dans les deux ensembles.

#### Modèles évalués

Plusieurs modèles de classification ont été testés :

- Logistic Regression
- Support Vector Machine (SVM)
- Random Forest

#### Critère de sélection

Les modèles ont été comparés à l’aide de plusieurs métriques :

- Accuracy
- Recall
- F1-score

Une attention particulière a été portée au **recall pour la classe AVC**, car dans un contexte médical il est essentiel de **détecter le plus de cas positifs possible**.

---

### 3. Optimisation des modèles

Les hyperparamètres des modèles ont été optimisés à l’aide de **GridSearchCV**.

Les principaux paramètres testés incluent :

#### Logistic Regression
- C
- penalty
- solver
- class_weight

#### SVM
- C
- kernel
- gamma
- class_weight

#### Random Forest
- n_estimators
- max_depth
- max_features
- class_weight

Cette optimisation permet d'améliorer les performances des modèles en trouvant la combinaison d’hyperparamètres la plus adaptée.

---

### 4. Modèle retenu

Après comparaison des performances, la **régression logistique** a été retenue comme modèle final.

Même si certains modèles obtenaient une accuracy légèrement supérieure, la régression logistique présentait :

- le **meilleur recall pour la classe AVC**
- le **meilleur compromis entre précision et détection des cas positifs**

Ce choix est particulièrement pertinent dans un contexte médical où les **faux négatifs doivent être limités**.

---

### 5. Explicabilité du modèle

Afin de comprendre le comportement du modèle, plusieurs méthodes d’interprétabilité ont été utilisées.

#### ICE Plots

Les **Individual Conditional Expectation (ICE) plots** permettent d’observer l’effet individuel de certaines variables sur les prédictions du modèle.

Les variables étudiées incluent notamment :

- l’âge
- le niveau moyen de glucose
- l’IMC

Les résultats montrent que **l’âge a un impact fortement positif sur la probabilité prédite d’AVC**, tandis que les autres variables présentent des effets plus modérés.

---

#### Interprétation locale avec LIME

La méthode **LIME** a été utilisée pour expliquer la prédiction du modèle pour un individu donné.

Elle permet d’identifier les variables qui influencent le plus la décision du modèle pour ce patient.

Dans les exemples étudiés :

- un **âge faible** réduit fortement le risque prédit d’AVC
- l’absence d’hypertension ou de maladies cardiaques diminue également la probabilité prédite

---

#### Interprétation avec SHAP

Les **valeurs SHAP** permettent d’analyser à la fois l’importance globale et locale des variables.

Les graphiques SHAP montrent que les variables les plus influentes sont :

- l’âge
- le niveau moyen de glucose
- l’IMC
- certaines caractéristiques liées au mode de vie

Les graphiques utilisés incluent :

- **Waterfall plot** (explication locale)
- **Beeswarm plot** (importance globale des variables)
- **Scatter plots** pour analyser l’effet de certaines variables.

---

## Ce qui a marché

- **Comparaison de plusieurs modèles** : cela a permis d’identifier les forces et faiblesses de chaque méthode.
- **Optimisation des hyperparamètres** avec GridSearchCV, qui a permis d’améliorer les performances des modèles.
- **Analyse d’interprétabilité (LIME et SHAP)** qui permet de mieux comprendre les décisions du modèle.

---

## Ce qui n’a pas marché

- Le **déséquilibre du dataset** rend la tâche de classification difficile.
- Certains modèles comme **SVM ou Random Forest** présentent une bonne accuracy mais détectent moins bien les cas d’AVC.
- Certaines variables du dataset sont peu informatives et n’améliorent pas significativement la prédiction.

---

## Résultats

Les résultats montrent que la prédiction du risque d’AVC dépend d’une combinaison de plusieurs facteurs médicaux et démographiques.

Les variables les plus influentes incluent :

- l’âge
- l’hypertension
- les maladies cardiaques
- le niveau moyen de glucose
- l’IMC

Les analyses PDP, ICE, LIME et SHAP confirment que **l’âge est le facteur le plus déterminant dans la prédiction du risque d’AVC**.

---

## Conclusion

La prédiction du risque d’AVC à partir de données médicales nécessite l’utilisation de méthodes de machine learning capables de capturer des relations complexes entre variables.

Dans ce projet, plusieurs modèles ont été testés et comparés. La **régression logistique** a été retenue comme modèle final car elle offre le meilleur compromis entre performance globale et détection des cas d’AVC.

L’utilisation de méthodes d’explicabilité comme **LIME et SHAP** permet également de mieux comprendre les décisions du modèle et d’identifier les variables les plus importantes.

Ces approches sont particulièrement importantes dans le domaine médical, où la **transparence et l’interprétabilité des modèles sont essentielles**.