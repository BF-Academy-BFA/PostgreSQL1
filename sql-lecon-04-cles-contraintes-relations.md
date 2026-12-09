# Leçon 4 : Clés primaires et étrangères, contraintes d'intégrité, relations

> Formation SQL et bases de données, Phase 1 (PostgreSQL), EDEM-110.
> Semaine 3, 1re partie. Cette leçon prépare le Projet SQL-1 (gestion des étudiants), qui sera réalisé après la Leçon 5.

## 0. Reprise rapide des notions fragiles (5 minutes)

Réponds sans documentation, en une ligne chacune, avant de lire la leçon :

1. Quelle différence entre `'Lomé'` et `"Lomé"` en PostgreSQL ?
2. Que renvoie `WHERE moyenne_generale = NULL` ? Quelle est la bonne forme ?
3. Dans quel ordre PostgreSQL exécute-t-il `FROM`, `WHERE`, `SELECT`, `ORDER BY`, `LIMIT` ?

## 1. Objectifs

À la fin de cette leçon, tu sais :

- expliquer à quoi servent une clé primaire et une clé étrangère, et la différence entre elles ;
- créer des tables reliées avec `PRIMARY KEY` et `REFERENCES` ;
- choisir le comportement `ON DELETE` / `ON UPDATE` adapté à une situation ;
- modéliser une relation 1-1, 1-N et N-N ;
- lire et expliquer un message d'erreur d'intégrité référentielle ;
- ajouter ou retirer une contrainte avec `ALTER TABLE`.

## 2. Concepts et définitions

- **Relation (entre tables)** : lien logique entre deux tables, matérialisé par une clé étrangère.
- **Clé primaire (PRIMARY KEY)** : colonne (ou groupe de colonnes) qui identifie **de façon unique** chaque ligne. Elle est automatiquement `NOT NULL` et `UNIQUE`. Une table n'a qu'**une seule** clé primaire.
- **Clé composite** : clé primaire formée de plusieurs colonnes ensemble.
- **Clé naturelle / clé de substitution (surrogate)** : une clé naturelle a un sens métier (un numéro de passeport). Une clé de substitution est un identifiant technique (`id` généré). On préfère souvent la seconde, car les données métier peuvent changer.
- **Clé étrangère (FOREIGN KEY)** : colonne d'une table dont les valeurs doivent exister dans la clé primaire (ou une colonne `UNIQUE`) d'une **autre** table. Elle n'est pas une clé primaire elle-même.
- **Table parent / table enfant** : la table référencée est le parent (`formation`), celle qui contient la clé étrangère est l'enfant (`etudiant`).
- **Intégrité référentielle** : garantie que toute valeur de clé étrangère pointe vers une ligne qui existe. PostgreSQL la fait respecter.
- **Table d'association (de jonction)** : table intermédiaire qui matérialise une relation N-N.
- **Contrainte** : règle imposée par le SGBD (`NOT NULL`, `UNIQUE`, `CHECK`, `PRIMARY KEY`, `FOREIGN KEY`).

### Les trois types de relations

| Relation | Exemple | Mise en oeuvre |
|---|---|---|
| **1-N** (un à plusieurs) | une formation a plusieurs étudiants | la clé étrangère est dans la table du côté « N » (`etudiant.formation_id`) |
| **N-N** (plusieurs à plusieurs) | un étudiant suit plusieurs cours, un cours a plusieurs étudiants | une table d'association avec deux clés étrangères |
| **1-1** (un à un) | un étudiant a une carte d'étudiant | clé étrangère qui est aussi `UNIQUE` (ou clé primaire de la table enfant) |

## 3. Syntaxe

### Clé primaire

```sql
-- Contrainte de colonne
id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY

-- Contrainte de table (nécessaire pour une clé composite)
PRIMARY KEY (colonne1, colonne2)
```

### Clé étrangère

```sql
-- Contrainte de colonne
formation_id INTEGER REFERENCES formation(id)

-- Contrainte de table, nommée
CONSTRAINT fk_etudiant_formation
    FOREIGN KEY (formation_id) REFERENCES formation(id)
    ON DELETE SET NULL
    ON UPDATE CASCADE
```

### Actions `ON DELETE` et `ON UPDATE`

