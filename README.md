# Dashboard Raw Vault Audit — Étape 1 : Réorganisation et simplification de l'interface

Nous poursuivons l'évolution du dashboard Streamlit après sa modularisation.

**Objectif : obtenir une interface simple, claire et efficace pour les MOA et les développeurs en DEV/REC.**

Le dashboard possède déjà les fonctionnalités nécessaires. Il faut principalement les réorganiser, supprimer les redondances et faciliter la navigation.

## 1. Structure générale

Organise l'application autour de **3 vues principales**, accessibles depuis une navigation simple et toujours visible :

1. **Vue globale** — Superviser les audits de tous les objets.
2. **Analyse d'un objet** — Examiner les contrôles et les anomalies d'un objet.
3. **Lancement & suivi** — Exécuter les KSH et consulter leur avancement.

Au démarrage, ouvrir automatiquement la **Vue globale**.

Utilise une navigation pilotée par `st.session_state` permettant de changer de vue depuis le code. Privilégie `st.radio` horizontal ou `st.segmented_control` selon la version Streamlit disponible. Évite les `st.tabs` si elles empêchent la navigation directe ou exécutent les vues masquées.

**Une seule vue doit être rendue et ses données chargées à la fois.**

## 2. Vue globale — Page d'accueil

L'utilisateur doit comprendre immédiatement l'état du périmètre audité.

**Organisation de haut en bas :**

**A. Bandeau de synthèse**

Afficher quatre indicateurs :
- Objets audités.
- Objets OK.
- Objets KO.
- Objets ERROR.

Afficher également les objets sans audit lorsque le référentiel d'objets permet de les identifier.

Les indicateurs doivent être calculés à partir du **dernier run disponible de chaque objet**, sans cumuler les anciennes exécutions.

**B. Tableau principal des objets**

Une ligne par objet avec :
- Nom de l'objet.
- Statut global.
- Nombre de contrôles KO.
- Nombre de contrôles ERROR.
- Date/heure du dernier audit.

Trier par priorité : ERROR, KO, puis OK et objets sans audit.

Permettre de filtrer rapidement : Tous / KO / ERROR / OK.

**C. Navigation directe**

L'utilisateur sélectionne un objet et clique sur « Analyser », ou utilise directement la sélection du tableau si Streamlit le permet correctement.

Cela doit :
- Mémoriser l'objet sélectionné.
- Ouvrir automatiquement la vue « Analyse d'un objet ».
- Charger son dernier run par défaut.

Ne pas afficher les détails des contrôles ni les JSON d'anomalies dans la vue globale.

## 3. Analyse d'un objet — Page principale de diagnostic

Cette vue doit réunir les fonctionnalités actuellement dispersées dans le dashboard.

**Organisation de haut en bas :**

**A. Sélection**
- Objet sélectionné, modifiable.
- Exécution sélectionnée, avec le dernier run par défaut.
- Date/heure et statut de l'exécution.

Si l'utilisateur arrive depuis la vue globale, reprendre automatiquement son objet.

**B. Résumé de l'audit**

Afficher :
- Nombre de contrôles OK.
- Nombre de contrôles KO.
- Nombre de contrôles ERROR.
- Nombre total de résultats de contrôles.

**C. Tableau des contrôles**

Afficher les contrôles du run sélectionné, avec :
- Statut.
- Nom du contrôle / `test_id`.
- Composant.
- Table cible.
- Table source, si applicable.
- Nombre d'anomalies (`value`) lorsque pertinent.

Afficher les KO et ERROR en premier, mais conserver l'accès aux OK.

Prévoir un filtre simple par statut.

Ne pas fusionner plusieurs contrôles provenant de sources distinctes.

**D. Détails et diagnostic**

Quand un contrôle KO est sélectionné, afficher immédiatement ses détails en dessous du tableau.

Réutiliser les fonctionnalités D3-A déjà développées :
- BK source, HK, HDIFF et discriminants.
- Type d'anomalie.
- Colonnes divergentes.
- Référence Vault et motif du diagnostic.
- Recherche, consultation JSON brut et export CSV.

