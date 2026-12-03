# SOCLE CONTEXTE DF6 — Référentiel technique ICDC

Date de consolidation : 2026-12-03. Application : DF6 / DataHub Finance de marché, ICDC.
Destination : agent de développement sur Edge DEV, via l'extension Vibe de VS Code Remote SSH.
Nature : référentiel technique initial, à enrichir après cartographie du dépôt et des dépendances accessibles pour construire `CONTEXTE_DF6.md`. Ce n'est ni une SFD de ticket, ni une procédure officielle d'exploitation, ni une autorisation d'exécution.

## 0. Utilisation et fiabilité

- Ce document distingue les observations techniques réalisées en environnement ICDC, les prescriptions de la documentation interne et les pratiques explicitement expliquées par l’équipe. Les observations sont limitées aux versions et environnements étudiés ; les prescriptions documentaires ne garantissent pas l’implémentation actuelle.
- Les pratiques explicitement expliquées par l'équipe sont signalées comme telles. Elles ne valent pas règle universelle. Les hypothèses non établies et les propositions non validées ne sont pas retenus comme faits.
- Pour comprendre le comportement actuel : privilégier le code, la configuration effective et les tests de la branche concernée ; pour une exécution réelle, identifier également le package installé. Pour les règles fonctionnelles, utiliser la SFD validée du ticket. Pour la livraison et les habilitations, appliquer les procédures et consignes d'équipe en vigueur.
- Ne pas recopier le dépôt dans ce contexte : compléter la carte des points d'entrée et des responsabilités à partir du code réel. Garder les besoins d'un ticket et les passations dans des fichiers séparés.

## 1. Périmètre et architecture Data

DF6 est le DataHub Finance de marché d'ICDC, sur un socle Big Data on-premise Cloudera Data Platform (CDP). Les traitements distribués observés utilisent Python/PySpark, Spark et YARN ; les données sont stockées sur HDFS et cataloguées dans Hive. Hue sert à l'exploration via Hive ou Impala.

Schéma logique documentaire, non chaîne universelle :

```text
Applications amont (SI3, autres sources)
  → tables LAC
  → DF6 Raw Vault (HUB / LINK / SAT / MAS)
  → DF6 Business Vault / exposition (bv_*)
  → consommateurs, data marts et restitution analytique
```

- SI3 fournit notamment des tables LAC ; DF5 (Data Mart Finance) apparaît à la fois dans la cartographie aval et parmi des références source DF6. DF8 est aussi documentée comme source. Tableau figure dans les restitutions aval. Ne pas imposer un chemin SI3 → DF6 → DF5 pour tous les flux.
- Les codes SI3, DF5, DF6, DF8 sont des codes applicatifs, pas des environnements.
- Le pattern LAC documenté `brute_to_lac` distingue `src_ingest_type` (`full`, `delta`) et `dest_process_type` (`full`, `delta_partition`, `delta_scd`). Ce sont deux axes indépendants. Les suffixes `_delta`, `_delta_histo` ou `_full` ne suffisent pas à déterminer le contenu, le mode d'écriture ou la couverture historique d'une table.
- La zone BRUTE d'ingestion LAC et la base DF6 `*_df6_brute` (Raw Vault) sont deux notions différentes.
- Les domaines documentés incluent instruments, opérations, portefeuilles, positions, cours, taux, tiers et notations. Identifier les dépendances exactes objet par objet.

Distinguer trois circuits :
1. Données : LAC → Vault → exposition.
2. Logiciel : GitLab → build/package → Fusion/livraison → installation Edge.
3. Exploitation : Control-M ou lancement manuel autorisé → KSH → Spark/YARN → Hive/HDFS.

Un changement de code, un package livré, un traitement exécuté et une donnée validée sont des états distincts.

### 1.1 Cartographie documentaire des sources et des destinations

La documentation « Sources entrantes et sortantes Raw Vault DF6 » du 14/09/2026 présente une cartographie de flux et des conventions de résolution. Quelques exemples documentaires utiles pour reconnaître les familles (pas un inventaire de la branche courante) :

| Domaine | Source LAC documentée | Cibles Raw Vault documentées |
|---|---|---|
| Taux de change | `db_{env}_si3.lac_pvr_taux_change_cours_delta` | `hrv_cours_taux_change`, `mrv_cours_taux_change` |
| Taux de référence | `db_{env}_si3.lac_pvr_taux_reference_cours_delta` | `hrv_cours_taux_ref`, `mrv_cours_taux_ref` |
| Transactions quotidiennes | `db_{env}_si3.lac_pvo_transactions_quot_delta` | `hrv_operation`, `mrv_operation` |
| Inventaires | `db_{env}_si3.lac_pvo_inventaires_*_delta` | `hrv_position` et objets descriptifs associés |
| Corrections d’inventaires | `db_{env}_df8.lac_pvo_inventaires_dope_corr_delta` | Objets du domaine positions |

Le pattern amont `brute_to_lac` est un contrat distinct des patterns DF6 Raw Vault. La documentation présente des mécanismes de remplacement, de maintenance de partitions et d’historisation par comparaison selon le mode de destination. Les paramètres documentés comprennent `src_table_name_full`, `dest_table_histo`, `schema_cols`, `cols_to_generate`, `business_key_columns`, `business_cols_list`, `timestamp_col`, `schema_partition`. Ces noms ne constituent pas le contrat JSON d'un MAS. En cas d’écart entre une BV et sa source, remonter jusqu’au contrat d’alimentation LAC ; ne pas corriger le Raw Vault sur une simple supposition concernant les suffixes des tables.

### 1.2 Temporalités et dépendances

L’équipe distingue les chaînes quotidiennes, intraday et mensuelles. Certaines données arrivent par fichier/transfert CFT avant ingestion LAC ; ce parcours est propre aux flux concernés. Le nom d'une table ne démontre ni sa fraîcheur ni la présence du lot attendu. Une consolidation peut attendre plusieurs producteurs issus d’applications différentes. La date de traitement, la date fonctionnelle d’une donnée, la date de valorisation et `ldts` doivent rester distinctes.

## 2. Environnements, accès et stockage

