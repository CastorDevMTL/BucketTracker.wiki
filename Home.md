# Objectifs:
* Modèliser fidèlement l'état d'un match
* Utiliser le modèle pour analyser les résults réels
* Utiliser le modèle pour prédire les résultats futurs

# [Structure du projet](https://github.com/CastorDevMTL/BucketTracker/wiki/Composantes)
Le projet va être divisé en 4 composantes majeures:
* Collecteur pour accumuler et analyser les données exisantes
* Modèle pour représenter l'état d'un match
* Controlleur pour manipuler le modèle
* Client pour présenter l'information à l'utilisateur

## Collecteur
Le collecteur être responsable de prendre toutes les données externes qu'on va accumuler pour les enregistrer dans notre base de données. On pourra ensuite facilement accèder à toutes nos données et les utiliser dans les autres composantes.

### Données de base
Il va falloir trouver des sources de données pour fournir au collecteur. Pour une première recherche, on devrait trouver tout les sites qui ont de l'information accessible. On va vouloir les classer pour utiliser les meilleures. La source idéale devrait avoir plusieurs stats disponibles, facile à extraire, avec des données fiables.

* À court terme, on veut trouver les principales stats en format texte. 
* À moyen terme on pourra prendre toutes les stats qu'on veut, idéalement en texte aussi mais on pourrait se servir d'images. 
* À long terme on pourrait penser à analyser des screenshots ou des vidéos.

### Analyse des données
Un fois qu'on va avoir accumuler les stats qu'on aura trouvées, on va pouvoir s'en servir pour calculer des stats avancées. Il va falloir déterminer c'est quoi les stats avancées qu'on veut avoir et trouver comment les calculer.

* À court terme, on pourra calculer des stats à partir des stats de base
* À moyen terme, on pourra analyser les historiques de matchs pour extraire des nouvelles stats
* À long terme, on pourra créer nos propres stats selon notre modèle

## Modèle
Le modèle sert à représenter l'ensemble des variables nécessaires pour recréer l'état d'un match. Ça va de haut niveau (pointage, temps, joueurs sur le terrain) jusqu'aux détails (position, temps de jeu actuel). On peut le bâtir comme on veut mais avec 2 containtes: ça doit être un processus stochastique (modèle mathématique simple et connu, je te l'expliquerai) et il doit être compatible avec les données qu'on a dans notre base de données.

### État du match
La première partie du modèle consiste à représenter le match à un instant fixe. C'est ici qu'on peut utiliser toutes nos données accumulées pour avoir le modèle le plus complet possible.

### Actions
La deuxième partie du modèle concerne les actions qui peuvent transformer l'état du match. Pour chaque action, on doit déterminer comment l'action transforme le modèle et la probabilité que cet action se réalise. Les résultats de cette étape doit être basée uniquement sur les données contenues dans le modèle.

## Controlleur
C'est la composante la plus importante. C'est elle qui manipule le modèle pour obtenir les résultats qu'on veut. On devrait être capable de simuler une partie complète, explorer des graphes d'actions (analyser les possibilités dans un match) ou l'utiliser pour générer des nouvelles stats.

C'est aussi la composante qui dépend le plus des autres donc on s'y intéressera plus tard.

## Client
C'est l'application en tant que telle qu'on utiliser. Je pense faire un single page application (SPA). Essentiellement c'est une page web agit comme si c'était une application. On peut donc l'utiliser sur n'importe quel appareil (ordi ou mobile).

Quand on aura des stats et des analyses, il faudra choisir comment présenter chaque élément (graphiques? tableaux? filtres?). Il faudra aussi choisir les opérations qu'on veut permettre à l'utilisateur (voir le data de la base de données? Manipuler le modèle? Analyser un match?).

