Tous les éléments sont rassemblés et vérifiés sur le code post-merge. Voici le bilan complet.

---

# DF6DFM-75 — Bilan technique et fonctionnel du moteur d'audit Raw Vault (état post-merge)

## 0. Contexte et état de référence

- **Branche** : `feature/test_75_qualité_de_données`, **HEAD `8179d82d1e115b7b86021d828128d1e36a14fce8`** (2026-12-21 11:13 +0100, « maj de la branche en mergeant les changement depuis origin/release » = merge de `origin/release` @ `d6c27cf`). Working tree propre sauf `?? df6-data/` (clone release non suivi, ne pas committer).
- **Périmètre étudié** : `src/Tools/raw_vault_tests/` (7 fichiers, 2817 lignes), `src/Tools/dashboard/` (app.py 1356 l., data.py 774 l., launcher.py 295 l.), `shell/DDDF6AJR1_RAW_VAULT_AUDIT.KSH` (147 l.), `parm/raw/` (40 objets init + 41 récurrents post-merge), `pyproject.toml`, CI, `bin/df6-0.0.25_venv`.
- **Vérification des acquis précédents** : après merge, `parm/raw` est **identique à release** (les 4 objets `operation_sigma_cliext`, `position_quot_sigma_cliext`, `indicateur_esg`, `notation_esg` sont désormais dans la branche feature). Le KSH et `src/Tools` sont **inchangés** par le merge (`git diff 9cedb59..HEAD -- shell/ src/Tools/` : seul pyproject +1 ligne côté packaging). La cause racine des KO DELTA_HUB (périmètre de déclaration par objet) **reste valable** ; elle est même renforcée : post-merge, les 3 sources de `hrv_operation` existent dans le dépôt mais dans **3 objets distincts**, que l'audit traite toujours séparément.
- **Deux anomalies nouvelles du merge** [OBS] : `pyproject.toml` contient **deux lignes `version=`** (l.7 `0.0.25`, l.8 `0.0.24`, sans marqueurs de conflit) → TOML invalide (`tomllib` : `Cannot overwrite a value, line 8`) ; écart de dépendances `Pattern-vault-utils==2.1.2` (pyproject:25) vs `2.0.4` (`test/requirements.txt`).
- Légende : `[OBS]` = vérifié dans le code cité ; `[Dé]` = déduction ; `[AC]` = à confirmer hors dépôt.

---

## 1. Architecture et fonctionnement de bout en bout

```
Control-M ──► shell/DDDF6AJR1_RAW_VAULT_AUDIT.KSH -d <date> -t audit -c raw -b <objets|all>
   │  RAW_VAULT_BRANCHES = find ${_YCDPARM}/raw/init -maxdepth 1 -type d  (si all)  ou  -b a,b → tr ',' ' '   (KSH:26-31)
   │  boucle SÉQUENTIELLE par branche (KSH:57-140), 1 spark3-submit par branche (KSH:75)
   │  par branche : _CONFIG_DIR=${_YCDPARM}/raw/init/${branche} ; _JSON_FILE=${_CONFIG_DIR}/df6_raw_vault_*.json (62-63)
   │  --files ${_JSON_FILE},…  → seuls les JSON de l'objet sont embarqués dans le cwd du driver (99)
   │  spark3-submit … MAIN=<venv>/Tools/raw_vault_tests/controls.py  (KSH:46)
   │     --config-path . --object-name ${branche} --hive-database db_<env>_df6_brute
   │     --source-database-prefix db_<env> --audit-database db_<env>_df6_travail  (108-112)
   ▼
controls.py (91 l.) : point d'entrée stable, résout project_root, ré-exporte engine, __main__ → engine.main()
   ▼
engine.py main() (110 l.) : parse args (parse_known_args, --ctrlm/--jobconfiguration/--logconfiguration ignorés, l.49-61)
   → _resolve_control_targets(config_path, object_name) (l.31-45) : object_name≠all → 1 cible ; "all" → sous-répertoires de config-path
   → pour chaque cible : execute_counting_controls(...) puis write_audit_tables(..., object_name=cible) (l.75-90)
   → exit 2 si ≥1 résultat ERROR, sinon 0 (KO inclus) (l.102,108) ; libération caches en finally (l.105-108)
   ▼
control_logic.py execute_counting_controls (l.1207-1274)
   → config_loader.load_raw_vault_table_configs(".") : lit UNIQUEMENT les JSON embarqués de l'objet
   → _RunContext (l.288) : load_table (mémoïsé + persist MEMORY_AND_DISK pour HUB seuls, l.310-328),
     load_source (base = prefix+suffixe_base_source, l.330-343)
   → 8 familles de contrôles (l.1243-1254) : comptages vault, SOURCE_HUB, SOURCE_COUNTING, SOURCE_DELTA,
     SAT/MAS/LINK référentiels, SOURCE_TABLE (SAT/MAS/LINK)
   ▼
audit_store.py write_audit_tables (l.315-382) → append insertInto AUDIT_TEST (dédup) / AUDIT_RUN / AUDIT_RESULT / AUDIT_DETAIL
   dans db_<env>_df6_travail, PARQUET, partition run_date (date UTC de started_at)
   ▼
dashboard Streamlit (app.py/data.py/launcher.py) : JDBC Impala + repli CLI, INVALIDATE METADATA, cache 60 s,
   3 vues (globale / analyse objet / lancement), lecture de db_<env>_df6_travail.AUDIT_*
```

