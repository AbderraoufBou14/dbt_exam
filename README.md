# Dashboard Raw Vault Audit — Bilan général de l'existant

Je souhaite préparer une refonte de l'expérience utilisateur du dashboard Streamlit Raw Vault Audit.

Avant toute modification, réalise une **analyse complète de l'état actuel du dashboard à partir du code réellement présent dans le dépôt**, en tenant compte des évolutions D0, D1, D2 et D3-A effectivement implémentées.

**Il s'agit uniquement d'une analyse : ne modifie aucun fichier, ne lance aucun KSH, ne réalise aucun commit.**

## 1. Architecture actuelle

Présente :
- L'arborescence du dashboard et le rôle de chaque fichier.
- Les principales fonctions et leurs responsabilités.
- Le fonctionnement des accès aux données Hive/Impala.
- Les mécanismes de cache, de filtrage et de rafraîchissement.
- Les interactions avec le moteur Raw Vault et les KSH.

Précise les éventuelles responsabilités mélangées ou redondantes.

## 2. Parcours utilisateur et organisation de l'interface

Reconstitue précisément l'interface telle qu'elle est codée aujourd'hui :

- Pages, sections, onglets et sidebar.
- Ordre d'affichage des informations.
- Filtres disponibles et leur portée.
- Navigation entre vue globale, objets, runs, contrôles et détails KO.
- Comportement des boutons et interactions.
- Possibilités de revenir à une vue précédente.

Pour chaque section, indique **ce que voit l'utilisateur, ce qu'il peut faire et les éventuelles limites UX**.

## 3. Couverture fonctionnelle des besoins d'audit

Évalue précisément comment le dashboard présente :

- Un lancement global `all` et les exécutions individuelles.
- Les objets OK, KO, ERROR ou sans audit.
- Les résultats des 13 types de contrôles.
- Les contrôles par famille : comptages/doublons, source → Vault, intégrité HUB/LINK/SAT/MAS.
- Les résultats distincts par table source et cible.
- La navigation vers les anomalies.
- Les diagnostics `identite_absente` et `hd_divergent`.
- Les BK source, HK, HDIFF, discriminants MAS, colonnes divergentes, références Vault et motifs de diagnostic.
- Les contrôles qui ne disposent pas de diagnostic HDIFF.
- L'historique, les comparaisons entre runs et les exports.

Distingue clairement **fonctionnalité complète, partielle ou absente**. Ne suppose pas qu'une fonctionnalité existe simplement parce qu'elle avait été prévue dans un lot.

## 4. Données et cohérence des indicateurs

Pour chaque indicateur ou tableau affiché, précise :

- La table Hive utilisée.
- Les colonnes interrogées.
- La règle SQL ou Python de calcul.
- Le périmètre : dernier run, runs filtrés, objet unique ou plusieurs objets.
- La gestion des différents `run_id`.
- La distinction entre `status`, `value`, `duplicate_count` et nombre de détails.
- La manière dont sont exploités `run_date`, `started_at` et la date de traitement KSH.

Vérifie particulièrement les risques de confusion entre :
- Réussite technique et statut fonctionnel.
- Nombre de contrôles KO et nombre d'occurrences KO.
- Dernier run d'un objet et dernière campagne `all`.
- Plusieurs résultats d'un même `test_id` provenant de sources distinctes.

## 5. Diagnostic et investigation

Analyse en détail le parcours permettant à un Data Engineer de partir d'un contrôle KO pour retrouver :

1. La source et la cible concernées.
2. La règle de comparaison.
3. La BK métier originale.
4. Le HK, le HDIFF et les discriminants éventuels.
5. Le type de diagnostic et les colonnes divergentes.
6. La version Vault de référence.
7. Les informations nécessaires pour poursuivre l'investigation dans Hue.

Indique ce qui est déjà accessible directement, ce qui exige plusieurs manipulations et ce qui reste uniquement visible dans le JSON brut.

## 6. Performance, robustesse et maintenabilité

Fais un état des lieux ciblé :

- Requêtes exécutées lors de l'ouverture et des interactions.
- Pruning des partitions et limites de lecture.
- Cache Streamlit et invalidation.
- Requêtes redondantes ou N+1.
- Gestion des erreurs et des données manquantes.
- Sécurité et concurrence des lancements.
- Lisibilité du code et organisation des fonctions.
- Couverture des tests existants.

Signale uniquement les problèmes démontrables ou les risques clairement identifiés.

## 7. Bilan UX critique

En te plaçant du point de vue d'un Data Engineer qui doit superviser et investiguer les audits, identifie :

- Les informations réellement prioritaires.
- Les informations secondaires qui prennent trop de place.
- Les parcours trop longs ou complexes.
- Les filtres mal positionnés ou ambigus.
- Les tableaux difficiles à comprendre.
- Les fonctionnalités redondantes.
- Les informations importantes disponibles mais insuffisamment mises en valeur.

Ne propose pas encore de refonte détaillée ou de nouvelles fonctionnalités. Nous allons décider de la future organisation après comparaison avec des captures de l'interface.

## 8. Format du bilan attendu

Fournis un rapport structuré avec :

1. **Cartographie de l'interface actuelle**, dans son ordre réel d'affichage.
2. **Inventaire des fonctionnalités**, avec statut complet/partiel/absent.
3. **Cartographie des données et indicateurs** avec leurs règles de calcul.
4. **Analyse des parcours d'investigation KO**.
5. **Points forts à conserver**.
6. **Problèmes UX et techniques identifiés**, classés par importance.
7. **Synthèse des limites principales** pour préparer notre future refonte.

Appuie les constats techniques importants sur les **fichiers, fonctions et numéros de ligne** du dépôt.

Reste factuel, précis et suffisamment détaillé pour qu'une autre personne puisse comprendre le fonctionnement réel du dashboard sans avoir accès au code.

**Aucune implémentation, aucune modification, aucun commit. Je souhaite uniquement le bilan de l'existant.**