| Action | Effet quand on supprime (ou modifie) la ligne parent |
|---|---|
| `NO ACTION` (défaut) | refus si des lignes enfant existent (vérifié en fin d'instruction) |
| `RESTRICT` | refus immédiat si des lignes enfant existent |
| `CASCADE` | les lignes enfant sont supprimées (ou mises à jour) avec le parent |
| `SET NULL` | la clé étrangère des lignes enfant devient `NULL` |
| `SET DEFAULT` | la clé étrangère des lignes enfant prend sa valeur `DEFAULT` |

### Modifier les contraintes

```sql
ALTER TABLE etudiant ADD CONSTRAINT nom_contrainte CHECK (...);
ALTER TABLE etudiant ADD CONSTRAINT nom_fk FOREIGN KEY (formation_id) REFERENCES formation(id);
ALTER TABLE etudiant DROP CONSTRAINT nom_contrainte;
ALTER TABLE etudiant ADD COLUMN formation_id INTEGER REFERENCES formation(id);
```

Dans `psql`, `\d table` affiche les contraintes de la table.

## 4. Explication

### Clé primaire

- Elle rend chaque ligne identifiable : on peut dire « modifie la ligne `id = 5` » sans ambiguïté, alors que `nom` n'est pas unique (deux « Amegah »).
- PostgreSQL crée automatiquement un **index** sur la clé primaire (nous y reviendrons en Leçon 13).

### Clé étrangère

- Elle empêche deux choses : insérer une ligne enfant qui pointe vers un parent inexistant, et supprimer un parent qui a encore des enfants (selon l'action choisie).
- La clé étrangère peut être `NULL` : cela signifie « pas de parent ». Pour rendre la relation obligatoire, ajoute `NOT NULL`.
- La colonne référencée doit être une clé primaire ou avoir une contrainte `UNIQUE`. Sinon, PostgreSQL refuse de créer la clé étrangère.
- **Spécificité PostgreSQL** : la clé étrangère **n'est pas indexée automatiquement** côté enfant. Sur de gros volumes, il faudra créer l'index soi-même (Leçon 13).

### Ordre des opérations

- **Création** : parent d'abord, enfant ensuite. Sinon la table référencée n'existe pas.
- **Insertion** : parent d'abord, enfant ensuite.
- **Suppression de table** : `DROP TABLE parent;` échoue tant qu'une table enfant le référence. `DROP TABLE parent CASCADE;` supprime la contrainte de l'enfant (pas ses lignes) : à utiliser avec prudence.

### Quelle action choisir ?

| Situation | Action sensée |
|---|---|
| Un cours ne doit pas pouvoir être supprimé si des étudiants sont inscrits | `RESTRICT` (ou `NO ACTION`) |
| Quand un étudiant est supprimé, ses inscriptions n'ont plus de sens | `CASCADE` |
| Quand une formation est supprimée, les étudiants restent mais sans formation | `SET NULL` |

`CASCADE` est puissant et dangereux : une suppression peut en entraîner beaucoup d'autres. Vérifie toujours avec `BEGIN` ... `ROLLBACK` avant de valider.

### Table d'association (N-N)

On ne peut pas représenter N-N dans une seule colonne. On crée une table `inscription` avec une clé étrangère vers chaque table. Sa clé primaire est le **couple** (`etudiant_id`, `cours_id`) : cela interdit qu'un même étudiant s'inscrive deux fois au même cours. Les colonnes propres à l'association (`note`, `date_inscription`) vivent dans cette table.

### Messages d'erreur à savoir lire

- `insert or update on table "etudiant" violates foreign key constraint ...` : tu as inséré une clé étrangère inexistante dans le parent.
- `update or delete on table "formation" violates foreign key constraint ... on table "etudiant"` : tu as voulu supprimer ou modifier un parent encore référencé.
- `duplicate key value violates unique constraint` : doublon sur une clé primaire ou une colonne `UNIQUE`.
- `cannot drop table ... because other objects depend on it` : suppression bloquée par une clé étrangère.

## 5. Exemples progressifs

```sql
-- 1. Table parent
CREATE TABLE formation (
    id   INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nom  TEXT NOT NULL UNIQUE
);

-- 2. Table enfant (relation 1-N)
CREATE TABLE etudiant_demo (
    id            INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nom           TEXT NOT NULL,
    formation_id  INTEGER REFERENCES formation(id) ON DELETE SET NULL
);

-- 3. Insertion : parent d'abord
INSERT INTO formation (nom) VALUES ('Informatique'), ('Gestion');
INSERT INTO etudiant_demo (nom, formation_id) VALUES ('Amegah', 1), ('Mensah', NULL);

-- 4. Table d'association (relation N-N)
CREATE TABLE cours_demo (
    id        INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    intitule  TEXT NOT NULL
);

CREATE TABLE inscription_demo (
    etudiant_id  INTEGER NOT NULL REFERENCES etudiant_demo(id) ON DELETE CASCADE,
    cours_id     INTEGER NOT NULL REFERENCES cours_demo(id)    ON DELETE RESTRICT,
    note         NUMERIC(4,2) CHECK (note BETWEEN 0 AND 20),
    PRIMARY KEY (etudiant_id, cours_id)
);

-- 5. Relation 1-1
CREATE TABLE carte_demo (
    etudiant_id  INTEGER PRIMARY KEY REFERENCES etudiant_demo(id),
    numero       TEXT NOT NULL UNIQUE
);

-- 6. Ajouter une contrainte nommée après coup
ALTER TABLE etudiant_demo
    ADD CONSTRAINT etudiant_demo_nom_non_vide CHECK (length(nom) > 0);
```

## 6. Cas pratique

C'est le début du Projet SQL-1 : la scolarité gère des **formations**, des **étudiants** (qui appartiennent à une formation), des **cours** (rattachés à une formation) et des **inscriptions** (un étudiant suit plusieurs cours, avec une note par cours). Le schéma que tu construis dans cette leçon sera réutilisé en Leçon 5 pour les jointures et dans le Projet SQL-1.

## 7. Exercices

Écris tout toi-même. Colle les requêtes **et** les sorties réelles de `psql`, y compris les messages d'erreur. Quand l'énoncé dit « prédis d'abord », écris ta prédiction **avant** d'exécuter. Ne demande pas la correction avant d'avoir répondu. Si tu bloques, demande un indice.

**Exercice 1 : table parent.** Dans la base `ecole_sql`, crée la table `formation` avec :

- `id` : entier généré automatiquement, clé primaire ;
- `nom` : texte obligatoire et unique ;
- `duree_mois` : entier obligatoire, strictement positif.

Insère trois formations : Informatique (36 mois), Gestion (24 mois), Droit (36 mois), en une seule instruction.

**Exercice 2 : relation 1-N.**

- a) Ajoute à `etudiant` une colonne `formation_id`, clé étrangère vers `formation(id)`, avec `ON DELETE SET NULL`.
- b) Rattache les six étudiants à une formation, avec des `UPDATE` ciblés (avec `WHERE` sur `id`, et le `SELECT` de contrôle avant chaque).
- c) **Prédis**, puis exécute : insère un étudiant avec `formation_id = 99`. Explique le message d'erreur.
- d) **Prédis**, puis exécute, dans un `BEGIN` ... `ROLLBACK` : supprime la formation « Droit », puis relis `etudiant`. Que devient `formation_id` des étudiants concernés ?

