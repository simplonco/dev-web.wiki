# Semaine 3

## Objectifs
+ HTML : HTML5 et sémantique, élements formulaires
+ CSS : sélecteurs avancés & CSS3
+ Git : collaboration

# J1

[Questionnaire Prog. JS](http://goo.gl/forms/Gm5TB9EMbo)

#### Correction JS

**Fizzbuzz**

**Moyenne**
[correction](https://gist.github.com/anonymous/f958b7b9d32b877175a5)

**Login password avec tableaux** (à préparer pour mercredi)

**Login password avec tableaux + proposition de s'inscrire si mail inconnu**
+ Si le mail saisi par l'utilisateur n'est pas connu, le programme lui propose de s'inscrire.
+ si l'utilisateur accepte, le programme stocke le nouveau mail, demande un mot de passe et le stocke aussi

#### sites d'entrainement JS
+ [code academy](https://www.codecademy.com/fr/tracks/javascript)
+ [khan academy](https://fr.khanacademy.org/computing/computer-programming/programming) (jusqu'au chapitre 'objets')
+ [code combat](http://codecombat.com)

#### HTML


```html
<!DOCTYPE HTML>
<html>

<head>
        <title>Titre principal de la page</title>
        <meta charset="utf-8">
        <meta name="description" content="165c. uniques">
</head>

<body>
    <div id="page">
    <!-- DIV : Aucun sens sémantique - zone -->

        <header><!-- Entête de la zone considérée --></header>
        <nav><!-- Nav. principale de la page -> site --></nav>
        <aside><!-- Les à-cotés de la page --></aside>
        <article><!-- Contenu textuel de la page --></article>
        <footer><!-- Pied-de-page de la page -> site --></footer>

    </div>
</body>
</html>
```

[Principales balises HTML5 -PDF :fr:](https://www.vectorskin.com/wp-content/uploads/2010/09/structure_HTML5.pdf)

#### CSS

# Ajouter des styles à un document

- inline
```html
<a href="" style="color:red;" />
```

- intégré ( embedded )

```html
<style type="text/css">
a{
background-color:grey; color:white
} </style>
```

- externe
```html
<link rel="stylesheet" type="text/css" href="styles.css"></link>
```


Intégrer une feuille de style dans une autre feuille de style

```
@import "styles.css";
 span {
     border: medium black dashed;
     padding: 10px;
 }
```

- children div div div h3
- universal *
- .class & #id
- selector:pseudo-class_selector » a:hover, a:link, a:visited
- element:first-child
- element:nth-child(2)

#### Exercices

**Journal et articles**

Créez une home page de journal avec des liens vers 2 pages d'articles
![schema-exo](https://www.evernote.com/l/AAF3aX3WP6BF4JiF6VaTrKzJwUzajxWSHi0B/image.png)


:warning: pour éviter que les marges et les padding soit ajoutés à la largeur width d'un bloc

```html
/* annule le sizing des */
html {
  box-sizing: border-box;
}
*, *:before, *:after {
  box-sizing: inherit;
}
```

#### CSS auto-découverte

+ selector, selector » union
+ selector selector » descendant
+ selector > selector » immediate descendant

+ ::first-line
+ ::first-letter

+ :before
+ :after

+ :first-child
+ :last-child
+ :nth-child(n)
+ :nth-last-child(n)

#### CSS extras

[Entrainement sélecteurs CSS](CSS Dinner)

[Bonnes pratiques CSS](http://openweb.eu.org/articles/grands-principes-de-construction-moderne-de-css)


## Annexes de la semaine

#### Scratch :cat:
+ [Scratch](https://scratch.mit.edu) : initiation ludique à la programmation
+ [Scratch : mode d'emploi](http://www.rxlabz.com/simplon/scratch/ScratchNotes1.pdf)


#### Git suite

+ Récupération d'un dossier depuis Github
+ création d'une branche locale
```bash
git clone https://....
git branch mesChangements
git checkout mesChangements
git commit -m "des changements..."
git commit -m "encore des changements..."
```

[:book: Contribution à un projet](https://git-scm.com/book/fr/v1/Git-distribué-Contribution-à-un-projet)

[Hello Github](https://guides.github.com/activities/hello-world/)
