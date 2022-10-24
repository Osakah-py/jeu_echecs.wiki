Dans le fichier interface on retrouve toutes les fonctions relatives à l'affichage.

# Fonction détection
## Rôle
Cette fonction permet de vérifier si l'utilisateur à le droit de déplacer une pièce. 
Pour cela la fonction prend en entrée deux `int` corespondant à la position x y qu'à entrée l'utilisateur. Ainsi que un autre `int ` corespondant à la couleur de l'utilisateur (`1` pour blanc `0` pour noir). La fonction prend également en argument l'échéquier. 
```c
int detection (int y, int x, int color, char chessboard[][8]){
```
La fonction retourne un entier, `-1` si l'utilisateur ne peux pas déplacer la pièce, sinon elle renvoie l'indice de la pièce que le joueur veut déplacer dans le tableau statique de Inputs.c corespondant aux noms complets des pièces : 
```c
const wchar_t pieces [6][9] = {L"roi", L"dame", L"tour", L"fou", L"cavalier", L"pion"};
```
## Utilisation 
Cette fonction est utilisée dans la fonction `input_a_deplacer` dans le fichier Inputs.c.
```c
int detection (int y, int x, int color, char chessboard[][8]){
 
    // Verifions si il s'agit bien d'une pièce
    if (chessboard[y][x] == '0'){
        return -1;
    }
    // Veérifion que la couleur de la pièce corespond à celle du joueur
    if ( isupper(chessboard[y][x]) && color == 1){
        return indice(chessboard[y][x]);
    } 
    else if (!isupper(chessboard[y][x]) && color == 0){
        return indice(chessboard[y][x]) - 6; // (déphasage de 6 pièces)
    }
    wprintf(L"noon : %d %d \n",y ,x);
    return -1;
}
```