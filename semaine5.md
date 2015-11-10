# Semaine 5

## Objectifs
+ Javascript

## J1

#### JS
+ rappels : conditions, boucles, tableaux

+ ( operateur ternaire ) 
[exemples](http://jsbin.com/xuhereyucu/1/edit?js)

**exemples**

[Boucles lettres](http://jsbin.com/sezuniruwo/8/edit?js)

[pyramides #](http://jsbin.com/lazetepefo/1/edit?js,console)

[pyramides numérique](http://jsbin.com/cozoralaqu/1/edit?js,console)

[pyramides lettre](http://jsbin.com/cefegibiwi/1/edit?js,console)

[exercice : nom & mails](http://jsbin.com/cabigemiyu/edit?js)

## Fonctions et méthodes

#### Exemples

**String**
+ indexOf( elementRecherche ): renvoie la position
+ substring( positionPremierCaractere, limiteNonIncluse ): renvoie la sous chaine correspondante
+ split( char ) [exemple](http://jsbin.com/miketegiqu/edit?js)

**Array**

+ monTableau.push(items)
+ monTableau.pop()
+ monTableau.shift()
+ monTableau.unshift( elements )

#### Paramètres de fonctions

```javascript
function donneSalutation( prenom ){
	console.log( "Salut " + prenom );
}


function addition(a,b){
	console.log( "resultat " + a + b );
}

```

#### Fonctions avec valeurs renvoyées

+ function
+ function avec paramètres
+ function avec valeur renvoyée

## Object

Object permet de créer des objets possédant plusieurs propriétés nommées

```javascript
var utilisateur = { nom:"Dupont", prenom:"Luc" };
console.log( utilisateur.nom );
console.log( utilisateur.prenom );

utilisateur.nom = "Martin";
console.log( utilisateur.nom );

```

#### Exercice
Une page HTML contient un formulaire constitué de 3 champs :
- prenom
- nom
- ville

Au chargement de la page, on veut pré-remplir les champs du formulaires avec les données d'un objet JS

```javascript
var user = {
	prenom:'bob',
	nom:'Dupont',
	age:34
};

```

Le formulaire propose un bouton *Update* qui affiche dans la console l'objet avec les valeurs modifiées dans les champs du formulaire.

## J2

#### refaire anciens exercices en utilisant des fonctions, des boucles...


#### [Henri IV 2 : le retour](http://jsbin.com/fucirixiru/1/edit?js,output)
Le programme pose une question tirée aléatoirement parmi les 4 proposées.
A chaque réponse juste, le score de l'utilisateur augmente et le programme tire une autre question ( jamais 2 fois la même).
S'il se trompe, ou qu'il répond à toutes les questions,
le programme lui indique son score dans une alerte.

#### Devine un nombre entre 1 et 100
Cette fois on a autant de chances que nécessaire !


## Scope / Portée de variable

Si une variable est déclarée en dehors de toute fonction, elle est *globale*. Tous les scripts de la page peuvent y accéder.
 Si elle est déclarée dans une

## DOM / JS

**document.getElementById("elementId")** » renvoie l'objet HTML qui a l'id demandé ( unique )

[modification de styles css via js](http://jsbin.com/cepewicavi/edit?html,output)
[exemple d'animation en js](http://jsbin.com/faqudahaga/1/edit?html,output)

**document.getElementByClass("className")** »

**document.getElementByTag("elementId")**

## J3

[:movie: The zen of javascript ](https://www.youtube.com/watch?v=QHs55-5FzgA) - 26mn:us:
Conf pour une approche zen des étrangetés du JS, même des développeurs expérimentés sont surpris par le JS.

![carlton](https://33.media.tumblr.com/82a98ba71d60495ae0789aa876429f7f/tumblr_n0cpp9fflP1sia4voo1_400.gif)

## J4

#### Ajout / suppression de class

+ modifier un objet
+ ajouter un objet
+ supprimer un objet
