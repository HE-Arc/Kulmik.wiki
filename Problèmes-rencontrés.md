# Serveur

Durant le déploiement notamment, plusieurs problèmes ont été rencontrés dont un en particulier en rapport avec l'envoi des informations via *https*. 

La commande appelée par le `Guest` ne marche pas si on est en production `APP_ENV` contenu dans le fichier `.env`: 
* [php artisan db:seed doesn't work](https://stackoverflow.com/questions/29727510/laravel-php-artisan-dbseed-doesnt-work)
* [vendor autoload fail](https://stackoverflow.com/questions/28468625/laravel-5-failed-opening-required-bootstrap-vendor-autoload-php)
* [https fails](https://www.nginx.com/resources/wiki/start/topics/examples/likeapache/)