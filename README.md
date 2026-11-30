## Implémentation — Diagnostic des divergences HDIFF dans le moteur d'audit Raw Vault

Nous avons terminé les investigations fonctionnelles et techniques sur les contrôles Source → SAT/MAS/LINK-SAT/LINK-MAS.

Je souhaite maintenant implémenter le mécanisme de diagnostic retenu, en privilégiant **la fiabilité, la simplicité, la lisibilité et un coût Spark maîtrisé**.

### 1. Périmètre

Les quatre contrôles concernés sont :

- `SOURCE_HK_ABSENT_SAT`
- `SOURCE_HK_ABSENT_MAS`
- `SOURCE_HK_ABSENT_LINK_SAT`
- `SOURCE_HK_ABSENT_LINK_MAS`

Ne pas modifier `SOURCE_HK_ABSENT_LINK`, qui ne compare pas de HDIFF.

**Conserver strictement le comportement existant :**
- Comparaison Source → Vault sur tout l'historique disponible.
- Anti-jointures actuelles et gestion null-safe des discriminants.
- Calculs HK/HDIFF, filtres JSON et conventions du loader.
- Résultats OK/KO/ERROR, `test_id`, `value`, comptages et gestion des détails.
- Aucune évolution vers un contrôle incrémental ou un filtrage par date.

### 2. Mécanisme de diagnostic

Le diagnostic intervient **uniquement lorsqu'un contrôle produit des KO**, sur les anomalies retenues dans `AUDIT_DETAIL_V2`, après application de la limite existante de 1 000 lignes maximum.

Pour chaque tuple source KO `(HK, [discriminants], HDIFF)` :

**Cas A — Identité absente**

Rechercher dans le satellite/MAS cible toutes les lignes ayant le même HK et les mêmes discriminants éventuels.

Si aucune ligne n'existe :
- `anomaly_type = "identite_absente"`
- `mismatch_columns = []`
- Aucune comparaison de payload.

**Cas B — HDIFF divergent**

Si une ou plusieurs lignes Vault correspondent au HK et aux discriminants :
- `anomaly_type = "hd_divergent"`
- Sélectionner la version de référence ayant le `ldts` le plus récent.
- Prévoir un départage déterministe en cas d'égalité de `ldts`, notamment par HDIFF et `rsrc` si disponibles.
- Comparer chaque colonne du payload source avec la colonne correspondante stockée dans la version Vault retenue.
- Produire `mismatch_columns` : liste des noms de colonnes présentant une divergence.

Utiliser exactement les conventions de normalisation du loader pour les comparaisons : cast string, gestion des NULL et correspondances de colonnes du JSON.

**Important :** cette comparaison est indicative. La dernière version Vault n'est pas nécessairement l'état historique attendu de la ligne source. Ne jamais présenter `mismatch_columns` comme la cause certaine du KO.

### 3. Contrôle de fiabilité du diagnostic

Avant d'attribuer une divergence aux colonnes du payload, vérifier la cohérence du HDIFF de la version Vault retenue en le recalculant depuis ses colonnes payload stockées.

Si le HDIFF recalculé ne correspond pas au HDIFF stocké, ou si les colonnes nécessaires sont indisponibles :
- Ne pas produire de diagnostic de colonnes potentiellement trompeur.
- Signaler explicitement que le diagnostic est indisponible ou non fiable, avec sa raison.
- Ne pas modifier le résultat KO du contrôle principal.

Ce contrôle supplémentaire sert uniquement à qualifier le diagnostic.

### 4. Restitution dans les tables V2

Conserver le schéma physique actuel de `AUDIT_DETAIL_V2`.

Enrichir uniquement le JSON `key_values` en conservant toutes les clés déjà présentes.

Structure attendue, à adapter aux conventions du code existant :

```json
{
  "hk_srv_exemple": "abc...",
  "hd_srv_exemple": "123...",
  "anomaly_type": "hd_divergent",
  "mismatch_columns": ["colonne_a", "colonne_b"],
  "reference": {
    "ldts": "2026-11-25 02:00:00",
    "hd": "456..."
  },
  "comparison": "indicative"
}
```

Pour les identités absentes, ne pas inventer de version de référence.

Prévoir une indication exploitable si le diagnostic est impossible.

Ne pas ajouter de nouvelles colonnes Hive, de table supplémentaire ni de V3. Ne pas modifier `run_date`, les partitions ou les autres tables d'audit.

### 5. Intégration PySpark

Réutiliser autant que possible les fonctions et DataFrames existants.

Points d'attention :

- Ne pas déclencher des jointures source/Vault supplémentaires sur l'ensemble des données lorsque le contrôle est OK.
- Limiter le sous-ensemble des anomalies **avant les jointures de diagnostic**.
- Éviter les explosions de lignes liées aux versions historisées du Vault ou aux occurrences multiples côté source.
- Préserver les détails existants, leur nombre, leurs clés et `duplicate_count`.
- Ne pas introduire de `collect()` massif ou de recalculs Spark inutiles.
- Éviter de dupliquer quatre fois la même logique : mutualiser le diagnostic lorsque c'est pertinent, sans sur-ingénierie.

Si une hypothèse sur le contenu des DataFrames ou le mapping source/payload est incorrecte, inspecter l'implémentation avant de modifier le code.

### 6. Tests indispensables

Ajouter des tests ciblés couvrant :

1. Contrôle OK : diagnostic non déclenché.
2. HK absent : `identite_absente`.
3. HK présent avec HDIFF différent : colonnes divergentes identifiées.
4. Plusieurs versions historisées : sélection du dernier `ldts`.
5. Plusieurs candidats ayant le même `ldts` : sélection déterministe.
6. MAS avec discriminants multiples et discriminants NULL.
7. LINK-SAT et LINK-MAS.
8. Valeurs NULL, chaînes vides, types et normalisation.
9. HDIFF Vault incohérent avec le payload : diagnostic non fiable.
10. Occurrences sources multiples, limite de 1 000 détails et absence de modification des comptages KO.

Exécuter ensuite les tests de non-régression existants, notamment les suites counting et analyzer.

### 7. Contraintes de réalisation

- Ne modifier que les modules réellement nécessaires.
- Ne pas toucher aux KSH, aux JSON métier, aux tables V2 physiques ni au dashboard Streamlit.
- Pas de commit, push, packaging ou déploiement.
- Pas d'exécution Hive/YARN sans demande explicite.

### 8. Bilan attendu

Après implémentation, fournir :

- Fichiers et fonctions modifiés.
- Description du mécanisme effectivement implémenté.
- Exemple de `key_values` pour chaque type d'anomalie.
- Tests exécutés et résultats.
- Impacts éventuels sur les performances Spark.
- Limites ou cas non couverts à vérifier lors de l'exécution réelle en DEV.

**Objectif final : permettre aux utilisateurs métier de comprendre pourquoi une ligne Source → SAT/MAS est KO et, lorsque la comparaison est fiable, identifier les colonnes payload qui diffèrent de la version Vault de référence, sans modifier la logique métier des contrôles existants.**
