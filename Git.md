# Git

Git est un gestionnaire de version principalement utilisé en ligne de commande (CLI - Command Line Interface).
+ [:book: Git :fr:](https://git-scm.com/book/fr/v1)

+ [Bon tutos :us:](https://www.atlassian.com/git/tutorials/setting-up-a-repository/git-init)


## Configurer l'utilisateur git
Avant d'utiliser git on doit le configurer pour qu'il associe notre nom et notre mail à nos sauvegardes
```bash
$ git config --global user.name "votreNom"
$ git config --global user.email votre@mail.com
```

## Initialiser le suivi git pour un dossier local
+ ouvrez le terminal et déplacez vous jusqu'au dossier que vous souhaitez initialiser
+ initialisez

 ```bash
 $ cd chemin/dossier/
 $ git init
 ```

 ## *Status* d'un dossier
 Quels fichiers ont été créés/modifiés depuis la dernière sauvegarde

 ```bash
 $ git status
 ```

## Modification et sauvegarde

Pour créer une sauvegarde / un *commit* il faut d'abord ajouter
les fichiers ayant été modifiés, et que l'on souhaite intégrer à la sauvegarde.

```bash
$ git add fichier1.html fichier2.js
$ git add .
```
Notez que `git add .` permet de d'ajouter tous les fichiers modifiés à la sauvegarde.

Pour effectuer la sauvegarde, on utilise la commande *commit*,
en précisant que l'on souhaite ajouter une description de la sauvegarde

```bash
$ git commit -m "message de commit"
```

## Afficher l'histoire d'un dossier

```bash
$ git log
```


## Attacher un :octocat: github distant à un dossier git local

```bash
$ git remote add origin https://github.com.../projet.git
```

Pour vérifier à quel dossier distant est rattaché un projet :

```bash
$ git config --list
```

Pour supprimer l'origin de la config
```bash
$ git remote rm origin
```

## Envoyer une nouvelle version sur Github :octocat:

```bash
$ git push -u origin master
```

## Récupérer une nouvelle version depuis Github :octocat:

Si le dossier a été modifié sur github, vous devez mettre à jour votre version locale,
avant d'envoyer vos nouvelles modifications.

```bash
$ git pull origin master
```
Cette commande permet de récupérer les dernières modifications enregistrées sur github
et qui n'avaient pas été importées dans votre dossier locale.

Par défaut Git arrive à gérer la fusion des modifications,
mais il arrive que des conflits apparaissent. Dans ces cas, Git nous donne la possibilité
de choisir quelles modifications garder, entre celle définies dans l'origin distant et celles
 de notre version locale.

## Importer un dossier depuis github :octocat:

```bash
$ git clone https://github.com/.../nomProjet.git
```


## Corriger une fausse manip

**Ré-écrire la description du dernier commit**

```bash
git commit --amend
```
On entre ensuite dans l'éditeur par défaut du terminal ( vim ou nano ) pour éditer le fichier.

Modifier le message, sauvegardez et quittez
**nano** :
+ éditez, puis ctrl X ,
+ puis Y pour valider,
+ puis Entrée

**vim** :
+ i pour entrer en mode insertion (edition),
+ esc(échap) pour en sortir.
+ :wq pour enregistrer et quitter

**Supprimer un fichier de la prochaine sauvegarde**

```bash
$ git rm --cached fichierACommitPlusTard.js
```

## Branches

La branche principale s'appelle **master**. Il est possible, et utile de créer de nouvelle branches.
Un nouvelle branche permet d'expérimenter différentes solutions sans altérer l'état "principal" du projet.

Git permet de facilement passer d'une branche à une autre, et même de les faire évoluer en parallèle.

 ```bash
$ git branch nomDeMaBranche
$ git checkout nomDeMaBranche
 ```

 ou version courte en ajoutant `-b` à la commande `checkout`:

```bash
$ git checkout -b nomDeMaBranche
```

Pour revenir à la branche master et merger ( fusionner ) la nouvelle branche avec master
```bash
$ git checkout master
$ git merge nomDeMaBranche
```

Pour supprimer la branche fusionnée

```bash
$ git branch -d nomDeMaBranche
```

[ :memo: Plus d'infos sur les branches](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)