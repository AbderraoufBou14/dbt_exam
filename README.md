## Optimisation Raw Vault DF6 — Lot 1 : Broadcast ciblé des jointures Spark

Nous avons terminé la phase 1 d'analyse et de benchmark du moteur d'audit Raw Vault.

Nous passons maintenant à l'implémentation du **lot 1 : réduction des shuffles grâce au broadcast ciblé des petits DataFrames**.

### 1. Contexte et mesures

Le benchmark du 30/11 a révélé :

- 454 Go de shuffle écrit et 476 Go lus sur le run `all`.
- Des plans Spark utilisant principalement des `SortMergeJoin`.
- `spark.sql.autoBroadcastJoinThreshold=-1` dans la configuration actuelle.
- Les objets particulièrement coûteux :
  - `coursvalmob` : 108,7 Go de shuffle écrit.
  - `link_position_couru` : 68,8 Go.
  - `position_quot` : 67,3 Go.

L'objectif est de réduire les échanges réseau inutiles sans modifier les résultats des contrôles.

### 2. Travail demandé

Analyse les jointures actuelles dans `control_logic.py`, notamment :

- Les jointures source → HUB/LINK/SAT/MAS.
- Les `left_anti` utilisés pour identifier les anomalies.
- Les jointures de vérification des clés.
- Les jointures du diagnostic HDIFF.

Identifie les jointures pour lesquelles un côté est réellement petit et peut être diffusé efficacement aux executors.

**Implémente uniquement les broadcast explicites justifiés**, avec `pyspark.sql.functions.broadcast()` lorsque la stratégie de jointure le permet.

Critères importants :

- Ne jamais broadcaster une grosse table simplement parce qu'il s'agit d'un HUB ou d'un LINK.
- Vérifier les volumes connus, les statistiques disponibles ou les limites réellement garanties par le code.
- Privilégier les petits ensembles de clés et les DataFrames explicitement bornés.
- Respecter le côté autorisé pour un broadcast selon le type de jointure.
- Ne pas déclencher des `.count()` supplémentaires sur de gros DataFrames pour déterminer leur taille.
- Si une jointure ne présente pas de candidat sûr, la laisser inchangée.

### 3. Périmètre strict

**Ce lot concerne exclusivement les stratégies de jointure.**

Ne modifie pas :
- Les configurations Spark dans le KSH.
- Le seuil global `spark.sql.autoBroadcastJoinThreshold`.
- Les règles des 13 contrôles.
- Les calculs BK/HK/HDIFF et discriminants.
- La logique du diagnostic HDIFF ou l'enrichissement des BK source.
- Les schémas des tables `audit_test`, `audit_run`, `audit_result`, `audit_detail`.
- Le comportement des écritures Hive.

Ne commence pas les autres lots : réutilisation/cache des DataFrames, projection de colonnes, réduction des `.count()`, refactorisation des écritures ou tuning des partitions.

### 4. Tests et validation locale

Après modification :

1. Exécute les tests counting et analyzer existants.
2. Ajoute des tests ciblés si nécessaire pour vérifier que les jointures optimisées conservent les mêmes résultats, notamment les KO, doublons, NULL et discriminants.
3. Vérifie les plans Spark locaux avec `explain()` lorsque c'est pertinent pour confirmer les stratégies de jointure.
4. Assure-toi que les résultats fonctionnels sont inchangés.

Ne présente pas les plans ou tests locaux comme une preuve de gain de performance sur YARN.

### 5. Contraintes d'exécution

- Ne lance aucun KSH, traitement YARN ou requête Hive.
- Aucun changement de configuration KSH.
- Aucun commit, push, packaging ou déploiement.
- Pas de modification hors périmètre.

Je réaliserai personnellement les exécutions DEV pour comparer les performances avant/après.

### 6. Bilan attendu

À la fin, fournis :

1. Les jointures modifiées, avec fichiers et fonctions concernés.
2. La justification du broadcast pour chaque cas.
3. Les jointures volontairement laissées inchangées et pourquoi.
4. Les tests exécutés et leurs résultats.
5. Les risques éventuels, notamment mémoire executor.
6. Les objets à relancer prioritairement en DEV pour mesurer les gains.

Nous comparerons les event logs Spark aux mesures de référence du 30/11 : durée, shuffle read/write, jobs/stages et stratégies `SortMergeJoin` / `BroadcastHashJoin`.

**Objectif : une optimisation ciblée, mesurable et sans régression fonctionnelle. Ne cherche pas à multiplier les modifications si les petits côtés des jointures ne sont pas suffisamment justifiés.**
