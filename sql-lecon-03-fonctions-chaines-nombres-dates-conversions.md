# Leçon 3 : Fonctions (chaînes, nombres, dates) et conversions

> Formation SQL et bases de données, phase 1 (PostgreSQL).
> Semaine 2 : manipulation et filtrage des données (2e partie).

## 0. Mise en place (5 minutes)

**Messages d'erreur en anglais.** En entreprise, sur les forums et dans la documentation, tout est en anglais. Dans `psql`, essaie :

```sql
SET lc_messages = 'en_US.UTF-8';
```

Sous Windows, si cela échoue, essaie `SET lc_messages = 'English_United States.1252';`. Si les deux échouent, colle-moi l'erreur. Cette commande ne vaut que pour la session en cours.

**Remise à zéro de la table `etudiant`.** Elle a été modifiée par la Leçon 2. Remets-la dans son état initial : `TRUNCATE etudiant RESTART IDENTITY;`, puis le même `INSERT` unique des 6 lignes qu'à l'exercice 1 de la Leçon 2.

## 1. Objectifs

À la fin, tu sais :

- transformer du texte (casse, longueur, extraction, concaténation, nettoyage) ;
- faire des calculs et des arrondis sans te tromper de type ;
- manipuler des dates : âge, extraction, intervalles, formatage ;
- convertir un type en un autre (`CAST`, `::`, `TO_CHAR`, `TO_DATE`) ;
- gérer les `NULL` avec `COALESCE` et `NULLIF`.

## 2. Concepts et définitions

- **Fonction scalaire** : prend une valeur (ou plusieurs) pour **une ligne** et renvoie **une valeur** par ligne. Elle s'oppose aux fonctions d'agrégation (`COUNT`, `SUM`...) de la semaine 4, qui résument plusieurs lignes en une.
- **Expression** : combinaison de colonnes, de valeurs, d'opérateurs et de fonctions. On peut l'utiliser dans `SELECT`, `WHERE`, `ORDER BY`.
- **Conversion de type (cast)** : transformer une valeur d'un type à un autre.
- **Conversion implicite / explicite** : PostgreSQL convertit parfois tout seul (implicite). Quand il refuse ou que tu veux être sûr, tu convertis toi-même (explicite).
- **`interval`** : type PostgreSQL pour une durée (`'3 days'`, `'1 month'`).

## 3. Syntaxe

### 3.1 Chaînes de caractères

```sql
UPPER(txt)  LOWER(txt)  INITCAP(txt)        -- casse
LENGTH(txt)                                  -- nombre de caractères
TRIM(txt)   LTRIM(txt)  RTRIM(txt)           -- supprime les espaces autour
LEFT(txt, n)   RIGHT(txt, n)                 -- n premiers / derniers caractères
SUBSTRING(txt FROM debut FOR longueur)       -- standard SQL ; SUBSTRING(txt, debut, longueur) marche aussi
POSITION('sous' IN txt)                      -- position (0 si absent)
REPLACE(txt, 'ancien', 'nouveau')
SPLIT_PART(txt, 'separateur', n)             -- n-ième morceau (PostgreSQL)
LPAD(txt, longueur, 'x')                     -- complète à gauche
txt1 || txt2                                 -- concaténation (standard)
CONCAT(a, b, ...)                            -- concaténation, ignore les NULL
CONCAT_WS(sep, a, b, ...)                    -- avec séparateur, ignore les NULL
```

### 3.2 Nombres

```sql
ROUND(x)  ROUND(x, n)     -- arrondi à n décimales
CEIL(x)   FLOOR(x)        -- plafond / plancher
TRUNC(x)  TRUNC(x, n)     -- coupe sans arrondir
ABS(x)    MOD(a, b)       -- valeur absolue ; reste (aussi a % b)
POWER(a, b)  SQRT(x)
```

### 3.3 Dates et heures

