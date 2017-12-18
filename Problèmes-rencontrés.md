# Serveur

Durant le déploiement notamment, plusieurs problèmes ont été rencontrés dont un en particulier en rapport avec l'envoi des informations via *https*. 

La commande appelée par le `Guest` ne marche pas si on est en production `APP_ENV` contenu dans le fichier `.env`: 
* [Stackoverflow](https://stackoverflow.com/questions/29727510/laravel-php-artisan-dbseed-doesnt-work)