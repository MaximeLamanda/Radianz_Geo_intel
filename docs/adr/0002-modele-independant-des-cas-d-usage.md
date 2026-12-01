# Un modèle commun indépendant des cas d'usage, où le site est un rôle

**Statut** : accepté le 1er décembre 2026.

Le solaire n'est que le premier cas d'usage. Le développement foncier, puis peut-être le stockage par batteries, les bornes de recharge ou les data centers, doivent pouvoir s'appuyer sur les mêmes données.

Le [modèle commun](../donnees/modele.md) décrit donc le territoire sans référence à un métier : parcelles, bâtiments, toitures, parkings, organisations, droits, réseaux, zones réglementaires. Il ne contient aucun concept propre au solaire.

Chaque cas d'usage déclare :
- quels objets peuvent être des **sites**, c'est-à-dire ce qu'une recherche renvoie et classe : toitures et parkings pour le solaire ; parcelles et unités foncières pour le développement foncier ;
- les **critères** qu'il calcule à partir des faits du modèle commun : puissance installable pour le solaire, surface libre ou zonage pour le foncier ;
- son propre **index de recherche**, avec une ligne par site.

Un critère utile à plusieurs cas d'usage, comme la distance au poste électrique, est calculé une seule fois et partagé.

**Alternative écartée** : faire du site solaire (une toiture ou un parking) l'entité centrale du modèle. C'était plus simple pour le premier marché, mais il aurait fallu refondre le modèle pour le développement foncier, dont l'unité est la parcelle.
