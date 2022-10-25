## Quelques notions à savoir 
### définition d'une pièce d'échec
une pièce est définie par sa signature (ex: un pion noir a une signature "p", au contraire un pion blanc aura "P").
On associe sa signature :
- dans un struct avec les coordonnées de la pièce
- dans son mouvement brut à valeur positive en un couple de deux entiers (x pour l'abscisse et y pour l'ordonnée) (par exemple : un cavalier aura (2, 1) comme mouvement) NB : un pion qui peut aller dans n'importe quelle direction aura un mouvement (0, 0) + sa répétition + son sens (le mouvement du roi n'a pas de répétition mais il est tout de même multi-directionnel)

## Fonctions
### `void update_chessboard(const int position, [...])`
Paramètres : 
- `const int position` : la position de la piece à mouvoir sur l'échiquier ( = x + y * 8) 
- `const int destination` : la position de la case que la pièce doit aller
- `const char chessboard[8][8]` : l'échiquier

### `void duplicate_chessboard(char target[8][8], [...])`
Paramètres : 
- `char target[8][8]` : le support de la duplication
- `const char original[8][8]` : le modèle de la duplication

### `int check_movement(const int position, [...])`
Paramètres : 
- `const int position` : la position de la piece à mouvoir sur l'échiquier ( = x + y * 8) 
- `const int destination` : la position de la case que la pièce doit aller
- `const char signature` : le type de la pièce (cf doc sur les conventions du projet)
- `const char tableau[8][8]` : l'échiquier

Sortie : 
- 0 si le mouvement n'est pas valide
- 1 s'il l'est

### `int get_piece_key(const char signature)`
Paramètres : 
- `const char signature` : le type de la pièce (cf doc sur les conventions du projet) 

Sortie : 
- un entier qui sera l'indice du tableau global mouvement_value (le mouvement d'une pièce)

### `int move_piece(const int position, [...])`
Paramètres : 
- `const int position` : la position de la piece à mouvoir sur l'échiquier ( = x + y * 8) 
- `const int destination` : la position de la case que la pièce doit aller
- `const int movement[3]` : son movement ajusté + sa répétition

Sortie : 
- un entier qui sera la position final de la pièce
NB : déplace la pièce jusqu'à dépasser sa destination ou sortir de l'échiquier (en prenant en compte la répétition du mouvement)

### `int find_final_pos(const int position, [...])`
Paramètres : 
- `const int position` : la position de la piece à mouvoir sur l'échiquier ( = x + y * 8) 
- `const int destination` : la position de la case que la pièce doit aller
- `const int movement[4]` : son movement brute + sa répétition + sons sens

Sortie : 
- un entier qui sera la position finale de la pièce
NB : ajuste le mouvement brut pour être cohérent dans le déplacement de la pièce (si elle peut changer de sens) 

### `int find_pos_controller(const int position, [...])`
Paramètres : 
- `const int position` : la position de la piece à mouvoir sur l'échiquier ( = x + y * 8) 
- `const int destination` : la position de la case que la pièce doit aller
- `const int mouvement[4]` : son mouvement brute + sa répétition + son sens
- `const char signature` : le type de la pièce (cf doc sur les conventions du projet)

Sortie : 
- un entier qui sera la position finale de la pièce
NB : modifie le mouvement brut selon des cas spécifiques

### `int diagonale_cond(const int position, [...])`
Paramètres : 
- `const int position` : la position de la pièce à mouvoir sur l'échiquier ( = x + y * 8)
- `const int destination` : la position de la case que la pièce doit aller
- `const char signature` : le type de la pièce (cf doc sur les conventions du projet)

Sortie : 
- 1 si le pion a une chance de manger en diagonale
- 0 si c'est ne pas le cas

### `int find_final_pos_pawn(const int position, [...])`
Paramètres : 
- `const int position` : la position de la pièce à mouvoir sur l'échiquier ( = x + y * 8)
- `const int destination` : la position de la case que la pièce doit aller
- `const char signature` : le type de la pièce (cf doc sur les conventions du projet)
- `const char target` : le type de la case (la destination)

Sortie : 
- -1 si le pion n'a aucun mouvement spéciaux réalisable
- destination si on en a trouvé
- position si rien à signaler

flemme de faire le reste là
