# DF6DFM-75 — Étude de faisabilité : DELTA informatifs dérivés des comptages existants

**État analysé** : `feature/test_75_qualité_de_données` @ `8179d82d1e115b7b86021d828128d1e36a14fce8`, lecture seule (aucune modification, aucun lancement, aucune requête, aucun test). Légende `[OBS]`/`[Dé]`/`[AC]`.

---

## 2. Disponibilité des métriques existantes

Ordre d'exécution dans `execute_counting_controls` (`control_logic.py:1242-1250`) :

```
l.1243  _run_table_counting_controls(ctx, table_configs)      ← COUNT vault
l.1245  _run_source_hub_controls(ctx)                        ← SOURCE_BK_ABSENT_HUB
l.1246  _run_source_counting_controls(ctx)                   ← SOURCE_COUNT_GLOBAL/DISTINCT
l.1247  _run_source_delta_controls(ctx)                     ← SOURCE_COUNT_DELTA_*
```

Réponses précises :

| Question | Réponse [OBS] |
|---|---|
| Quand les COUNT_DISTINCT vault sont-ils calculés ? | Dans `_run_table_counting_controls`, **avant** les DELTA : l.441 `distinct_count = count_distinct(dataframe, table_config.uniqueness_columns)` — action Spark exécutée là (`count_distinct` = `select(*cols).dropDuplicates().count()`, l.44-45) |
| Quand les SOURCE_COUNT_DISTINCT ? | Dans `_run_source_counting_controls`, **avant** les DELTA : l.583 `distinct_count = count_distinct(keyed, key_columns)` |
| Disponibles en mémoire au moment des DELTA ? | **Oui** : ce sont des `int` Python stockés dans `ctx.results` via `_result(...)` (l.158-180) → `CountingControlResult.value: Optional[int]` (`models.py:158-174`, dataclass, pas un DataFrame) |
| Récupération sans nouvelle action Spark ? | **Oui** : simple lecture de `ctx.results` (liste Python déjà matérialisée). Les `.count()` ont déjà été exécutés |
| Les DELTA actuels réutilisent-ils ces résultats ? | **Non** : `_run_source_delta_controls` recalcule tout — HUB l.637-642 (`count_distinct(source_keys)` + `count_distinct(hub_keys)`), LINK/SAT/MAS l.668-673 — puis anti-jointure + détails si delta>0 (HUB l.643-655, LINK/SAT/MAS l.684-698). Les DataFrames sont mémoïstes/persistés (`_RunContext.load_table` l.310-328 persist HUB, `load_source` l.330-343), donc les recalculs sont des **actions Spark redondantes sur données déjà chargées** |
| Simple soustraction en Python ? | **Oui** : `delta = vault_value - source_value` sur les `int` de `ctx.results` |

Calculs redondants identifiés [OBS] : pour LINK/SAT/MAS, `vault_distinct` recaliné l.672 est **strictement égal** à `{C}_COUNT_DISTINCT` (mêmes `uniqueness_columns`, même DF mémoïsé) ; `source_distinct` recaliné l.671 est **strictement égal** à `SOURCE_COUNT_DISTINCT` de la paire (mêmes expressions de clés, mêmes filtres). Pour HUB, voir §3.

## 3. Compatibilité des granularités

| Composant | Clés `{C}_COUNT_DISTINCT` vault | Clés `SOURCE_COUNT_DISTINCT` | Clés `SOURCE_COUNT_DELTA_*` actuel | Équivalence | Réutilisation |
|---|---|---|---|---|---|
| **HUB** | `(hk_hrv_<dest>,)` (`models.py:216-217`, `uniqueness_columns_for`) | composite BK source : `_source_bk_composite_expression` → `__source_count_key` (l.567-572) | vault : composite BK `__delta_key` = `_hub_bk_composite_expression` sur `bk_*` (l.278-285, utilisé l.640-641) — **pas la hk** ; source : union des composites par source (l.630-637) | vault : `distinct(hk)` vs `distinct(composite bk)` — égales **si** `hk = sha2(composite)` injectif (vrai en pratique, sha256) et règle défaut identique (le loader applique `bk_default_value` aux `bk_` stockées, `load_hub.py:135-141`, donc le composite côté hub est déjà « defaulté ») → **équivalent sous hypothèse de non-collision** [Dé]. Source : identique pour mono-source ; **union ≠ somme** en multi-source | mono-source : oui, exacte. multi-source (même objet) : non (somme ≠ union) |
| **LINK** | `(hk_lrv,)` | `source_hash_key_expression` → `hk` (l.226-248, utilisé l.575-577) | `key_columns = uniqueness_columns` = `(hk_lrv,)` (l.666-668, 671-672) | **strictement équivalente** [OBS : mêmes expressions, mêmes filtres l.549-551 vs l.668-670, même population `_histo` `config_loader.py:162`] | oui, exacte, par paire |
| **SAT** | `(hk, hd)` (`models.py:218`) | `hk` reconstruite + `hd` = `source_hdiff_expression` (l.250-259, l.578-581) | idem (l.666-672) | **strictement équivalente** [OBS] | oui |
| **MAS** | `(hk, *discriminants, hd)` (`models.py:217-218`) | idem + `discriminant_columns` (l.576-577) | idem (l.666-672) | **strictement équivalente** [OBS] (discriminants hors HD des deux côtés, `models.py:218`) | oui |

