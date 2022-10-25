## Bienvenue sur notre wiki !  
Ici vous trouverez toute la documentation sur notre code.

## Installation 📦 
Package sera dispo a la fin

## Préliminaires 🔰 
Vous noterez que tout le long de notre programme l'intégrlité des affichage dans la console seront de type `wprintf`. Nous utilisons ce format car nous n'affichons pas des caractères classiques (de type `char`) mais des `wchar_t`. Ce format permet de coder les caractères sur 16 bits et ainsi afficher des caractères spéciaux tels que les pièces d'échecs &#9812;&#9818; On appelle les caractères par leur point de code. Par exemple pour affciher un cavalier &#9822; dans le terminal on tape : 
```c
wprintf(L"\x2658 \n");
```
ici le cavalier corespond au `\x2658`. Le `L` placé devant les guillements est très important, il permet au compileur de bien prendre en compte les caractère commencant par `\x`. Les chiffres placés après corespondent à l'encodage du caractère sur 16 bits sans le 0. (L'encodage complet du cavalier est `0x2658`).

on peut également le stocker dans un variable sous la forme :
```c
wchar_t cavalier = 0x2658;
```
Ici on utilise le code complet du caractère sur 16 bits.
Pour l'afficher on peut utiliser wprintf de la manière suivante : 
```c
wprintf(L"%lc \n", cavalier);
```
Pour les caractères unicode on utilise donc `%lc` plutôt que le`%c` des caractères classiques.
## Fichiers 📁 
Vous trouverez une doc par fichier :
1. [Interface](https://github.com/Osakah-py/jeu_echecs/wiki/Interface.c)
2. [Movements](https://github.com/Osakah-py/jeu_echecs/wiki/Movements.c)
2. [Main](https://github.com/Osakah-py/jeu_echecs/wiki/Main.c)