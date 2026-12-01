# Dashboard Raw Vault Audit — Lot D3-A : Diagnostic avancé des anomalies KO

Nous passons au lot D3-A de l'évolution du dashboard Streamlit situé dans `src/Tools/dashboard/`.

Les lots précédents D0, D1 et D2 concernent la fiabilisation des lancements KSH, l'optimisation des lectures Hive/Impala et le pilotage global des audits.

**Objectif D3-A : transformer les résultats KO du moteur Raw Vault en informations de diagnostic lisibles, structurées et exploitables par un Data Engineer.**

Le moteur produit déjà les informations nécessaires dans `audit_result` et `audit_detail`, notamment dans le JSON `key_values`.

## 1. Section dédiée « Diagnostic KO »

Ajoute une section de diagnostic accessible depuis les résultats d'un run et depuis la vue globale développée en D2.

Elle doit permettre de naviguer selon le parcours :

**Objet → Run → Contrôle KO → Anomalies → Diagnostic détaillé.**

Pour chaque contrôle sélectionné, présente clairement :
- L'objet et le `run_id`.
- Le `test_id` et le composant.
- La table cible logique et physique.
- La table source, lorsqu'elle existe.
- Le nombre total d'anomalies `value`.
- Le nombre de détails effectivement disponibles.

Conserve la distinction entre plusieurs contrôles portant sur une même cible mais provenant de sources différentes.

## 2. Interprétation structurée de `key_values`

Améliore `enrich_detail_rows()` ou les fonctions appropriées pour interpréter les données JSON sans perdre les informations originales.

Présente distinctement :

- **BK source** : valeurs de `bk_source`, avec les noms originaux des colonnes et la prise en charge des clés composites ou multi-HUB.
- **Hash Keys** : HK présents dans le détail.
- **HDIFF** : hash de différence de la source, lorsqu'il existe.
- **Discriminants MAS** : valeurs et noms des discriminants, y compris les valeurs NULL.
- **Type d'anomalie** : `anomaly_type`.
- **Colonnes divergentes** : `mismatch_columns`.
- **Référence Vault** : `reference.ldts` et `reference.hd`.
- **État de la comparaison** : `comparison`.
- **Raison du diagnostic** : `diagnostic_reason`.
- **Occurrences** : `duplicate_count`.

Ne pars pas du principe que tous les champs sont présents pour tous les types de contrôles.

Conserve la possibilité de consulter le JSON brut `key_values`, en complément de l'affichage structuré.

## 3. Présentation des différents diagnostics

Pour les contrôles Source → SAT/MAS/LINK-SAT/LINK-MAS, distingue visuellement :

- `identite_absente` : aucune version Vault correspondante trouvée pour l'identité recherchée.
- `hd_divergent` : identité retrouvée, mais aucun HDIFF correspondant à celui de la source dans la comparaison effectuée.
- Diagnostic indisponible ou incomplet : lorsque les champs ne permettent pas une conclusion plus précise.

Affiche les colonnes divergentes lorsqu'elles ont pu être identifiées.

Lorsque `comparison = indicative`, précise que le diagnostic compare la source à une version Vault de référence et ne constitue pas nécessairement une preuve de la cause métier du KO.

Lorsque `comparison = indisponible`, affiche `diagnostic_reason` s'il est renseigné.

Ne transforme pas un diagnostic indicatif en conclusion certaine et n'invente aucune information manquante.

## 4. Tableau d'investigation des anomalies

Pour un contrôle KO sélectionné, ajoute un tableau lisible permettant notamment :

- De rechercher une BK, un HK ou une valeur présente dans les détails disponibles.
- De filtrer sur `anomaly_type`.
- De filtrer sur les colonnes divergentes, lorsqu'elles existent.
- De consulter les informations de référence Vault.
- De sélectionner une anomalie pour afficher ses informations complètes.
- De copier facilement les identifiants utiles à une investigation dans Hue.

Privilégie une interface simple et réactive.

Les recherches portent sur les détails effectivement récupérés. Ne laisse pas croire qu'une recherche limitée aux 1 000 détails couvre toutes les anomalies du contrôle.

## 5. Synthèse du diagnostic par contrôle

Ajoute une petite synthèse pour le contrôle sélectionné :

