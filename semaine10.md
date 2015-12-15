# Semaine 10

## Objectif :
- fin du projet exploration
- Webdesign / UIDesign / Ergonomie

## J1

[Questionnaire Formation](http://goo.gl/forms/Hv4wluHXX6)

**Projet Exploration**

** Début des entretiens individuels**


## J2

#### Installation live-server

installation node
```bash
sudo apt-get install npm
sudo npm install node
sudo apt-get install nodejs-legacy
sudo npm install live-server -g
```

#### AJAX

```javascript
function traiteResultat(){
	console.log("resultat", this.responseText);
	var data = JSON.parse(this.responseText);
	console.log('Nom 0', data.participants[0].nom);
}

var requete = new XMLHttpRequest();
requete.onload = traiteResultat;

requete.open("get", "users.txt", true);
requete.send();
```

```javascript
{
	"participants":[
		{
			"id":1,
			"nom":"Durant",
			"prenom":"Lea"
		},
		{
			"id":2,
			"nom":"Dupond",
			"prenom":"Joe"
		},
		{
			"id":3,
			"nom":"Martin",
			"prenom":"Jean"
		}
	]
}
```

**Ancienne méthode IE9& -**
[ cf Ajax - OpenClassRoom ](https://openclassrooms.com/courses/dynamisez-vos-sites-web-avec-javascript/xmlhttprequest-1)

```javascript
function onLoadingState(event){
	console.log('data');
	if (requete.readyState === requete.DONE && requete.status === 200) {
		console.log('resultat', requete.responseText);
		var data = JSON.parse(requete.responseText);
		console.log('Nom 0', data.participants[0].nom);
	}
}

var requete = new XMLHttpRequest();
requete.addEventListener('readystatechange', onLoadingState );

requete.open("get", "users.txt", true);
requete.send();
```

#### Fetch





#### Exercice Diaporama POO


## Principes de (Web)design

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

[Accessibilité checklist 1](https://checklists.opquast.com/fr/accessibility-first-step/)

[Accessibilité checklist 2](https://checklists.opquast.com/fr/accessibility-second-step/)