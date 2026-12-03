DF6DFM-576 — BV Flux Financiers V2
Date de préparation : 03/12/2026. Document de cadrage fonctionnel et technique pour le développement sur DF6. À utiliser avec ~/contexte_ia/CONTEXTE_DF6.md et la SFD Excel originale. Ne constitue pas un mapping exhaustif ni une autorisation d'exécution.
1. Objectif et périmètre
- Ticket Godzilla DF6DFM-576 : « Exposition layer - Business View : Flux Financiers (v2 - Resultat Cession Pfi) » ; état observé 21_DEV ; LUP visée 20/01/2027.
- Branche de travail observée : feature/DF6DFM-576-bv-flux-financiers-v2 ; vérifier la branche et le working tree avant toute action.
- Faire évoluer la BV existante bv_flux_financiers (Business View dans Godzilla, BUSINESS VAULT dans la SFD), sans créer une seconde BV indépendante par défaut.
- V1 (DF6DFM-538) : union Flux passés, Échéanciers, Dividendes YTD.
- V2 : conserver les trois périmètres V1 et ajouter Résultat Cession, Résultat Cession FIFO et Produits FI YTD DOPE. Corriger aussi les points reportés de la V1.
- Le Raw Vault est l'amont de la BV ; les tables LAC ci-dessous donnent le lineage, pas une instruction de les lire directement dans la BV. Les travaux 547 constituent un précédent sur le Raw Vault des nouveaux flux ; vérifier leur disponibilité/version dans l'environnement de travail.
2. Sources et cible
Cible SFD : BV_FLUX_FINANCIERS (nom physique Python/Hive bv_flux_financiers). Base d'exposition DEV observée : db_dev_df6. Raw Vault : db_dev_df6_brute. Résoudre les noms via les paramètres effectifs, pas en dur dans le traitement.
Périmètre	Fréquence	Source LAC SI3 indiquée dans la SFD	MAS Raw Vault
Flux passés	QUOT	lac_pvo_pdt_fi_flux_passes_eod_delta	mrv_flux_passes_quot
Flux passés	MENS	lac_pvo_pdt_fi_flux_passes_eom_delta	mrv_flux_passes_mens
Échéanciers	QUOT	lac_pvo_echeanciers_quot_delta	mrv_echeanciers_quot
Échéanciers	MENS	lac_pvo_echeanciers_mens_delta	mrv_echeanciers_mens
Dividendes	QUOT	lac_dividendes_ytd_delta	mrv_dividendes_ytd_quot
Dividendes	MENS	lac_dividendes_ytd_mensuel_delta	mrv_dividendes_ytd_mens
Résultat Cession	QUOT	lac_pvo_pdt_fi_resultat_cession_eod_delta	mrv_resultat_cession_quot (visible dans SFD)
Résultat Cession	MENS	lac_pvo_pdt_fi_resultat_cession_eom_delta	nom exact à vérifier dans JSON Raw Vault
Cession FIFO	QUOT	lac_pvo_pdt_fi_resultat_cession_fifo_eod_delta	mrv_resultat_cession_fifo_quot (nom observé dans les contrôles du RV)
Produits FI YTD DOPE	QUOT	lac_pvo_produits_fi_ytd_dope_quot_delta	nom exact à vérifier dans JSON Raw Vault
Produits FI YTD DOPE	MENS	lac_pvo_produits_fi_ytd_dope_mens_delta	nom exact à vérifier dans JSON Raw Vault


HUB commun indiqué : hrv_flux_financiers. Vérifier les HK et la jointure HUB/MAS dans le code et les JSON. La SFD ne liste qu'une source QUOT pour FIFO : ne pas inventer une source MENS ni exiger artificiellement une paire. Rechercher les cinq MAS associés aux trois nouveaux périmètres dans les métadonnées réellement disponibles.

