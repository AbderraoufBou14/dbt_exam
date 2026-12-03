# Mission — Construction du référentiel technique permanent DF6

## 1. Contexte et objectif

Tu interviens comme assistant Data Engineer sur l'application DF6 (DataHub Finance de marché) dans l'écosystème ICDC.

Un socle de connaissances techniques et opérationnelles a déjà été constitué à partir de la documentation interne, des expériences de développement, des observations techniques et des pratiques communiquées par l'équipe.

Ce fichier est disponible ici :

`~/contexte_ia/SOCLE_CONTEXTE_DF6_V2.md`

L'objectif est de l'enrichir grâce à ton accès direct au dépôt applicatif DF6 et aux composants techniques accessibles sur l'Edge DEV, afin de construire un référentiel permanent, fiable et réutilisable dans les futures sessions de développement.

## 2. Travail demandé

### Phase 1 — Assimilation du socle existant

Lis intégralement le fichier SOCLE_CONTEXTE_DF6_V2.md.

Identifie les connaissances déjà disponibles, notamment celles concernant l'infrastructure, les environnements, les patterns Data Vault, les configurations, GitFlow, Fusion, Control-M, DTI et les procédures de développement et de validation.

Ce socle contient des connaissances opérationnelles importantes qui ne sont pas nécessairement présentes dans le dépôt Git. Elles doivent être préservées.

### Phase 2 — Cartographie technique de DF6

Explore méthodiquement le dépôt applicatif actuellement ouvert dans VS Code.

Construis une compréhension globale des éléments suivants :

**Architecture applicative :**
- Arborescence réelle du dépôt.
- Responsabilités des principaux répertoires et modules.
- Couches applicatives et relations entre elles.
- Points d'entrée et chaînes d'appels.
- Séparation entre traitements génériques et traitements spécifiques.

**Raw Vault :**
- Mécanismes CREATE et LOAD.
- Utilisation des patterns HUB, LINK, SAT et MAS.
- Structures et exploitation des métadonnées JSON.
- Modes INIT et récurrent.
- Résolution des sources et destinations.
- Intégration des bibliothèques mutualisées.

**Couche exposition :**
- Architecture des Business Views.
- Mécanismes génériques CREATE et LOAD.
- Organisation des traitements métier spécifiques.
- Mapping des colonnes et schémas cibles.
- Historisation, partitionnement et modes d'écriture.
- Fonctions communes réutilisées entre les BV.
- Synchronisation des métadonnées Hive et Impala.

**Composants transversaux :**
- Modules commons, settings, utils et autres composants partagés.
- Couche référentielle.
- Outils d'audit et de contrôle.
- Bibliothèques internes ICDC.
- Gestion des configurations, logs et exceptions.

**Exécution et industrialisation :**
- Scripts KSH et leurs arguments.
- Relations entre JSON, CONF, ENV, Python et Spark.
- Dépendances Python et versions déclarées.
- Packaging et structure des artefacts.
- Configurations CI/CD accessibles.
- Organisation des tests unitaires, fixtures et conventions de test.

Lorsque cela apporte une réelle valeur, examine également les bibliothèques Python installées et les configurations applicatives accessibles sur l'Edge DEV, en lecture seule.

Ne réalise pas un inventaire exhaustif de chaque fichier ou de chaque table. Privilégie une compréhension approfondie des mécanismes structurants, des conventions et des patterns réutilisables.

### Phase 3 — Vérification et enrichissement

Confronte les connaissances du socle aux observations réalisées.

- Confirme les informations vérifiables.
- Corrige les informations contredites par des preuves techniques.
- Complète les connaissances manquantes.
- Identifie les mécanismes techniques réellement implémentés.
- Conserve les connaissances opérationnelles établies qui ne figurent pas dans le code.
- Distingue le comportement de la branche actuelle de celui du package installé.

Pour les éléments techniques importants, indique les chemins des fichiers, les noms des fonctions ou des paramètres permettant de retrouver les implémentations.

Ne déduis pas un comportement à partir d'un simple nom de fichier ou de fonction.

### Phase 4 — Production du contexte permanent

À partir du socle existant et de tes observations, crée le fichier :

`~/contexte_ia/CONTEXTE_DF6.md`

Ce document doit être autonome et constituer une référence technique permanente pour les futures sessions de développement sur DF6.

Il doit notamment couvrir :

1. Écosystème ICDC et périmètre DF6.
2. Architecture Data et circulation des données.
3. Environnements et infrastructure.
4. Cartographie du dépôt applicatif.
5. Data Vault et mécanismes Raw Vault.
6. Architecture et mécanismes d'exposition.
7. Bibliothèques, fonctions et composants mutualisés.
8. Configurations et patterns.
9. Exécution KSH, Spark et YARN.
10. GitFlow, CI/CD, packaging et Fusion.
11. Control-M, DTI et exploitation.
12. Tests, validation et diagnostic.
13. Conventions, bonnes pratiques et précautions de développement.

## 3. Exigences de qualité

- Produis un document techniquement riche, précis et opérationnel.
- Préserve les connaissances utiles du socle initial.
- Privilégie les connaissances transversales et pérennes.
- Conserve les noms techniques, chemins, paramètres et commandes pertinents.
- Distingue les faits observés, les prescriptions documentaires et les pratiques établies de l'équipe.
- Mentionne la branche, le commit et la date de référence de ta cartographie.
- Élimine les redondances et les explications théoriques inutiles.
- Évite de recopier de grandes portions de code.
- N'intègre aucune hypothèse non confirmée comme connaissance établie.
- Ne transforme pas le document en inventaire exhaustif des objets métier.
- Ne sacrifie pas les connaissances techniques importantes pour atteindre une limite arbitraire de tokens.

Le document doit permettre à une nouvelle session de comprendre rapidement DF6, de savoir où chercher les informations complémentaires et d'intervenir efficacement sur différents types de tickets.

## 4. Contraintes impératives

- Travaille en lecture seule sur le dépôt Git et l'installation applicative.
- Ne modifie aucun fichier source, JSON, KSH ou fichier de configuration.
- Ne modifie pas le socle initial.
- Ne change pas de branche Git.
- Ne réalise aucun commit, push, merge ou déploiement.
- Ne lance aucun traitement Spark, KSH, Hive ou HDFS.
- Ne collecte aucun secret, identifiant d'authentification ou donnée métier sensible.
- Ne crée aucun fichier dans le dépôt DF6.
- Le seul fichier que tu es autorisé à créer est `~/contexte_ia/CONTEXTE_DF6.md`.

Si certaines ressources sont inaccessibles, signale-le sans chercher à contourner les restrictions.

## 5. Restitution finale

Présente un bilan synthétique contenant :

- Le chemin et la taille du fichier créé.
- Les composants applicatifs explorés.
- Les principales connaissances techniques ajoutées.
- Les corrections apportées au socle et leurs preuves.
- Les éventuelles contradictions non résolues.
- Les limites de ton exploration.

L'objectif de cette session est exclusivement la construction du référentiel technique permanent DF6. Aucun développement lié à un ticket ne doit être entrepris.
