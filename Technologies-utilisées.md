**Canevas**


canvas est une balise apportée par la spécification d’HTML5. 


Elle est utilisée afin de dessiner des graphiques à la volée à travers des scripts – la plus part du temps à travers JavaScript. canvas crée une surface de dessin fixe exposant un ou plusieurs contextes de rendu. Pour notre projet nous avons utilisé le contexte de rendu deux dimensions (2d) .


Cette API est le centre névralgique de l’application. Nous animons des images ou du texte à chaque tic d’horloge dans le canvas. Les éléments animés dans le canvas sont ceux que l’on retrouve dans le jeu original :


•Les personnages – animation du PacMan et des fantomes


•Les murs 


•Le menu– affichage et animation du menu

**Hammer.js**

Pour gérer la gestuelle de l'utilisateur nous avons utilisé la gestion d'événement du FrameWork **Hammer.js** notamment l'événement **drag**.


[Hammer.js](https://github.com/EightMedia/jquery.hammer.js/)

**API Audio**


L’API audio d’HTML5 est une API JavaScript de haut niveau qui permet de lire des musiques/sons et de les synchroniser au sein d’une application web. Elle permet notamment de charger un son, de le lire, de diminuer/augmenter son volume sonore etc …


**localStorage**


localStorage a été utilisé pour stocker les préférences utilisateurs tel que le choix du niveau, de la difficulté du jeu, le pseudo qu’il aura décidé d’utiliser ou encore la liste des plus hauts scores qu’il aura fait. LocalStorage est un moyen par lequel des chaines clé/valeur peuvent être stockées de manière sûre et récupérée plus tard (de façon hors ligne notamment).
Même si cette technologie est asynchrone, les appels à localstorage sont fait en début de partie et en fin de partie. Ça n'a pas de répercutions sur les performances de l'application. 
Nous avons utilisé le localStorage pour stocker :


•Paramètre définissant si le joueur souhaite lire la musique du jeu


•Choix du level


•Choix de la difficulté


•Le pseudo du joueur


•La liste des 5 meilleurs scores