**Composants et responsabilités** :

| Composant | Responsabilité | Entrées → sorties | Infos perdues |
|---|---|---|---|
| KSH (147 l.) | boucle objets, kerberos, submit, codes retour | `-b` → N submits séquentiels, N run_id | aucun partage de contexte entre submits |
| `controls.py` | entrypoint stable (venv) | args CLI → engine | — |
| `engine.py` | façade, résolution cibles, boucle, exit code | config-path=. (cwd = JSON de l'objet seul) | **visibilité des objets frères perdue ici** (et déjà au `--files` du KSH) |
| `models.py` | nommage `hrv_/lrv_/srv_/mrv_`, `hk_/hd_`, hash (`"µµµ"`, `"~~Null~~"`), dataclasses | — | — |
| `config_loader.py` | parse JSON HUB/LINK/SAT/MAS de l'objet, références sources, dédup `seen_*` **par fichier/objet** | JSON objet → RawVaultTableConfig / *Reference | sources des autres objets |
| `control_logic.py` | 34 fonctions, primitives + 8 familles de contrôles | configs + tables Hive → CountingControlRun (results + details DF) | — |
| `audit_store.py` | schémas + écriture append AUDIT_* | run → 4 tables Hive | pas d'overwrite (historique conservé) |
| `analyzer.py` | analyseur de spec CSV (EXISTING/NEW/AMBIGUOUS) | CSV spec → rapport | **hors production** : appelé uniquement par les tests [OBS] |
| dashboard | restitution + lancement KSH | AUDIT_* → 3 vues | pas d'agrégation par table physique [OBS] |

---

## 2. KSH et granularité d'exécution — les 4 scénarios

Post-merge, `parm/raw/init` contient **40 objets**. Le KSH est **inchangé** par le merge [OBS].

| Scénario | `RAW_VAULT_BRANCHES` | JSON embarqués (`--files`) | spark-submit | run_id | Partage |
|---|---|---|---|---|---|
| `-b operation` | `operation` | `raw/init/operation/df6_raw_vault_*.json` seul | 1 | 1 | — |
| `-b operation_caceis` | `operation_caceis` | idem, répertoire caceis | 1 | 1 | — |
| `-b operation,operation_caceis` | `tr ',' ' '` → 2 branches (KSH:29-31) | 2 submits, chacun avec seulement ses JSON | **2 séquentiels** (pas de `&`, KSH:57-140) | **2** (uuid4 par run, `control_logic.py:1227`) | aucun contexte/DF/métadonnées partagé |
| `-b all` | `find raw/init -maxdepth 1 -type d` → **40 branches** (KSH:26-28) | 40 submits, 1 objet chacun | **40 séquentiels** | **40** | aucun |

- `_CONFIG_DIR`/`_JSON_FILE` par branche (KSH:62-63) ; `--config-path .` + `--object-name ${branche}` (108-109) : le driver ne voit que les JSON copiés dans son cwd par `--files`. **`engine._resolve_control_targets` ne résout qu'une cible** quand object_name ≠ all (engine.py:31-34) — même en passant `all` au moteur, le KSH boucle en shell de toute façon.
- **Échecs** : répertoire absent → `SPARK_RETURN_CODE=1` + `continue` (66-71) ; échec d'un submit → cumulé dans `SPARK_RETURN_CODE`, **la boucle continue** (136-139) ; final `jobTest $SPARK_RETURN_CODE` (142). Codes retour : moteur exit **2 si ≥1 ERROR**, 0 sinon (KO = succès technique, engine.py:102,108) ; `jobTest` sémantique exacte côté Control-M [AC].
- **Dépôt vs packaging vs exécuté** [OBS+Dé] : `MAIN` = `…/df6-<version>_venv/…/site-packages/Tools/raw_vault_tests/controls.py` (KSH:46) → **c'est le code du venv packagé qui s'exécute**, pas le `src/` du dépôt. `shellapp/packaging.KSH:20-24` recopie `src/*` dans le venv au packaging (home). Or dans `bin/` local : les modules cœur (`control_logic.py`, `audit_store.py`, `models.py`, `config_loader.py`, `controls.py`, dashboard data/launcher) sont **identiques à src@HEAD**, mais **`engine.py` (1267 l., commit `d26831d` 2026-10-14, ancien moteur monolithique avec son propre `write_audit_tables` l.1084) et `dashboard/app.py` (commit `7493aad`) diffèrent** ; dates venv 2026-12-15/16 < merge 2026-12-21. → le venv local est **stale** ; ce qui tourne en prod dépend du dernier package déployé [AC]. `pyproject.toml` a une double `version` (merge) → build TOML invalide [OBS]. CI : GitLab `build_bd_pyspark --include-version --integration=venv_with_DL_conf_script`, `include_parm:true`, **pytest ON** (.gitlab-ci.yml:23-24) ; Jenkins tests OFF (Jenkinsfile:29).

**Où la visibilité globale est perdue** : en deux endroits — (1) KSH:63/99 (`_JSON_FILE` + `--files` = un seul objet) ; (2) `engine._resolve_control_targets` + `config_loader` (config-path = cwd à un seul objet). La dédup `seen_dest_tables`/`seen_references` ne porte que **dans un fichier JSON / un objet / un run** — jamais entre objets, ni entre runs, ni par table physique.

---

## 3. Inventaire exhaustif des contrôles

**20 patterns de test_id** (22 familles de résultats), 34 fonctions dans `control_logic.py` [OBS] :

| test_id | Composant | Objectif | Granularité | Algorithme (lignes) | value | OK/KO | Détail | Nature |
|---|---|---|---|---|---|---|---|---|
| `{HUB,LINK,SAT,MAS}_COUNT_GLOBAL` | 4 comp. | volumétrie vault | 1/table | `count_global` l.40, appelé l.445 | count(*) | **OK forcé** (informatif) | non | monitoring volumétrie |
| `{C}_COUNT_DISTINCT` | 4 comp. | distinct sur unicité (HUB/LINK `hk` ; SAT `hk,hd` ; MAS `hk,disc,hd` — `models.py:213-219`) | 1/table | `count_distinct` l.44 | nb tuples | OK forcé | non | monitoring |
| `{C}_DUPLICATES` | 4 comp. | doublons vault | 1/table | `find_duplicates` l.48 | nb **groupes** | **KO si >0** | oui (key_values) | unicité |
| `SOURCE_BK_ABSENT_HUB` | HUB | Source ANTI JOIN Hub (composite BK) | 1/entrée source | l.476-527, left_anti l.505-518 | nb BK manquantes | KO si >0 | oui | complétude source→vault |
| `SOURCE_COUNT_GLOBAL` / `_DISTINCT` | paire (cible,source) | volume source (filtre appliqué) vs vault | 1/paire (dédup l.542-545) | l.529-588 | lignes / clés distinctes | **OK forcé** (informatif) | non | monitoring |
| `SOURCE_COUNT_DELTA_HUB` | HUB | `distinct(vault) − distinct(union sources déclarées du hub)` | **1/HUB physique par objet audité** | l.610-698, union l.622-635 | delta signé | **KO si ≠0** | oui si delta>0 | réconciliation |
| `SOURCE_COUNT_DELTA_{LINK,SAT,MAS}` | LINK/SAT/MAS | idem, HK source reconstruite (+hd, +disc) | 1/paire (dest,source) | l.652-698 | delta signé | KO si ≠0 | oui si >0 | réconciliation |
| `SAT_HK_ABSENT_HUB` / `MAS_HK_ABSENT_HUB` / `LINK_FK_ABSENT_HUB` | SAT/MAS/LINK→HUB | hk/FK manquants côté hub | 1/paire | l.700-836 (MAS direct si `is_directly_comparable` `models.py:93-96`, sinon via LINK l.85-122) | nb hk | KO si >0 | oui | intégrité référentielle |
| `LINK_HK_ABSENT_{SAT,MAS}` + sens inverse | LINK↔SAT/MAS | cohérence hk link/sat (mêmes hubs+cdk) | 1/paire/sens | l.872-918 | nb hk | KO si >0 | oui | intégrité référentielle |
| `SOURCE_HK_ABSENT_{SAT,MAS,LINK}` (+ variantes `LINK_SAT/MAS` l.1073-1078) | source→SAT/MAS/LINK | tuples (HK,HD[,disc]) source absents du vault, eqNullSafe | 1/paire | l.1056-1195 + diagnostic `_diagnose_hdiff_ko` l.920-1054 | nb tuples | KO si >0 | oui + diagnostic (anomaly_type, mismatch_columns, ldts/hd de référence…) | complétude source→vault |

- **Conditionnels** : familles `SOURCE_*` exécutées seulement si `has_source_params` (l.1244, passé par le KSH) ; composants selon présence des JSON (`COMPONENT_FILES` `models.py:32-37`) ; variantes LINK_SAT/MAS selon `load_link_satellite_references`.
- **Double mesure volontaire** [OBS] : delta < 0 = KO sans détail, couvert par les `*_ABSENT_*` (commentaire l.605-608 ; test `test_..._delta_negative_no_detail`) ; `SOURCE_BK_ABSENT_HUB` et `DELTA_HUB` comparent les mêmes composites.
- **Hash** [OBS] : audit = `sha2(concat_ws("µµµ", coalesce(cast(col as string),"~~Null~~")…),256)` (`models.py:56-57`, `control_logic.py:221-259`), ordre hubs JSON puis cdk, payload JSON, discriminants MAS dans l'unicité mais hors HD, HUB comparé par composite BK string. **Loader (venv)** : mêmes délimiteur/NULL/ordre (`variables.py:17`, `fonctions_vault.py:92-141`) ; divergences : mode md5 legacy (`use_old_hash_method`) ignoré par l'audit — **inactif** (aucun JSON parm ne le contient) [OBS] ; population : l'audit lit `<src>_histo` (`config_loader.py:141-145`, sauf `lac_pvo_inventaires_quot_dern_vers_instrument` `models.py:48-50`) vs loader `<src>` tel quel → divergence de population potentielle [AC].
- **Paramètre `-d`** : alimente `DATE_CTRLM`/`--ctrlm` (ignoré par le moteur via parse_known_args) et le tag YARN ; **les contrôles lisent les tables vault entières, sans filtre de date** → `-d` n'a pas d'impact sur les populations contrôlées, seulement sur `run_date`/les logs [Dé].

---

## 4. Résolution des configurations — points clés vérifiés

- `seen_dest_tables` (`config_loader.py:44-52`) : dédup **dans un fichier JSON** (premier `dest_table_name` gagne) — ex. `tiers_finance` a 2 entrées hub (mêmes dest) → 1 config, mais `load_source_hub_references` garde **les 2 références source** (dédup par clé 4 champs l.172-175) → l'union intra-objet fonctionne.
- `load_source_hub_references` (l.150-189) : `suffixe_base_source` → base `db_<env>_<suffixe>` ; mappings ordonnés `src_bk_name→bk_<target>` ; `filtre` ; `bk_default_value` ; suffixe `_histo` ajouté (l.162, 141-145).
- `_resolve_control_targets` (`engine.py:31-45`) : 1 objet par exécution KSH.
- `_run_table_counting_controls` (l.428-473) : 3 contrôles par table physique de l'objet → **répétés pour les hubs partagés** (hrv_operation ×3 objets).
- `_run_source_delta_controls` (l.610-698) : groupage par `hub_dest_table_name` **dans le config-path de l'objet uniquement** → union incomplète pour les hubs cross-objets.
- **Niveaux de dédup existants** : un fichier JSON (`seen_dest_tables`, `seen_references`) ; un objet/run (`seen` l.543, 659) ; **rien** au niveau application Spark partagée (pas de partage), campagne, ou table physique.

---

## 5. Cartographie post-merge des HUB (et LINK/SAT/MAS)

Recalculée sur `parm/raw` @ `8179d82` (identique release) :

- **HUB : 16 tables physiques `hrv_*`**, 41 références source en couche init (82 init+rec) :

| HUB | Sources | Objets | Situation |
|---|---|---|---|
| `hrv_operation` | **3** (si3 quot, caceis mouvement filtre `cod_type_transaction IN (…)`, sigma_cliext ext filtre `famillevaleur 01/03`) | `operation`, `operation_caceis`, `operation_sigma_cliext` | **cross-objets** |
| `hrv_position` | **6** (si3 inventaires mens, quot, dope_mens, dope_quot ; caceis inventaire filtre `substr(cod_tri_comptable,1,1) IN ('0','3')` ; sigma_cliext ext) | `position_mens` (×2), `position_quot` (×2), `position_quot_caceis`, `position_quot_sigma_cliext` | **mixte : meme-objet (×2 dans position_mens et position_quot) + cross-objets** |
| `hrv_couru` | 4 (otc_eod, otc_eom, bond_eod, bond_eom) | `couru` (×2), `couru_bond_quot`, `couru_bond_mens` | mixte/cross |
| `hrv_flux_financiers` | 11 | 11 objets (dividendes, echeanciers, flux_passes, produits_fi, resultat_cession…) | **cross-objets** |
| `hrv_instrument` | 2 | `instrument` (même JSON) | meme-objet → union OK |
| `hrv_portefeuille` | 2 (df5 `lac_ref_axe_analyse_portefeuille`, si3 `lac_ref_portefeuille`) | `portefeuille` | meme-objet |
| `hrv_tiers` | 2 | `tiers_finance` | meme-objet |
| `hrv_indicateur_esg`, `hrv_notation_esg` | 2 chacun (cj2 corporate/souverain) | objet propre | meme-objet (release) |
| mono-source (7) | 1 | `noteagence`(agence,note), `courstauxchange`, `courstauxref`, `coursvalmob`, `instrument_isin`, `taux_reference` | mono |

- **LINK : 7 `lrv_*`** — multi-sources **meme-objet** uniquement : `lrv_position_couru` (4), `lrv_position_portefeuille_instrument_tiers` (4) ; 5 mono. **SAT : 18 `srv_*`, tous mono-source. MAS : 34 `mrv_*`, tous mono-source** (un MAS par source : `mrv_operation`, `mrv_operation_caceis`, `mrv_operation_sigma_cli_ext`…). → la problématique de tables physiques partagées entre objets existe **pour les HUB (4 cross-objets) et marginalement pour 2 LINK**, pas pour SAT/MAS.
- **Correction vs bilans précédents** : pré-merge la feature avait 36 objets init et `hrv_operation` n'avait que 2 sources déclarées dans le dépôt (la 3e n'existait que dans `df6-data`) ; post-merge : 40 objets, 3 sources pour `hrv_operation` **mais toujours dans 3 objets séparés** — le merge ne change pas le comportement de l'audit.

