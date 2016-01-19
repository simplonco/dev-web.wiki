# Semaine 14

## Objectifs :
- Challenge inter-simplon
- PHP / MySQL :
	- conception base de données
	- sessions
	- sécurité de base

## J1

[Questionnaire Semaine 13](http://goo.gl/forms/JLFrmZzB8C)

## J2

#### Défi Crypto

Sachant que Dede vaut Nono,

Que vaut **Sx Myno Go Dbecd** ?

Écrivez le programme de chiffrement et déchiffrement.

#### PHP

+ **Sauvegarde de mot de passe**

PHP et MySQL proposent des fonctions de [hashage](https://fr.wikipedia.org/wiki/Fonction_de_hachage) permettant de "crypter" les mots de passe
 afin de les rendre illisibles.

ex: SHA('SECRET') = 3c3b274d119ff5a5ec6c1e215c1cb794d9973ac1

**MySQL**

+ insertion
```sql
INSERT INTO users(`mail`,`password`) VALUES ( 'toto@gmail.com', SHA('SECRET'));
```

+ récupération
```sql
SELECT * FROM users WHERE `password`=SHA('SECRET')
```

**PHP**

```php
$code = sha1('SECRET');
```

#### Les Sessions

Les sessions permettent de stocker sur le serveur, des variables associées à un utilisateur.
Ces données sont temporaires, et les sessions et leur données sont détruites à la fermeture du navigateur.


```php
<?php
	session_start();
	if( ! $_SESSION['compteur'] )
		$_SESSION['compteur'] = 0;
	else
		$_SESSION['compteur'] += 1;
	echo "Nombre de vues : ".$_SESSION['compteur'];
?>
<a href="destroy_sessions.php">Effacer</a>
```

[Exemple 1](https://github.com/Simplon-lyon/dev-web/blob/master/php/sessions/sessions.php)

[Exemple 2](https://github.com/Simplon-lyon/dev-web/blob/master/php/sessions/sessions_v2.php)

Typiquement, les sessions sont utilisées pour garder des informations d'identification.
 Une fois l'identification effectuée, le serveur associe des informations, des variables de sessions,
 à l'utilisateur. Ces variables de sessions $_SESSION seront accessibles par tous les scripts PHP,
 et permettront par exemple de savoir si l'utilisateur qui ouvre une page est bien autorisée à le faire.


```php
<?php
	if( !$_SESSION['identifiant']   ){
		// l'utilisateur n'est pas identifié » affichage du formulaire de login
		include('login.php');
	} else if (!$_SESSION['role'] < 3){
		echo "Vous n'avez pas les droits permettant d'accèder à cette page";
	}
// ...
```

+ Destruction de session

```php
session_unset(); // efface les var de session
session_destroy(); // détruit la session
```

[Les sessions ( et les cookies ) sur OC](https://openclassrooms.com/courses/concevez-votre-site-web-avec-php-et-mysql/variables-superglobales-sessions-et-cookies)
[Les sessions sur PHP facile](http://www.lephpfacile.com/cours/18-les-sessions)


## Monter

## Annexes

+ [Le PHP Facile](http://www.lephpfacile.com/cours/)

+ [:movie: Intro à la cryptographie](https://www.youtube.com/watch?v=g8RmT-CwTMo)

+ [Plus loin avec la sauvegarde sécurisée de mot de passe](https://alias.io/2010/01/store-passwords-safely-with-php-and-mysql/)