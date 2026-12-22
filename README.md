# Bilan DF6DFM-75 — suppression des `SOURCE_COUNT_DELTA_*` et fix `pyproject.toml`

Aucune exécution cluster (Spark/YARN/Hive) lancée, aucun commit effectué — les modifications sont dans le working tree pour revue.

## A. Modifications réalisées

| Fichier | Changement | +/- |
|---|---|---|
| `src/Tools/raw_vault_tests/control_logic.py` | Suppression de `_run_source_delta_controls` (fonction + commentaire, 100 lignes), de son appel dans `execute_counting_controls`, et de `_left_anti_keys` (anti-jointure utilisée exclusivement par les DELTA) | −110 |
| `src/Tools/raw_vault_tests/audit_store.py` | Suppression des 4 test_id DELTA dans `DETAIL_ON_FAILURE_TEST_IDS` (les ABSENT restent enregistrés) | −4 |
| `pyproject.toml` | Suppression du `version="0.0.24"` dupliqué (ligne 8 du merge) | −1 |
| `test/test_json_generation_tool/test_raw_vault_counting_controls.py` | 3 tests DELTA supprimés ; 9 tests de non-régression ajoutés + helpers (`DELTA_TEST_IDS`, `assert_no_delta_results`, `write_hub_single_source_config`, `hub_dataframe_with_bks`) | +309/−46 |

**Justifications** :
- Version retenue **0.0.25** : c'est le parent branche `9cedb59` qui la porte (release `d6c27cf` = 0.0.24), et le packaging de la branche produit `bin/df6-0.0.25_venv`. Aucune montée de version arbitraire. TOML validé avec `tomllib` (python3.11) : `version = 0.0.25`.
- `_hub_bk_composite_expression` **conservée** : encore utilisée par `SOURCE_BK_ABSENT_HUB` (`_run_source_hub_controls`). Idem pour `_source_bk_composite_expression`, `count_distinct`, `source_hash_key_expression`, `source_hdiff_expression` (tous utilisés par les contrôles conservés — vérifié par grep, aucun nom orphelin).
- Caches/persistances (lots 2/3 : persist HUB, union des détails persistée une fois) **conservés** : utilisés par les autres contrôles.
- `models.py`, `config_loader.py`, `engine.py`, `controls.py`, `__init__.py`, `analyzer.py` : inspectés, **aucune référence DELTA**, aucune modification (pas de refactoring).
- Schémas des 4 tables AUDIT, partitionnement, écritures append, dédup `AUDIT_TEST`, statut global ERROR>KO>OK : **inchangés**. Aucune donnée historique supprimée/purgée.

## B. Inventaire final des contrôles

Méthode de comptage : test_id distincts produits par le moteur (patterns dans `control_logic.py`).

| Famille | Avant | Après |
|---|---|---|
| Comptages vault `{HUB,LINK,SAT,MAS}_{COUNT_GLOBAL,COUNT_DISTINCT,DUPLICATES}` | 12 | 12 |
| Comptages source `SOURCE_COUNT_GLOBAL`, `SOURCE_COUNT_DISTINCT` (par paire cible/source) | 2 | 2 |
| Contrôles ABSENT source→vault (6) + intégrité vault (7) | 13 | 13 |
| **`SOURCE_COUNT_DELTA_{HUB,LINK,SAT,MAS}`** | **4** | **0 (supprimés)** |
| **Total test_id** | **31** | **27** |

Suppression exclusive des 4 DELTA ; tous les autres contrôles conservés fonctionnellement identiques.

## C. Impacts performances (théoriques, aucune mesure inventée)

