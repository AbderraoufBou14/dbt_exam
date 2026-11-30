## Évolution ciblée — Ajouter les BK source dans AUDIT_DETAIL_V2.key_values

Le diagnostic HDIFF des quatre contrôles Source → SAT/MAS/LINK-SAT/LINK-MAS vient d'être implémenté et testé.

Je souhaite maintenant compléter les détails d'audit en ajoutant les **Business Keys (BK) source**, pour permettre aux utilisateurs métier d'identifier facilement les enregistrements concernés.

### 1. Périmètre

Les quatre contrôles :
- `SOURCE_HK_ABSENT_SAT`
- `SOURCE_HK_ABSENT_MAS`
- `SOURCE_HK_ABSENT_LINK_SAT`
- `SOURCE_HK_ABSENT_LINK_MAS`

Pour **chaque anomalie KO**, qu'il s'agisse d'une identité absente ou d'un HDIFF divergent, enrichir `AUDIT_DETAIL_V2.key_values` avec les BK source.

### 2. Restitution attendue

Ajouter un objet JSON `bk_source` contenant les valeurs réelles des colonnes BK côté source, avec leurs noms source.

Exemple simple :

```json
{
  "bk_source": {
    "id": "INST001"
  },
  "hk_srv_exemple": "abc...",
  "hd_srv_exemple": "123...",
  "anomaly_type": "hd_divergent",
  "mismatch_columns": ["tickvaleur"],
  "comparison": "indicative"
}
```

Pour les BK composites, conserver toutes les colonnes constitutives, dans l'ordre des mappings JSON.

Pour LINK-SAT et LINK-MAS, prendre en compte les BK de tous les HUB parents. Prévoir une structure non ambiguë si plusieurs HUB utilisent des noms de colonnes source identiques, en conservant leur rattachement au HUB.

Respecter les valeurs NULL et les types JSON sérialisables.

### 3. Implémentation

- Examiner les mappings BK déjà disponibles dans `SourceVaultReference` et les configurations JSON.
- Récupérer les valeurs BK **de la ligne source réellement associée à l'anomalie**, sans les reconstruire depuis les hash.
- Réutiliser autant que possible le sous-ensemble des anomalies limité à 1 000 détails et le mécanisme de diagnostic existant.
- Veiller aux occurrences sources multiples : ne pas associer arbitrairement la BK d'une autre ligne lorsqu'un tuple technique est partagé.
- Préserver les champs existants de `key_values` et les informations du diagnostic HDIFF.
- Ne pas modifier le calcul des HK/HDIFF, les anti-jointures, les statuts, les comptages, `duplicate_count` ni les limites de détail.
- Ne pas ajouter de vérifications supplémentaires de présence dans les HUB ou les LINK parents.

**Important :** si les BK ne peuvent pas être associées sans ambiguïté à un détail regroupé, ne pas inventer une correspondance. Identifier précisément cette limite dans le bilan, plutôt que de produire une valeur trompeuse.

### 4. Contraintes

- Aucun changement des schémas physiques `AUDIT_*_V2`.
- Pas de nouvelles tables ni de colonnes Hive.
- Pas de modification des KSH, des JSON métier ou du dashboard.
- Garder le fonctionnement historique actuel du moteur.
- Éviter les nouvelles jointures coûteuses et les modifications inutiles.
- Aucun commit, push, packaging ou déploiement.

### 5. Tests et bilan

Ajouter des tests couvrant :
- BK simple et BK composite.
- Plusieurs sources avec des noms BK différents.
- LINK-SAT et LINK-MAS avec plusieurs HUB parents.
- BK NULL.
- `identite_absente` et `hd_divergent`.
- Occurrences sources multiples et absence de modification des comptages.
- Préservation des champs du diagnostic HDIFF.

Exécuter les suites de non-régression counting et analyzer.

À la fin, fournir un bilan concis : fichiers modifiés, structure JSON produite, tests réussis, éventuelles ambiguïtés de mapping et points restant à valider en DEV.

**Objectif : enrichir uniquement l'identification métier des anomalies KO, sans modifier leur détection ni le fonctionnement du moteur.**
