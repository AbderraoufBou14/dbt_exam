# DF6DFM-75 — Simplification et stabilisation du moteur d'audit Raw Vault

Nous avons terminé nos investigations techniques et fonctionnelles ainsi que les arbitrages concernant l'évolution du moteur d'audit.

Nous passons maintenant à la phase d'implémentation.

L'objectif est de simplifier et stabiliser le moteur existant, de supprimer les traitements devenus inutiles et de garantir la non-régression des contrôles conservés.

Travaille sur notre branche feature du ticket DF6DFM-75.

Dernier commit de référence étudié : 8179d82d.
Vérifie l'état actuel du dépôt avant toute modification.

Prends connaissance des derniers documents de passation et des conclusions de notre étude de faisabilité des DELTA si nécessaire.

## 1. Décisions fonctionnelles arrêtées

Les cinq arbitrages suivants constituent désormais notre référence de développement.

### Arbitrage 1 — Finalité du moteur

Le moteur doit assurer :

- L'intégrité structurelle du Raw Vault.
- La complétude des données attendues dans le sens SOURCE → VAULT.
- La production des indicateurs de volumétrie côté source et côté Vault.

La réconciliation bidirectionnelle exhaustive des populations ne fait pas partie du besoin retenu.

### Arbitrage 2 — Suppression des quatre contrôles DELTA

Suppression complète des contrôles suivants dans les nouvelles exécutions du moteur :

- SOURCE_COUNT_DELTA_HUB
- SOURCE_COUNT_DELTA_LINK
- SOURCE_COUNT_DELTA_SAT
- SOURCE_COUNT_DELTA_MAS

Nous ne souhaitons conserver ni leur calcul Spark, ni une version dérivée en Python, ni une version informative de ces quatre contrôles dans le moteur.

Une éventuelle mise en regard des comptages ou un calcul des écarts sera traité ultérieurement dans la couche de restitution.

### Arbitrage 3 — HUB multi-objets

Conserver le fonctionnement actuel par objet de configuration.

- Aucun registre global des sources.
- Aucune résolution des objets frères.
- Aucune consolidation inter-objets.
- Aucune modification des JSON applicatifs.
- Aucune modification de la distribution des configurations Spark.

Le besoin éventuel de consolidation globale sera réévalué ultérieurement selon le retour MOA.

### Arbitrage 4 — Redondance des contrôles

Conserver volontairement la redondance actuelle des contrôles sur les HUB partagés.

Chaque objet doit rester autonome et disposer de ses propres contrôles Vault, résultats et run_id.

Ne pas introduire de mécanisme de déduplication inter-objets ou inter-runs.

Conserver le fonctionnement actuel des lancements :

- -b operation
- -b operation_caceis
- -b objet1,objet2
- -b all

### Arbitrage 5 — Statuts et restitution

Conserver les statuts actuels :

- OK
- KO
- ERROR

Conserver la priorité actuelle du statut global du run :

ERROR > KO > OK

Conserver les règles existantes de gestion des erreurs techniques, des codes retour et des comptages informatifs.

Ne pas introduire de statut INFO.

Gamera est désormais hors périmètre.

Le dashboard Streamlit reste utilisé en DEV et RECETTE, mais aucune modification de son code n'est demandée dans cette intervention.

---

## 2. Implémentation de la suppression des DELTA

Analyse les dépendances des quatre contrôles supprimés, puis procède directement aux modifications nécessaires.

### 2.1. control_logic.py

Supprimer notamment :

- La fonction `_run_source_delta_controls`, si elle est exclusivement consacrée aux quatre DELTA.
- Son appel dans `execute_counting_controls`.
- Les recalculs COUNT DISTINCT spécifiques aux DELTA.
- Les unions de populations exclusivement utilisées pour le DELTA HUB.
- Les anti-jointures inverses VAULT → SOURCE exclusivement utilisées par les DELTA.
- Les traitements de production des détails associés aux DELTA positifs.
- Les calculs et structures intermédiaires exclusivement nécessaires aux DELTA.
- Les caches et persistances devenus inutiles, uniquement si leur usage était exclusivement lié aux DELTA.