**Exercice 3 : relation 1-N obligatoire.** Crée la table `cours` :

- `id` : clé primaire générée ;
- `intitule` : texte obligatoire ;
- `credits` : entier compris entre 1 et 10 ;
- `formation_id` : obligatoire, clé étrangère vers `formation(id)` avec `ON DELETE RESTRICT`.

Insère au moins quatre cours répartis sur deux formations. Puis **prédis**, exécute et explique : tentative de suppression d'une formation qui a des cours.

**Exercice 4 : relation N-N.** Crée la table `inscription` :

- `etudiant_id` et `cours_id` : clés étrangères obligatoires (`ON DELETE CASCADE` pour l'étudiant, `ON DELETE RESTRICT` pour le cours) ;
- `date_inscription` : date, valeur par défaut = aujourd'hui ;
- `note` : numérique `(4,2)`, entre 0 et 20, facultative ;
- clé primaire composite sur `(etudiant_id, cours_id)`.

Insère au moins six inscriptions. Puis :

- a) **Prédis**, puis exécute : insère deux fois la même inscription. Quel message obtiens-tu ?
- b) **Prédis**, puis exécute dans un `BEGIN` ... `ROLLBACK` : supprime un étudiant qui a des inscriptions. Combien de lignes disparaissent de `inscription` ? Vérifie.

