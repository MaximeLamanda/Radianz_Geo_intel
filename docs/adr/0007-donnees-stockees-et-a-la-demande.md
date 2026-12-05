# Données stockées et données à la demande ; capacité d'accueil lue sur Caparéseau

**Statut** : accepté le 5 décembre 2026, complété le même jour par l'outil MCP `enrichir`. Tranche le principe 12 du [modèle commun](../donnees/modele.md) (« deux niveaux de service, à trancher ») et revient sur la décision du 2 décembre qui excluait Caparéseau. Détail des sources, des volumes et des points d'accès dans l'[inventaire technique](../donnees/inventaire-technique.md) ; schéma 06 de [schemas.html](../donnees/schemas.html).

L'inventaire du 5 décembre a montré que le téléchargement brut pèse environ 29 Go pour l'Occitanie, dont 12,7 Go pour la seule CoSIA, et que la BD ORTHO et le LiDAR HD ne tiennent sur aucun VPS raisonnable. Les services de la Géoplateforme servent pourtant ces données pour n'importe quelle emprise. Par ailleurs, la capacité d'accueil des postes sources est publiée dans un fichier national léger, mais les mentions légales de Caparéseau demandent l'accord écrit de RTE pour toute réutilisation.

## Décision

- **Deux niveaux de données.**
  - **Stocké** : les critères qui filtrent ou classent dans les requêtes de référence, plus toutes les sources nationales légères (moins de 1 Go compressé pour la zone). Ils sont importés dans la base PostGIS du VPS et servent le tri de masse et la fiche.
  - **À la demande** : le reste est lu sur un objet ou sur le top N d'une recherche (5 à 20 sites), dans les services publics : CoSIA et le MNS LiDAR HD par le service WMS-R de la Géoplateforme, la BD ORTHO pour le YOLO, OCS GE, BODACC, RNE et Treg par API.
- **Un seul outil MCP, `enrichir`, porte tout l'enrichissement à la demande** d'une parcelle ou d'un site : CoSIA, pente et orientation (LiDAR HD), OCS GE, capacité d'accueil, BODACC, RNE. L'agent l'appelle sur un objet ou sur une liste (le top N d'une recherche). **`détecter` reste à part** : il est réservé aux modèles de Radianz ([ADR-0006](0006-appels-de-modeles-de-vision.md)). `contacts` reste aussi à part (payant, non stocké, [ADR-0005](0005-dirigeants-et-contacts.md)).
- **Un résultat lu à la demande est écrit dans le modèle commun comme un fait daté** (`fetched_at`, millésime de la source), comme une détection : la base s'enrichit à mesure qu'elle sert. Exception : la capacité d'accueil (ci-dessous).
- **La capacité d'accueil du poste source est lue à la demande sur Caparéseau, pour la fiche.** Source : le fichier national CSV de Caparéseau (une ligne par poste source, code RTE à 5 caractères ; colonnes `INFO_NA`, `GRD1_CDR`, `RTE_CDR`, `INFO_FAS3R`, `INFO_ESS3R`). Chaîne : commune du site → poste source de la commune (registre national) → code du poste → ligne du fichier. Le fichier est relu avec un cache court en mémoire, **jamais écrit en base ni utilisé comme critère de tri**.
- **Pas de demande à RTE.** Le risque juridique est accepté par Maxime : lire la donnée à la demande reste une réutilisation au sens des mentions légales, qui exigent une « autorisation préalable et écrite ».

## Alternatives écartées

- **Tout stocker** (règle A étendue à toutes les sources) : environ 110 Go pour l'Occitanie, et un VPS plus cher pour une donnée surtout utile sur quelques sites.
- **Ne stocker que les critères de tri** : la fiche dépendrait de trop d'appels externes pour des sources pourtant légères (Géorisques, GPU, DPE).
- **Ne garder que l'index sur le VPS** : il faudrait une seconde machine pour le calcul, alors que la base de l'Occitanie tient sur le VPS.
- **Demander l'accord écrit de RTE puis stocker la capacité comme critère** : recommandé, non retenu pour l'instant.
- **Rester sans capacité** (décision du 2 décembre) : la fiche n'aurait aucun chiffre de capacité.

## Conséquences

- Le serveur MCP passe à huit outils ([mcp.md](../mcp.md)). Un outil par source (`végétation`, `pente`…) a été écarté : l'agent aurait à connaître la liste des sources, alors qu'`enrichir` peut en ajouter sans changer d'interface.

- Pour l'Occitanie, environ 70 Go sur le VPS sans garder le brut, environ 85 Go en le gardant : le KVM 2 actuel (100 Go) suffit pour le pilote ; la RAM (8 Go) reste à surveiller pour les jointures spatiales.
- Le niveau à la demande dépend de la disponibilité et des quotas des services de la Géoplateforme, non vérifiés à ce jour.
- La capacité ne peut pas servir de filtre dans `rechercher` : le critère réseau du tri reste la distance au poste HTA/BT et le poste source de la commune.
- **Points fragiles** : le passage du nom du poste source (registre national) à son code RTE se fait par le nom ; l'adresse du fichier Caparéseau (`/medias/<identifiant>`) est lue dans la page du site et peut changer ; les valeurs de Caparéseau sont indicatives et non engageantes ; aucune licence ouverte ne couvre leur réutilisation.
- Le risque 3 du [cadrage](../cadrage.md) change de nature : la donnée est accessible, la question devient juridique.
