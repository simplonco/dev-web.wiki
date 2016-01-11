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


## Plus loin avec MYSQL

#### index
Lorsque vous créez une table, il est conseillé, afin d'optimiser les recherches dans la table, de définir des index.
En gros, tous les champs qui pourront servir de critère "WHERE", devraient en principe être déclarés comme index de la table.

[:memo Créer des index MYSQL - OC](https://openclassrooms.com/courses/administrez-vos-bases-de-donnees-avec-mysql/index-1)


#### ISAM / InnoDB


#### Jointures

Une fois que nos informations sont stockées dans plusi
