# Semaine 6

Objectifs :
+ consolidation JS ( DOM )
+ Intro au responsive
+ Intro à Bootstrap

[Questionnaire semaine 5](http://goo.gl/forms/Gu310ab0n9)

[Questionnaire Simplon](https://docs.google.com/forms/d/1ium7o3SnHUIqAIXNuHJ4fal9WVgBcdlDhParrIPCrm4/viewform)

## J1

#### JS : Rappels

- **Object**
=> correction exercice pré-remplissage formulaire
- **Fonctions** : paramètres et renvoi
- **DOM** : manipulation de HTML avec JS : modification , création

#### Point projet Exploration / Restitution
Rendu le 16/12 => Atelier 21, 22, 23 décembre


# J2

## Exercice DOM/JS - sélection pays/capitale

=> [Base](http://jsbin.com/miyiwi/1/edit?html,output)
=> [Correction](http://jsbin.com/maxodo/edit?html,output)

## Intro Responsive Web Design

#### media queries

les medias queries permettent de définir des feuilles ou des régles CSS en fonctions de caractéristiques du navigateur, et du device
utilisé pour affiché une page html

```html

<!-- feuille de style pour écran ( ordinateur, tablettes, mobiles )-->
<link rel="stylesheet" href="styles.css" media="screen"/>

<!-- feuille de style pour impression-->
<link rel="stylesheet" href="impression.css" media="print"/>

<!-- feuille de style pour écran ( ordinateur, tablettes )-->
<link rel="stylesheet" href="styles_bigscreen.css" media="screen and (min-width:800px)"/>

<!-- feuille de style pour écran ( ordinateur, tablettes )-->
<link rel="stylesheet" href="styles_smallscreen.css" media="screen and (max-width:800px)"/>

```

Dans les feuilles de styles, certaines règles peuvent n'être appliquées que dans certaines conditions

La syntaxe est :

@media [logic] mediaType [and (condition) [and...]]

où logic = *only* || *not*, et [mediaType](https://developer.mozilla.org/fr/docs/Web/CSS/Media_queries) = screen || print || tv || ..

**Exemples**

@media screen and (condition)

@media only screen and (condition1) and( condition2 )

@media not print and (condition1)

```css

body{
	font-size:1.2em;
}

@media screen and (min-width:1024px){
	body{
		font-size:1.5em;
	}
}

@media screen and (min-width:800px){
	body{
		font-size:2em;
	}
}

```

**Les différents critères de condition**:
+ min-width, max-width, min-height, max-height
+ device-width, device-height
+ orientation
+ aspect-ratio, device-aspect-ratio
+ device-pixel-ratio
+ resolution

[Exemple - Responsive layout](http://jsbin.com/fawiko/1/edit?html,output)

[Media queries @alsacreations :fr:](http://www.alsacreations.com/article/lire/930-css3-media-queries.html)

[Media queries @open-classroom :fr:](http://www.alsacreations.com/article/lire/930-css3-media-queries.html)

[Responsive design :us:](http://learn.shayhowe.com/advanced-html-css/responsive-web-design/) => bien détaillé

[Common RWD techniques :us:](http://www.sitepoint.com/common-techniques-in-responsive-web-design/) avec de bonnes illustrations

[MDN media queries :fr: ](https://developer.mozilla.org/fr/docs/Web/CSS/Media_queries) : liste de medias features expliquées

## J3

**Pratique HTML / RWD**

Reprenez les maquettes HTML réalisées durant les 1ères semaines (
[maquette 4 colonnes](http://ironsummitmedia.github.io/startbootstrap-4-col-portfolio/) ,
[maquette 1 colonnes](http://ironsummitmedia.github.io/startbootstrap-1-col-portfolio/) ,
[Site basique](http://ironsummitmedia.github.io/startbootstrap-small-business/) et Airbnb) et essayez de les rendre plus "responsive".

#### Pratique JS**
** Exercice DOM/JS - pays/capitale v2**
Cette fois ce ne sont pas les élements de la liste qui sont cliquables,
mais 2 boutons *suivant* et *précédent*, qui permettent de faire défiler les différents pays. cf. [base](http://jsbin.com/kefava/edit?html,js,output)
A l'ouverture de la page, le 1er élement de la liste doit être 'selected' et affiché dans la zone détail.

## Annexes

**[Luke Wroblewsi - UX Expert]**(http://www.lukew.com)

:tv: Conférence [part1](https://www.youtube.com/watch?v=ZhnN1CdwvTs) [part2](https://www.youtube.com/watch?v=br_szl80J1M)

[:tv: Série de mini vidéos pour Intel](https://www.youtube.com/watch?v=xAKnPtbfNfY&list=PLg-UKERBljNy2Yem3RJkYL1V70dpzkysC)
