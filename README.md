Reprenons notre investigation concernant les KO du contrôle `SOURCE_COUNT_DELTA_HUB` dans le cadre du ticket DF6DFM-75.

Avant de commencer, prends connaissance des documents disponibles dans `/home/aboukarma-e/contexte_ia/`, notamment :

- CONTEXTE_DF6.md
- CONTEXTE_SI3.md
- CONTEXTE_DF7.md
- CONTEXTE_DF5.md
- Les documents de passation et d'investigation du ticket 75.

## 1. Contexte de l'investigation

Nous avons identifié deux problématiques distinctes à travers le cas du HUB `hrv_operation` :

- Notre branche `feature/test_75_qualité_de_données` contient les objets `operation` et `operation_caceis`, tandis que la branche `release` contient également `operation_sigma_cliext`.
- Ces trois objets disposent de configurations JSON distinctes, mais alimentent le même HUB physique `hrv_operation`.
- Le moteur d'audit réalise actuellement l'union des sources déclarées dans le périmètre de l'objet audité, sans nécessairement prendre en compte les configurations des objets frères alimentant le même HUB.
- Le Raw Vault de RECETTE contient des données issues d'un périmètre applicatif plus récent que celui de notre branche feature.

Par ailleurs, le modèle Data Vault évolue avec le rapprochement des périmètres Finance de marché et SAFIR. Le nouveau Draw.io représente notamment trois sources pour le HUB `hrv_operation`, contre une seule dans l'ancien modèle.

Nous devons maintenant déterminer si cette situation concerne d'autres HUB et mesurer ses conséquences sur la pertinence des contrôles d'audit.

## 2. Comparaison des configurations entre les branches

Compare exhaustivement les configurations Raw Vault de notre branche feature 75 avec celles de la branche `release`, notamment à partir du clone `df6-data` précédemment identifié.

Analyse séparément les configurations `parm/raw/init/` et `parm/raw/`.

Identifie :

- Les objets supplémentaires dans release.
- Les objets supprimés ou renommés.
- Les nouvelles sources d'alimentation.
- Les modifications de `dest_table_name`.
- Les modifications des mappings de Business Keys.
- Les modifications des filtres.
- Les différences entre les sources utilisées en initialisation et en chargement récurrent.
- Les différences susceptibles d'affecter les résultats du moteur d'audit.

Présente les résultats sous forme de tableau comparatif.

Indique précisément les branches et commits comparés. Ne confonds pas le contenu de release avec la version effectivement déployée en RECETTE si cette dernière ne peut pas être vérifiée.

## 3. Cartographie exhaustive des HUB multi-objets

Parcours l'ensemble des configurations JSON HUB disponibles.

Regroupe les configurations par table HUB physique cible, indépendamment du nom du répertoire de l'objet.

Pour chaque HUB, identifie :

- Le nom de la table physique cible.
- Les objets de configuration qui l'alimentent.
- Les chemins des fichiers JSON correspondants.
- Les valeurs exactes de `dest_table_name`.
- Les valeurs de `appli_source`.
- Les valeurs de `suffixe_base_source`.
- Les tables sources.
- Les mappings des Business Keys.
- Les filtres appliqués.
- Les différences entre INIT et chargement récurrent.
- Le nombre total de sources distinctes.

Distingue trois situations :

1. HUB alimenté par une seule source.
2. HUB alimenté par plusieurs sources déclarées dans un même objet de configuration.
3. HUB alimenté par plusieurs sources réparties entre différents objets de configuration.

Produis cette cartographie pour notre branche feature et pour release.

Accorde une attention particulière aux objets `operation`, `position_quot` et à leurs variantes CACEIS et SIGMA clients externes, sans limiter l'investigation à ces seuls objets.

## 4. Analyse précise du moteur d'audit actuel

Retrace la chaîne complète de résolution des configurations lors des exécutions :

- `-b operation`
- `-b operation_caceis`
- `-b operation_sigma_cliext`, si disponible
- `-b all`

Analyse notamment :

- Le script KSH de lancement de l'audit.
- Les fichiers JSON transmis au traitement Spark.
- `config_loader.py`.
- `control_logic.py`.
- `load_source_hub_references`.
- `_run_source_delta_controls`.
- Les mécanismes de regroupement des sources par HUB cible.
- Les mécanismes de déduplication des contrôles.

Réponds précisément aux questions suivantes :

