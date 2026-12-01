# Analyse approfondie du dashboard Streamlit Raw Vault Audit — DF6

Nous avons terminé les trois lots d'optimisation du moteur `raw_vault_tests`, et le dernier lancement global `-b all` sur DEV a réussi pour les 36 objets.

Je souhaite maintenant travailler sur l'évolution du dashboard Streamlit **Raw Vault Audit**.

Avant de décider quelles fonctionnalités modifier ou ajouter, je veux disposer d'un **état des lieux technique et fonctionnel détaillé de l'application actuelle**.

**Cette étape est exclusivement une analyse : aucune modification de code.**

## 1. Cartographie du dashboard

Explore le code source du dashboard, ses modules, ses configurations et ses tests.

Identifie :
- Le point d'entrée Streamlit et l'arborescence des fichiers.
- Les principales fonctions et leurs responsabilités.
- Le fonctionnement des filtres, sélections et composants visuels.
- Les dépendances avec le moteur `raw_vault_tests`.
- Les mécanismes de configuration, d'environnement et d'authentification.

Fournis une cartographie claire du fonctionnement global, avec les chemins des fichiers et fonctions concernées.

## 2. Inventaire fonctionnel complet

Analyse toutes les fonctionnalités actuellement disponibles, notamment :

- Sélection de l'environnement DEV/REC/PROD.
- Sélection des objets Raw Vault.
- Gestion de la date de traitement.
- Lancement et relance du KSH depuis Streamlit.
- Rafraîchissement des résultats.
- Consultation de l'historique des exécutions.
- Filtres OK/KO/ERROR.
- Indicateurs de synthèse.
- Visualisation des contrôles et de leurs résultats.
- Sélection des contrôles KO.
- Consultation des détails et des anomalies.
- Analyse des doublons.
- Synthèse des traitements `all`.

Pour chaque fonctionnalité, précise ce qu'elle permet réellement, son fonctionnement dans le code, ses limites et les éventuelles incohérences.

Distingue les fonctionnalités opérationnelles des mécanismes simplement prévus dans le code.

## 3. Architecture d'accès aux données

Analyse précisément comment le dashboard accède aux tables :

`audit_test`, `audit_run`, `audit_result`, `audit_detail`.

Vérifie :
- La configuration des connexions Hive/Impala/JDBC.
- Les mécanismes de fallback CLI.
- La gestion Kerberos.
- La résolution des environnements et des bases.
- Les requêtes SQL utilisées.
- Le filtrage des données et la pagination éventuelle.
- La gestion des erreurs, délais et connexions indisponibles.
- Les éventuels problèmes de performance.

Identifie les lectures inutiles ou répétées et les risques lorsque les tables d'audit deviennent volumineuses.

N'exécute aucune requête sur Hive/Impala.

## 4. Compatibilité avec le moteur d'audit actuel

C'est un point prioritaire.

Notre moteur a évolué récemment. Il utilise notamment :
- Les noms définitifs des tables `audit_*`, sans suffixe `_v2`.
- `target_table_name`, `target_physical_table_name` et `source_table_name`.
- Des contrôles distincts par source.
- Les 13 contrôles.
- Les diagnostics HDIFF dans `key_values`.
- Les BK source via `bk_source`.
- Les partitions `run_date`.
- Les statuts et comptages actuels.

Vérifie pour chaque évolution si le dashboard l'exploite correctement, partiellement ou pas du tout.

Examine particulièrement :
- La correspondance `run_id` / résultats / détails.
- La distinction entre date de traitement KSH, `run_date` et date réelle d'exécution.
- Les contrôles ayant plusieurs sources.
- L'affichage des diagnostics `identite_absente` et `hd_divergent`.
- Les colonnes divergentes et versions Vault de référence.
- La restitution des BK d'origine.
- Les limites de 1 000 détails par contrôle.
- La gestion des anciennes exécutions et des éventuelles différences de schéma.

Je veux identifier les informations déjà produites par le moteur mais insuffisamment exploitées dans Streamlit.

## 5. Analyse ergonomique et fonctionnelle

Évalue l'interface actuelle du point de vue d'un Data Engineer qui doit diagnostiquer rapidement les anomalies.

Étudie :
- L'organisation générale de la page.
- La lisibilité des tableaux et des indicateurs.
- La navigation entre objet, run, contrôle et détail.
- Les intitulés, filtres et messages.
- L'affichage des JSON `key_values`.
- La pertinence des informations affichées.
- La capacité à retrouver rapidement la cause d'un KO.

