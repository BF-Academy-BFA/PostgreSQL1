# Leçon 1 : Bases de données, PostgreSQL, DDL, SELECT

> Formation SQL et bases de données, phase 1 (PostgreSQL).
> Semaine 1 : introduction aux bases de données et à SQL.

## 1. Objectifs

À la fin de cette leçon, tu dois savoir :

- créer une base et une table PostgreSQL avec les bons types et contraintes ;
- insérer des données ;
- interroger une table avec `SELECT`, `WHERE`, `DISTINCT`, `ORDER BY`, `LIMIT`, `OFFSET` ;
- modifier ou supprimer une table avec `ALTER` et `DROP` ;
- prédire l'ordre dans lequel PostgreSQL exécute une requête.

## 2. Concepts et définitions

- **SGBD** : logiciel qui stocke les données, les protège et répond aux requêtes (ici PostgreSQL).
- **Base relationnelle** : données organisées en **tables** reliées par des clés.
- **Table** : une **ligne** (enregistrement) par entité, une **colonne** (attribut) par propriété, avec un type fixe.
- **Schéma** : structure de la base (tables, colonnes, types, contraintes). Les **données** sont le contenu.
- **DDL** (Data Definition Language) : `CREATE`, `ALTER`, `DROP`. Définit la structure.
- **DML** (Data Manipulation Language) : `INSERT`, `SELECT`, `UPDATE`, `DELETE`. Manipule les données.
- **Contrainte** : règle imposée par le SGBD. Il refuse toute donnée qui la viole.

### Types courants en PostgreSQL

| Besoin | Type | Remarque |
|---|---|---|
| Entier | `INTEGER`, `BIGINT` | `BIGINT` pour de grands volumes |
| Texte | `TEXT`, `VARCHAR(n)` | en PostgreSQL, `TEXT` est parfaitement courant |
| Argent, notes | `NUMERIC(p,s)` | exact. Jamais `FLOAT` pour de l'argent |
| Booléen | `BOOLEAN` | `TRUE` / `FALSE` |
| Date | `DATE` | `'2002-03-14'` |
| Date + heure | `TIMESTAMP`, `TIMESTAMPTZ` | `TIMESTAMPTZ` conserve le fuseau |

### Règles PostgreSQL à retenir

- Texte et dates : **guillemets simples** `'Lomé'`. Les guillemets doubles servent aux identifiants (noms de tables ou de colonnes).
- Un identifiant non entouré de guillemets est converti en minuscules. Utilise `snake_case` sans guillemets.
- Compteur automatique : `GENERATED ALWAYS AS IDENTITY` (standard SQL). `AUTO_INCREMENT` n'existe pas en PostgreSQL.
- `LIMIT` / `OFFSET` est la syntaxe PostgreSQL. Le standard SQL est `FETCH FIRST n ROWS ONLY`.

## 3. Syntaxe

### Dans `psql` (commandes avec `\`, sans point-virgule)

```text
\l          liste les bases
\c ma_base  se connecter à une base
\dt         liste les tables
\d table    décrit une table
\q          quitter
```

### DDL

```sql
CREATE DATABASE nom_base;

CREATE TABLE nom_table (
    colonne  type  [contraintes],
    ...
);

ALTER TABLE nom_table ADD COLUMN colonne type;
ALTER TABLE nom_table DROP COLUMN colonne;
ALTER TABLE nom_table RENAME COLUMN ancien TO nouveau;

DROP TABLE nom_table;
```

### Contraintes utilisables dès maintenant

```sql
id      INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
nom     TEXT NOT NULL,                    -- valeur obligatoire
email   TEXT UNIQUE,                      -- pas de doublon (NULL autorisé)
statut  TEXT DEFAULT 'actif',             -- valeur si non fournie
note    NUMERIC(4,2) CHECK (note BETWEEN 0 AND 20)  -- parenthèses obligatoires
```

### DML

```sql
INSERT INTO nom_table (col1, col2) VALUES ('a', 1), ('b', 2);

SELECT [DISTINCT] col1, col2
FROM nom_table
WHERE condition
ORDER BY col1 [ASC|DESC] [NULLS FIRST|NULLS LAST]
LIMIT n OFFSET m;
```

## 4. Explication

**`CREATE TABLE`** : chaque ligne entre parenthèses suit le schéma « nom, type, contraintes », séparée par des virgules. Pas de virgule après la dernière colonne.

**`INSERT INTO ... VALUES`** : toujours **nommer les colonnes**. Le nombre de valeurs doit correspondre au nombre de colonnes nommées. Une colonne omise prend sa valeur `DEFAULT`, sinon `NULL`, et si elle est `NOT NULL` l'insertion échoue.

**`SELECT`** :

- `DISTINCT` supprime les lignes en double sur **l'ensemble** des colonnes listées.
- `ORDER BY` trie. `ASC` est le défaut, et on peut trier sur plusieurs colonnes.
- `LIMIT n` garde `n` lignes. `OFFSET m` en saute `m` d'abord.

### L'ordre d'exécution logique

Tu écris la requête dans un ordre, mais PostgreSQL l'évalue dans un autre :

```text
1. FROM         -> quelle table ?
2. WHERE        -> quelles lignes gardées ?
3. SELECT       -> quelles colonnes calculées ?
4. DISTINCT     -> suppression des doublons
5. ORDER BY     -> tri
6. LIMIT/OFFSET -> découpe
```

Conséquences :

