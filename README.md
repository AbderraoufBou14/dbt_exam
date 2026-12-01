





# Dashboard Raw Vault Audit — Lot D2 : Amélioration du pilotage global

Nous passons au lot D2 de l'évolution du dashboard Streamlit, situé dans `src/Tools/dashboard/`.

Les lots précédents portent sur :
- D0 : fiabilisation du lancement et du suivi des KSH.
- D1 : optimisation des lectures Hive/Impala, filtrage `run_date`, cache et limites de consultation.

**Objectif D2 : permettre de piloter les audits de l'ensemble des objets Raw Vault, identifier rapidement les contrôles KO et naviguer efficacement vers leurs résultats.**

## 1. Vue d'ensemble multi-objets

Ajoute une section « Vue globale des audits », accessible indépendamment de la sélection d'un objet.

Présente un tableau synthétique affichant, pour chaque objet :

- Nom de l'objet Raw Vault.
- Date et heure de sa dernière exécution.
- Statut global : OK / KO / ERROR.
- Nombre de contrôles OK, KO et ERROR.
- Nombre total de contrôles exécutés.
- `run_id` associé.
- Durée d'exécution, si les informations sont disponibles.

La vue doit permettre de retrouver les 36 objets du périmètre actuel, sans coder cette liste en dur.

**Important :** la notion de « dernière exécution » doit être déterminée par objet, et non par le dernier `run_id` global. Ne mélange pas les résultats de plusieurs runs.

Ne considère pas un objet absent des résultats comme OK : affiche un état explicite « Aucun audit ».

## 2. Synthèse globale par contrôle

Ajoute une synthèse des résultats regroupés par `test_id`.

Pour chaque contrôle, affiche :

- `test_id` et composant.
- Nombre d'objets concernés.
- Nombre de résultats OK, KO et ERROR.
- Somme des valeurs KO, clairement distinguée du nombre de contrôles KO.
- Objets et tables concernés, consultables via les filtres.

Conserve la granularité actuelle des résultats : un contrôle peut avoir plusieurs sources et plusieurs tables cibles.

Évite de compter plusieurs fois le même résultat à cause des jointures ou des historiques.

## 3. Filtres et navigation

Ajoute des filtres simples et combinables :

- Environnement.
- Période d'exécution.
- Objet.
- Statut.
- Composant.
- `test_id`.
- Table cible et table source lorsqu'elles sont disponibles.

Prévois une navigation pratique :

**Vue globale → objet → exécution → contrôle → détails KO.**

Réutilise autant que possible les fonctions existantes et les mécanismes de lecture optimisés en D1.

Conserve la consultation actuelle par objet.

## 4. Indicateurs de synthèse

Clarifie les indicateurs affichés pour éviter les ambiguïtés.

Dans la vue globale, distingue :

- Nombre d'objets audités.
- Nombre d'objets OK / KO / ERROR.
- Nombre de contrôles KO.
- Nombre total d'anomalies (`SUM(value)` pour les contrôles KO concernés).
- Nombre d'exécutions considérées.

Indique explicitement le périmètre des indicateurs : période, objets sélectionnés et règle de sélection des runs.

**Ne cumule pas silencieusement plusieurs exécutions historiques du même objet dans les indicateurs représentant son état actuel.**

Conserve une distinction entre état du dernier run par objet et agrégations historiques.

## 5. Exports CSV

Ajoute des exports CSV ciblés :

- Synthèse globale des objets.
- Résultats filtrés par contrôle.
- Anomalies affichées pour un run donné, lorsque les détails sont disponibles.

Les exports doivent respecter les filtres actifs et les limites de consultation.

Ne lance pas de requête exhaustive sur l'historique pour produire un export sans restriction.

Préserve correctement les valeurs JSON, accents et caractères spéciaux.

## 6. Performance et architecture

Ce lot doit rester compatible avec D1 :

- Exploiter les filtres de partitions `run_date` lorsque cela est fiable.
- Éviter les requêtes N+1, notamment une requête indépendante par objet.
- Privilégier les requêtes groupées et les traitements légers côté dashboard.
- Respecter les mécanismes de cache et leur invalidation.
- Limiter les volumes transférés depuis Hive/Impala.
- Garder une interface utilisable lorsque plusieurs mois d'audits sont disponibles.

Évite toute refactorisation générale de `app.py`. Une extraction de fonctions ciblées est acceptable si elle améliore clairement la lisibilité.

## 7. Cohérence métier et technique

Respecte le fonctionnement actuel du moteur :

- 13 types de contrôles, avec plusieurs résultats possibles par type.
- Résultats distincts par source.
- Tables `audit_run`, `audit_result`, `audit_detail` et `audit_test`.
- Noms de tables sans suffixe `_v2`.
- Colonnes `target_table_name`, `target_physical_table_name`, `source_table_name`.
- Statuts OK / KO / ERROR.
- Diagnostics HDIFF et `bk_source` conservés.

Ne confonds pas :
- Statut technique du KSH/YARN et statut fonctionnel des audits.
- Nombre de contrôles KO et somme des anomalies.
- `run_date`, `started_at` et date de traitement `-d`.
- Nombre de lignes dans `audit_detail` et `value` dans `audit_result`.

## 8. Tests

Ajoute des tests ciblés avec données simulées pour vérifier :

1. La sélection du dernier run de chaque objet.
2. Les objets sans exécution.
3. Les objets avec plusieurs exécutions historiques.
4. Les regroupements par `test_id` et composant.
5. Les contrôles multi-sources.
6. L'exactitude des compteurs globaux.
7. Le fonctionnement combiné des filtres.
8. La navigation vers un run et ses détails.
9. La cohérence des exports CSV.
10. L'absence de requêtes N+1 et le respect du cache D1.

Exécute ensuite la suite complète des tests du dashboard.

## 9. Contraintes

- Modifications limitées au dashboard et à ses tests.
- Préserver intégralement D0 et D1.
- Ne pas modifier le moteur `raw_vault_tests`, les KSH ou les configurations Spark.
- Ne pas modifier les schémas ou données Hive.
- Aucun lancement réel de KSH/YARN/Hive.
- Aucun commit, push ni déploiement.
- Ne pas commencer D3 : diagnostic avancé, comparaison historique et tendances restent hors périmètre.

## 10. Bilan attendu

Présente :

1. Les nouvelles fonctionnalités implémentées.
2. Les fichiers et fonctions modifiés.
3. Les règles exactes de sélection et d'agrégation des runs.
4. Les requêtes SQL créées ou modifiées.
5. Les limites de consultation et d'export.
6. Les tests exécutés et leurs résultats.
7. Les éventuelles limites ou améliorations restantes.

**Objectif final : disposer d'une vue de pilotage multi-objets fiable et lisible, permettant de passer rapidement d'une situation globale à l'analyse d'un contrôle précis, sans perdre les performances et la robustesse acquises dans D0 et D1.**




