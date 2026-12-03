SOCLE_CONTEXTE_DF6 — Référentiel initial pour Mistral Vibe
Date de consolidation : 2026-12-03. Application : DF6 / DataHub Finance de marché, ICDC.
Destination : agent de développement sur Edge DEV, via l'extension Vibe de VS Code Remote SSH.
Nature : socle de capitalisation à rapprocher du dépôt réel pour construire CONTEXTE_DF6.md. Ce n'est ni une SFD de ticket, ni une procédure officielle d'exploitation, ni une autorisation d'exécution.
0. Utilisation et fiabilité
- Les informations ci-dessous proviennent des référentiels du projet 2ND et des extractions DF6DFM-547 et DF6DFM-75. Les observations sont limitées aux versions et environnements étudiés ; les prescriptions documentaires ne garantissent pas l'implémentation actuelle.
- Les pratiques explicitement expliquées par l'équipe sont signalées comme telles. Elles ne valent pas règle universelle. Les hypothèses non établies, propositions non validées et diagnostics uniquement rapportés par un agent IA sans preuve indépendante ne sont pas retenus comme faits.
- Pour comprendre le comportement actuel : privilégier le code, la configuration effective et les tests de la branche concernée ; pour une exécution réelle, identifier également le package installé. Pour les règles fonctionnelles, utiliser la SFD validée du ticket. Pour la livraison et les habilitations, appliquer les procédures et consignes d'équipe en vigueur.
- Les repères [Rxx], [E547], [E75], [R00], [RG] renvoient à l'index final, conservé dans le projet 2ND. Ces documents de provenance ne sont pas nécessairement accessibles depuis l'Edge.
- Ne pas recopier le dépôt dans ce contexte : compléter la carte des points d'entrée et des responsabilités à partir du code réel. Garder les besoins d'un ticket et les passations dans des fichiers séparés.
1. Périmètre et architecture Data
DF6 est le DataHub Finance de marché d'ICDC, sur un socle Big Data on-premise Cloudera Data Platform (CDP). Les traitements distribués observés utilisent Python/PySpark, Spark et YARN ; les données sont stockées sur HDFS et cataloguées dans Hive. Hue sert à l'exploration via Hive ou Impala.

Schéma logique documentaire, non chaîne universelle :
Applications amont (SI3, autres sources)
  → tables LAC
  → DF6 Raw Vault (HUB / LINK / SAT / MAS)
  → DF6 Business Vault / exposition (bv_*)
  → consommateurs, data marts et restitution analytique
- SI3 fournit notamment des tables LAC ; DF5 (Data Mart Finance) apparaît à la fois dans la cartographie aval et parmi des références source DF6. DF8 est aussi documentée comme source. Tableau figure dans les restitutions aval. Ne pas imposer un chemin SI3 → DF6 → DF5 pour tous les flux.
- Les codes SI3, DF5, DF6, DF8 sont des codes applicatifs, pas des environnements.
- Le pattern LAC documenté brute_to_lac distingue src_ingest_type (full, delta) et dest_process_type (full, delta_partition, delta_scd). Ce sont deux axes indépendants. Les suffixes _delta, _delta_histo ou _full ne suffisent pas à déterminer le contenu, le mode d'écriture ou la couverture historique d'une table.
- La zone BRUTE d'ingestion LAC et la base DF6 *_df6_brute (Raw Vault) sont deux notions différentes.
- Les domaines documentés incluent instruments, opérations, portefeuilles, positions, cours, taux, tiers et notations. Identifier les dépendances exactes objet par objet.
Distinguer trois circuits :
1. Données : LAC → Vault → exposition.
2. Logiciel : GitLab → build/package → Fusion/livraison → installation Edge.
3. Exploitation : Control-M ou lancement manuel autorisé → KSH → Spark/YARN → Hive/HDFS.
Un changement de code, un package livré, un traitement exécuté et une donnée validée sont des états distincts.

Sources : [RG], [R01], [R02], [E547] §§01–02, [E75] §§01–02.
2. Environnements, accès et stockage
Environnement	Usage observé/documenté
DEV	Développement, tests et contrôles techniques
REC / RECETTE	Tests et recette fonctionnelle
PREX	Pré-exploitation, classée hors production dans la documentation DTI
PROD	Production, soumise au processus de changement


