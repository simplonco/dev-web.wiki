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

#### Correction Galerie RWD
#### Correction liste utilisateurs
[Correction Model/View](http://jsbin.com/yatete/edit?html,js,outputv)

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
+ [ffffound](http://ffffound.com) : galerie d'image
+ [Dribbble](https://dribbble.com) : réseau social / portfolio pour designers
+ [Behance](https://www.behance.net) : réseau social / portfolio pour designers ( racheté par Adobe )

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
