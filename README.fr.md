# Choc de santé après 50 ans : trajectoires d'emploi, inégalités sociales et biais de collecte

[English](README.md) · **Français**

Que devient l'emploi des personnes qu'un problème de santé grave touche en fin de carrière ? Qui sort de l'emploi, à quelle vitesse et par quelle porte, et une enquête en ligne verrait-elle juste ? P1 étudie ces questions avec l'enquête SHARE (Survey of Health, Ageing and Retirement in Europe, release 9.0.0) dans six pays : France, Allemagne, Suède, Italie, Espagne et Pays-Bas.

Ce dépôt ne contient, pour l'instant, que de courtes notes de résultats, le plan d'analyse et le code seront ajoutés.  Il ne contient **aucune donnée** : les microdonnées SHARE sont accessibles gratuitement, sur inscription et pour un usage scientifique ([share-eric.eu](https://share-eric.eu)), et ne peuvent pas être redistribuées. P1 est un projet personnel de statistique appliquée, indépendant de SHARE-ERIC.

## Questions

| | Question | Module |
|---|---|---|
| Q1 | Une enquête en ligne sur ce sujet serait-elle biaisée, et le redressement corrige-t-il ce biais ? | M1 |
| Q2 | Quels profils de santé au moment du choc, et quelles trajectoires d'emploi ensuite ? | M2A, M2B |
| Q3 | À quelle vitesse et par quelle porte (maladie ou invalidité, chômage, retraite, décès) sort-on de l'emploi ? | M3R, M3P |
| Q4 | Quel est l'effet causal du choc sur l'emploi, et pour qui est-il le plus fort ? | M4 |
| Q6 | Parmi les personnes touchées, rester en emploi protège-t-il la santé ultérieure ? | M6 |

Q5 (réformes de l'âge légal de la retraite, ou pénibilité comme relais du gradient social ; module M5) reste une solution de repli pour M6.

Deux designs, dont la concordance est un résultat en soi :

- **Prospectif (P).** Vagues régulières 1, 2, 4, 5, 6, 8 et 9, espacées d'environ deux ans. Choc : premier nouveau diagnostic d'infarctus, d'AVC, de cancer ou de maladie pulmonaire chronique entre deux vagues, chez les 50-62 ans en emploi à la vague précédente.
- **Rétrospectif (R).** Histoires de vie SHARELIFE (vagues 3 et 7) et Job Episodes Panel, un statut par année. Choc : plus ancienne période de mauvaise santé ou d'invalidité d'au moins un an, débutant entre 40 et 60 ans, chez les personnes en emploi l'année précédente.

## Modules et état d'avancement

En novembre 2026.

| Module | Méthodes | État |
|---|---|---|
| M0 | Chaîne de traitement (`targets`, `renv`, Quarto) ; inventaire de structure de la release 9.0.0, noms et libellés seulement | fait |
| M1 | Redressement d'un échantillon d'internautes : calage sur marges, pseudo-poids par score de propension, doublement robuste, MRP ; étude de simulation (ADEMP) ; indices MUBP pour la sélection non ignorable | premier passage (20 réplications) ; passage final à venir |
| M2A | Classes latentes de la santé au moment du choc ; corrections en deux étapes et BCH | fait |
| M2B | Analyse de séquences : distance OMspell, PAM pondéré, typologie multicanal, stabilité par bootstrap, analyse de discordance, logit multinomial | fait |
| M3R, M3P | Risques concurrents : incidence cumulée, risques cause-spécifiques et de sous-distribution ; temps discret avec censure par intervalle | à faire |
| M4 | Double différence à traitement échelonné (Callaway-Sant'Anna, Sun-Abraham, imputation), HonestDiD, E-values | à faire |
| M6 | Confusion dépendante du temps : modèle structural marginal (IPTW) et g-formule paramétrique, validés d'abord sur données simulées | à faire |
| VR | Validation du rappel rétrospectif : vagues régulières face à SHARELIFE | à faire |

## Résultats à ce stade

Chaque note tient en deux pages : les résultats pour un lecteur non statisticien, puis une annexe méthodologique.

| Module | Note | Français | Anglais |
|---|---|---|---|
| M1 | Redresser une enquête en ligne auprès des 50 ans et plus | [PDF](notes/note_m1.pdf) | [PDF](notes/note_m1_en.pdf) |
| M2A | Le retentissement d'un diagnostic grave chez les 50–62 ans en emploi | [PDF](notes/note_m2a.pdf) | [PDF](notes/note_m2a_en.pdf) |
| M2B | Trajectoires d'emploi après un problème de santé durable | [PDF](notes/note_m2b.pdf) | [PDF](notes/note_m2b_en.pdf) |

- **M1.** Redresser les réponses des internautes par l'âge, le sexe, le diplôme et le pays divise par deux l'erreur sur le taux d'emploi, mais corrige peu les limitations d'activité ; avec la santé perçue, l'écart sur ces dernières tombe à 1,5 point. L'emploi reste surestimé d'environ 5 points, quelle que soit la méthode. Premier passage : les chiffres encore à mettre à jour sont en rouge dans la note.
- **M2A.** Après un diagnostic grave, deux profils : retentissement limité (62 %) et retentissement sévère (38 %). Ils séparent la sévérité, pas les diagnostics ; les diplômés du supérieur ont environ quatre fois moins de chances (au sens des cotes) d'avoir le profil sévère.
- **M2B.** Quatre trajectoires : maintien dans l'emploi salarié (32 %), retraite rapide (26 %), indépendants (10 %) et sortie vers la maladie ou l'invalidité (32 %, groupe composite, fait en partie de suivis courts). L'âge au début du problème de santé est ce qui les distingue le plus.

<!-- ## Pré-enregistrement

Le plan d'analyse (PDF) a été rédigé avant tout accès aux données : [`plan/`](plan/).

| Version | Date | Principales modifications |
|---|---|---|
| 1.0 | 27 septembre 2026 | version initiale |
| 1.1 | 9 octobre 2026 | approche par étapes corrigée pour les classes latentes, règles de décision regroupées, déclaration de connaissance préalable |
| Addendum A1 | 15 octobre 2026 | Q6 et module M6 (g-méthodes), validés par simulation |
| 1.2 | octobre 2026 | définitions des chocs après comptage, résultats de M2A, spécification de M2B complétée ; Zenodo au lieu d'OSF |

- La version 1.2 est gelée par le tag Git `plan-v1.2`, posé avant toute lecture des issues d'emploi, et archivée sur Zenodo (DOI : **[à compléter]**) : contrairement aux dates de commit, la date de l'archive ne peut pas être modifiée.
- M1 (deux premières quantités), M2A et les comptages de chocs ont été réalisés avant le gel, comme l'autorisait la v1.1. Chaque contact avec les données avant le gel figure au journal des accès joint au tag.
- Les analyses des issues sont verrouillées dans le code : `m2b_sequences.qmd` s'arrête avant d'ouvrir le Job Episodes Panel tant que `plan_gele` vaut `FALSE`.
- Tout écart ultérieur est déclaré et signalé comme exploratoire, comme le diagnostic de la censure de M2B.

## Arborescence

```text
.
├── README.md, README.fr.md
├── _targets.R                  pipeline (M0 : inventaire de structure)
├── _quarto.yml                 rapports exécutés depuis la racine
├── cartographie_share.qmd      objets du plan face aux variables SHARE
├── m1_benchmark.qmd            M1
├── m2a_comptages.qmd           M2A : comptage des chocs
├── m2a_classes.qmd             M2A : classes latentes
├── m2b_comptages.qmd           M2B : comptage des chocs rétrospectifs
├── m2b_sequences.qmd           M2B : analyse de séquences (verrouillée jusqu'au gel du plan)
├── R/                          chemins, inventaire, cartographie ; seul lecture_valeurs.R lit des valeurs
├── config/cartographie.csv     objets du plan × modules SHARE × vagues × motifs de recherche
├── reports/00_inventaire.qmd   rapport d'inventaire
├── plan/                       plan d'analyse et addendum (PDF)
├── notes/                      notes de deux pages : sources LaTeX, PDF (FR, EN), scripts des figures
├── docs/
│   ├── securite_donnees.md         conditions d'usage SHARE traduites en règles concrètes
│   └── journal_acces_donnees.md    connaissance préalable des données
├── scripts/
│   ├── installer_dependances_systeme.sh
│   ├── initialiser_projet.R
│   ├── premiers_controles.R        premiers comptages et couverture
│   └── git-hooks/pre-commit        refuse données, dérivés, gros fichiers, identifiants
└── tests/test_inventaire.R     test sur fichiers factices
```

Générés et ignorés par Git : `renv/library/`, `_targets/`, `output/`, `reports/*.html`. Les fichiers dérivés individuels (`Data/derives/`) ne quittent jamais le support chiffré.

## Reproduire les analyses

Prérequis : Linux (développé sous Ubuntu 26.04), R 4.5 ou plus récent, Quarto CLI, un compte utilisateur SHARE.

1. **Données.** Télécharger la release 9.0.0 (vagues 1 à 9 au format Stata, Job Episodes Panel, couverture toutes vagues, poids longitudinaux) sur un support chiffré. Y garder aussi la copie de travail de ce dépôt, puisque les fichiers dérivés individuels s'écrivent à l'intérieur. Indiquer `P1_SHARE_DIR=/chemin/vers/share-data` dans `~/.Renviron`, hors du dépôt, puis redémarrer R.
2. **Système et R.** Relire, puis lancer `bash scripts/installer_dependances_systeme.sh` ; ensuite `Rscript scripts/initialiser_projet.R` (bibliothèque `renv`, paquets en binaires quand ils existent).
3. **Hook Git.** `git config core.hooksPath scripts/git-hooks`.
4. **Contrôle.** `Rscript tests/test_inventaire.R` doit afficher `OK`.
5. **Inventaire (M0).** Dans R, à la racine : `targets::tar_make()`. Il lit noms, libellés et étiquettes, jamais de valeurs individuelles. Puis `Rscript scripts/premiers_controles.R` pour les premiers comptages.
6. **Modules.** Depuis la racine, dans cet ordre : `cartographie_share.qmd`, `m1_benchmark.qmd`, `m2a_comptages.qmd`, `m2a_classes.qmd`, `m2b_comptages.qmd`, `m2b_sequences.qmd`, chacun par `quarto render <fichier>`. Graine et paramètres sont en tête de chaque fichier ; les tables agrégées vont dans `output/`.
7. **Notes.** Dans `notes/`, par exemple `python fig_m1_restitution.py ../output fig_m1_restitution.pdf fr`, puis deux passes de `pdflatex note_m1.tex`.

Les paquets R viennent en binaires du Posit Package Manager (`manylinux_2_28`) ; sans lui, `renv` compile depuis les sources, ce qui fonctionne mais prend du temps sur un petit portable. Le Job Episodes Panel est le plus gros fichier : il est lu avec `col_select` et réduit aux six pays.

## Protection des données

- Les fichiers SHARE et les fichiers dérivés individuels restent sur le support chiffré : jamais dans Git, jamais envoyés à un service cloud ni à un outil d'IA.
- Seules en sortent des tables agrégées : effectifs de 1 à 9 masqués, autres effectifs arrondis à 5, pour qu'aucune petite cellule ne se déduise par différence. Les figures des notes sont tirées de ces tables.
- Chaque contact avec les données est inscrit au journal `output/journal_acces.csv`.
- Aucune tentative de réidentification. Aucune ligne de données, aucune sortie de `head()`, `str()` ou `View()` sur des données réelles n'est partagée.
- Le hook pre-commit bloque fichiers de données, dérivés, gros fichiers et identifiants SHARE. RStudio n'enregistre jamais l'espace de travail dans `.RData`, et la complétion de code en ligne est désactivée.

**Assistance d'une IA.** Une partie du code et des notes a été rédigée avec un assistant d'IA (Claude, Anthropic). Il n'a jamais reçu que du code, des messages d'erreur sans valeurs individuelles, des noms et libellés de variables, et des tableaux agrégés sans petites cellules.

## Citation des données

Ce projet utilise les données de SHARE, vagues 1, 2, 3, 4, 5, 6, 7, 8 et 9 (DOI : 10.6103/SHARE.w1.900, 10.6103/SHARE.w2.900, 10.6103/SHARE.w3.900, 10.6103/SHARE.w4.900, 10.6103/SHARE.w5.900, 10.6103/SHARE.w6.900, 10.6103/SHARE.w7.900, 10.6103/SHARE.w8.900, 10.6103/SHARE.w9.900), et du Job Episodes Panel généré (DOI : 10.6103/SHARE.jep.900) ; voir Börsch-Supan et al. (2013) pour les détails méthodologiques. Liste de tous les jeux SHARE utilisés, avec leurs DOI : [`docs/securite_donnees.md`](docs/securite_donnees.md).

**[À coller : paragraphe officiel de financement SHARE, release 9.0.0, depuis share-eric.eu/data/data-access/citation-requirements.]**

Références méthodologiques : Börsch-Supan et al. (2013), *International Journal of Epidemiology*, 42(4) ; Bergmann et al. (2025), SHARE Working Paper 104-2025 ; Brugiavini et al. (2019), SHARE Working Paper 36-2019 (Job Episodes Panel).

## Citer ce dépôt

Alberi, M. (2026). *Choc de santé après 50 ans (SHARE) : plan d'analyse et code*, version `plan-v1.2`. Zenodo. DOI : **[à compléter]**.

## Licence

**[À choisir : par exemple MIT pour le code et CC BY 4.0 pour les notes.]** Les données SHARE n'en relèvent pas : leur usage est régi par les conditions d'usage SHARE.

Auteur : Markus Alberi.