Enrichissement : bv_portefeuille_consolide (voir règle R4).
3. Règles de gestion confirmées
R1 — Union de six périmètres
Union des trois périmètres V1 et des trois nouveaux périmètres. Chaque périmètre doit être projeté dans le schéma commun défini par la SFD. Le mapping source/cible, les transformations et les champs non alimentés doivent suivre la SFD, pas être devinés par similarité de noms. Les lignes magenta du mapping correspondent notamment aux nouveaux périmètres : elles ne représentent pas nécessairement de nouvelles colonnes physiques.
R2 — Filtre Date Valeur (seulement les trois périmètres V1)
Périmètre	Condition de conservation
Flux passés	date_valeur < date_valorisation
Dividendes	date_valeur < date_valorisation
Échéanciers	date_valeur >= date_valorisation


But : éviter les doublons fonctionnels d'un flux pouvant apparaître dans les flux passés et les échéanciers, ou dans les dividendes et les échéanciers. La borne égale appartient aux échéanciers. Ne pas étendre cette règle aux trois nouveaux périmètres : la feuille « Modalités et fréquence » limite explicitement le filtre aux trois anciens.

Exemple SFD : valorisation 26/10/2026 ; flux passés et dividendes jusqu'au 25/10/2026, échéanciers à partir du 26/10/2026. La date de valeur est la date de paiement du flux ; elle ne doit pas être confondue avec la date de valorisation, le timestamp d'extraction ou le ldts.
R3 — Priorité MENS sur QUOT
La SFD demande la priorisation des données MENS sur QUOT. La V1 observée dispose de fonctions last_image_by_date et prioritize_monthly : la première sélectionne les lignes de la dernière extraction pour chaque date de valorisation ; la seconde retient la population MENS lorsqu'elle existe pour la date et QUOT sinon (à confirmer dans le code courant). Il s'agit de la population de la date, non d'une sélection arbitraire d'une seule ligne. Vérifier la feuille SFD « traitmt priorité quot mens » intégrale avant de fixer les cas limites pour la V2. Cas FIFO uniquement QUOT : conserver sa population selon les règles confirmées, ne pas inventer de MENS.
R4 — Enrichissement code_direction
Source : bv_portefeuille_consolide.closing_entity (ancien champ direction remplacé, explicitement barré dans les modalités de la SFD).

Clé de rapprochement : bv_flux_financiers.id_portefeuille = bv_portefeuille_consolide.code_portefeuille.

Applicable au schéma commun de la BV. Vérifier dans le code et les spécifications la cardinalité, les modalités temporelles et le type de jointure. Ne pas introduire de duplication des flux à cause du référentiel ; ne pas éliminer automatiquement un portefeuille non rapproché en dehors du filtre DOPE sans règle validée.
R5 — NULL vers chaîne vide pour tous les String
Remplacer les NULL par "" sur l'ensemble des colonnes de type String exposées par la BV. Harmonisation des valeurs absentes pour le reporting et les rapprochements. Ne pas remplacer les NULL des Date, Timestamp ou Double par des chaînes vides ; ne pas convertir systématiquement la chaîne littérale "NULL" ou les espaces sans règle spécifique. Le helper replace_null_string_columns existe dans le code commun historique ; vérifier son contrat actuel et le réutiliser s'il convient. La normalisation doit couvrir les colonnes ajoutées par enrichissement et celles non alimentées par certains périmètres.
R6 — Date d'encaissement et formats
Ajustement reporté par la MOA : date_encaissement reçu au format jj/mm/aa ; normaliser vers jj/mm/aaaa avant le traitement générique ToDate. La SFD décrit la coexistence des formats JJ/MM/AA et JJ/MM/AAAA et la restitution en Date AAAA-MM-JJ. Une date non renseignée représentée par un placeholder doit être NULL. Vérifier les champs exacts concernés dans le mapping original et la convention de siècle pour les années à deux chiffres ; ne pas inventer cette convention. Préserver les conversions existantes des dates et timestamps non concernés.