Vérifie notamment l'utilisation des fonctions auxiliaires telles que `_hub_bk_composite_expression` avant toute suppression.

Ne supprime aucune fonction ou expression également utilisée par les contrôles conservés.

Préserve intégralement les mécanismes existants de gestion et de libération des DataFrames nécessaires aux autres contrôles.

### 2.2. audit_store.py

Identifier et supprimer les références devenues inutiles aux quatre test_id DELTA, notamment dans :

- DETAIL_ON_FAILURE_TEST_IDS.
- Les mécanismes de construction des métadonnées des tests.
- Les éventuelles règles particulières de persistance.
- Les mécanismes spécifiques de production des détails.

Adapter uniquement les parties nécessaires.

Conserver strictement :

- Les schémas des quatre tables AUDIT.
- Les types et l'ordre des colonnes.
- Les mécanismes de partitionnement.
- Les modes d'écriture.
- La gestion du catalogue AUDIT_TEST.
- Les règles de déduplication existantes.
- La logique de calcul du statut global.
- Les mécanismes de compatibilité avec les données historiques.

Aucun nouvel enregistrement DELTA ne doit être produit par les futures exécutions.

Les anciens résultats et définitions DELTA déjà présents dans les tables Hive doivent être préservés.

Ne réaliser aucune suppression, migration, mise à jour ou purge des données historiques.

### 2.3. Autres modules du moteur

Inspecte notamment :

- models.py
- config_loader.py
- engine.py
- controls.py
- Les autres modules directement concernés.

Supprime les éventuels éléments exclusivement liés aux DELTA :

- Constantes.
- Imports inutilisés.
- Fonctions devenues orphelines.
- Paramètres internes devenus inutiles.
- Commentaires et docstrings obsolètes.
- Branches conditionnelles désormais inaccessibles.

Ne modifie ces fichiers que si cela est réellement nécessaire.

Ne réalise pas de refactoring général.

---

## 3. Contrôles à préserver impérativement

Tous les contrôles existants autres que les quatre SOURCE_COUNT_DELTA doivent rester fonctionnellement identiques.

### Comptages Vault

- HUB_COUNT_GLOBAL
- HUB_COUNT_DISTINCT
- LINK_COUNT_GLOBAL
- LINK_COUNT_DISTINCT
- SAT_COUNT_GLOBAL
- SAT_COUNT_DISTINCT
- MAS_COUNT_GLOBAL
- MAS_COUNT_DISTINCT

### Comptages sources

- SOURCE_COUNT_GLOBAL
- SOURCE_COUNT_DISTINCT

Ces deux contrôles doivent rester disponibles pour tous les composants actuellement couverts.

Conserver :

- Leur granularité actuelle.
- Les comptages par couple cible/source.
- Les mappings.
- Les filtres JSON.
- Les clés composites.
- Les règles de gestion des NULL.
- Les discriminants MAS.
- Les règles de reconstruction des HK et HDIFF.
- La résolution des tables historiques et des exceptions existantes.

### Contrôles de conformité

Préserver :

- Tous les contrôles DUPLICATES.
- SOURCE_BK_ABSENT_HUB.
- SOURCE_HK_ABSENT_LINK.
- SOURCE_HK_ABSENT_SAT.
- SOURCE_HK_ABSENT_MAS.
- Les variantes SOURCE_HK_ABSENT_LINK_SAT/MAS lorsqu'elles existent.
- Tous les contrôles d'intégrité référentielle entre les composants du Vault.
- Tous les autres contrôles non DELTA présents dans le moteur.

Préserver également :

- Les diagnostics HDIFF.
- La génération des détails des anomalies.
- Les informations de traçabilité.
- Le plafonnement actuel des détails.
- L'isolation des erreurs par contrôle.
- La poursuite de l'audit en cas d'erreur individuelle selon le fonctionnement actuel.

La suppression des DELTA ne doit entraîner aucune réduction de la couverture des autres contrôles.

---

## 4. Correction technique du pyproject.toml

Le dernier bilan post-merge a identifié une double déclaration de version dans pyproject.toml :

- 0.0.25
- 0.0.24

