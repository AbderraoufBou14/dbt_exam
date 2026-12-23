# Bilan du cas d'anomalie — objet `portefeuille`, contrôle `SOURCE_HK_ABSENT_SAT`

**Lecture seule** — branche `feature/test_75_qualité_de_données` @ `8179d82`. Aucune requête exécutée.

---

## 1. Identification du cas

| Élément | Valeur |
|---|---|
| Objet audité | `portefeuille` |
| Run | `747166d0-2847-4dbe-8557-49673f6cd3e2`, démarré 2026-12-22 12:09:59, terminé 12:10:52, `run_date` 2026-12-22, statut **KO** (env. à confirmer — même signature que le run DEV `a25c2c7e` investigué précédemment) |
| Résultats | 23 lignes `AUDIT_RESULT` : 22 OK, **1 KO**, 0 ERROR |
| Contrôle KO | `SOURCE_HK_ABSENT_SAT`, cible `srv_ref_axe_analyse_portefeuille` (`target_table_name` = `ref_axe_analyse_portefeuille`), `value` = **1** |
| Détail `AUDIT_DETAIL` (1 ligne) | `hk_srv_ref_axe_analyse_portefeuille = 21b5ed114343eeec81f83dadd07f23251bed9a486bd123a0c8981a85febe6d`, `hd_… = 92e6cd5419…`, `bk_source = code_murex=ECCLO_PLC_CLO_V`, `anomaly_type = identite_absente`, `diagnostic_reason = aucune_version_vault`, `reference.ldts/hd = NULL`, `mismatch_columns = []` |

## 2. Ce que mesure ce contrôle

`SOURCE_HK_ABSENT_SAT` (`_run_source_table_controls`, `control_logic.py:1056-1195`) : pour chaque tuple `(hk, hd)` reconstruit **côté source** (hk via `source_hash_key_expression` l.226-248, hd via `source_hdiff_expression` l.250-259, comparaison `eqNullSafe` l.1133-1152), vérifie la présence dans le SAT vault ; KO si absent (`_store_missing_keys` l.387-425, KO l.407). Le diagnostic (`_diagnose_hdiff_ko` l.920-1054) classe `identite_absente` quand **aucune ligne du vault n'existe pour le HK** (l.906, l.937) — ici c'est le cas : le SAT ne contient carrément pas cette identité, pas seulement un hd divergent.

## 3. Configuration de l'objet `portefeuille` (post-merge)

- **HUB** `hrv_portefeuille` : 2 sources **dans le même objet** (`parm/raw/init/portefeuille/df6_raw_vault_hub.json`) — df5 `lac_ref_axe_analyse_portefeuille_delta_histo` (clé `code_murex→code_portefeuille`) + si3 `lac_ref_portefeuille_delta_histo` (clé `code_portefeuille`). Multi-sources meme-objet → l'union intra-objet fonctionne (cet objet était à delta 0 en REC).
- **SAT** `srv_ref_axe_analyse_portefeuille` : **mono-source df5** (`df6_raw_vault_sat.json`, init src `…_delta_histo`, récurrent `…_delta`, `hubs: portefeuille cles_src=[code_murex]`, `payload` = colonnes métier, `filtre: null`, MAS vide). L'audit lit la source en `db_<env>_df5.lac_ref_axe_analyse_portefeuille_delta_histo` (suffixe `_histo` ajouté par `config_loader.py:141-145,162`).

## 4. Lecture de l'anomalie

