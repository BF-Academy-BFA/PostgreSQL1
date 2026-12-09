# Leçon 2 : Modifier, supprimer, filtrer, `NULL`, `CASE`

> Formation SQL et bases de données, phase 1 (PostgreSQL).
> Semaine 2 : manipulation et filtrage des données (1re partie).
> Les fonctions (chaînes, nombres, dates, conversions) sont reportées à la Leçon 3.

## 1. Objectifs

À la fin, tu sais :

- modifier (`UPDATE`) et supprimer (`DELETE`) des lignes sans toucher les autres ;
- combiner des conditions (`AND`, `OR`, `NOT`) en maîtrisant la priorité ;
- utiliser `BETWEEN`, `IN`, `LIKE`, `ILIKE`, `IS NULL` ;
- expliquer pourquoi `NULL` fausse certaines comparaisons ;
- créer des catégories avec `CASE WHEN`.

## 2. Concepts et définitions

- **Prédicat** : condition qui vaut vrai, faux ou inconnu.
- **Logique à trois valeurs** : en SQL, une comparaison avec `NULL` n'est ni vraie ni fausse, elle est **inconnue**. `WHERE` ne garde que les lignes où la condition est **vraie**.
- **`RETURNING`** : clause PostgreSQL (hors standard SQL) qui renvoie les lignes touchées par `INSERT`, `UPDATE` ou `DELETE`.
- **Filet de sécurité** : `BEGIN;` ouvre une transaction et `ROLLBACK;` annule tout. Nous le verrons en détail en semaine 6, mais il sert dès maintenant.

## 3. Syntaxe

```sql
UPDATE table
SET col1 = valeur1, col2 = valeur2
WHERE condition
RETURNING *;

DELETE FROM table
WHERE condition
RETURNING *;

-- Opérateurs
=  <>  <  >  <=  >=            -- <> est "différent" (!= existe aussi)
col BETWEEN a AND b            -- équivaut à col >= a AND col <= b
col IN ('x', 'y')              -- équivaut à col = 'x' OR col = 'y'
col LIKE 'A%'                  -- % = n'importe quoi, _ = un caractère
col ILIKE 'a%'                 -- LIKE insensible à la casse (PostgreSQL seulement)
col IS NULL / IS NOT NULL
col IS DISTINCT FROM valeur    -- comparaison qui traite NULL comme une valeur

CASE
    WHEN condition1 THEN resultat1
    WHEN condition2 THEN resultat2
    ELSE resultat_defaut
END AS alias
```

## 4. Explication

### `UPDATE` et `DELETE`

Sans `WHERE`, ils touchent **toutes les lignes**, et PostgreSQL ne demande aucune confirmation. Réflexe : écris d'abord un `SELECT` avec la même condition `WHERE`, vérifie les lignes, puis transforme-le en `UPDATE` ou `DELETE`. `RETURNING` montre ensuite ce qui a vraiment changé.

Test sans risque :

```sql
BEGIN;
DELETE FROM etudiant WHERE id = 3 RETURNING *;
ROLLBACK;     -- annule : la ligne est toujours là
```

### Priorité des opérateurs logiques

`NOT` passe avant `AND`, qui passe avant `OR`. Donc :

```sql
WHERE a OR b AND c      -- se lit : a OR (b AND c)
WHERE (a OR b) AND c    -- tout autre sens exige des parenthèses
```

En cas de doute, mets des parenthèses.

### `BETWEEN` et `IN`

- `BETWEEN` **inclut les deux bornes**. La borne basse vient en premier : `BETWEEN 16 AND 12` ne renvoie rien.
- `IN` est un `OR` condensé. `NOT IN` devient dangereux dès que la liste ou la colonne contient `NULL` : le résultat est inconnu et la ligne disparaît.

### `LIKE` / `ILIKE`

`LIKE` distingue majuscules et minuscules, `ILIKE` non. `ILIKE` est propre à PostgreSQL : MySQL et Oracle n'ont pas cet opérateur.

### `NULL`, le piège central

- `NULL = NULL` donne `NULL`, pas vrai.
- `email <> 'x'` **ignore** les lignes où `email` est `NULL`, car la comparaison est inconnue. Pour les inclure : `email IS DISTINCT FROM 'x'` ou `email <> 'x' OR email IS NULL`.

### `CASE`

- Les `WHEN` sont testés **dans l'ordre** et le **premier vrai** gagne. L'ordre des conditions compte donc.
- Sans `ELSE`, la valeur par défaut est `NULL`.
- Un `CASE` peut apparaître dans le `SELECT`, mais aussi dans un `ORDER BY`.

## 5. Exemples progressifs

```sql
-- 1. Corriger une valeur
UPDATE produits SET prix = 1200 WHERE id = 5 RETURNING *;

-- 2. Augmenter plusieurs lignes par un calcul
UPDATE produits SET prix = prix * 1.10 WHERE en_stock = TRUE;

-- 3. Condition combinée avec parenthèses
SELECT nom FROM produits
WHERE (prix < 500 OR en_stock = FALSE) AND nom ILIKE 'c%';

-- 4. Intervalle
SELECT nom FROM produits WHERE prix BETWEEN 100 AND 500;

-- 5. Catégoriser
SELECT nom, prix,
       CASE
           WHEN prix >= 1000 THEN 'Cher'
           WHEN prix >= 100  THEN 'Moyen'
           ELSE 'Abordable'
       END AS gamme
FROM produits;
```