---

## 6. Étude de cas `operation` (post-merge)

| Exécution | JSON chargés | Sources visibles | Contrôles sur `hrv_operation` | Résultat attendu |
|---|---|---|---|---|
| `-b operation` | `parm/raw/init/operation/*.json` | si3 `lac_pvo_transactions_quot_delta_histo` seul | HUB_COUNT_* ×1, SOURCE_BK_ABSENT_HUB (si3), SOURCE_COUNT_* (si3), **DELTA_HUB = vault − si3** | delta = +177 790 en REC (vault 317 778 vs si3 139 988) |
| `-b operation_caceis` | `…/operation_caceis/*.json` | caceis `lac_caceis_mouvement_delta_histo` filtré | HUB_COUNT_* **ré-exécutés sur la même `hrv_operation`**, DELTA_HUB = vault − caceis | +317 069 (99,8 %) en REC |
| `-b operation_sigma_cliext` | `…/operation_sigma_cliext/*.json` | ext `lac_pvo_transactions_ext_quot_delta_histo` filtré 01/03 | idem | delta = vault − ext |
| `-b all` (40 objets) | un objet par submit | jamais plus d'un objet à la fois | `hrv_operation` audité **3 fois** (3 run_id), HUB_COUNT_* tripliqués, 3 lignes DELTA_HUB contradictoires | 3× AUDIT_RUN/RESULT sur la même table physique |