Accès mission : VPN, SSH, VS Code Remote SSH et Citrix/VDI selon le poste. Ranger et Knox figurent dans le socle de sécurité. Les KSH étudiés préparent un contexte Kerberos (fg_kinit). Les droits Linux ne garantissent pas les droits HDFS, Hive, Impala ou Control-M.

Repères Edge observés (non inventaire exhaustif) :
- DEV : dbendeva31001.hopr.bigdata.cdc.fr, dbendeva31006.hopr.bigdata.cdc.fr.
- REC : dbenreca31004.hopr.bigdata.cdc.fr.
Deux espaces distincts :
~/df6/                                  # clone personnel observé
/dz-bigdata-datahub_finance/applis/df6/   # installation applicative observée
    bin/ parm/ shell/ sql/ logapp/ logctm/ ...
Le dépôt Git n'est pas le runtime. Un git pull ne livre pas une version installée. Les dépendances installées sous site-packages ne sont pas nécessairement maintenues dans le dépôt DF6. L'installation peut être partagée : ne pas la modifier pour résoudre un problème du clone.

Bases Hive réellement rencontrées :
Base	Usage observé
db_dev_si3	LAC amont
db_dev_df6_brute	Raw Vault
db_dev_df6	Business Vault / exposition
db_dev_df6_travail	Travail et audit
db_rec_df6_brute	Raw Vault REC
db_prex_si3	LAC PREX
db_prex_df6_brute	Raw Vault PREX


Des conventions documentées construisent des noms de source db_{env}_{suffixe_base_source}.{src_table_name} et de cible db_{env}_df6_brute.{prefixe_objet}{dest_table_name}. Vérifier la résolution réelle ; ne pas inventer une base à partir de ces modèles.

HDFS stocke les fichiers distribués ; Hive Metastore porte les définitions et métadonnées ; Hive/Impala interrogent les données. Le chemin Linux du KSH n'est pas le LOCATION HDFS de la table. Des tables EXTERNAL Parquet/Snappy et la propriété external.table.purge ont été observées. Ne jamais supposer qu'un DROP EXTERNAL conserve les fichiers.

Sources : [R04], [R05], [R06], [R00] §5, [E547] §§04–05, [E75] §§04–05.
3. Carte initiale du dépôt et dépendances
Projet GitLab observé : Applications / DF6 / Sources / df6-data. Les chemins ci-dessous sont des points d'entrée documentés ou observés, non un inventaire de la branche actuelle.
src/raw/create/main.py                 # CREATE Raw Vault
src/raw/load/main.py                   # LOAD Raw Vault
parm/raw/<groupe>/df6_raw_vault_*.json   # métadonnées récurrentes
parm/raw/init/<groupe>/df6_raw_vault_*.json # métadonnées INIT
pyproject.toml                         # packaging / dépendances à lire
Jenkinsfile                            # fichier observé ; vérifier son rôle actuel
La couche exposition et les composants communs doivent aussi être cartographiés depuis le dépôt. Identifier les points d'entrée CREATE/LOAD, les modules par BV, les métadonnées de schéma, les paramètres, les utilitaires, les références et les tests. Ne pas transposer automatiquement le pattern Raw Vault à l'exposition.

Des travaux DF6 ont également porté sur un outil d'audit Raw Vault et ses tables audit_test, audit_run, audit_result, audit_detail ; retrouver leur code et contrats courants seulement si le ticket les concerne. Ne pas figer leur arborescence ou leur schéma à partir des comptes rendus historiques.
Bibliothèques installées observées
Dans une installation : bin/df6-<version>_venv/lib/python3.10/site-packages/.
- icdcpatternvault/creation/ : creation_hub.py, creation_link.py, creation_satellite.py, creation_multi_active_satellites.py, creation_eff_satellite.py, creation_pit.py, creation_record_tracking_satellite.py.
- icdcpatternvault/load/ : load_hub.py, load_link.py, load_satellite.py, load_multi_active_satellites.py, load_eff_satellite.py, load_pit.py, load_record_tracking_satellite.py, bam.py.
- configuration/commons/ : fonctions_spark.py, fonctions_vault.py, models.py, settings.py, variables.py.
- configuration/commons/settings.py utilise icdc.hdputils.configuration.confUtils et lit notamment KAFKA_LOG.KAFKA_MODULE et PATTERN_VAULT.USE_OLD_HASH_METHOD (fallback False observé). Une valeur de repli n'est pas la valeur effective d'un run.
La présence d'un module ne démontre ni son usage par chaque flux ni la version appelée. Lire les imports, les signatures et les dépendances effectives. Ne pas confondre les utilitaires du dépôt avec ceux du package partagé.

