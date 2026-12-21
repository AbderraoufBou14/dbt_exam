# DF6DFM-75 — Bilan technique et fonctionnel approfondi avant stabilisation du moteur d'audit

Nous arrivons à une étape importante du développement de notre moteur de contrôles automatisés du Raw Vault DF6.

Nous souhaitons maintenant stabiliser son fonctionnement, évaluer la pertinence des derniers contrôles ajoutés et limiter les évolutions techniques au strict nécessaire.

Avant de prendre une décision d'architecture ou d'implémentation, je souhaite obtenir un dernier bilan approfondi, factuel et critique du moteur dans son état actuel.

Ce bilan sera transmis à un autre assistant IA avec lequel nous travaillons sur la conception fonctionnelle et technique du moteur.

## 0. Contexte et état de référence

Nous avons récemment effectué un merge de la branche release dans notre branche feature du ticket DF6DFM-75.

Les précédentes investigations ont notamment mis en évidence :

- Des configurations supplémentaires dans release.
- Des HUB physiques alimentés par plusieurs objets de configuration.
- Une union des sources actuellement limitée au périmètre d'un objet.
- Des KO potentiellement injustifiés sur SOURCE_COUNT_DELTA_HUB.
- Une possible répétition des contrôles Vault sur les HUB partagés.
- Une interrogation sur la pertinence fonctionnelle des contrôles de réconciliation volumétrique.

Prends connaissance des documents de passation et d'investigation du ticket 75 ainsi que des documents pertinents disponibles dans ~/contexte_ia/.

Utilise prioritairement le code actuel de notre branche après merge comme source de vérité technique.

Vérifie les conclusions des investigations précédentes sans les considérer automatiquement comme acquises.

Indique la branche, le commit HEAD, le dernier merge et le périmètre exact étudié.

---

## 1. Architecture et fonctionnement de bout en bout

Je souhaite comprendre précisément toute la chaîne d'exécution du moteur actuel.

Retrace le fonctionnement depuis le lancement du KSH jusqu'à la restitution des résultats dans le dashboard.

Analyse notamment :

- DDDF6AJR1_RAW_VAULT_AUDIT.KSH
- Les scripts et fonctions shell appelés.
- controls.py
- engine.py
- models.py
- config_loader.py
- analyzer.py
- control_logic.py
- audit_store.py
- Le dashboard Streamlit.
- Tout autre composant nécessaire à la compréhension.

Pour chaque composant, explique :

- Sa responsabilité.
- Ses entrées et sorties.
- Les principales fonctions appelées.
- Les structures de données manipulées.
- Les informations transmises au composant suivant.
- Les informations éventuellement perdues au cours du traitement.

Fournis un schéma de la chaîne d'appels et une représentation simplifiée de la logique d'exécution.

---

## 2. Fonctionnement exact du KSH et granularité d'exécution

Analyse intégralement le KSH d'audit, notamment la construction et l'exploitation de RAW_VAULT_BRANCHES.

Retrace séparément les quatre scénarios suivants :

- -b operation
- -b operation_caceis
- -b operation,operation_caceis
- -b all

Pour chacun, précise :

- Comment sont sélectionnés les répertoires.
- Quels JSON sont récupérés.
- Comment sont construits _CONFIG_DIR et _JSON_FILE.
- Comment fonctionnent --files, --config-path et --object-name.
- Quels fichiers sont effectivement accessibles au driver Spark.
- Combien de spark3-submit sont déclenchés.
- Combien d'applications Spark sont soumises.
- Si les exécutions sont séquentielles ou parallèles.
- Si les applications partagent un contexte, des métadonnées ou des DataFrames.
- Combien de run_id sont générés.
- Comment sont gérés les échecs individuels lors d'un -b all.
- Comment sont déterminés les codes retour techniques et les statuts fonctionnels.

Explique également la différence entre le code du dépôt local, le packaging, les configurations distribuées et le code réellement exécuté par Spark.

Identifie précisément l'endroit où la visibilité globale sur les objets est conservée ou perdue.

---

## 3. Inventaire exhaustif des contrôles du moteur