| Environnement | Usage observé/documenté |
|---|---|
| DEV | Développement, tests et contrôles techniques |
| REC / RECETTE | Tests et recette fonctionnelle |
| PREX | Pré-exploitation, classée hors production dans la documentation DTI |
| PROD | Production, soumise au processus de changement |

Accès mission : VPN, SSH, VS Code Remote SSH et Citrix/VDI selon le poste. Ranger et Knox figurent dans le socle de sécurité. Les KSH étudiés préparent un contexte Kerberos (`fg_kinit`). Les droits Linux ne garantissent pas les droits HDFS, Hive, Impala ou Control-M.

Repères Edge observés (non inventaire exhaustif) :
- DEV : `dbendeva31001.hopr.bigdata.cdc.fr`, `dbendeva31006.hopr.bigdata.cdc.fr`.
- REC : `dbenreca31004.hopr.bigdata.cdc.fr`.

Deux espaces distincts :

```text
~/df6/                                  # clone personnel observé
/dz-bigdata-datahub_finance/applis/df6/   # installation applicative observée
    bin/ parm/ shell/ sql/ logapp/ logctm/ ...
```

Le dépôt Git n'est pas le runtime. Un `git pull` ne livre pas une version installée. Les dépendances installées sous `site-packages` ne sont pas nécessairement maintenues dans le dépôt DF6. L'installation peut être partagée : ne pas la modifier pour résoudre un problème du clone.

Bases Hive réellement rencontrées :

| Base | Usage observé |
|---|---|
| `db_dev_si3` | LAC amont |
| `db_dev_df6_brute` | Raw Vault |
| `db_dev_df6` | Business Vault / exposition |
| `db_dev_df6_travail` | Travail et audit |
| `db_rec_df6_brute` | Raw Vault REC |
| `db_prex_si3` | LAC PREX |
| `db_prex_df6_brute` | Raw Vault PREX |

Des conventions documentées construisent des noms de source `db_{env}_{suffixe_base_source}.{src_table_name}` et de cible `db_{env}_df6_brute.{prefixe_objet}{dest_table_name}`. Vérifier la résolution réelle ; ne pas inventer une base à partir de ces modèles.

HDFS stocke les fichiers distribués ; Hive Metastore porte les définitions et métadonnées ; Hive/Impala interrogent les données. Le chemin Linux du KSH n'est pas le `LOCATION` HDFS de la table. Des tables EXTERNAL Parquet/Snappy et la propriété `external.table.purge` ont été observées. Ne jamais supposer qu'un DROP EXTERNAL conserve les fichiers.

### 2.1 Repères de stockage et de runtime non déductibles du clone

Localisations constatées dans des métadonnées ou configurations :

| Repère | Portée observée |
|---|---|
| `bddev01` | Nom présent dans une localisation HDFS d’une source DEV |
| `/rec/ep/traitement/df6` | Valeur de `HDFS_BASE_DIRECTORY` dans une configuration REC |
| `/rec/ep/flux_entrant/df6/app_db_external/db_rec_df6_brute.db/…` | Préfixe de localisation de tables Raw Vault externes en REC |

Ces exemples ne sont pas des modèles à appliquer par substitution automatique de l’environnement. Lire `LOCATION`, les propriétés, les partitions et les valeurs effectives. La présence d’un objet dans le metastore n’établit pas l’existence de fichiers exploitables. Une table externe peut être exposée via plusieurs moteurs SQL dont les métadonnées ne sont pas synchronisées à tout instant.

En plus de `bin`, `parm`, `shell`, `sql`, `logapp`, `logctm`, des répertoires `data`, `archive`, `overlib`, `reprise`, `versioning`, `virtualenv`, `ext`, `shellapp`, `tmp` ont été vus dans l’installation. Il s’agit d’un ensemble d’observations, pas d’un inventaire courant ni d’une preuve de la fonction de chaque répertoire. Ne pas créer ces répertoires dans le clone ou l’installation sans besoin démontré.

Diagnostic d’identité et d’accès (commandes de consultation, à utiliser uniquement dans le contexte autorisé) :

```bash
hostname -f
whoami
pwd
id
id -nG
ls -ld "$HOME"
ls -ld /dz-bigdata-datahub_finance/applis/df6
```

Les groupes Unix, les autorisations Ranger et le contexte Kerberos correspondent à des couches distinctes. Ne jamais rechercher ou lire les contenus de keytabs, tokens ou secrets pour cartographier l’application.

## 3. Carte initiale du dépôt et dépendances

Projet GitLab observé : `Applications / DF6 / Sources / df6-data`. Les chemins ci-dessous sont des points d'entrée documentés ou observés, non un inventaire de la branche actuelle.

```text
src/raw/create/main.py                 # CREATE Raw Vault
src/raw/load/main.py                   # LOAD Raw Vault
parm/raw/<groupe>/df6_raw_vault_*.json   # métadonnées récurrentes
parm/raw/init/<groupe>/df6_raw_vault_*.json # métadonnées INIT
pyproject.toml                         # packaging / dépendances à lire
Jenkinsfile                            # fichier observé ; vérifier son rôle actuel
```

La couche exposition et les composants communs doivent aussi être cartographiés depuis le dépôt. Identifier les points d'entrée CREATE/LOAD, les modules par BV, les métadonnées de schéma, les paramètres, les utilitaires, les références et les tests. Ne pas transposer automatiquement le pattern Raw Vault à l'exposition.

Des travaux DF6 ont également porté sur un outil d'audit Raw Vault et ses tables `audit_test`, `audit_run`, `audit_result`, `audit_detail` ; retrouver leur code et contrats courants seulement si le ticket les concerne. Ne pas figer leur arborescence ou leur schéma à partir des comptes rendus historiques.

### Bibliothèques installées observées

Dans une installation : `bin/df6-<version>_venv/lib/python3.10/site-packages/`.

