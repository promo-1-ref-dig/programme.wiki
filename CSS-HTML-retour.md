### Bref retour sur HTML/CSS
* [Couleurs en CSS](http://www.quackit.com/css/css_color_codes.cfm)
* [HTML/CSS avancé](http://learn.shayhowe.com/advanced-html-css/)

### C'est quoi un reset CSS?  
En 2 mots : chaque navigateur gère l'affichage à sa façon. Le reset CSS permet d'assurer l'uniformisation du rendu de votre page sur tous les navigateurs. 
* [Un article sur le sujet](https://www.alsacreations.com/astuce/lire/36-reset-css.html)
* [Normalize.css](https://github.com/necolas/normalize.css)

### Les préprocesseurs CSS : SASS  
En deux mots : se faciliter la vie pour rédiger des CSS, avec une meilleure lisibilité. 
* [Le site de SASS](http://sass-lang.com/)
* [Tuto codecademy](https://www.codecademy.com/learn/learn-sass)

Vous produisez alors des fichiers SCSS qu'il ne vous reste plus qu'à convertir en fichiers CSS.
```sass input.scss output.css```

Pour ne pas le faire à chaque fois, laissez SASS le faire automatiquement :  
```sass --watch input.scss:output.css```

Et, quitte à faire, laissez-le carrément surveiller le dossier où vous écrivez vos fichiers SCSS :   
```sass --watch app/sass:public/stylesheets```

#### Mais concrètement, à quoi ça sert?!
* Emploi de variables 
* Nesting   
* Fichiers partiels   
* Extensions de classes   
* Mixins   
* Opérateurs  

#### Non mais en vrai?
* Sans SASS :  

![Avant](https://github.com/SimplonSt-Gaudens/programme-web-dev/blob/master/1.png)

* Avec SASS :  

![Après](https://github.com/SimplonSt-Gaudens/programme-web-dev/blob/master/2.png)

#### Compass   
Et le mieux, dans tout ça, c'est qu'il existe un framework pour faire le boulot (et surtout les mixins) à notre place. En plus, Compass dispose de son propre reset.   
* [Compass : un framework SASS](http://compass-style.org/)
* [SASS et Compass, comment ça marche?](https://code.tutsplus.com/tutorials/using-compass-and-sass-for-css-in-your-next-project--net-6520)

Et des frameworks comme ça, il y en a plusieurs : 
* [A voir aussi : Bourbon](http://bourbon.io/)

#### PostCSS  
Pour ceux qui voudraient aller plus loin, [PostCSS](http://davidtheclark.com/its-time-for-everyone-to-learn-about-postcss/) est un bon candidat pour remplacer SASS à terme. Pratique et modulable, il a tout pour plaire. 

### Exercice : color picker
* Créer un générateur de couleur avec des inputs range avec une valeur minimum de 0 et maximum de 255 qui changera la couleur de fond en fonction des valeurs choisis. => On aura donc 3 inputs : R, G et B.
*  Utiliser Compass pour prendre en charge deux séries d'inputs RGB et créer un gradient qui aille de gauche à droite. 