Produis un catalogue exhaustif de tous les test_id actuellement implémentés, anciens et nouveaux, y compris les contrôles générés dynamiquement.

Pour chaque contrôle, renseigne :

| test_id | Composant | Objectif fonctionnel | Population contrôlée | Granularité | Algorithme | Valeur retournée | Condition OK/KO | Détail produit |

Précise notamment :

- Le nombre exact de familles de contrôles.
- Le nombre exact de patterns de test_id.
- Les contrôles effectivement exécutés selon les composants.
- Les contrôles conditionnels ou désactivés.
- Les contrôles purement informatifs.
- Les contrôles entraînant un KO.
- Les contrôles susceptibles de mesurer plusieurs fois la même anomalie.
- Les contrôles dépendant d'autres contrôles.

Classe ensuite les contrôles selon leur nature :

1. Intégrité structurelle du Vault.
2. Unicité et déduplication.
3. Intégrité référentielle.
4. Complétude du chargement source vers Vault.
5. Réconciliation des populations.
6. Monitoring volumétrique.
7. Autres catégories réellement identifiées.

Je souhaite comprendre ce que garantit réellement chaque contrôle et ce qu'il ne permet pas de garantir.

---

## 4. Analyse approfondie de la résolution des configurations

Explique précisément comment le moteur construit ses références sources et cibles.

Analyse notamment :

- La lecture des JSON HUB, LINK, SAT et MAS.
- La résolution des noms logiques et physiques.
- Les mappings cles_src.
- Les filtres appliqués aux sources.
- Les transformations et expressions de calcul des clés.
- La gestion des clés composites.
- La gestion des valeurs NULL.
- La gestion des discriminants MAS.
- La construction des Hash Keys et Hash Diff.
- La résolution des tables _delta et _delta_histo.
- Les exceptions concernant les sources sans historique.
- L'utilisation effective des configurations INIT et récurrentes.
- L'impact réel du paramètre de date -d sur les populations contrôlées.

Analyse explicitement :

- seen_dest_tables
- load_source_hub_references
- _resolve_control_targets
- _run_table_counting_controls
- _run_source_hub_controls
- _run_source_delta_controls

Vérifie les noms exacts et les éventuelles évolutions de ces fonctions.

Identifie les mécanismes de déduplication existants et précise la portée de chacun :

- Une configuration JSON.
- Un objet.
- Une application Spark.
- Une campagne complète.
- Une table physique.

Vérifie également dans quelle mesure le moteur d'audit reproduit exactement les règles du moteur de chargement Raw Vault.

Identifie les divergences éventuelles susceptibles de produire des faux positifs ou des faux négatifs.

---

## 5. Cartographie actualisée des HUB après merge

À partir des configurations actuelles de notre branche 75 après merge, reconstruis la cartographie exhaustive des HUB.

Distingue :

- HUB mono-source.
- HUB multi-sources dans un même objet.
- HUB multi-sources réparties entre plusieurs objets.
- HUB combinant les deux situations.

Pour chaque HUB, indique :

| HUB physique | Objets de configuration | Nombre d'objets | Sources | Nombre de sources | Mappings BK | Filtres |

Accorde une attention particulière à :

- hrv_operation
- hrv_position
- hrv_couru
- hrv_flux_financiers
- hrv_instrument
- hrv_portefeuille
- hrv_tiers

Vérifie également si cette problématique de tables physiques partagées existe pour les LINK, SAT et MAS.

Fournis les nombres exacts d'objets, de HUB physiques distincts, de références sources et de HUB partagés.

Corrige les éventuelles incohérences de comptage des bilans précédents.

---

## 6. Étude de cas complète de l'objet operation

Je souhaite une simulation détaillée du fonctionnement actuel du moteur pour :

- operation
- operation_caceis
- operation_sigma_cliext

Retrace séparément chaque exécution.

Pour chaque objet, indique :

- Les JSON chargés.
- Les sources visibles par le moteur.
- Les mappings et filtres.
- Les tables physiques contrôlées.
- Les contrôles exécutés.
- Les populations comparées.
- Les contrôles répétés.
- Les résultats attendus dans les quatre tables AUDIT.
- La restitution dans le dashboard.

