# DF6DFM-75 — Simplification et rationalisation du fichier de tests unitaires

Nous venons de terminer la suppression des quatre contrôles SOURCE_COUNT_DELTA_* du moteur d'audit.

Le moteur comporte désormais 27 test_id fonctionnels et les 90 tests unitaires du moteur ont été validés lors de la dernière intervention.

Je souhaite maintenant simplifier et réduire significativement la taille du fichier :

test/test_json_generation_tool/test_raw_vault_counting_controls.py

Ce fichier dépasse actuellement les 3 000 lignes.

L'objectif est de conserver uniquement les tests nécessaires, pertinents et représentatifs des comportements du moteur, tout en supprimant les redondances et la complexité inutile.

Tu peux procéder directement à l'analyse, aux modifications et aux validations locales.

## 1. Analyse des tests existants

Avant toute modification, analyse l'intégralité du fichier de tests et identifie :

- Les tests indispensables à la validation fonctionnelle du moteur.
- Les tests de non-régression associés aux anomalies précédemment rencontrées.
- Les tests couvrant des cas limites pertinents.
- Les tests redondants ou presque identiques.
- Les tests vérifiant plusieurs fois un même comportement.
- Les tests devenus inutiles après suppression des DELTA.
- Les tests excessivement détaillés par rapport à leur valeur fonctionnelle.
- Les tests portant sur des détails internes d'implémentation sans réelle valeur de non-régression.
- Les répétitions dans les jeux de données Spark, configurations JSON, fixtures, helpers et assertions.

Utilise l'état actuel du working tree comme référence, y compris les modifications non commitées de notre dernière intervention.

## 2. Travail de simplification attendu

### Suppression des tests inutiles

Supprime les tests dont la couverture fonctionnelle est déjà assurée par d'autres tests.

Supprime les scénarios obsolètes, les duplications et les variantes qui n'apportent aucune garantie fonctionnelle supplémentaire.

Ne conserve pas plusieurs tests distincts lorsqu'un seul scénario représentatif ou un test paramétré suffit à garantir le même comportement.

### Mutualisation et paramétrisation

Utilise lorsque cela est pertinent :

- pytest.mark.parametrize.
- Des fixtures simples et réutilisables.
- Des helpers communs pour la construction des configurations JSON.
- Des helpers communs pour la création des DataFrames.
- Des fonctions communes pour récupérer et vérifier les résultats des contrôles.
- Des assertions mutualisées lorsque leur logique est identique.

Réduis les répétitions de code entre les tests HUB, LINK, SAT et MAS.

Évite cependant de créer des abstractions complexes qui rendraient les tests difficiles à comprendre.

### Simplification des jeux de données

Privilégie des jeux de données synthétiques minimaux.

- Utilise uniquement les colonnes nécessaires au scénario.
- Réduis le nombre de lignes lorsque le volume n'est pas le comportement testé.
- Évite les configurations JSON inutilement longues.
- Évite de reconstruire plusieurs fois les mêmes données.
- Conserve les types, les valeurs NULL et les particularités nécessaires aux cas métier.

Par exemple, un scénario utilisant 600 BK sources et 1 000 BK HUB peut être réduit à 3 BK sources et 5 BK HUB si le comportement testé reste strictement identique.

Conserve les volumes réels nécessaires aux tests de plafonnement ou de seuils.

### Nettoyage du code

Supprime également :

- Les imports inutilisés.
- Les helpers devenus orphelins.
- Les fixtures inutilisées.
- Les constantes obsolètes.
- Les commentaires redondants.
- Les assertions répétitives sans valeur supplémentaire.

## 3. Couverture fonctionnelle à préserver impérativement

La simplification doit conserver une couverture pertinente des familles suivantes.

### Configurations

- Lecture des configurations JSON.
- Résolution des sources et des cibles.
- Mappings et filtres.
- Résolution des tables historiques.
- Gestion des configurations multi-sources.

### Comptages

- COUNT_GLOBAL et COUNT_DISTINCT côté Vault.
- SOURCE_COUNT_GLOBAL et SOURCE_COUNT_DISTINCT.
- Respect des clés d'unicité HUB, LINK, SAT et MAS.
- Gestion des tables vides.

### Unicité et intégrité référentielle

- Détection des doublons.
- Relations HUB, LINK, SAT et MAS.
- Détection des clés orphelines.

### Complétude SOURCE → VAULT

- Présence de toutes les clés attendues.
- Détection des clés et tuples manquants.
- HUB partagé contenant davantage de clés que la source.
- Compensation des cardinalités avec des clés manquantes.
- Plusieurs sources déclarées dans un même objet.

### Cas techniques sensibles

- Business Keys composites.
- Gestion des NULL et valeurs par défaut.
- Hash Keys et Hash Diff.
- Discriminants MAS.
- Comparaisons null-safe.
- Diagnostics HDIFF.
- Identification des colonnes divergentes.