```sql
CURRENT_DATE              -- date du jour (type date)
NOW()                     -- date et heure (timestamptz)
EXTRACT(YEAR FROM d)      -- YEAR, MONTH, DAY, DOW (jour de semaine)...
DATE_TRUNC('month', ts)   -- ramène au début du mois
AGE(d)                    -- intervalle entre d et aujourd'hui
d + 30                    -- date + nombre de jours = date
d1 - d2                   -- date - date = nombre de jours (entier)
d + INTERVAL '1 month'    -- date + interval = timestamp
```

### 3.4 Conversions et `NULL`

```sql
CAST(valeur AS type)      -- standard SQL
valeur::type              -- raccourci PostgreSQL (non standard)
TO_CHAR(valeur, 'format') -- date/nombre -> texte    ex. 'DD/MM/YYYY'
TO_DATE('texte', 'format')-- texte -> date
COALESCE(a, b, c)         -- premier argument non NULL
NULLIF(a, b)              -- NULL si a = b, sinon a
pg_typeof(expr)           -- (PostgreSQL) donne le type d'une expression
```

## 4. Explication

### Chaînes

- `LENGTH('Lomé')` vaut 4 : PostgreSQL compte des **caractères**, pas des octets (base en UTF-8).
- Les positions commencent à **1**, pas à 0.
- **`||` et `NULL`** : `'abc' || NULL` donne `NULL`. `CONCAT('abc', NULL)` donne `'abc'`. Ce n'est pas la même chose, et c'est une source classique de bugs.
- `SPLIT_PART('kossi@mail.com', '@', 2)` donne `'mail.com'`.

### Nombres et types

- Division entière : `7 / 2` vaut **3** (deux entiers donnent un entier). `7 / 2.0` vaut `3.5000...`. Si tu veux des décimales, un des deux opérandes doit être décimal.
- `ROUND(x, n)` avec `n` décimales fonctionne sur `numeric`. Sur un `float` (`double precision`), `ROUND(x, n)` **n'existe pas** : il faut convertir avec `::numeric`. Autre raison de privilégier `NUMERIC`.
- `ROUND` arrondit à l'unité la plus proche (2,5 devient 3), `TRUNC` coupe, `CEIL` va vers le haut, `FLOOR` vers le bas.

### Dates

- `date - date` donne un **entier** (jours). `timestamp - timestamp` donne un **`interval`**.
- `AGE(date_naissance)` donne un `interval` du type `24 years 8 mons 21 days`. Pour l'âge en années : `EXTRACT(YEAR FROM AGE(date_naissance))`.
- `date + INTERVAL '1 month'` renvoie un **timestamp**, pas une date. Pour revenir à une date : `(...)::date`.
- Les formats de `TO_CHAR` : `YYYY` année, `MM` mois, `DD` jour, `HH24` heure sur 24 h, `MI` minutes. Liste complète dans la documentation (« Data Type Formatting Functions »).

### Conversions

- `CAST('abc' AS INTEGER)` produit une **erreur** : la conversion est refusée, PostgreSQL ne devine pas.
- `CAST(14.5 AS INTEGER)` **arrondit** (15), il ne coupe pas. Pour couper, utilise `TRUNC`.
- Une fonction comme `COALESCE` exige des types **compatibles** : `COALESCE(moyenne_generale, 'N/A')` échoue, car on mélange nombre et texte. Il faut convertir : `COALESCE(moyenne_generale::text, 'N/A')`.

### `COALESCE` et `NULLIF`