## 6. Cas pratique

Fin de semestre : la scolarité doit corriger des fautes de saisie, classer les étudiants par mention et supprimer des doublons. Chaque opération est une application directe de cette leçon, avec le risque d'un `UPDATE` ou `DELETE` mal ciblé.

## 7. Exercices

Écris tout toi-même. Colle les requêtes **et** les sorties (y compris les erreurs). Ne demande pas la correction avant d'avoir répondu. Si tu bloques, demande un indice.

**Exercice 1 : remise à zéro (échauffement).** Vide la table avec `TRUNCATE etudiant RESTART IDENTITY;` (supprime toutes les lignes et remet le compteur d'`id` à 1 : à réserver à cette base d'entraînement). Puis réinsère les 6 lignes de la Leçon 1 en **une seule** instruction `INSERT`, avec les données **exactes** de l'énoncé, y compris les valeurs manquantes (Mensah sans email, Tchalla sans moyenne). Colle le `SELECT * FROM etudiant;` final.

**Exercice 2 : filtres.** Écris :

- a) les étudiants dont la moyenne est entre 12 et 16 **inclus**, avec `BETWEEN` ;
- b) les étudiants de Kara ou de Sokodé, avec `IN` ;
- c) les noms commençant par « a », quelle que soit la casse. Tente d'abord avec `LIKE 'a%'`, constate le résultat, puis corrige ;
- d) les étudiants sans email ;
- e) **prédis d'abord, puis exécute** : `SELECT nom, ville, moyenne_generale FROM etudiant WHERE ville = 'Lomé' OR ville = 'Kara' AND moyenne_generale > 15;`. Quelles lignes attends-tu, et lesquelles obtiens-tu ? Réécris la requête pour signifier « (Lomé ou Kara) **et** moyenne > 15 » ;
- f) **prédis d'abord, puis exécute** : les étudiants dont l'email est différent de `'yao.dossou@mail.com'`. Mensah apparaît-il ? Pourquoi ? Écris la version qui l'inclut.

**Exercice 3 : `CASE`.** Affiche nom, prénom, moyenne et une colonne `mention` :

- ≥ 16 : « Très bien » ;
- ≥ 14 : « Bien » ;
- ≥ 12 : « Assez bien » ;
- ≥ 10 : « Passable » ;
- < 10 : « Insuffisant » ;
- pas de moyenne : « Non noté ».

Vérifie que Tchalla est bien « Non noté ». Si ce n'est pas le cas, explique pourquoi avant de corriger.

**Exercice 4 : `UPDATE`.**

- a) Donne la moyenne 11.50 à Tchalla. Utilise `RETURNING`.
- b) Ajoute 3 points aux étudiants de Lomé. Que se passe-t-il ? Explique le message d'erreur, puis fais passer la mise à jour **pour ceux qui peuvent la recevoir**, sans toucher les autres.
- c) Avant d'exécuter, écris le `SELECT` qui montre les lignes que ton `UPDATE` va modifier.

**Exercice 5 : `DELETE` sécurisé.** Enveloppe tout dans `BEGIN; ... ROLLBACK;`. Supprime les étudiants dont la moyenne est inférieure à 10, avec `RETURNING`. Combien de lignes sont supprimées ? Vérifie après `ROLLBACK` que la table est intacte.

**Exercice 6 : chasse aux erreurs.** Pour chacune, dis ce qui ne va pas (ou ce qui se passe) et réécris correctement :

```sql
-- a)
UPDATE etudiant SET ville = 'Lomé';

-- b)
DELETE * FROM etudiant WHERE id = 3;

-- c)
SELECT * FROM etudiant WHERE moyenne_generale BETWEEN 16 AND 12;

-- d)
UPDATE etudiant SET moyenne_generale = 25 WHERE id = 2;
```

**Exercice 7 : documentation.** Rattrapage de la Leçon 1 et nouveauté :

- la clause `ORDER BY` de la page `SELECT` : que dit-elle sur `NULLS FIRST` / `NULLS LAST` (ordre par défaut) ?
- la section « Arbitrary Precision Numbers » : explique `NUMERIC(4,2)` avec tes mots ;
- la page `UPDATE` : à quoi sert `RETURNING` ? Cite une phrase de la documentation que tu as trouvée utile.

## 8. Évaluation de compréhension

Réponds sans documentation :

1. Que se passe-t-il avec un `UPDATE` sans `WHERE` ? Comment te protéger ?
2. Dans `WHERE a OR b AND c`, quelle partie est évaluée en premier ?
3. `BETWEEN 5 AND 10` inclut-il 5 et 10 ? Que renvoie `BETWEEN 10 AND 5` ?
4. Quelle différence entre `LIKE` et `ILIKE` ? Lequel est standard SQL ?
5. Pourquoi `WHERE email <> 'x'` ignore-t-il les lignes où `email` est `NULL` ?
6. Dans un `CASE`, que se passe-t-il quand aucun `WHEN` n'est vrai et qu'il n'y a pas de `ELSE` ? Pourquoi l'ordre des `WHEN` compte-t-il ?