Sources : [R06] §§1–7, [R07] §6, [E547] §06, [E75] §06.
4. Data Vault : conventions et contrats
Objet	Préfixe	Rôle documentaire
HUB	hrv_	Identités métier distinctes
LINK	lrv_	Relations entre identités
SAT	srv_	Attributs descriptifs historisés
MAS	mrv_	Occurrences descriptives multiples simultanées d'une identité


Des patterns Effectivity Satellite (erv_), PIT (pit_) et Record Tracking (rtsrv_) sont documentés et des modules ont été vus. Ne pas en déduire leur usage systématique. Les BV observées utilisent bv_.
- BK : Business Key simple ou composite ; HK : Hash Key ; HD/HDIFF : empreinte d'état descriptif. Le HDIFF n'est pas une identité métier. La classe Constant observée définit notamment prefix_hash_key = "hk_", prefix_hash_diff = "hd_", prefix_bk = "bk_", prefix_cdk = "cdk_".
- CDK : Child Dependent Key éventuelle d'un LINK ; distincte des discriminants MAS (champ_discriminant). Le grain exact découle de la spécification et du JSON.
- ldts : horodatage technique de chargement ; rsrc : provenance ; dt_fonc : date fonctionnelle configurée. Ne pas confondre avec la date de traitement -d ni les dates de valorisation métier.
- Les spécifications Raw Vault prescrivent une logique d'insertion et conservation de l'historique, avec construction des identités parentes et limitation des règles de restitution métier dans cette couche. Elles distinguent l'ingestion et les jointures de consultation/audit. Elles ne prouvent pas une idempotence automatique pour tous les traitements.
- La documentation MAS v2 du 18/02/2026 décrit une comparaison d'état par groupe de HK : cardinalité, couples HK/discriminants et HDIFF. Si le groupe change, insertion du nouvel état complet ; sinon absence de nouvelle insertion selon la spécification. Ceci est une règle documentaire, pas une preuve de la variante utilisée par chaque objet. Les modules MAS installés n'ont pas nécessairement de suffixe _v2.
- La répétition d'une HK dans un SAT ou MAS peut être légitime. Pour les hash, vérifier ordre des BK et du payload, conversions, valeurs de remplacement et méthode effective. Ne pas retenir un algorithme général sur la base d'un exemple documentaire ou d'un ancien résultat d'audit.
Sources : [R03] §§2–11, [R07], [E547] §03, [E75] §03 (uniquement éléments confirmés ou documentaires).
5. Paramétrage : JSON, CONF et ENV
Le Raw Vault est piloté par des métadonnées et des patterns partagés. Les dossiers INIT et récurrents sont distincts : parm/raw/init/<groupe>/ et parm/raw/<groupe>/. Les fichiers rencontrés incluent df6_raw_vault_hub.json, df6_raw_vault_mas.json, df6_raw_vault_sat.json.

Champs observés/documentés, selon famille (pas un schéma JSON universel) :
Champ	Rôle
tables	Liste des objets configurés
appli_source, suffixe_base_source, src_table_name, source_postgres	Résolution de la source
dest_table_name	Nom logique cible
filtre	Condition de sélection
cles_src, src_bk_name, target_bk_name, bk_default_value	Clés et mappings HUB
hubs, hubs[].name, hubs[].cles_src, cdk	Parents, rattachements, éventuelle CDK
payload, col_name, col_type	Attributs descriptifs et types
champ_discriminant	Discriminants MAS
dt_fonc	Date fonctionnelle et paramètres associés
schema_partition	Partitionnement selon le pattern