Autre règle visible dans le mapping : les valeurs numériques reçues sans partie entière, par ex. ,002, doivent être normalisées en 0,002 avant conversion. Vérifier les champs concernés ; le helper as_double de la V1 contient une normalisation du séparateur décimal. Ne pas supposer que toutes les nouvelles colonnes financières suivent une formule identique.
R7 — Règles propres à Produits FI YTD DOPE
1. Ne pas exposer les colonnes relatives aux dividendes provenant de ce périmètre. Cela ne supprime pas le périmètre Dividendes YTD de la V1 ni ses champs communs.
2. Filtrer sur CE_DFFE. Jointure mrv_produit_fi_ytd_dope.idptf = bv_portefeuille_consolide.code_portefeuille (nom logique du MAS tel que présenté dans la feuille, vérifier les noms physiques QUOT/MENS), puis bv_portefeuille_consolide.closing_entity = 'CE_DFFE'.
3. Exclure les PMVR non valorisés : rejeter une ligne si les quatre champs sont chacun simultanément à 0, NULL ou chaîne vide (y compris les combinaisons mixtes). Les noms lisibles dans la feuille sont plus_value_real_dev, plus_values_real_ctv, moins_values_real_dev, moins_values_real_ctv ; vérifier l'orthographe exacte singulier/pluriel dans la SFD et le schéma source avant codage. Retenir la ligne si au moins un des quatre champs est valorisé. Utiliser une logique explicite pour les NULL ; ne pas utiliser une simple somme des quatre montants (des montants non nuls peuvent se compenser). Ne pas appliquer ce filtre aux autres périmètres.
R8 — Historisation et alimentation
Exigence SFD : BV en mode historisé (INIT à prévoir), upsert quotidien des données relatives aux dates de valorisation traitées, selon la règle QUOT/MENS. L'algorithme technique n'est pas prescrit par le seul terme upsert. Il faut établir le grain de remplacement, la population recalculée, le partitionnement, le mode d'écriture réel et la préservation des dates non traitées. Le overwrite du lanceur générique n'est pas à lui seul une preuve de conformité ni de défaut. Ne pas relancer CREATE sur une cible historisée sans analyse : risque de perte de données (écriture overwrite et propriété external.table.purge observées dans le mécanisme générique).
R9 — Fréquence et dépendances
SFD V2 : alimentation quotidienne le matin, après RV Flux passés OK, RV Échéanciers OK, RV Résultat Cession OK, RV Cession FIFO OK, RV YTD DOPE OK. La condition RV Dividendes OK est barrée dans les modalités V2 : faire confirmer le dossier Control-M et la politique de fraîcheur des dividendes. Cela ne supprime pas les dividendes du contenu de la BV. Le commentaire V1 du 30/11/2026 indiquait un lancement le matin avec conditions Flux Passés et Échéanciers EOD. Ne pas confondre cette configuration V1 avec la cible V2.
4. Précédent V1 — ce qui doit être préservé
Ticket DF6DFM-538 : objectif union Flux passés, Dividendes et Échéanciers, historisation, filtre Date Valeur, priorité MENS/QUOT et enrichissement portefeuille. LUP V1 visée 16/12/2026.
- 05/11/2026 : règle validée MOA pour id_instrument des échéanciers : si plcotationmx est NULL ou vide, utiliser idvaleur, sinon concaténer idvaleur, _, plcotationmx. Le code V1 visible traite NULL SQL et chaîne vide ; vérifier si la chaîne littérale NULL est attendue avant toute extension.
- 16/11/2026 : livraison REC annoncée, tests unitaires réalisés, fiche de test disponible, GO recette MOA.
- 26/11/2026 : validation MOA en REC de la structure (exhaustivité, libellés, formats, ordre), complétude, cohérence sur la valorisation du 31/12/2025 (361 883 lignes). Validation globale INIT ; ordonnancement et delta à valider en PREX. GO PREX. Ce volume est une preuve historique ponctuelle, pas une cible de volumétrie universelle en V2.
- Ajustements explicitement reportés en V2 : NULL → vide pour String, code_direction depuis closing_entity, correction date_encaissement.
- 03/12/2026 : PV de recette V1 annoncé joint au ticket. Ne pas confondre validation REC avec mise en production.
5. Repères du code V1 (à réexaminer sur la branche courante)
Fichier	Responsabilité observée
src/exposition/load/code/bv_flux_financiers.py	Traitement métier principal ; mapping SOURCE_COLUMNS, calculated_columns, project_perimeter, load_image, load_perimeter, alim_bv_flux_financiers
parm/exposition/bv_flux_financiers/bv_flux_financiers.json	Schéma cible schema_cols, noms, types, descriptions ; vérifier partitionnement réel
src/exposition/create/main.py	CREATE générique, BUILD_BV_MAPPING, création via schéma JSON
src/exposition/load/main.py	BUILD_BV_MAPPING, appel de la fonction d'alimentation, mode overwrite observé pour cette BV, écriture HDFS/Parquet, gestion métadonnées Hive/Impala
src/commons/settings.py	Paramètres, nom cible dest_tables_bv_flux_financiers, bases et fichiers de métadonnées
src/commons/utils.py	as_date, as_double, as_timestamp, last_image_by_date, prioritize_monthly, replace_null_string_columns (présence historique à vérifier)
test/test_exposition/test_bv_flux_financiers.py	Tests de dernière extraction, priorité MENS/QUOT, projection et calculs
test/resources/test_df6.conf	Configuration de tests


