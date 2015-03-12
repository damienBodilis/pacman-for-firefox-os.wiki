# Nouvelle édition 02/2015

Vous trouverez dans cette partie les technologies et langages utilisés pour développer **pacman-for-firefox-os** ainsi que l'arborescence utilisée.

**Langages & Outils**

Les applications sous Firefox OS utilisent des technologies web pour fonctionner, nous avons donc utilisé les langages **HTML5**, **JavaScript** et **CSS**.

Pour gérer la gestuelle de l'utilisateur nous avons utilisé la gestion d'événement du FrameWork **Hammer.js** notamment l'événement **drag**.

[Hammer.js](https://github.com/EightMedia/jquery.hammer.js/)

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


    * ** lib ** : contient des librairies, notamment jquery.hammer-full.min.js pour la gestion des mouvements sur 
mobile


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