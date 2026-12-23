# DF6DFM-75 — Implémentation de la restitution comparative des comptages Source / Raw Vault dans le dashboard Streamlit

## 1. Contexte fonctionnel

Dans le cadre de la stabilisation du moteur d'audit DF6, nous avons récemment supprimé les quatre contrôles :

- SOURCE_COUNT_DELTA_HUB
- SOURCE_COUNT_DELTA_LINK
- SOURCE_COUNT_DELTA_SAT
- SOURCE_COUNT_DELTA_MAS

Cette suppression est volontaire et définitive dans le périmètre actuel du moteur.

Nous avons conservé :

- Les comptages globaux du Vault.
- Les comptages distincts du Vault.
- SOURCE_COUNT_GLOBAL.
- SOURCE_COUNT_DISTINCT.
- Les contrôles ABSENT.
- Les contrôles d'intégrité et de duplication.

La MOA a exprimé le besoin suivant dans le ticket :

- Comptage des BK dans la source, à mettre en regard de HUB_COUNT_DISTINCT pour la validation.
- Comptage des lignes ou des clés d'unicité dans la source, à mettre en regard de SAT_COUNT_DISTINCT / SAT_COUNT_GLOBAL et MAS_COUNT_DISTINCT / MAS_COUNT_GLOBAL pour la validation.

Nous souhaitons maintenant répondre à ce besoin directement dans la couche de restitution Streamlit.

Gamera est hors périmètre.

## 2. Objectif de l'intervention

Implémenter une section dédiée au rapprochement des comptages sources et Raw Vault dans la vue existante « Analyse d'un objet » du dashboard Streamlit.

Cette section doit permettre aux utilisateurs MOA et aux testeurs de visualiser côte à côte les volum étries sources et Vault et de consulter leurs écarts.

Il s'agit exclusivement d'une évolution de la restitution.

Aucune modification du moteur PySpark, des traitements de chargement ou des tables AUDIT n'est demandée.

## 3. Analyse préalable

Avant de modifier le code, inspecte notamment :

- src/Tools/dashboard/app.py
- src/Tools/dashboard/data.py
- Les tests existants du dashboard.
- Les structures de données déjà utilisées dans la vue « Analyse d'un objet ».
- Les résultats actuellement disponibles depuis AUDIT_RESULT et AUDIT_RUN.

Identifie l'emplacement le plus naturel pour intégrer cette nouvelle section.

Analyse également les anciens mécanismes de restitution des SOURCE_COUNT_DELTA_* afin d'éviter les doublons d'affichage et les incohérences avec les nouveaux runs.

Réutilise autant que possible les fonctions, composants graphiques et données déjà disponibles.

## 4. Nouvelle section du dashboard

Ajouter dans la vue « Analyse d'un objet » une section intitulée :

« Rapprochement des comptages Source / Raw Vault »

Positionner cette section de préférence à proximité des comptages existants et avant le détail des anomalies, en respectant l'organisation actuelle du dashboard.

La restitution doit couvrir les composants :

- HUB
- LINK
- SAT
- MAS

Lorsque les métriques nécessaires sont disponibles.

### 4.1. Informations à afficher

Construire un tableau comparatif contenant les informations suivantes :

- Composant.
- Table cible physique.
- Table source.
- Comptage global source.
- Comptage global Vault.
- Écart global.
- Comptage distinct source.
- Comptage distinct Vault.
- Écart distinct.

Les colonnes peuvent être organisées différemment si nécessaire pour garantir une bonne lisibilité dans Streamlit.

Si la largeur est excessive, privilégier deux tableaux complémentaires :

Tableau 1 — Comparaison des comptages globaux

| Composant | Table cible | Table source | Global source | Global Vault | Écart |

Tableau 2 — Comparaison des comptages distincts

| Composant | Table cible | Table source | Distinct source | Distinct Vault | Écart |

Choisir la présentation la plus cohérente avec l'interface existante, en évitant les répétitions inutiles.

## 5. Récupération et rapprochement des métriques

Utiliser exclusivement les résultats déjà produits par le moteur d'audit.

### Comptages sources

- SOURCE_COUNT_GLOBAL
- SOURCE_COUNT_DISTINCT

### Comptages Vault

- HUB_COUNT_GLOBAL
- HUB_COUNT_DISTINCT
- LINK_COUNT_GLOBAL
- LINK_COUNT_DISTINCT
- SAT_COUNT_GLOBAL
- SAT_COUNT_DISTINCT
- MAS_COUNT_GLOBAL
- MAS_COUNT_DISTINCT

Construire les rapprochements à partir des informations disponibles dans AUDIT_RESULT et du contexte de sélection du dashboard.

Utiliser notamment :

- run_id
- run_date si nécessaire
- object_name via AUDIT_RUN
- component
- target_table_name
- target_physical_table_name
- source_table_name
- test_id
- value
- status