Le code V1 montre SOURCE_COLUMNS avec flux_passes, echeanciers, dividendes_ytd ; dictionnaires orientés cible → source, par exemple id_portefeuille: idptf pour flux passés/échéanciers, id_portefeuille: portefeuille pour dividendes. project_perimeter utilise le schéma cible, les mappings et les expressions calculées. code_direction est omis à ce stade dans le test de projection échéanciers (enrichissement ailleurs à localiser). Ne pas recopier le code depuis des captures : consulter le fichier réel.

Repères historiques : branche V1 feature/DF6DFM-538-bv-flux-financiers ; commits observés cb2ee859 (développement initial) et 785a6bbd (refactoring des helpers, renommage rsrc cible en source_data, adaptation de id_instrument). Vérifier leur présence dans l'historique courant sans changer de branche.
6. Schéma V2 et limites du mapping disponible
La SFD originale « Data Hub FDM - BV Flux Financiers v2 » contient les onglets Versionning, Modalités et fréquence, BV_FLUX_FINANCIERS, traitment NULL VIDE, traitmt filtre prd_fi_ytd_dope, traitmt filtre Date Valeur, BVTE_check, Volumetrie_check, traitmt priorité quot mens (orthographe selon onglets visibles).

Quelques repères cibles observés : code_direction String ordre 1, date_valorisation Date ordre 2, id_portefeuille String ordre 3, code_valeur ordre 4, id_contrat ordre 5, id_contrat_origine ordre 6, sens_contrat ordre 7, num_trade ordre 8, reference_grappage ordre 9 ; date_traitement Timestamp ordre 40, date_valeur Date ordre 41. Ces repères ne constituent pas le schéma complet. La couleur d'une ligne, une correspondance de noms ou le schéma V1 ne suffit pas à définir le mapping V2.