- `icdcpatternvault/creation/` : `creation_hub.py`, `creation_link.py`, `creation_satellite.py`, `creation_multi_active_satellites.py`, `creation_eff_satellite.py`, `creation_pit.py`, `creation_record_tracking_satellite.py`.
- `icdcpatternvault/load/` : `load_hub.py`, `load_link.py`, `load_satellite.py`, `load_multi_active_satellites.py`, `load_eff_satellite.py`, `load_pit.py`, `load_record_tracking_satellite.py`, `bam.py`.
- `configuration/commons/` : `fonctions_spark.py`, `fonctions_vault.py`, `models.py`, `settings.py`, `variables.py`.
- `configuration/commons/settings.py` utilise `icdc.hdputils.configuration.confUtils` et lit notamment `KAFKA_LOG.KAFKA_MODULE` et `PATTERN_VAULT.USE_OLD_HASH_METHOD` (fallback `False` observé). Une valeur de repli n'est pas la valeur effective d'un run.

La présence d'un module ne démontre ni son usage par chaque flux ni la version appelée. Lire les imports, les signatures et les dépendances effectives. Ne pas confondre les utilitaires du dépôt avec ceux du package partagé.

### 3.1 Contrat de dépendance avec le framework installé

Les fonctions suivantes figurent dans les exemples de documentation `icdcpatternvault` :

| Famille | API CREATE documentée | API LOAD documentée |
|---|---|---|
| HUB | `run_raw_vault_create_hub` | `run_raw_vault_load_hub` |
| LINK | `run_raw_vault_create_link` | `run_raw_vault_load_link` |
| SAT | `run_raw_vault_create_sat` | `run_raw_vault_load_sat` |
| MAS v2 | `run_raw_vault_create_multi_active_sat_v2` | `run_raw_vault_load_multi_active_sat_v2` |

Les exemples présentent des paramètres de session Spark, métadonnées JSON, références Hive, format Parquet et modes d’écriture adaptés à l’opération. La signature et les fonctions réellement invoquées doivent être vérifiées dans la dépendance utilisée. Ne pas modifier le framework partagé pour une évolution qui relève du paramétrage DF6 ou de la logique d’une BV.

La configuration Python commune installée et les modules `src/commons` du dépôt sont deux périmètres à distinguer : pour un import, établir son origine, sa version et le point d’appel. La présence d’un fichier dans le clone n’établit pas son inclusion dans le wheel ni son chemin dans `site-packages`.

## 4. Data Vault : conventions et contrats

| Objet | Préfixe | Rôle documentaire |
|---|---|---|
| HUB | `hrv_` | Identités métier distinctes |
| LINK | `lrv_` | Relations entre identités |
| SAT | `srv_` | Attributs descriptifs historisés |
| MAS | `mrv_` | Occurrences descriptives multiples simultanées d'une identité |

Des patterns Effectivity Satellite (`erv_`), PIT (`pit_`) et Record Tracking (`rtsrv_`) sont documentés et des modules ont été vus. Ne pas en déduire leur usage systématique. Les BV observées utilisent `bv_`.

- BK : Business Key simple ou composite ; HK : Hash Key ; HD/HDIFF : empreinte d'état descriptif. Le HDIFF n'est pas une identité métier. La classe `Constant` observée définit notamment `prefix_hash_key = "hk_"`, `prefix_hash_diff = "hd_"`, `prefix_bk = "bk_"`, `prefix_cdk = "cdk_"`.
- CDK : Child Dependent Key éventuelle d'un LINK ; distincte des discriminants MAS (`champ_discriminant`). Le grain exact découle de la spécification et du JSON.
- `ldts` : horodatage technique de chargement ; `rsrc` : provenance ; `dt_fonc` : date fonctionnelle configurée. Ne pas confondre avec la date de traitement `-d` ni les dates de valorisation métier.
- Les spécifications Raw Vault prescrivent une logique d'insertion et conservation de l'historique, avec construction des identités parentes et limitation des règles de restitution métier dans cette couche. Elles distinguent l'ingestion et les jointures de consultation/audit. Elles ne prouvent pas une idempotence automatique pour tous les traitements.
- La documentation MAS v2 du 18/02/2026 décrit une comparaison d'état par groupe de HK : cardinalité, couples HK/discriminants et HDIFF. Si le groupe change, insertion du nouvel état complet ; sinon absence de nouvelle insertion selon la spécification. Ceci est une règle **documentaire**, pas une preuve de la variante utilisée par chaque objet. Les modules MAS installés n'ont pas nécessairement de suffixe `_v2`.
- La répétition d'une HK dans un SAT ou MAS peut être légitime. Pour les hash, vérifier ordre des BK et du payload, conversions, valeurs de remplacement et méthode effective. Ne pas retenir un algorithme général sur la base d'un exemple documentaire ou d'un ancien résultat d'audit.

### 4.1 Règles documentaires par famille

- **HUB** : contient les BK et la HK de l’identité, `ldts` et `rsrc` ; le pattern documenté déduplique les BK et recherche les nouvelles identités, au lieu de réinsérer systématiquement les clés déjà présentes. Exemple de convention : `hk_hrv_*`, `bk_*`.
- **LINK** : HK de relation et HK des HUB participants, plus métadonnées. Une CDK peut préciser une occurrence dépendante de la relation. `cdk: []` dans un JSON n’établit aucune CDK active.
- **SAT** : compare les attributs descriptifs via le HDIFF et conserve les nouvelles versions. Le dernier état doit être reconstruit conformément au contrat de la version utilisée ; `MAX(ldts)` ne suffit pas à définir une sélection universelle.
- **MAS** : `champ_discriminant` permet de distinguer plusieurs occurrences simultanées d’une même HK. Si un discriminant possède une identité métier autonome, la spécification de modélisation préconise d’étudier un HUB + LINK plutôt que de le traiter uniquement comme attribut discriminant. Le choix relève de la granularité métier.

Le MAS v2 documenté utilise le même format JSON que v1. Exemple conceptuel (données fictives) : groupe K1 `{A,B}` puis `{A,B,C}` : selon v2, les trois occurrences du nouvel état sont insérées, pas seulement C. Si l’état `{A,B,C}` reste identique (mêmes HDIFF), aucun nouvel état n’est ajouté. Ne pas appliquer cette règle aux traitements dont la variante n’a pas été identifiée. Pour une disparition complète de la HK dans la source ou une correction rétroactive, lire le contrat de source et le code effectif avant de choisir une interprétation.

