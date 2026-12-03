# Mission — Consolidation du contexte du ticket DF6DFM-576

Nous allons travailler sur le ticket DF6DFM-576 : évolution de la Business View Flux Financiers de la V1 vers la V2.

Avant de commencer le développement, je souhaite constituer un référentiel fonctionnel et technique spécifique à ce ticket.

## 1. Sources à exploiter

Tu disposes des éléments suivants :

- `~/contexte_ia/CONTEXTE_DF6.md` : référentiel technique permanent de l'application DF6.
- `contexte_ticket_provisoire.md` : première consolidation des connaissances et exigences du ticket.
- Les captures d'écran de la SFD Flux Financiers V2 que je vais te transmettre.
- Les captures du ticket DF6DFM-576 dans Godzilla.
- Le code applicatif DF6 accessible depuis le workspace courant.

Le contexte provisoire constitue une base de travail et non une spécification définitive. Les captures originales de la SFD et du ticket doivent permettre de le vérifier, le corriger et l'enrichir.

## 2. Collecte des informations

Je vais te transmettre plusieurs lots de captures d'écran.

Pendant cette phase, prends en compte chaque lot sans commencer la consolidation finale ni modifier de fichier.

Attends mon signal explicite « GO » avant de réaliser le travail complet.

## 3. Travail demandé après le GO

### A. Analyse fonctionnelle

Examine attentivement toutes les sources transmises afin d'identifier :

- Le besoin métier et les objectifs du ticket.
- Le périmètre existant de la V1.
- Les nouveaux périmètres introduits dans la V2.
- Les tables sources LAC et Raw Vault.
- La structure de la table cible.
- Les mappings source-cible.
- Les colonnes calculées et les transformations.
- Les règles de gestion générales et spécifiques à chaque périmètre.
- Les règles de priorisation MENS/QUOT.
- Les filtres fonctionnels.
- Les règles d'enrichissement.
- Les modalités d'historisation, d'initialisation et d'alimentation récurrente.
- Les fréquences et conditions de déclenchement.
- Les exigences de validation fonctionnelle et technique.

Accorde une attention particulière aux annotations, corrections, cellules colorées, éléments barrés et différences entre la V1 et la V2 dans la SFD.

### B. Vérification technique

Explore les composants pertinents du dépôt DF6 pour identifier :

- L'implémentation actuelle de la BV Flux Financiers.
- Les configurations et métadonnées associées.
- Les tables et objets Raw Vault concernés.
- Les fonctions mutualisées réutilisables.
- Les mécanismes de chargement, d'écriture et d'historisation.
- Les tests existants.
- Les dépendances techniques avec les autres Business Views.

Distingue clairement les règles déjà implémentées dans la V1 des exigences nouvelles de la V2.

Cette exploration doit enrichir le contexte du ticket, sans engager de développement.

### C. Consolidation

Confronte les informations du contexte provisoire aux captures et aux observations du code.

- Corrige les informations erronées.
- Complète les informations manquantes.
- Supprime les redondances.
- Préserve les exigences fonctionnelles importantes.
- Identifie les contradictions et ambiguïtés.
- N'invente aucun mapping ni aucune règle métier.
- Signale précisément les informations illisibles ou absentes des captures.

En cas de divergence, distingue l'exigence fonctionnelle exprimée dans la SFD du comportement actuellement implémenté dans le code.

## 4. Livrable attendu

Crée le fichier définitif :

`~/contexte_ia/DF6DFm_576/CONTEXTE_TICKET.md`

Structure-le autour des sections suivantes :

1. Identification et objectif du ticket.
2. Contexte fonctionnel et périmètre V1.
3. Évolutions attendues dans la V2.
4. Cartographie des sources et destinations.
5. Schéma cible et mappings source-cible.
6. Règles de gestion détaillées.
7. Règles spécifiques à chaque périmètre.
8. Historisation, INIT et alimentation récurrente.
9. Ordonnancement et dépendances.
10. Contexte technique de l'implémentation existante.
11. Exigences de tests et critères de validation.
12. Points ouverts, ambiguïtés et informations manquantes.

Le document doit être autonome, suffisamment riche et précis pour servir de référence durant tout le cycle de développement, y compris lors d'un changement de session Vibe.

Ne reproduis pas inutilement les connaissances générales déjà présentes dans CONTEXTE_DF6.md.

Privilégie l'exhaustivité des exigences fonctionnelles et la précision des informations techniques plutôt qu'une réduction arbitraire du nombre de tokens.

## 5. Contraintes impératives

- Ne commence aucun développement.
- Travaille en lecture seule sur le dépôt applicatif.
- Ne modifie aucun fichier Python, JSON, KSH ou fichier de configuration.
- Ne modifie pas CONTEXTE_DF6.md.
- Préserve contexte_ticket_provisoire.md.
- Ne réalise aucune opération Git modifiant le dépôt.
- Ne lance aucun traitement Spark, Hive ou HDFS.
- Le seul fichier à créer ou à compléter est CONTEXTE_TICKET.md, en dehors du dépôt Git.

## 6. Restitution

Après la création du document final, présente un bilan comprenant :

- Les sources et captures exploitées.
- Les principales informations ajoutées.
- Les corrections apportées au contexte provisoire.
- Les exigences V2 identifiées.
- Les ambiguïtés fonctionnelles restantes.
- Les mappings incomplets ou nécessitant une confirmation.
- Les éventuels points bloquants avant le développement.
- Le chemin et la taille du fichier final.

Nous validerons ce référentiel avant de passer à l'analyse d'impact et au plan d'implémentation.