Afficher clairement le nombre d'anomalies détectées et le nombre de détails disponibles.

Ne pas afficher les gros tableaux de détails tant qu'aucun contrôle n'est sélectionné.

**Important :** le regroupement des contrôles par familles métier sera traité à l'étape suivante. Ne l'implémente pas maintenant.

## 4. Lancement & suivi

Regroupe dans cette vue toutes les fonctionnalités d'exécution existantes.

**A. Lancement**

Conserver les trois modes :
- Un objet.
- Plusieurs objets.
- Tous les objets (`all`).

Conserver l'environnement et la date de traitement nécessaires au KSH.

**B. Suivi**

Afficher les traitements actifs et leur statut :
- Objet(s) concerné(s).
- Heure de lancement.
- État du traitement.
- Résultat technique.
- Accès aux logs disponibles.

Conserver intégralement les protections D0 contre les doubles lancements.

**C. Consultation après exécution**

À la fin d'un traitement, proposer un accès simple vers les résultats dans « Analyse d'un objet », lorsque le run correspondant est identifié de façon fiable.

Ne pas confondre réussite technique du KSH avec résultats fonctionnels OK/KO.

## 5. Sidebar et présentation

Simplifie la sidebar au maximum.

Conserver principalement :
- Sélection DEV / REC.
- Navigation entre les trois vues.
- Rafraîchissement manuel.

Placer les filtres spécifiques dans leur vue respective, plutôt que de multiplier les filtres globaux.

Éviter :
- Les titres et indicateurs répétés.
- Les grands espaces inutiles.
- Les tableaux très larges par défaut.
- Les nombreuses sections repliables imbriquées.
- Les sélecteurs successifs lorsqu'une sélection précédente suffit.

Conserver le CSS existant et utiliser les composants natifs Streamlit autant que possible.

## 6. Cohérence et fiabilité

- Conserver les règles de sélection du dernier run par objet.
- Ne pas mélanger les résultats de plusieurs `run_id`.
- Préserver les contrôles multi-sources.
- Distinguer dates de traitement, `run_date` et `started_at`.
- Ne jamais afficher OK pour un audit absent, incomplet ou techniquement en erreur.
- Conserver les accès Hive, le cache et le filtrage développés en D1.
- Lors d'un changement d'environnement ou d'objet, réinitialiser les sélections devenues invalides.
- Gérer proprement les cas sans données ou connexion indisponible.

## 7. Périmètre et tests

Réutilise les fichiers issus de la modularisation (`app.py`, `data.py`, `launcher.py`, CSS) et les fonctions existantes.

Ne développe pas une nouvelle architecture.

Ne modifie pas :
- Le moteur `raw_vault_tests`.
- Les KSH et configurations.
- Les tables ou schémas Hive.
- Les règles de calcul des contrôles et indicateurs.

Ne commence pas les étapes suivantes : familles métier, nouveaux diagnostics, analyses historiques ou graphiques avancés.

Adapte les tests existants et vérifie particulièrement :
- Navigation entre les trois vues.
- Passage Vue globale → Analyse d'un objet.
- Conservation de l'objet et du run sélectionnés.
- Changement d'environnement.
- Absence de chargement inutile des vues masquées.
- Préservation des fonctionnalités de lancement, consultation et export.

Exécute la suite de tests du dashboard.

Aucun lancement réel KSH/YARN/Hive. Aucun commit ni push.

## 8. Bilan attendu

Fournis un bilan court :
1. Organisation finale des trois vues.
2. Fichiers modifiés.
3. Sections supprimées, déplacées ou simplifiées.
4. Fonctionnement de la navigation.
5. Tests exécutés.
6. Éléments à vérifier visuellement dans Streamlit.

**Consigne principale : privilégie le déplacement et la réutilisation des composants existants plutôt que leur réécriture. Je veux une interface simple et fiable, pas une refonte technique importante.**
