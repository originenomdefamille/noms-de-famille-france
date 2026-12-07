---
license: cc-by-4.0
language:
- fr
pretty_name: Noms de famille de France, origine et histoire (Origine Nom de Famille)
size_categories:
- 1K<n<10K
task_categories:
- text-classification
- question-answering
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

Un fichier : `noms-de-famille-france.csv` (UTF-8, séparateur virgule).

| Colonne | Contenu |
| --- | --- |
| `nom` | Le nom de famille |
| `titre` | Le titre de la fiche |
| `resume` | Le résumé de la fiche, environ 250 signes |
| `url` | L'adresse de la fiche complète, qui cite ses sources |
| `publie_le` | La date de publication de la fiche |

## Étude de décembre 2026 : les noms qui ne naissent plus

Un second fichier, `etude-2026-12-noms-qui-ne-naissent-plus.csv`, recense les **5 080 noms de famille** donnés à au moins un enfant né en France entre 1891 et 1920 et à aucun enfant né entre 1991 et 2000 : naissances par décennie, graphies de l'INSEE fusionnées (ponctuation, espaces et accents), et une colonne qui signale les noms sans aucune naissance depuis 1981. Source : INSEE, fichier des noms (état civil), édition 2008 (https://www.insee.fr/fr/statistiques/3536630), réutilisé sous la Licence Ouverte. Article et limites : https://originenomdefamille.fr/blog/noms-de-famille-qui-ne-naissent-plus-insee

## D'où viennent les données

Chaque fiche est rédigée par Origine Nom de Famille à partir de sources citées sur la fiche elle-même : fichier des personnes décédées de l'INSEE, registres paroissiaux et d'état civil, Gallica, archives départementales et dictionnaires de patronymes. La méthode est décrite sur la page [Méthode et sources](https://originenomdefamille.fr/methode-et-sources).

Le jeu ne contient que des textes publiés par le site et aucune donnée personnelle. Il retrace l'histoire d'un **nom**, pas la filiation d'une famille. Les nombres de naissances sont des ordres de grandeur ; la fiche complète dit quand une source manque.

## Licence et citation

Licence [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr). Toute réutilisation cite la source avec un lien :

> Origine Nom de Famille, « Noms de famille de France : origine et histoire », https://originenomdefamille.fr

## Mise à jour

Le jeu est régénéré à partir des fiches publiées sur le site. Version du 7 décembre 2026.

## Contact

oria@originenomdefamille.fr
