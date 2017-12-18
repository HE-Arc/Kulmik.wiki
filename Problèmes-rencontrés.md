# Serveur

Durant le déploiement notamment, plusieurs problèmes ont été rencontrés dont un en particulier en rapport avec l'envoie des informations via *https*. Après avoir passé plusieurs heures sur le problème, il n'a pas été possible de mettre la main sur ce qui empêche le seed de s'appeler depuis le `GuestController` afin de peupler la base de données avec le frigo d'exemple alors que tout fonctionne correctement dans la version locale.
Dans une version antérieure qui a été déployée sur le serveur, hormis l'utilisateur guest créé à la volée qui permet de tester l'application, il n'y avait pas de problèmes avec la base de données. On soupçonne que l'envoie de données ne se fait pas notamment à cause du https.

La présentation se fera depuis la version locale pour limiter les dégâts.