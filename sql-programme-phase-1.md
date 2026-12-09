# SQL et PostgreSQL : programme adapté de la Phase 1 (EDEM-110)

> Programme révisé le 9 décembre 2026.
> Il remplace l'échéance initiale du 31 décembre 2026 par la fin indicative de la Phase 1 d'EDEM-110 : **27 février 2027**.

## 1. Cadre

- La Phase 1 d'EDEM-110 dure 3 mois à titre **indicatif**. Les fins de mois sont vers le 27 décembre, le 27 janvier et le 27 février.
- **Le programme passe avant le calendrier.** Si une leçon, un projet ou une remédiation prend plus de temps que prévu, le calendrier glisse. Le programme ne se réduit pas.
- Le Data Engineering est retiré de la Phase 1. Il sera traité en Phase 2.
- Le PL/SQL (Oracle) est reporté à la Phase 2.
- Référence : PostgreSQL. Outils : `psql`, pgAdmin ou DBeaver. Documentation officielle lue en anglais.

## 2. Rythme hebdomadaire

| Séance | Jour | Durée | Contenu |
|---|---|---|---|
| 1 | Lundi | environ 4 h | Cours : concepts, syntaxe, démonstrations, exemples |
| 2 | Jeudi | environ 4 h | Exercices progressifs, requêtes complexes, travaux pratiques, modélisation, évaluation |

La grande séance d'exercices hebdomadaire d'EDEM-110 (vendredi ou samedi) comporte un bloc SQL quand le planning global le prévoit. Elle suit une difficulté progressive :

1. exercices d'application directe ;
2. exercices de réflexion et de résolution de problèmes ;
3. exercices combinant plusieurs notions ;
4. petits défis pratiques.

## 3. Principes appliqués

1. Aucune leçon n'est accélérée pour tenir une date.
2. Aucune notion n'est considérée comme acquise sans vérification (évaluation, exercices, et reprise lors de projets).
3. Priorité à la pratique : tu écris toi-même les requêtes.
4. Les notions insuffisamment maîtrisées sont reprises : chaque séance d'exercices commence par un court rappel des notions fragiles des leçons précédentes.
5. Les exercices sont adaptés à ton niveau de progression.
6. La progression reste cohérente avec Python, Git, Linux et Docker (voir section 7).
7. Les projets sont documentés et archivés dans le dépôt GitHub SQL.
8. Validation d'une leçon : au moins 80 % à l'évaluation.

## 4. Programme : 16 leçons

| Leçon | Contenu | Projet de groupe |
|---|---|---|
| 1 | Bases de données, PostgreSQL, DDL, `SELECT` | |
| 2 | `UPDATE`, `DELETE`, filtres, `NULL`, `CASE` | |
| 3 | Fonctions (chaînes, nombres, dates), conversions, `COALESCE`, `NULLIF` | Fiche scolarité (requête combinée) |
| 4 | Clés primaires et étrangères, contraintes d'intégrité, `ON DELETE` / `ON UPDATE`, relations 1-1, 1-N, N-N | Projet SQL-1 |
| 5 | Jointures : `INNER`, `LEFT`, `RIGHT`, `FULL`, `CROSS`, `SELF`, alias | Projet SQL-1 |
| 6 | Agrégations : `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING` | Projet SQL-2 |
| 7 | Sous-requêtes, corrélées, `EXISTS`, `UNION`, `INTERSECT`, `EXCEPT` | Projet SQL-2 |
| 8 | CTE, introduction aux fonctions de fenêtrage | Projet SQL-3 |
| 9 | Modélisation : MCD, MLD, MPD, cardinalités, diagrammes entité-association | Projet SQL-3 |
| 10 | Normalisation (1NF, 2NF, 3NF), dénormalisation | Projet SQL-4 |
| 11 | Transactions, `BEGIN` / `COMMIT` / `ROLLBACK`, ACID, `NOT NULL`, `UNIQUE`, `CHECK`, `DEFAULT`, gestion d'erreurs | Projet SQL-4 |
| 12 | Niveaux d'isolation, concurrence, verrous, deadlocks | Projet SQL-5 |
| 13 | Index, `EXPLAIN`, `EXPLAIN ANALYZE`, plans d'exécution, optimisation | Projet SQL-5 |
| 14 | Vues, vues matérialisées, séquences, colonnes `IDENTITY`, fonctions PostgreSQL, introduction aux procédures stockées | Projet SQL-6 |
| 15 | Utilisateurs, rôles, privilèges, sauvegarde et restauration | Projet SQL-6 |
| 16 | Connexion Python–PostgreSQL, documentation technique, projet final | Projet final |

## 5. Projets

### Projets pratiques (un après chaque groupe de deux leçons)

