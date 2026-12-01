## Optimisation DF6 — Lot 3 : Correction ciblée de la régression sur `instrument`

Le lot 3 a été implémenté et testé en DEV. Les résultats montrent un gain important sur les objets volumineux avec KO, mais une régression du nombre de jobs Spark sur `instrument`.

Je souhaite **corriger cette régression sans remettre en cause les gains obtenus**.

### 1. Résultats mesurés

**`instrument` :**
- Jobs Spark : 318 → 660 (+108 %).
- Tâches : 666 → 2 693.
- Durée application : 343 → 411 s.
- Temps executors : 194 → 177 s.

**`link_position_couru` :**
- Jobs : 77 → 53.
- Tâches : 5 176 → 1 924.
- Shuffle écrit : 68,9 → 30,1 Go.
- Durée : 219 → 207 s.

**`position_quot` :**
- Métriques Spark pratiquement inchangées.
- Aucun gain mesurable du lot 3.

### 2. Investigation ciblée

Analyse les changements introduits dans le lot 3, principalement autour de la persistance des DataFrames de détails et de leur consommation dans `audit_store.py`.

À partir des event logs existants et du code :

1. Identifie précisément quelles actions Spark supplémentaires expliquent les 342 jobs ajoutés sur `instrument`.
2. Vérifie le rôle des `persist()`, `toLocalIterator()`, `limit(1).count()` et `insertInto()`.
3. Détermine si certains DataFrames de détails sont persistés alors que leur réutilisation ne justifie pas le coût de matérialisation.
4. Compare les mécanismes avec `link_position_couru` pour comprendre pourquoi le lot 3 y apporte un gain.
5. Distingue les faits démontrés des hypothèses.

### 3. Correction demandée

Applique **uniquement la correction minimale** permettant de limiter les jobs supplémentaires sur les petits objets comme `instrument`.

Conserve la persistance des détails lorsqu'elle permet réellement d'éviter les recalculs coûteux sur les gros objets.

Évite les règles arbitraires basées sur le nom des objets, ainsi que les `.count()` supplémentaires pour déterminer leur volumétrie.

Si une décision automatique simple et fiable n'est pas possible, explique la limite avant d'introduire une logique complexe.

### 4. Contraintes

Ne modifie pas :
- Les broadcasts du lot 1.
- La mutualisation des DataFrames et le cache HUB du lot 2.
- Les règles des 13 contrôles.
- Les calculs BK/HK/HDIFF et les diagnostics.
- Les schémas des tables d'audit.
- Le KSH et les configurations Spark.
- Les règles de stockage des anomalies et la limite de 1 000 détails.

Pas de refactorisation générale ni de nouvelle optimisation hors périmètre.

### 5. Tests

- Exécute les suites counting et analyzer.
- Ajoute des tests ciblés reproduisant les deux profils : `instrument` et `link_position_couru`.
- Vérifie les mêmes comptages, statuts, anomalies et diagnostics.
- Vérifie la libération des DataFrames persistés après les actions Spark.
- Contrôle localement les actions et plans Spark concernés.

### 6. Exécution et livraison

- Aucun lancement KSH/YARN/Hive.
- Aucun commit, push, packaging ou déploiement.
- Je réaliserai moi-même les benchmarks DEV.

### 7. Bilan attendu

Présente :

1. La cause exacte de l'augmentation des jobs sur `instrument`.
2. La correction appliquée et les fichiers modifiés.
3. Pourquoi les gains sur `link_position_couru` sont préservés.
4. Les tests exécutés et leurs résultats.
5. Les métriques à comparer lors des prochaines exécutions DEV.

**Objectif : stabiliser le lot 3 avec une réduction réelle du travail Spark, sans complexifier inutilement le moteur ni introduire de régression fonctionnelle.**