Vérifie si cette anomalie est toujours présente.

Si elle est confirmée, examine les versions des deux parents du merge, les conventions du projet et les éléments de packaging afin de conserver la version correcte.

Corrige la double déclaration sans modifier les autres paramètres.

Ne réalise aucune montée de version arbitraire.

Vérifie ensuite que le fichier TOML est syntaxiquement valide.

Si la version à retenir reste ambiguë, signale-le sans prendre de décision arbitraire et poursuis les modifications indépendantes.

---

## 5. Périmètre technique à ne pas modifier

Ne modifie pas dans cette intervention :

- Le dashboard Streamlit.
- Les scripts KSH.
- Les configurations JSON du Raw Vault.
- Les traitements applicatifs de chargement.
- Les schémas Hive des tables AUDIT.
- Les scripts de création des tables.
- Les pipelines CI/CD.
- Les mécanismes de déploiement.
- Les dépendances applicatives, sauf nécessité directement liée à une correction autorisée.
- Les environnements virtuels et artefacts générés dans bin/.
- Le clone df6-data/.
- Les fichiers de contexte et de passation.

Les sujets identifiés précédemment concernant :

- La désynchronisation du venv et de src.
- L'écart de version de Pattern-vault-utils.
- Le flag --show-sat-source-join.
- L'utilisation de analyzer.py.
- L'optimisation des contrôles répétés.

doivent rester hors périmètre de cette implémentation.

Signale simplement les éventuels impacts bloquants constatés pendant les validations.

Ne profite pas de cette intervention pour effectuer d'autres améliorations techniques.

---

## 6. Adaptation des tests unitaires

Commence par identifier tous les tests dépendant directement ou indirectement des quatre DELTA.

Dans les tests du moteur :

- Supprimer les tests exclusivement dédiés aux calculs DELTA devenus obsolètes.
- Adapter les tests existants qui vérifient la liste ou le nombre de résultats produits.
- Adapter les assertions de statuts lorsqu'un ancien KO provenait uniquement d'un DELTA.
- Conserver les assertions portant sur les autres contrôles.
- Ajouter des tests de non-régression ciblés.

Prévoir notamment les scénarios suivants.

### Cas 1 — Absence des contrôles DELTA

Vérifier qu'une exécution complète ne produit aucun des quatre test_id supprimés, ni aucun détail associé.

### Cas 2 — HUB partagé entre plusieurs objets

Une source contient 600 BK.
Le HUB physique contient 1 000 BK.
Les 600 BK sources sont présentes dans le HUB.

Résultats attendus :

- SOURCE_COUNT_DISTINCT = 600.
- HUB_COUNT_DISTINCT = 1 000.
- SOURCE_BK_ABSENT_HUB = 0.
- Aucun DELTA généré.
- Aucun KO causé uniquement par cette différence de cardinalité.

### Cas 3 — Perte réelle de Business Keys

Une source contient 600 BK.
10 BK sources sont absentes du HUB.

Résultats attendus :

- SOURCE_BK_ABSENT_HUB = 10.
- Statut KO.
- Détails des clés manquantes disponibles.
- Aucun DELTA généré.

### Cas 4 — Compensation des cardinalités

Le HUB et la source contiennent le même nombre de clés distinctes, mais certaines BK sources sont absentes du HUB et compensées par des clés supplémentaires.

Vérifier que le contrôle ABSENT détecte toujours les clés manquantes.

### Cas 5 — Plusieurs sources dans un même objet

Vérifier que chaque source conserve ses propres SOURCE_COUNT_GLOBAL et SOURCE_COUNT_DISTINCT.

Vérifier que les contrôles ABSENT continuent de fonctionner indépendamment pour chaque source.

### Cas 6 — LINK, SAT et MAS

Vérifier la conservation des comptages, des contrôles ABSENT, des règles d'unicité et des diagnostics associés après suppression des DELTA.

### Cas 7 — Erreur technique

Vérifier qu'une erreur technique sur un contrôle conservé produit toujours un ERROR et que les autres contrôles poursuivent leur exécution conformément aux règles actuelles.

