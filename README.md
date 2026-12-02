## Dashboard Raw Vault Audit — Étape 1 : Simplification de la navigation

Nous poursuivons l'amélioration du dashboard Streamlit après la modularisation minimale.

**Objectif : rendre l'interface simple, claire et pratique pour les MOA et les développeurs en DEV/REC, sans ajouter de complexité technique.**

### 1. Nouvelle organisation

Réorganise l'interface autour de **3 onglets principaux** :

**Vue globale**
- Afficher la synthèse des derniers audits par objet.
- Présenter clairement les objets OK, KO, ERROR et sans audit.
- Afficher les principaux indicateurs et le tableau des objets.
- Permettre de sélectionner directement un objet pour l'analyser.

**Analyse d'un objet**
- Sélectionner un objet et une exécution.
- Afficher les résultats des contrôles OK/KO/ERROR.
- Conserver l'accès aux détails KO, aux diagnostics et aux exports existants.
- Prévoir l'accès direct depuis la vue globale vers l'objet sélectionné.

**Lancement**
- Regrouper les fonctions existantes de lancement KSH et de suivi.
- Conserver les modes objet unique, plusieurs objets et `all`.
- Préserver les protections contre les lancements concurrents et les informations de suivi développées en D0.

### 2. Simplification visuelle

- Supprimer les sections et indicateurs redondants.
- Éviter les tableaux trop larges et les longues successions de blocs.
- Afficher les informations prioritaires en premier.
- Placer les options secondaires dans des sections repliables lorsque c'est pertinent.
- Conserver un style sobre et cohérent avec le CSS existant.
- Simplifier la sidebar : environnement et filtres réellement utiles.

Ne réécris pas les composants déjà fonctionnels si un déplacement ou une réorganisation suffit.

### 3. Cohérence fonctionnelle

- La vue globale doit utiliser une règle explicite de dernier run par objet.
- Ne pas mélanger les résultats de plusieurs exécutions.
- Préserver la distinction entre succès technique du KSH et statuts fonctionnels OK/KO/ERROR.
- Conserver les contrôles distincts par source.
- Respecter les différences entre date de traitement KSH, `run_date` et `started_at`.
- Conserver le fonctionnement du cache et des requêtes optimisées en D1.

### 4. Contraintes

- Modifications limitées au dashboard et à ses tests.
- Réutiliser `app.py`, `data.py`, `launcher.py` et `styles.css` selon la modularisation réalisée.
- Ne pas modifier le moteur Raw Vault, les tables Hive, le KSH ou les configurations Spark.
- Aucun nouveau mécanisme complexe ni refactorisation supplémentaire.
- Ne pas commencer les étapes suivantes : regroupement des contrôles par famille et refonte du diagnostic KO.
- Aucun commit, push ou déploiement.

### 5. Validation

- Adapter les tests existants concernés par la navigation.
- Exécuter la suite complète des tests du dashboard.
- Vérifier que les trois onglets sont accessibles et que la sélection d'un objet depuis la vue globale permet d'ouvrir son analyse.
- Vérifier que les fonctionnalités de consultation, de lancement et d'export sont préservées.

### 6. Bilan attendu

Fournis un retour concis indiquant :
- Les fichiers modifiés.
- La nouvelle organisation des trois onglets.
- Les fonctionnalités déplacées ou simplifiées.
- Les tests exécutés et leurs résultats.
- Les éventuelles limites restantes.

**Priorité absolue : simplifier l'expérience utilisateur sans reconstruire le dashboard. Nous voulons une interface efficace, pas un nouveau chantier de développement.**