- À quel moment le moteur perd-il la visibilité sur les objets frères ?
- L'exécution `-b all` permet-elle réellement une vision globale des sources ou exécute-t-elle simplement des audits indépendants ?
- Un même HUB physique peut-il être audité plusieurs fois avec des populations sources différentes ?
- Les contrôles `HUB_COUNT_GLOBAL`, `HUB_COUNT_DISTINCT` et `HUB_DUPLICATES` sont-ils également exécutés plusieurs fois pour un même HUB ?
- Quels sont les impacts sur `AUDIT_TEST`, `AUDIT_RUN`, `AUDIT_RESULT` et `AUDIT_DETAIL` ?
- Comment le dashboard restitue-t-il actuellement les résultats concernant un HUB partagé entre plusieurs objets ?
- Les autres contrôles sources, notamment `SOURCE_BK_ABSENT_HUB`, sont-ils concernés par cette problématique ou restent-ils pertinents à l'échelle de chaque source ?

## 5. Requalification des 23 KO positifs en RECETTE

Reprends les résultats disponibles de la campagne d'audit du 15 décembre 2026.

Pour chacun des 23 KO positifs du contrôle `SOURCE_COUNT_DELTA_HUB`, cherche à déterminer s'il est potentiellement expliqué par :

- Un décalage entre notre branche feature et release.
- Un HUB alimenté par plusieurs objets de configuration.
- Une source non prise en compte par l'audit.
- Une différence de filtre ou de mapping.
- Une différence de profondeur historique.
- Une véritable anomalie de données.
- Une cause encore indéterminée.

Plusieurs causes peuvent coexister pour un même HUB.

Produis un tableau contenant :

| Objet audité | HUB physique | DELTA observé | Sources vues par l'audit | Sources identifiées dans release | Cause probable | Niveau de confirmation |
|---|---|---|---|---|---|---|

Ne considère pas automatiquement tous les DELTA positifs comme des anomalies de données.

Si les résultats nécessaires ne sont pas disponibles dans les documents ou fichiers existants, indique les requêtes Hive/Impala qui permettraient de poursuivre l'investigation, sans les exécuter.

## 6. Étude des solutions techniques possibles

Étudie les différentes approches permettant de résoudre cette problématique, notamment :

### Option A — Synchronisation des configurations Git

Évalue ce que résoudrait une mise à jour de notre branche feature depuis release et les problèmes qui subsisteraient après cette synchronisation.

### Option B — Résolution globale des sources par HUB physique

Étudie la possibilité de construire un registre global des configurations HUB permettant au moteur d'identifier automatiquement tous les objets alimentant une même table physique.

Analyse :

- L'emplacement pertinent de cette logique.
- Les modifications nécessaires dans le KSH et le chargement des configurations.
- La compatibilité avec les exécutions `-b objet` et `-b all`.
- La conservation des mappings et filtres propres à chaque source.
- La déduplication des Business Keys entre sources.
- La déduplication des contrôles et des résultats d'audit.
- Les impacts sur les performances Spark.
- Les impacts sur les quatre tables AUDIT.
- Les impacts sur le dashboard et la future exploitation des résultats par Gamera.
- La compatibilité avec les contrôles existants.
- Les risques de régression.

### Option C — Configuration dédiée au moteur d'audit

Évalue la pertinence d'un référentiel spécifique à l'audit permettant de déclarer les relations entre HUB physiques, objets et sources, sans modifier les configurations applicatives de chargement.

### Option D — Évolution de la sémantique du DELTA HUB

Évalue dans quelles situations le DELTA HUB pourrait devenir informatif plutôt que KO, notamment lorsque l'exhaustivité ou la comparabilité historique des populations ne peut pas être garantie.

Compare les quatre approches en matière de robustesse, maintenabilité, évolutivité, complexité et pertinence fonctionnelle.

Propose une recommandation argumentée, sans implémenter de solution.

## 7. Restitution attendue

Je souhaite obtenir un bilan structuré comprenant :

- Un diagnostic précis de la situation actuelle.
- La comparaison des configurations entre feature et release.
- La cartographie exhaustive des HUB multi-sources et multi-objets.
- L'analyse des limites actuelles du moteur d'audit.
- La requalification des KO de RECETTE.
- L'analyse comparative des solutions possibles.
- Une recommandation technique argumentée.
- Les questions fonctionnelles à soumettre à la MOA.
- Un plan de travail pour la prochaine évolution du moteur.
- Les scénarios de tests nécessaires pour valider la future solution.

## Consignes importantes

Cette investigation doit être exclusivement réalisée en lecture seule.

- Ne modifie aucun fichier.
- Ne modifie aucun JSON applicatif.
- Ne change pas de branche et ne réalise aucun merge ou rebase.
- Ne lance aucun traitement Spark.
- N'exécute aucune requête sur les bases.
-
