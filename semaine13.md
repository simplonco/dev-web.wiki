# Semaine 13

## Objectifs :

+ PHP / MySQL
+ Ajax
+ Exploration :
  + Upgrade : Google Analytics


## J1

[Questionnaire semaine 12](http://goo.gl/forms/CdwbXiIjHd) » [Résultats](https://docs.google.com/forms/d/1FkL8u16r3sIs8EyaCWbaHMUwdtxyd4Nl1Hi4NcKyr7M/viewanalytics?usp=form_confirm)

## Formulaire PHP


```html

<form action="ajout.php" method="get">
	<input type="text" name="prenom">
	<input type="text" name="nom">
	<input type="text" name="nom">
	<input type="text" name="nom">
	<button>Ajouter</button>
</form>

```

Côté PHP, le traitement peut se faire une fois les variables récupérer via $_GET

```PHP
if( isset($_GET['nom']) && isset($_GET['prenom'])){
	$connexion = mysqli_connect('localhost', 'root','secret') or die('Erreur de connexion BDD');
	$requete = "INSERT INTO auteurs(`id`,`nom`,`prenom`,`mail`) ";
	$resultat = mysqli_query($connexion, $requete) or die ('Erreur de requête BDD');
	echo $requete === true ? 'Le nouvel auteur a bien été ajouté' : 'Oooops :(';
} else {
	echo 'Données invalides';
}
```

Par défaut, les boutons d'un formulaire déclenchent l'ouverture de la page 'action' du formulaire,
c'est sur cette page que le traitement des données saisies dans le formulaire

#### Méthodes : GET ou POST

Jusqu'à présent on a utilisé la méthode 'get' pour l'envoi de données : les paramètres sont passées dans l'url.
C'est la méthode la plus simple pour comprendre l'envoi de données, mais elle a plusieurs limite :
- ce n'est pas très secure
- il y a un nombre limité de caractères  ( 512 caractères par défaut en PHP )

L'autre méthode 'post', n'affiche pas les données dans l'url et n'a pas les mêmes limites de taille.

[:book: W3C - POST ou GET ?](http://www.w3.org/2001/tag/doc/whenToUseGet.html#checklist)

## J2

+ Correction Login basique
+ Correction Login Ajax

### Conception MYSQL

#### ISAM / InnoDB
Il est possibles de lier des champs de certaines tables

#### index
Lorsque vous créez une table, il est conseillé, afin d'optimiser les recherches dans la table, de définir des index.
En gros, tous les champs qui pourront servir de critère "WHERE", devraient en principe être déclarés comme index de la table.

[:memo Créer des index MYSQL - OC](https://openclassrooms.com/courses/administrez-vos-bases-de-donnees-avec-mysql/index-1)

#### Tables liées
+ Un à un / un à plusieurs

#### Jointures
Effectuer des requêtes de sélection dans plusieurs tables en même temps.

## Annexes

#### [Raccourci Vim](assets/vim.jpg)
**Navigation**
+ U annuler
+ 0 début de ligne / $ fin de ligne
+ b début du mot / e fin du mot
+ w mot suivant
+ 1G début de fichier / G fin de fichier

+ H haut de l'écran / M milieu de l'écran / L bas de l'écran

+ :d supprime la ligne
+ C supprimer la ligne et passer en mode Insertion

**Chercher**
+ /chaine recherche la chaine *en avant*
+ ?chaine recherche la chaine *en avant*
+ n prochaine occurence
+ N recherche : occurence précedente

+ * prochaine occurence du mot curseur

**Rechercher remplacer**
+ :%s/recherche/remplacement/flag » recherche remplacer ds toutes les lignes
+ :s/recherche/remplacement/flag » recherche remplacer ds ligne en cours
+ flags : g remplacer tout / c demande de confirmation pour chaq remplacement

**Divers**
+ :x enregistrer et quitter
+ :q! quitter sans enregistrer

+ :r chemin/fichier injecte le contenu d'un autre fichier
