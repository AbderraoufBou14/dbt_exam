Je souhaite finaliser l'évolution de nos tables d'audit Raw Vault en supprimant le suffixe `_V2` de leurs noms.

**Objectif :** conserver intégralement les schémas et fonctionnalités actuellement implémentés dans les tables V2, mais revenir aux noms physiques historiques :

audit_test_v2 → audit_test

audit_run_v2 → audit_run

audit_result_v2 → audit_result

audit_detail_v2 → audit_detail

### Travail demandé

1. Identifier et modifier toutes les références nécessaires dans le code Python du moteur : constantes, création des tables Hive, écritures Spark, contrôles de compatibilité des schémas et éventuelles lectures internes.
2. Conserver **strictement les schémas évolués V2** : `source_table_name`, `target_table_name`, `target_physical_table_name`, `uniqueness_columns`, ainsi que tous les autres champs actuels.
3. Conserver le partitionnement par `run_date` des trois tables `AUDIT_RUN`, `AUDIT_RESULT` et `AUDIT_DETAIL`. `AUDIT_TEST` reste non partitionnée.
4. Préserver toutes les fonctionnalités récemment développées : 13 contrôles, logique Source → Vault, BK composites, sources multiples, diagnostics HDIFF, enrichissements de `key_values` et comptages.
5. Conserver les protections actuelles contre les incompatibilités de schémas. Ne pas introduire de migration automatique des anciennes tables.
6. Mettre à jour uniquement les tests et références directement concernés par le changement de nom.

### Contexte important

Je vais **supprimer moi-même manuellement dans Hive DEV** les anciennes tables d'audit ainsi que les tables `_V2`.

Après cette suppression, je lancerai moi-même le KSH sur `all` afin de recréer les quatre tables avec leurs noms historiques, mais avec les nouveaux schémas et le partitionnement déjà implémentés.

Il ne faut donc pas conserver dans le code une double gestion des tables V1/V2 : **le moteur doit désormais cibler uniquement les quatre noms sans suffixe.**

### Contraintes

- Aucun `DROP TABLE`, `ALTER TABLE` ou autre modification physique de Hive.
- Ne pas exécuter les KSH ni de traitement YARN.
- Ne pas modifier les règles métier ou les calculs des contrôles.
- Pas de refactorisation ou d'optimisation supplémentaire.
- Ne pas intervenir sur le dashboard Streamlit dans ce chantier.
- Aucun commit, push, packaging ou déploiement.

### Validation attendue

Exécuter les tests unitaires locaux et de non-régression disponibles.

Vérifier qu'aucune référence aux anciennes tables `_V2` ne subsiste dans les chemins d'exécution ou de création du moteur.

Me fournir un bilan concis des fichiers modifiés et confirmer que la prochaine exécution, après suppression manuelle des tables existantes et utilisation du package contenant le nouveau code, recréera `AUDIT_TEST`, `AUDIT_RUN`, `AUDIT_RESULT` et `AUDIT_DETAIL` avec les schémas évolués et les partitions attendues.
