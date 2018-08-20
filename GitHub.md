J'imagine que tu n'es pas familier avec GitHub. Le but premier du site est d'enregistrer toutes les versions de tout les fichiers d'un projet. Ça peut être du code mais ça peut être n'importe quel autre type de fichier. Ça nous permet d'avoir un endroit central pour partager le projet, s'assurer de toujours avoir les fichiers les plus récents, et faire la gestion du projet.

Les différents menus de GitHub sont:
![GitHub Toolbar](https://i.imgur.com/Y32Xwq5.png)

## Code
C'est là que tu peux voir le code et tout lesautres fichiers du projet. Par défaut, ça va te montrer les fichiers dans la version master du projet. C'est possible de voir d'autres versions du code, par exemple develop ou feat-123.

**Versions**
* master: le dernier release du projet. Ça correspond à la dernière version fonctionnelle du projet.
* develop: la version la plus récente du projet, avec les développements en cours.
* autres branches au besoin

C'est juste un convention de noms, en réalité on pourrait mettre n'importe quoi. Mais c'est plus facile de se reprérer ainsi.

## Issues
Un issue c'est un élément de travail, ça représente quelque chose à faire pour avancer le projet. Ça peut être un nouveau développement, avancer de la rechercher,réparer un bug, etc. Pour n'importe quelle tâche qu'on veut ajouter au projet, on peut créer un issue.

Un issue a deux statuts: ouvert ou fermé. Il est ouvert tant que c'est à faire, et fermé quand c'est terminé.
Chaque issue a son propre thread de discution donc c'est un bon endroit pour parler de tout ce qui est relié au issue. Chaque issue a aussi plusieurs caractérisques: on peut l'assigner à quelqu'un (le rendre responsable de réaliser la tâche à faire), lui ajouter un label (catégorie), l'ajouter à un projet, etc.

## Pull request
Un pull request c'est un élément de travail en cours avec ça propre version privée du projet. Tout ce qui est modifié dans un pull request peut être fait indépendamment du reste du projet. Lorsque la tâche est terminée et que tous les fichers sont enregistré dans le pull request, je pourrai autoriser qu'on merge le pull request dans une version publique du projet (develop).

Je pourrai t'expliquer plus en détail les pull request en même temps que le système Git, vu que c'est relié.

## Projects
C'est ici qu'on peut organiser le travail qui est à faire. Pour chaque major feature qu'on veut ajouter, on crée un projet différent. Dans le projet, on peut mettre tous les issues et tous les pull request relié à ce projet-là. Donc on peut rapidement voir où on en est rendu pour un certain feature.

Les issues et les pull requests sont organisés en colonne pour voir notre progress. Tout les issues ouverts sont dans la colonne Backlog: ce sont des choses à faire. Les pull requests sont dans les colonnes du mileu et représentent du travail en cours, commencé mais non terminé. La dernière colonne est Done, tout ce qui est fini ce retrouve là-dedans. Quand tout les éléments sont à Done, on a complètement fini le feature!

On peut toujours jouer avec les éléments du projet au fur et à mesure qu'on travaille. On peut en ajouter, enlever ou déplacer au besoin.

## Wiki
Le wiki, c'est un endroit où on peut organiser toutes les informations globales du projet. Comme un wiki normal on peut créer autant de pages qu'on veut et y mettre ce dont on a besoin.