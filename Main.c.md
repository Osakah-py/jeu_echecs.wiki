Main possède un fonction d'initialisation : 
```c
void game_initialization()
{
    // INTITIALISATION DES CONSOLES
    #if defined(_WIN32)
        // On passe la console Windows en Unicode 
        _setmode(_fileno(stdout), 0x00020000); // _O_U16TEXT
      
    #elif defined(__linux__)
        // On passe la console Linux en Unicode
        setlocale(LC_CTYPE, "");    
    #endif
    // On demande à l'utilisateur ses préférences
    wprintf(L"Voulez vous que l'échiquier se retourne entre chaque coup ? (O/N) : ");
    pref = config_input ();
    clear();     
    // Initialisation de l'échéquier et des pieces 
    init_echequier(chessboard);

    current_color = 1; //  les blancs commencent
    //Affichage de l'échequier une première fois
    affichage(chessboard, -1, current_color); // -1 car on ne veut rien en jaune
}
```

La fonction main est dotée d'une boucle infinie qui s'arrète si la condition échecs et mat est verifiée.


