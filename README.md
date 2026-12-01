# Dashboard Raw Vault Audit — Lot D0 : Fiabilisation du lancement KSH

Nous commençons le lot D0 du chantier d'évolution du dashboard Streamlit, situé dans `src/Tools/dashboard/`.

**Objectif : sécuriser le lancement des audits depuis Streamlit, empêcher les doubles exécutions et permettre à l'utilisateur de suivre le traitement lancé.**

## 1. Protection contre les doubles lancements

Actuellement, `run_audit_job()` utilise `subprocess.Popen` sans verrou ni détection d'exécution active.

Implémente une protection fiable contre les lancements concurrents :

- Empêcher deux sessions Streamlit de déclencher simultanément le même objet dans le même environnement.
- Tenir compte des lancements `-b all`, incompatibles avec un lancement individuel dans le même environnement.
- Ne pas considérer `st.session_state` comme un verrou global.
- Éviter les verrous permanents après une erreur, un crash ou la fin du processus.
- Prévoir le cas d'un traitement lancé directement hors du dashboard : si sa détection fiable est impossible, documenter explicitement cette limite.

Privilégie une solution simple, adaptée au serveur actuel, sans infrastructure supplémentaire.

## 2. Détection et suivi d'exécution

Après le lancement :

- Afficher clairement l'état du traitement : lancement, en cours, terminé avec succès ou en échec.
- Afficher l'objet, l'environnement, la date de traitement, l'heure de lancement et, lorsque disponible, l'identifiant du processus.
- Retrouver et afficher le `run_id` correspondant dans `audit_run`, uniquement lorsque l'association est fiable.
- Ne pas confondre le code retour du KSH avec le statut fonctionnel des contrôles : un traitement peut réussir techniquement et produire des contrôles KO.
- Permettre de retrouver un traitement actif après rafraîchissement de la page ou ouverture d'une autre session.

Le suivi doit rester opérationnel sans bloquer l'interface Streamlit pendant toute la durée du KSH.

## 3. Comportement de l'interface

- Désactiver le bouton de lancement lorsqu'un traitement incompatible est déjà actif.
- Afficher un message explicite indiquant le traitement en cours.
- Permettre le rafraîchissement manuel de son état.
- Après terminaison, permettre de consulter les résultats disponibles dans les tables d'audit.
- Prévoir des messages compréhensibles si le lancement échoue ou si l'état du traitement ne peut pas être déterminé.

Évite les changements visuels importants : conserve l'organisation actuelle du dashboard.

## 4. Robustesse et sécurité

Vérifie et sécurise les mécanismes existants :

- Construction de la commande KSH sans `shell=True`.
- Validation des paramètres provenant de l'interface.
- Gestion du processus et des codes retour.
- Gestion des erreurs de lancement.
- Gestion des fichiers de suivi/verrouillage et de leur nettoyage.
- Absence d'informations sensibles dans les messages affichés.

Attention aux processus fils : ne considère pas le KSH terminé uniquement parce qu'une session Streamlit a été fermée.

Ne modifie pas les paramètres fonctionnels transmis au KSH.

## 5. Contraintes

- Modifications limitées au dashboard et à ses tests.
- Ne modifie pas le KSH, le moteur `raw_vault_tests`, les configurations Spark ni les tables Hive.
- Pas de nouvelle dépendance lourde ou de service externe.
- Pas de refactorisation générale de `app.py`.
- Préserve les fonctionnalités existantes de consultation, filtres, diagnostics et rafraîchissement.
- Aucun lancement réel de KSH, YARN ou Hive.
- Aucun commit, push ou déploiement.

## 6. Tests

Ajoute des tests ciblés avec des processus simulés pour vérifier :

1. Lancement autorisé lorsqu'aucun traitement incompatible n'est actif.
2. Refus du double lancement du même objet.
3. Conflit entre `all` et les lancements individuels.
4. Lancement simultané de deux objets différents, si autorisé par la stratégie retenue.
5. Nettoyage et récupération après terminaison, échec ou processus disparu.
6. Visibilité de l'exécution entre deux sessions Streamlit.
7. Gestion des états SUCCEEDED/FAILED côté processus, indépendamment des statuts OK/KO des contrôles.
8. Association fiable du `run_id`, sans attribuer arbitrairement un ancien run au lancement courant.

Exécute ensuite la suite complète des tests du dashboard.

## 7. Bilan attendu

Présente :

- Les fichiers et fonctions modifiés.
- Le mécanisme de verrouillage choisi et sa portée exacte.
- Les règles de concurrence appliquées.
- Le fonctionnement du suivi des processus.
- La méthode d'association du `run_id`.
- Les limites connues, notamment pour les traitements externes au dashboard.
- Les tests exécutés et leurs résultats.

**Important :** si la sécurité du verrouillage ou l'association du `run_id` ne peuvent pas être garanties dans l'architecture actuelle, ne crée pas une fausse garantie. Implémente le comportement fiable possible et documente les limites restantes.

Objectif final : disposer d'un lancement KSH fiable et traçable depuis Streamlit, prêt pour une validation manuelle en DEV, sans régression sur les fonctionnalités existantes.
