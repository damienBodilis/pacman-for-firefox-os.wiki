# Nouvelle édition 02/2015

Vous trouverez dans cette partie les technologies et langages utilisés pour développer **pacman-for-firefox-os** ainsi que l'arborescence utilisée.

**Langages & Outils**

Les applications sous Firefox OS utilisent des technologies web pour fonctionner, nous avons donc utilisé les langages **HTML5**, **JavaScript** et **CSS**.

Pour gérer la gestuelle de l'utilisateur nous avons utilisé la gestion d'événement du FrameWork **Hammer.js** notamment l'événement **drag**.


[Hammer.js](https://github.com/EightMedia/jquery.hammer.js/)


**Canevas**


canvas est une balise apportée par la spécification d’HTML5. 


Elle est utilisée afin de dessiner des graphiques à la volée à travers des scripts – la plus part du temps à travers JavaScript. canvas crée une surface de dessin fixe exposant un ou plusieurs contextes de rendu. Pour notre projet nous avons utilisé le contexte de rendu deux dimensions (2d) .


Cette API est le centre névralgique de l’application. Nous animons des images ou du texte à chaque tic d’horloge dans le canvas. Les éléments animés dans le canvas sont ceux que l’on retrouve dans le jeu original :


•Les personnages – animation du PacMan et des fantomes


•Les murs 


•Le menu– affichage et animation du menu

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


**Arborescence**

Ci après est présenté l’arborescence du projet  : 

/ Racine


/* index.html


/* manifest.webapp


/* pacman.iml


/* README.md


/* **CSS** : répertoire 'css'


/* **js** : répertoire contenant l'ensemble des éléments Javascript du projet


    * **engine.js** : C'est le chef d'orchestre. Il gère le début, la relance et la fin du jeu.


    * **ghost_color.js** : Représente les fantômes. Ceux-ci sont affichés à partir d'une image PNG.


    * **pacman.js** : Représente le héro PacMan. Celui-ci est dessiné.


    * **map.js** : Représente la carte de jeu. 


    * **map-generator.js** : Contient le code des différents niveaux du jeu ainsi qu'une ébauche de générateur.

        * les éléments de le "grid", le dessin de la carte
        * Valeur **0** : Chemin simple


        * Valeur **1** : Mur


        * Valeur **2** : Little food


        * Valeur **4** : Big food


        * Valeur **5** : Barrière enclos fantôme


        * Valeur **7** : Fruit 


    * ** menu ** : répertoire contenant les éléments du menu


    * ** storage ** : répertoire qui contient le fichier de paramétrage pour gestion du localstorage


    * ** lib ** : contient des librairies, notamment jquery.hammer-full.min.js pour la gestion des mouvements 


    * ** utils ** : différents éléments autre


/* **ressources** :  répertoire contenant tous les fichiers type audio ou image


    * **img** : répertoire contenant toutes les images utilisés pour le jeu


    * **sounds** : répertoire contenant les sons du jeu


    * **fonts** : répertoire qui contient les éléments de type "police" de char


Comme vous pouvez le constater nous avons préféré découper notre application en plusieurs fichiers JavaScript pour pouvoir travailler plus facilement en équipe et pour une meilleure compréhension.


------
# Ancienne version

Vous trouverez dans cette partie les technologies et langages utilisés pour développer **pacman-for-firefox-os** ainsi que l'arborescence utilisée.

**Langages & Outils**

Les applications sous Firefox OS utilisent des technologies web pour fonctionner, nous avons donc utilisé les langages **HTML5**, **JavaScript** et **CSS**.

Pour gérer la gestuelle de l'utilisateur nous avons utilisé la gestion d'événement du FrameWork **Hammer.js** notamment l'événement **drag**.

[Hammer.js](https://github.com/EightMedia/jquery.hammer.js/)

**Arborescence**

Nous avons utilisés une arborescence assez simple pour structurer notre application :
* **JavaScript** : répertoire 'js'
    * **engine.js** : C'est le chef d'orchestre. Il gère le début, la relance et la fin du jeu.
    * **ghost_color.js** : Représente les fantômes. Ceux-ci sont affichés à partir d'une image PNG.
    * **pacman.js** : Représente le héro PacMan. Celui-ci est dessiné.
    * **map.js** : Représente la carte de jeu. Contient un tableau nommé 'grid' :
        * Valeur **0** : Chemin simple
        * Valeur **1** : Mur
        * Valeur **2** : Little food
        * Valeur **4** : Big food
        * Valeur **5** : Barrière enclos fantôme
        * Valeur **7** : Fruit 
* **Images** : répertoire 'img'
* **CSS** : répertoire 'css'

Comme vous pouvez le constater nous avons préféré découper notre application en plusieurs fichiers JavaScript pour pouvoir travailler plus facilement en équipe et pour une meilleure compréhension.