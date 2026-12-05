# Outils du serveur MCP

Validé le 2 décembre 2026. Six outils, communs à tous les cas d'usage, un septième ajouté le 4 décembre 2026 ([ADR-0006](adr/0006-appels-de-modeles-de-vision.md)) et un huitième le 5 décembre 2026 ([ADR-0007](adr/0007-donnees-stockees-et-a-la-demande.md)) :

| Outil | Ce que l'agent donne | Ce que Radianz rend |
|---|---|---|
| **rechercher** | un cas d'usage, des critères, une zone | le nombre total de sites, les 50 premiers classés, un lien d'export CSV ou GeoJSON pour la liste complète |
| **fiche** | un site | tout ce qu'on sait du site, avec la source de chaque valeur et le lien vers le règlement du PLU de sa zone |
| **portefeuille** | une organisation | toutes ses unités foncières et tous ses sites |
| **à proximité** | un point ou un site | les postes électriques et les lieux autour |
| **contacts** | une société | ses décideurs avec e-mail et téléphone professionnels, via des fournisseurs externes routés par Treg ; à la demande, jamais en masse, non stockés chez Radianz, coût refacturé à l'appel |
| **enrichir** | un site, une parcelle, ou une liste (le top N d'une recherche) | tout l'enrichissement à la demande, lu dans les services publics au lieu d'être stocké : végétation et sols imperméables (CoSIA), pente et orientation des toitures (LiDAR HD), occupation du sol (OCS GE), capacité d'accueil du poste source (Caparéseau), vie de la société propriétaire (BODACC, RNE). Les faits sont écrits dans le modèle commun et datés, sauf la capacité d'accueil, qui n'est jamais stockée |
| **détecter** | une toiture, un parking, ou une liste de ces objets | les panneaux solaires repérés sur la dernière BD ORTHO (`existing_pv`, `pv_area`, `pv_coverage`) et l'image annotée ; le résultat est écrit dans le modèle commun (voir [detection.md](donnees/detection.md)) |
| **catalogue** | un pays | les critères disponibles dans ce pays, pour que l'agent sache ce qu'il peut demander |

La liste complète d'une recherche passe par l'export : des milliers de sites ne tiennent pas dans la réponse d'un agent.

**Enrichir et détecter.** Les deux outils travaillent à la demande, sur un objet ou une liste, et écrivent leur résultat dans le modèle commun. `enrichir` lit des sources publiques ; `détecter` fait tourner un modèle de Radianz. `fiche` ne lance ni l'un ni l'autre : un fait jamais enrichi y apparaît `unknown`, et l'agent peut appeler `enrichir`. `contacts` reste à part : il est payant et ses résultats ne sont pas stockés.
