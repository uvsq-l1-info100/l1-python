#  TD 6 : Les séquences: listes, chaînes de caractères, ensembles

## 1. Revoir les notions vues en cours

1. Créer une fonction qui prend en entrée une liste et qui renvoie une nouvelle liste, correspondant à la liste inversée. Seules les opérations sur les *tranches* de liste sont admises.

2.  Écrire un programme qui demande à l'utilisateur de donner un entier $m$ et qui affiche la table de multiplication de $m$ en une seule commande en utilisant les instructions range() et list().

3.  En utilisant les tests d'appartenance vu en cours, écrire un programme qui prend en entrée une liste et qui renvoie une nouvelle liste contenant les mêmes éléments, mais sans doublons.

4. Compléter la fonction `compter_negatives()` qui prend en argument une liste des nombres et renvoie le nombre d'entrées négatives.

```python
def compter_negatives(nombres) :
    """Renvoie le nombre d'éléments < 0 de la liste passée en paramètre. """

    # Utiliser une boucle
    pass

compter_negatives([3, -1, 1.5, 5, -6.3, -7.9, 2])

```

5.  Pour cet exercice vous devez utiliser les tranches. Les boucles ne sont pas autorisées. Étant donnée une chaîne de caractères entrée au clavier :

    -Sur la première ligne, afficher le troisième caractère de cette chaîne.

    -Sur la seconde ligne, afficher du deuxième jusqu’au dernier caractère de cette chaîne.

    -Sur la troisième ligne, afficher la chaîne à l’envers, tous les deux caractères, en commençant par le dernier.

    -Sur la quatrième, afficher tous les caractères sauf les deux derniers de la chaîne.


6. Étant donnée une chaîne de caractères entrée au clavier, retirer tous ses caractères dont les indices sont divisibles par 3.

7. Étant donnée une série d’entiers (séparés par des espaces) entrée au clavier, compter combien de nombres différents elle contient et afficher ce comptage. Ce problème peut être résolu en une seule ligne.


## 2. Les algorithmes, c'est cool! 

1. Avec le chargé de TD, écrire l'algorithme qui prend en entrée deux chaînes de caractères et qui renvoie une liste contenant les mots communs de ces deux chaînes. Compléter ensuite la fonction suivante qui implémente cet algorithme. 


```python
def motsCommuns(mot1, mot2) :
    """ Fonction qui prend en entrée deux chaînes de caractères et renvoie une liste contenant
        les mots communs de ces deux chaînes."""

    # Compléter

listeMotsCommuns = motsCommuns("Python est un langage de programmation sympa", "Programmer en Python est facile")
print("Les mots communs sont :", listeMotsCommuns)
```

2. (Sur machine) Étant donnés deux entiers entrés au clavier - le nombre de lignes *m* et de colonnes *n* d’une liste 2D *m×n* - suivis de deux entiers non négatifs *i* et *j* plus petits que *n*, échanger les colonnes *i* et *j* de la liste 2D et afficher le résultat.


3.  Étant donné un entier *n* entré au clavier, créer et afficher une liste 2D de taille n×n suivant les règles ci-dessous :

    -Sur l’anti-diagonale, mettre la valeur 1.

    -Sur les diagonales au dessus mettre la valeur 0.

    -Sur les diagonales en dessous mettre la valeur 2.

   Dans un premier temps, écrire avec le chargé de TD l'algorithme pour créer cette double liste. 

  Exemple de sortie pour *n=4*.

    ```python
    0 0 0 1
    0 0 1 2
    0 1 2 2
    1 2 2 2
    ```

4.   On empile les lettres du mot `FACILE` dans cet ordre (la première lettre empilée est le `F`, la dernière est le `E`) dans une pile. 
Parmi les mots suivants, lequel ne peut-on pas obtenir en dépilant les lettres, sachant que les opérations d'empilement et de dépilement peuvent être alternées librement ?

* `EFCALI`
* `CAFELI`
* `AFICEL`
* `ELICAF`

5. Un entrepôt gère l'expédition de colis qui arrivent sur un tapis roulant modélisé par une **file** `tapis`. Chaque colis est représenté par son poids (un nombre entier positif).

Les colis doivent être chargés dans un camion **dans leur strict ordre d'arrivée** sur le tapis (le premier arrivé est le premier chargé).

1. Écrire une fonction Python `enfiler(f, x)` qui ajoute le colis `x` à la fin de la file `f`, et une fonction `defiler(f)` qui retire et renvoie le premier colis de la file `f`.

2. Donner un algorithme pour charger le camion, en défilant les colis du `tapis` un par un pour les charger dans le camion tant que le poids total chargé ne dépasse pas `capacite_max`.

Écrire une fonction Python `charger_camion(tapis, capacite_max)` qui implémente cet algorithme. 
   * Attention : si le prochain colis sur le tapis est trop lourd pour rentrer dans le camion, on arrête immédiatement le chargement (on ne peut pas doubler les colis sur le tapis) et on remet ce colis en tête de file (ou on ne le défile pas).
   * La fonction renvoie le nombre de colis chargés dans le camion.
   * Vérifier qu'il ne reste sur le `tapis` que les colis qui n'ont pas pu être chargés.


## 3. S'entraîner pour les khôlles de janvier

### 1. Boucles imbriquées 

Étant données deux séries de nombres (séparés par des espaces) entrées au clavier l’une après l’autre, compter combien de nombres de la première série apparaissent dans la seconde et afficher ce comptage.