Conséquences pour les contrôles : une HK répétée n’est pas automatiquement un doublon ; une occurrence répétée dans différents états historiques peut être légitime. Définir le grain de comparaison (identité, relation, état descriptif, occurrence, version) et ne pas remplacer un discriminant par un HDIFF. Conserver les BK source originales pour la traçabilité, y compris les valeurs NULL lorsqu’un remplacement intervient lors du calcul de clé.

## 5. Paramétrage : JSON, CONF et ENV

Le Raw Vault est piloté par des métadonnées et des patterns partagés. Les dossiers INIT et récurrents sont distincts : `parm/raw/init/<groupe>/` et `parm/raw/<groupe>/`. Les fichiers rencontrés incluent `df6_raw_vault_hub.json`, `df6_raw_vault_mas.json`, `df6_raw_vault_sat.json`.

Champs observés/documentés, selon famille (pas un schéma JSON universel) :

| Champ | Rôle |
|---|---|
| `tables` | Liste des objets configurés |
| `appli_source`, `suffixe_base_source`, `src_table_name`, `source_postgres` | Résolution de la source |
| `dest_table_name` | Nom logique cible |
| `filtre` | Condition de sélection |
| `cles_src`, `src_bk_name`, `target_bk_name`, `bk_default_value` | Clés et mappings HUB |
| `hubs`, `hubs[].name`, `hubs[].cles_src`, `cdk` | Parents, rattachements, éventuelle CDK |
| `payload`, `col_name`, `col_type` | Attributs descriptifs et types |
| `champ_discriminant` | Discriminants MAS |
| `dt_fonc` | Date fonctionnelle et paramètres associés |
| `schema_partition` | Partitionnement selon le pattern |

`cles_src` peut avoir des structures différentes suivant sa position dans le JSON. Les paramètres et leur ordre doivent être repris d'un exemple du même pattern et validés contre son implémentation.

Dans des flux observés : INIT pointe vers une source `*_delta_histo`, récurrent vers `*_delta`. Ceci établit la sélection dans ces JSON, pas le contenu universel des tables ni l'idempotence du LOAD récurrent.

Niveaux de configuration observés :
- `df6.conf.ini` : propriétés utilisées pour générer la configuration de traitement.
- `df6.env` et `df6.fonctions.env` : variables et fonctions shell.
- `df6_create_raw_*.conf`, `df6_load_raw_*.conf` : configurations générées pour l'opération.
- JSON : métadonnées spécifiques à l'objet/groupe.

Clés de `.conf` rencontrées : `ENVIRONNEMENT`, `HDFS_BASE_DIRECTORY`, `DB_HIVE_BRUTE`, `RUN_ENV`, `RUN_ENV_SRC`, `RUN_ENV_DEST`, `RAW_VAULT_DEST_DB`, `RAW_VAULT_HUB_METADATA`, `RAW_VAULT_MAS_METADATA`, `BRANCH`, `LINK_CREATION`. La base physique ne se déduit pas d'un nom de paramètre seul ; suivre ses usages dans le code. `RAW_VAULT_DEST_DB` et `DB_HIVE_BRUTE` ne sont pas nécessairement équivalents.

Une modification de métadonnées ou de type de colonne ne met pas automatiquement à jour une table Hive existante. Vérifier les schémas source/cible, le contrat CREATE, le LOAD et les consommateurs. Toute évolution physique nécessite une décision explicite et une stratégie compatible avec la conservation des données.

### 5.1 Résolution des métadonnées et paramètres

Le champ `dt_fonc` est documenté sous forme d’objet pouvant comprendre `name`, `type`, `format`, `expression`. Le format `yyyy-MM-dd HH:mm:ss` figure dans des exemples. `champ_discriminant` et `payload` présentent des éléments `col_name` / `col_type`. Dans un JSON HUB observé, `cles_src` contient des mappings `src_bk_name` → `target_bk_name` ; dans des entrées `hubs[]`, `cles_src` peut être une liste de noms de colonnes. La présence de `bk_default_value` implique de vérifier à quel niveau la valeur est utilisée et comment les BK NULL sont traitées. Ne pas transférer ces structures entre familles sans vérification.

En cas de changement de colonne dans un MAS/SAT, analyser ensemble : source (nom/type), payload, métadonnées INIT et récurrentes, code CREATE/LOAD, schéma Hive réellement existant, historique conservé et consommateurs BV. Un fichier JSON est une spécification du traitement ; il ne remplace ni le DDL effectif ni la règle métier.

### 5.2 Génération des propriétés d’exécution

Forme observée dans le KSH Raw Vault REC (extrait documentaire, non commande autonome) :

```ksh
APP_CONF_FILE=${_YCICODE}_${type_traitement}_${couche}_${branche}.conf
_PATH_CONF_FILE=${_YCDPARAM}/${APP_CONF_FILE}
fg_gen_properties ${_YCDPARAM}/${_YCICODE}.conf.ini ${_PATH_CONF_FILE}
```

Dans le `.conf` REC examiné :

```ini
[DEFAULT]
ENVIRONNEMENT: rec
HDFS_BASE_DIRECTORY: /rec/ep/traitement/df6
[HIVE]
DB_HIVE_BRUTE: db_rec_df6_brute
[DATA_VAULT]
RUN_ENV: rec
RUN_ENV_SRC: rec
RUN_ENV_DEST: rec
RAW_VAULT_HUB_METADATA: df6_raw_vault_hub.json
RAW_VAULT_MAS_METADATA: df6_raw_vault_mas.json
```

Les trois paramètres `RUN_ENV*` étaient identiques dans cet exemple, mais sont distincts. Les paramètres de métadonnées portent des noms de fichiers, pas nécessairement leur chemin complet. `BRANCH` correspond ici au groupe fonctionnel et `LINK_CREATION` est une option associée à la création des liens. Le mécanisme de résolution est à suivre jusqu'au programme, sans présumer une priorité générale entre JSON, ENV, INI et arguments.

