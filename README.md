## Optimisation DF6 — Vérification ciblée du lot 2 : cache des gros LINK

Les lots 1 (broadcast ciblé) et 2 (réutilisation des DataFrames) ont été implémentés et testés en DEV.

Les premiers benchmarks montrent des gains structurels, mais également une augmentation importante du volume de données lues sur certains objets.

Je souhaite effectuer une **investigation ciblée du mécanisme de persistance**, sans lancer de nouveau chantier d'optimisation.

### 1. Constat mesuré

Sur `link_position_couru` :

- Input lu : 50,8 Go → 142,0 Go (+180 %).
- Shuffle écrit : 68,8 Go → 68,8 Go (inchangé).
- Tâches : 6 078 → 4 188 (−31 %).
- Durée application : 270 s → 249 s.
- `InMemoryTableScan` : 0 → 56.
- Aucun spill signalé.

Sur `position_quot` :
- Input lu : 50,5 Go → 63,2 Go (+25 %).
- `InMemoryTableScan` : 0 → 14.

Le lot 2 utilise actuellement `MEMORY_AND_DISK` pour les HUB et LINK réutilisés.

### 2. Investigation demandée

Analyse prioritairement `link_position_couru`, puis `position_quot`.

À partir des event logs Spark/YARN existants et du code actuel :

1. Identifie les HUB/LINK effectivement persistés pour ces objets.
2. Examine leur volumétrie et les coûts de matérialisation des caches.
3. Vérifie la présence d'évictions, de rematérialisations de partitions ou de relectures Parquet.
4. Distingue les lectures initiales nécessaires au remplissage des caches des lectures supplémentaires éventuellement provoquées par leur fonctionnement.
5. Vérifie si l'augmentation d'input provient réellement du cache ou d'autres différences entre les exécutions.
6. Évalue si la persistance de chaque HUB/LINK apporte un bénéfice proportionné à son coût.

Utilise uniquement les éléments réellement observables. Ne déduis pas automatiquement qu'une augmentation d'input prouve une éviction.

### 3. Décision attendue

À partir des preuves recueillies, détermine si nous devons :

- **Conserver la stratégie actuelle**, si le cache est globalement bénéfique.
- **Exclure certains gros LINK de la persistance**, si leur surcoût est démontré.
- **Affiner le critère de persistance**, uniquement si une règle simple et fiable peut être justifiée.

Évite toute solution complexe, tout seuil arbitraire ou tout nouveau `.count()` destiné à calculer la taille des tables.

### 4. Modifications éventuelles

Pour cette première étape, **n'applique aucune modification**.

Présente d'abord ton diagnostic et la correction minimale recommandée, uniquement si les éléments recueillis la justifient.

Ne touche pas :
- Au KSH et aux configurations Spark.
- Aux broadcasts du lot 1.
- Aux règles des 13 contrôles.
- Aux calculs BK/HK/HDIFF et aux diagnostics.
- Aux tables d'audit et à leurs schémas.
- Aux autres optimisations prévues pour le lot 3.

### 5. Contraintes

- Aucun lancement KSH/YARN/Hive.
- Lecture des logs existants autorisée.
- Aucun commit, push, packaging ou déploiement.
- Pas de refactorisation générale.

### 6. Bilan attendu

Fournis un retour concis comprenant :

1. Les HUB/LINK persistés et leurs volumes, lorsque disponibles.
2. Les preuves éventuelles d'éviction ou de recalcul.
3. L'explication la plus probable de l'augmentation d'input.
4. Les gains et coûts observables du cache.
5. Une recommandation claire : conserver ou ajuster la persistance.
6. Le correctif minimal envisagé, si nécessaire, sans encore l'implémenter.

**Objectif : vérifier que le lot 2 ne crée pas de surcoût inutile sur les gros LINK avant de commencer le lot 3.**