cles_src peut avoir des structures différentes suivant sa position dans le JSON. Les paramètres et leur ordre doivent être repris d'un exemple du même pattern et validés contre son implémentation.

Dans des flux observés : INIT pointe vers une source *_delta_histo, récurrent vers *_delta. Ceci établit la sélection dans ces JSON, pas le contenu universel des tables ni l'idempotence du LOAD récurrent.

Niveaux de configuration observés :
- df6.conf.ini : propriétés utilisées pour générer la configuration de traitement.
- df6.env et df6.fonctions.env : variables et fonctions shell.
- df6_create_raw_*.conf, df6_load_raw_*.conf : configurations générées pour l'opération.
- JSON : métadonnées spécifiques à l'objet/groupe.
Clés de .conf rencontrées : ENVIRONNEMENT, HDFS_BASE_DIRECTORY, DB_HIVE_BRUTE, RUN_ENV, RUN_ENV_SRC, RUN_ENV_DEST, RAW_VAULT_DEST_DB, RAW_VAULT_HUB_METADATA, RAW_VAULT_MAS_METADATA, BRANCH, LINK_CREATION. La base physique ne se déduit pas d'un nom de paramètre seul ; suivre ses usages dans le code. RAW_VAULT_DEST_DB et DB_HIVE_BRUTE ne sont pas nécessairement équivalents.

Une modification de métadonnées ou de type de colonne ne met pas automatiquement à jour une table Hive existante. Vérifier les schémas source/cible, le contrat CREATE, le LOAD et les consommateurs. Toute évolution physique nécessite une décision explicite et une stratégie compatible avec la conservation des données.

Sources : [R07] §§2–8, [R06], [E547] §07, [E75] §07.
6. Exécution : KSH → Spark/YARN
Lanceurs Raw Vault observés : DDDF6AJR0_RAW_VAULT.KSH (DEV) et UDDF6AJR0_RAW_VAULT.KSH (REC). Un lanceur DDDF6AJR1_RAW_VAULT_AUDIT.KSH a aussi été rencontré. Ne pas inférer les noms des autres environnements ou la syntaxe de l'exposition à partir du Raw Vault.

Syntaxe observée du Raw Vault (gabarit documentaire, à ne pas exécuter tel quel) :
./<lanceur_RAW_VAULT.KSH> -d <AAAAMMJJ> -t <create|load> -c raw -b <groupe> <true|false>
- -d : date transmise au traitement (sémantique métier à lire dans le code).
- -t : opération CREATE/LOAD ; -c raw : couche ; -b : groupe fonctionnel de configurations, pas branche Git.
- Dernier booléen dans ce lanceur : true sélectionne INIT, false non-INIT. Non-INIT ne garantit pas l'absence de nouvelles écritures.
Le KSH étudié charge les variables/fonctions d'environnement, initialise les arguments, choisit les JSON et le .conf, utilise jobDebut, initialize_variables, fg_gen_properties, fg_kinit, puis spark3submit. Il capture SPARK_RETURN_CODE=$?, récupère les logs via get_yarn_spark_log et contrôle le retour (jobTest) avant finalisation (kdestroy, jobFin). Vérifier l'ordre exact dans le script concerné.

Artefacts différents :
df6-<version>-py3-none-any.whl
df6-<version>.tar.gz
df6-<version>_venv/
df6-<version>_pyspark_payload.zip
Les commandes Spark/YARN et les fichiers de configuration déterminent le code réellement utilisé. Le code édité dans le clone n'est pas automatiquement exécuté par le KSH installé.

Journaux observés : logctm/, logapp/, logs Spark/YARN (driver/executors). Un journal logctm peut être créé lors d'un lancement manuel hors Control-M. Un échec avant submit n'est pas un échec Spark ; lire le premier symptôme pertinent. $? immédiatement après une commande est son code retour ; $0 ne l'est pas.

Sources : [R08] §§2–10, [R06], [E547] §08, [E75] §08.
7. GitLab, CI/CD et Fusion
GitLab DF6 utilise des branches de travail, commits, push, Merge Requests et pipelines. Une création de feature depuis release a été observée.