Le mode INIT et le type CREATE/LOAD sont des axes indépendants : le mode INIT sélectionne des métadonnées ; il n’est pas synonyme de CREATE. Le mode récurrent n’implique ni une seule partition ni une exécution sans ajout. Vérifier la stratégie d’initialisation et de reprise des données avant de modifier un mode d’écriture.

## 6. Exécution : KSH → Spark/YARN

Lanceurs Raw Vault observés : `DDDF6AJR0_RAW_VAULT.KSH` (DEV) et `UDDF6AJR0_RAW_VAULT.KSH` (REC). Un lanceur `DDDF6AJR1_RAW_VAULT_AUDIT.KSH` a aussi été rencontré. Ne pas inférer les noms des autres environnements ou la syntaxe de l'exposition à partir du Raw Vault.

Syntaxe observée du Raw Vault (gabarit documentaire, à ne pas exécuter tel quel) :

```text
./<lanceur_RAW_VAULT.KSH> -d <AAAAMMJJ> -t <create|load> -c raw -b <groupe> <true|false>
```

- `-d` : date transmise au traitement (sémantique métier à lire dans le code).
- `-t` : opération CREATE/LOAD ; `-c raw` : couche ; `-b` : groupe fonctionnel de configurations, **pas** branche Git.
- Dernier booléen dans ce lanceur : `true` sélectionne INIT, `false` non-INIT. Non-INIT ne garantit pas l'absence de nouvelles écritures.

Le KSH étudié charge les variables/fonctions d'environnement, initialise les arguments, choisit les JSON et le `.conf`, utilise `jobDebut`, `initialize_variables`, `fg_gen_properties`, `fg_kinit`, puis `spark3submit`. Il capture `SPARK_RETURN_CODE=$?`, récupère les logs via `get_yarn_spark_log` et contrôle le retour (`jobTest`) avant finalisation (`kdestroy`, `jobFin`). Vérifier l'ordre exact dans le script concerné.

Artefacts différents :

```text
df6-<version>-py3-none-any.whl
df6-<version>.tar.gz
df6-<version>_venv/
df6-<version>_pyspark_payload.zip
```

Les commandes Spark/YARN et les fichiers de configuration déterminent le code réellement utilisé. Le code édité dans le clone n'est pas automatiquement exécuté par le KSH installé.

Journaux observés : `logctm/`, `logapp/`, logs Spark/YARN (driver/executors). Un journal `logctm` peut être créé lors d'un lancement manuel hors Control-M. Un échec avant submit n'est pas un échec Spark ; lire le premier symptôme pertinent. `$?` immédiatement après une commande est son code retour ; `$0` ne l'est pas.

### 6.1 Diagnostic du lancement effectif et des journaux

Le lanceur s’appuie sur des variables et des fonctions communes chargées avant soumission. Les fonctions `initialize_arguments`, `jobDebut`, `initialize_variables`, `fg_gen_properties`, `fg_kinit`, `spark3submit`, `get_yarn_spark_log`, `jobTest`, `jobFin` sont des points d’entrée de diagnostic ; inspecter leur définition uniquement lorsqu’elle est nécessaire. Le `kdestroy` observé appartient à la fin du lanceur, et ne constitue pas une commande de diagnostic à lancer isolément.

Un échec de vérification `_YCDTMP` a déjà arrêté un lancement depuis le clone avant tout submit : le répertoire temporaire attendu n’existait pas. Les logs `logctm` existaient malgré le retour rapide au shell. Autre cas observé : `FileNotFoundException` sur un `site-packages/create/main.py` dans le venv installé alors qu’un point d’entrée était présent dans les sources. Ces symptômes imposent de contrôler les chemins et le package avant d’incriminer le traitement métier ; ils ne démontrent pas un correctif universel.

Parcours de diagnostic recommandé :

1. Vérifier Edge, compte, branche, installation et version utilisée.
2. Lire le KSH exact, ses arguments et la configuration générée ; vérifier l’existence des chemins attendus.
3. Déterminer si la soumission YARN a eu lieu ; relever l’identifiant d’application, le code retour, les ressources distribuées et le point d’entrée Python.
4. Lire les journaux driver/executors et rechercher la première erreur causale. Si un interpréteur est absent, vérifier l’environnement Python effectif de chaque composant avant de modifier des dépendances.
5. Après réussite technique, vérifier la table physique, les partitions, la fraîcheur, le périmètre et les résultats métier.

Commandes de consultation des journaux déjà présents (adapter les chemins) :

```bash
ls -lt logctm/
ls -lt logapp/
# Sur un journal identifié :
less <journal>
grep -nE 'ERROR|Exception|Traceback|SPARK_RETURN_CODE|application_' <journal>
```

Ne pas lancer de job simplement pour générer un log ni effectuer de nettoyage dans un espace partagé. Les logs peuvent contenir des informations internes à ne pas recopier hors des espaces autorisés.

## 7. GitLab, CI/CD et Fusion

GitLab DF6 utilise des branches de travail, commits, push, Merge Requests et pipelines. Une création de feature depuis `release` a été observée.

**Pratique communiquée par l'équipe** : l'ancien diagramme GitFlow (`develop`, `feature`, `release`, `master`, `hotfix`) a été signalé comme non entièrement à jour. Deux intégrations par MR vers `release` et `develop` ont été communiquées par l’équipe. Le détail de leur ordre et des branches sources ne constitue pas une règle universelle établie. Ne pas prescrire automatiquement `feature → develop → release` : demander la consigne actuelle et vérifier le dépôt/les règles CI. Une approbation MR et le merge sont deux actes distincts. Une MR peut déclencher une pipeline ; ne pas l'annuler automatiquement.

Jobs observés dans des pipelines DF6 :

| Fonction | Jobs |
|---|---|
| Préparation | `dx_py_ensure_venv`, `dx_py_generate_variables_env` |
| Tests et sécurité | `dx_py_pytest_coverage`, `dx_jf_pip_audit`, `secret_detection` |
| Qualité | `dx_py_code_formatting`, `dx_py_lint`, `dx_py_sonar` |
| Build | `dx_py_build_wheel_artifact`, `dx_py_build_icdc_packaging` |
| Livraison | `dx_fusion_delivery` |