Vérifie notamment la sémantique du compteur « Contrôles KO » : sur les captures, trois runs avec 7 KO chacun semblent produire un total de 21 KO. Détermine si l'indicateur correspond au dernier run, au run sélectionné ou à l'ensemble des runs affichés.

Vérifie également la cohérence des indicateurs quand les filtres changent.

Propose des améliorations ergonomiques concrètes, sans concevoir ni modifier l'interface pour le moment.

## 6. Lancement des traitements et suivi d'exécution

Analyse comment Streamlit déclenche les KSH.

Vérifie :
- La construction des commandes et paramètres.
- Le lancement des sous-processus.
- La gestion des logs et des codes retour.
- La détection d'un traitement encore actif.
- Les éventuels lancements concurrents du même objet.
- Les erreurs et messages présentés à l'utilisateur.
- Les risques de sécurité liés aux paramètres, commandes et droits.
- La traçabilité entre lancement Streamlit et exécution dans `audit_run`.

Détermine si le dashboard est suffisamment robuste pour être utilisé par plusieurs utilisateurs ou dans un environnement partagé.

Signale les risques de manière factuelle. N'affiche aucune information sensible.

## 7. Qualité et maintenabilité du code

Évalue :
- L'organisation des modules.
- La séparation entre présentation, accès aux données et logique de pilotage.
- Les fonctions volumineuses.
- Les duplications.
- Les dépendances et configurations.
- Les mécanismes de cache Streamlit.
- Les commentaires et le code obsolète.
- La gestion des exceptions.

Analyse aussi les tests du dashboard : ce qu'ils couvrent réellement et les scénarios importants qui ne sont pas testés.

Ne propose pas de refactorisation générale sans justification concrète.

## 8. Possibilités d'évolution

À partir de ton analyse, propose des évolutions pertinentes pour transformer le dashboard en un outil réellement utile au diagnostic et au pilotage des contrôles Raw Vault.

Je souhaite notamment que tu examines l'intérêt de :

- Une vue d'ensemble des audits de tous les objets.
- Une synthèse par run et par contrôle.
- Une meilleure visualisation des anomalies.
- Une présentation lisible des BK, HK et HDIFF.
- Une distinction claire entre absence d'identité et divergence HDIFF.
- Des filtres avancés pour rechercher une anomalie.
- La comparaison de résultats entre deux exécutions.
- L'évolution des KO dans le temps.
- L'export ciblé des anomalies.
- L'amélioration du suivi des traitements.

Ce sont des pistes à évaluer, pas des fonctionnalités à implémenter automatiquement.

Propose également tes propres recommandations si le code révèle des besoins plus importants.

## 9. Rapport final attendu

Je veux un bilan détaillé et structuré contenant :

1. **Résumé exécutif** : état actuel du dashboard, qualité globale et principales limites.
2. **Architecture technique** : modules, responsabilités et flux de données.
3. **Inventaire fonctionnel** : fonctionnalités existantes et limites.
4. **Compatibilité avec le moteur actuel** : informations correctement exploitées et informations manquantes.
5. **Points faibles** : bugs potentiels, risques de sécurité, performance et maintenabilité, avec preuves.
6. **Évolutions proposées** : fonctionnalités concrètes, bénéfices et complexité estimée.
7. **Priorisation** : P0 (corrections indispensables), P1 (améliorations importantes), P2 (évolutions complémentaires).
8. **Plan d'évolution par lots** : découpage progressif, indépendant et testable.

Pour chaque problème important, indique le fichier, la fonction et si possible les lignes concernées.

Distingue toujours :
- Ce qui est démontré dans le code.
- Ce qui est observé dans l'interface.
- Ce qui reste une hypothèse.
- Ce qui constitue une proposition d'amélioration.

## 10. Contraintes

- Analyse uniquement, aucune modification.
- Aucun lancement KSH/YARN/Hive.
- Aucune modification du moteur `raw_vault_tests`.
- Aucune modification des configurations ou tables d'audit.
- Aucun commit, push, packaging ou déploiement.
- Ne commence aucune implémentation.

**Objectif final : disposer d'une compréhension précise de l'architecture et des fonctionnalités du dashboard pour décider ensemble d'une évolution progressive, cohérente avec notre moteur d'audit actuel et les besoins réels de diagnostic des données.**
