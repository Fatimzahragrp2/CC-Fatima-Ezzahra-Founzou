# ⚡ Détection de Fraudes par Carte Bancaire avec LightGBM

## ⭐ Introduction
L’objectif de ce projet est de détecter les transactions frauduleuses à partir d’un dataset bancaire en utilisant *LightGBM*, un algorithme de Machine Learning performant et optimisé pour les données tabulaires. La détection de fraude est un enjeu crucial dans le domaine financier, car les transactions frauduleuses sont rares, difficiles à repérer et très coûteuses. Ce projet vise à analyser les données, préparer un modèle prédictif et évaluer sa capacité à identifier efficacement les fraudes, malgré le fort déséquilibre entre les classes.

---

## ⭐ Développement

### 🔹 1. Préparation et analyse des données
Les données ont été explorées afin de comprendre leur structure, leur distribution et l’ampleur du déséquilibre entre transactions normales et frauduleuses.  
Une phase de prétraitement a ensuite été réalisée : normalisation, nettoyage et séparation des données en ensembles d’entraînement et de test.  
Cette étape est essentielle pour améliorer la performance du modèle et garantir une détection fiable.

### 🔹 2. Gestion du déséquilibre des classes
Le dataset contient très peu de fraudes par rapport aux transactions normales.  
Pour améliorer la capacité du modèle à détecter ces cas rares, plusieurs techniques ont été utilisées :  
- *pondération des classes*,  
- méthodes intégrées de LightGBM pour gérer le déséquilibre,  
- éventuellement sur-échantillonnage ou sous-échantillonnage.  

### 🔹 3. Modélisation avec LightGBM
LightGBM a été choisi pour sa rapidité, son efficacité et sa capacité à traiter de grandes quantités de données.  
Le modèle a été entraîné à partir des variables les plus pertinentes, en ajustant plusieurs hyperparamètres :  
- learning rate,  
- max depth,  
- num leaves,  
- class weights.  
L’objectif est d’obtenir un modèle capable d’identifier le maximum de fraudes avec un minimum d’erreurs.

### 🔹 4. Évaluation du modèle
Plusieurs métriques ont été utilisées pour mesurer les performances du modèle :  
- *AUC ROC* pour la performance globale,  
- *matrice de confusion*,  
- *précision*,  
- *rappel*,  
- *courbe ROC*.  
Le rappel est particulièrement important car il mesure la capacité du modèle à identifier les fraudes réelles.  
Les résultats obtenus montrent une bonne capacité du modèle à détecter les transactions suspectes.

### 🔹 5. Interprétation et importance des variables
LightGBM permet aussi d’identifier les variables qui contribuent le plus à la détection de la fraude.  
Cette analyse est utile pour comprendre les comportements suspects et améliorer les systèmes de sécurité bancaires.

---

## ⭐ Conclusion
Ce projet démontre l’efficacité de *LightGBM* pour la détection de transactions frauduleuses dans un environnement fortement déséquilibré.  
Les résultats montrent que le modèle offre une bonne précision et une forte capacité à repérer les comportements anormaux.  

- *LightGBM* : rapide, précis et très adapté aux données tabulaires.  
- Gestion du déséquilibre : essentielle pour maximiser la détection des fraudes.  
- Évaluation complète : permet de valider la robustesse du modèle.  

Cette étude constitue une base solide pour développer un système de détection de fraude en production, améliorer les modèles existants ou renforcer les dispositifs de sécurité financière dans les institutions bancaires.

---
