# Semaine 7

## Objectifs :
- JS : JQuery
- HTML : Composant Bootstrap
- Git : Rebase

# J1

[Questionnaire semaine 6](http://goo.gl/forms/gAUPQBGKLd) : JS-DOM, Bootstrap, Git

#### Exercice d'entrainement JS

[Changer la couleur d'une div](http://jsbin.com/rirapo/1/edit?html,output)

Devine un nombre entre 1 et 10, avec tentative jusqu'à ce qu'on trouve

[Exercice JS/DOM](http://jsbin.com/zogape/edit?html,output) : liste d'utilisateurs


# J2

#### Consolidation JS

[Les Tableaux](http://jsbin.com/vojeni/edit?html,console)

Les tableaux ( *Array*, *listes* ) permettent de regrouper plusieurs objets dans une même entité.
Chaque élément d'une *liste* est rangé dans une case numérotée, commençant par la case 0.

Les tableaux sont représentés à l'aide de crochets **\[ element0,element1,element2 \]**

```javascript
var tableauVide = [];
var plats = ["Gratin de courgettes", "Soupe de potirons", "Quiche lorraine", "Frites", "Petits pois", "Riz"];
var jours = ["lundi", "mardi", "mercredi", "jeudi", "vendredi", "samedi", "dimanche"];
var mois = ["janvier", "février", "mars", "avril", "mai", "juin", "juillet", "aout", "septembre", "octobre", "novembre", "décembre"];
```

Comme les tableaux représentent plusieurs éléments, il est plus que conseillé d'utiliser des noms de variables au pluriel.

Les tableaux proposent plusieurs fonctions/méthodes permettant de manipuler leur contenu :
```javascript
tableau.push( nouvelElement); // ajoute un élement
jours.indexOf( "jeudi"); // renvoie la position de l'item "jeudi" dans le tableau, ou -1 s'iil n'est pas dans le tableau
jours.pop( ); // supprime le dernier élement
jours.shift( ); // supprime le 1er élement
```

Un autre type de fonctions sont proposées par les tableaux.

```javascript
jours.forEach( function(item){...} );
var joursMajuscule = jours.map( function(item){return item.toUpperCase()} );
var joursde5lettres = jours.filter( function(item){return item.length == 5} );

var totalNotes = [10, 12, 15, 8].reduce( function( cumul, valeur ) { return cumul + valeur });

```

La particularité de ces fonctions est d'attendre une fonction en paramètre

[Learn RX](https://github.com/ReactiveX/learnrx) :
une approche alternative pour la manipulation de tableaux, sans utiliser de boucle.



#### Correction Memo
[Correction Memo animé](http://jsbin.com/quvasa/edit?html,console,output)