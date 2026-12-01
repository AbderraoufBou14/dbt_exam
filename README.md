## Optimisation Raw Vault DF6 — Lot 3 : Réduction des actions et jobs Spark

Nous commençons le **troisième et dernier lot prioritaire d'optimisation** du moteur d'audit Raw Vault.

Les lots précédents sont implémentés :
- Lot 1 : broadcasts ciblés sur les petites jointures.
- Lot 2 : mutualisation des DataFrames et persistance `MEMORY_AND_DISK` réservée aux HUB, validée en DEV.

### 1. Objectif

Réduire le nombre d'actions Spark inutiles, les `.count()` redondants et les recalculs d'un même lignage, sans modifier les résultats fonctionnels.

**Mesures de référence :**
- Run `all` initial : 3 009 jobs Spark.
- `instrument` : 295 jobs en baseline solo, 318 jobs après les lots 1 et 2.
- Les contrôles de comptage réalisent plusieurs actions sur les mêmes données.
- Certains DataFrames d'anomalies sont évalués pour leur comptage, puis réévalués lors de l'écriture des détails.

### 2. Travail demandé

Analyse principalement `control_logic.py`, `audit_store.py` et leur orchestration dans `engine.py`.

Identifie les actions Spark réellement redondantes :
- `.count()` successifs sur des DataFrames issus d'un même lignage.
- Comptages global, distinct et doublons pouvant éventuellement partager une agrégation.
- Comptages d'anomalies suivis d'une nouvelle évaluation du même DataFrame.
- Actions déclenchées uniquement pour vérifier si un DataFrame est vide.
- Autres actions provoquant des jobs ou des recalculs évitables.

Implémente uniquement les optimisations dont la suppression ou la mutualisation est fonctionnellement sûre.

Privilégie les changements simples :
- Regrouper les agrégations lorsque leur équivalence exacte est démontrée.
- Réutiliser les résultats de comptage déjà disponibles.
- Éviter les actions de vérification inutiles lorsqu'une information équivalente existe déjà.
- Éviter de recalculer une transformation coûteuse si une réutilisation ciblée est réellement bénéfique.

Ne remplace pas un comptage exact par une estimation.

### 3. Garanties fonctionnelles

Conserver strictement :
- Les 13 contrôles et leurs règles actuelles.
- Les mêmes valeurs `count_global`, `count_distinct` et `duplicate_count`.
- Les mêmes statuts OK/KO/ERROR et `value`.
- Les règles de traitement des NULL, BK composites, HK, HDIFF et discriminants.
- La comparaison sur l'historique complet.
- Un contrôle par source, sans UNION entre sources.
- Les diagnostics HDIFF, `bk_source` et les détails KO.
- La limite actuelle de 1 000 détails.
- Les schémas et le partitionnement des tables `audit_test`, `audit_run`, `audit_result`, `audit_detail`.

Attention aux comportements Spark sur les NULL et aux différences entre `count`, `countDistinct` et déduplication : toute agrégation regroupée doit produire exactement les mêmes résultats.

### 4. Périmètre strict

Ce lot concerne exclusivement la réduction des actions et des calculs redondants.

Ne modifie pas :
- Les broadcasts du lot 1.
- La stratégie de mutualisation et de cache HUB du lot 2.
- Les configurations Spark et le KSH.
- Les règles métier, les JSON de configuration ou les tables Hive.
- Le diagnostic HDIFF lui-même.
- La stratégie générale d'écriture des tables d'audit.

Ne commence pas d'autres optimisations : projection générale des colonnes, refactorisation des écritures, ajustement du shuffle ou modification de l'orchestration.

Évite d'introduire des caches supplémentaires sur de gros DataFrames simplement pour supprimer un `.count()`.

### 5. Tests et validation

Avant modification, identifie précisément les actions que tu comptes supprimer ou regrouper.

Après modification :

1. Exécute les suites counting et analyzer.
2. Ajoute des tests ciblés sur les comptages, doublons, NULL et sources multiples.
3. Vérifie que les résultats avant/après sont identiques.
4. Si possible, utilise des tests Spark locaux pour confirmer la réduction effective des actions/jobs.
5. Vérifie que les détails KO et les écritures différées restent fonctionnels.

Ne présente pas une diminution théorique du nombre de `.count()` comme une réduction mesurée de jobs YARN.

### 6. Contraintes

- Aucun lancement KSH/YARN/Hive.
- Aucune modification du KSH ou de la configuration Spark.
- Aucun commit, push, packaging ou déploiement.
- Pas de refactorisation générale.

Je réaliserai personnellement les benchmarks DEV.

### 7. Bilan attendu

Fournis un rapport concis avec :

1. Les actions Spark redondantes identifiées.
2. Les fonctions modifiées et les optimisations appliquées.
3. Le nombre d'actions supprimées ou regroupées, par contrôle lorsque possible.
4. Les actions conservées et pourquoi elles sont nécessaires.
5. Les tests exécutés et leurs résultats.
6. Les risques éventuels de régression.
7. Les indicateurs à comparer lors du prochain lancement DEV sur `instrument`.

**Priorité : réduire le travail réellement exécuté par Spark, pas simplement réduire le nombre de lignes Python. Ne sacrifie jamais l'exactitude des contrôles pour diminuer le nombre de jobs.**