### Gestion des résultats

- Statuts OK, KO et ERROR.
- Priorité des statuts.
- Isolation des erreurs techniques.
- Poursuite de l'audit après erreur individuelle.
- Persistance et cohérence des résultats.
- Plafonnement des détails.
- Déduplication du catalogue lorsque cette logique est couverte par le fichier.

### Suppression des DELTA

Conserve une vérification de non-régression garantissant l'absence des quatre SOURCE_COUNT_DELTA dans les nouvelles exécutions.

Évite de multiplier les tests exclusivement consacrés à cette suppression lorsque les mêmes garanties peuvent être centralisées.

Accorde une attention particulière aux neuf tests ajoutés lors de la dernière intervention : vérifie lesquels peuvent être intégrés aux scénarios existants, mutualisés ou simplifiés.

## 4. Objectif de réduction

Cherche une réduction réelle et significative de la taille du fichier, idéalement de 30 à 50 % si cela est possible sans dégrader les garanties fonctionnelles.

Cette cible est indicative.

Le nombre de tests peut diminuer si les scénarios supprimés sont réellement redondants.

La conservation artificielle des 90 tests actuels n'est pas un objectif.

En revanche :

- Ne supprime pas un test pertinent pour atteindre un objectif de réduction.
- Ne supprime pas une assertion importante simplement pour raccourcir le code.
- Ne déplace pas artificiellement du code dans d'autres fichiers.
- Ne compacte pas excessivement le formatage.
- Ne remplace pas la complexité actuelle par une nouvelle sur-ingénierie des fixtures et helpers.
- Ne considère pas deux tests comme équivalents uniquement parce qu'ils exécutent les mêmes lignes de code.

Privilégie un fichier lisible, organisé et facilement maintenable par un autre Data Engineer.

## 5. Périmètre strict de modification

Modifie uniquement :

test/test_json_generation_tool/test_raw_vault_counting_controls.py

Ne modifie aucun autre fichier.

En particulier, ne touche pas :

- Au moteur d'audit dans src/Tools/raw_vault_tests/.
- Au dashboard et à ses tests.
- Aux tests de l'Analyzer.
- Aux autres tests applicatifs.
- Au pyproject.toml.
- Aux configurations JSON applicatives.
- Au KSH.
- Aux dépendances.
- Aux configurations CI/CD.
- Au venv.
- Au répertoire df6-data/.

Préserve toutes les modifications locales réalisées lors de l'intervention précédente.

Ne modifie pas les seuils de couverture.

N'utilise pas skip, xfail ou des mocks artificiels pour contourner les validations existantes.

## 6. Validations obligatoires

Avant modification, relève l'état de référence :

- Nombre de lignes.
- Nombre de fonctions de tests.
- Nombre de cas collectés par pytest.
- Nombre de fixtures et helpers.
- Couverture du moteur si l'outillage local le permet.

Après modification :

- Exécute l'intégralité des tests du fichier simplifié.
- Vérifie que tous les tests conservés passent.
- Vérifie la couverture avant et après lorsque cela est possible.
- Vérifie que chacun des 27 test_id conserve une couverture pertinente ou signale les lacunes existantes.
- Vérifie les comportements métier sensibles indépendamment du taux de couverture des lignes.
- Vérifie la syntaxe et la qualité statique du fichier.
- Vérifie le respect des conventions de formatage du projet.
- Vérifie le git diff avant/après cette intervention.

Les tests PySpark locaux sur données synthétiques sont autorisés.

Ne lance aucun traitement Spark sur le cluster, aucune campagne d'audit applicative et aucune requête sur les bases partagées.

Si certaines validations sont impossibles, indique-le explicitement.

## 7. Bilan final attendu

Fournis un bilan synthétique avec le tableau suivant :

| Indicateur | Avant | Après | Évolution |
|---|---:|---:|---:|
| Nombre de lignes | | | |
| Fonctions de tests | | | |
| Cas collectés par pytest | | | |
| Fixtures | | | |
| Helpers | | | |
| Tests réussis | | | |
| Tests échoués | | | |
| Couverture du moteur | | | |
| Durée d'exécution comparable | | | |

Présente également :

- Les principales simplifications réalisées.
- Les redondances supprimées.
- Les tests fusionnés et paramétrés.
- Les tests supprimés avec justification et indication du scénario restant qui couvre leur comportement.
- Les tests de non-régression conservés.
- Les éventuelles différences de couverture.
- Les risques résiduels.
- Le résultat de git status.

Si une perte de couverture fonctionnelle est identifiée, corrige-la avant de terminer.

## 8. Consigne finale

Ne réalise aucun commit, push, merge, rebase ou changement de branche.

Laisse les modifications dans le working tree pour notre revue.

Notre objectif est d'obtenir une suite de tests proportionnée à notre moteur d'audit, robuste, concise et maintenable, en conservant uniquement ce qui apporte une véritable garantie fonctionnelle ou technique.
