Nous avons réalisé trois bilans exhaustifs concernant le périmètre applicatif DF5 :

- Bilan fonctionnel et métier.
- Bilan architecture Data et modélisation des données.
- Bilan technique et logique du code applicatif.

Je souhaite maintenant consolider l'ensemble de ces connaissances dans un document de contexte permanent, destiné à faciliter nos futures collaborations et à éviter de devoir réexplorer systématiquement le dépôt DF5.

**Fichier à créer :**
`/home/aboukarma-e/contexte_ia/CONTEXTE_DF5.md`

Prends connaissance des fichiers suivants, présents dans ce même répertoire :

- `CONTEXTE_DF6.md`
- `CONTEXTE_SI3.md`
- `CONTEXTE_DF7.md`

L'objectif est de conserver une organisation documentaire cohérente et d'enrichir la compréhension globale des interactions inter-applicatives.

Appuie-toi sur les trois bilans précédemment réalisés, l'ensemble de nos échanges concernant DF5 et, si nécessaire, une lecture complémentaire ciblée du code applicatif.

Le document doit couvrir :

1. Présentation générale et responsabilités de DF5.
2. Périmètre fonctionnel et objets métier.
3. Sources de données et consommateurs.
4. Architecture Data et organisation des différentes couches de données.
5. Modélisation, granularité, clés métier et identifiants techniques.
6. Inventaire et fonctionnement des datamarts et objets d'exposition.
7. Règles de gestion, transformations, enrichissements et agrégations métier.
8. Fonctionnement des référentiels financiers.
9. Architecture PostgreSQL, Hive et HDFS, selon les technologies effectivement identifiées.
10. Mécanismes d'alimentation, d'historisation et de rafraîchissement des données.
11. Architecture applicative et organisation du dépôt.
12. Patterns techniques, configurations et principales fonctions.
13. Orchestration, exécution, monitoring et déploiement.
14. Contrôles qualité, gestion des rejets et mécanismes de reprise.
15. Interactions et dépendances avec SI3, DF6 et DF7.
16. Mappings entre les objets sources et les objets d'exposition DF5.
17. Consommation des données issues du Raw Vault, du Business Vault et des autres couches d'exposition DF6, selon les dépendances effectivement identifiées.
18. Dépendances envers les tables d'exposition du legacy SI3.
19. Transition du legacy SI3 vers DF6 et conséquences potentielles sur DF5.
20. Comparabilité des données issues de SI3 et DF6, notamment en matière de granularité, de volumétrie, de règles métier et de profondeur historique.
21. Exemples concrets de lineage de bout en bout.
22. Points de vigilance et informations restant à confirmer.
23. Références aux principaux fichiers, fonctions, configurations et requêtes SQL du code applicatif.

**Consignes importantes :**

- Produis un document exhaustif, autonome et structuré, optimisé pour être exploité comme contexte par un assistant IA lors de futures sessions.
- Ne produis pas un simple résumé des trois bilans : conserve toutes les informations fonctionnelles et techniques significatives.
- Élimine les répétitions sans perdre les détails utiles.
- Préserve les noms techniques exacts des tables, vues, datamarts, modules, fonctions, configurations et patterns.
- Documente précisément les flux inter-applicatifs, les mappings source-cible et les dépendances entre traitements.
- Utilise des tableaux récapitulatifs et des schémas textuels lorsque cela facilite la compréhension.
- Distingue les faits vérifiés, les déductions et les points restant à confirmer.
- Distingue les comportements implémentés dans le code des comportements effectivement observés en environnement.
- Signale les éventuelles contradictions entre les différents documents de contexte sans les résoudre arbitrairement.
- Ne présuppose aucune technologie, responsabilité ou règle métier qui n'aurait pas été confirmée par l'analyse.
- Indique la date, la branche et le commit de référence.
- N'expose aucun secret ou paramètre d'authentification.

Crée directement le fichier Markdown à l'emplacement indiqué.

Ne modifie ni `CONTEXTE_DF6.md`, ni `CONTEXTE_SI3.md`, ni `CONTEXTE_DF7.md`, ni le code applicatif DF5.

Ne lance aucun traitement applicatif.

À la fin, confirme simplement la création du fichier, son emplacement, sa taille, son nombre de lignes et les principales sections couvertes.