**Chiffres REC 15/12 (PASSATION §4.3, non re-fabriqués)** : hub `hrv_operation` = 317 778 BK ; sources distinctes : si3 `quot_delta_histo` 139 988, ext `ext_quot_delta_histo` 177 616 (filtre non appliqué dans ce comptage manuel — le filtre 01/03 réduirait peut-être), caceis `caceis_mouvement_histo` 4 013 ; union des 3 ≈ 321 617 ≈ vault 317 778 (écart ≈ 3 839 = chevauchements inter-sources / histo). Delta `operation` +177 790 = exactement les clés sans MAS (`bk_hub_sans_mas`), 998/1000 dans l'ext. Cohérence : 317 778 − 139 988 = 177 790 ✔ ; 317 778 − 4 013 ≈ 313 765 ≈ +317 069 observé (écart = chevauchement caceis∩reste + filtres) [Dé]. `instrument_isin` −611 = delta négatif (vraie anomalie, mono-source).

---

## 7. Analyse critique des `SOURCE_COUNT_DELTA_*` (section prioritaire)

| Aspect | DELTA_HUB | DELTA_LINK / DELTA_SAT / DELTA_MAS |
|---|---|---|
| Formule [OBS] | `count_distinct(hub_keys) − count_distinct(union sources déclarées de l'objet)` sur composite BK, `control_logic.py:636-642` | idem par paire (dest, source), HK source reconstruite + hd (+disc MAS), l.652-698 |
| Population source | union **des sources de l'objet audité** (pas du hub physique) | la source déclarée de la paire |
| Sens | vault − source ; KO si ≠ 0 ; détail si > 0 | idem |
| DELTA > 0 | clés vault sans source **visible** : légitime si hub multi-objets (clés des frères), purge, profondeur histo différente | idem, mais LINK/SAT/MAS sont mono-source par paire → un delta > 0 est anormal (sauf histo/purge) |
| DELTA < 0 | clés source absentes du vault = **vraie perte** ; KO mais sans détail (couvert par `SOURCE_BK_ABSENT_HUB` / `SOURCE_HK_ABSENT_*`) | idem (vraie perte de tuples hk/hd) |
| DELTA = 0 | populations de clés identiques en cardinalité — **pas en contenu** (compensation possible : \|vault\\source\| = \|source\\vault\| ≠ 0) | idem |
| Conditions de validité | mappings identiques, filtres appliqués, histo complète des deux côtés, pas de purge, pas de décalage temporel, **toutes les sources déclarées dans le même périmètre d'audit** | idem, plus profondeur histo SAT/MAS égale |
| Faux positifs | **massifs et structurels** pour les 4 hubs cross-objets (operation, position, couru, flux_financiers) | rares (0 observés en REC sauf anomalies) |
| Faux négatifs | compensation de cardinalités ; perte compensée par un gain | idem |
| Coût Spark | 2 count_distinct + anti-join sur tout le hub, répété par objet (hrv_operation ×3 en `-b all`) | anti-join par paire, raisonnable |

