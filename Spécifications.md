# Objectifs principaux

## Gestion de la liste

### Entrée de l'aliment dans une table :
1. __Contenant__: frigo, congélateur, placard, custom
2. __Type__ : fruits-légumes, laitages, viandes-oeufs-poissons-alternatives, féculents, produits sucrés, matière grasse, boisson
3. __Poids__ : gramme ou kilo (optionnel), si boisson : litre 
4. __Quantité__ : unité
5. __Date d'achat__
6. __Date de péremption__ (optionnel)

### Gestion des aliments
1. __Création__
2. __Modification__ : sauf les dates
3. __Suppression__ : un à un, toute la liste (avec un message de confirmation)

## Alertes 
### Code couleurs
1. __Blanc__ : rien à signaler
2. __Jaune__ : date de péremption proche (~ 3-4 jours avant)
3. __Rouge__ : date de péremption dépassé (jour même - ad eternam)

### Wishlist _(objectif semi-secondaire)_
1. _"Pensez à racheter des œufs, il n'en reste plus qu'un."_
2. _"[insert random name] pense à acheter du pain."_

## Login 
Ne devient réellement nécessaire que si plusieurs personnes utilisent l'application (utile pour le point 2 de la wishlist).

# Objectifs secondaires

## Recettes
1. Proposer des recettes selon les aliments disponibles
2. Met en avant les recettes qui contiennent des aliments proches de la date de péremption
3. Sauvegarde de recettes (cette option doit évidemment être modifiable)