Exemple d'entrée

```python
1 3 2
4 3 2
```
Exemple de sortie

```python
2
```

### 2. Jeu Scrabble simplifié

En *Scrabble* le tirage des 7 lettres est dit *valide* quand celui-ci comporte au moins 2 voyelles.

On simplifie le jeu en supposant que seules les lettres (E, A, I, N, O, R, S, T) peuvent être tirées.

On suppose qu'on a un sac constitué de ces 8 lettres dans les quantités suivantes :

  * A : 9 fois
  * E, I, N, O, R, S, T : 6 fois pour chacune de ces lettres.

Écrire un programme qui tire au hasard 7 lettres dans le sac :
  * si le tirage est valide, afficher le tirage et arrêter.
  * si le tirage n'est pas valide, recommencer.

### 3. Fréquence des lettres dans la langue française

A partir d'un texte en langue française, vous analyserez le nombre d'occurrences de chaque lettre, qu'elle soit majuscule ou minuscule. En utilisant une structure de données adaptée, vous devez faire obtenir un affichage comme ci-dessous:  

```python
   A : 18 fois
   B: 3 fois
   C: 5 fois
   ...
```  

Ensuite, vous calculerez la fréquence des lettres en pourcentage. Ecrivez une fonction qui prend un argument un texte, calcule la fréquence des lettres et la compare à la fréquence des lettres en langue française:

https://fr.wikipedia.org/wiki/Fr%C3%A9quence_d%27apparition_des_lettres

Testez votre programme sur des textes de plus en plus longs. Que constatez vous?

### 4. Fréquence d'un mot dans un texte

On souhaite maintenant analyser la fréquence des mots dans un texte.
Le texte, composé de mots séparés par un espace, est entré sur une seule ligne (et lu en une seule fois). Pour chaque mot du texte, il faut compter et afficher le nombre d’occurrences préalables de ce mot (i.e., le nombre de fois qu’il est déjà apparu à gauche, avant le mot courant).

En entrée

```python
one two one two three two four three
```

En sortie:

```python
0 0 1 1 0 2 0 1
```

Dans un deuxième temps vous afficherez les mots et leur fréquence en suivant leur ordre d'apparition dans un dictionnaire:

En sortie:

```python
four : 1
one  : 2
three : 2
two : 3
```

### 5. Encore des listes imbriquées 

#### 1. Construction d'une matrice 5 × 5

Donner le pseudo-code d'un algorithme qui construit une grille \(5 \times 5\) contenant tous les nombres de 1 à 25 dans cet ordre :


| 1  | 2  | 3  | 4  | 5  |
|----|----|----|----|----|
| 6  | 7  | 8  | 9  | 10 |
| 11 | 12 | 13 | 14 | 15 |
| 16 | 17 | 18 | 19 | 20 |
| 21 | 22 | 23 | 24 | 25 |



#### 2. Décalage circulaire des lignes d'une grille

Donner le pseudo-code d'un algorithme qui prend en entrée une grille \(5 \times 5\) et construit une nouvelle grille dans laquelle :

- La première ligne est décalée d'un cran vers la droite, de manière circulaire.
- La deuxième ligne est décalée de deux crans vers la droite, de manière circulaire.
- La troisième ligne est décalée de trois crans vers la droite, de manière circulaire.
- La quatrième ligne est décalée de quatre crans vers la droite, de manière circulaire.
- La dernière ligne reste inchangée.

Voici la sortie de l'algorithme pour la grille de la question 1 :

| 2  | 3  | 4  | 5  | 1  |
|----|----|----|----|----|
| 8  | 9  | 10 | 6  | 7  |
| 14 | 15 | 11 | 12 | 13 |
| 20 | 16 | 17 | 18 | 19 |
| 21 | 22 | 23 | 24 | 25 |



### 6. Chiffrement de Caesar

Le chiffrement de César est une méthode de chiffrement qui consiste à remplacer chaque lettre d'un message par une autre lettre située à une distance fixe dans l'alphabet. On considère un décalage circulaire de `k` positions. Par exemple, pour `k = 3` :

- A devient D.
- B devient E.
- C devient F.
- ...
- X devient A.
- Y devient B.
- Z devient C.


    a) Écrire un programme Python qui :

    - demande à l'utilisateur de saisir un message ;
    - demande un entier `k` représentant le décalage ;
    - chiffre le message en décalant chaque lettre de `k` positions vers la droite ;
    - conserve les espaces et les caractères spéciaux sans modification ;
    - affiche le message chiffré.



    b) Écrire un programme Python qui :

    - demande à l'utilisateur de saisir un message chiffré ;
    - demande la clé de chiffrement `k` ;
    - déchiffre le message en décalant chaque lettre de `k` positions vers la gauche ;
    - affiche le message original.

    c) Tester les deux programmes avec les données suivantes :

    - Message : `INFORMATIQUE ET ALGORITHMIQUE`
    - Clé : `3`

    Vérifier que le déchiffrement du message chiffré permet de retrouver le message initial.

    d) Modifier le programme de chiffrement pour qu'il puisse traiter aussi bien les lettres majuscules que les lettres minuscules, sans modifier les espaces, les chiffres et les caractères spéciaux.

    e) Écrire un programme Python qui teste automatiquement les 26 clés possibles (de 0 à 25) et affiche les 26 messages obtenus afin de retrouver le message original sans connaître la clé.