Vérifier la granularité réelle des résultats avant de définir les clés de rapprochement.

Le rapprochement doit impérativement respecter les règles suivantes :

- Utiliser uniquement les résultats du run sélectionné.
- Ne jamais mélanger les métriques de deux runs différents.
- Associer les comptages source et cible du même composant et de la même table physique.
- Conserver une ligne par couple cible/source.
- Gérer correctement les comptages Vault dont source_table_name est NULL.
- Éviter les produits cartésiens et les duplications involontaires.
- Ne jamais additionner automatiquement les comptages distincts de plusieurs sources.
- Ne jamais remplacer une métrique absente par zéro.
- Ne jamais sélectionner arbitrairement une métrique en cas d'association ambiguë.

Privilégier une transformation Python/Pandas sur les résultats déjà chargés par le dashboard.

Ne pas relire les tables métier sources ni les tables physiques du Raw Vault.

## 6. Calcul des écarts dans la restitution

Calculer les écarts directement dans le dashboard.

### Écart global

ecart_global = vault_count_global - source_count_global

### Écart distinct

ecart_distinct = vault_count_distinct - source_count_distinct

Ces calculs doivent être réalisés uniquement à partir des métriques existantes et valides.

Exemples :

- Source = 1 000, Vault = 1 000 → écart = 0.
- Source = 1 000, Vault = 1 200 → écart = +200.
- Source = 1 000, Vault = 950 → écart = −50.

Conserver le signe des valeurs positives et négatives.

Les écarts sont exclusivement informatifs.

Ils ne doivent :

- Générer aucun nouveau test_id.
- Générer aucun KO.
- Modifier aucun statut existant.
- Modifier aucun indicateur global de conformité.
- Produire aucun enregistrement dans AUDIT_RESULT ou AUDIT_DETAIL.

Ne pas réintroduire la logique des anciens SOURCE_COUNT_DELTA_* dans le moteur.

## 7. Gestion des HUB et LINK multi-sources

Point particulièrement important dans notre contexte DF6.

Certaines tables physiques sont alimentées par plusieurs objets de configuration.

Exemples :

- hrv_operation
- hrv_position
- hrv_couru
- hrv_flux_financiers

L'objet operation peut disposer d'une seule source visible dans son run alors que le HUB physique est alimenté par trois objets différents :

- operation
- operation_caceis
- operation_sigma_cliext

Dans cette situation, la comparaison doit clairement représenter l'écart entre la source individuelle visible dans le run et la totalité de la table cible physique.

Il ne s'agit pas d'un écart consolidé de toutes les sources alimentant le HUB.

Ne pas essayer de reconstruire cette consolidation.

Ne pas :

- Additionner les COUNT DISTINCT individuels.
- Développer de registre global des HUB.
- Rechercher les résultats des objets frères dans d'autres runs.
- Introduire une liste codée en dur des HUB multi-objets.
- Déduire qu'un HUB est mono-source parce qu'une seule source est visible dans le run.

Lorsqu'une cible possède plusieurs sources dans un même objet, afficher une ligne par source avec le comptage Vault correspondant.

Ajouter une note explicative visible et concise, par exemple :

« Les écarts sont calculés par source, selon la formule Vault − Source. Une même table Vault peut être alimentée par plusieurs sources ou conserver un historique plus étendu. Un écart ne constitue donc pas nécessairement une anomalie de chargement. »

Cette note doit également couvrir les éventuelles différences de granularité et d'historisation lorsque cela est pertinent.

## 8. Sémantique des comptages distincts

Tenir compte des règles de calcul actuellement implémentées dans le moteur :

- HUB : BK composites côté source et HK distinctes côté Vault.
- LINK : HK distinctes.
- SAT : HK + HDIFF.
- MAS : HK + discriminant + HDIFF.

Vérifier ces granularités dans le code actuel.

Présenter les écarts comme des différences arithmétiques entre les comptages existants.

Ne pas présenter ces écarts comme :

- Le nombre exact de clés manquantes.
- Le nombre exact de clés supplémentaires.
- Une preuve de perte de données.
- Une preuve de conformité des populations.
- Une reproduction systématiquement équivalente des anciens DELTA PySpark.

Une égalité des cardinalités ne garantit pas l'identité des populations.

Les contrôles ABSENT restent les contrôles de référence pour identifier les éléments sources manquants.

## 9. Gestion des valeurs absentes et des erreurs

Prévoir les situations suivantes :

- Comptage source indisponible.
- Comptage Vault indisponible.
- Valeur NULL.
- Contrôle en ERROR.
- Table sans source déclarée.
- Ancien run ne contenant pas les SOURCE_COUNT.
- Résultat ambigu ou dupliqué.
- Comptage valide égal à zéro.

En cas de métrique indisponible ou invalide :