**Verdict** [Dé à partir des faits] : `DELTA_HUB` tel qu'implémenté mesure « hub physique − sources de l'objet audité », pas « hub − toutes ses sources » → sa valeur fonctionnelle est faible/nulle en l'état pour les hubs cross-objets, et il double les ABSENT pour le sens < 0. `DELTA_LINK/SAT/MAS`, mono-source par paire et à 0 en REC, restent pertinents mais redondants avec les ABSENT pour le sens négatif ; leur intérêt propre est le sens positif (vault sans source) et la détection de dérive de cardinalité. Aucun des 4 ne détecte les **pertes de versions** (un hk présent mais un hd manquant passe sous le radar du HUB ; couvert côté SAT/MAS par `SOURCE_HK_ABSENT_*` sur tuples complets).

---

## 8. Complétude SOURCE→VAULT vs VAULT→SOURCE vs cardinalité

| Objectif ensembliste | Opération | Couvert par | Couverture réelle |
|---|---|---|---|
| Toutes les sources attendues sont dans le vault | `Source LEFT ANTI JOIN Vault` | `SOURCE_BK_ABSENT_HUB`, `SOURCE_HK_ABSENT_{SAT,MAS,LINK}` | **oui, par source et par objet** — fiable |
| Tout le vault est justifiable par les sources | `Vault LEFT ANTI JOIN Source` | détail de `DELTA_*` si > 0 | partiel : source = objet audité seulement → faux positifs sur hubs cross-objets |
| Même cardinalité | `\|distinct vault\| − \|distinct source\|` | `SOURCE_COUNT_DELTA_*` | KO si ≠ 0, mais sémantique cassée pour HUB multi-objets |

