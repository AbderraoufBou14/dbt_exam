Suite à ta revue de maintenabilité du moteur Raw Vault, applique uniquement les nettoyages **n° 1 et n° 2** de ton rapport :

1. Supprimer l'import `Optional` inutilisé dans `config_loader.py`.
2. Corriger les quatre commentaires obsolètes qui mentionnent encore la persistance HUB/LINK, afin qu'ils reflètent le fonctionnement actuel : persistance uniquement des HUB.

Conserver tous les autres éléments sans modification :
- Aucune suppression de fonction ni de code de compatibilité.
- Aucun changement des annotations de types.
- Aucun changement des 87 tests existants.
- Aucun refactoring ou nettoyage supplémentaire.
- Aucun changement des trois lots d'optimisation, des contrôles ou des schémas Hive.
- Aucun changement KSH ou configuration.

Exécute les suites counting et analyzer ainsi que `isort --check-only src`.

Fournis un bilan bref des fichiers modifiés et des tests.

Aucun KSH/YARN/Hive, commit, push ou déploiement.

**Objectif : terminer ce nettoyage minimal puis figer le code avant la validation globale sur DEV.**
