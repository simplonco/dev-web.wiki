# Semaine 18

## J1

+ Entretiens individuels

+ Exploration PHP :
  + Espace de noms
  + Traits
  + [Slim](http://www.slimframework.com), [Lumen](https://lumen.laravel.com), [Silex](http://silex.sensiolabs.org)
  + [Composer](https://getcomposer.org)


## Silex

+ [Introduction à Silex](https://openclassrooms.com/courses/premiers-pas-avec-le-framework-php-silex)
+ [Evoluer vers une architecture PHP professionnelle](https://openclassrooms.com/courses/evoluez-vers-une-architecture-php-professionnelle)

+ Exploration JS :
  + ES2015 / ES6
    + [les classes](http://putaindecode.io/fr/articles/js/es2015/classes/)
    + [var, let et const](http://putaindecode.io/fr/articles/js/es2015/const-let-var/)
    + [les fonctions fléchées](http://putaindecode.io/fr/articles/js/es2015/arrow-functions/)
    + [string templates](http://putaindecode.io/fr/articles/js/es2015/template-strings/)
π
  + [React](https://facebook.github.io/react/)

# J2

## PHP : Autoload

[Exemple](https://github.com/Simplon-lyon/dev-web/tree/master/php/autoload)

## PHP : Namespaces / Espaces de noms

Les namespaces permettent d'organiser ses classes ( et aussi fonctions et constantes depuis PHP 5.6 ) en packages.
[Exemple](https://github.com/Simplon-lyon/dev-web/tree/master/php/nspaces)

## [Composer](https://getcomposer.org/doc/00-intro.md)

Composer est un gestionnaire de packages/librairies pour PHP.

#### [Installation ](https://getcomposer.org/download/)

```bash
php -r "readfile('https://getcomposer.org/installer');" > composer-setup.php
sudo php composer-setup.php --install-dir=/usr/local/bin/composer
```

#### [Utilisation](https://getcomposer.org/doc/01-basic-usage.md)

+ **composer.json** : permet de décrire les dépendances d'un projet

```json
{
  "require":{
    "monolog/monolog":"1.0.*"
  }
}
```

+ composer install : installe les dépendances
```bash
composer install
```
+ composer update

```json
{
  "require":{
    "monolog/monolog":"1.17.*"
  }
}
```

+ composer require

+ [packagist](https://packagist.org)

## J3

**Création d'un vhost**
+ création d'un dossier pour nouveau projet » ln -s ~/sites/ /var/www/dev.silix.com
  + /etc/hosts
  + /etc/apache2/sites-available » silix.conf
  + sudo a2ensite silix.conf
  + sudo service apache2 reload
  + sudo service apache2 restart
+ .htaccess

Pour autoriser la ré-écriture depuis le .htaccess
```bash
sudo a2enmode rewrite
```

```bash
sudo a2enmode rewrite
```
» var/apache2/sites-availables » AllowOverride All

+ web/index.php

**[Silex](http://silex.sensiolabs.org)**

- installation

```bash
composer require silex/silex
```


- routes
  + get('/',...)
- views / twig templates
  + [Twig](http://twig.sensiolabs.org/)
  + views
- routes
  + post('/',...)

- [Sessions](http://silex.sensiolabs.org/doc/providers/session.html)

# Annexes
**Apache**
+ [:tv: Installer serveur LAMP](https://www.grafikart.fr/formations/serveur-linux)
+ [Intro Apache](https://doc.ubuntu-fr.org/projets/ecole/apache)
+ [Apache 2 Ubuntu](https://doc.ubuntu-fr.org/apache2)
+ [VirtualHost avec apache2 / ubuntu](https://doc.ubuntu-fr.org/tutoriel/virtualhosts_avec_apache2)

+ **[Doctrine](http://docs.doctrine-project.org/en/latest/)**
