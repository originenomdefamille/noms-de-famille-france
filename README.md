---
license: cc-by-4.0
language:
- fr
pretty_name: Noms de famille de France, origine et histoire (Origine Nom de Famille)
size_categories:
- 100K<n<1M
task_categories:
- text-classification
- question-answering
configs:
- config_name: atlas_noms_typiques
  default: true
  data_files: atlas-2026-12-noms-typiques.csv
- config_name: atlas_departements
  data_files: atlas-2026-12-departements.csv
- config_name: atlas_noms_eteints
  data_files: atlas-2026-12-noms-eteints.csv
- config_name: atlas_terminaisons
  data_files: atlas-2026-12-terminaisons.csv
- config_name: atlas_naissances_par_nom_et_departement
  data_files: atlas-2026-12-naissances-par-nom-et-departement-*.csv
- config_name: fiches
  data_files: noms-de-famille-france.csv
- config_name: noms_qui_ne_naissent_plus
  data_files: etude-2026-12-noms-qui-ne-naissent-plus.csv
tags:
- genealogy
- onomastics
- surnames
- france
- généalogie
- noms-de-famille
---

# Noms de famille de France : origine et histoire

Un index ouvert de **2 198 noms de famille** étudiés par [Origine Nom de Famille](https://originenomdefamille.fr), avec pour chacun un titre, un résumé de son histoire (sens, berceau, dispersion, nombre de naissances relevées) et l'adresse de sa fiche complète.

## Contenu

Tous les fichiers sont en UTF-8, séparateur virgule. L'index des fiches, `noms-de-famille-france.csv` :

| Colonne | Contenu |
| --- | --- |
| `nom` | Le nom de famille |
| `titre` | Le titre de la fiche |
| `resume` | Le résumé de la fiche, environ 250 signes |
| `url` | L'adresse de la fiche complète, qui cite ses sources |
| `publie_le` | La date de publication de la fiche |

<!-- atlas:debut -->
## Atlas des noms de famille par département (décembre 2026)

Où naissent les noms de famille ? L'atlas compte, nom par nom, le département et la commune de naissance de **26 367 616 personnes** nées en France, d'après le fichier des personnes décédées de l'INSEE. Carte, recherche d'un nom et 101 pages : https://originenomdefamille.fr/carte-noms-de-famille

| Fichier | Lignes | Contenu |
| --- | --- | --- |
| `atlas-2026-12-departements.csv` | 101 | Une ligne par département : naissances étudiées, noms typiques, part des natifs qui en portent un, terminaison, noms éteints |
| `atlas-2026-12-noms-typiques.csv` | 34 101 | Les noms typiques de chaque département, leur part et leur commune berceau |
| `atlas-2026-12-noms-eteints.csv` | 2 624 | Les noms sans naissance de 1991 à 2000, rattachés à leur département |
| `atlas-2026-12-terminaisons.csv` | 5 252 | La fréquence de chaque terminaison par département, comparée à la France |
| `atlas-2026-12-naissances-par-nom-et-departement-a-k.csv` et `-l-z.csv` | 379 755 | Nom, département, naissances, pour les noms d'au moins trente naissances ; les cases sous dix sont retirées |

### Définitions

- **Nom typique** : au moins 30 naissances dans le département, et au moins la moitié des porteurs nés en France y sont nés. Quand moins de 1 % des natifs portent un nom typique (Paris et six départements voisins), la colonne `nom_signature` reste vide.
- **Nom éteint** : porté par des enfants nés de 1891 à 1920, absent des naissances de 1991 à 2000 (fichier des noms de l'INSEE). Des adultes peuvent encore le porter.
- **Commune berceau** : la commune où le nom naît le plus au-delà de l'attendu. Elle n'est donnée que pour un nom d'au moins 50 naissances en France, et si dix au moins y ont eu lieu.
- **Terminaison** : 52 fins de nom, comptées sur tous les noms, en capitales et sans accents. La colonne du fichier des départements n'est remplie que si la terminaison est portée par au moins 2 % des natifs, 1,5 fois plus fréquente qu'en France, sur vingt noms au moins, sans qu'un seul nom dépasse 40 % du total.

### Limites

- Le fichier ne contient que des personnes décédées depuis 1970, nées surtout entre 1890 et 1950. Il ne décrit pas la population d'aujourd'hui.
- Il donne le lieu de naissance, pas l'origine d'une famille : un nom peut être plus ancien ailleurs.
- Mayotte et la Guyane reposent sur peu de naissances. À Mayotte, une part des naissances relevées est récente, et les porteurs nés ailleurs aux Comores ne sont pas comptés.
- Le fichier des noms de l'INSEE laisse de côté les personnes nées avant 1946 en métropole et mortes avant 1972, ne commence qu'en 1900 outre-mer, et ne retient que les noms donnés au moins 30 fois.
- Les départements sont ceux d'aujourd'hui : les naissances de l'ancienne Seine et de la Seine-et-Oise sont reclassées d'après la commune.
- Les noms sont écrits en capitales, sans accent ni trait d'union. Deux graphies qui ne diffèrent que par une espace sont réunies quand leur géographie est proche (similarité cosinus d'au moins 0,7) ; sinon elles restent deux noms (Le Roy et Leroy, Le Goff et Legoff).
- Aucun nom n'est rattaché à une personne. Les fichiers de l'atlas ne donnent aucun compte inférieur à dix : la case est vide ou la ligne absente, et un pourcentage qui permettrait de retrouver un tel compte est laissé vide. Le total d'un nom en France est exact : l'écart avec la somme des départements montrés correspond aux départements de moins de dix naissances, qui ne sont pas nommés. Le fichier de l'étude ci-dessous reprend, lui, les comptes déjà publiés par l'INSEE.

### Sources

- INSEE, [fichier des personnes décédées](https://www.data.gouv.fr/fr/datasets/fichier-des-personnes-decedees/), Licence Ouverte 2.0.
- INSEE, [fichier des noms](https://www.insee.fr/fr/statistiques/3536630), par département, édition 2008, naissances de 1891 à 2000.
<!-- atlas:fin -->

## Étude de décembre 2026 : les noms qui ne naissent plus

Le fichier `etude-2026-12-noms-qui-ne-naissent-plus.csv` recense les **5 080 noms de famille** donnés à au moins un enfant né en France entre 1891 et 1920 et à aucun enfant né entre 1991 et 2000 : naissances par décennie, graphies de l'INSEE fusionnées (ponctuation, espaces et accents), et une colonne qui signale les noms sans aucune naissance depuis 1981. Source : INSEE, fichier des noms (état civil), édition 2008 (https://www.insee.fr/fr/statistiques/3536630), réutilisé sous la Licence Ouverte. Article et limites : https://originenomdefamille.fr/blog/noms-de-famille-qui-ne-naissent-plus-insee

## D'où viennent les données

Chaque fiche est rédigée par Origine Nom de Famille à partir de sources citées sur la fiche elle-même : fichier des personnes décédées de l'INSEE, registres paroissiaux et d'état civil, Gallica, archives départementales et dictionnaires de patronymes. La méthode est décrite sur la page [Méthode et sources](https://originenomdefamille.fr/methode-et-sources).

Le jeu réunit des textes publiés par le site et des comptes tirés des fichiers de l'INSEE. Il ne contient aucune donnée sur une personne. Il retrace l'histoire d'un **nom**, pas la filiation d'une famille. Les nombres de naissances sont des ordres de grandeur ; la fiche complète dit quand une source manque.

## Licence et citation

Licence [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr). Toute réutilisation cite la source avec un lien :

> Origine Nom de Famille, « Noms de famille de France : origine et histoire », https://originenomdefamille.fr

## Mise à jour

Le jeu est régénéré à partir des fiches publiées sur le site. Index des fiches : version du 7 décembre 2026. Atlas : version du 25 décembre 2026.

## Contact

oria@originenomdefamille.fr