Points de détail vérifiés : filtres appliqués des deux côtés (`filtre` l.549-551, l.627-629, l.668-670) ; NULL → `~~Null~~` via `_null_safe_str` (l.221-222) identique ; `bk_default_value` si toutes les clés null, côté source uniquement (l.261-276) — cohérent car côté vault les `bk_` sont déjà defaultés au chargement ; ordre des mappings préservé ; population identique (`<src>_histo`, `config_loader.py:141-145`, exception `SOURCE_TABLES_WITHOUT_HISTORY_SUFFIX` `models.py:48-50`).

**HUB hk vs BK composite** : ne pas présupposer l'égalité — elle repose sur `hk_hrv = sha2(concat_ws("µµµ", composite_bk))` côté loader (`fonctions_vault.py:92-110`) et sur l'absence de collision sha256 [Dé]. Numériquement équivalente en pratique ; si l'on veut l'exactitude formelle sans cette hypothèse, il faudrait un `count_distinct` sur le composite côté vault (action Spark) — ce qui contredit l'objectif.

## 4. Association métriques sources ↔ cibles

`CountingControlResult` porte `component`, `test_id`, `target_table_name`, `target_physical_table_name`, `source_table_name`, `value`, `status` (`models.py:158-174`). Un dictionnaire temporaire suffit [OBS] :

```python
counts = {(r.component, r.target_table_name, r.test_id, r.source_table_name): r
          for r in ctx.results if r.status != "ERROR" and r.value is not None}
vault  = counts.get((comp, dest, f"{comp}_COUNT_DISTINCT", None))          # source_table_name NULL côté vault
source = counts.get((comp, dest, "SOURCE_COUNT_DISTINCT", ref.source_table_name))
delta  = vault.value - source.value
```

Risques : résultats en ERROR (`value=None`, `_store_error` l.383-384) → les exclure et propager un ERROR sur le DELTA (conserve les erreurs techniques) ; métrique manquante (colonne manquante l.433-438, exception) → idem ; collision : la clé 4 champs est unique par run (`seen` l.543, 659) ; `source_table_name` NULL sur `DELTA_HUB` par design (l.636) mais renseigné sur `SOURCE_COUNT_DISTINCT` → l'association HUB se fait via `hub_refs[0].source_table_name` quand il n'y a qu'une source.

## 5. Situations multi-sources

| Situation | DELTA dérivé calculable sans Spark ? | Équivalent au DELTA actuel ? | Recommandation |
|---|---|---|---|
| HUB mono-source | oui (`vault HK distinct` − `source distinct`) | oui (sous non-collision sha256) [Dé] | dériver |
| HUB multi-sources, **même objet** (`instrument`, `portefeuille`, `tiers`, ESG) | oui mais **somme des distincts ≠ distinct de l'union** | **non** — `delta_dérivé ≤ delta_actuel`, peut devenir négatif artificiellement | ne pas dériver ; émettre `value=NULL` (champ nullable, `audit_store.py:82`) ou garder le calcul actuel |
| HUB multi-sources **cross-objets** (`operation`, `position`, `couru`, `flux_financiers`) | non — le moteur ne voit que l'objet audité | le DELTA actuel est déjà partiel (union = sources de l'objet seul) ; la dérivation ne change rien | non détectable sans registre global (exclu par les contraintes) → le problème des KO se règle par le **statut informatif**, pas par la dérivation |
| LINK multi-source même objet (`lrv_position_couru` ×4) | oui | **oui** — le DELTA LINK est **par paire** (dest, source), pas d'union (l.653-698 boucle par paire) | dériver par paire |
| SAT / MAS mono-source | oui | oui, exacte | dériver |

