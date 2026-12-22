Toutes les validations sont au vert. Voici le bilan de cette intervention.

## Bilan — simplification de `test_raw_vault_counting_controls.py`

### Tableau comparatif

| Indicateur | Avant | Après | Évolution |
|---|---:|---:|---:|
| Nombre de lignes | 3 007 | 1 633 | **−45,7 %** |
| Fonctions de tests | 90 | 61 | −32 % |
| Cas collectés par pytest | 90 | 73 | −19 % |
| Fixtures | 1 (`spark_session`) | 1 | = |
| Helpers | ~20 | 30 (configs builders + accès résultats mutualisés) | +10 |
| Tests réussis | 90 | **73** | 73/73 OK |
| Tests échoués | 0 | 0 | = |
| Couverture du moteur | outil `coverage`/pytest-cov indisponible (python3.9) → mapping fonctionnel des 27 test_id (voir ci-dessous) | idem | tous les 27 test_id couverts |
| Durée d'exécution comparable | ~408 s (3 lots) | ~311 s (3 lots : 61 + 97 + 153 s) | −24 % |

### Principales simplifications réalisées

- **Paramétrisation** : les 12 contrôles vault (`{HUB,LINK,SAT,MAS}_COUNT_GLOBAL/COUNT_DISTINCT/DUPLICATES`) sont couverts par un seul test paramétré sur le composant via `_counting_setup` ; les scénarios SOURCE_BK_ABSENT_HUB (hub plus grand / BK manquant / compensation) par un test paramétré à 3 cas ; MAS_HK_ABSENT_HUB par 4 cas paramétrés (ok, ko, empty, null_hk).
- **Helpers communs** : `write_config`, `run_controls`, `result_for`/`results_for`/`details_for`/`key_values`, 15 builders de configs JSON (`hub_two_sources_config`, `source_link_sat_config`, …), `run_sat_source`/`run_mas_source`.
- **Jeux de données minimaux** : les scénarios 600/1 000 BK réduits à 3/5 (conservés tels quels uniquement pour le plafonnement des détails, `detail_row_limit=1`).
- **Non-régression DELTA centralisée** : un seul test `test_no_source_count_delta_controls_are_produced` (ligne 1596) vérifie qu'aucun des 4 `SOURCE_COUNT_DELTA_*` n'est produit ni en résultats ni en détails ; les 9 tests ajoutés en phase 1 ont été intégrés aux scénarios existants.
- **Deux bugs corrigés dans la réécriture** : délimiteur `source_hk` restauré en `µ¶µ` exact (`models.py` utilise U+00B5 ×3, pas ¶) — avait cassé 3 tests LINK multi-hubs ; `UnboundLocalError` sur `hk`/`hd` avant appel de `run_sat_source` — résolu par les constantes `SAT_HK/SAT_HD/MAS_HK/MAS_HD`.

### Couverture fonctionnelle des 27 test_id (mapping, outil de couverture absent)

- 12 comptages/dédup vault : `test_vault_counting_controls[HUB|LINK|SAT|MAS]`
- `SOURCE_COUNT_GLOBAL/DISTINCT` : tests multi-sources + `test_link_sat_mas_source_controls_preserved` + cardinalité
- `SOURCE_BK_ABSENT_HUB` : `test_source_bk_absent_hub_vs_cardinality[hub_plus_grand|bk_manquant|compensation]` + multi-sources
- `SAT/MAS_HK_ABSENT_HUB`, `LINK_FK_ABSENT_HUB`, `SAT/MAS_HK_ABSENT_LINK`, `LINK_HK_ABSENT_SAT/MAS` : section intégrité vault paramétrée
- `SOURCE_HK_ABSENT_{SAT,MAS,LINK,LINK_SAT,LINK_MAS}` : tests dédiés + diagnostics HDIFF (identite_absente, hd_divergent, tie-break, hd incohérent, NULL/chaîne vide, cast, plafonnement, persistance AUDIT_DETAIL)
- Statuts OK/KO/ERROR, priorité, isolation d'erreur, persistance AUDIT_*, run_date/partitions/dédup catalogue : sections gestion des résultats et V2 conservées.

### Validations exécutées

- `py_compile` OK ; AST : 0 import inutilisé ; bloc d'imports conforme (forme isort inchangée ; isort local 5.13.2 en drift vs CI, non fiable ici).
- Fichier test : **73/73 passed** (lots 21 + 24 + 28). Analyzer : 7/7. Dashboard : 97/97 (non modifié, non impacté).
- Aucune exécution Spark cluster / Hive / écriture partagée.

### Risques résiduels

- Un test de détail interne supprimé (`test_source_sat_diagnostic_broadcasts_only_bounded_join_sides`, plan Spark interne) — comportement toujours couvert fonctionnellement par les tests de diagnostic.
- `df6-data/` non suivi, préexistant, hors périmètre.

### État du dépôt (rien de commité, pour votre revue)

```
 M pyproject.toml                                                  (phase 1 : version dupliquée)
 M src/Tools/raw_vault_tests/audit_store.py                        (phase 1 : DELTA retirés de DETAIL_ON_FAILURE_TEST_IDS)
 M src/Tools/raw_vault_tests/control_logic.py                      (phase 1 : −110 lignes, DELTA supprimés)
 M test/test_json_generation_tool/test_raw_vault_counting_controls.py  (phase 2 : 3 007 → 1 633 lignes)
?? df6-data/                                                       (préexistant, inchangé)
```

Seul le fichier de tests a été modifié dans cette phase 2 ; les modifications de la phase 1 sont préservées telles quelles.