### Cas 8 — Persistance et statuts

Vérifier :

- L'absence de nouveaux résultats DELTA.
- La conservation du calcul des statuts OK/KO/ERROR.
- La conservation des détails des contrôles restants.
- La compatibilité des structures de persistance existantes.

Évite la multiplication inutile des tests si certains scénarios sont déjà couverts.

N'affaiblis pas les tests existants pour obtenir artificiellement une exécution réussie.

---

## 7. Validations après implémentation

Une fois les modifications terminées :

1. Vérifie la validité syntaxique des fichiers modifiés.
2. Vérifie la validité du pyproject.toml.
3. Recherche toutes les références restantes aux quatre SOURCE_COUNT_DELTA dans le moteur et ses tests.
4. Justifie les références éventuellement conservées pour les tests de non-régression ou la compatibilité historique.
5. Exécute les tests unitaires du moteur d'audit dans l'environnement local de test disponible.
6. Exécute les tests du dashboard existants sans modifier son code ni ses tests.
7. Exécute les vérifications de qualité statique disponibles dans le projet, si elles sont applicables.
8. Vérifie le git diff final et les fichiers modifiés.
9. Vérifie qu'aucune modification hors périmètre n'a été introduite.

Les tests PySpark locaux sur données synthétiques sont autorisés.

Ne lance aucun traitement applicatif sur le cluster Spark/YARN, aucune campagne d'audit DEV/RECETTE et aucune écriture dans les bases Hive/HDFS partagées.

Si certains tests ne peuvent pas être exécutés à cause de l'environnement ou des dépendances, précise les causes exactes et distingue les tests exécutés des tests non exécutés.

Vérifie également en lecture seule si le dashboard actuel risque de rencontrer une erreur lorsque les nouveaux runs ne contiennent plus de DELTA.

Ne corrige pas le dashboard dans cette intervention. Signale les éventuelles incompatibilités pour une intervention ultérieure.

---

## 8. Bilan de restitution attendu

À la fin de l'implémentation, fournis un bilan structuré avec :

### A. Modifications réalisées

- Liste des fichiers modifiés.
- Fonctions supprimées.
- Fonctions adaptées.
- Nombre de lignes ajoutées et supprimées.
- Justification de chaque modification.

### B. Inventaire final des contrôles

- Liste exhaustive des test_id restants.
- Nombre de familles et de test_id avant/après, avec une méthode de comptage explicite.
- Confirmation de la suppression exclusive des quatre DELTA.
- Confirmation de la conservation des autres contrôles.

### C. Impacts sur les performances

- Actions Spark supprimées.
- Agrégations supprimées.
- Unions supprimées.
- Anti-jointures supprimées.
- Calculs et persistances de détails supprimés.
- Gains théoriques attendus, sans inventer de mesures.

### D. Résultats des validations

- Tests moteur réussis, échoués et ignorés.
- Tests dashboard réussis, échoués et ignorés.
- Vérifications statiques.
- Éventuelles anomalies restantes.
- Risques de régression identifiés.

### E. Compatibilité

- Schémas AUDIT.
- Historique des anciens runs.
- Dashboard Streamlit actuel.
- Exécutions individuelles et -b all.
- Packaging et déploiement.

### F. État final du dépôt

- Branche et commit de départ.
- Résultat de git status.
- Synthèse du git diff.
- Liste des éventuelles validations restantes avant commit.

---

## 9. Consignes finales

Tu es autorisé à implémenter directement les modifications décrites dans ce prompt, à adapter les tests du moteur et à effectuer les validations locales autorisées.

Privilégie une suppression propre du code devenu inutile plutôt qu'une simple désactivation par des flags.

Respecte les conventions et l'architecture existantes.

Ne réalise aucun commit, push, merge, rebase ou changement de branche.

Ne modifie aucun fichier non concerné et préserve les éventuelles modifications locales préexistantes.

Ne réalise aucun déploiement.

Laisse les modifications disponibles dans le working tree pour notre revue finale.

L'objectif est d'obtenir une version simplifiée, stable, maintenable et fonctionnellement cohérente du moteur d'audit DF6DFM-75.
