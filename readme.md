# # Réduction de Dimension : ACP vs Autoencodeurs

Ce projet explore et compare différentes techniques de réduction de dimension appliquées à des données environnementales réelles (concentration de polluants atmosphériques à Périgueux). 

L'objectif est d'évaluer la capacité des algorithmes de Machine Learning (Autoencodeurs) à surpasser les méthodes statistiques linéaires classiques (ACP) dans la modélisation de l'espace latent.

## Données
Le jeu de données `atmo_polluants_Périgueux.csv` contient des relevés de qualité de l'air (Open Data).

## Technologies & Approches

Ce projet est divisé en deux parties complémentaires :

1. **Analyse Statistique Exploratoire (R)**
   - Fichier : `analyse_statistique_pca.Rmd`
   - Implémentation d'une Analyse en Composantes Principales (ACP) classique.
   - Étude des corrélations, cercles des corrélations et éboulis des valeurs propres.

2. **Machine Learning & Deep Learning (Python)**
   - Fichier : `comparaison_acp_autoencodeurs.ipynb`
   - Implémentation d'un **Autoencodeur Linéaire** (équivalent conceptuel de l'ACP).
   - Implémentation d'un **Autoencodeur Non-Linéaire** (Réseau de neurones profond) avec fonctions d'activation pour capturer les relations complexes.
   - Comparaison de l'Erreur Quadratique Moyenne (MSE) de reconstruction entre les différents modèles.

## Résultats clés
L'étude démontre que l'Autoencodeur non-linéaire permet de minimiser l'erreur de reconstruction de manière plus efficace que l'ACP sur ce jeu de données, prouvant l'intérêt des architectures profondes pour la compression de variables environnementales fortement corrélées.