Le moteur **ne peut pas** détecter qu'une cible est partagée entre plusieurs objets avec ses seules informations actuelles (config-path = un objet ; pas de registre — exclu) [OBS].

## 6. Impacts de la simplification

| Fichier | Impact |
|---|---|
| `control_logic.py` | seul fichier à modifier : réécrire `_run_source_delta_controls` (l.610-698) en dérivation depuis `ctx.results` ; supprimer les blocs détails DELTA (l.643-655, 684-698) ; conserver `_store_error` (métriques manquantes → ERROR) et le `seen` (l.657-661) ; garder `test_id`, `value` signée, `source_table_name` |
| `models.py` | aucun |
| `audit_store.py` | schémas inchangés ; `DETAIL_ON_FAILURE_TEST_IDS` (l.121-140) : les 4 DELTA peuvent rester (aucune ligne ne sera produite) ou être retirés — pas de changement de schéma ; `category` actuellement hardcodé `"COUNT"` (l.279) → une ligne pour mettre `"INFO"` sur les DELTA afin de distinguer indicateur vs contrôle de conformité **sans nouveau statut** |
| Dashboard | `control_family` (`app.py:739-757`) classe déjà `SOURCE_COUNT_*` ; `delta_display` « écart ±N » (`app.py:441-447`) continue de fonctionner ; statut OK → affiché comme informatif |
| Tests | `test_raw_vault_counting_controls.py` : tests DELTA à adapter (dont `test_..._delta_negative_no_detail` l.458) |
| Historique AUDIT_RESULT | append-only : les anciens KO DELTA restent, les nouveaux seront OK — pas de migration |
| Gamera | même `test_id` + `value` signée ; le statut passe KO→OK pour les DELTA : à flaguer dans le contrat [AC] |
| KSH / JSON / schémas AUDIT | inchangés |

## 7. Gains potentiels (statiques, sans mesure)

| Opération | Actuellement (par exécution) | Après dérivation | Gain |
|---|---|---|---|
| `count_distinct` vault DELTA (HUB: sur gros hub; ×2 pour source) | 2 actions shuffle/agrég par hub + 2 par paire LINK/SAT/MAS (l.637-642, 671-672) | 0 (valeurs déjà calculées l.441, l.583) | suppression de toutes les agrégations distinct dédiées aux DELTA |
| Re-keying source (`withColumn` composite/hk/hd) + union HUB (l.628-636) | oui | 0 | suppression |
| Anti-jointure inverse + groupBy + count + limit détails DELTA (l.643-655, 684-698) | oui si delta>0 | 0 | suppression des shuffles d'anti-jointure et de la production de détails DELTA |
| persist/union des détails (l.1265-1268) | partiel (moins de branches DELTA) | réduit | moindre pression mémoire |
| Lectures Hive | inchangées (memoïsation conservée, HUB persistés — toujours utilisés par COUNT/ABSENT) | 0 | aucun changement |

## 8. Verdict

| Contrôle | Métriques déjà disponibles | Granularité compatible | Calcul sans Spark | Pertinence fonctionnelle | Recommandation |
|---|---|---|---|---|---|
| `DELTA_HUB` | oui (COUNT_DISTINCT hk + SOURCE_COUNT_DISTINCT par source) | mono-source : oui [Dé sha256] ; multi-source : non (union) | oui si mono-source | moyenne — le vrai sujet est le KO cross-objets, que la dérivation ne résout pas | **informatif (OK) + valeur dérivée si mono-source, NULL sinon ; jamais KO** |
| `DELTA_LINK` | oui | oui, exacte, par paire | oui | bonne (sens vault→source non couvert par ABSENT) | **AB : dériver + informatif** |
| `DELTA_SAT` | oui (hk+hd) | oui, exacte | oui | bonne (dérive de versions) | **AB : dériver + informatif** |
| `DELTA_MAS` | oui (hk+disc+hd) | oui, exacte | oui | bonne | **AB : dériver + informatif** |

**Comparaison A / B / AB** :
- **A (suppression des 4 DELTA)** : perd le seul signal vault→source (delta>0) non couvert par les ABSENT ; à éviter seule.
- **B (calcul actuel + informatif)** : correct mais conserve anti-jointures, unions et détails DELTA inutiles → coût Spark maintenu sans bénéfice.
- **AB (dérivation + informatif)** : réaliste et **contenue** — la complexité ajoutée se limite à un dictionnaire + une soustraction dans `_run_source_delta_controls`, plus une ligne de `category` ; elle ne touche ni les schémas, ni le KSH, ni les JSON, ni les ABSENT. Le seul point de vigilance est le HUB multi-sources (ne pas dériver la somme comme un union).

