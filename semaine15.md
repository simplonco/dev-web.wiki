# Semaine 15

## Objectifs
+ MySQL : conception de base de données
+ PHP POO

## J1

Questionnaire S14

### Conception de Bases de données relationnelles

**Clés primaires**

[Clés primaire et étrangères - OC](https://openclassrooms.com/courses/administrez-vos-bases-de-donnees-avec-mysql/cles-primaires-et-etrangeres)

#### Normalisation
- 1ère forme normale
  + éliminer les répétitions
  + créer une table pour chaque entité distincte
  + définir un chp d'identification unique pour chaque table ( clé primaire )

- 2nde forme normale
  + créer des tables distinctes pour les données utilisées plusieurs fois
  + définir des clés étrangères entre ces différentes tables

### Relations entre objets
- one to one
- one to many : 1 utilisateur est seul propriétaire de plusieurs tâches
- many to many : plusieurs utilisateurs sont proprio de plusieurs tâches

**Exemple Todo app**
  + des tables pour chaque jeu de données pouvant être utilisés à plusieurs reprises
  + créer une clé étrangère entre les tables dépendantes

+ tâches ( task ) : id, titre, etat, description, date_creation, date_completion,...

Est ce que tout le monde peut voir / editer la tâche ? A qui appartient elle ?

+ users : id, mail, nom, password, date_inscription, last_visit

  + si une tâche ne peut appartenir qu'à un user : on pourrait éventuellement ajouter une colonne user_id
  + si on veut prévoir l'éventualité de plusieurs users par tâches » une table de liaison user_task{id_user, id_task}

**Plus loin**

+ projet : id, nom, description...
+ categorie...

» tables de liaisons
+ users_project

[Principes de base de la normalisation des bases de données](https://support.microsoft.com/fr-fr/kb/283878)

#### Jointures

![jointures](https://openclassrooms.com/courses/administrez-vos-bases-de-donnees-avec-mysql/cles-primaires-et-etrangeres)

[Jointures](https://openclassrooms.com/courses/administrez-vos-bases-de-donnees-avec-mysql/jointures-1)



## Annexes

+ Web documentaires

[Webdocumentaires, webreportages et webfictions d’Arte](http://www.arte.tv/sites/webdocs/)

[Exemples de webdoc](http://www.blogduwebdesign.com/web-documentaires/les-web-documentaires-10-exemples-de-qualite-a-decouvrir/898)
