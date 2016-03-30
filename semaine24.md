# Semaine 24

Objectifs :
- Back
  - Symfony
  - PHPUnit
- Front : consolidation

## J1

**Rappels**

+ [Composer](composer)

### <a href="https://phpunit.de" target="_blank">PHP_Unit</a>

```bash
$ composer global require phpunit/phpunit
```

+ <a href="https://phpunit.de/manual/current/en/writing-tests-for-phpunit.html" target="_blank">Tests avec PHP Unit</a>

### [Symfony3](http://symfony.com)

- <a href="http://symfony.com/download" target="_blank">installation</a>
  - <a href="https://github.com/symfony/symfony-installer" target="_blank">Symfony installer</a>

```bash
$ symfony new mon_projet
$ cd mon_projet
$ php bin/console server:run
```
Ouvrir <a href="https://localhost" target="_blank">localhost:8000</a>

**projet demo**

```bash
$ symfony demo
$ cd symfony_demo
$ php app/console server:run
```

#### POO

Une des raisons d'être de la POO est d'offrif un ensemble d'outils et de concepts,
pour organiser du code de manière à le faire évoluer rapidement et sans risque.

## J2
**Back-end**
- Symfony :
  - <a href="http://symfony.com/doc/current/quick_tour/the_big_picture.html" target="_blank">quick tour </a>(Big picture, View, Controllers, Architecture)
  - parcourez les contrôleurs et les vues du projet symfony_demo,
  - essayez d’appliquer ce que vous comprenez dans un nouveau projet : modifier la page d’index par défaut, ajouter un lien vers une autre page, créer le contrôleur et la vue twig de cette nouvelle page… au mieux essayez de refaire un (bout de) projet php existant avec Symfony
- mettre à jour votre compte Github, au minimum :
  - fichier README avec lien vers demo et cours descriptif des sujets étudiés dans le projet

**Front-end** : <a href="http://opquast.com/fr/" target="_blank">Opquast</a>

### Annexes

+ <a href="http://exercism.io/" target="_blank">Exercism.io</a> Exercice pour test unitaires JS/PHP/....
  + <a href="http://exercism.io/cli" target="_blank">CLI</a>

+ [PHP Pandas](http://daylerees.com/php-pandas/)
+ [PHP the right way](http://www.phptherightway.com)

+ [:book: Laravel 4](http://daylerees.com/codebright/)