- Une clé dans un hub multi-sources **ne prouve pas** que le chargement d'une source donnée a réussi (la clé peut venir d'une autre source — chevauchement) [Dé].
- Scénarios OK malgré anomalie réelle : perte d'une version SAT compensée ; delta nul par compensation ; perte dans une source dont les clés sont couvertes par une autre source du même hub (ABSENT_HUB passerait aussi !) [Dé].
- Scénarios KO malgré chargement correct : les 23 KO REC (hubs cross-objets) [OBS].

---

## 9. Répétition des contrôles et performances

- Par `-b all` (40 objets) : chaque hub partagé est re-lu et re-compté par objet (`load_table` persist **par run**, donc re-lu 3× pour `hrv_operation`) ; `HUB_COUNT_GLOBAL/DISTINCT` + `DUPLICATES` exécutés 3× sur la même table physique ; DELTA_HUB fait 2 count_distinct + 1 anti-join sur tout le hub, ×3.
- Optimisations existantes [OBS] : persist MEMORY_AND_DISK HUB seuls (`control_logic.py:322-325`), détails persistés une fois (l.1265-1268), libération différée `release_cached_dataframes` (l.362-370, engine.py:105-108), `InferFiltersFromConstraints` exclu (incident OOM 30/11, l.1214-1227), broadcast sur dédup AUDIT_TEST, partition pruning run_date côté dashboard.
- Coûts théoriques [Dé] : pour `hrv_position` (hub le plus gros, ~60 M clés en REC), `-b all` = 4 runs relisant/re-comptant la table + 6 sources en union incomplète. Aucun benchmark lancé [consigne].

---

## 10. Persistance, statuts, restitution

