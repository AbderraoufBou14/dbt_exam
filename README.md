Je souhaite ajouter un dernier bloc **« Synthèse des contrôles »** tout en bas de la page « Vue globale » du dashboard Raw Vault Audit.

**Objectif :** permettre aux utilisateurs MOA et DEV de voir rapidement quels types de contrôles sont OK ou KO, quels objets sont concernés et d'accéder directement aux anomalies.

### Organisation de l'interface

1. Créer une section « Synthèse des contrôles » avec deux familles :
   - **Comptage** : comptages globaux, distincts et doublons.
   - **Qualité** : contrôles Source → Raw Vault et intégrité HUB/LINK/SAT/MAS.

2. Afficher tous les types de contrôles réellement définis dans le moteur, organisés dans ces deux familles, avec un libellé fonctionnel compréhensible et le `test_id` identifiable. Ne pas fusionner plusieurs `test_id` différents.

3. Pour chaque type de contrôle, afficher :
   - Nombre d'objets contrôlés.
   - Nombre d'objets OK.
   - Nombre d'objets KO.
   - Nombre d'objets ERROR, si applicable.

   Prévoir un filtre simple **Tous / KO / OK / ERROR**.

4. Quand l'utilisateur sélectionne un type de contrôle, afficher en dessous la liste des objets concernés par le statut choisi, avec priorité aux KO.

   Pour chaque objet KO, afficher son nom et le nombre de résultats KO associés à ce type.

5. Ajouter une action **« Voir les détails KO »** pour ouvrir directement la page « Analyse d'un objet » avec :
   - L'objet déjà sélectionné.
   - Le bon `run_id` (dernier run retenu dans la Vue globale).
   - Le `test_id` concerné.
   - L'accès direct au diagnostic KO existant.

   Si plusieurs tables cibles ou sources correspondent au même contrôle, conserver cette distinction dans l'analyse et permettre de sélectionner le résultat précis.

### Cohérence des données

- Utiliser le même périmètre que la Vue globale actuelle : dernier run par objet, toutes dates.
- Calculer les nombres d'objets distincts, sans les confondre avec le nombre de lignes d'AUDIT_RESULT.
- Ne pas considérer un contrôle absent comme OK : prévoir « Non exécuté » si nécessaire.
- Conserver les sources distinctes dans les détails, notamment pour SOURCE_BK_ABSENT_HUB.
- Réutiliser autant que possible les fonctions de récupération et les données déjà disponibles pour éviter des requêtes SQL répétées.
- Conserver les optimisations de cache et les filtres existants.

### Contraintes

Je veux une implémentation **simple et légère** :
- Pas de nouvelle page.
- Pas de refonte du dashboard.
- Pas de graphiques supplémentaires.
- Pas de modification du moteur d'audit ni des tables Hive.
- Pas de duplication des mécanismes de diagnostic existants.
- Pas de lancement KSH/YARN réel.
- Aucun commit.

Tu peux adapter légèrement la présentation pour obtenir la solution Streamlit la plus simple et la plus fiable.

Ajoute les tests ciblés nécessaires pour les regroupements, les compteurs et la navigation directe vers un KO.

À la fin, fournis un bilan des modifications et des tests exécutés.
