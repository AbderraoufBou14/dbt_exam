## Lot 2 — Ajustement ciblé de la persistance HUB/LINK

Suite à ton investigation sur `link_position_couru` et `position_quot`, nous allons appliquer l'ajustement minimal recommandé.

**Objectif : conserver la mutualisation des DataFrames, mais réserver la persistance `MEMORY_AND_DISK` aux HUB uniquement.**

Travail demandé :

1. Dans `RunContext.load_table`, modifier uniquement la condition de persistance pour ne plus persister automatiquement les composants `LINK`.
2. Conserver intégralement la mémorisation des DataFrames LINK, SAT, MAS et sources.
3. Ne rien modifier au mécanisme de persistance et de libération des HUB.
4. Mettre à jour ou ajouter les tests nécessaires pour vérifier que les LINK ne sont plus persistés, que les HUB le restent et que les résultats fonctionnels sont inchangés.
5. Exécuter les suites counting et analyzer.

Ne touche pas aux broadcasts du lot 1, aux 13 contrôles, aux diagnostics HDIFF, aux schémas Hive, au KSH ou aux configurations Spark.

Ne commence pas le lot 3. Aucune autre optimisation ou refactorisation.

Aucun KSH/YARN/Hive, commit, push ou déploiement.

Fournis un bilan concis des modifications et des tests. Je relancerai ensuite moi-même `link_position_couru` pour comparer les event logs avec les deux exécutions précédentes.

L'objectif est de mesurer si la suppression du cache LINK réduit les lectures physiques et améliore la durée, sans supposer le gain acquis avant le benchmark.
