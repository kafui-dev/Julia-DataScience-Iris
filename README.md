# Exploration du dataset Iris en Julia

Ce projet est un mini-exercice de **Data Science avec Julia**, basé sur le célèbre dataset *Iris*.  
L’objectif est de pratiquer la manipulation de données, l’exploration et la visualisation avec **Pluto.jl**.

---

## Contenu du dépôt
- `iris_exploration.jl` → Notebook Pluto (code Julia interactif)
- `iris_exploration.html` → Version exportée, lisible dans un navigateur
- `archive.zip` → Contient le dataset `iris.csv` + copies des fichiers

---

## 🚀 Comment exécuter le notebook
1. Installer [Julia](https://julialang.org/downloads/) (≥ 1.10 recommandé).
2. Installer Pluto :
   ```julia
   import Pkg
   Pkg.add("Pluto")
    ```
3. Lancer Pluto dans Julia :
  ```julia
    using Pluto
    Pluto.run()
  ```
4. Ouvrir le fichier iris_exploration.jl.

## Ce que contient le notebook
- Importation des données avec CSV.jl et DataFrames.jl
- Statistiques descriptives (describe)
- Visualisations basiques (Plots.jl, StatsPlots.jl)
- Analyse des relations entre variables (scatter plots, histogrammes)
- Premières idées de corrélations entre dimensions des fleurs

## Résultat attendu
L’analyse montre comment certaines variables (longueur et largeur des pétales notamment) permettent de distinguer clairement les espèces d’Iris.

## Objectifs pédagogiques
- Apprendre à manipuler des données tabulaires en Julia
- Découvrir l’EDA (Exploratory Data Analysis)
- Préparer la suite : passer à des projets plus complexes (prédiction, classification)
