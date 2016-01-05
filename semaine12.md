# Semaine 12

## Objectifs
+ Introduction à PHP et MySQL

## J1

### Développement Back-end

+ Rappel : Fonctionnement Internet : Client / Serveur

+ Introduction PHP
  + Personal Home Page » PHP : Hypertext Preprocessor
  + langage serveur interpreté
  + exemple
  + http://phpepl.herokuapp.com

+ [LAMP : Linux Apache Mysql PHP](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-14-04)

**Installation**
  + Apache2
  + Mysql
  + PHP5

### PHP

```php

// variables
$nom = "Dupond";
$prenom = 'Jack';
$age = 27;

// fonction
function salut( $nom ){
	echo "Hola ".$nom;
}

salut("Internet");

// tableau
$jours = ["lundi", "mardi", "mercredi", "jeudi","vendredi"];

// tableau associatif ( +-= JS Object )
$notes = [
	"Francais"=> 13,
	"SVT"=> 11,
	"EPS"=>12
];
echo $notes["SVT"];

```

### Exercices

**Accueil / Articles**
Sur une page d'accueil affichez les liens vers trois articles via une url type ``

**Identification Ajax**
créez une page login.html contenant :
- un champ login
- un champ password
- un bouton "login"

Au clic sur le bouton login, via ajax, la page envoie les variables login et password à un fichier login.php

Pour passer les 2 variables login et password au fichier PHP, en mode 'get' :
`login.php?login=toto&password=toto`

+ si le login/password est correct : login.php renvoie 'ok' » le formulaire est masqué et la page login.html affiche "Bienvenue"

+ sinon login.php renvoie 'error' »  la page login.html affiche "Erreur" au dessus du formulaire

## J2

#### Mysql

Base de données relationnelle

![exemple table](http://i.stack.imgur.com/ruxKF.png)

```bash
sudo apt-get install mysql-server php5-mysql
sudo mysql_install_db
sudo mysql_secure_installation
mysql -u root -p
```

## gestion Bases de données et tables

```mysql

SHOW DATABASES;
CREATE DATABASE test;
SHOW DATABASES;
DROP DATABASE test;
SHOW DATABASES;

CREATE DATABASE blog;

USE blog

SHOW TABLES;
CREATE TABLE users( id INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
nom VARCHAR(30),
mail VARCHAR(40),ππ
password VARCHAR(100)
);

DESCRIBE users
```

### PHPMyAdmin

```bash
sudo apt-get install phpmyadmin
```

Après installation : <a href="http://localhost/phpmyadmin" target="_blank">ouvrir phpmyadmin</a>

Si dossier non trouvé et qu'aucun *lien* vers phpmyadmin n'existe ds /var/www/html/':

```bash
sudo ln -s /usr/share/phpmyadmin /var/www/html/phpmyadmin

sudo service apache2 restart
```

[Guide d'installation](https://doc.ubuntu-fr.org/phpmyadmin)

#### Annexes

[Gestion des permissions de fichiers](https://doc.ubuntu-fr.org/permissions)