Précondition avant implémentation des trois nouveaux périmètres : obtenir la feuille de mapping V2 complète (idéalement Excel ou export des colonnes utiles, via un canal autorisé), avec source Raw Vault, champ source, règle de transformation, colonne cible, type et ordre, pour chaque périmètre. Obtenir aussi les onglets de priorité et de contrôles non couverts intégralement par les captures. Les noms exacts et le mapping des nouveaux MAS restent à valider. Ne pas inventer de correspondance métier.
7. Analyse technique attendue avant modification
1. Vérifier branche/commit et modifications préexistantes ; confirmer si la branche contient la V1 complète.
2. Tracer KSH → CONF/JSON → CREATE/LOAD → fonction métier → écriture physique. Identifier les configurations d'exposition et les helpers utiles, sans lire tout le référentiel permanent.
3. Inventorier les six périmètres et les MAS réels depuis les JSON Raw Vault INIT/récurrent ; contrôler leurs colonnes, HK, BK et discriminants (sans interroger les données à ce stade).
4. Comparer les règles R1–R9 au code courant : implémenté / partiel / absent / impossible à vérifier. Donner des références fichier:ligne ou fonction, et les impacts.
5. Examiner les tests existants, les stratégies de dernière extraction, la priorité MENS/QUOT, le filtre Date Valeur, les conversions, l'enrichissement, l'union et la normalisation des NULL.
6. Établir le comportement historique réel : partitions, écritures, rôle de la date de traitement, INIT et récurrent ; différencier le code de la branche et celui installé. Aucun CREATE/LOAD réel pendant l'analyse.
7. Proposer un plan d'évolution minimal par lots ; séparer les modifications possibles sur règles explicites des modifications bloquées par l'absence de mapping.
8. Critères de tests proposés (non substitutifs à la SFD)
- Non-régression des trois périmètres V1, sauf corrections V2 demandées.
- Date Valeur : J-1, J et J+1 pour chaque ancien périmètre ; pas de bornage indu des nouveaux périmètres.
- Dernière extraction : toutes les lignes du dernier lot par date sont conservées ; les lots plus anciens ne sont pas mélangés.
- Priorité : QUOT seul, MENS seul, coexistence pour même date, dates distinctes, FIFO QUOT uniquement.
- Schéma commun : noms, types, ordre, projections, colonnes non alimentées, traçabilité source ; vérifier les formules du mapping officiel.
- Enrichissement portefeuille : closing_entity, absence de correspondance et cardinalité selon contrat ; absence de multiplication involontaire.
- DOPE : CE_DFFE vs autres directions et portefeuille non rapproché ; quatre PMVR non valorisés sous formes mixtes 0/NULL/vide ; une valeur non nulle ; montants opposés ; pas d'exposition des champs dividendes DOPE.
- String : NULL → chaîne vide y compris après union/enrichissement ; dates et doubles NULL inchangés.
- Dates : formats deux/quatre chiffres, valeurs absentes, formats déjà valides ; politique de siècle confirmée avant assertion.
- Historisation : INIT, relance même date, arrivée de MENS après QUOT, préservation des dates hors périmètre ; scénario à valider selon mode d'écriture réel.
- Validation ultérieure : tests PySpark locaux autorisés, revue git diff, CI, exécution DEV contrôlée, contrôles Hive/Impala par source/date et rapprochement avec SFD, puis recette MOA. Ne pas lancer ces étapes sans accord.
9. Garde-fous et livrable de la première session
Lecture seule du dépôt et des bibliothèques accessibles. Pas de modification, commit, push, changement de branche, CREATE, LOAD, écriture Hive/HDFS, job Spark/KSH ou déploiement. Ne pas lire de secrets ni contourner les permissions. Ne pas créer de fichiers dans le dépôt. Utiliser le référentiel applicatif seulement pour orienter les recherches, pas comme substitut au code et à la SFD. Conserver les changements préexistants.

Livrable initial : bilan de la V1, tableau des écarts V1/V2, preuves techniques, fichiers impactés, questions métier bloquantes, stratégie de tests et proposition de découpage. Attendre la validation humaine avant le développement.
10. Provenance et portée
Sources du cadrage : description Godzilla DF6DFM-576 ; ticket V1 DF6DFM-538 et commentaires datés du 05/11, 16/11, 26/11, 30/11 et 03/12/2026 ; captures des feuilles de la SFD V2 (modalités, mapping partiel, NULL VIDE, DOPE, Date Valeur) ; captures de la V1 et de ses commits ; précédent de contrôle Raw Vault pour le nom du MAS FIFO. Les captures ne donnent pas l'intégralité des mappings, ni des onglets de contrôle ou de priorité. Le fichier Excel original et le code effectif priment sur une transcription partielle. En cas de divergence entre sources, demander arbitrage avant modification.