**Recommandation globale** : **AB pour LINK/SAT/MAS** (dérivation exacte, zéro action Spark, statut informatif) ; **B+AB hybride pour HUB** : statut informatif systématique (c'est ce qui supprime les 23 faux KO cross-objets, que la dérivation ne peut pas détecter sans registre exclu) + valeur dérivée uniquement quand l'objet déclare une seule source du hub, `value=NULL` sinon. Si ce compromis HUB paraît trop fin, le repli minimal est **B pour HUB** (informatif, calcul actuel conservé) + **AB pour LINK/SAT/MAS**.

**Pseudo-code minimal** (intégration dans l'architecture actuelle, `control_logic.py` seul + 1 ligne `audit_store.py`) :

```python
def _run_source_delta_controls(ctx):                      # remplace l.610-698
    counts = {(r.component, r.target_table_name, r.test_id, r.source_table_name): r
              for r in ctx.results if r.status != "ERROR" and r.value is not None}
    # HUB
    refs_by_dest = {}
    for ref in load_source_hub_references(ctx.config_path):
        refs_by_dest.setdefault(ref.hub_dest_table_name, []).append(ref)
    for dest, refs in refs_by_dest.items():
        cfg = ctx.table_configs_by_component_and_name.get(("HUB", dest))
        if cfg is None: continue
        vault = counts.get(("HUB", dest, "HUB_COUNT_DISTINCT", None))
        if vault is None:
            _store_error(ctx, cfg, "SOURCE_COUNT_DELTA_HUB", cfg.uniqueness_columns, "HUB_COUNT_DISTINCT indisponible"); continue
        value = None
        if len(refs) == 1:                                     # mono-source : dérivation exacte
            src = counts.get(("HUB", dest, "SOURCE_COUNT_DISTINCT", refs[0].source_table_name))
            if src is None:
                _store_error(ctx, cfg, "SOURCE_COUNT_DELTA_HUB", cfg.uniqueness_columns, "SOURCE_COUNT_DISTINCT indisponible"); continue
            value = vault.value - src.value
        # multi-sources : union non reconstructible sans action Spark -> value NULL (informatif)
        ctx.results.append(_result(ctx.run_id, cfg, "SOURCE_COUNT_DELTA_HUB", "OK", value, cfg.uniqueness_columns))
    # LINK / SAT / MAS : par paire (dest, source), dérivation exacte
    for component in ("LINK", "SAT", "MAS"):
        test_id = f"SOURCE_COUNT_DELTA_{component}"
        seen = set()
        for ref in load_source_table_references(ctx.config_path, component):
            cfg = ctx.table_configs_by_component_and_name.get((component, ref.dest_table_name))
            if cfg is None: continue
            key = (ref.dest_table_name, ref.source_table_name)
            if key in seen: continue
            seen.add(key)
            vault = counts.get((component, ref.dest_table_name, f"{component}_COUNT_DISTINCT", None))
            src = counts.get((component, ref.dest_table_name, "SOURCE_COUNT_DISTINCT", ref.source_table_name))
            if vault is None or src is None:
                _store_error(ctx, cfg, test_id, cfg.uniqueness_columns, "comptage indisponible", source_table_name=ref.source_table_name); continue
            ctx.results.append(_result(ctx.run_id, cfg, test_id, "OK", vault.value - src.value,
                                       cfg.uniqueness_columns, source_table_name=ref.source_table_name))
# audit_store.py l.279 : "category": "INFO" if result.test_id.startswith("SOURCE_COUNT_DELTA") else "COUNT"
```

Fonctions à modifier : `_run_source_delta_controls` (réécriture ci-dessus) ; `_audit_test_rows` (catégorie INFO, l.268-286). À supprimer : blocs détails DELTA (l.643-655, 684-698). À conserver : `_store_error`, `_result`, mémoïsation, ABSENT et diagnostics inchangés, KSH, schémas, `DETAIL_ON_FAILURE_TEST_IDS` (neutre). Tests à mettre à jour : ceux de `test_raw_vault_counting_controls.py` sur les DELTA.

*Lecture seule effectuée sur `8179d82d` — aucune modification, aucun lancement, aucune requête, aucun test exécuté.*