Pratique communiquée par l'équipe : l'ancien diagramme GitFlow (develop, feature, release, master, hotfix) a été signalé comme non entièrement à jour. L'extraction 547 rapporte deux intégrations par MR vers release et develop. Le détail de leur ordre et des branches sources ne constitue pas une règle universelle établie. Ne pas prescrire automatiquement feature → develop → release : demander la consigne actuelle et vérifier le dépôt/les règles CI. Une approbation MR et le merge sont deux actes distincts. Une MR peut déclencher une pipeline ; ne pas l'annuler automatiquement.

Jobs observés dans des pipelines DF6 :
Fonction	Jobs
Préparation	dx_py_ensure_venv, dx_py_generate_variables_env
Tests et sécurité	dx_py_pytest_coverage, dx_jf_pip_audit, secret_detection
Qualité	dx_py_code_formatting, dx_py_lint, dx_py_sonar
Build	dx_py_build_wheel_artifact, dx_py_build_icdc_packaging
Livraison	dx_fusion_delivery


Les logs DEV montrent : build wheel/package → récupération d'artefacts → transfert SSH/SCP vers SAS → Fusion → installation Edge. Une promotion REC distincte, déclenchée manuellement dans le cas étudié, a été observée. Ne pas ajouter une étape Artifactory obligatoire non démontrée ni extrapoler la chaîne automatique à PREX/PROD. Une DTI PREX réelle a coordonné une livraison de package versionné et des travaux Control-M.

Le Runner CI observé utilise Kubernetes ; l'exécution data observée utilise Spark/YARN. Les états des jobs et de la pipeline sont distincts. Conserver les références commit/MR, pipeline/build, version livrée, commande KSH et application YARN pour attribuer un résultat au bon changement. Coordination REC : l'équipe a explicitement demandé de vérifier la fin des tests avant remplacement d'une version partagée.

Sources : [R09], [R00] §§1, 3–4, [E547] §09, [E75] §09.
8. Control-M, DTI et cycle de travail
- Godzilla est l'outil de suivi des tickets. La MOA exprime/valide le besoin métier ; la MOE réalise les évolutions techniques et les contrôles. La SFD du ticket est la référence pour les mappings et règles métier. L'accord MOA est distinct des succès CI, Fusion, KSH ou Spark.
- La documentation interne consultée définit DTI : Demande de Travaux Internes ; LUP : Livraison Unique Planifiée ; PDC : Pilotage des Changements. La DTI coordonne, autorise selon le processus et trace les interventions ; elle n'est pas un lanceur de code.
- La documentation distingue des DTI hors production, DevOps, Standard/ICE, normales et urgentes. Respecter les consignes en vigueur ; ne pas appliquer un délai historique de façon automatique.
- Un dossier Control-M décrit la chaîne à créer/modifier : boîtes/jobs, scripts et arguments, environnement, sources et cibles, calendrier, conditions d'entrée/sortie, dépendances, contraintes de concurrence et consignes de reprise. Des dossiers et schémas ont été étudiés. Une boîte n'est pas nécessairement une table.
- Pratiques expliquées par l'équipe : un job Raw Vault peut attendre un producteur LAC ; une BV peut attendre plusieurs producteurs. Les chaînes quotidiennes, intraday et mensuelles peuvent avoir des contraintes différentes. L'équipe a expliqué la protection contre des écritures concurrentes sur un HUB partagé. Si l'ordonnancement ne change pas, la livraison d'un package peut suffire sans modification de boîte ; sinon, préparer les travaux Control-M nécessaires avec l'équipe.
- La création/mise au plan d'une boîte et la première exécution réelle sont des événements distincts. Un job mensuel peut révéler un problème après livraison, lors de son premier cycle. Contrôler les conditions et le calendrier concernés.
Sources : [R00] §§6–9, [R11], [R12], [E547] §11, [E75] §11.
9. Tests, validation et diagnostic
La validation doit distinguer : (1) qualité/tests du code ; (2) build et installation ; (3) CREATE/LOAD et réussite technique Spark/YARN ; (4) contrôles des données ; (5) validation fonctionnelle MOA lorsque requise.