- `COALESCE(a, b)` : « a, sinon b ». Pratique pour remplacer un `NULL` par une valeur d'affichage ou par 0 dans un calcul.
- `NULLIF(a, b)` : renvoie `NULL` si `a = b`. Usage typique : `x / NULLIF(y, 0)` évite une division par zéro (l'erreur devient `NULL`).

## 5. Exemples progressifs

Table `etudiant (id, nom, prenom, email, ville, date_naissance, moyenne_generale)` :

```sql
-- 1. Casse et concaténation
SELECT UPPER(nom) || ' ' || INITCAP(prenom) AS nom_complet FROM etudiant;

-- 2. Le NULL dans la concaténation
SELECT prenom || ' ' || email AS a,
       CONCAT_WS(' ', prenom, email) AS b
FROM etudiant;

-- 3. Domaine de l'email
SELECT email, SPLIT_PART(email, '@', 2) AS domaine FROM etudiant;

-- 4. Arrondi et type
SELECT moyenne_generale, ROUND(moyenne_generale, 1) AS arrondie,
       pg_typeof(moyenne_generale) AS type
FROM etudiant;

-- 5. Âge en années
SELECT nom, EXTRACT(YEAR FROM AGE(date_naissance)) AS age FROM etudiant;

-- 6. Format français et date + 30 jours
SELECT TO_CHAR(date_naissance, 'DD/MM/YYYY') AS naissance_fr,
       date_naissance + 30 AS plus_trente_jours
FROM etudiant;

-- 7. Valeur de remplacement
SELECT nom, COALESCE(moyenne_generale::text, 'Non noté') AS moyenne
FROM etudiant;
```

## 6. Cas pratique

La scolarité veut une fiche d'impression : nom complet normalisé, adresse email nettoyée (minuscules), âge, date de naissance au format `JJ/MM/AAAA`, et moyenne arrondie (ou « Non noté »). Elle veut aussi le domaine email pour repérer les comptes non institutionnels. Toutes les fonctions de cette leçon y servent.

## 7. Exercices

Écris tout toi-même. Colle les requêtes **et** les sorties réelles (y compris les messages d'erreur). Quand l'énoncé dit « prédis d'abord », écris ta prédiction **avant** d'exécuter. Ne demande pas la correction avant d'avoir répondu. Si tu bloques, demande un indice.

**Exercice 1 : remise à zéro.** Fais la mise en place (section 0) et colle `SELECT * FROM etudiant ORDER BY id;`.

**Exercice 2 : chaînes.**

- a) Affiche une colonne `nom_complet` du type `AMEGAH Kossi` (nom en majuscules, prénom avec initiale majuscule).
- b) Affiche chaque nom et sa longueur, du plus long au plus court.
- c) Affiche les 3 premières lettres du nom, en minuscules.
- d) Affiche le domaine de chaque email.
- e) **Prédis**, puis exécute : `SELECT prenom || ' ' || email FROM etudiant;`. Quelle ligne donne `NULL` ? Écris la version avec `CONCAT_WS` et compare.
- f) Affiche les étudiants dont la ville est `'lomé'` (minuscules) avec `=`. Combien de lignes ? Pourquoi ? Écris deux versions qui fonctionnent.

**Exercice 3 : nombres.**

- a) Affiche la moyenne arrondie à 1 décimale.
- b) Affiche la moyenne ramenée sur 100 (une moyenne de 14,5/20 vaut 72,5/100).
- c) **Prédis**, puis exécute : `SELECT 7/2, 7/2.0, MOD(7,2), ROUND(2.5), CEIL(2.1), FLOOR(2.9), TRUNC(2.99);`. Ajoute `pg_typeof(7/2), pg_typeof(7/2.0)` et explique les résultats.
- d) Affiche la moyenne ou `'Non noté'` pour les absents, avec `COALESCE`. Tente d'abord sans conversion : que se passe-t-il ? Explique le message, puis corrige.
- e) **Prédis**, puis exécute : `SELECT 10 / NULLIF(0, 0);` et `SELECT 10 / 0;`.

**Exercice 4 : dates.**

- a) Affiche nom et âge en années de chaque étudiant.
- b) Affiche les étudiants nés en 2002.
- c) Affiche la date de naissance au format `DD/MM/YYYY`.
- d) Affiche le nombre de jours depuis la naissance de chacun.
- e) Affiche les étudiants nés au mois de décembre.
- f) **Prédis**, puis exécute : `SELECT pg_typeof(CURRENT_DATE - DATE '2002-03-14'), pg_typeof(AGE(DATE '2002-03-14')), pg_typeof(DATE '2002-03-14' + INTERVAL '1 month');`.

