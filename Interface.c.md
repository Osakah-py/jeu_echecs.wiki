Dans le fichier interface on retrouve toutes les fonctions relatives à l'affichage.
- [Préliminaires](#pr-liminaires)
- [Variables globales](#variables-globales)
    + [Tables pour la traduction unicodes](#tables-pour-la-traduction-unicodes)
        * [La table lettre](#la-table-lettre)
        * [La table unicode](#la-table-unicode)
    + [La table pieces](#la-table-pieces)
- [Fonctions](#fonctions)
  * [Fonctions annexes de l'affichage de l'échiqiuer (interface_)](#fonctions-annexes-de-l-affichage-de-l--chiqiuer--interface--)
    + [Rôle](#r-le)
    + [Utilisation](#utilisation)
  * [Fonction Indice](#fonction-indice)
    + [Rôle](#r-le-1)
    + [Utilisation](#utilisation-1)
  * [Fonction affichage_ligne](#fonction-affichage-ligne)
    + [Rôle](#r-le-2)
    + [Utilisation](#utilisation-2)
  * [Fonction affichage](#fonction-affichage)
    + [Rôle](#r-le-3)
    + [Utilisation](#utilisation-3)
  * [Fonction détection](#fonction-d-tection)
    + [Rôle](#r-le-4)
    + [Utilisation](#utilisation-4)
    + [Fonctionnement](#fonctionnement)

<small><i>Table of contents generated with markdown-toc</i></small>

# Préliminaires 
vous noterez que dans le fichier header (interface.h) on définie trois directives préprocesseur : 
```c
// LES COULEURS ---------------------------------------------------------------
# define _RED_() "\x1b[31m"
# define _YELLOW_() "\x1b[34m"
# define _DEFAULT_() "\x1b[39m"
# define _BOLD_() "\x1b[1m"
# define _RESET_() "\x1b[0m"
```
Elle permettent de passer le texte, respectivement en rouge, bleu, la couleur par défaut de l'utilisateur, gras et "normal". A chaque endroit ou le compiler va par exemple lire `_RED_()` il va le remplacer par `"\x1b[31m"` qui corespond à `\1xb`suivi du code ANSI pour passer le texte en rouge. Pour plus d'infos sur le code ANSI [cliquer ici](http://en.wikipedia.org/wiki/ANSI_escape_code#Colors).
# Variables globales
On retrouve trois tables globales dans ce fichier, interessons nous aux deux premières. 
### Tables pour la traduction unicodes
Nous en avons une de `char `et une autre de `wchar_t, toutes les deux de taille 13, corespondant aux 12 pièces d'échecs et de la case vide. Elles sont déclarés de la manière suivante : 
```c
const char lettre[13] = {'R', 'D', 'T', 'F', 'C', 'P', 'r', 'd', 't', 'f', 'c', 'p', '0'};
const wchar_t unicode[13] = {0x2654, 0x2655, 0x2656, 0x2657, 0x2658, 0x2659, 0x265A, 0x265B, 0x265C, 0x265D, 0x265E, 0x265F, 0x0020};
```
##### La table lettre
Chaque `char` de la table corespond à une **pièce** et sa **couleur** tel que que : 
* R = Roi
* D = Dame 
* T = Tour
* F = Fou
* C = Cavalier
* P = Pion
* 0 = case vide

Les lettres en majuscules corespondent aux pièces blanches tandis que celles en miniscules, corespondent aux noires. C'est la manière dont les pièces seront déclarées dans notre échéquier.
##### La table unicode
Elle donne le code unicode de chaque pièce dans le même ordre que les pièces sont déclarées dans la table lettre. 

Le rôle de ces deux tables sera de faire le lien entre les pièces stockés dans l'échéquier (qui sont des `char`) et leur code unicode afin de pouvoir les afficher. (_Ces deux tables jouent le rôle d'un dictionnaire_)

### La table pieces
Cette table contient des tables de char représentanrt des mots tel que : 
```c
const wchar_t nom_pieces [6][9] = {L"roi", L"dame", L"tour", L"fou", L"cavalier", L"pion"};
```
Elle permet tout simplement de récupérer le nom complet d'un piece. Ici il n'y a pas de distinction noir / blanc puisque les pièces ont le même nom. Cette table est utilisé dans la fonction [detection](https://github.com/Osakah-py/jeu_echecs/wiki/Interface.c#fonction-d%C3%A9tection).

# Fonctions
## Fonctions annexes de l'affichage de l'échiqiuer (interface_)
Cela comprend les 3 fonctions : nterface_topedge, interface_botedge, interface_interedge. Elles fonctionnent de manière très similaires. 
### Rôle
Elles ne prennent aucun paramètre en entrée et ne retourne rien.
```c
void interface_topedge();
void interface_botedge();
void interface_interedge();
```
Elle permettent d'afficher les lignes intermédiaires du tableau. interface_topedge permet par exemple d'afficher le haut du tableau : ╔════╤════╤════╤════╤════╤════╤════╤════╗  
Pour cela les 3 fonction utlisent des print contenant les caractères spéciaux corespondant aux lignes. 
### Utilisation
Ces 3 fonctions sont utilisés dans la fonction affichage.
## Fonction Indice 
### Rôle
Cette fonction prend en entrée un `char` corespondant à une pièce et retourne un `int` corespondant à l'indice de la lettre dans la table lettre. (Joue le rôle d'intermédiaire entre les tables globales).
```c
int indice (char let);
```
### Utilisation
Elle est utilisée dans la fonction affichage_ligne et la fonction [detection](https://github.com/Osakah-py/jeu_echecs/wiki/Interface.c#fonction-d%C3%A9tection).
## Fonction affichage_ligne
### Rôle
la fonction affichage ligne permet d'afficher une ligne de l'échiquier. Elle prend en entrée une table de table de `char`corespondant à l'échiquier, un `int` highlight corespondant à la pièce à surligner (dernière pièce jouée sur l'échiquier) , ainsi qu'un `int` ligne corespondant à la ligne à afficher.
```c
void affichage_ligne(char chessboard[][8], int highlight, int ligne);
```
Par exemple en début de partie, afficher ligne retournera pour la ligne 1 de l'échiquier (int ligne = 0) :  
1 ║ ♖  │ ♘  │ ♗  │ ♕  │ ♔  │ ♗  │ ♘  │ ♖  ║
### Utilisation
Cette fonction est utilisée dans la fonction affichage.

## Fonction affichage
### Rôle
Cette fonction permet l'affichage de l'échiquier à chaque tour, la dernière pièce déplacée apparait en jaune. En fonction de la couleur du joueur, la fonction s'affiche dans un sens ou dans l'autre (Notez que si l'utilisateur n'a pas shouaité la rotation d'échiquier affichage considerera toujours que c'est le tour des blancs).
```c
void affichage(char chessboard[][8], int highlight, int trait);
```
Les 3 paramètres sont donc une table de table corespondant à l'échiquier, un int `highlight`corespondant aux coordonnées de la dernière pièce bougée ainsi qu'un int `trait` corespondant à la couleur du joueur qui va jouer.
### Utilisation
Cette fonction est utilisée dans la fonction `main` dans le fichier Main.c.
## Fonction détection
### Rôle
Cette fonction permet de vérifier si l'utilisateur à le droit de déplacer une pièce. Elle affiche à l'utilisateur s'il s'es trompé ou non.
Pour cela la fonction prend en entrée deux `int` corespondant à la position x y qu'à entrée l'utilisateur. Ainsi que un autre `int ` corespondant à la couleur de l'utilisateur (`1` pour blanc `0` pour noir). La fonction prend également en argument l'échéquier. 
```c
int detection (int y, int x, int color, char chessboard[][8]){
```
La fonction retourne un entier, `0` si l'utilisateur ne peux pas déplacer la pièce, sinon 1. 

### Utilisation 
Cette fonction est utilisée dans la fonction `main` dans le fichier Main.c.

### Fonctionnement  
Dans un premier temps on vérifie si l'élément situé a la position `x` `y` entrée est bien une pièce. Si ce n'est pas le cas on ne lit pas les autres conditions et on retourne `0` ainsi qu'un texte pour signaler à l'utilisateur qu'il s'est trompé.
```c
if (chessboard[y][x] != '0') {
      // Coditions si il s'agit bien d'une pièce
}
wprintf(_RED_() L"Aucune pièce à vous en %c%d \nRéessayez : \n" _DEFAULT_(), x + 65, y + 1);
return 0;
```
Maintenant qu'on sait qu'il s'agit bien d'une pièce on vérifie si elle est de la même couleur. On utilise la fonction `isupper()` des librairies standards C pour identifier la couleur de la pièce (rappel : _une lettre en majuscule corespond à une pièce blanche, une pièce en miniscule à une pièce noire_). 
On vérifie donc si la couleur de la pièce corespond à celle du joueur. `isupper(chessboard[y][x]) && color == 1` pour les blancs et `!isupper(chessboard[y][x]) && color == 0` pour les noirs. On retourne `1` et on demande alors à l'utilisateur ou il veut déplacer sa pièce pour les étapes d'après. Pour cela on affiche le nom de la pièce à l'aide de notre table globale [pieces](https://github.com/Osakah-py/jeu_echecs/wiki/Interface.c#la-table-pieces).
```c
    if ( isupper(chessboard[y][x]) && color == 1){
            wprintf(L"Où voulez vous déplacer votre %s ? \n", pieces[indice(chessboard[y][x])]);
            return 1;
    } 
    else if (!isupper(chessboard[y][x]) && color == 0){
            wprintf(L"Où voulez vous déplacer votre %s ? \n", pieces[indice(chessboard[y][x]) - 6]);
            return 1; 
    }
```
Vous noterez le `-6` dans le return des pièces noires, en effet la fonction indice retourne la position dans la table lettres. Or le nom des pièces (roi, dame ...) est le même que ce soit une pièce noire ou blanche. Dans la table lettres la première pièce noire se trouve 6 élément après la premiere blanche. On retourne alors le même indice que si c'était une pièce blanche avec ce `-6`.

Si la pièce n'est pas de la même couleur que le joueur on lit également la fin de la fonction en retournant `0`.
```c
wprintf(_RED_() L"Aucune pièce à vous en %c%d \nRéessayez : \n" _DEFAULT_(), x + 65, y + 1);
return 0;
```