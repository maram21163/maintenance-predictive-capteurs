# Maintenance prédictive

Un modèle qui prédit la panne d’un capteur industriel, avec un horizon de 48 heures.

Projet de machine learning, ESPRIT.

![Les 200 relevés gardés](images/maintenance-3d.jpg)

## Démarche

1. Analyse de 500 relevés décrits par 27 variables
2. Nettoyage : 200 relevés complets gardés
3. Encodage et mise à l’échelle
4. Quatre modèles comparés : régression logistique, Random Forest, XGBoost et réseau de neurones
5. Réglage de XGBoost par recherche de paramètres (`GridSearchCV`)

## Résultats, à lire avec prudence

Les quatre modèles obtiennent un score parfait sur les 40 relevés de test (31 sains, 9 en panne). Un tel score est rare. Le notebook conclut donc qu’il faut vérifier l’absence de surapprentissage et de fuite de données avant d’utiliser ces modèles.

## Lancer le notebook

```
pip install jupyter pandas numpy seaborn matplotlib scikit-learn xgboost
jupyter notebook maintenance_predictive.ipynb
```

Le notebook lit `sensor_maintenance_data.csv`, à placer dans le même dossier. Ce fichier n’est pas fourni ici.

## Portfolio

Maquette 3D et autres projets : [portfolio de Maram Sallami](https://maram21163.github.io/maram-sallami-portfolio/#maintenance)