- Nombre total de KO signalés par `audit_result.value`.
- Nombre de lignes de détail consultées.
- Répartition des détails par `anomaly_type`.
- Colonnes les plus fréquemment signalées dans `mismatch_columns`, lorsque disponibles.

Précise que les répartitions sont calculées sur les **détails disponibles**, et non nécessairement sur l'ensemble des anomalies lorsque la limite de stockage ou de lecture est atteinte.

Ne confonds pas `duplicate_count`, nombre de lignes de détail et nombre d'anomalies.

## 6. Cohérence avec les contrôles existants

Le dashboard doit rester compatible avec les 13 contrôles actuels :

- Contrôles de comptage et de doublons.
- Contrôles SAT/MAS/LINK vers HUB.
- Contrôles LINK vers SAT/MAS.
- Contrôles Source vers HUB, SAT, MAS, LINK, LINK-SAT et LINK-MAS.

Les champs avancés du diagnostic HDIFF concernent seulement certains contrôles.

Pour les autres, affiche les clés et informations réellement disponibles, sans champs vides inutiles ni classifications artificielles.

Préserve les valeurs NULL, les BK composites, les discriminants MAS et les résultats distincts par source.

## 7. Export des anomalies diagnostiquées

Complète si nécessaire l'export CSV de D2 afin de pouvoir exporter les détails filtrés du contrôle sélectionné.

Inclure les informations structurées disponibles : BK source, HK, HDIFF, type d'anomalie, colonnes divergentes, référence Vault et motif du diagnostic.

Conserve le JSON brut pour assurer la traçabilité.

Respecte les limites de lecture de D1 et n'effectue pas d'extraction exhaustive implicite des tables Hive.

## 8. Performance et architecture

- Réutilise les accès Hive/Impala et le cache du lot D1.
- Réutilise la navigation et les filtres du lot D2.
- Évite les requêtes supplémentaires par anomalie.
- Analyse et transforme les JSON localement sur les détails déjà récupérés.
- Gère les JSON invalides, les champs manquants et les formats inattendus sans faire échouer toute la page.
- Préserve les performances lorsque le contrôle contient 1 000 lignes de détail.
- N'introduis pas de refactorisation générale du dashboard.

## 9. Tests

Ajoute des tests ciblés avec données simulées pour vérifier :

1. L'affichage des diagnostics `identite_absente` et `hd_divergent`.
2. Les champs `reference`, `comparison` et `diagnostic_reason`.
3. Les BK simples, composites et multi-HUB.
4. Les discriminants MAS avec valeurs NULL.
5. Les colonnes divergentes multiples ou absentes.
6. Les JSON incomplets, malformés et les contrôles sans diagnostic HDIFF.
7. La distinction entre `value`, détails disponibles et `duplicate_count`.
8. Les recherches et filtres combinés.
9. L'isolation des détails entre plusieurs runs, sources et contrôles.
10. L'exactitude de l'export CSV.

Exécute ensuite l'ensemble de la suite de tests du dashboard.

## 10. Contraintes

- Modifications limitées au dashboard et à ses tests.
- Préserve intégralement les lots D0, D1 et D2.
- Aucune modification du moteur `raw_vault_tests`, des 13 contrôles ou de leurs diagnostics.
- Aucune modification des tables ou schémas Hive.
- Aucun changement des KSH et configurations Spark.
- Aucun lancement réel de KSH, Hive, Impala ou YARN.
- Aucun commit, push ni déploiement.
- Ne commence pas D3-B : comparaison historique de deux runs et tendances temporelles.

## 11. Bilan attendu

Présente :

- Les fonctionnalités de diagnostic ajoutées.
- Les fichiers et fonctions modifiés.
- La structure de la nouvelle interface.
- Les règles d'interprétation de `key_values`.
- Les cas où le diagnostic est indicatif ou indisponible.
- Les limites de consultation des détails et des exports.
- Les tests exécutés et leurs résultats.
- Les éventuels points restant à valider manuellement dans Streamlit DEV.

**Objectif final : permettre à un Data Engineer de sélectionner un contrôle KO et de comprendre rapidement quelle identité est concernée, quelles données diffèrent et quelle référence Vault a été utilisée pour le diagnostic, sans devoir interpréter manuellement un JSON complexe.**
