## Optimisation Raw Vault DF6 — Lot 2 : Réutilisation des DataFrames source/Vault

Nous passons à l'implémentation du **lot 2**, après le lot 1 consacré aux broadcasts ciblés.

### Objectif

Réduire les lectures HDFS/Parquet répétées et les recalculs Spark entre les 13 contrôles du moteur d'audit, sans modifier leur comportement fonctionnel.

### 1. Contexte mesuré

Le benchmark du 30/11 a identifié :
- 262 Go de données lues sur le run `all`.
- 3 009 jobs Spark.
- Jusqu'à 90 occurrences de scans de `hrv_instrument` dans les plans Spark d'`instrument`.
- 34 occurrences de scans de certaines tables source/Vault sur `coursvalmob`.
- Aucun mécanisme de cache partagé actuellement identifié.

Attention : distingue les occurrences dans les plans Spark des lectures physiques réellement répétées.

### 2. Travail demandé

Examine principalement `control_logic.py`, `engine.py` et les fonctions de chargement des DataFrames.

Identifie les DataFrames sources, HUB, LINK, SAT et MAS qui sont reconstruits ou relus plusieurs fois pour un même objet.

Implémente une stratégie simple de réutilisation :

- Mutualiser les DataFrames identiques entre les familles de contrôles.
- Éviter les appels et transformations redondants lorsque les mêmes données sont nécessaires.
- Utiliser `persist(StorageLevel.MEMORY_AND_DISK)` uniquement lorsque la réutilisation effective et le coût de recalcul le justifient.
- Privilégier les DataFrames projetés sur les colonnes utiles lorsque cela reste compatible avec leurs différents consommateurs.
- Ne pas persister systématiquement les grosses tables `_delta_histo` ou Vault historiques.
- Ne pas ajouter de `.count()` uniquement pour matérialiser un cache.
- Gérer correctement la durée de vie des DataFrames persistés, avec `unpersist()` garanti après leur dernière utilisation effective, y compris les actions différées d'écriture des détails.

Vérifie particulièrement les traitements `source → SAT/MAS/LINK` et les DataFrames utilisés par plusieurs familles de contrôles.

### 3. Périmètre strict

**Ce lot concerne uniquement la réutilisation des DataFrames et la réduction des lectures/recalculs associés.**

Ne modifie pas :
- Les configurations Spark et le KSH.
- Les 13 contrôles et leurs règles fonctionnelles.
- Les BK, HK, HDIFF, discriminants et filtres JSON.
- Le diagnostic HDIFF et les BK source.
- Les résultats et les schémas des quatre tables `audit_*`.
- Les broadcasts introduits dans le lot 1.

Ne commence pas le lot 3 : suppression ou regroupement des actions `.count()` et réduction du nombre de jobs.

Évite toute refactorisation générale.

### 4. Tests

Exécute les suites counting et analyzer existantes.

Ajoute les tests ciblés nécessaires pour vérifier :
- L'absence de changement dans les comptages, statuts et anomalies.
- La bonne réutilisation des DataFrames.
- L'absence de cache persistant après traitement.
- La compatibilité avec plusieurs sources et plusieurs familles de contrôles.
- Le bon fonctionnement des diagnostics KO et des écritures différées.

Examine les plans Spark locaux afin de vérifier les optimisations réellement introduites, sans présenter cela comme une mesure de gain YARN.

### 5. Contraintes

- Aucun lancement KSH/YARN/Hive.
- Aucun changement des configurations de déploiement.
- Aucun commit, push, packaging ou déploiement.
- Aucune modification hors périmètre.

### 6. Bilan attendu

Présente :

1. Les fichiers et fonctions modifiés.
2. Les DataFrames désormais mutualisés.
3. Les DataFrames persistés, avec justification du choix.
4. Le mécanisme de libération des caches.
5. Les lectures ou recalculs évités et ceux qui restent.
6. Les tests exécutés et leurs résultats.
7. Les risques mémoire et les limites de l'optimisation.

**Important :** ne cherche pas à supprimer toutes les lectures répétées à n'importe quel prix. Privilégie une optimisation mesurable, simple et sûre.

Je lancerai moi-même les tests DEV pour comparer les performances aux event logs de référence du 30/11.
