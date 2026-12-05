# Un modèle de données commun à tous les pays, alimenté par un mappage par pays

**Statut** : accepté le 1er décembre 2026.

La France est le pays pilote, mais Radianz doit servir plusieurs pays dont les données diffèrent fortement. Exemples : le propriétaire d'une parcelle est publié en open data en France et au Royaume-Uni, mais pas en Espagne ni en Allemagne ; la capacité du réseau est publiée par poste en Espagne et par zone aux Pays-Bas (voir le [mappage](../donnees/mappage.md)).

On décrit donc une seule fois les entités et leurs attributs : c'est le [modèle commun](../donnees/modele.md). Chaque pays déclare ensuite, attribut par attribut, quelle source le remplit et avec quelle couverture : c'est son mappage. Un critère de recherche n'est proposé dans un pays que si son mappage le couvre. Sinon, la réponse dit que la donnée n'existe pas dans ce pays, au lieu de renvoyer un résultat vide.

**Alternative écartée** : un modèle propre à la France. Il aurait été plus rapide à construire, mais il aurait fallu le refaire pour le deuxième pays, prévu au 1er décembre 2027.
