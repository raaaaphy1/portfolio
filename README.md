# Portfolio et projet de Géoinformatique II – Raphaël Sudan

Site : https://raaaaphy1.github.io/portfolio/

Ce fichier **README** contient mon portfolio et mon projet individuel de Géoinformatique II (UNIL, 2026) : **l'accessibilité des 14 bases de Secours Sud fribourgeois** (Gruyère, Glâne, Veveyse). Le projet modélise le temps d'accès routier aux bases sur une grille d'hexagones habités de 500 m, et cartographie les secteurs plus lents que ce que la distance, le relief, la densité routière et la population laissent attendre.

## Contenu du site

| Page | Fichier |
| --- | --- |
| À propos | `content/apropos.md` |
| Portfolio de compétences | `content/portfolio.md` |
| Rapport final | `content/rapport_final.md` (images dans `content/img/`) |
| Projet final (notebook maître) | `content/mon_projet.ipynb` |

Le site est fourni par le corps d'enseignant.e.s du cours de Géoinformatique II.

## Données et exécution du notebook

Les données du projet (GeoPackage `data/projet.gpkg`, rasters GeoTIFF à 25 m, projet QGIS) sont dans l'archive `sudan_raphael_projet.zip`, dont le lien figure en tête du notebook et dans la section 4 du rapport.

Pour exécuter le notebook :
- Sur ordinateur : 
1. Télécharger et décompresser `sudan_raphael_projet.zip`.
2. Placer `mon_projet.ipynb` dans le dossier obtenu, à côté du dossier `data/`.
3. Lancer *Redémarrer et tout exécuter*. La première cellule de code installe les versions des bibliothèques utilisées ; si l'environnement demande de redémarrer, accepter puis tout relancer.
- Sur Colab :
1. Cliquer sur le bouton *Colab* dans le notebook. Les données vont se télécharger automatiquement depuis le `content/releases`. 

Données sources : swisstopo (swissBOUNDARIES3D, swissTLM3D, swissALTI3D), OFS (STATPOP 2023), © contributeurs OpenStreetMap. Système de coordonnées : MN95 (EPSG:2056).