Méthodes confirmées par les travaux précédents :
- Examiner source et cible dans le bon environnement, avec le bon moteur Hive/Impala ; SHOW TABLES, DESCRIBE, DESCRIBE FORMATTED, échantillons bornés et comptages.
- Vérifier types, colonnes, emplacement, partitions et mode d'écriture avant de modifier une structure. Hive a déjà montré des données alors qu'Impala retournait un résultat divergent ; diagnostiquer les métadonnées avant de conclure à un LOAD manquant. REFRESH / INVALIDATE METADATA sont des actions à considérer avec autorisation, pas des chargements ni une solution automatiquement prouvée.
- Définir la population et le grain avant réconciliation : source INIT vs récurrente, période, filtres, BK, HK parent, discriminants et état descriptif. Un COUNT(*) égal ne prouve pas l'égalité des ensembles. COUNT(DISTINCT ...) ignore les NULL. Comparer les ensembles avec anti-jointures adaptées, dans le bon sens.
- Pour un SAT/MAS historisé, grouper par ldts aide à distinguer les lots ; des populations multiples ont été observées en PREX. Le volume total n'est pas nécessairement celui du DELTA courant. ldts seul ne prouve ni le mode INIT ni l'origine manuelle/ordonnancée du run.
- Des contrôles d'intégrité parent/enfant, de couverture des BK/HK, de doublons et de réconciliation ont été étudiés. Leur liste et leur couverture actuelles doivent être lues dans le code de test/audit concerné. Ne pas supposer qu'un statut KO de contrôle data correspond à un échec technique du job.
Repères de diagnostic issus d'incidents observés :
Symptôme	Vérification à privilégier
KSH absent/non exécutable	pwd, nom exact, répertoire et droits
Erreur _YCDTMP avant submit	Environnement et existence du répertoire attendu ; lire les journaux
FileNotFoundException sur point d'entrée Python	Version, packaging, venv, chemin transmis au submit
Cannot run program "python"	Interpréteur et environnement réels driver/executors
Hue HTTP 403	Accès/habilitation, ne pas incriminer immédiatement SQL
Table visible mais vide	LOAD, moteur, catalogue, partitions et métadonnées
Volumes divergents	Environnement, lot, source, grain, filtres et historique


Sources : [R05], [R08], [R10], [R12], [E547] §§05, 08, 10, 12, [E75] §§05, 10, 12 (observations établies uniquement).
10. Consignes proposées pour l'agent (garde-fous de travail, non politique officielle ICDC)
1. Commencer en lecture seule : vérifier pwd, git branch --show-current, git status --short, identifier la version et les fichiers concernés. Lire le code réel plutôt que reconstruire une logique à partir des noms de fonctions.
2. Analyser le ticket/SFD, l'existant, les écarts et les tests avant toute modification. Réutiliser les mécanismes existants ; limiter le diff au périmètre validé ; signaler les ambiguïtés plutôt qu'inventer des règles.
3. Pour chaque lot : expliquer les changements, les fichiers touchés, les risques et les tests ; après autorisation, développer et exécuter uniquement les tests locaux autorisés, puis fournir le git diff et les résultats réellement obtenus. Ne pas présenter une analyse ou un test non exécuté comme validé.
4. Ne pas modifier le framework partagé, l'installation Edge, les configurations hors ticket ou des changements de schéma sans décision explicite. Aucun CREATE/LOAD, job Spark/YARN, écriture Hive/HDFS, modification Control-M, livraison, commit/push/MR ou opération Git destructive sans autorisation explicite et habilitation appropriée. Les opérations potentiellement destructives sur l'historique (overwrite, DROP, purge) requièrent une vigilance particulière.
5. Ne pas collecter ni reproduire de secrets, tokens, keytabs, valeurs de configuration sensibles ou données métiers individuelles. Rester dans les outils et espaces autorisés par ICDC.
6. Conserver les documents d'assistance hors Git : ~/contexte_ia/. Le contexte permanent contient les invariants et la carte technique ; chaque ticket a sa SFD/contexte et sa passation. Vérifier git status pour éviter tout ajout accidentel.
7. En cas de divergence entre ce socle et le code, distinguer : changement de version, différence de périmètre, prescription documentaire vs implémentation. Présenter les preuves et faire arbitrer avant de modifier une règle de travail.
