# DF6DFM-75 — Étude de faisabilité des DELTA informatifs dérivés des comptages existants

Dans la continuité de ton dernier bilan technique et fonctionnel du moteur d'audit post-merge, nous avons commencé nos arbitrages concernant la stabilisation du moteur.

## 1. Orientation fonctionnelle retenue

Nous avons retenu les principes suivants :

- Intégrité structurelle du Vault : contrôles stricts.
- Complétude SOURCE → VAULT : contrôles stricts, notamment les ABSENT.
- Surveillance volumétrique : indicateurs informatifs.
- Limitation des calculs Spark supplémentaires.
- Conservation autant que possible de l'architecture actuelle.

Nous étudions actuellement un compromis concernant les quatre contrôles :

- SOURCE_COUNT_DELTA_HUB
- SOURCE_COUNT_DELTA_LINK
- SOURCE_COUNT_DELTA_SAT
- SOURCE_COUNT_DELTA_MAS

L'idée serait de conserver les DELTA comme indicateurs informatifs dans AUDIT_RESULT, mais de les dériver directement des comptages distincts déjà calculés par le moteur.

L'objectif serait de supprimer les recalculs Spark, les anti-jointures inverses et la production des détails spécifiques aux DELTA.

Nous souhaitons conserver les contrôles ABSENT et leurs diagnostics actuels sans modification.

Avant de valider cette orientation, je souhaite une étude de faisabilité technique ciblée.

## 2. Disponibilité des métriques existantes

Analyse précisément dans control_logic.py :

- _run_table_counting_controls
- _run_source_counting_controls
- _run_source_delta_controls
- execute_counting_controls
- _RunContext
- Les structures de données contenant les résultats intermédiaires.

Vérifie les noms exacts des fonctions dans la version actuelle.

Réponds aux questions suivantes :

- À quel moment les COUNT_DISTINCT Vault sont-ils calculés ?
- À quel moment les SOURCE_COUNT_DISTINCT sont-ils calculés ?
- Ces résultats sont-ils déjà disponibles en mémoire au moment de l'exécution des DELTA ?
- Sous quelle forme sont-ils conservés (int Python, dataclass, liste de résultats, DataFrame, autre) ?
- Peut-on récupérer leurs valeurs sans déclencher de nouvelle action Spark ?
- Les DELTA actuels réutilisent-ils déjà certains de ces résultats ou recalculent-ils systématiquement les cardinalités ?
- Peut-on effectuer une simple soustraction en Python à partir des résultats existants ?

Identifie précisément les éventuels calculs redondants.

## 3. Compatibilité des granularités

Pour chaque composant HUB, LINK, SAT et MAS, compare les expressions réellement utilisées par :

- {COMPONENT}_COUNT_DISTINCT
- SOURCE_COUNT_DISTINCT
- SOURCE_COUNT_DELTA_{COMPONENT}

Produis un tableau :

| Composant | Clés COUNT_DISTINCT Vault | Clés SOURCE_COUNT_DISTINCT | Clés DELTA actuel | Équivalence | Réutilisation possible |

Vérifie notamment :

- Les HK.
- Les BK composites.
- Les HDIFF.
- Les discriminants MAS.
- Les mappings.
- Les filtres.
- Les conversions de types.
- Les valeurs NULL.
- Les règles de déduplication.
- Les éventuelles différences de population.

Porte une attention particulière au HUB, où le COUNT_DISTINCT Vault semble reposer sur la HK alors que le DELTA actuel compare les BK composites.

Détermine si la réutilisation des comptages existants est strictement équivalente au calcul actuel, équivalente sous certaines hypothèses ou fonctionnellement différente.

Ne présuppose pas l'équivalence HK/BK.

## 4. Association des métriques sources et cibles

Vérifie si les métadonnées actuellement disponibles permettent d'associer sans ambiguïté un comptage source à un comptage Vault.

Analyse notamment :

- test_id
- component
- target_table_name
- target_physical_table_name
- source_table_name
- object_name
- run_id
- Les autres attributs éventuellement nécessaires.

Détermine s'il serait possible de construire simplement un dictionnaire Python temporaire ou d'exploiter les résultats existants pour retrouver les bonnes cardinalités.

Exemple conceptuel :

vault_count = existing_vault_counts[...]
source_count = existing_source_counts[...]
delta = vault_count - source_count

Identifie les risques de mauvaise association, de collision, de métriques manquantes ou de comptages en ERROR.

## 5. Gestion des composants multi-sources