Les logs DEV montrent : build wheel/package → récupération d'artefacts → transfert SSH/SCP vers SAS → Fusion → installation Edge. Une promotion REC distincte, déclenchée manuellement dans le cas étudié, a été observée. Ne pas ajouter une étape Artifactory obligatoire non démontrée ni extrapoler la chaîne automatique à PREX/PROD. Une DTI PREX réelle a coordonné une livraison de package versionné et des travaux Control-M.

Le Runner CI observé utilise Kubernetes ; l'exécution data observée utilise Spark/YARN. Les états des jobs et de la pipeline sont distincts. Conserver les références commit/MR, pipeline/build, version livrée, commande KSH et application YARN pour attribuer un résultat au bon changement. Coordination REC : l'équipe a explicitement demandé de vérifier la fin des tests avant remplacement d'une version partagée.

### 7.1 Détails de la chaîne de livraison observée

Dans les logs du job `dx_fusion_delivery`, la récupération des artefacts des jobs `dx_py_build_wheel_artifact` et `dx_py_build_icdc_packaging` précède la recherche du `.tar.gz`. Le fichier est transféré en SSH/SCP vers le SAS, puis un payload JSON est transmis à Fusion. Une réponse HTTP 200 avec corps annonçant le succès a été observée. Le code cible `dv` correspondait à DEV, `rc` à la promotion REC ; les logs contenaient des paramètres de la famille `DX_FUS_*`, une source `sas` et un type de package `BATCH`. Ce sont des repères de diagnostic, pas un contrat d’API à invoquer manuellement. Le champ `origin: "JENKINS"` était visible dans un payload, alors que le job était exécuté par GitLab Runner. Ne pas déduire le moteur d’orchestration de ce champ.

Les versions observées sont de forme `0.0.N` ; contrôler `pyproject.toml` et le mécanisme de build courant au lieu d’attribuer automatiquement une version. Les états `Passed`, `Failed`, `Canceled`, `Blocked` concernent des jobs/stages/pipelines distincts. Le job `.pre` `py_setup_print_env` a aussi été vu. Vérifier le résultat de chaque contrôle pertinent, pas seulement la livraison.

### 7.2 Coordination des branches et des versions

L’équipe décrit `develop` comme branche d’agrégation/conservation du travail. Le workflow communiqué comprend deux MRs vers `release` et `develop` ; une feature créée depuis `release` a été observée. Ces éléments ne fixent pas l’ordre de toutes les MRs ni la procédure de toutes les branches. Une consigne ponctuelle d’annuler une pipeline de MR a été donnée pour éviter une livraison non souhaitée ; ne jamais généraliser cette instruction. Examiner les règles et les effets avant toute intervention CI.

Lorsqu’une version REC est remplacée par une autre, une réinstallation peut nécessiter un nouveau lancement de la pipeline appropriée selon l’équipe. Une version testée doit donc être rattachée au commit et à l’artefact exacts, pas seulement au nom d’une branche. La préparation PREX a déjà été réalisée via DTI associant package versionné et travaux Control-M. Ne pas assimiler cette pratique à une promotion GitLab automatique jusqu’à PROD.

À conserver lors de chaque validation : commit SHA, branche/MR, pipeline et jobs de build/delivery, version installée, environnement, paramètres de traitement, identifiant YARN, résultats techniques et contrôles data. Ce suivi permet d’éviter de valider des résultats produits par une version différente de celle examinée.

## 8. Control-M, DTI et cycle de travail

- Godzilla est l'outil de suivi des tickets. La MOA exprime/valide le besoin métier ; la MOE réalise les évolutions techniques et les contrôles. La SFD du ticket est la référence pour les mappings et règles métier. L'accord MOA est distinct des succès CI, Fusion, KSH ou Spark.
- La documentation interne consultée définit DTI : Demande de Travaux Internes ; LUP : Livraison Unique Planifiée ; PDC : Pilotage des Changements. La DTI coordonne, autorise selon le processus et trace les interventions ; elle n'est pas un lanceur de code.
- La documentation distingue des DTI hors production, DevOps, Standard/ICE, normales et urgentes. Respecter les consignes en vigueur ; ne pas appliquer un délai historique de façon automatique.
- Un dossier Control-M décrit la chaîne à créer/modifier : boîtes/jobs, scripts et arguments, environnement, sources et cibles, calendrier, conditions d'entrée/sortie, dépendances, contraintes de concurrence et consignes de reprise. Des dossiers et schémas ont été étudiés. Une boîte n'est pas nécessairement une table.
- **Pratiques expliquées par l'équipe** : un job Raw Vault peut attendre un producteur LAC ; une BV peut attendre plusieurs producteurs. Les chaînes quotidiennes, intraday et mensuelles peuvent avoir des contraintes différentes. L'équipe a expliqué la protection contre des écritures concurrentes sur un HUB partagé. Si l'ordonnancement ne change pas, la livraison d'un package peut suffire sans modification de boîte ; sinon, préparer les travaux Control-M nécessaires avec l'équipe.
- La création/mise au plan d'une boîte et la première exécution réelle sont des événements distincts. Un job mensuel peut révéler un problème après livraison, lors de son premier cycle. Contrôler les conditions et le calendrier concernés.

### 8.1 Contrat opérationnel d’un job Control-M

Les explications d’équipe et dossiers étudiés distinguent :

- **Fiche de job** : description de l’opération, sources/cibles, shell générique, répertoire et arguments ; elle décrit les travaux à réaliser.
- **Boîte / job Control-M** : définition opérationnelle du traitement, avec code application, nom technique, pivot, périodicité, paramètres et conditions. Un seul job peut lancer plusieurs objets via le groupe JSON ; plusieurs jobs peuvent alimenter une même cible.
- **Mise au plan** : intégration au plan d’exécution, distincte de la création de la boîte.
- **Conditions d’entrée et de sortie** : le producteur donne la main à un consommateur ; dans un exemple de consolidation à quatre producteurs, les quatre conditions doivent être satisfaites. Ne pas confondre dépendance et exclusion mutuelle.
- **Non-concurrence** : l’équipe a expliqué le besoin d’empêcher le chevauchement de chargements quotidiens et mensuels écrivant sur le même HUB. Identifier les autres producteurs d’une cible avant de modifier le chaînage.

