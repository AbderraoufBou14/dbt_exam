# Dashboard Raw Vault Audit — Étape 2 : Organisation des contrôles et accès aux KO

Nous poursuivons la simplification du dashboard Streamlit après l'étape 1 (navigation en trois vues).

**Objectif : rendre l'analyse des contrôles simple, lisible et efficace pour les MOA et les développeurs en DEV/REC.**

Cette étape concerne principalement la vue **« Analyse d'un objet »**. Conserve la navigation et les fonctionnalités existantes.

## 1. Regrouper les contrôles par familles fonctionnelles

Organise les 13 types de contrôles existants en trois familles :

**A. Comptages et doublons**
- Contrôles de volumétrie.
- Vérification de l'unicité et des doublons.
- Affichage des clés concernées et du nombre d'occurrences.

**B. Source → Raw Vault**
- Source BK → HUB.
- Source HK → LINK.
- Source HK + HDIFF → SAT.
- Source HK + discriminants + HDIFF → MAS.
- Source → LINK-SAT / LINK-MAS.

Cette famille permet de vérifier que les identités et versions attendues depuis les sources sont retrouvées dans le Raw Vault.

**C. Intégrité Raw Vault**
- Relations SAT/MAS → HUB.
- Références LINK → HUB.
- Relations LINK ↔ SAT/MAS existantes dans les contrôles actuels.

Utilise les véritables `test_id` du moteur pour construire une correspondance explicite avec ces familles. N'invente aucun contrôle et vérifie que tous les types existants sont correctement classés.

## 2. Nouvelle présentation des résultats

Dans « Analyse d'un objet », conserve le bandeau de sélection de l'objet et du run, ainsi que les indicateurs OK/KO/ERROR.

En dessous, affiche les trois familles de contrôles.

Pour chaque famille :
- Nom compréhensible.
- Nombre de contrôles OK, KO et ERROR.
- Tableau des résultats appartenant à cette famille.

Dans chaque tableau, afficher uniquement les colonnes utiles :

| Statut | Contrôle | Table cible | Source | Anomalies |
|---|---|---|---|---|

- Afficher un libellé fonctionnel compréhensible pour le contrôle, tout en conservant son `test_id` accessible.
- Afficher les KO et ERROR en premier, puis les OK.
- Conserver la distinction entre plusieurs sources pour une même cible.
- Utiliser `value` selon la signification réelle du contrôle, sans le présenter systématiquement comme un nombre d'anomalies.
- Éviter les tableaux très larges et les informations techniques répétitives.

Prévoir des filtres simples : **Tous / KO / ERROR / OK**, applicables aux résultats.

Les sections peuvent être repliables pour alléger l'écran. Par défaut, mettre en évidence les familles contenant des KO ou ERROR.

## 3. Accès direct aux anomalies

L'utilisateur doit pouvoir suivre ce parcours :

**Objet → Famille → Contrôle KO → Détails des anomalies.**

Lorsqu'un contrôle KO est sélectionné :
- Afficher ses informations principales : règle vérifiée, source, cible, statut et nombre d'occurrences concernées.
- Afficher directement les détails disponibles en dessous.
- Réutiliser le diagnostic D3-A existant : BK source, HK, HDIFF, discriminants, type d'anomalie, colonnes divergentes et référence Vault.
- Conserver les recherches, filtres, exports CSV et JSON brut.
- Distinguer clairement le nombre d'occurrences détectées du nombre de détails disponibles.

Pour les contrôles OK, afficher un résumé simple de la vérification réussie, sans panneau de diagnostic inutile.

Pour les contrôles ERROR, afficher l'information technique disponible sans les présenter comme des KO métier.

**Important :** identifier chaque résultat par son véritable contexte (run, contrôle, composant, cible, source et identifiant disponible). Ne jamais fusionner deux contrôles différents simplement parce qu'ils possèdent le même `test_id`.

## 4. Simplifier l'expérience utilisateur

- Éviter les sélections successives inutiles.
- Permettre de sélectionner un contrôle directement depuis son tableau, si la version Streamlit le permet de façon fiable.
- Conserver un sélecteur simple en alternative si nécessaire.
- Ne pas afficher tous les détails KO simultanément.
- Conserver les informations techniques avancées dans les sections de détail.
- Ne pas multiplier les graphiques, les indicateurs ou les onglets.

L'objectif est de faciliter l'investigation, pas d'ajouter davantage de composants visuels.

## 5. Contraintes

- Réutiliser le code et les fonctionnalités actuelles.
- Préserver les trois vues développées à l'étape 1.
- Ne pas modifier le moteur `raw_vault_tests`, les 13 contrôles, les KSH ou les schémas Hive.
- Conserver les optimisations de lecture D1, le suivi D0 et les diagnostics D3-A.
- Aucun nouveau calcul métier ni diagnostic automatique.
- Ne pas commencer l'étape 3 de finalisation.
- Pas de refactorisation supplémentaire ni d'architecture complexe.

## 6. Tests et bilan

Adapter les tests nécessaires pour vérifier :
- Le classement correct des 13 types de contrôles.
- Les compteurs OK/KO/ERROR par famille.
- La distinction entre plusieurs sources.
- L'accès au bon détail depuis un contrôle sélectionné.
- La conservation du run et de l'objet sélectionnés.
- Les contrôles sans détails et les contrôles ERROR.

Exécuter la suite existante du dashboard.

Ne lancer aucun KSH/YARN/Hive. Aucun commit ni push.

Fournir un bilan concis des fichiers modifiés, des familles mises en place, de la navigation vers les anomalies et des tests exécutés.

**Consigne principale : privilégier la simplicité. La MOA doit comprendre les résultats sans connaître tous les codes techniques, et le développeur doit pouvoir accéder rapidement aux informations nécessaires pour investiguer un KO dans Hue.**
