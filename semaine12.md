# Semaine 12

## Objectifs
+ Introduction à PHP et MySQL

## J1

+ Rappels

### Développement Back-end

+ Rappel : Fonctionnement Internet : Client / Serveur

+ Introduction PHP
  + Personal Home Page » PHP : Hypertext Preprocessor
  + langage serveur interpreté
  + exemple
  + http://phpepl.herokuapp.com

+ [LAMP : Linux Apache Mysql PHP](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-14-04)
  + Linux
  + Apache

+ installation (L)AMP

### exercice
créez une page login.html contenant :
- un champ login
- un champ password
- un bouton "login"

Au clic sur le bouton login, via ajax, la page envoie les variables login et password à un fichier login.php

Pour passer les 2 variables login et password au fichier PHP, en mode 'get' :
`login.php?login=toto&password=toto`


+ si le login/password est correct : login.php renvoie 'ok' » le formulaire est masqué et la page login.html affiche "Bienvenue"

+ sinon login.php renvoie 'error' »  la page login.html affiche "Erreur" au dessus du formulaire