- Conserver l'affichage des métriques valides disponibles.
- Afficher « N/D » ou « — » pour la métrique indisponible.
- Ne pas calculer l'écart concerné.
- Ne pas transformer une absence en zéro.
- Ne pas provoquer d'exception dans le dashboard.

Le zéro doit rester une valeur numérique valide.

## 10. Présentation et ergonomie

Respecter le style visuel actuel du dashboard.

Privilégier :

- Une présentation compacte et lisible.
- Des intitulés compréhensibles par la MOA.
- Des séparateurs de milliers.
- L'alignement des valeurs numériques.
- L'affichage explicite du signe des écarts.
- La distinction visuelle entre métriques et contrôles de conformité.
- La conservation des noms techniques des tables sources et cibles.

Ne pas utiliser systématiquement le rouge pour les écarts non nuls ni le vert pour les écarts nuls.

Ces couleurs sont déjà associées aux statuts fonctionnels KO et OK et pourraient induire les utilisateurs en erreur.

Utiliser une présentation neutre pour les écarts.

Éviter de surcharger la vue avec des graphiques, des indicateurs supplémentaires ou de nouveaux filtres non nécessaires.

## 11. Compatibilité avec les anciens résultats DELTA

Les anciennes exécutions peuvent encore contenir des résultats :

- SOURCE_COUNT_DELTA_HUB
- SOURCE_COUNT_DELTA_LINK
- SOURCE_COUNT_DELTA_SAT
- SOURCE_COUNT_DELTA_MAS

La nouvelle section doit être entièrement indépendante de ces anciens test_id.

Elle doit fonctionner aussi bien sur les anciens runs que sur les nouveaux runs qui n'en contiennent plus.

Préserver la consultation des anciens résultats historiques dans les vues de détail existantes.

Ne pas recalculer ou modifier les anciens statuts de conformité.

Éviter les doublons entre la nouvelle section et les éventuels anciens affichages dédiés aux DELTA.

## 12. Tests et validations

Adapter les tests du dashboard existants et ajouter uniquement les tests pertinents pour cette évolution.

Couvrir au minimum :

- Rapprochement valide pour HUB, LINK, SAT et MAS.
- Écart positif, négatif et nul.
- Métrique manquante.
- Valeur NULL.
- Comptage égal à zéro.
- Résultat en ERROR.
- Plusieurs sources pour une même cible.
- Plusieurs cibles pour une même source.
- Absence de consolidation automatique des sources.
- Absence de mélange entre plusieurs run_id.
- Compatibilité avec les anciens runs contenant des DELTA.
- Compatibilité avec les nouveaux runs sans DELTA.
- Conservation des statuts et indicateurs de conformité existants.

Privilégier pytest.mark.parametrize et les fixtures existantes.

Éviter la multiplication de tests redondants.

Exécuter la suite complète des tests du dashboard et les vérifications statiques disponibles.

Vérifier le rendu Streamlit avec des données synthétiques locales si l'environnement le permet, sans connexion aux bases partagées.

## 13. Périmètre strict de modification

Les modifications autorisées concernent exclusivement :

- Le dashboard Streamlit.
- Ses fonctions de préparation des données.
- Ses tests unitaires.

Ne modifie pas :

- Le moteur d'audit PySpark.
- Les fichiers de tests du moteur.
- Les scripts KSH.
- Les configurations JSON du Raw Vault.
- Les schémas des tables AUDIT.
- Les traitements de chargement.
- Le packaging.
- Le pyproject.toml.
- Les dépendances.
- Les pipelines CI/CD.

Ne crée aucune nouvelle table ou vue Hive.

Ne lance aucun traitement Spark, aucune requête sur les tables partagées et aucune écriture dans Hive/HDFS.

Préserve toutes les modifications locales préexistantes, notamment celles concernant la suppression des DELTA et la rationalisation des tests du moteur.

## 14. Restitution attendue

À la fin de l'intervention, fournis un bilan synthétique contenant :

1. Les fichiers modifiés.
2. Les fonctions créées ou adaptées.
3. La logique exacte de rapprochement des métriques.
4. Les clés utilisées pour associer les résultats sources et Vault.
5. La gestion des cas multi-sources.
6. La gestion des valeurs absentes et des ERROR.
7. Un exemple représentatif du rendu final du tableau.
8. Les résultats des tests du dashboard avant et après intervention.
9. Les éventuels impacts ou risques résiduels.
10. Le git diff --stat et le git status final.

Tu peux procéder directement à l'implémentation.

Ne réalise aucun commit, push, merge, rebase ou changement de branche.

Laisse les modifications disponibles dans le working tree pour notre revue.

L'objectif est une évolution simple, ciblée et maintenable de la vue « Analyse d'un objet », répondant au besoin de rapprochement volumétrique formulé par la MOA.
