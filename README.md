Bonjour,

Cette DTI à TRAITER dans la chaine Serveurs : PROD (dbenprodz51005)

==> SUR DF6 (bigdata-datahub_finance-df6) :
================================================

1- Livraison du package DF6 en PROD :

Livrer la version [VERSION_PROD_A_CONFIRMER] validée pour la mise en production.

Chemin du package :
[CHEMIN_PACKAGE_A_CONFIRMER]


================================================

2- Initialisation des nouveaux objets RAW VAULT :

Lancer les shell mais ne lance pas les LOAD en parallèle s'il te plaît, car plusieurs alimentations écrivent dans le HUB commun "Flux Financiers".

SOUS LE SHELL : XDDF6AJR0_RAW_VAULT.KSH

------ RESULTAT DE CESSION ------

RESULTAT DE CESSION QUOTIDIEN :

./XDDF6AJR0_RAW_VAULT.KSH -d [DATE_INIT_PROD] -t create -c raw -b resultat_cession_quot true

./XDDF6AJR0_RAW_VAULT.KSH -d [DATE_INIT_PROD] -t load -c raw -b resultat_cession_quot true


RESULTAT DE CESSION MENSUEL :

./XDDF6AJR0_RAW_VAULT.KSH -d [DATE_INIT_PROD] -t create -c raw -b resultat_cession_mens true

./XDDF6AJR0_RAW_VAULT.KSH -d [DATE_INIT_PROD] -t load -c raw -b resultat_cession_mens true


------ RESULTAT DE CESSION FIFO ------

./XDDF6AJR0_RAW_VAULT.KSH -d [DATE_INIT_PROD] -t create -c raw -b resultat_cession_fifo_quot true

./XDDF6AJR0_RAW_VAULT.KSH -d [DATE_INIT_PROD] -t load -c raw -b resultat_cession_fifo_quot true


------ PRODUITS FI YTD DOPE ------

PRODUITS FI YTD DOPE QUOTIDIEN :

./XDDF6AJR0_RAW_VAULT.KSH -d [DATE_INIT_PROD] -t create -c raw -b produits_fi_ytd_dope_quot true

./XDDF6AJR0_RAW_VAULT.KSH -d [DATE_INIT_PROD] -t load -c raw -b produits_fi_ytd_dope_quot true


PRODUITS FI YTD DOPE MENSUEL :

./XDDF6AJR0_RAW_VAULT.KSH -d [DATE_INIT_PROD] -t create -c raw -b produits_fi_ytd_dope_mens true

./XDDF6AJR0_RAW_VAULT.KSH -d [DATE_INIT_PROD] -t load -c raw -b produits_fi_ytd_dope_mens true


================================================

3- Création des boîtes CTRLM :

------ RESULTAT DE CESSION ------

* 1 ère BOITE CTRLM : XDDF6AJR25_RESULTAT_CESSION_QUOT (cf. Dossier CTRLM DF6 page : 58) SOUS LE SHELL XDDF6AJR0_RAW_VAULT.KSH

PARM 1 : -d date_ctrlm
PARM 2 : -t load
PARM 3 : -c raw
PARM 4 : -b resultat_cession_quot
PARM 5 : false

- Ajout de condition de déclenchement : XDSI3AJL21_RESCESEOD


* 2 ème BOITE CTRLM : XDDF6AJR25_RESULTAT_CESSION_INTRA (cf. Dossier CTRLM DF6 page : 59) SOUS LE SHELL XDDF6AJR0_RAW_VAULT.KSH

PARM 1 : -d date_ctrlm
PARM 2 : -t load
PARM 3 : -c raw
PARM 4 : -b resultat_cession_quot
PARM 5 : false

- Ajout de condition de déclenchement : XDSI3AJL21RESCES_INTRA


* 3 ème BOITE CTRLM : XDDF6AJR25_RESULTAT_CESSION_MENS (cf. Dossier CTRLM DF6 page : 60) SOUS LE SHELL XDDF6AJR0_RAW_VAULT.KSH

PARM 1 : -d date_ctrlm
PARM 2 : -t load
PARM 3 : -c raw
PARM 4 : -b resultat_cession_mens
PARM 5 : false

- Ajout de condition de déclenchement : XDSI3AJL22_RESCESEOM


------ RESULTAT DE CESSION FIFO ------

* 4 ème BOITE CTRLM : XDDF6AJR26_RESULTAT_CESSION_FIFO_INTRA (cf. Dossier CTRLM DF6 page : 61) SOUS LE SHELL XDDF6AJR0_RAW_VAULT.KSH

PARM 1 : -d date_ctrlm
PARM 2 : -t load
PARM 3 : -c raw
PARM 4 : -b resultat_cession_fifo_quot
PARM 5 : false

- Ajout de condition de déclenchement : XDSI3AJL23_RESCESFIFO_INTRA


------ PRODUITS FI YTD DOPE ------

* 5 ème BOITE CTRLM : XDDF6AJR27_PRODUITS_FI_YTD_DOPE_QUOT (cf. Dossier CTRLM DF6 page : 62) SOUS LE SHELL XDDF6AJR0_RAW_VAULT.KSH

PARM 1 : -d date_ctrlm
PARM 2 : -t load
PARM 3 : -c raw
PARM 4 : -b produits_fi_ytd_dope_quot
PARM 5 : false

- Ajout de condition de déclenchement : XDSI3AJL24_PRDFINYTDQUOT


* 6 ème BOITE CTRLM : XDDF6AJR27_PRODUITS_FI_YTD_DOPE_MENS (cf. Dossier CTRLM DF6 page : 63) SOUS LE SHELL XDDF6AJR0_RAW_VAULT.KSH

PARM 1 : -d date_ctrlm
PARM 2 : -t load
PARM 3 : -c raw
PARM 4 : -b produits_fi_ytd_dope_mens
PARM 5 : false

- Ajout de condition de déclenchement : XDSI3AJL25_PRDFINYTDMENS


ATTENTION !!!

Ces 6 jobs ne doivent jamais tourner en parallèle entre eux, ni avec les autres traitements Raw Vault qui alimentent le HUB commun "Flux Financiers" (DIVIDENDES, ECHEANCIERS et FLUX PASSES).


================================================

4- Monter au plan les 6 boîtes CTRLM après création et vérification.


Documents de référence :

- Dossier d'exploitation Control-M DF6 mis à jour.
- Schéma Control-M DF6 mis à jour.
