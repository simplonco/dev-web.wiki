# Semaine 9

#### Objectifs
+ JS orienté Objet
+ Webdesign / Ergonomie

## J1

[Questionnaire Semaine 8](http://goo.gl/forms/l4QmCmSALZ) : RWD, JS : Object & Events, Bootstrap

[Rendus maquette et liste d'utilisateurs](https://mensuel.framapad.org/p/simply-rwd0)

### JS Orienté Objet (Classe inversée)

+ [:tv: Prog. orienté Objet en JS - Grafikart :fr:](http://www.grafikart.fr/tutoriels/javascript/poo-javascript-object-466) (:watch: 25mn)
+ [:memo: Les Objets en JS - OpenClassroom:fr:](https://openclassrooms.com/courses/dynamisez-vos-sites-web-avec-javascript/les-objets-5)
+ [:book: Prog. orientée Objet - EloquentJS :fr:](http://fr.eloquentjavascript.net/chapter8.html)
+ [:memo: POO , Prototype et JS :fr:](http://sebastien-dupire.info/faire-de-la-poo-avec-javascript.html)
+ [:memo: MDN - JS Orienté Objet :fr:](https://developer.mozilla.org/fr/docs/Web/JavaScript/Introduction_à_JavaScript_orienté_objet)

##### POO exemples

**Exemple 1** :
Créez une classe Chrono avec :
+ une méthode start()
+ une méthode pause()
+ une méthode stop()
+ une propriété currentTime

**Exemple 2** :

Créez une classe Produit :
- nom
- prix

Créez une classe Panier avec :
- une méthode ajoute( produit )
- une méthode retire( produit )
- une proprieté totalHT
- une proprieté totalTTC

**Utilisation** : ajouter ce qu'il faut à ce [code de base](http://jsbin.com/botala/2/edit?js,console) pour qu'il fonctionne.

```javascript
var baguette = new Produit( 'Baguette', 0.85); // prix HT
var croissant = new Produit( 'Croissant', 0.80);

var panier = new Panier();
panier.ajoute(baguette);
panier.ajoute(croissant);

console.log(panier.totalHT);
console.log(panier.totalTTC);
```

## J2

**Visite de Alexandre Balmes [@pockystar](http://twitter.com/pockystar)**

#### Correction Galerie RWD

Correction avec Flex : Chloé : Maquette : https://github.com/simplon-chloeS/galerieresponsive
une correction sans Flex : http://jsbin.com/kifosa/edit?html,css,output

#### Correction liste utilisateurs
[Correction Model/View](http://jsbin.com/yatete/edit?html,js,outputv)

## J3

#### Documentaires

[Une contre histoire d'Internet](https://www.youtube.com/watch?v=tztUbIPb5oQ)

[Les gardiens du nouveau monde](https://www.youtube.com/watch?v=t5tBsVX5g0g)

[The story of Aaron Swartz](https://www.youtube.com/watch?v=gpvcc9C8SbM)

[Plus](docu)

## J4

#### Programmation Orientée Objet

Nous avons vu comment les Objects permettent de définir des "structures" de données,
constituées d'un ensemble de *propriétés*, des variables appartenant à l'objet lui même'.

```javascript
var article = {
	id:1249,
	titre:"Insolite : il décrit un article de blog en javascript",
	categorie:"Web",
	tags:["Javascript","Orienté Objet"],
	contenu:"Quentin Galamond s'est aperçu un jour que le contenu d'une page HTML, ses tags, pouvait être représenté sous forme d'objet javascript...",
	dataPublication:"2015-12-05",
	dataModification:"2015-12-09",
	auteur:{
		id:4,
		nom:"Diaz",
		prenom:"Joe",
		mail:"jdiaz@me.com"
	},
	commentaires:[]
};
```
Nous avons vu que ces propriétés pouvaient contenir toutes sortes de valeurs : chaines des caractères, des nombres, des tableaux, des objets,...
et **même des fonctions**.

En Javascript, les fonctions sont des objets comme les autres.

```javascript

var chrono = {
	currentTime: 0,
	start:function(){
		console.log('start...');
	},
	pause:function(){
		console.log('pause...');
	},
	stop:function(){
		console.log('stop...');
	}
}
chrono.start();
```

```javascript

var Timer = function(){
  this.currentTime = 0;
	this.start = function(){
		console.log('T.start...');
	};
};

var t = new Timer();
t.start();

var t2 = new Timer();
t2.currentTime++;
console.log('t', t.currentTime, 't2', t2.currentTime);

Timer.prototype.pause = function(){
  console.log('pause');
};

t.pause();
t2.pause();
```

### Principes de (Web)design

+ Histoire de l'Art
+ PAO / Print
+ Web
+ App

[8 universal web design principles](http://conversionxl.com/8-universal-web-design-principles-you-should-to-know/)
- [Hiérarchie visuelle](http://52weeksofux.com/post/443828775/visual-hierarchy)
- Proximité
- Similarité
- [loi de Hick](http://uxdesign.smashingmagazine.com/2012/02/23/redefining-hicks-law/)
- proportion
- loi de Fitt
- ...

[:memo: Design principles](http://www.sylvantech.com/~talin/projects/ui_design.html)

[:newspaper: In defense of eye candy](http://alistapart.com/article/indefenseofeyecandy)

##### Trends
- 1995 - 2010 : [évolution du Web Design](https://creativemarket.com/blog/2013/05/13/evolution-of-web-design)
	 - [2010](http://www.smashingmagazine.com/2010/05/web-design-trends-2010/)
- [2004-2015](http://www.templatemonster.com/infographics/web-design-trends-years-2004-2014.php)
- 2012 : Skeuomorphism
- 2013 : ~~Skeuomorphism~~ » Flat
- [2015]() : Video Background, SVG Anims
- 2016 : [Prédiction1](http://www.creativebloq.com/web-design/trends-2016-111517914)

+ [20 ans de webdesign](http://blog.hubspot.com/marketing/look-back-20-years-website-design)

##### UI Design Guidelines

- [Apple Design guidelines](https://developer.apple.com/design/)
  - [Apple iOS Human Interface Guidelines](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/)
  - [Apple OSX Human Interface Guidelines](https://developer.apple.com/library/mac/documentation/UserExperience/Conceptual/OSXHIGuidelines/)
  - [Apple watchOS Human Interface Guidelines](https://developer.apple.com/watch/human-interface-guidelines/)
  - [Apple tvOS Human Interface Guidelines](https://developer.apple.com/tvos/human-interface-guidelines/)

- [Google Material Design](https://www.google.com/design/spec/material-design/introduction.html)
	- [Google Design](https://design.google.com)

- [Microsoft : Design Universal Windows App](https://dev.windows.com/fr-fr/design)
- [Saleforce Lightning Design System](https://www.lightningdesignsystem.com) : [:newspaper: Présentation](https://medium.com/salesforce-ux/salesforce-lightning-design-system-lightning-experience-everywhere-dd15400da69#.i860zxfmh)

##### Inspiration
+ [Dribbble](https://dribbble.com) : réseau social / portfolio pour designers
+ [Behance](https://www.behance.net) : réseau social / portfolio pour designers ( racheté par Adobe )
+ [ffffound](http://ffffound.com) : flux d'images diverses

### UI, Ergonomie, UX

[:book: 52 weeks of UX ](http://52weeksofux.com/tagged/week_1)

## Annexes

[:dart: Des challenges, des tutos web :us: ](http://www.freecodecamp.com)

#### Communautés Lyon

[Lyon JS](http://lyonjs.org) / [Twitter](https://twitter.com/lyonjs)

[La cuisine du web](http://www.lacuisineduweb.com)

[IxDA](http://www.ixda-lyon.fr) / [Twitter](https://twitter.com/interactif_lyon)

[Mix-IT - 21+22/04/2016](http://www.mix-it.fr/home) / [Twitter](https://twitter.com/mixit_lyon)

#### Swift
- [Apple ouvre les sources de Swift](http://rxlabz.github.io/swift/2015/12/05/apple-open-swift-sources.html)
- [Tour d'horizon de Swift](https://developer.apple.com/library/prerelease/ios/documentation/Swift/Conceptual/Swift_Programming_Language/GuidedTour.html#//apple_ref/doc/uid/TP40014097-CH2-ID1)
- [Essayez Swift en ligne](http://swiftlang.ng.bluemix.net/)
- [Guide Swift](https://developer.apple.com/library/prerelease/ios/documentation/Swift/Conceptual/Swift_Programming_Language/TheBasics.html#//apple_ref/doc/uid/TP40014097-CH5-ID309)
