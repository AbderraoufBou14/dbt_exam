## Phase 1 — Audit technique et mesure des performances du moteur Raw Vault

Nous commençons le chantier d'optimisation des performances du moteur d'audit DF6.

**Objectif : analyser le fonctionnement réel des traitements PySpark, identifier les opérations coûteuses et préparer un benchmark DEV fiable avant toute modification.**

Travaille sur la version actuelle du dépôt, en tenant compte des dernières évolutions : 13 contrôles, modularisation, diagnostic HDIFF, ajout des BK dans les détails, tables d'audit partitionnées et renommées sans suffixe `_v2`.

### 1. Cartographie du traitement actuel

Examine les modules concernés, principalement :
- `engine.py`
- `control_logic.py`
- `config_loader.py`
- `audit_store.py`
- `models.py`
- Les points d'entrée Spark/KSH et les configurations d'exécution.

Retrace le parcours complet d'une exécution, depuis la lecture des configurations jusqu'à l'écriture des résultats Hive.

Identifie :
- Les lectures répétées de tables source ou Raw Vault.
- Les transformations et DataFrames potentiellement recalculés.
- Les actions Spark (`count`, `collect`, `take`, écritures, etc.).
- Les `groupBy`, `distinct`, `join`, `left_anti`, fenêtres et `unionByName`.
- Les opérations déclenchant des shuffles.
- Les traitements propres au diagnostic HDIFF et à l'enrichissement des BK.
- Les éventuelles opérations exécutées inutilement lorsqu'aucune anomalie n'est détectée.

### 2. Analyse des performances Spark

Pour chaque famille de contrôles, identifie les principaux risques de performance.

Examine particulièrement :
- Les appels répétés à `.count()` sur les mêmes lignages Spark.
- Les jointures source/Vault et leurs stratégies.
- Les recalculs des HK/HDIFF.
- La réutilisation éventuelle des DataFrames entre contrôles.
- Les projections de colonnes et la lecture des tables Parquet.
- Le diagnostic des KO et la limite de 1 000 détails.
- Les écritures dans `audit_test`, `audit_run`, `audit_result` et `audit_detail`.
- Les configurations Spark effectivement appliquées, notamment les paramètres de shuffle et de broadcast.

Ne considère pas automatiquement qu'un `cache()`, un broadcast ou un `repartition()` serait bénéfique. Justifie chaque piste.

### 3. Identifier les optimisations possibles

Classe les améliorations selon :
- Gain attendu : faible, moyen ou élevé.
- Complexité d'implémentation.
- Risque de régression fonctionnelle.
- Impact sur la mémoire, les shuffles et les lectures HDFS.
- Facilité de vérification avant/après.

Sépare clairement :
1. Les problèmes démontrés par le code.
2. Les problèmes seulement suspectés, nécessitant des mesures YARN.
3. Les améliorations mineures qui ne méritent pas d'être prioritaires.

Privilégie les changements simples ayant un gain mesurable, sans sur-ingénierie.

### 4. Préparer le benchmark DEV

Examine les logs d'exécution existants et les configurations Spark disponibles dans le dépôt.

Si des métriques réelles sont déjà accessibles, présente-les avec leur provenance.

Sinon, indique précisément comment je pourrai les récupérer lors de mes prochaines exécutions KSH, notamment depuis YARN/Spark UI ou les logs.

Je veux mesurer :
- Durée totale du traitement et, si disponibles, durées par famille de contrôles.
- Nombre de jobs/stages Spark.
- Temps passé dans les opérations coûteuses.
- Shuffle read/write.
- Spills mémoire/disque.
- Volumes lus et nombre de tâches.
- Consommation mémoire et éventuel data skew.
- Coût du diagnostic HDIFF et des écritures Hive.

Propose un protocole de benchmark reproductible avec quelques objets représentatifs : `instrument`, un objet avec BK composite, un objet MAS et un objet LINK-SAT/LINK-MAS.

Précise comment comparer correctement deux exécutions en tenant compte des données, des ressources disponibles et de la charge du cluster.

### 5. Garanties fonctionnelles

Les optimisations futures devront conserver :
- Les 13 contrôles et leurs règles actuelles.
- Les comparaisons historiques complètes, sans mode incrémental.
- Un contrôle par source, sans UNION entre sources.
- Les calculs BK/HK/HDIFF et discriminants.
- Les statuts, comptages et valeurs d'audit.
- Le diagnostic HDIFF, les BK source et les détails.
- Les schémas et partitions des tables d'audit actuelles.

Ne propose pas de modifier une règle métier pour gagner en performance.

### 6. Rapport attendu

Fournis un rapport technique structuré comprenant :

1. Une cartographie synthétique des opérations Spark.
2. Les principaux goulots d'étranglement potentiels, avec fichiers et fonctions concernés.
3. Un classement des optimisations possibles par priorité, gain attendu et risque.
4. Les mesures déjà disponibles et celles encore nécessaires.
5. Un protocole concret de benchmark DEV.
6. Une proposition de découpage des futures optimisations en petits lots indépendants et testables.

**Contraintes :**
- Analyse uniquement, aucune modification du moteur.
- Aucun changement des tables Hive ou des configurations.
- Aucune exécution KSH/YARN : je lancerai moi-même les traitements.
- Aucun benchmark artificiel présenté comme une mesure de production.
- Aucun commit, push, packaging ou déploiement.
- Pas de chantier dashboard.

Concentre-toi sur les coûts réels des traitements PySpark et sur les optimisations qui apporteraient une valeur concrète au moteur.