- `LIMIT` vient **après** le tri. Tu l'écris donc en dernier.
- `WHERE` s'exécute avant `SELECT`, donc il ne voit pas les alias définis dans le `SELECT`.
- `LIMIT` sans `ORDER BY` donne des lignes dans un ordre **non garanti**.

### Deux pièges à connaître dès maintenant

- **`NULL`** : `colonne = NULL` ne renvoie jamais de ligne, car la comparaison donne `NULL`, pas vrai. On écrit `colonne IS NULL`.
- **Tri et `NULL`** : en PostgreSQL, avec `ORDER BY ... DESC`, les `NULL` apparaissent **en premier** par défaut. `NULLS LAST` permet de changer cela.

## 5. Exemples progressifs

Table `produits (id, nom, prix, en_stock)` :

```sql
-- 1. Tout lire
SELECT * FROM produits;

-- 2. Colonnes précises
SELECT nom, prix FROM produits;

-- 3. Filtrer
SELECT nom FROM produits WHERE prix > 1000 AND en_stock = TRUE;

-- 4. Trier puis limiter
SELECT nom, prix FROM produits ORDER BY prix DESC LIMIT 3;

-- 5. Pagination : lignes 11 à 20
SELECT nom FROM produits ORDER BY id LIMIT 10 OFFSET 10;

-- 6. Valeurs distinctes
SELECT DISTINCT en_stock FROM produits;
```

## 6. Cas pratique

Pour le projet « Gestion des étudiants », la première table est `etudiants`. Une secrétaire veut :

- la liste des étudiants d'une ville, triée par nom ;
- les villes représentées ;
- les meilleures moyennes de la promotion ;
- une liste paginée pour l'écran.

## 7. Exercices

Écris tout toi-même, dans `psql`. Ne demande pas la correction avant d'avoir répondu. Si tu bloques, demande un indice.

**Exercice 1 : base.** Crée une base `ecole_sql` et connecte-toi dessus avec `psql`. Écris les deux instructions.

**Exercice 2 : table.** Crée `etudiants` avec :

- `id` : entier généré automatiquement, clé primaire ;
- `nom`, `prenom` : texte obligatoire ;
- `email` : texte, unique, facultatif ;
- `ville` : texte ;
- `date_naissance` : date ;
- `moyenne` : numérique à 2 décimales (4 chiffres au total), entre 0 et 20 inclus.

**Exercice 3 : données.** Insère ces 6 lignes en **une seule** instruction `INSERT` :

| nom | prenom | email | ville | date_naissance | moyenne |
|---|---|---|---|---|---|
| Amegah | Kossi | kossi.amegah@mail.com | Lomé | 2002-03-14 | 14.50 |
| Mensah | Akouvi | *(aucun)* | Kara | 2001-11-02 | 16.00 |
| Dossou | Yao | yao.dossou@mail.com | Lomé | 2003-07-21 | 9.75 |
| Agbo | Afi | afi.agbo@mail.com | Sokodé | 2002-01-30 | 12.25 |
| Tchalla | Komi | komi.tchalla@mail.com | Kara | 2000-09-09 | *(aucune)* |
| Amegah | Selom | selom.amegah@mail.com | Lomé | 2002-12-05 | 17.50 |

**Exercice 4 : requêtes.** Écris les requêtes pour :

- a) nom et prénom des étudiants de Lomé, triés par nom puis par prénom ;
- b) la liste des villes, sans doublon ;
- c) les 3 meilleures moyennes avec le nom de l'étudiant. Regarde le résultat avec attention avant de valider ;
- d) les étudiants nés à partir du 1er janvier 2002 **et** ayant une moyenne d'au moins 12 ;
- e) 2 étudiants à partir du 3e, dans l'ordre des `id`.

**Exercice 5 : structure.** Avec `ALTER TABLE` :

- ajoute une colonne `telephone` de type texte ;
- renomme `moyenne` en `moyenne_generale` ;
- supprime la colonne `telephone`.

**Exercice 6 : chasse aux erreurs.** Dis ce qui ne va pas dans chacune et pourquoi. Réécris-les correctement :

```sql
-- a)
SELECT nom FROM etudiants WHERE ville = "Lomé" LIMIT 2 ORDER BY nom;

-- b)
CREATE TABLE cours (
    id INT PRIMARY KEY AUTO_INCREMENT,
    titre VARCHAR(100),
    credits INT CHECK credits > 0
);

-- c)
INSERT INTO etudiants (nom, prenom) VALUES ('Kpogo');

-- d) Que renvoie cette requête ? Pourquoi ne répond-elle pas à l'exercice 4b ?
SELECT DISTINCT ville, nom FROM etudiants;
```

**Exercice 7 : documentation.** Dans la documentation officielle de PostgreSQL :

- la page de la commande `SELECT` (section *SQL Commands*) : que dit-elle sur `NULLS FIRST` / `NULLS LAST` ?
- la page du type `NUMERIC` (section *Data Types → Numeric Types*) : explique `NUMERIC(4,2)` avec tes mots.

## 8. Évaluation de compréhension

Réponds sans documentation :

1. Donne l'ordre d'exécution logique de `FROM`, `WHERE`, `SELECT`, `ORDER BY`, `LIMIT`.
2. Quelle est la différence entre `'Lomé'` et `"Lomé"` en PostgreSQL ?
3. Pourquoi `NUMERIC` plutôt que `FLOAT` pour une note ou un prix ?
4. Que renvoie `SELECT * FROM etudiants WHERE moyenne = NULL;` ? Pourquoi ?
5. Pourquoi un `LIMIT` sans `ORDER BY` est-il peu fiable ?
6. Quelles commandes `psql` listent les tables et décrivent une table ?
