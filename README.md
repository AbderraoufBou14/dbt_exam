Dans le cadre du ticket **DF6DFM-75 — Audit Raw Vault DF6**, je prépare une réunion avec la MOA et l'équipe de tests pour présenter les contrôles fonctionnels automatisés et le dashboard Streamlit.

Le testeur souhaite comprendre la logique des quatre tables d'audit produites par le moteur, afin de pouvoir construire un dashboard de monitoring dans Gamera en PREX et PROD.

Analyse l'état actuel du code du moteur d'audit, de la persistance des résultats et du dashboard Streamlit. Produis un compte rendu détaillé, structuré et autonome, que je transmettrai à ChatGPT pour préparer ma présentation.

### 1. Présentation générale du moteur d'audit

- Objectifs fonctionnels et périmètre couvert.
- Architecture et fonctionnement général.
- Exploitation des configurations JSON DF6.
- Sources de données utilisées et périmètre historique contrôlé.
- Déroulement d'une exécution, du lancement jusqu'à l'écriture des résultats.
- Granularité des audits : objet, composant Vault, source et type de contrôle.

### 2. Catalogue exhaustif des contrôles automatisés

Présente les contrôles actuellement implémentés en distinguant les deux familles : **Comptage et Qualité**.

Pour chaque contrôle, indique dans un tableau :

- `test_id` exact.
- Libellé fonctionnel compréhensible par la MOA.
- Objectif du contrôle.
- Composants Data Vault concernés.
- Règle de vérification et granularité.
- Signification des statuts OK, KO et ERROR, lorsqu'applicables.
- Signification exacte du compteur `value`.
- Exemple fonctionnel simple.
- Informations disponibles pour investiguer un KO.

Confirme le nombre exact de types de contrôles implémentés.

### 3. Modèle de données des quatre tables d'audit

Analyse en détail :

- `AUDIT_TEST`
- `AUDIT_RUN`
- `AUDIT_RESULT`
- `AUDIT_DETAIL`

Pour chacune, précise :

- Nom physique actuel et base Hive.
- Rôle fonctionnel et technique.
- Granularité d'un enregistrement.
- Dictionnaire exhaustif des colonnes : nom, type, signification et exemple fictif.
- Identifiants, clés logiques et partitions.
- Relations et cardinalités avec les autres tables.
- Conditions et mécanismes d'écriture.
- Gestion de l'historique et des relances.

Produis également un schéma relationnel des quatre tables.

Explique particulièrement les champs `run_id`, `test_id`, `run_date`, `status`, `value`, `source_table_name`, `key_values` et `duplicate_count`, selon leur implémentation réelle.

Précise la différence entre le nombre total d'anomalies détectées et le nombre de détails KO persistés.

### 4. Exemple complet d'exploitation des quatre tables

Construis un scénario représentatif avec des données fictives, montrant :

- Le lancement d'un audit sur un objet.
- Les enregistrements associés dans les quatre tables.
- Un contrôle OK et un contrôle KO.
- La navigation du résultat global jusqu'aux anomalies individuelles.
- La lecture des clés métier, des HK, des HDIFF et des diagnostics, lorsque disponibles.

Fournis les requêtes SQL permettant de retrouver ces informations en reliant correctement les tables.

### 5. Dashboard Streamlit actuel

Présente les fonctionnalités réellement implémentées dans chaque espace :

- Vue globale.
- Analyse d'un objet.
- Lancement et suivi.
- Synthèse par famille et type de contrôle.

Pour chaque fonctionnalité, explique :

- Les informations affichées.
- Les tables et colonnes exploitées.
- Les règles de calcul des indicateurs.
- Les filtres disponibles.
- Le parcours utilisateur pour identifier et investiguer une anomalie.

Explique notamment la logique de sélection des derniers runs, les agrégations par objet et par contrôle, ainsi que la gestion des objets non audités.

### 6. Exploitation des résultats dans Gamera en PREX et PROD

Indépendamment de la technologie Streamlit, identifie les informations que les quatre tables permettent de restituer dans un outil de monitoring externe :

- Indicateurs globaux de qualité.
- Couverture des audits.
- Suivi des objets OK, KO, ERROR et non audités.
- Résultats par famille et type de contrôle.
- Historique et évolution des anomalies.
- Identification des régressions potentielles.
- Consultation des détails KO.

Fournis quelques requêtes SQL représentatives et explique les précautions d'agrégation, de granularité, de partitionnement et de sélection des runs.

Distingue les fonctionnalités propres à Streamlit de celles reproductibles directement à partir des quatre tables.

Identifie les prérequis, limites et questions à clarifier avant une exploitation en PREX et PROD. Ne suppose aucune capacité de Gamera qui ne soit pas documentée.

### 7. Synthèse fonctionnelle destinée à la MOA et aux testeurs

Résume avec un vocabulaire accessible :

- Ce que le moteur contrôle.
- Ce qu'un résultat OK ou KO signifie réellement.
- Comment interpréter et investiguer les anomalies.
- Ce que le dispositif apporte aux équipes de recette et de monitoring.
- Ce qu'il ne permet pas de garantir.
- Les points restant à valider avant son exploitation en PREX et PROD.

### Consignes impératives

- Analyse uniquement en lecture seule.
- Appuie-toi sur le code actuel et non uniquement sur les anciens documents de contexte.
- Vérifie les schémas physiques DEV en lecture seule si accessibles.
- Distingue les faits vérifiés dans le code, les observations en DEV et les points non vérifiés.
- Cite les fichiers et fonctions qui justifient les principales informations techniques.
- Concentre-toi sur le moteur d'audit, les quatre tables et le dashboard, sans refaire une analyse globale du dépôt DF6.
- Ne modifie aucun fichier du projet, ne lance aucun audit Spark, ne crée aucune table et n'effectue aucun commit.
- N'expose aucune donnée métier réelle sensible.

Produis un compte rendu Markdown détaillé, autonome et directement exploitable pour préparer la réunion. Restitue-le directement dans ta réponse, sans créer de fichier dans le dépôt Git.
