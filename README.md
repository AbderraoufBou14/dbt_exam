Nous reprenons le chantier d'optimisation du moteur Raw Vault. Le problème de régression précédent a été corrigé.

La revue statique de la phase 1 est terminée. Je souhaite maintenant finaliser cette phase en établissant des mesures de performance de référence.

À partir des logs KSH, YARN/Spark et traces d'exécution déjà disponibles :

1. Identifie les exécutions réussies exploitables, notamment `instrument`, `position_mens`, `couru` et les autres objets du dernier lancement `all`.
2. Relève les durées réelles par objet et, si disponibles, les jobs/stages Spark, lectures HDFS, shuffles, spills et ressources utilisées.
3. Distingue clairement les métriques effectivement mesurées des estimations et informations indisponibles.
4. Identifie les objets les plus coûteux et les opérations probablement responsables.
5. Confronte ces observations aux pistes d'optimisation O1 à O6 du rapport précédent.
6. Propose un classement actualisé des trois premières optimisations à implémenter, avec justification et risques.

Ne relance aucun traitement KSH/YARN/Hive. Ne modifie ni le code, ni les configurations Spark, ni les tables d'audit.

Si les logs existants sont insuffisants, indique précisément quelles mesures minimales il faudra récupérer sur une prochaine exécution, sans proposer immédiatement de modifier le KSH.

Aucun commit, push ou déploiement.

Je veux un bilan technique ciblé sur les mesures et la prise de décision, pas une nouvelle analyse générale du code.