Étudie séparément les situations suivantes :

1. HUB mono-source.
2. HUB multi-sources dans un même objet.
3. HUB multi-sources réparties entre plusieurs objets.
4. LINK mono-source.
5. LINK multi-sources.
6. SAT mono-source.
7. MAS mono-source.

Nous savons qu'une union distincte de plusieurs sources ne peut généralement pas être reconstruite à partir de la somme des cardinalités individuelles.

Pour chaque situation, détermine :

- Si un DELTA dérivé est techniquement calculable.
- S'il est fonctionnellement pertinent.
- S'il est équivalent au DELTA actuellement calculé.
- S'il nécessite une nouvelle action Spark.
- S'il serait préférable de ne pas produire de DELTA.

Évalue également si le moteur peut identifier qu'une cible est partagée entre plusieurs objets avec les seules informations dont il dispose actuellement.

Nous ne souhaitons pas introduire un registre global des sources, une liste de HUB codée en dur ou de nouvelles configurations simplement pour faire fonctionner cette solution.

## 6. Impacts techniques d'une simplification

Étudie la possibilité de remplacer la logique actuelle des DELTA par des indicateurs dérivés des résultats de comptage existants.

Les objectifs seraient :

- Aucune nouvelle lecture Hive.
- Aucune nouvelle action Spark dédiée aux DELTA.
- Aucun nouveau COUNT DISTINCT dédié aux DELTA.
- Aucune anti-jointure inverse spécifique aux DELTA.
- Aucun détail supplémentaire dans AUDIT_DETAIL pour les DELTA.
- Conservation des test_id DELTA pertinents.
- Conservation de leur valeur signée dans AUDIT_RESULT.
- Aucun impact fonctionnel KO lorsque le calcul aboutit.
- Conservation des ERROR techniques.
- Aucun changement des contrôles ABSENT existants.
- Aucun changement des JSON applicatifs.
- Aucun changement du KSH si possible.
- Conservation des quatre schémas AUDIT si possible.

Analyse les impacts sur :

- control_logic.py
- models.py
- audit_store.py
- Le dashboard Streamlit.
- Les tests unitaires.
- La compatibilité avec les anciens résultats historisés.
- La future consommation par Gamera.

Vérifie notamment si le mécanisme informatif déjà utilisé par les COUNT peut être réutilisé sans introduire un nouveau statut, tout en permettant de distinguer clairement un indicateur d'un contrôle de conformité.

## 7. Gains potentiels de performance

Identifie les opérations Spark qui pourraient réellement être supprimées par cette simplification.

Compare la logique actuelle et la logique envisagée :

| Opération | Actuellement | Après simplification | Gain potentiel |

Distingue les lectures, actions Spark, agrégations, shuffles, unions, anti-jointures et persistances de détails.

Ne fournis pas de gains chiffrés en temps ou en ressources sans mesures réelles.

## 8. Verdict attendu

Fournis une recommandation indépendante pour chaque DELTA.

| Contrôle | Métriques déjà disponibles | Granularité compatible | Calcul sans Spark supplémentaire | Pertinence fonctionnelle | Recommandation |
|---|---|---|---|---|---|
| DELTA_HUB | | | | | |
| DELTA_LINK | | | | | |
| DELTA_SAT | | | | | |
| DELTA_MAS | | | | | |

Compare ensuite trois approches :

- Option A : suppression complète des quatre contrôles DELTA du moteur.
- Option B : conservation des calculs actuels avec un comportement informatif.
- Option AB : conservation uniquement des DELTA informatifs dérivables des métriques existantes, sans calcul Spark supplémentaire.

Donne ton avis sur le meilleur compromis entre simplicité, pertinence fonctionnelle, performance et maintenabilité.

Si l'option AB introduit davantage de complexité que de bénéfices, indique-le clairement.

Si elle est réalisable, propose un pseudo-code minimal illustrant son intégration dans l'architecture actuelle et identifie les fonctions à modifier ou supprimer.

## Consignes

- Investigation exclusivement en lecture seule.
- Aucune modification du code.
- Aucun changement de configuration.
- Aucun commit.
- Aucun lancement Spark.
- Aucune requête Hive ou Impala.
- Aucun lancement de tests.
- Aucune implémentation pour le moment.

Justifie les conclusions par des références précises aux fichiers, fonctions et numéros de ligne.

Reste ciblé sur cette étude de faisabilité. Il est inutile de reproduire le bilan général précédent.

Nous prendrons la décision finale après analyse de ton retour.