| Projet | Après | Contenu |
|---|---|---|
| Fiche scolarité | Leçon 3 | Une requête qui combine nom normalisé, email, âge, date formatée, moyenne arrondie. Documenté. |
| SQL-1 : gestion des étudiants | Leçons 4-5 | Cahier des charges, modèle de données (étudiants, formations, cours, inscriptions, notes), scripts SQL, jeux de test, jointures, documentation. |
| SQL-2 : rapports d'analyse | Leçons 6-7 | Statistiques sur la base étudiants : moyennes par formation, classements, étudiants sans inscription, cas avec sous-requêtes. |
| SQL-3 : bibliothèque | Leçons 8-9 | Conception à partir d'un cahier des charges (livres, auteurs, utilisateurs, emprunts, réservations, pénalités), requêtes avec CTE. |
| SQL-4 : emprunts fiables | Leçons 10-11 | Normalisation d'une table mal conçue, scénarios de transactions sur la bibliothèque. |
| SQL-5 : optimisation | Leçons 12-13 | Jeu de données volumineux, diagnostic avec `EXPLAIN ANALYZE`, index avant / après. |
| SQL-6 : exploitation | Leçons 14-15 | Vues, rôles et privilèges, sauvegarde et restauration. |
| Projet final : restaurant | Leçon 16 | Base complète (commandes, produits, catégories, employés, paiements, stocks), toutes les notions, connexion Python, documentation technique. Démarré en cours de route comme fil rouge. |

Chaque projet comprend : cahier des charges, modèle de données, scripts SQL, jeux de test, documentation. La documentation technique du projet final est rédigée **en anglais**.

### Projets transversaux mensuels (contribution SQL)

| Fin de mois | Échéance indicative | Contribution SQL |
|---|---|---|
| Mois 1 | vers le 27 décembre 2026 | Base étudiants (Projet SQL-1), versionnée dans Git |
| Mois 2 | vers le 27 janvier 2027 | Base bibliothèque (Projet SQL-3), avec requêtes et scripts reproductibles |
| Mois 3 | vers le 27 février 2027 | Base restaurant (projet final), connectée à Python |

La composition exacte de chaque projet transversal sera définie avec les autres disciplines (Python, Git, Linux, Docker).

## 6. Calendrier indicatif (lundi : cours, jeudi : pratique et évaluation)

| Semaine | Lundi | Jeudi |
|---|---|---|
| 7-13 déc | | Fin de la Leçon 3 et séance de consolidation Leçons 1-3 |
| 14-20 déc | Leçon 4 | Exercices et évaluation Leçon 4 |
| 21-27 déc | Leçon 5 | Exercices et évaluation Leçon 5 ; Projet SQL-1 ; fin du mois 1 |
| 28 déc-3 jan | Leçon 6 | Exercices et évaluation Leçon 6 |
| 4-10 jan | Leçon 7 | Exercices et évaluation Leçon 7 ; Projet SQL-2 |
| 11-17 jan | Leçon 8 | Exercices et évaluation Leçon 8 |
| 18-24 jan | Leçon 9 | Exercices et évaluation Leçon 9 ; Projet SQL-3 |
| 25-31 jan | Leçon 10 | Exercices et évaluation Leçon 10 ; fin du mois 2 |
| 1-7 fév | Leçon 11 | Exercices et évaluation Leçon 11 ; Projet SQL-4 |
| 8-14 fév | Leçon 12 | Leçon 13 ; Projet SQL-5 |
| 15-21 fév | Leçon 14 | Leçon 15 ; Projet SQL-6 |
| 22-27 fév | Leçon 16 | Projet final, évaluation finale, bilan ; fin de la Phase 1 |

Les séances du 24 et du 31 décembre peuvent être déplacées sans conséquence sur le programme.

**Ce calendrier est ambitieux** : 13 leçons nouvelles, 7 projets et 3 contributions transversales en 11 semaines. Les semaines des 8 au 21 février sont les plus chargées. Si une leçon ne se valide pas, ou si un projet demande plus de temps, la suite glisse. Le programme n'est pas raccourci : ce qui ne tient pas avant le 27 février est terminé après cette date, comme le prévoit EDEM-110.

## 7. Cohérence avec le reste de la Phase 1

| Discipline | Lien avec le SQL |
|---|---|
| Python | Leçon 16 : connexion à PostgreSQL ; les projets Python s'appuient sur le modèle de données |
| Git | Scripts SQL, documentation et projets versionnés dans le dépôt SQL |
| Linux | Sauvegarde et restauration (Leçon 15), scripts d'automatisation |
| Docker | PostgreSQL en conteneur pour rejouer les scripts des projets |
| Anglais | Messages d'erreur en anglais, documentation officielle lue en anglais, un court texte en anglais par leçon, documentation du projet final en anglais |

## 8. Hors Phase 1 (Phase 2)

- PL/SQL (Oracle) et PL/pgSQL avancé ;
- SQL pour le Data Engineering (pipelines, ETL, fenêtrage avancé) ;
- optimisation avancée, partitionnement ;
- approfondissement des notions signalées à la fin de chaque projet.
