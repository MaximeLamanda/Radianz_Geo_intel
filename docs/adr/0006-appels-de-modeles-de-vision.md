# Appels de modèles de vision : panneaux en lot et à la demande, végétation par CoSIA

**Statut** : accepté le 4 décembre 2026. Précise l'entité Détection du [modèle commun](../donnees/modele.md) et remplace la classe `canopy` et l'attribut `has_canopy`. Détail dans [detection.md](../donnees/detection.md).

Le 2 décembre, on a décidé d'utiliser le modèle YOLO de Radianz sur la BD ORTHO, dans un second temps. Il restait à dire ce qu'on détecte, sur quelle entité, à quel moment, et ce que la détection écrit.

## Décision

- **On détecte les panneaux solaires, en toiture et sur parking.** Sur un parking, on ne détecte que des panneaux : une ombrière est un parking couvert de panneaux, pas une classe à part. On ne détecte ni le contour des parkings ni les arbres.
- **La végétation vient de CoSIA**, la couverture du sol produite par l'IGN, et non d'un modèle Radianz. Elle est croisée avec les parcelles : `vegetation_area`, `woody_area`, `impervious_area`.
- **La détection tourne en lot et à la demande.** En lot, par département, sur les toitures et parkings au-dessus des seuils de l'index solaire ; à la demande, via un 7e outil MCP `détecter`, pour les autres objets ou pour rafraîchir sur une image plus récente. Le résultat d'une demande est écrit dans le modèle commun.
- **La toiture et le parking portent trois faits** : `existing_pv` (`yes`, `no`, `unknown`), `pv_area` (m²) et `pv_coverage` (part couverte). La puissance existante est un critère, calculé par le cas d'usage solaire.
- **La Détection garde ses polygones, labels, confiance et la référence de l'image**, pour que `détecter` et `fiche` renvoient l'image annotée, générée à la demande.
- **Chaque source de panneaux reste un fait séparé** (OpenPVMapper, détection, registres). L'index solaire retient une valeur par une règle de concordance : `high` si les sources concordent, `medium` avec une seule source, `to_check` si elles se contredisent.

## Alternatives écartées

- **Détection seulement en lot** : impossible de couvrir les petits objets sans calculer sur des millions de toitures.
- **Détection seulement à la demande** : pas de tri de masse sur « sans panneaux ».
- **Un simple oui/non** : une toiture à moitié équipée serait classée « équipée ».
- **Notre propre modèle de végétation** : à entraîner et maintenir, alors que CoSIA existe en licence ouverte.
- **La détection gagne sur les autres sources** : on perdrait l'information d'un désaccord.
- **Détection lancée automatiquement par `fiche`** : on préfère un outil explicite, que l'agent appelle quand il en a besoin.

## Conséquences

- Le serveur MCP passe à sept outils ([mcp.md](../mcp.md)).
- L'[ADR-0004](0004-parkings-openstreetmap-couche-separee.md) mentionnait des parkings repérés par la détection : ce n'est plus prévu, les contours viennent d'OSM seul.
- Le service de détection à la demande a besoin d'une machine avec GPU, ou d'un service externe : le VPS n'en a pas.
