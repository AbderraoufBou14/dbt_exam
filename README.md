## Correction ciblée — Échec YARN du moteur d'audit sur `portefeuille`

Nous avons maintenant deux constats importants :

**1. Dernière exécution globale (`-b all`)**
- 36 objets traités.
- 35 applications YARN `SUCCEEDED`.
- Une seule application `FAILED` : `portefeuille`.
- Application en échec : `application_1795522249146_19990`.

**2. Nouvelles exécutions individuelles**
- Je viens de relancer le KSH uniquement sur `portefeuille` : **nouvel échec**.
- L'exécution individuelle précédente sur `instrument` s'est terminée avec succès, sans erreur.

Cela suggère un problème reproductible sur `portefeuille`, plutôt qu'un dysfonctionnement général du moteur.

Ton investigation précédente a identifié comme hypothèse principale le diagnostic HDIFF récemment implémenté, notamment son évaluation tardive lors de l'écriture de `audit_detail`. Cependant, la cause exacte n'a pas encore été démontrée.

Je souhaite maintenant **résoudre cet incident avec une modification minimale et justifiée**.

### 1. Identifier précisément la cause

- Commence par identifier les logs du **tout dernier lancement individuel de `portefeuille`**, et récupère si possible le traceback Python/Spark du driver YARN.
- Compare ce nouvel échec à celui de l'exécution globale du 30 novembre.
- Utilise le lancement réussi sur `instrument` comme point de comparaison pour identifier ce qui différencie les deux objets : configurations JSON, sources, SAT/MAS, colonnes payload, mappings BK, diagnostic déclenché et volumes de données.
- Identifie la fonction, la ligne et l'opération exacte responsable.
- Détermine si l'échec provient du diagnostic HDIFF, de l'ajout des BK source, de la construction des détails, de l'écriture Hive ou d'une autre cause.
- Vérifie les colonnes attendues par les transformations et leur disponibilité effective dans les configurations et tables de `portefeuille`.
- Distingue clairement les faits confirmés des hypothèses.

Ne te limite pas à la piste HDIFF : examine aussi les autres évolutions récentes si les traces les impliquent.

### 2. Corriger uniquement la cause démontrée

Une fois le problème identifié :

- Applique la correction la plus simple et la plus locale possible.
- Préserve les 13 contrôles et toute leur logique fonctionnelle.
- Préserve les BK source, les diagnostics HDIFF, les statuts, les comptages et les schémas des tables d'audit.
- Ne modifie pas les configurations JSON métier.
- Ne réalise aucune optimisation Spark, refactorisation générale ou évolution fonctionnelle dans ce lot.

Si les logs exacts sont inaccessibles et que plusieurs causes restent possibles, ne fais pas de correction spéculative. Présente les éléments manquants et la prochaine vérification ciblée nécessaire.

### 3. Contrainte importante : KSH

**Évite toute modification du KSH et de sa configuration Spark.**

Le lancement individuel sur `instrument` et les 35 autres applications du traitement global ont réussi avec la configuration actuelle.

N'interviens sur le KSH que si tu démontres qu'une régression ou une anomalie directement responsable de l'incident se situe à ce niveau et qu'une modification est indispensable.

Le problème secondaire du chemin de sauvegarde des logs YARN est connu, mais il est hors périmètre de cette correction, sauf s'il empêche réellement de résoudre l'incident.

### 4. Robustesse des erreurs

Si la cause est liée à l'évaluation paresseuse des DataFrames du diagnostic :

- Corrige le point de défaillance à son origine.
- Vérifie que le diagnostic ne peut pas produire silencieusement des informations incorrectes.
- Évite les `cache()`, `.count()` ou actions Spark supplémentaires sans nécessité démontrée.
- Ne masque pas une erreur technique derrière un statut OK.
- Ne transforme pas automatiquement une erreur d'écriture Hive en simple KO fonctionnel.

Ne restructure pas tout le moteur pour gérer un incident isolé.

### 5. Tests

Ajoute un test de non-régression reproduisant précisément le cas responsable de l'échec, idéalement avec les caractéristiques de configuration de `portefeuille`.

Exécute ensuite les suites existantes :
- Tests counting PySpark.
- Tests analyzer.
- Vérification des imports et de la qualité du code concernés.

Si possible, valide également le scénario corrigé sur un jeu de données local représentatif, sans intervention Hive/YARN.

### 6. Contraintes d'exécution

- Ne lance aucun KSH, ni traitement YARN ou Hive.
- Ne modifie ni ne supprime les tables d'audit.
- Aucun commit, push, packaging ou déploiement.
- Ne touche pas au dashboard.
- Conserve les noms actuels des tables `audit_test`, `audit_run`, `audit_result`, `audit_detail`, sans suffixe `_v2`.

### 7. Bilan attendu

Fournis un retour concis comprenant :

1. La cause exacte, avec la preuve issue du traceback ou du code.
2. Le correctif appliqué et les fichiers modifiés.
3. Pourquoi cette correction résout l'incident sans modifier les règles métier.
4. Les tests exécutés et leurs résultats.
5. Les éventuels points restant à valider lors de mon prochain lancement **uniquement sur `portefeuille`**.

**Priorité absolue : corriger l'incident reproductible sur `portefeuille`, sans élargir le chantier et sans modification inutile du KSH.**
