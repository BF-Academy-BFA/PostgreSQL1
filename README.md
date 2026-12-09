# SQL et bases de données avec PostgreSQL

Suivi de formation, Phase 1 d'EDEM-110. Parcours orienté Master en informatique (Data Engineering, systèmes distribués, architecture logicielle).

> **English summary.** This repository documents a structured SQL and PostgreSQL course: lessons, exercises, projects and a chronological progress log. The goal is to reach a solid foundation in relational databases, from basic queries to data modeling, transactions and indexing, and to be able to work in English-speaking technical teams. Phase 1 ends around 27 February 2027. Project documentation is written in English from the final project onward.

État au 9 décembre 2026.

## Sommaire

1. [Objectifs](#1-objectifs)
2. [Méthode et principes](#2-méthode-et-principes)
3. [Environnement](#3-environnement)
4. [Programme](#4-programme)
5. [Projets](#5-projets)
6. [Calendrier indicatif](#6-calendrier-indicatif)
7. [Progression à ce jour](#7-progression-à-ce-jour)
8. [Organisation du dépôt](#8-organisation-du-dépôt)
9. [Journal des séances](#9-journal-des-séances)

## 1. Objectifs

À la fin de la Phase 1, être capable de :

- comprendre le fonctionnement des bases de données relationnelles ;
- concevoir un modèle de données ;
- créer et gérer des bases PostgreSQL ;
- écrire des requêtes SQL simples et complexes (CRUD, jointures, agrégations, sous-requêtes, CTE) ;
- appliquer les contraintes d'intégrité et comprendre la normalisation ;
- utiliser les transactions, comprendre les index et lire un plan d'exécution ;
- relier une application Python à PostgreSQL ;
- construire une base de données adaptée à une application réelle ;
- lire la documentation officielle de PostgreSQL, en anglais.

## 2. Méthode et principes

**Structure de chaque leçon :** objectifs, concepts et définitions, syntaxe, exemples progressifs, cas pratique, exercices, évaluation de compréhension.

**Règles de travail**

- Les requêtes sont écrites à la main, avec les sorties réelles de `psql` collées dans les réponses, erreurs comprises.
- Les corrections ne sont données qu'après les réponses.
- Une leçon est validée à partir de 80 % à l'évaluation.
- Le programme passe avant le calendrier : le calendrier glisse si nécessaire, le programme ne se réduit pas.
- Les notions mal maîtrisées sont reprises dans les séances suivantes.
- Les projets sont documentés et archivés dans ce dépôt.

**Rythme :** deux séances d'environ 4 h par semaine. Lundi : cours. Jeudi : exercices, travaux pratiques, modélisation, évaluation. La grande séance d'exercices hebdomadaire d'EDEM-110 (vendredi ou samedi) comporte un bloc SQL quand le planning global le prévoit.

## 3. Environnement

- Système : Windows
- SGBD : PostgreSQL (référence), client en ligne de commande `psql`
- Outils complémentaires : pgAdmin, DBeaver
- Messages d'erreur en anglais, documentation officielle de PostgreSQL

## 4. Programme

Détail dans `programme/sql-programme-phase-1.md`.

| Leçon | Contenu |
|---|---|
| 1 | Bases de données, PostgreSQL, DDL, `SELECT` |
| 2 | `UPDATE`, `DELETE`, filtres, `NULL`, `CASE` |
| 3 | Fonctions (chaînes, nombres, dates), conversions, `COALESCE`, `NULLIF` |
| 4 | Clés primaires et étrangères, contraintes, relations |
| 5 | Jointures |
| 6 | Agrégations, `GROUP BY`, `HAVING` |
| 7 | Sous-requêtes, opérateurs ensemblistes |
| 8 | CTE, fonctions de fenêtrage (introduction) |
| 9 | Modélisation (MCD, MLD, MPD) |
| 10 | Normalisation |
| 11 | Transactions, ACID, contraintes, gestion d'erreurs |
| 12 | Isolation, concurrence, verrous, deadlocks |
| 13 | Index, `EXPLAIN`, optimisation |
| 14 | Vues, séquences, `IDENTITY`, fonctions PostgreSQL |
| 15 | Rôles, privilèges, sauvegarde et restauration |
| 16 | Connexion Python, documentation, projet final |

Hors Phase 1 (Phase 2) : PL/SQL (Oracle), PL/pgSQL avancé, SQL pour le Data Engineering.

## 5. Projets

Un projet pratique après chaque groupe de deux leçons, et un projet transversal à la fin de chaque mois.

| Projet | Après | Sujet |
|---|---|---|
| Fiche scolarité | Leçon 3 | Requête combinant fonctions, conversions et gestion des `NULL` |
| SQL-1 | Leçons 4-5 | Gestion des étudiants (étudiants, formations, cours, inscriptions, notes) |
| SQL-2 | Leçons 6-7 | Rapports d'analyse sur la base étudiants |
| SQL-3 | Leçons 8-9 | Gestion d'une bibliothèque (conception et requêtes) |
| SQL-4 | Leçons 10-11 | Normalisation et transactions sur la bibliothèque |
| SQL-5 | Leçons 12-13 | Optimisation avec `EXPLAIN ANALYZE` et index |
| SQL-6 | Leçons 14-15 | Vues, rôles, sauvegarde et restauration |
| Projet final | Leçon 16 | Base de données d'un restaurant, connectée à Python |

Chaque projet comprend un cahier des charges, un modèle de données, les scripts SQL, des jeux de données de test et une documentation.

## 6. Calendrier indicatif

| Échéance | Jalons |
|---|---|
| Vers le 27 décembre 2026 | Fin du mois 1 : Projet SQL-1, contribution au projet transversal 1 |
| Vers le 27 janvier 2027 | Fin du mois 2 : Projet SQL-3, contribution au projet transversal 2 |
| Vers le 27 février 2027 | Fin de la Phase 1 : projet final, contribution au projet intégrateur |

Les dates sont indicatives. Le détail hebdomadaire est dans `programme/sql-programme-phase-1.md`.

## 7. Progression à ce jour

| Leçon | Statut | Résultat |
|---|---|---|
| Diagnostic initial | Réalisé | Notions comprises (clés, jointures, index, atomicité), écriture SQL fragile, habitudes MySQL à corriger |
| 1 | Réalisée | 14 / 24 (58 %) à la première correction ; semaine 1 validée par un test de rattrapage à 4 / 5 (80 %) |
| 2 | Réalisée, non validée | 22,25 / 30 (74 %) ; test de rattrapage 2,5 / 5. La leçon suivante a été abordée sans validation formelle |
| 3 | Terminée, non validée | Exercices 1 à 5 : 17 / 22 ; note globale 24,5 / 38 (64 %). Restent à traiter : exercices 6d, 6e, 7, question 4 de l'évaluation, correctif de l'exercice 2b, requête combinée du cas pratique |
| 4 à 16 | À venir | |

**Difficultés récurrentes relevées :** guillemets simples et doubles, logique à trois valeurs du `NULL`, ordre des clauses, rédaction de prédictions avant exécution, lecture de la documentation officielle. Elles sont reprises dans les séances de consolidation.

**Points solides :** lecture des messages d'erreur et correction autonome, `LEFT JOIN` avec `IS NULL`, `CASE`, filtres, formatage de dates, usage de `BEGIN` et `ROLLBACK`.

## 8. Organisation du dépôt

Structure recommandée :

```text
.
├── README.md
├── programme/
│   └── sql-programme-phase-1.md
├── lecons/
│   ├── sql-lecon-01-bases-ddl-select.md
│   ├── sql-lecon-02-update-delete-filtres-null-case.md
│   └── sql-lecon-03-fonctions-chaines-nombres-dates-conversions.md
├── exercices/
├── projets/
│   ├── sql-projet-1-etudiants/
│   ├── sql-projet-3-bibliotheque/
│   └── sql-projet-final-restaurant/
└── comptes-rendus/
```

Les fichiers de cours et de projets portent en préfixe le nom de la matière (`sql-`).

## 9. Journal des séances

Les comptes rendus sont ajoutés ci-dessous, du plus ancien au plus récent, après chaque séance. Chaque entrée contient : date, leçons étudiées, notions abordées, exercices et projets réalisés, résultats obtenus, difficultés rencontrées, prochaine étape. Seules les activités réellement effectuées y figurent.

*(Aucun compte rendu de séance n'est encore consigné : la première entrée sera ajoutée après la prochaine séance.)*
