# Dashboard Raw Vault Audit — Lot D1 : Optimisation de l'accès aux données

Nous passons au lot D1 de l'évolution du dashboard Streamlit, situé dans `src/Tools/dashboard/`.

Le lot D0 concerne la fiabilisation du lancement des traitements. Ce nouveau lot doit se concentrer exclusivement sur **les performances, la fiabilité et l'efficacité des lectures Hive/Impala**.

## 1. Optimisation des requêtes SQL

Analyse et optimise les fonctions de lecture existantes, notamment `fetch_runs()`, `fetch_results()`, `fetch_details()` et les helpers SQL associés.

Priorités :

- Exploiter les partitions `run_date` pour réduire les lectures inutiles de `audit_run`, `audit_result` et `audit_detail`.
- Éviter les scans historiques complets lorsqu'une période est sélectionnée.
- Conserver les filtres par environnement, objet, statut, date et `run_id`.
- Ne sélectionner que les colonnes réellement nécessaires.
- Réduire les requêtes redondantes et les consultations répétées du métastore.

**Attention :** `run_date`, `started_at` et la date de traitement `-d` du KSH sont des notions distinctes. Ne les assimile pas et ne modifie pas la sémantique actuelle des filtres.

Si un filtre `run_date` ne peut pas être déduit de manière fiable, privilégie la justesse des résultats plutôt qu'une optimisation risquant d'exclure des exécutions.

## 2. Cache Streamlit

Introduis un mécanisme de cache ciblé, par exemple `st.cache_data`, pour limiter les requêtes identiques lors des reruns Streamlit.

- TTL initial raisonnable, autour de 60 secondes.
- Clés de cache tenant compte de l'environnement, de la base, des filtres et des paramètres SQL.
- Cache prioritaire pour les lectures répétitives et les métadonnées.
- Éviter de conserver inutilement de gros volumes de détails KO en mémoire.
- Prévoir l'invalidation après un rafraîchissement manuel et après la fin d'un traitement lancé depuis le dashboard.
- Ne pas introduire de cache masquant durablement un nouveau run ou des résultats récents.

Vérifie la compatibilité avec les mécanismes de suivi ajoutés en D0.

## 3. Limites et pagination

Le dashboard utilise actuellement des limites comme `LIMIT 100` pour les runs et `LIMIT 1000` pour les détails.

Je souhaite :

- Rendre les limites de consultation configurables de façon simple et bornée.
- Conserver des valeurs par défaut raisonnables.
- Éviter de charger tout l'historique dans Streamlit.
- Vérifier que les tris et filtres s'appliquent correctement avant les limites SQL.
- Ne jamais confondre la limite d'affichage du dashboard avec la limite de stockage des anomalies imposée par le moteur.

Afficher clairement lorsqu'une consultation est partielle ou limitée.

N'implémente pas une pagination complexe si un mécanisme simple suffit.

## 4. Robustesse des accès Hive/Impala

Conserve l'architecture existante JDBC Impala → fallback CLI, sans refonte complète.

Vérifie et améliore si nécessaire :

- La gestion des erreurs et des timeouts.
- La fermeture correcte des connexions et ressources JDBC.
- Les messages affichés en cas de table absente, connexion indisponible ou requête échouée.
- L'absence de détails sensibles dans les erreurs présentées à l'utilisateur.
- Le comportement des fallbacks pour éviter des relances inutiles.
- La compatibilité avec Kerberos et les différents environnements.

Ne modifie pas les paramètres de connexion, les credentials ou les configurations d'infrastructure.

## 5. Cohérence fonctionnelle

Préserve intégralement :

- La lecture des tables `audit_test`, `audit_run`, `audit_result`, `audit_detail`, sans suffixe `_v2`.
- Les colonnes `target_table_name`, `target_physical_table_name`, `source_table_name`.
- Les résultats distincts par source.
- Les statuts OK/KO/ERROR.
- La sélection des runs et les détails KO.
- Les diagnostics HDIFF et les BK source.
- Les fonctionnalités de lancement et suivi développées en D0.

Les optimisations ne doivent entraîner aucune disparition de résultats, notamment lorsque plusieurs runs existent pour un même objet, ou lorsqu'une exécution franchit minuit.

## 6. Tests

Ajoute des tests ciblés avec mocks, sans accès réel au cluster, pour vérifier :

1. La génération des requêtes avec filtrage `run_date` lorsque celui-ci est fiable.
2. Le respect des périodes et des limites, sans exclure des runs valides.
3. Le comportement lorsque `run_date` et `started_at` diffèrent.
4. La réutilisation des données en cache lors des reruns.
5. L'invalidation du cache après rafraîchissement ou fin d'exécution D0.
6. L'isolation du cache entre environnements et paramètres.
7. Le fonctionnement des fallbacks JDBC/CLI en cas d'erreur.
8. Le respect des limites de consultation et l'absence de régression sur les résultats affichés.

Exécute ensuite la suite complète des tests du dashboard.

## 7. Contraintes

- Modifications limitées au dashboard et à ses tests.
- Aucune modification du moteur `raw_vault_tests`.
- Aucune modification des tables ou partitions Hive.
- Aucun changement des contrôles, calculs ou diagnostics.
- Aucun changement KSH, YARN ou Spark.
- Pas de refactorisation générale ni de nouvelle fonctionnalité métier.
- Aucun lancement réel de KSH ou de requête Hive/Impala.
- Aucun commit, push ni déploiement.

## 8. Bilan attendu

Présente :

1. Les problèmes de performance effectivement identifiés.
2. Les fonctions et fichiers modifiés.
3. Les optimisations SQL réalisées et les possibilités de partition pruning.
4. Le fonctionnement du cache et de son invalidation.
5. Les limites de consultation retenues.
6. Les tests exécutés et leurs résultats.
7. Les limites restantes et les éventuels risques de régression.

Distingue les gains démontrés par les tests des gains attendus sur un environnement réel.

**Objectif : disposer d'un dashboard plus rapide et plus robuste, capable de consulter un historique croissant d'audits sans lectures inutiles ni perte de résultats, tout en préservant les fonctionnalités actuelles et le lot D0.**