Explique ensuite ce qui se produit lors d'un -b all contenant ces trois objets.

Reprends les chiffres documentés lors des investigations précédentes en RECETTE et vérifie leur cohérence :

- Cardinalité du HUB.
- Cardinalités distinctes par source.
- Cardinalité après union.
- DELTA obtenus par objet.
- Chevauchements entre les sources.

Justifie les éventuelles différences de chiffres entre les investigations, notamment les effets des filtres, des dates et des populations utilisées.

Ne fabrique aucune valeur manquante.

---

## 7. Analyse critique des contrôles SOURCE_COUNT_DELTA

Cette section est prioritaire pour notre prochaine décision.

Nous souhaitons déterminer si les contrôles suivants apportent une réelle valeur fonctionnelle dans notre contexte Data Vault :

- SOURCE_COUNT_DELTA_HUB
- SOURCE_COUNT_DELTA_LINK
- SOURCE_COUNT_DELTA_SAT
- SOURCE_COUNT_DELTA_MAS

Analyse chacun séparément.

Pour chaque contrôle, explique :

- La formule exacte actuellement implémentée.
- La granularité de comparaison.
- La population source utilisée.
- La population Vault utilisée.
- Le sens de comparaison.
- La signification fonctionnelle d'un DELTA positif.
- La signification fonctionnelle d'un DELTA négatif.
- La signification fonctionnelle d'un DELTA nul.
- Les conditions nécessaires pour garantir une comparaison valide.
- Les situations légitimes dans lesquelles les cardinalités peuvent être différentes.
- Les faux positifs et faux négatifs possibles.
- Les anomalies détectables uniquement par ce contrôle.
- Les anomalies également détectées par les contrôles ABSENT existants.
- La valeur ajoutée réelle par rapport aux autres contrôles.
- Le coût Spark supplémentaire.

Prends notamment en compte les spécificités du Data Vault :

- HUB cumulatifs et multi-sources.
- Relations LINK.
- Historisation des SAT.
- Historisation et discriminants des MAS.
- Gestion des changements de Hash Diff.
- Réapparition d'une même valeur dans le temps.
- Déduplication.
- Différences de profondeur historique.
- Purges ou réinitialisations éventuelles.
- Sources snapshot.
- Filtres fonctionnels.
- Décalages temporels entre les chargements.

Ne généralise pas automatiquement les conclusions du DELTA HUB aux LINK, SAT et MAS.

---

## 8. Complétude SOURCE → VAULT et justification VAULT → SOURCE

Nous souhaitons clarifier la différence entre les trois objectifs suivants :

1. Vérifier que toutes les données sources attendues ont été intégrées dans le Vault.
2. Vérifier que toutes les données présentes dans le Vault sont justifiables par les sources disponibles.
3. Vérifier que les deux populations possèdent la même cardinalité.

Formalise ces trois objectifs avec les opérations ensemblistes appropriées :

- Source LEFT ANTI JOIN Vault.
- Vault LEFT ANTI JOIN Source.
- Différence des cardinalités distinctes.

Pour chaque composant HUB, LINK, SAT et MAS :

- Quels contrôles existants couvrent déjà ces objectifs ?
- Quelle est leur couverture réelle ?
- Quel est le risque de perte de données non détectée ?
- La présence d'une clé dans un HUB alimenté par plusieurs sources prouve-t-elle que le chargement d'une source particulière a été correctement exécuté ?
- Les contrôles ABSENT permettent-ils de détecter les pertes de versions historiques ?
- Quels scénarios peuvent produire un audit OK malgré une anomalie réelle ?
- Quels scénarios peuvent produire un audit KO malgré un chargement correct ?

Utilise de petits exemples de populations fictives pour illustrer les cas de compensation, de chevauchement et d'historisation.

L'objectif est de mesurer l'utilité marginale des contrôles DELTA par rapport à la couverture déjà assurée par les autres contrôles.

---

## 9. Répétition des contrôles et performances Spark

Analyse les conséquences de la granularité actuelle d'exécution par objet.

Identifie :