La vue Control-M Self Service et son `Waiting Info` ont été présentés pour consulter les conditions non satisfaites. Les permissions de création, de relance et de modification sont distinctes de la consultation. Pour un lancement manuel, la réussite du KSH ne démontre pas à elle seule que les paramètres et le calendrier du job ordonnancé sont corrects.

La fraîcheur attendue détermine les dépendances : une BV nécessitant l’état portefeuille fraîchement chargé peut nécessiter un signal de fin du producteur ; une table de référence ne doit pas être considérée statique par défaut. Contrôler le besoin métier, les producteurs, le calendrier, la date du lot, les paramètres du KSH et les consommateurs aval avant de conclure à une modification du dossier.

### 8.2 DTI et calendrier de changement

La documentation ICDC présente **MyIT** pour le dépôt de la demande, **SmartIT** pour son traitement et **Smart Reporting** pour le suivi. Les rôles demandeur, réalisateur et approbateur sont distincts. Les DTI normales ou standards relèvent de processus de changement différents ; une intervention ne doit pas être entreprise sur le seul fondement d’un ticket Godzilla.

Le calendrier LUP est piloté par le PDC. La documentation prévoit un changement « chapeau » ITSM pour une période de LUP, et des cas Hors LUP justifiés. La typologie DTI distingue les demandes hors production, DevOps, Standard/ICE, Normal et Urgent ; le niveau de risque, le délai de prévenance et les périodes d’activité réduite peuvent conditionner la planification. Utiliser les guides en vigueur et les consignes de l’équipe, pas une échéance ancienne copiée dans un ticket. L’intervention PREX étudiée associait package versionné, initialisation Raw Vault, création des boîtes et mise au plan. La clôture de la demande ne prouve pas l’exécution ultérieure de chaque chaîne.

Pour préparer une évolution d’ordonnancement, les éléments utiles au dossier sont : identification de l’application et de l’environnement, version candidate, schéma de chaîne (Draw.io a été utilisé), fiche technique des jobs, tables sources et cibles, scripts et paramètres, périodicité, conditions entrantes/sortantes, exclusions et consignes de reprise. Cette liste décrit les rubriques rencontrées, pas un formulaire officiel exhaustif.

## 9. Tests, validation et diagnostic

La validation doit distinguer : (1) qualité/tests du code ; (2) build et installation ; (3) CREATE/LOAD et réussite technique Spark/YARN ; (4) contrôles des données ; (5) validation fonctionnelle MOA lorsque requise.

Méthodes confirmées par les travaux précédents :
- Examiner source et cible dans le bon environnement, avec le bon moteur Hive/Impala ; `SHOW TABLES`, `DESCRIBE`, `DESCRIBE FORMATTED`, échantillons bornés et comptages.
- Vérifier types, colonnes, emplacement, partitions et mode d'écriture avant de modifier une structure. Hive a déjà montré des données alors qu'Impala retournait un résultat divergent ; diagnostiquer les métadonnées avant de conclure à un LOAD manquant. `REFRESH` / `INVALIDATE METADATA` sont des actions à considérer avec autorisation, pas des chargements ni une solution automatiquement prouvée.
- Définir la population et le grain avant réconciliation : source INIT vs récurrente, période, filtres, BK, HK parent, discriminants et état descriptif. Un `COUNT(*)` égal ne prouve pas l'égalité des ensembles. `COUNT(DISTINCT ...)` ignore les NULL. Comparer les ensembles avec anti-jointures adaptées, dans le bon sens.
- Pour un SAT/MAS historisé, grouper par `ldts` aide à distinguer les lots ; des populations multiples ont été observées en PREX. Le volume total n'est pas nécessairement celui du DELTA courant. `ldts` seul ne prouve ni le mode INIT ni l'origine manuelle/ordonnancée du run.
- Des contrôles d'intégrité parent/enfant, de couverture des BK/HK, de doublons et de réconciliation ont été étudiés. Leur liste et leur couverture actuelles doivent être lues dans le code de test/audit concerné. Ne pas supposer qu'un statut KO de contrôle data correspond à un échec technique du job.

Repères de diagnostic issus d'incidents observés :

| Symptôme | Vérification à privilégier |
|---|---|
| KSH absent/non exécutable | `pwd`, nom exact, répertoire et droits |
| Erreur `_YCDTMP` avant submit | Environnement et existence du répertoire attendu ; lire les journaux |
| `FileNotFoundException` sur point d'entrée Python | Version, packaging, venv, chemin transmis au submit |
| `Cannot run program "python"` | Interpréteur et environnement réels driver/executors |
| Hue HTTP 403 | Accès/habilitation, ne pas incriminer immédiatement SQL |
| Table visible mais vide | LOAD, moteur, catalogue, partitions et métadonnées |
| Volumes divergents | Environnement, lot, source, grain, filtres et historique |

### 9.1 Contrôles de données par famille et grain

| Famille | Questions de validation à traiter selon son contrat |
|---|---|
| HUB | Les BK attendues sont-elles représentées ? Unicité au grain BK, compatibilité du hash, couverture des sources ? |
| LINK | Les associations et éventuelles CDK sont-elles couvertes ? Les HK participantes correspondent-elles aux identités attendues ? |
| SAT | Les états descriptifs, HDIFF, types et versions sont-ils cohérents avec la population source ? |
| MAS | Les discriminants, composition des groupes et versions sont-ils conformes ? Distinguer occurrence et état complet si v2. |
| BV | Les règles SFD, jointures, types, mappings, filtres, unions, dates, priorités et règles d’historisation sont-ils conformes au besoin ? |

Ces questions forment une grille de travail proposée, à adapter aux tests et règles existants ; elles ne décrivent pas une suite obligatoire d’ICDC.

Exemples de requêtes de consultation (gabarits non exécutables sans remplacement des noms) :

