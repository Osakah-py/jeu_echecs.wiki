## Bienvenue sur notre wiki !  
Ici vous trouverez toutes les information pour l'installation, l'utilisation et la documentation de notre code !
##### Tables des matières 
- [Installation 📦](#installation-)
    + [Linux 🐧](#linux-)
    + [Windows 🪟](#windows-)
      - [Méthode classique](#méthode-classique)
      - [Méthode VisualStudio](#méthode-visualstudio)
- [Comment utiliser le programme ? 📘](#comment-utiliser-le-programme--)
- [Documentation du code](#documentation-du-code)
  * [Préliminaires 🔰](#préliminaires-)
  * [Fichiers 📁](#fichiers-)

<small><i>Table of contents generated with markdown-toc</i></small>

# Installation 📦 
Pour commencer, télécharger le fichier zip : lien soon...
Décompressez le fichier zip à l'endroit que vous desirez.
Ensuite suivez les instructions pour votre plateforme. Nous recommandons d'utiliser Linux en priorité si c'est possible.
(pas de version officiel pour macOS)
### Linux 🐧
Ouvrir le dossier ou vous avez décompréssé l'archive .zip. Une fois que vous y êtes tapez `make` pour compiler (NB : Il faut que vous ayez installé gcc sur votre machine). Une fois cela fait vous pouvez lancer une partie en tapant `.\chess`.
### Windows 🪟 
Pour Windows il existe deux méthodes, une si vous avez Visual Studio code et une autre dans le cmd classique. (Méthode VisualStudio donne un affichage + agréable).
#### Méthode classique
##### Préliminaire (non obligatoire mais fortement recommandé)
Pour un meilleur affichage des pièces dans le terminal nous vous invitons à télécharger la police inclue dans notre .zip. Pour cela lancez Powershell **en mode admin !!!** comme ceci :  
<img src="https://i.ibb.co/s6WZbhK/Capture-d-cran-43.png" height = 200 alt="powershell admin" border="0">  
Tapez d'abord `Set-ExecutionPolicy RemoteSigned` si ce n'est pas fait afin d'autoriser votre PC à éxecuter des scripts Powershell. Ensuite allez dans le répertoire ou vous avez décompréssé le zip (à l'aide de cd), puis tapez la commande suivante : `.\fonts\download.ps1`. 
Ensuite re-démarrez votre PC pour que le chagement soit prit en compte.

##### Compilation & éxecution
Ouvrez une console (tapez cmd ou powershell dans votre barre de recherche d'applications). Tapez la ligne de commande suivante pour que DOS reconnaisse les commandes ANSI (pour les couleurs) :   
`REG ADD HKCU\CONSOLE /f /v VirtualTerminalLevel /t REG_DWORD /d 1`  
Fermez le terminal puis relancez le pour que les changements soient prit en compte.  
Maintenant allez dans le dossier ou vous avez décompressé le .zip. Tapez `.\makewin`. Cela devrait compiler + éxécuter le nouveau fichié créé echecs.exe. vous risquez cependant de tomber sur quelque chose de similaire :  
<img src="https://i.ibb.co/pdgXMS0/Capture.png" alt="bug dos" height = 250 border="0">  

Cela est due à la police. Pour remédier à cela, faites clique droit sur le haut de la fenètre ("la partie blanche") puis propriétés :  
<img src="https://i.ibb.co/4SwS1YV/Capture-d-cran-44.png" alt="cmd propriétés" border="0">
Allez alors dans l'onglet 'Polices' puis changez de police jusqu'à trouver une qui affiche les pièces. Si vous avez effectuez les préliminaires vous devriez tomber sur _**DejaVu Sans Mono**_, sélectionnez celle ci. Sinon  vous avez MS Ghotic et NSimSun qui affichent les pièces à peu prêt correctement..   

#### Méthode VisualStudio
Ouvrez un terminal à l'aide de Visual Studio Code.
Une fois que c'est fait, ouvrez le dossier ou vous avez décompréssé l'archive .zip. Tapez `.\makewin`.
Les fichiers vont se compiler dans un echecs.exe puis executer ce fichier. Pour lancer de nouveau une partie tapez `\echecs`

# Comment utiliser le programme ? 📘 
Lorsque vous lancez le programme celui-ci va d'abord vous demander votre préférence :  
 `Voulez vous que l'échiquier se retourne entre chaque coup ? (O/N) :`
Si vous répondez `O`, quand ce sera le tour du joueur blanc de jouer, les pièces blanches s'afficheront en bas, quand ce sera au tour du joueur noir les pièces noires s'afficheront en bas. 
Si vous répondez `N`, seul les pièces blanches seront en bas peu importe le tour.  
_**NB :** Si vous ne rentrez rien le programme considerera que vous avez mis non._  
Ensuite la partie commence !  
A chaque tour le même déroulé :  
vous entrez les coordonnes de la piece que vous shouaitez déplacer de la forme `_LETTRE_CHIFFRE_`(par exemple `E2`) puis le programme vous demande ou vous voulez déplacer cette pièce (si vous avez bien entré les coordonnées d'une de vos pièces), vous entrez alors des coordonnées de la meme forme pour indiquer ou la pièce doit aller. Si ce mouvement est réglementaire aux règles des échecs établies par la FIDE, le déplacement s'effectura sinon le programme signalera une erreur. La partie s'arrète quand il y a échec et mat. Cas particulier : pour effectuer un roque vous devez déplacer le roi de 2 case dans la direction du roque souhaité.  
Gestion d'erreurs : si vous entrez des coordonnées qui ne corespondent pas au format spécifié le programme va vous demander de réecrire votre entrée. Dans le cas ou le mouvement est pas possible, le programme vous demande de lui redonner la pièce a déplacer. Si la pièce à déplacer n'est pas à vous même chose. 
Pour en savoir + sur les règles officiels des echecs : http://www.echecs.asso.fr/livrearbitre/110.pdf

# Documentation du code 
Vous trouverez dans tous les fichiers des commentaires détaillant le fonctionnement du code. Nous vous donnons sur ce wiki quelques notions complémentaires pour une bonne compréhension de notre code.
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
Vous trouverez des informations complémentraires à la comprehension de notre code pour les fichiers suivants :
1. [Interface](https://github.com/Osakah-py/jeu_echecs/wiki/Interface.c)
2. [Movements](https://github.com/Osakah-py/jeu_echecs/wiki/Movements.c)
2. [Main](https://github.com/Osakah-py/jeu_echecs/wiki/Main.c)

Pour les autres fichiers lisez directement les commentaires.