- Les contrôles exécutés plusieurs fois sur une même table physique.
- Les lectures répétées des mêmes tables Hive.
- Les COUNT et COUNT DISTINCT répétés.
- Les jointures et anti-jointures redondantes.
- Les opérations impliquant des shuffles.
- Les mécanismes de cache, persist et unpersist existants.
- Les possibilités de réutilisation des calculs déjà réalisés.
- Les optimisations déjà présentes dans le moteur.
- Les principales sources de consommation CPU, mémoire et I/O identifiables dans le code.

Quantifie, lorsque cela est possible par analyse statique :

- Le nombre théorique d'exécutions par objet.
- Le nombre de contrôles répétés par HUB physique.
- Les calculs supplémentaires induits par les derniers contrôles DELTA.

Distingue les coûts théoriques déduits du code des performances réellement mesurées.

Ne lance aucun benchmark.

---

## 10. Persistance, statuts et restitution des résultats

Analyse précisément les quatre tables :

- AUDIT_TEST
- AUDIT_RUN
- AUDIT_RESULT
- AUDIT_DETAIL

Pour chacune, précise :

- Son rôle et sa granularité.
- Son schéma actuel.
- Ses clés logiques.
- Ses relations avec les autres tables.
- Ses mécanismes d'écriture.
- Son partitionnement.
- Ses mécanismes de déduplication.
- La gestion des réexécutions.
- La gestion des résultats incomplets et des erreurs.

Analyse particulièrement :

- Le calcul des statuts OK, KO et des autres statuts existants.
- Le calcul du statut global d'un run.
- La distinction entre erreur technique et anomalie fonctionnelle.
- L'impact d'un seul contrôle KO sur le résultat global.
- L'interprétation de la colonne value selon le test_id.
- La gestion des valeurs négatives des DELTA.
- Le plafonnement des détails.
- L'impact des HUB partagés sur les résultats persistés.
- Les risques de double comptage dans le dashboard.

Explique également comment le dashboard sélectionne les runs, regroupe les résultats et calcule les indicateurs globaux.

Évalue les conséquences techniques et fonctionnelles si certains contrôles deviennent informatifs ou sont supprimés.

Précise si un comportement informatif existe déjà dans le moteur et s'il pourrait être réutilisé sans modifier les schémas des tables.

Prends en compte l'exploitation future des résultats par Gamera, sans inventer de contrat d'intégration non documenté.

---

## 11. État de la qualité du code et des tests après merge

Vérifie par lecture du dépôt :

- L'état actuel du pyproject.toml après résolution du conflit.
- Les éventuels problèmes de dépendances.
- Les évolutions de release susceptibles d'impacter le moteur d'audit.
- Les tests unitaires existants.
- Les tests du dashboard.
- Les cas fonctionnels couverts.
- Les cas limites non couverts.
- Les risques de régression.
- Les portions de code devenues inutiles ou redondantes.
- Les abstractions ou mécanismes dont la complexité semble excessive.

Distingue les tests présents dans le dépôt des tests effectivement exécutés et réussis lors des dernières validations documentées.

Je souhaite également ton appréciation critique concernant le risque d'over-engineering du moteur actuel.

---

## 12. Étude des scénarios de stabilisation

Notre objectif est de stabiliser le moteur avec un minimum de changements, en conservant autant que possible :

- L'architecture actuelle.
- Les scripts KSH.
- Les configurations applicatives de chargement.
- Les quatre tables AUDIT.
- Les contrôles existants qui apportent une valeur démontrée.
- La compatibilité avec le dashboard.
- La maintenabilité et les performances.

Ces éléments constituent des préférences de conception, pas des contraintes absolues si une évolution est réellement nécessaire.

Étudie objectivement les scénarios suivants.

### Scénario A — Conservation du fonctionnement actuel

Maintenir tous les contrôles et leurs statuts actuels.

### Scénario B — Suppression des quatre contrôles DELTA

Conserver les comptages sources, les comptages Vault et les contrôles ABSENT existants.

### Scénario C — DELTA informatifs

Conserver les écarts volumétriques sans les faire intervenir dans le statut KO global.

