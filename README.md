# METABRIC : modélisation prédictive de la survie dans le cancer du sein

Projet réalisé dans le cadre du cours **Outils statistiques** au **Dakar Institute of Technology**.
Il porte sur la préparation d'un jeu de données clinique et moléculaire (METABRIC) en vue de prédire le décès lié au cancer du sein à l'aide de modèles de Machine Learning.

**Auteure :** Ouleymatou Sidy KANE

> Analyse statistique à visée pédagogique : elle ne remplace pas un avis médical.

---

## Objectif

Prédire si une patiente **décède de la maladie (1)** ou **est vivante (0)** à partir de ses caractéristiques cliniques et moléculaires, puis préparer un jeu de données propre pour comparer plusieurs familles de modèles (SVM et modèles linéaires d'un côté, arbres et forêts de l'autre).

## Données

- **Source :** *Breast Cancer METABRIC* (Kaggle)
- **Taille initiale :** 2 509 patientes, 34 variables
- Le fichier CSV **n'est pas inclus** dans ce dépôt : il faut le télécharger depuis Kaggle.

## Contenu du dépôt

```
ML_outils_statistiques/
├── README.md
└── Devoir_Outils_Statistiques_OSK/
    ├── CancerDuSein_DataPreProcessing.py   # Script d'audit et de prétraitement (export du notebook Colab)
    └── Rapport_METABRIC2_OSK.pdf           # Présentation des résultats
```

## Démarche

```
Audit → Nettoyage → Définition de la cible → Split train/test → Prétraitement → (Comparaison de modèles)
```

### 1. Audit initial
- Dimensions, types, valeurs manquantes, doublons
- Correction d'une faute de frappe dans les données (`Positve` → `Positive`)
- Vérification de la concordance entre colonnes redondantes (ER IHC vs ER Status : 94,7 %)

### 2. Nettoyage
| Colonne retirée | Raison |
|---|---|
| Patient ID | Identifiant |
| Cancer Type, Sex | Quasi constantes |
| ER status measured by IHC | Redondant avec ER Status |
| HER2 status measured by SNP6 | Redondant avec HER2 Status |
| Oncotree Code | Redondant avec Cancer Type Detailed |
| Nottingham prognostic index | Redondant (option `DROP_NPI`) |

### 3. Définition de la cible
- `target = 1` si *Died of Disease*, `0` si *Living*
- Les décès d'une autre cause sont exclus (censure informative)
- Passage de **2 509 à 1 483 patientes** (doublons, statut vital manquant, autres causes de décès)
- Répartition : 56,4 % de vivantes, 43,6 % de décès liés à la maladie

### 4. Prévention de la fuite de données
Les colonnes qui décrivent déjà l'issue sont supprimées : statut vital, survie globale (mois et statut), statut et durée sans récidive.

### 5. Feature engineering
- **Triple négatif** : ER−, PR− et HER2− (18,3 % des patientes)
- **Atteinte ganglionnaire** : au moins un ganglion positif

### 6. Split train / test
- Stratifié, 80 / 20, `random_state = 42` → 1 186 patientes en train, 297 en test
- Toutes les transformations sont ajustées **uniquement sur le train**

### 7. Prétraitement (`ColumnTransformer` scikit-learn)
| Type de variable | Traitement |
|---|---|
| Numériques asymétriques (taille tumorale, ganglions, mutations, TMB) | `log1p` + imputation |
| Numériques linéaires (âge) | Imputation |
| Ordinales numériques (grade, stade) | Imputation par la modalité la plus fréquente |
| Ordinale catégorielle (cellularité) | Encodage `Low < Moderate < High` |
| Binaires et nominales | Valeur `Unknown` pour les manquants + One-Hot ; modalités < 2 % regroupées |

Deux préprocesseurs sont construits :
- **`prep_svm`** : avec standardisation (SVM, modèles linéaires)
- **`prep_trees`** : sans standardisation (arbres, forêts)

Résultat : **64 variables** en sortie, **0 valeur manquante**.

## Principaux constats
- Les valeurs manquantes ne sont **pas aléatoires** : elles dépendent de la cohorte (le stade tumoral n'est pas relevé dans les cohortes 4 et 5).
- Les valeurs extrêmes (tumeur de 180 mm, 45 ganglions, 80 mutations) sont **conservées** car médicalement plausibles.
- Aucune corrélation de Spearman supérieure à 0,8 : **pas de multicolinéarité sévère** (la plus forte est stade / ganglions : 0,69).
- Métriques recommandées : ROC-AUC, AUC-PR, rappel et F1 plutôt que la seule accuracy.

## Paramètres configurables

En tête du script :

```python
RANDOM_STATE = 42
TEST_SIZE = 0.2
NUM_IMPUTER = "median"   # "median" | "knn" | "iterative"
RARE_THRESHOLD = 0.02    # modalités < 2 % regroupées en "infrequent"
DROP_NPI = True          # supprimer le Nottingham Prognostic Index
```

## Installation et exécution

### Prérequis
- Python 3.9+
- Bibliothèques : `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`, `scikit-learn` (≥ 1.2), `joblib`

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn joblib
```

### Exécution
Le script a été exporté depuis Google Colab. Avant de le lancer, adaptez le chemin du fichier CSV :

```python
df = pd.read_csv('chemin/vers/Breast Cancer METABRIC.csv')
```

Puis :

```bash
python Devoir_Outils_Statistiques_OSK/CancerDuSein_DataPreProcessing.py
```

Il est aussi possible d'ouvrir le code dans un notebook (Colab ou Jupyter) pour afficher les graphiques au fil de l'analyse.

## Limites
- La cible est binaire : la **durée de suivi est ignorée** (une approche de survie, type Cox ou Kaplan-Meier, serait une piste).
- **Effet de cohorte** : le stade est absent selon la cohorte ; il est conseillé de tester les modèles avec et sans la variable `Cohort`.
- Environ **18 patientes par variable** en train, ce qui limite la complexité des modèles.