Actions Spark supprimées par exécution (uniquement dans l'ancien bloc DELTA) : par hub — unions de populations sources, 2 `count_distinct`, anti-jointure vault→source + `groupBy/count` + `count()` des détails ; par paire LINK/SAT/MAS — 2 `count_distinct`, anti-jointure null-safe, agrégats et détails. S'y ajoute la production des détails DELTA positifs (plafonnés à 1000) et leur persistance. Les comptages `SOURCE_COUNT_*` et `*_COUNT_*` restent inchangés (mêmes actions qu'avant).

## D. Résultats des validations

- **Moteur** `test_raw_vault_counting_controls.py` : **90 passed** (3 batches de 30 : 103 s / 129 s / 176 s ; 84 − 3 DELTA + 9 nouveaux). Couvre les cas 1-8 demandés : absence des 4 DELTA (résultats + détails + `AUDIT_*` + `DETAIL_ON_FAILURE_TEST_IDS`), cas 2 (600/1000, aucun KO), cas 3 (10 BK manquantes → KO + 10 détails), cas 4 (compensation de cardinalités toujours détectée par ABSENT), cas 5 (multi-sources même objet), cas 6 (LINK/SAT/MAS), cas 7 (erreur technique isolée en ERROR, poursuite), cas 8 (persistance, statuts, `category="COUNT"`).
- **Analyzer** `test_rawVaultTestsAnalyzer.py` : **7 passed**.
- **Dashboard** `test_dashboard_app.py` : **97 passed** (code et tests non modifiés).
- `py_compile` sur les 7 modules du moteur : OK. `tomllib` sur `pyproject.toml` : OK.
- isort : le isort local 5.13.2 rejette aussi des fichiers **non modifiés** (`engine.py`, version HEAD de `control_logic.py`) — dérive de version vs isort 8 du CI ; le diff ne touche **aucun bloc d'imports** (2 hunks de suppression pure dans `control_logic.py`), donc conformité isort-8 préservée. À confirmer par le job CI `dx_py_code_formatting`.
- Références `SOURCE_COUNT_DELTA` restantes : uniquement les tests de non-régression (justifiées), le dashboard (hors périmètre, inchangé — il sait déjà afficher les anciennes lignes DELTA historiques), `test_dashboard_app.py` (inchangé), et `bin/df6-0.0.25_venv/` (artefact généré non suivi, hors périmètre).
- **Non exécutés** : le reste de la suite dépôt (349 tests au total) — `test_createJson*` / `test_raw*` n'importent pas le moteur (vérifié par grep) ; aucun lancement Spark/YARN/Hive.

## E. Compatibilité

- Schémas AUDIT, partitionnement `run_date`, modes d'écriture : inchangés. Anciens runs/lignes DELTA dans Hive **préservés** (append-only, aucune purge) et toujours lisibles par le dashboard.
- Dashboard en lecture seule : `data.py` agrège génériquement par `test_id` (pas de filtre codé en dur sur DELTA) ; les branches DELTA de `app.py` sont de simples préfixes qui ne se déclencheront plus sur les nouveaux runs. **Aucune incompatibilité détectée** ; aucun correctif dashboard nécessaire dans cette intervention.
- Exécutions `-b all` / objet / multi : inchangées (KSH non modifié). Packaging : `pyproject.toml` valide, version 0.0.25 cohérente avec `bin/df6-0.0.25_venv`.

## F. État final du dépôt

- Branche `feature/test_75_qualité_de_données`, départ `8179d82d1e11…`. `git status` : 4 fichiers modifiés (`pyproject.toml`, `audit_store.py`, `control_logic.py`, `test_raw_vault_counting_controls.py`) + `?? df6-data/` (non suivi, intouché). **Aucun commit/push/branche.**
- Diff : 309 insertions, 161 suppressions, 4 fichiers, aucun fichier hors périmètre.
- Avant commit : revue du diff + re-run CI (isort 8, pytest). Hors périmètre mais à signaler : le venv déployé `bin/` contient encore l'ancien moteur (resync au prochain packaging via `shellapp/packaging.KSH`), l'écart `Pattern_vault_utils` 2.0.4 (tests) vs 2.1.2 (pyproject), et le flag KSH mort `--show-sat-source-join` — laissés tels quels conformément au §5. Aucun blocant constaté.
