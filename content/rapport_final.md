---
title: Rapport final
subtitle: Accessibilité des bases Secours Sud fribourgeois
---

Raphaël Sudan · Géoinformatique II, UNIL · 30 déc. 2026

## 1. Contexte et objectifs

Le temps d’accès routier aux 14 bases de Secours Sud fribourgeois dépend surtout de la distance, mais le relief et le réseau le modulent. Le projet cherche les secteurs habités plus lents que leur situation ne le laisse attendre, dans les 52 communes de la Gruyère, de la Glâne et de la Veveyse (801 km², 110 939 habitants en 2023).

**Question** : au-delà de la distance à la base la plus proche, dans quelle mesure l’altitude, la pente, la densité routière et la population expliquent-elles le temps d’accès, et quelles communes sont plus lentes que prévu ?

**Hypothèses** : le temps augmente avec l’altitude et la pente (H1) ; il diminue avec la densité routière (H2) ; la distance est le facteur principal (H3) ; certaines communes ont des résidus positifs (H4).

Depuis l’étape I, la distance a été ajoutée au modèle : sans elle, il n’expliquait que 16 % de la variance. L’objectif est donc de cartographier l’écart au temps attendu plutôt que les temps longs eux-mêmes.

## 2. Méthodologie

### 2.1 Géodonnées

Toutes les couches sont en MN95 (EPSG:2056), téléchargées en novembre 2026.

