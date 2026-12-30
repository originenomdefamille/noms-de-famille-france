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
- config_name: grande_migration_departements
  data_files: grande-migration-2026-12-departements.csv
- config_name: grande_migration_flux
  data_files: grande-migration-2026-12-flux.csv
- config_name: grande_migration_communes
  data_files: grande-migration-2026-12-communes.csv
- config_name: grande_migration_guerres
  data_files: grande-migration-2026-12-guerres.csv
- config_name: rues_departements
  data_files: rues-2026-12-departements.csv
- config_name: rues_patronymes
  data_files: rues-2026-12-patronymes.csv
- config_name: rues_personnalites
  data_files: rues-2026-12-personnalites.csv
- config_name: rues_noms_eteints
  data_files: rues-2026-12-noms-eteints.csv
- config_name: rues_hierarchie_voies
  data_files: rues-2026-12-hierarchie-voies.csv
- config_name: legion_honneur_departements
  data_files: legion-honneur-2026-12-departements.csv
- config_name: legion_honneur_patronymes
  data_files: legion-honneur-2026-12-patronymes.csv
- config_name: legion_honneur_decennies_particules
  data_files: legion-honneur-2026-12-decennies-et-particules.csv
- config_name: legion_honneur_femmes_metiers_grades
  data_files: legion-honneur-2026-12-femmes-metiers-et-grades.csv
- config_name: legion_honneur_hors_metropole_monde
  data_files: legion-honneur-2026-12-hors-metropole-et-monde.csv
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

<!-- migration:debut -->
## La grande migration des Français (décembre 2026)

Où meurt-on quand on est né dans la Creuse, à Paris ou à La Réunion ? L'étude rapproche le lieu de naissance et le lieu de décès de **24 516 666 personnes** nées en France de 1890 à 1979 et mortes en France de 1970 à 2025, à 40 ans ou plus. Carte animée, 101 pages de département, méthode : https://originenomdefamille.fr/grande-migration-des-francais

| Fichier | Lignes | Contenu |
| --- | --- | --- |
| `grande-migration-2026-12-departements.csv` | 101 | Une ligne par département de naissance : part morte sur place, part encore domiciliée dans le département, distances, trois premières destinations, part par décennie de naissance |
| `grande-migration-2026-12-flux.csv` | 9 879 | Du département de naissance au département de décès, par décennie de naissance : à 40 ans et plus, puis au même âge (70 à 79 ans) |
| `grande-migration-2026-12-communes.csv` | 29 426 | Une ligne par commune de naissance d'au moins 100 natifs suivis : part morte dans la commune et dans le département, distance médiane |
| `grande-migration-2026-12-guerres.csv` | 342 | Les naissances déplacées par les deux guerres : trajets nettement plus fréquents qu'en temps ordinaire |

### À savoir avant de s'en servir

- **C'est le lieu du décès, pas celui du dernier domicile.** On meurt souvent à l'hôpital, parfois dans le département voisin. Les colonnes `etat_civil_…` du fichier des départements viennent d'une autre source, l'état civil de l'INSEE (décès de 1999 à 2020 et de 2023 à 2025), et permettent de mesurer l'écart.
- **C'est le lieu de l'accouchement, pas celui de la résidence des parents.** Avec les maternités, les naissances se concentrent dans les villes à partir des années 1950.
- Les générations récentes ne sont représentées que par leurs morts : les natifs des années 1970 suivis ici ont disparu entre 40 et 55 ans. Pour comparer deux générations, prendre les colonnes `…_morts_a_70_79_ans` (trajets) et `…_morts_a_70_79_ans_pct` (parts), au même âge, jamais les chiffres bruts. Pour l'outre-mer, elles ne comptent que les décès survenus depuis 1990.
- Le fichier ne contient ni les personnes mortes avant 1970, ni la plupart de celles mortes à l'étranger.
- Les départements sont ceux d'aujourd'hui : les naissances de l'ancienne Seine et de la Seine-et-Oise sont reclassées d'après la commune.
- Mayotte repose sur 3 819 natifs, nés dans dix communes sur dix-sept : les codes de naissance des sept autres ont aussi servi à l'Indochine.
- Les décès des natifs de l'étranger ne sont presque pas connus avant 1990 : les colonnes sur l'origine des morts d'un département partent de cette année-là.
- **Aucun compte inférieur à dix** : la case porte `<10`, elle est vide, ou la ligne est absente. Les effectifs des trajets et des communes sont arrondis à la dizaine, pour qu'aucune soustraction ne permette de les retrouver.