- **Schémas** [OBS] `audit_store.py:43-102` : `AUDIT_TEST` (test_id, component, target_table_name, target_physical_table_name, source_table_name?, category, uniqueness_columns?, enabled, store_detail_on_failure, created_at — non partitionnée) ; `AUDIT_RUN` (run_id, object_name, source_database?, audit_database, started_at, finished_at, status, run_date) ; `AUDIT_RESULT` (+ component, test_id, target_*, status, value Long?, uniqueness_columns?, error_message?, created_at, run_date) ; `AUDIT_DETAIL` (+ duplicate_count, key_values JSON). RUN/RESULT/DETAIL partitionnées par `run_date` (dernière colonne, insertInto positionnel).
- **Écriture** : 100 % `append` + `insertInto` (l.262-264, 377-382) ; **seul AUDIT_TEST est dédupliqué** (clé 4 champs eqNullSafe, left_anti, l.288-312) ; réexécution = nouveau `run_id` (uuid4, `control_logic.py:1227`), historique jamais écrasé ; garde-fou schéma `_assert_table_schema_compatible` (l.243-260, pas d'ALTER/DROP).
- **Statuts** [OBS] : résultat OK/KO/ERROR (ERROR = technique, value NULL, jamais KO) ; run : ERROR si ≥1 ERROR sinon KO si ≥1 KO sinon OK (`audit_store.py:335`) ; process exit 2 si ERROR (engine.py:102). `value` : volumes (COUNT), groupes (DUPLICATES), nb anomalies (ABSENT), delta signé (DELTA, KO si ≠0, détail seulement si >0, `source_table_name` NULL pour DELTA_HUB par design). Détails plafonnés 1000/branche, `value` = total réel.
- **Dashboard** [OBS] : dernier run **par objet** (`data.py:593-615`, row_number par object_name), « Aucun audit » jamais OK, indicateurs globaux sur derniers runs uniquement (`app.py:299-312`), regroupement par famille/contrôle **jamais par `target_physical_table_name`** → un KO sur `hrv_operation` est compté jusqu'à 3× dans `controles_ko`/`anomalies_ko` [Dé]. 3 vues + lancement KSH (locks `tmp/df6_audit_locks/`), exports CSV.
- **Comportement informatif existant** [OBS] : les 4 comptages (`*_COUNT_GLOBAL/DISTINCT`, `SOURCE_COUNT_GLOBAL/DISTINCT`) sont déjà « informatifs » au sens statut OK forcé + category COUNT — **réutilisable sans changer les schémas** pour rendre les DELTA non-KO (il faudrait toutefois un marqueur sémantique, ex. category ou enabled, pour distinguer « informatif » de « OK »).

---

## 11. Qualité du code et des tests après merge

- **349 tests** dans le dépôt [OBS] : moteur audit 84 (`test_raw_vault_counting_controls.py`), dashboard 97, analyzer 7, exposition ~135, raw 5, ref 2 — cohérents avec PASSATION (fichiers inchangés depuis `9cedb59`) [OBS]. CI GitLab pytest ON + coverage ≥80 % ; Jenkins OFF [OBS].
- **Défauts post-merge** [OBS] : double `version` dans `pyproject.toml` (TOML invalide) ; venv `bin/` stale pour `engine.py`/`app.py` vs src@HEAD ; flag KSH `--show-sat-source-join` (KSH:114) inconnu du moteur (ignoré, engine.py:61) ; écart `Pattern-vault-utils` 2.1.2 vs 2.0.4 (tests) ; `analyzer.py` hors production (tests seulement) ; aucun TODO/FIXME dans `src/Tools`.
- **Appréciation over-engineering** [Dé] : le moteur est dense (2817 l., 8 familles, diagnostic HDIFF à 130 lignes, analyzer de spec) pour un besoin de comptage/présence ; la split engine/façade + venv stale ajoute un risque de divergence dépôt↔exécuté. La partie la plus utile et éprouvée : comptages + ABSENT + diagnostic SAT/MAS. La partie la plus fragile : DELTA_HUB cross-objets + dédup granulaire par objet.

---

## 12. Scénarios de stabilisation — matrice comparative

| Critère | A — statu quo | B — supprimer les 4 DELTA | C — DELTA informatifs | D — différencié par composant | E — conditionnel (comparabilité) | F — résolution globale par hub physique | G — autre |
|---|---|---|---|---|---|---|---|
| Garanties | complètes mais bruitées | perte du sens vault→source | on garde la métrique, on perd le KO | idem D | idem E | restaure la sémantique hub | — |
| Faux KO résiduels | 23 KO REC (hubs cross-objets) | 0 | 0 | 0 pour HUB, KO conservés LINK/SAT/MAS | 0 si condition bien posée | 0 (si registre complet) | — |
| Anomalies non détectées | compensation de cardinalité | delta>0 vault sans source | idem (mais visible en INFO) | idem | idem | non | — |
| Fichiers à modifier | aucun | control_logic (4 contrôles), tests | audit_store (statut/category), tests | idem C + config | idem C + condition | KSH + engine + config_loader + audit_store + dashboard + tests | — |
| Impact AUDIT_* / dashboard / Gamera | double comptage hubs partagés | schémas inchangés | schémas inchangés (category) | idem | idem | dédup par table physique à ajouter | — |
| Perf | 3× sur hubs partagés | − les anti-joins DELTA | idem B | partiel | idem | + union globale (coût ponctuel) | — |
| Complexité / risque régression | nul / KO massifs persistants | faible / perte de couverture | faible | moyen | moyen | **élevé** (refonte résolution + persistance + dashboard) | — |
| Maintenance | KO à ignorer manuellement | propre | propre | propre | propre | propre mais dette de registre | — |

**G (alternative simple)** : sans toucher au moteur, déclarer dans chaque objet « principal » d'un hub partagé les sources des frères (les JSON supportent déjà plusieurs entrées `tables[]` avec le même `dest_table_name` — l'union intra-objet fonctionne, preuve : `instrument`/`portefeuille`/`tiers` à delta 0). C'est la variante « config » du F, sans code.

