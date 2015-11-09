# Semaine 5

## Objectifs
+ Javascript

## J1

#### JS
+ rappels : conditions, boucles, tableaux

+ ( operateur ternaire )

## Fonctions et méthodes

#### Exemples

**String**
+ indexOf( elementRecherche ): renvoie la position
+ substring( positionPremierCaractere, limiteNonIncluse ): renvoie la sous chaine correspondante
+ split( char )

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

## Scope / Portée de variable

Si une variable est déclarée en dehors de toute fonction, elle est *globale*. Tous les scripts de la page peuvent y accéder.
 Si elle est déclarée dans une

## DOM / JS

**document.getElementById("elementId")**

**document.getElementByClass("className")**

**document.getElementByTag("elementId")**

+ modifier un objet : contenu, class
+ ajouter un objet
+ supprimer un objet
