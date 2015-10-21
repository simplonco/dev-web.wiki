# Semaine 2

## Objectifs
+ Introduction à la programmation
+ Introduction à Git

#### Exercices HTML/CSS annexes pour la semaine

+ [maquette 4 colonnes](http://ironsummitmedia.github.io/startbootstrap-4-col-portfolio/)
+ [maquette 1 colonnes](http://ironsummitmedia.github.io/startbootstrap-1-col-portfolio/)
+ [Site basique](http://ironsummitmedia.github.io/startbootstrap-small-business/)

Et pour finir reproduire au plus proche les 2 premiers blocs de [Airbnb](https://www.airbnb.fr/)

![homebnb](assets/s2_airbnb_home.png)

# J1
[Questionnaire semaine 1](http://goo.gl/forms/esr9RdnvFt)

## introduction à la programmation ( javascript )

[ Repl.it : Bac à sable JS](http://repl.it)

+ nombres
+ opérations mathématiques + / - *
+ chaines de caractères String [:book: :fr: Référence MDN ](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/String)
+ condition » [exemple](https://gist.github.com/rxlabz/3573e6790778df5eeb02)

+ Exercice : le programme demande la couleur du cheval blanc d'Henri 4, puis combien y a-t-il de 7 nains ?
» [correction](https://gist.github.com/rxlabz/5a075775239fe0272d6e)

#### Exercices
Calculatrice : le programme demande :
+ de choisir une opération (+ / - * ) ,
+ un 1er chiffre
+ un second chiffre
+ Le programme affiche ensuite le résultat de l'opération

Dessiner c'est gagner » [Ardoise magique](http://rxlabz.com/simplon/ardoise/index.html)

# J2

Rappels & QR : HTML / CSS
+ box model : margin, padding, border
+ float et clear
+ display : block, inline, inline-block

Exercices HTML/CSS ( maquettes, airbnb )

#### Scratch
+ [Scratch](https://scratch.mit.edu) : initiation ludique à la programmation
+ [Scratch : mode d'emploi](http://www.rxlabz.com/simplon/scratch/ScratchNotes1.pdf)

# J3

#### Introduction à la programmation Javascript
[Repl.it](http://repl.it)
+ condition
	+ égalité == === != !==
	+ comparaisons > >=
	+ et &&
	+ ou ||
	+ [typeof](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Opérateurs/L_opérateur_typeof)
	+ Attention aux conversions Texte-Nombre
		+ [Référence Number - MDN](https://developer.mozilla.org/fr-FR/docs/Web/JavaScript/Reference/Global_Objects/Number)
		+ [NaN » Not A Number](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/NaN) [isNaN](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/isNaN)

#### Exercice Devine un chiffre
Le programme demande de deviner un chiffre en 0 et 9 en 2 tentatives.
[Correction](https://gist.github.com/rxlabz/b673abaee282b66edfa6)

#### Exercice Calculette J2
[correction](https://gist.github.com/rxlabz/9c76a3ddbbdb0b9df3c3)

#### Exercice login / password
+ Demander l'identifiant puis le mot de passe
+ vérifier que :
	+ l'identifiant saisi a plus de 4 caractères
	+ l'identifiant contient un @

[correction Login-password](https://gist.github.com/rxlabz/1508411d9a7a2936b684)

#### Exercice calcul mental
+ le programme tire au hasard une opération ( + * - ) et deux chiffres
+ le programme demande le résultat de l'opération à l'utilisateur » ex : "combien font 4 * 7"
+ affiche si la réponse est juste ou fausse

# J4

#### Introduction à la programmation Javascript

Tableaux

+ Créer un tableau
```html
var tableauVide = [];
var tableauDePrenoms = ["Paul", "Jack", "Bob", "Toto"];
var tableauDeNombres = [1 , 15 , 16 , 18, 21 ];
var tableauDeTrucs = ["Jack", true, 0.2, false, 1];
```
+ Longueur d'un tableau
```html
console.log( "nombres de prenoms " + tableauDePrenoms)
```

+ Parcourir un tableau
 ```html
console.log( tableauDePrenom[0] );
console.log( tableauDePrenom[3] );
console.log( tableauDePrenom[tableauDePrenom.length - 1] );
 ```
+ Ajouter
```html
tableauDePrenoms.push["Orange"];
```
[:book: Référence Array - MDN](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/Array)

Fonctions
Une fonction est une liste d'instructions
+ paramétres
+ renvoi

+ boucles

+ alert
+ prompt

#### Git
Initialisation d'un dossier git

```bash
$ git init
$ touch index.html
$ atom index.html
$ git status
$ git add index.html
$ git status
$ git commit -m "1ere sauvegarde"
...
$ git commit -m "2nde sauvegarde"
...
```

Récupération d'un dossier depuis Github
```bash
git clone
```

Une fois le fichier édité

#### Atom
Installation de packages
+ Emmet
[Demo interactive](http://docs.emmet.io)
[Emmet Memo](http://docs.emmet.io/cheat-sheet/)
[:video: Tutoriel FR (13mn)](http://www.grafikart.fr/tutoriels/sublime-text-2/emmet-376)