---

## 13. Conclusion et aide à la décision

**A. Fonctionne correctement** : comptages vault/source (informatifs), `*_DUPLICATES`, les 13 `*_ABSENT_*` (fiables, couvrent le sens source→vault, diagnostic HDIFF SAT/MAS de qualité), dédup AUDIT_TEST, persistance append + run_date, dashboard (3 vues, diagnostic KO, lancement), hash audit = hash loader (sha2/ Albuquerque « µµµ »/`~~Null~~`), tests 84+97 cohérents.

**B. Vrais défauts techniques** [OBS] : (1) `pyproject.toml` double `version` post-merge (TOML invalide) ; (2) venv embarqué `bin/` en retard sur src pour `engine.py`/`app.py` (code exécuté ≠ code dépôt selon le package déployé) ; (3) DELTA_HUB compare le hub physique à un sous-ensemble de ses sources (union limitée à l'objet) → KO structurels ; (4) contrôles vault répétés par objet pour les hubs partagés + dashboard qui les compte plusieurs fois ; (5) flag KSH `--show-sat-source-join` mort ; (6) écart de version `Pattern-vault-utils` pyproject vs tests.

**C. Limites fonctionnelles** (correctes techniquement, discutables métier) : KO sur delta ≠ 0 avec tolérance exacte 0 pour des populations non comparables (histo, filtres, multi-sources) ; `value` des comptages non exploité comme alerte ; analyzer.py hors prod.

**D. Redondances/complexités évitables** : double mesure DELTA<0 vs ABSENT (volontaire, documentée) ; `engine.py` façade + ancien moteur monolithique encore dans le venv ; répétition HUB_COUNT_* par objet.

**E. Recommandation par contrôle DELTA** :

| Contrôle | Valeur ajoutée | Couverture déjà assurée | Risque faux KO | Coût | Recommandation |
|---|---|---|---|---|---|
| `SOURCE_COUNT_DELTA_HUB` | faible en l'état (sens <0 déjà couvert par `SOURCE_BK_ABSENT_HUB` ; sens >0 bruité par multi-objets) | ABSENT_HUB + COUNT_* | **élevé** (23 KO REC) | ×3 sur hubs partagés | **Rendre informatif** (scénario C/D) pour les hubs multi-objets, ou corriger le périmètre (G/F) ; garder KO strict si toutes les sources sont dans l'objet |
| `SOURCE_COUNT_DELTA_LINK` | moyenne (mono-source par paire, 0 en REC) | `SOURCE_HK_ABSENT_LINK` couvre le sens <0 | faible | modéré | **Conserver strict**, ou conditionnel (E) sur comparabilité histo |
| `SOURCE_COUNT_DELTA_SAT` | moyenne (détecte dérive de versions hk+hd côté vault) | `SOURCE_HK_ABSENT_SAT` couvre source→vault | faible (0 en REC) | anti-join par paire | **Conserver strict** |
| `SOURCE_COUNT_DELTA_MAS` | idem + discriminants | `SOURCE_HK_ABSENT_MAS` | faible (0 en REC) | idem | **Conserver strict** |

**F. Proposition minimale de stabilisation** : corrections indispensables = réparer `pyproject.toml` (une seule `version`), resynchroniser/rebUILDER le venv déployé (engine/app), retirer le flag KSH mort. Amélioration utile = scénario D : `DELTA_HUB` informatif pour les hubs dont les sources sont réparties sur plusieurs objets (liste connue : operation, position, couru, flux_financiers), strict sinon ; `DELTA_LINK/SAT/MAS` inchangés. Option G (déclarer les sources frères dans l'objet principal) comme alternative config-only. Reportables = scénario F (registre global, refonte), toute refonte du dashboard, analyzer. Arbitrages MOA réellement nécessaires : sémantique voulue du DELTA_HUB (informatif vs strict avec périmètre complet), profondeur historique de référence, contrat Gamera (granularité object_name vs table physique).

**G. Informations manquantes** : package réellement déployé en REC (vérifier `bin/versioning/last` sur l'edge) ; profondeur/purge réelle des `hrv_*` vs `*_delta_histo` (requêtes Hive, non exécutées) ; comptage exact des 23 KO par objet (requête AUDIT_RESULT du run 15/12) ; mappings ext à confirmer côté équipe de flux (famillevaleur 01/03) ; sémantique `jobTest` Control-M ; contrat Gamera non documenté [AC] ; causes des KO `flux_financiers` à recouper (petits deltas +47…+1683).

*Analyse réalisée strictement en lecture seule sur `feature/test_75_qualité_de_données` @ `8179d82d1e115b7b86021d828128d1e36a14fce8` : aucun fichier modifié, aucun commit/merge/branche, aucun Spark, aucune requête Hive/Impala, aucun test lancé, aucun secret exposé.*