Source : INSEE, [fichier des personnes décédées](https://www.data.gouv.fr/fr/datasets/fichier-des-personnes-decedees/), Licence Ouverte 2.0 ; les oppositions déclarées à l'INSEE ont été retirées.
<!-- migration:fin -->

<!-- rues:debut -->
## Les noms de famille gravés sur les plaques de rues de France (décembre 2026)

Quels noms de famille dominent la voirie française, quelle est la part réelle de femmes selon le département et le type de voie (du boulevard à l'impasse), et quels patronymes éteints à l'état civil ne survivent plus aujourd'hui que sur une plaque de rue ? L'étude croise **2 189 651 voies uniques** (26 041 487 adresses dans les 101 départements, Base Adresse Nationale du 29 décembre 2026) avec les fichiers INSEE (patronymes 1891-2000, prénoms 1900-2025, décès) et Wikidata. Moteur de recherche par nom de famille, cartes et méthode : https://originenomdefamille.fr/noms-de-rues

| Fichier | Lignes | Contenu |
| --- | --- | --- |
| `rues-2026-12-departements.csv` | 101 | Une ligne par département : voies BAN, part de personnalités, part de femmes (avec et sans saintes, en voies et en adresses postales), figure n° 1, noms éteints sur plaques |
| `rues-2026-12-patronymes.csv` | 13 436 | Tous les noms de famille présents sur au moins 3 voies en France : voies de personnalités, microtoponymes, voies Saint-/Sainte- à part, adresses, naissances INSEE 1891-2000, statut d'extinction et ratio |
| `rues-2026-12-personnalites.csv` | 4 509 | Toutes les personnalités identifiées dans Wikidata présentes sur au moins 3 voies : QID, genre, patronyme, domaine, dates, voies, adresses, répartition prestige/ordinaire/secondaire |
| `rues-2026-12-noms-eteints.csv` | 329 | Les patronymes sans naissance INSEE en 1991-2000 qui survivent sur une plaque de rue de personnalité, avec berceau, exemple de voie et traces Wikidata / Léonore / Mémoire des Hommes |
| `rues-2026-12-hierarchie-voies.csv` | 17 | Part des noms de femmes et d'hommes par type de voie (boulevard, avenue, place, rue, allée, impasse, square…) en nombre de voies et en adresses postales |

### Sources et licences

- Base Adresse Nationale (BAN), `adresses-france.csv.gz` (29 décembre 2026), IGN / DINUM / ANCT, Licence Ouverte 2.0.
- INSEE, fichier des noms (1891-2000), fichier des prénoms (1900-2025) et fichier des personnes décédées, Licence Ouverte 2.0.
- Wikidata (entités humaines Q5, genre P21, métiers P106, dates P569/P570, liens P138), CC0.
<!-- rues:fin -->

<!-- legion:debut -->
## Deux siècles de Légion d'honneur (1802-1977) (décembre 2026)

Quels départements, quelles femmes et quels noms de famille ont réellement concentré les honneurs sur 175 ans ? L'étude croise les **381 156 dossiers historiques de la Base Léonore** (personnes décédées avant 1977, zéro sujet RGPD ; Archives nationales, export du 2 novembre 2026) avec l'archive complète de 2018 (381 156 lignes : noms de jeune fille `NOM-JF`, `NOM-MARI`, `DATE-REV`, vues numérisées), **27 593 notices Wikidata** et les fichiers INSEE (naissances 1891-2000, populations historiques 1901/1936/1962 et échantillon non tronqué de 7 578 764 décès INSEE pour les particules). Étude complète, moteur sur 115 579 patronymes et méthode : https://originenomdefamille.fr/legion-d-honneur

| Fichier | Lignes | Contenu |
| --- | --- | --- |
| `legion-honneur-2026-12-departements.csv` | 101 | Une ligne par département actuel : effectifs, hommes, femmes, part de femmes, densité pour 10 000 hab. (1901/1936/1962), cohorte appariée 1891-1920, bascule du traité de Francfort (1780-1870 vs 1871-1918), particules |
| `legion-honneur-2026-12-patronymes.csv` | 14 236 | Tous les patronymes comptant au moins 5 dossiers Léonore (particules inversées rétablies) : dossiers, femmes, mentions par nom de jeune fille, liens Wikidata, naissances INSEE (1891-1920 et 1891-2000), taux et indice de surreprésentation |
| `legion-honneur-2026-12-decennies-et-particules.csv` | 20 | Évolution par décennie de naissance (1740-1939) : effectifs, part de femmes et courbe politique des particules « de / d' » |
| `legion-honneur-2026-12-femmes-metiers-et-grades.csv` | 17 | Comparaison hommes / femmes vérifiée (Wikidata P166 et P106, hors 5 erreurs d'assignation de sexe) par grade (Chevalier à Grand-croix) et par grande famille de métier |
| `legion-honneur-2026-12-hors-metropole-et-monde.csv` | 35 | Les 18 976 dossiers nés hors des 101 départements actuels : Algérie (1830-1962, 5 629 dossiers), Empire, anciens États européens de l'époque napoléonienne et monde |

### À savoir avant de s'en servir

- **Périmètre clos avant 1977** : aucun titulaire vivant ni décédé après 1977 ; la part de 0,63 % de femmes (2 405 dossiers) reflète 1802-1977 et non les promotions contemporaines.
- **Incendie du Palais de Salm (mai 1871)** : les cohortes nées avant 1820 sont partiellement reconstituées.
- **Biais de notoriété Wikidata (7,24 %)** : les statistiques de grades et métiers portent uniquement sur les notices liées à Wikidata et ne sont pas extrapolées aux 381 156 dossiers.
- **Dénominateurs INSEE et choc démographique du XXe siècle** : les deux étalons (cohorte contemporaine 1891-1920 et siècle 1891-2000) sont publiés côte à côte afin de distinguer la surreprésentation historique de la contraction démographique du XXe siècle (dont la Shoah) sur certains patronymes alsaciens-lorrains.

### Sources et licences

- Archives nationales, [Base Léonore](https://www.data.gouv.fr/fr/datasets/base-de-donnees-leonore/) (export du 2 novembre 2026 + métadonnées complètes 2018), Licence Ouverte 2.0.
- Wikidata (`P21`, `P106`, `P166`, `P570`, `frwiki`), CC0 1.0.
- INSEE, fichier des noms (1891-2000), séries historiques de population (1876-2023), COG 1943+ et fichier des personnes décédées (1975-1995), Licence Ouverte 2.0.
<!-- legion:fin -->

## Étude de décembre 2026 : les noms qui ne naissent plus

Le fichier `etude-2026-12-noms-qui-ne-naissent-plus.csv` recense les **5 080 noms de famille** donnés à au moins un enfant né en France entre 1891 et 1920 et à aucun enfant né entre 1991 et 2000 : naissances par décennie, graphies de l'INSEE fusionnées (ponctuation, espaces et accents), et une colonne qui signale les noms sans aucune naissance depuis 1981. Source : INSEE, fichier des noms (état civil), édition 2008 (https://www.insee.fr/fr/statistiques/3536630), réutilisé sous la Licence Ouverte. Article et limites : https://originenomdefamille.fr/blog/noms-de-famille-qui-ne-naissent-plus-insee

## D'où viennent les données

Chaque fiche est rédigée par Origine Nom de Famille à partir de sources citées sur la fiche elle-même : fichier des personnes décédées de l'INSEE, registres paroissiaux et d'état civil, Gallica, archives départementales et dictionnaires de patronymes. La méthode est décrite sur la page [Méthode et sources](https://originenomdefamille.fr/methode-et-sources).

Le jeu réunit des textes publiés par le site et des comptes tirés des fichiers de l'INSEE. Il ne contient aucune donnée sur une personne. Il retrace l'histoire d'un **nom**, pas la filiation d'une famille. Les nombres de naissances sont des ordres de grandeur ; la fiche complète dit quand une source manque.

## Licence et citation

Licence [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr). Toute réutilisation cite la source avec un lien :

> Origine Nom de Famille, « Noms de famille de France : origine et histoire », https://originenomdefamille.fr

## Mise à jour

Le jeu est régénéré à partir des fiches publiées sur le site. Index des fiches : version du 7 décembre 2026. Atlas : version du 25 décembre 2026. La grande migration des Français : version du 28 décembre 2026. Les noms de rues et Deux siècles de Légion d'honneur : versions du 30 décembre 2026.

## Contact

oria@originenomdefamille.fr