### Scénario D — Traitement différencié selon le composant

Conserver, rendre informatif, désactiver ou supprimer chaque DELTA selon sa pertinence réelle pour les HUB, LINK, SAT et MAS.

### Scénario E — Traitement conditionnel selon la comparabilité

Exécuter les contrôles stricts uniquement lorsque les conditions de comparabilité des populations sont garanties.

### Scénario F — Résolution globale des sources par HUB physique

Étudier la construction d'une vision globale des configurations pour les HUB partagés entre plusieurs objets.

### Scénario G — Autre approche plus simple

Propose une autre approche uniquement si elle permet de répondre au besoin avec une complexité moindre.

Pour chaque scénario, présente :

- Les garanties fonctionnelles.
- Les anomalies effectivement détectées.
- Les anomalies qui ne seraient plus détectées.
- Les faux positifs résiduels.
- Les impacts sur les performances.
- Les fichiers et fonctions à modifier.
- Les impacts sur la persistance.
- Les impacts sur le dashboard.
- Les impacts sur Gamera.
- Les tests à adapter.
- La complexité de réalisation.
- Les risques de régression.
- La charge de maintenance future.

Présente une matrice comparative synthétique.

Ne privilégie pas automatiquement la solution techniquement la plus complète.

---

## 13. Conclusion et aide à la décision

Termine le bilan avec les éléments suivants.

### A. Ce qui fonctionne correctement aujourd'hui

Les mécanismes fiables et pertinents qu'il serait préférable de conserver.

### B. Les véritables défauts techniques

Les comportements incorrects indépendamment des décisions fonctionnelles de la MOA.

### C. Les limites fonctionnelles

Les comportements techniquement corrects dont la pertinence métier reste discutable.

### D. Les redondances et complexités évitables

Les composants qui pourraient être simplifiés sans perte de couverture utile.

### E. Recommandation par contrôle DELTA

Produis un tableau de synthèse :

| Contrôle | Valeur ajoutée | Couverture déjà assurée | Risque de faux KO | Coût relatif | Recommandation | Justification |

Pour chaque DELTA, positionne-toi parmi :

- Conserver en contrôle strict.
- Rendre informatif.
- Rendre conditionnel.
- Supprimer.
- Décision impossible sans clarification métier.

### F. Proposition minimale de stabilisation

Si tu devais stabiliser ce moteur avec le moins de modifications possible, quelle serait ta recommandation ?

Distingue :

- Les corrections indispensables.
- Les améliorations utiles.
- Les optimisations facultatives.
- Les évolutions qu'il serait préférable de reporter.
- Les questions nécessitant réellement un arbitrage MOA.

### G. Informations encore manquantes

Liste exhaustivement les éléments que la lecture du code et des documents ne permet pas de confirmer.

Pour chacun, indique comment obtenir cette information : lecture complémentaire, requête Hive, analyse des logs Spark, vérification du package déployé ou question à l'équipe.

---

## 14. Consignes impératives

Cette mission est une investigation et une aide à la décision.

- Ne modifie aucun fichier.
- Ne modifie aucune configuration JSON.
- Ne réalise aucun commit, merge, rebase ou changement de branche.
- Ne lance aucun traitement Spark.
- N'exécute aucune requête Hive ou Impala.
- Ne lance pas les tests pour cette phase d'analyse.
- N'implémente aucune solution.
- N'expose aucun secret ou paramètre d'authentification.

Appuie chaque constat important sur des références précises aux fichiers, fonctions et numéros de ligne.

Distingue systématiquement :

- Les faits directement vérifiés dans le code actuel.
- Les observations issues des précédentes campagnes.
- Les déductions techniques.
- Les hypothèses.
- Les décisions fonctionnelles restant à prendre.

Évite de reproduire intégralement les documents de contexte existants. Concentre-toi sur les éléments nécessaires à la compréhension et à la stabilisation du moteur.

Restitue directement le bilan en Markdown dans ta réponse, avec des tableaux et des schémas lorsque cela facilite la compréhension.

Nous prendrons nous-mêmes les décisions finales après analyse de ton bilan.
