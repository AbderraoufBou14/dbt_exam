Dans le cadre du ticket **DF6DFM-75 — Tests fonctionnels automatisés du Raw Vault DF6**, nous avons récemment travaillé sur l'ajout de trois nouveaux `test_id` pour couvrir les besoins de comptage côté source et de comparaison des volumes entre les sources et le Raw Vault.

Je souhaite transmettre à ChatGPT un bilan technique et fonctionnel détaillé de cette évolution afin de poursuivre notre collaboration.

Appuie-toi sur nos échanges précédents, le code actuel, les modifications réalisées et les résultats des tests.

### 1. Contexte et besoin fonctionnel

- Quel besoin initial n'était pas couvert par les contrôles existants ?
- Pourquoi avons-nous ajouté ces nouveaux contrôles ?
- Quelle est leur complémentarité avec les contrôles de comptage et de qualité déjà existants ?

### 2. Nouveaux contrôles implémentés

Pour chacun des trois nouveaux `test_id`, précise :

- Identifiant exact.
- Objectif fonctionnel.
- Composants Data Vault concernés.
- Population source et population cible.
- Granularité du comptage et clés utilisées.
- Algorithme de calcul.
- Signification de `value` et conditions des statuts OK, KO et ERROR.
- Informations persistées dans les quatre tables d'audit.
- Exemple simple avec des données fictives.

Distingue les contrôles réellement nouveaux de ceux qui existaient déjà ou ont été modifiés.

### 3. Focus approfondi sur SOURCE_COUNT_DELTA_HUB

Explique en détail :

- La logique initialement envisagée.
- La formule de calcul du delta.
- Le comportement dans le cas des HUB multisources.
- La prise en compte des BK simples et composites, des mappings et des filtres source.
- Les différences éventuelles de périmètre entre les données historiques de la source et celles du HUB.
- Les difficultés fonctionnelles et techniques réellement rencontrées.
- Les cas concrets qui ont mis en évidence ces difficultés.
- Les différentes solutions étudiées, leurs avantages et leurs limites.
- Les solutions écartées et les raisons de leur abandon.
- La solution actuellement retenue et son état d'implémentation.
- Les éventuelles problématiques toujours ouvertes.

Explique notamment dans quelles situations un delta nul peut masquer des différences entre les ensembles de clés source et HUB, et comment ce contrôle s'articule avec `SOURCE_BK_ABSENT_HUB`.

### 4. Impacts techniques de cette évolution

- Fichiers et fonctions créés ou modifiés.
- Modifications apportées à la logique du moteur.
- Impacts sur `AUDIT_TEST`, `AUDIT_RUN`, `AUDIT_RESULT` et `AUDIT_DETAIL`.
- Impacts éventuels sur `key_values` et le dashboard Streamlit.
- Impacts éventuels sur les performances Spark.
- Compatibilité avec les contrôles existants.

### 5. Tests et validations

- Tests unitaires ajoutés ou modifiés.
- Scénarios fonctionnels couverts.
- Validations réalisées en DEV et via Hue.
- Résultats obtenus et anomalies constatées.
- Cas limites restant à tester.

### 6. État actuel des travaux

Termine par un tableau distinguant :

- Travaux terminés et validés.
- Travaux implémentés mais restant à valider.
- Décisions techniques prises.
- Problématiques non résolues.
- Prochaines étapes envisagées.

### Consignes

Produis un compte rendu Markdown détaillé, autonome et factuel.

Ne te limite pas à décrire la dernière version du code : restitue également le cheminement de notre réflexion, les difficultés rencontrées et les arbitrages effectués, particulièrement autour de `SOURCE_COUNT_DELTA_HUB`.

Distingue clairement les faits vérifiés, les hypothèses, les décisions et les propositions non implémentées.

Travaille exclusivement en lecture seule. Ne modifie aucun fichier, ne lance aucun traitement et n'effectue aucun commit.