```sql
-- Structure et stockage
DESCRIBE FORMATTED <base>.<table>;

-- Historique technique : distinguer les populations par chargement
SELECT ldts, COUNT(*) AS nb_lignes
FROM <base>.<table_mas>
GROUP BY ldts ORDER BY ldts;

-- Vérifier la granularité, à adapter selon le contrat réel
SELECT hk_parent, discriminant, ldts, COUNT(*) AS nb
FROM <base>.<table_mas>
GROUP BY hk_parent, discriminant, ldts
HAVING COUNT(*) > 1;

-- Couverture des identités enfants par le HUB (moteur et colonnes à vérifier)
SELECT DISTINCT c.hk_parent
FROM <base>.<table_enfant> c
LEFT JOIN <base>.<table_hub> p ON c.hk_parent = p.hk_hub
WHERE c.hk_parent IS NOT NULL AND p.hk_hub IS NULL;
```

Un contrôle par `ldts` effectué en PREX a distingué un lot principal et un lot complémentaire ; une cible comparable en REC ne présentait qu’un lot. Cela établit que des environnements peuvent contenir des historiques différents, et qu’une comparaison directe entre source DELTA courante et cible MAS totale peut être trompeuse. Rapprocher les lots des logs et des configurations avant d’attribuer les modes INIT/récurrent. Un écart d’une ligne a aussi été observé sans cause démontrée : ne jamais inventer la cause d’un écart simplement pour équilibrer des compteurs.

La réconciliation doit séparer volumes, identités, occurrences, attributs et provenance. Des valeurs NULL dans les discriminants doivent être traitées suivant la sémantique du contrat ; une égalité SQL ordinaire ne traite pas deux NULL comme égaux. Les compteurs et les exemples d’anomalies ne sont pas interchangeables, notamment si les détails sont limités. Lire les contrats de `audit_test`, `audit_run`, `audit_result`, `audit_detail` avant de réutiliser l’outil d’audit.

### 9.2 Validation d’une évolution applicative

Démarche proposée : identifier les objets impactés et leur grain, relire la SFD, contrôler les schémas source/cible, comparer les modes INIT/récurrent, tester les cas limites de transformation (NULL, types, clés composites, doublons, dates), vérifier la non-régression des consommateurs, puis rattacher les preuves au package réellement exécuté. Tester sur Spark/YARN et Hive lorsque requis et autorisé. Une validation de structure ou un décompte égal ne suffit pas à démontrer l’exactitude des mappings. L’acceptation MOA doit rester distincte de la validation technique.

Pour une BV existante, éviter une réécriture complète du mécanisme générique : identifier ce que le traitement métier produit et ce que le chargeur générique écrit. Avant toute opération CREATE ou LOAD, vérifier si l’écriture porte sur toute la table, des partitions ou des données reconstruites ; les règles d’historisation SFD priment sur les suppositions déduites d’un mode `overwrite` isolé.

## 10. Consignes de travail pour l’agent (garde-fous demandés, non politique officielle ICDC)

1. Commencer en lecture seule : vérifier `pwd`, `git branch --show-current`, `git status --short`, identifier la version et les fichiers concernés. Lire le code réel plutôt que reconstruire une logique à partir des noms de fonctions.
2. Analyser le ticket/SFD, l'existant, les écarts et les tests avant toute modification. Réutiliser les mécanismes existants ; limiter le diff au périmètre validé ; signaler les ambiguïtés plutôt qu'inventer des règles.
3. Pour chaque lot : expliquer les changements, les fichiers touchés, les risques et les tests ; après autorisation, développer et exécuter uniquement les tests locaux autorisés, puis fournir le `git diff` et les résultats réellement obtenus. Ne pas présenter une analyse ou un test non exécuté comme validé.
4. Ne pas modifier le framework partagé, l'installation Edge, les configurations hors ticket ou des changements de schéma sans décision explicite. Aucun CREATE/LOAD, job Spark/YARN, écriture Hive/HDFS, modification Control-M, livraison, commit/push/MR ou opération Git destructive sans autorisation explicite et habilitation appropriée. Les opérations potentiellement destructives sur l'historique (overwrite, DROP, purge) requièrent une vigilance particulière.
5. Ne pas collecter ni reproduire de secrets, tokens, keytabs, valeurs de configuration sensibles ou données métiers individuelles. Rester dans les outils et espaces autorisés par ICDC.
6. Conserver les documents d'assistance hors Git : `~/contexte_ia/`. Le contexte permanent contient les invariants et la carte technique ; chaque ticket a sa SFD/contexte et sa passation. Vérifier `git status` pour éviter tout ajout accidentel.
7. En cas de divergence entre ce socle et le code, distinguer : changement de version, différence de périmètre, prescription documentaire vs implémentation. Présenter les preuves et faire arbitrer avant de modifier une règle de travail.

## 11. Enrichissement du référentiel à partir du dépôt

Ce socle est destiné à être complété par une cartographie en lecture seule du clone courant. Identifier le commit examiné et les versions accessibles. Compléter prioritairement les points d’entrée Raw Vault et exposition, les répertoires de métadonnées, les modules de références et outils, les utilitaires partagés, les dépendances du framework, les conventions des tests et les mécanismes réels de packaging/CI. Documenter les responsabilités et les chemins, pas une copie intégrale des fichiers.

Conserver les connaissances opérationnelles issues des pratiques ICDC qui ne sont pas codées dans le dépôt. En cas de divergence, distinguer la règle documentaire, l’observation historique et l’implémentation courante. Ne pas promouvoir une hypothèse non vérifiée en fait. Les documentations internes de référence comprennent « Sources entrantes et sortantes Raw Vault DF6 » (14/09/2026), « Exposition Lac / Brute_to_lac », les spécifications Pattern Vault et MAS v2 (18/02/2026), « Offre de service Data on Premise », le GitFlow historique et les guides DTI/LUP. Ces repères documentaires sont conservés sans supposer leur accessibilité depuis le clone.

Le document reflète des observations réalisées jusqu’au 03/12/2026 ; il ne constitue pas un audit direct de l’installation actuelle. Les noms et valeurs de configuration cités sont des exemples observés, non une autorisation d’action. Ne pas déduire de cette cartographie les permissions, le schéma physique ou l’état opérationnel de PROD.