**Exercice 5 : conversions.**

- a) **Prédis**, puis exécute : `SELECT CAST('abc' AS INTEGER);`. Lis attentivement le message.
- b) **Prédis**, puis exécute : `SELECT CAST(14.5 AS INTEGER), TRUNC(14.5);`.
- c) **Prédis**, puis exécute : `SELECT '2026-12-05'::DATE + 30;`.
- d) Convertis `'05/12/2026'` (texte) en date, avec `TO_DATE`, puis réaffiche-la au format `YYYY-MM-DD` avec `TO_CHAR`.

**Exercice 6 : chasse aux erreurs.** Pour chacune, dis ce qui se passe ou ce qui ne va pas, et réécris correctement :

```sql
-- a)
SELECT UPPER(nom prenom) FROM etudiant;

-- b)
SELECT nom FROM etudiant WHERE EXTRACT(YEAR date_naissance) = 2002;

-- c) Que devient la ligne de Tchalla ?
SELECT nom, moyenne_generale || ' / 20' AS note FROM etudiant;

-- d)
SELECT ROUND(moyenne_generale::float8, 1) FROM etudiant;

-- e)
SELECT SUBSTRING(email FROM 0 FOR 3) FROM etudiant;
```

**Exercice 7 : documentation, en anglais.** Dans la documentation officielle PostgreSQL, chapitre *Functions and Operators* :

- section *String Functions and Operators* : trouve la description de `split_part` et recopie-la ;
- section *Date/Time Functions and Operators* : trouve ce que fait `date_trunc` et recopie la phrase de description ;
- pour chacune, **reformule en 2 ou 3 phrases d'anglais**, avec tes mots.

**Exercice 8 : en anglais (3 à 5 phrases).** Écris en anglais, même simple :

> Explain what `COALESCE` does, and why `COALESCE(moyenne_generale, 'N/A')` fails. Give one example from the `etudiant` table.

Je te corrigerai au format : *My sentence / Correction / Natural expression / Explanation / New vocabulary*.

## 8. Évaluation de compréhension

Réponds sans documentation :

1. Quelle différence entre `a || NULL` et `CONCAT(a, NULL)` ?
2. Que valent `7/2` et `7/2.0` ? Pourquoi ?
3. Que renvoie `date - date` ? Et `timestamp - timestamp` ?
4. Pourquoi `ROUND(x::float8, 1)` échoue-t-il ? Quelle est la solution ?
5. À quoi sert `NULLIF(y, 0)` dans `x / NULLIF(y, 0)` ?
6. *(Rappel Leçon 2)* Que fait `UPDATE etudiant SET ville = 'Lomé';` sans `WHERE`, et quelles sont les 3 étapes de sécurité avant un `UPDATE` ?
7. *(Rappel Leçon 2)* `NUMERIC(5,2)` : que signifie chaque nombre, et quelle est la valeur maximale acceptée ?

## 9. Glossaire anglais

| English | Définition | Français |
|---|---|---|
| string | a sequence of characters | chaîne de caractères |
| to concatenate | to join strings end to end | concaténer |
| to trim | to remove spaces at the start and end | supprimer les espaces autour |
| substring | a part of a string | sous-chaîne |
| to round | to approximate a number to a given number of digits | arrondir |
| to cast | to convert a value from one type to another | convertir (typer) |
| timestamp | a date together with a time | horodatage |
| interval | a duration of time | intervalle, durée |
| to extract | to take out one part, for instance the year of a date | extraire |
| fallback value | a value used when another one is missing | valeur de repli |
| to truncate | to cut off without rounding | tronquer |
| precision / scale | total digits / digits after the decimal point | précision / échelle |