| Données | Fournisseur, type | Incertitude de mesure | Rôle |
| --- | --- | --- | --- |
| [swissBOUNDARIES3D](https://www.swisstopo.admin.ch/fr/modele-du-territoire-swissboundaries3d) 2024 | swisstopo, polygones | négligeable à l’échelle de 500 m | communes, zone |
| [swissTLM3D](https://www.swisstopo.admin.ch/fr/modele-du-territoire-swisstlm3d) 2026 | swisstopo, lignes | ±0,2 à 1,5 m | réseau routier |
| [swissALTI3D](https://opendata.swiss/fr/dataset/swissalti3d) 2 m | swisstopo, raster | ±0,3 à 0,5 m (1σ) sous 2 000 m | altitude, pente |
| [STATPOP 2023](https://www.bfs.admin.ch/bfs/en/home/services/geostat/swiss-federal-statistics-geodata/population-buildings-dwellings-persons/population-housholds-from-2010.html) | OFS, points par hectare | ±50 m en position | population |
| Bases Secours Sud | [OpenStreetMap](https://www.openstreetmap.org), points | quelques dizaines de m | origines des trajets |

### 2.2 Chaîne de pré-traitement

La chaîne est automatisée dans le notebook `projet.ipynb` (schéma en annexe) :

1. **Grille** : tampon de 3 km autour des communes, hexagones de 500 m ; on garde les 1 512 hexagones habités dont le centroïde est dans une commune.
2. **Relief** : swissALTI3D rééchantillonné à 25 m, pente de Horn, moyennes par hexagone.
3. **Temps d’accès** : routes swissTLM3D carrossables, vitesse par type (20 à 100 km/h), Dijkstra multi-sources depuis les 14 bases, trajet hors réseau à 20 km/h.
4. **Distance et densité** : distance à vol d’oiseau à la base la plus proche, km de routes par km².

### 2.3 Modèles

La variable expliquée est le temps d’accès routier (min) de 1 488 hexagones (24 sans temps calculé sont exclus). Une régression linéaire et un Random Forest sont comparés sur 11 communes mises de côté (20 %), car les hexagones voisins se ressemblent ; la validation croisée se fait aussi par commune.

## 3. Résultats

### 3.1 Modèle

La médiane du temps d’accès, pondérée par la population, est de 3,4 min ; 4,1 % des habitants sont à plus de 10 min.

| Modèle | R² validation croisée | R² test | MAE test (min) |
| --- | --- | --- | --- |
| Régression linéaire | 0,82 | 0,65 | 1,30 |
| Random Forest | 0,76 | 0,66 | 1,28 |

La régression est retenue : elle est presque aussi bonne sur le test, meilleure en validation croisée, et ses coefficients se lisent directement. Réajustée sur toutes les observations, elle explique 81 % de la variance (RMSE 1,42 min).

| Variable | Coefficient (IC 95 %) | Hypothèse |
| --- | --- | --- |
| Distance (km) | +1,70 min (1,66 à 1,75) | H3 confirmée |
| Altitude (100 m) | +0,41 min (0,33 à 0,49) | H1 confirmée |
| Densité routière (km/km²) | −0,08 min (−0,11 à −0,06) | H2 confirmée, en partie mécanique |
| Pente (°) | +0,02 min (0,00 à 0,04) | H1, effet faible |
| Population (log) | −0,13 (−0,20 à −0,06) |  |

### 3.2 Carte des résidus

```{figure} img/carte_residus.png
:alt: Carte des résidus
:width: 100%

Écart entre le temps d'accès réel et le temps prévu par le modèle, par hexagone habité.
```

Le nord de la Glâne est plus lent que prévu (H4) : Le Châtelard (+2,3 min), Chapelle (+2,2), Le Flon et Grangettes (+1,8). Jaun (−2,6) et Haut-Intyamon (−1,3) sont plus rapides, car leur base est sur place. Les résidus restent groupés (Moran I = 0,60) : le modèle ne capte pas toute la structure spatiale.

### 3.3 Prédictions et incertitude

```{figure} img/predictions_incertitude.png
:alt: Prédictions et incertitude
:width: 100%

Temps d'accès prédit (gauche) et borne haute de l'intervalle de prédiction à 95 % (droite).
```

On rapporte un intervalle de prédiction, car la question porte sur le temps d’un hexagone donné, pas sur une moyenne. L’intervalle analytique ne couvre que 89 % du test ; l’intervalle empirique tiré de la validation croisée, **±2,9 min**, en couvre 91 % et est retenu.

| Incertitude | Source | Ordre de grandeur |
| --- | --- | --- |
| Mesure | vitesses théoriques, sans trafic ni délai de mobilisation ; données (2.1) | temps réel plus long |
| Estimation | résidus autocorrélés | ±2,9 min, Moran I = 0,60 |
| Visualisation | classes des résidus | seuils ±0,25, 1 et 2 min |

Les bases hors zone ne sont pas prises en compte, ce qui surestime le temps en bordure.

## 4. Données et métadonnées

Les données du projet, `sudan_raphael_projet.zip` (42 Mo), sont disponibles ici : [télécharger sur OneDrive (UNIL)](https://unils-my.sharepoint.com/:u:/r/personal/raphael_sudan_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fraphael%5Fsudan%5Funil%5Fch%2FDocuments%2Fsudan%5Fraphael%5Fprojet%2Ezip&parent=%2Fpersonal%2Fraphael%5Fsudan%5Funil%5Fch%2FDocuments&share=cQoWWTwfoy%2DxTI%2DrOQx3hH2jEgUDgkVOmhSbSvuKkdGUzPDzpA). Le zip contient le GeoPackage `data/projet.gpkg` (couches `source_`, `temp_`, `input_` et `results_`), les rasters GeoTIFF et le projet QGIS. Le notebook maître (page *Projet final*) fixe les versions des bibliothèques dans sa première cellule et décrit chaque couche (géométrie, nombre d'entités, champs, unités) dans sa section 9 ; licences : OGD pour swisstopo et l'OFS, ODbL pour 
OpenStreetMap.

## 5. Utilisation de L'IA

J'ai utilisé l'IA Claude (Anthropic) tout au long de ce travail. J'ai fait moi-même le choix du sujet, la recherche et la préparation des données, la construction initiale du projet dans QGIS et la mise en page de la carte, ainsi que les choix d'analyse. L'IA m'a aidé à écrire et déboguer les scripts (temps d'accès, distance, régression, mise en page QGIS). Elle a écrit l'essentiel du code du notebook maître, notamment la reconstruction de la chaîne de pré-traitement en Python et le bouton Open in Colab. Elle a aussi rédigé une première version du rapport et le schéma de l'annexe à partir de mes résultats. J'ai vérifié, testé, modifié et relu l'ensemble avant de le soumettre. 

## Annexe : schéma de la chaîne de pré-traitement

```{figure} img/schema_pretraitement.png
:alt: Schéma de la chaîne de pré-traitement
:width: 100%

Chaîne de pré-traitement : sources en bleu, données produites en vert, opérations en jaune.
```

Chaque opération correspond à une sous-section de la section 5 du notebook maître ; chaque donnée produite est une couche de `data/projet.gpkg` ou un GeoTIFF de `data/`.
