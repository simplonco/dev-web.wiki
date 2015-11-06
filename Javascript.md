# Introduction au Javascript

[ Repl.it : Bac à sable JS](http://repl.it)

+ nombres
+ opérations mathématiques + / - *
+ chaines de caractères String [:book: :fr: Référence MDN ](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/String)
+ condition » [exemple](https://gist.github.com/rxlabz/3573e6790778df5eeb02)

+ Exercice : le programme demande la couleur du cheval blanc d'Henri 4, puis combien y a-t-il de 7 nains ?
» [correction JSBin](http://jsbin.com/sikupuwoko/1/edit?js)

» [correction repl.it](https://gist.github.com/rxlabz/5a075775239fe0272d6e)

![Schema Henri IV](https://www.evernote.com/l/AAE_ew09fhxGjYCEqfiYZk1Y3RLeuGivHWoB/image.png)

#### Exercices
Calculatrice : le programme demande :
+ de choisir une opération (+ / - * ) ,
+ un 1er chiffre
+ un second chiffre
+ Le programme affiche ensuite le résultat de l'opération

**Exercice Dessiner c'est gagner**

[Ardoise magique](http://rxlabz.com/simplon/ardoise/index.html)

Les conditions
+ booléen : true false
+ égalité === en JS il est prudent d'utiliser systèmatiquement le strictement égal ===
```javascript
console.log();
```
+ inégalité !==
+ comparaisons > >= < <=
+ Opérateurs logiques
	+ ET && `(age > 18) && (age < 65)` » si age
	+ OU ||`(age < 18) || (age > 65)`
+ [typeof](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Opérateurs/L_opérateur_typeof)
il arrive parfois d'avoir besoin de vérifier si une variable contient un texte un nombre, ou autre chose encore.
```javascript
if( typeof uneVariable === "string" ){
	// instructions executées si uneVariable contient bien un texte
} else if( typeof uneVariable === "number" ){
	// instructions executées si uneVariable contient bien un nombre
}
```

+ :warning: Attention aux conversions Texte-Nombre
	+ [Référence Number - MDN](https://developer.mozilla.org/fr-FR/docs/Web/JavaScript/Reference/Global_Objects/Number)
	+ [NaN » Not A Number](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/NaN) [isNaN](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/isNaN)

[Exemples](http://jsbin.com/cugice/edit?js,console)

**Exercice Devine un chiffre**

Le programme demande de deviner un chiffre entre 0 et 9 en 2 tentatives.
[Correction](https://gist.github.com/rxlabz/b673abaee282b66edfa6)

**Exercice Calculette J2**

[Correction](https://gist.github.com/rxlabz/9c76a3ddbbdb0b9df3c3)

**Exercice login / password**

+ Demander l'identifiant puis le mot de passe
+ vérifier que :
	+ l'identifiant saisi a plus de 4 caractères
	+ l'identifiant contient un @
	+ l'identifiant est "lea@gmail.com" et son mot de passe "12345"

[correction](https://gist.github.com/rxlabz/1508411d9a7a2936b684)

**Exercice calcul mental**

+ le programme tire au hasard une opération ( + * - ) et deux chiffres
+ le programme demande le résultat de l'opération à l'utilisateur » ex : "combien font 4 * 7"
+ affiche si la réponse est juste ou fausse


#### Tableaux

+ Créer un tableau
```html
var tableauVide = [];
var tableauDePrenoms = ["Paul", "Jack", "Bob", "Toto"];
var tableauDeNombres = [1 , 15 , 16 , 18, 21 ];
var tableauDeTrucs = ["Jack", true, 0.2, false, 1];
```
+ Longueur d'un tableau
```html
console.log( "nombres de prenoms " + tableauDePrenoms.length);
```

+ Parcourir un tableau
 ```html
console.log( tableauDePrenoms[0] );

console.log( tableauDePrenoms[3] );

console.log( tableauDePrenoms[tableauDePrenoms.length - 1] );
 ```
+ Ajouter
```html
tableauDePrenoms.push("Lili");
```

+ supprimer
```html
tableauDePrenoms.splice( 2,1); // efface le troisième objets
```
[Exemple](http://jsbin.com/jofiju/edit?js,console)

[:book: Référence Array - MDN](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/Array)

**Fonctions**

Une fonction est une liste d'instructions
```javascript
function ditBonjour(){
	console.log( "bonjour" );
}
```

+ paramétres

```javascript
function addition(valeur1 , valeur2){
	var resultat = valeur1 + valeur2;
	console.log('resultat : ' + resultat );
}
```
[Exemples de fonctions - JSBin](http://jsbin.com/fujida/1/edit?js,console)

#### Fonctions javascript utiles
**alert( message )**  permet d'afficher une petite fenêtre avec un message

**prompt( message )** permet d'afficher une petite fenêtre avec un message et une zone de réponse

**console.log( message )** permet d'afficher un texte dans la console du navigateur
» message que se laisse le développeur  en phase de développement pour obtenir des informations sur le déroulement du programme

#### Exercice
Reprendre l'exercice login/password en acceptant cette fois plusieurs paires mail/mdp et en donnant 4 essais à l'utilisateur.

Exemple » identifications valides : toto@gmail.com / 12345 ou titi@gmail.com / 54321 ...


+ switch / case
```javascript
switch(langue){
	case 'fr':
	console.log('merci');
	break;

	case 'en':
	console.log('thanks');
	break;

	case 'es':
	console.log('gracias');
	break;

	case 'it':
	console.log('grazie');
	break;

	default:
	console.log('merci');
	break;
}
```
[Exemple switch](http://jsbin.com/gequbu/1/edit?js,console)

**Boucles**

+ while : tant que ... instructions
``` javascript
var compteur = 0;

while( compteur < 5 ){
	console.log("compteur " + compteur);
	compteur++;
}
```

+ boucle for incrémentral
``` javascript
for(var i = 0; i < 5 ; i++){
	console.log( i )
}
```

[Exemple boucles](http://jsbin.com/racucu/2/edit?js,console)

**Exercice Fizzbuzz**
le programme écrit les nombres entre 0 et 100.
+ Pour chaque multiple de 5 il écrit "buzz"
+ Pour chaque multiple de 7 il écrit "fizz"
+ Pour chaque multiple de 5 et 7 il écrit "fizzbuzz"

Vous pouvez essayer d'utiliser le modulo %

[correction](http://jsbin.com/quvaci/2/edit?js,output)


**Exercice calcul moyenne**

Un programme demande de saisir 10 notes ( une par une et de 0 à 20 ) et affiche la moyenne à la fin

[correction](https://gist.github.com/anonymous/f958b7b9d32b877175a5)

#### HTML/CSS/JS

[Exemple JS dans une page HTML](http://jsbin.com/jigaxe/1/edit?html,output)

#### Récupération des données d'un formulaire en javascript

```javascript
var form = document.getElementbyId("monFormulaire");
console.log("nom " + form.nom.value);
```

#### Exercice login/password avec un formulaire HTML
Créez un formulaire contenant 2 champs :
+ identifiant
+ mot de passe

( données attendues : toto@gmail.com / 12345 )

Affichez, dans la console navigateur ou dans la page, 'Bienvenue" ou "Erreur" en fonction des données saisies

#### Défis

**Modérateur**

![moderateur-img](https://www.evernote.com/l/AAHESRlpdc1LOJpm0Q50g5N0-H68u_9dy44B/image.png)

Le programme supprime les smileys d'un texte saisi

[ » Code de base](http://jsbin.com/rayuvohidi/1/edit?html,js,output)

Quand l'utilisateur appuie sur "Modérer" tout texte saisi dans la textArea
apparait dans la #result-box avec chaque smiley remplaçé par un '--'

**calculatrice HTML/JS**

Version avec interface graphique ( button html )

![screen calculette](https://www.evernote.com/l/AAEAS5tq6IxCMoGKxWWkYUUoxeye6qLZ_C8B/image.png)

» permet des opérations à deux termes / facteurs : 5 + 4 , 11 * 57, 134 / 12...

# :books: Bibliographie
[:book: :fr: Eloquent Javascript](http://fr.eloquentjavascript.net) Le Javascript de a à z

[WTFJS :us: ](http://wtfjs.com) un comportement parfois "étrange"...