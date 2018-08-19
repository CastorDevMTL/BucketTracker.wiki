# Objectifs:
* Modèliser fidèlement l'état d'un match
* Utiliser le modèle pour analyser les résults réels
* Utiliser le modèle pour prédire les résultats futurs

# Structure du projet:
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




