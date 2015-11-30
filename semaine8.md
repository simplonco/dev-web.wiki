# Semaine 8

Objectifs :
+ RWD, Bootstrap, Foundation
+ JS : Objets
+ Git : Fork / Collaborate

## J1

**[Questionnaire semaine 7](http://goo.gl/forms/yzDyd0az43)**


#### Exercice RWD : Galerie photos

Reproduire cette maquette de galerie photo.

**[Largeur supérieure à 1024px](https://www.evernote.com/l/AAFBVRlrJAFKnaO3PtfJ8bo_EnalLku_5LUB/image.png)**

![big](https://www.evernote.com/l/AAFBVRlrJAFKnaO3PtfJ8bo_EnalLku_5LUB/image.png)

**[Largeur supérieure à 600px et inférieure ou égale à 1024px](https://www.evernote.com/l/AAFPgSRuDbNLx4Zaz1uAQD7oOFLix-m7SBYB/image.png)**

![big](https://www.evernote.com/l/AAFPgSRuDbNLx4Zaz1uAQD7oOFLix-m7SBYB/image.png)

**[Largeur inférieure à 600px](https://www.evernote.com/l/AAEGOQ6hoxNJwoIBLo9AuroWACd45SvurIQB/image.png)**

![big](https://www.evernote.com/l/AAEGOQ6hoxNJwoIBLo9AuroWACd45SvurIQB/image.png)

:bulb: Rappels utiles :

**:triangular_ruler: Unités de mesures en CSS**

[:memo: Les unités de mesure CSS :fr:](http://www.w3.org/Style/Examples/007/units.fr.html)

[ 7 nouvelles unités : em, rem, vw vh,vmin vmax...](http://webdesign.tutsplus.com/articles/7-css-units-you-might-not-know-about--cms-22573)

[:memo: quelle unité de mesure choisir :us:](http://thenewcode.com/775/Which-CSS-Measurements-To-Use-When)

#### JS : Les objets

Les Object permettent de créer des *entités* possédant des propriétés nommées.
Chaque propriété peut contenir n'importe quelle sorte de données ( chaines de caractères, nombres, tableaux, object ...).

```javascript
var utilisateur = { nom:"Dupont", prenom:"Luc" };
console.log( utilisateur.nom );
console.log( utilisateur.prenom );

utilisateur.nom = "Martin";
console.log( utilisateur.nom );
```

Pour accéder à une propriété d'objet

```javascript
utilisateur.nom
// ou
utilisateur["nom"]
```

Pour parcourir toutes les propriétés d'un Object on peut utiliser une variante de la boucle **for** :
```javascript

for( var propriete in utilisateur){
	console.log( propriete + ' : ' + utilisateur[proprieté]);
}

```


## Annexes

#### Dev
[Quelques outils / bonnes pratiques pour le front-end](http://www.alsacreations.com/tuto/lire/1683-guide-ultime-pour-accelerer-son-developpement-frontend.html)

#### Entreprenariat

**37 Signals/ BaseCamp / Bootstraped startup**

:tv: [Unlearn your MBA - David Heinemeier-Hansson](https://www.youtube.com/watch?v=MlhAkNWC1qo)

:tv: [A secrete for making money online - David Heinemeier-Hansson](https://www.youtube.com/watch?v=0CDXJ6bMkMY&index=1&list=PLGUdxvommyXEs3sXclqdaxPmTHWla0LeH)

:tv: [Basecamp, Bootstraping , startups... - Jason Fried](https://www.youtube.com/watch?v=UZGS_IOPZpk)

:tv: [Basecamp, Bootstraping , startups... - Jason Fried](https://www.youtube.com/watch?v=AmvvGDfPE1U)

[Getting Real](https://gettingreal.37signals.com)

[Re-work](https://37signals.com/rework/)


**:fire: Lean Startup**

:tv: [Lean Startup intro - Eric Ries](https://www.youtube.com/watch?v=fEvKo90qBns)

[How to build a startup - Steve Blank - Free MOOC](https://www.udacity.com/course/how-to-build-a-startup--ep245)
