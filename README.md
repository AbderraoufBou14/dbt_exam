Je valide une évolution légère du dashboard Streamlit **Raw Vault Audit**, en m'appuyant sur ton bilan de l'existant (`bilan_dashboard_existant.md`).

L'objectif est de rendre le dashboard **plus simple, lisible et efficace pour le pilotage des contrôles et l'investigation des KO**, sans engager une refonte importante.

Je souhaite avancer en 3 étapes :

**1. Modularisation minimale**

Réorganiser le code autour de seulement 4 fichiers :
- `app.py` : point d'entrée Streamlit, navigation et affichage.
- `data.py` : connexion Impala, requêtes SQL, cache et récupération des résultats.
- `launcher.py` : lancement KSH, verrouillage et suivi des traitements.
- `styles.css` : conserver les styles existants.

Éviter toute architecture complexe : pas de classes ou de couches supplémentaires inutiles. Conserver les mécanismes déjà fonctionnels et les tests pertinents.

**2. Simplification de l'interface**

Réorganiser l'expérience utilisateur autour de trois parcours clairement séparés :
- **Vue globale** : dernier audit par objet, statuts OK/KO/ERROR/Aucun audit, nombre de contrôles KO, accès direct aux objets problématiques.
- **Vue objet** : historique des exécutions, résultats des contrôles, filtres par statut et famille de contrôles.
- **Diagnostic KO** : accès direct aux anomalies, avec identification du contrôle, table source/cible, BK/HK/HDIFF/discriminants, nature de l'anomalie et informations de diagnostic disponibles.

Conserver les modes de lancement existants : un objet, plusieurs objets et `all`, mais les présenter dans une section distincte du suivi des résultats.

Réduire les tableaux trop larges, les informations répétées, les messages techniques inutiles et les sélections successives.

**3. Amélioration du parcours d'investigation**

Permettre de passer simplement de :

Vue globale → Objet KO → Contrôle KO → Détails des anomalies.

Organiser les contrôles selon les familles métier existantes :
- Comptages et doublons.
- Source → Raw Vault (BK, HK, HDIFF, discriminants).
- Intégrité référentielle HUB/LINK/SAT/MAS.

Conserver les 13 types de contrôles et leurs identifiants techniques. Ne pas inventer de diagnostic lorsque les informations ne sont pas disponibles.

**Contraintes importantes**

- Réutiliser au maximum le code existant.
- Aucun changement du moteur `raw_vault_tests`, des tables `AUDIT_*`, du KSH ou des configurations.
- Préserver les fonctionnalités déjà développées (D0, D1, D2, D3-A), les exports et les diagnostics.
- Ne pas modifier les règles de calcul des indicateurs.
- Éviter les fonctionnalités secondaires : graphiques complexes, comparaisons avancées, historique analytique élaboré.
- Adapter et exécuter les tests nécessaires sans multiplier inutilement les nouveaux tests.
- Aucun commit ni push.

**Méthode :** commence uniquement par la modularisation minimale (étape 1). Vérifie les imports, l'exécution de l'application et les tests, puis présente-moi un bilan des fichiers modifiés. N'engage pas les étapes 2 et 3 avant mon retour.