- **Une seule identité** `code_murex = ECCLO_PLC_CLO_V` (périmètre df5/CMGP) existe dans la source historisée df5 avec le couple `(hk 21b5ed11…, hd 92e6cd54…)`, mais le SAT vault n'a **aucune version** de ce hk → vrai KO de complétude SOURCE→SAT, pas un artefact de cardinalité.
- **Complémentarité DELTA/ABSENT illustrée** : le run ne montre qu'un seul KO, donc `SOURCE_COUNT_DELTA_SAT` était à 0 pour cet objet — les cardinalités distinctes (hk,hd) sont égales des deux côtés **par compensation** (un tuple manquant côté vault, un tuple en trop), seul l'anti-jointure ABSENT attrape l'identité manquante. C'est exactement le cas où le DELTA nul masque une anomalie réelle.
- **Ce n'est pas le faux positif multi-sources** : le SAT est mono-source, la paire comparée est la bonne (df5), le filtre est null. Le hub, lui, connaît l'identité (vérifié lors de l'investigation précédente du run DEV `a25c2c7e` : BK présente dans `db_dev_df5.lac_ref_axe_analyse_portefeuille_delta_histo` **et** dans `hrv_portefeuille`, absente du SAT `db_dev_df6_brute.srv_…`) → **anomalie récurrente sur cet objet** (mêmes hk/bk sur deux runs).
- **Impact** : le hub porte le portefeuille `ECCLO_PLC_CLO_V`, le SAT ne porte aucun de ses attributs → en aval, `bv_portefeuille_consolide` (lu notamment par DF5 `dm_transactions.py:42`, `dm_position.py:2073`) peut manquer les métadonnées d'axe d'analyse pour ce portefeuille.

## 5. Causes possibles [Dé/AC] — pistes à creuser

1. **Chargement SAT depuis le delta avec fenêtre de date** : le loader SAT (`icdcpatternvault/load/load_satellite.py:153-189`) applique `filtre` et `dt_fonc` (`xx_date_param`); si la SAT a été (ré)initialisée ou alimentée avec une fenêtre `DATE_DEBUT` (`parm/df6.conf.ini:60-61`, `df6.fonctions.env:361-415`) excluant l'ancienne version de la ligne, l'identité (présente dans l'histo df5, donc dans le hub chargé depuis `_histo`) n'a jamais été rejouée dans le SAT.
2. **Réinitialisation du SAT** (drop/recreate) après que la ligne ait disparu du `_delta` df5 (le delta ne contient que les changements récents) → perte d'identités anciennes côté SAT, conservées côté hub (append, jamais purgé).
3. **Échec partiel d'un chargement SAT** (run en erreur non rejoué).
4. DF5 `delta_full` insert-only : la ligne est bien en histo df5 (jamais supprimée), donc le côté source est sain — le trou est bien côté vault SAT.

## 6. Vérifications à faire (requêtes Hive/Impala à exécuter côté autorisé — non exécutées ici)

```sql
-- 1. Le SAT contient-il le hk (toutes versions) ?
nSELECT count(*) FROM db_<env>_df6_brute.srv_ref_axe_analyse_portefeuille
WHERE hk_srv_ref_axe_analyse_portefeuille = '21b5ed114343eeec81f83dadd07f23251bed9a486bd123a0c8981a85febe6d';
-- 2. Le hub contient-il l'identité ? avec quel rsrc ?
SELECT rsrc, bk_code_portefeuille, count(*) FROM db_<env>_df6_brute.hrv_portefeuille
WHERE hk_hrv_portefeuille = '21b5ed11...' GROUP BY rsrc, bk_code_portefeuille;
-- 3. Versions de la ligne côté source df5 (histo + delta) avec dates
SELECT code_murex, xx_date_param, xx_date_insertion, count(*) FROM db_<env>_df5.lac_ref_axe_analyse_portefeuille_delta_histo
WHERE code_murex = 'ECCLO_PLC_CLO_V' GROUP BY code_murex, xx_date_param, xx_date_insertion ORDER BY xx_date_param;
-- idem sur lac_ref_axe_analyse_portefeuille_delta
-- 4. Recalcul du hd en Hue (sha2/concat_ws 'µµµ'/'~~Null~~') pour identifier quelle version source produit hd=92e6cd54…
-- 5. Historique des runs de chargement SAT portefeuille (logs KSH DDDF6AJR0 -b portefeuille, flag init) : y a-t-il eu un re-init ?
```

## 7. Conclusion pour la décision de stabilisation

- C'est un **vrai positif** du contrôle `SOURCE_HK_ABSENT_SAT` : complétude source→SAT rompue pour 1 identité, non détectée par le DELTA (compensation à 0). Cela **justifie de conserver les contrôles ABSENT en strict**, conformément à l'orientation retenue (§7.1 de la PASSATION) — ce cas n'est concerné ni par le passage des DELTA en informatif, ni par la dérivation des comptages.
- Anomalie **récurrente et ciblée** (même hk/bk sur 2 runs) : à remonter à l'équipe de flux (chargement SAT portefeuille / fenêtre de date / réinit) ; la correction du chargement (rejouer le SAT depuis l'histo df5 pour cette identité) fera repasser le contrôle à OK au prochain run.
- Env. du run 747166d0 à confirmer (DEV probable) ; si REC, même constat sur `db_rec_*`.