**Exercice 5 : relation 1-1.** Crée la table `carte_etudiant` : `etudiant_id` clé primaire et clé étrangère vers `etudiant(id)`, `numero` texte obligatoire et unique, `date_emission` par défaut aujourd'hui. Insère une carte pour deux étudiants. Que se passe-t-il si tu insères une deuxième carte pour le même étudiant ? Pourquoi ?

**Exercice 6 : `ALTER TABLE` et `NULL`.**

- a) Ajoute à `etudiant` une contrainte nommée `etudiant_email_format` : `CHECK (email LIKE '%@%')`. **Prédis** si l'ajout réussit, alors que l'email de Mensah est `NULL`. Explique avec la logique à trois valeurs.
- b) Affiche les contraintes de la table avec `\d etudiant`.
- c) Supprime la contrainte `etudiant_email_format`.

**Exercice 7 : chasse aux erreurs.** Pour chacune, dis ce qui se passe, explique le message d'erreur, puis réécris correctement :

```sql
-- a)
CREATE TABLE note_demo (
    id INTEGER PRIMARY KEY,
    etudiant_ville TEXT REFERENCES etudiant(ville)
);

-- b) (les tables parent n'existent pas encore)
CREATE TABLE enfant_demo (
    id INTEGER PRIMARY KEY,
    parent_id INTEGER REFERENCES parent_demo(id)
);
CREATE TABLE parent_demo (id INTEGER PRIMARY KEY);

-- c)
DROP TABLE formation;

-- d)
CREATE TABLE inscription_bis (
    etudiant_id INTEGER PRIMARY KEY,
    cours_id INTEGER PRIMARY KEY
);

-- e)
INSERT INTO inscription (etudiant_id, cours_id) VALUES (1, 1), (1, 1);
```

**Exercice 8 : documentation en anglais.** Dans la documentation officielle PostgreSQL, chapitre *Data Definition*, section *Constraints*, partie *Foreign Keys* :

- trouve la phrase qui distingue `RESTRICT` de `NO ACTION`, recopie-la ;
- reformule-la en **2 ou 3 phrases d'anglais**, avec tes mots.

**Exercice 9 : en anglais (3 à 5 phrases).**

> Explain the difference between `ON DELETE CASCADE` and `ON DELETE SET NULL`. Give one example from the school database.

Tu seras corrigé au format : *My sentence / Correction / Natural expression / Explanation / New vocabulary*.

## 8. Évaluation de compréhension

Réponds sans documentation :

1. Quelle est la différence entre une clé primaire et une clé étrangère ?
2. Peut-il y avoir plusieurs clés primaires dans une table ? Plusieurs colonnes dans une clé primaire ?
3. Pourquoi crée-t-on une table d'association pour une relation N-N ? Quelle est sa clé primaire ?
4. Dans quel ordre crée-t-on et insère-t-on les tables parent et enfant ? Pourquoi `DROP TABLE` du parent échoue-t-il ?
5. Que fait `ON DELETE CASCADE` ? Cite un cas où il est adapté et un cas où il est dangereux.
6. Une clé étrangère peut-elle être `NULL` ? Comment rendre la relation obligatoire ?
7. Pourquoi une clé étrangère n'est-elle pas indexée automatiquement en PostgreSQL, et pourquoi cela compte-t-il ?
8. *(Rappel Leçon 3)* Que renvoie `date - date` ? Et `timestamp - timestamp` ?

## 9. Glossaire anglais

| English | Définition | Français |
|---|---|---|
| primary key | a column that uniquely identifies each row | clé primaire |
| foreign key | a column that refers to the primary key of another table | clé étrangère |
| to reference | to point to a row in another table | référencer |
| referential integrity | the guarantee that every reference points to an existing row | intégrité référentielle |
| parent table / child table | the referenced table / the table holding the foreign key | table parent / enfant |
| junction table | a table that links two tables in a many-to-many relationship | table d'association |
| composite key | a key made of several columns | clé composite |
| to cascade | to apply an action automatically to related rows | propager en cascade |
| to violate a constraint | to break a rule enforced by the database | violer une contrainte |
| one-to-many | one row in a table matches several rows in another | un à plusieurs |
