# Cadrage du projet

Document vivant, rempli au fil des séances de cadrage. Chaque décision est datée dans le journal en bas de page.

## Vision

Rassembler les données publiques géographiques de plusieurs pays dans une seule couche de données, interrogeable en masse par des agents IA via un serveur MCP unique, et l'enrichir d'intelligence maison (vision par ordinateur, scores).

Cette couche sert plusieurs cas d'usage avec le même modèle de données : le solaire en toiture et parking d'abord, puis le développement foncier ou d'autres métiers ([ADR-0002](adr/0002-modele-independant-des-cas-d-usage.md)).

## Cas d'usage

Deux cas d'usage sont construits en parallèle sur le même modèle de données (décision du 1er décembre 2026).

### 1. Solaire en toiture et parking (premier marché)

**Cible** : les équipes de prospection solaire qui cherchent des toitures et des parkings d'entreprises à équiper (installateurs et développeurs photovoltaïques).

**Pays** : la France d'abord.

**Requête de référence**, celle que le produit doit savoir traiter en premier :

> « Toutes les toitures de plus de 1 000 m² et les parkings de plus de 1 500 m² sans panneaux, à moins de 5 km d'un poste source qui a de la capacité d'accueil, dont le propriétaire est une société, en Occitanie. Classées par puissance installable. »

Les seuils sont des exemples. Zone pilote : l'Occitanie. **Le critère réseau est à reformuler** : voir les risques 3 et 4.

**Pourquoi ce marché**

1. **Preuve existante** : Radianz a déjà fait de la détection de panneaux et publié sur la prospection solaire B2B. Aucun concurrent étudié ne met en avant de vision par ordinateur (voir le [benchmark](benchmark.md)). Aucune donnée ouverte ne recense les ombrières ; pour les toitures, OpenPVMapper (juillet 2026) donne une première base, à compléter.
2. **Urgence réglementaire** : la loi APER oblige à équiper les parkings existants de plus de 1 500 m², avec des échéances au 1er juillet 2026 et au 1er juillet 2028. Depuis la loi du 26 novembre 2025, des reports sont possibles jusqu'en 2028 et 2030. Les toitures des bâtiments neufs sont aussi visées (40 % en 2026, 50 % en 2027), puis celles des bâtiments existants à partir de 2028. Aucune base officielle ne recense les sites assujettis.
3. **Cadre légal simple en France** : les propriétaires visés sont surtout des sociétés, identifiables avec le fichier des parcelles des personnes morales et Sirene, sans données nominatives sur des personnes physiques.
4. **Transposable à d'autres pays** : toiture, parking, réseau électrique et ensoleillement sont des critères communs à toute l'Europe, et la directive européenne sur la performance énergétique des bâtiments (EPBD, art. 10) crée la même demande partout. Les données, elles, diffèrent d'un pays à l'autre (voir le [mappage](donnees/mappage.md)).
5. **Le tri de masse est le besoin central** : les prospecteurs veulent des listes de centaines de sites, pas une fiche à la fois.

### 2. Développement foncier (construit en parallèle)

**Pourquoi maintenant** : c'est la même logique que le solaire. Les deux reposent sur la parcelle et ses liens ([ADR-0003](adr/0003-parcelle-pivot-et-liens.md)) et partagent le même socle : parcelles, propriétaires, bâtiments, zonages. La page d'accueil de Radianz montre d'ailleurs déjà des terrains à bâtir.

**Limites connues** :
- les propriétaires de terrains sont souvent des particuliers, que Radianz n'identifie pas ;
- Kel Foncier est installé depuis dix ans, avec 30 cartographes et 7 anciens instructeurs de permis ;
- les règles du PLU sont locales et difficiles à rendre comparables.

**Premier client** : le foncier économique. Ce sont les promoteurs, aménageurs et foncières qui cherchent des terrains déjà artificialisés appartenant à des sociétés : friches, zones d'activités vieillissantes, grands parkings, entrepôts sous-utilisés.

**Requête de référence** :

> « Toutes les unités foncières de plus de 5 000 m² appartenant à une société, en zone U ou AU du PLU, bâties à moins de 30 %, hors zone inondable, sans vente ni permis depuis 5 ans, dans la métropole de Toulouse. Classées par surface non bâtie. »

Les seuils sont des exemples. Zone pilote : la métropole de Toulouse.

**Pourquoi ce client** :
1. Le propriétaire est une société : il est identifiable sans données personnelles.
2. La sobriété foncière (objectif ZAN) pousse à réutiliser les terrains déjà artificialisés.
3. Le socle est le même que pour le solaire : grands bâtiments, parkings, sociétés propriétaires.
4. Le zonage suffit pour trier. Pas besoin de lire les règlements des PLU, qui sont l'avantage de Kel Foncier.

### Écartés pour l'instant

- **Développeurs d'agents IA** (le modèle de Mireye) : bon canal de distribution grâce au MCP, mais petits contrats et besoin d'une large couverture avant de payer.
- **Clients de l'agence** : chiffre d'affaires rapide, mais pas un produit.

## Critères de réussite

Pas d'objectifs chiffrés : la priorité est de construire l'outil (décision du 2 décembre 2026). Les seuils fixés le 1er décembre sont abandonnés.

## Moyens

**Serveur** : VPS Hostinger KVM 2 à Düsseldorf (2 vCPU, 8 Go de RAM, 100 Go de disque, Ubuntu 24.04 avec Docker), créé le 30 novembre 2026. Il peut servir l'index de recherche, pas héberger les référentiels complets (voir le [modèle de données](donnees/modele.md)).

## Données

- [Modèle commun](donnees/modele.md) : entités, faits sourcés, identifiants, licences.
- [Mappage par pays](donnees/mappage.md) : quelle source remplit quel critère, dans huit pays.
- [Catalogue des sources françaises](donnees/sources-france.md).
- [Inventaire technique des sources](donnees/inventaire-technique.md) : accès, volumes et place nécessaire sur le VPS.
- [Notes de recherche](donnees/recherche/README.md) du 1er décembre 2026.

## Risques et questions ouvertes

1. **Cible non validée par des clients** : aucun prospect réel n'a encore été cité.
2. **Projet annexe sans financement** : le temps disponible limite le rythme, surtout avec deux cas d'usage en parallèle.
3. **Capacité d'accueil réutilisée sans accord** : Caparéseau publie un fichier national par poste source, mais ses mentions légales exigent l'accord écrit de RTE pour toute réutilisation. Depuis le 5 décembre, Radianz le lit à la demande pour la fiche, sans le stocker et sans demande à RTE : risque juridique accepté ([ADR-0007](adr/0007-donnees-stockees-et-a-la-demande.md)). RTE ne publie plus les coordonnées de ses postes depuis 2025 ; celles des postes sources viennent du jeu ouvert d'Enedis.
4. **Le critère « poste source » ne vaut que pour les grands projets** : jusqu'à 250 kVA, une toiture se raccorde au poste HTA/BT de quartier, dont la capacité n'est publiée nulle part.
5. **Licence ODbL** : OpenStreetMap et la plupart des socles européens (bâtiments d'Overture, modèle du JRC, EUBUCCO) imposent de publier sous la même licence toute base qui les mélange à d'autres données.
6. **Propriétaire identifiable pour la moitié des grands bâtiments au mieux** : 49,9 % des bâtiments de plus de 1 000 m² en Occitanie ont un propriétaire personne morale connu, personnes publiques comprises. Seuls la France et le Royaume-Uni publient ce lien en open data.
7. **Marché des toitures de 100 à 500 kWc passé à l'appel d'offres** depuis septembre 2025 : à la 2e période, 288 MWc ont été retenus sur 963 MWc déposés.
11. **Promesse publique à revoir** : le site radianz.tech affirme « Radianz n'expose pas de données nominatives sur des personnes physiques ». Afficher les dirigeants la contredit.
8. **Changement de nomenclature** : la NAF 2025 remplace la NAF rév. 2 dans Sirene en janvier 2027.
9. **Deux cas d'usage en parallèle** : construire le solaire et le foncier en même temps risque de disperser l'effort. Le socle commun (parcelles, propriétaires, bâtiments) limite ce risque, car il n'est construit qu'une fois.
10. **Index foncier à dimensionner** : il compterait des dizaines de millions de parcelles, ce qui pèse lourd pour le VPS actuel. Estimation du 5 décembre 2026 dans l'[inventaire technique](donnees/inventaire-technique.md) : environ 75 à 110 Go pour l'Occitanie complète, environ 310 Go pour la France sans le brut.

## Journal des décisions

| Date | Décision |
|---|---|
| 2026-12-01 | Premier marché : la prospection solaire sur toitures et parkings d'entreprises, en France d'abord. |
| 2026-12-01 | Critères de réussite à 3, 6 et 12 mois, indicateur principal et critère de pivot. |
| 2026-12-01 | Un modèle de données commun à tous les pays, alimenté par un mappage par pays ([ADR-0001](adr/0001-modele-commun-multi-pays.md)). |
| 2026-12-01 | Un modèle commun indépendant des cas d'usage ; le site est le rôle que chaque cas d'usage donne à un objet ([ADR-0002](adr/0002-modele-independant-des-cas-d-usage.md)). |
| 2026-12-01 | Le développement foncier est construit dès maintenant, en parallèle du solaire. |
| 2026-12-01 | La parcelle est le pivot des jointures ; les sites naissent des liens entre parcelles ([ADR-0003](adr/0003-parcelle-pivot-et-liens.md)). |
| 2026-12-02 | Premier client du foncier : le foncier économique détenu par des sociétés. |
| 2026-12-02 | Zone pilote : l'Occitanie pour le solaire, la métropole de Toulouse pour le foncier. Tout ce qui est construit pour la zone pilote doit pouvoir s'étendre à toute la France sans changement de structure, et la structure doit accueillir d'autres pays dont les sources et les intitulés diffèrent. |
| 2026-12-02 | Postes électriques : on s'appuie sur les données Enedis (postes HTA/BT). |
| 2026-12-02 | Pas de financement : Radianz Geo Intel est un projet annexe. Pas encore de critères de réussite pour le foncier. |
| 2026-12-02 | Pas de demande à RTE : Caparéseau est exclu. Le critère réseau repose sur la distance au poste HTA/BT d'Enedis et le poste source de la commune (registre national). |
| 2026-12-02 | Parkings : contours issus d'OpenStreetMap seul, couche publiée sous ODbL, attributs Radianz rattachés par référence ([ADR-0004](adr/0004-parkings-openstreetmap-couche-separee.md)). |
| 2026-12-02 | Propriétaire et occupant sont affichés tous les deux ; l'occupant s'appuie sur Sirene et sur les lieux d'Overture. |
| 2026-12-02 | Règlements des PLU : pas d'extraction des règles. Radianz donne à l'agent le lien vers le règlement de la zone, que l'agent lit lui-même. |
| 2026-12-02 | Le mappage doit pouvoir être vérifié visuellement (page HTML), quel que soit le format utilisé par le code. |
| 2026-12-02 | Détection : on utilise le modèle YOLO dont Radianz est propriétaire, appliqué à la BD ORTHO. Elle vient dans un second temps : on construit d'abord le mappage sur les sources de base, puis on l'enrichit avec la détection. |
| 2026-12-02 | Pas d'objectifs chiffrés : la priorité est de construire l'outil. |
| 2026-12-02 | Bases ajoutées à la première version du mappage : permis et aménagements, prix médian au m², BODACC (fonds de commerce, procédures collectives), DPE, sites pollués et installations classées, distance à l'autoroute. |
| 2026-12-02 | Dirigeants des sociétés propriétaires affichés pour information, avec une interdiction de prospection dans les conditions d'utilisation ; contacts commerciaux via des fournisseurs externes routés par Treg ([ADR-0005](adr/0005-dirigeants-et-contacts.md)). |
| 2026-12-02 | Serveur MCP : six outils communs aux cas d'usage, dont « contacts » ajouté le 2 décembre (voir [mcp.md](mcp.md)). |
| 2026-12-04 | Détection : on détecte les panneaux solaires en toiture et sur parking (une ombrière est un parking couvert de panneaux) ; ni contour de parking ni arbres ([ADR-0006](adr/0006-appels-de-modeles-de-vision.md), [detection.md](donnees/detection.md)). |
| 2026-12-04 | Détection uniquement à la demande via un 7e outil MCP `détecter`, sur un objet ou une liste, sans seuil de surface ; pas de lot lancé par Radianz. |
| 2026-12-04 | La toiture et le parking portent `existing_pv`, `pv_area` et `pv_coverage` ; la détection garde ses polygones et labels pour renvoyer l'image annotée, générée à la demande. |
| 2026-12-04 | Végétation par parcelle : lue dans CoSIA (IGN), sans modèle Radianz. |
| 2026-12-04 | Plusieurs sources de panneaux : un fait par source, l'index solaire retient une valeur par une règle de concordance. |
| 2026-12-05 | Deux niveaux de données : on stocke les critères de tri et les sources nationales légères (moins de 1 Go) ; CoSIA, OCS GE, LiDAR HD et BD ORTHO sont lus à la demande sur un objet ou un top N, puis écrits comme faits ([ADR-0007](adr/0007-donnees-stockees-et-a-la-demande.md), [inventaire technique](donnees/inventaire-technique.md)). |
| 2026-12-05 | Capacité d'accueil des postes sources : lue à la demande dans le fichier national de Caparéseau pour la fiche, sans stockage ni critère de tri, et sans demande à RTE. Le risque juridique est accepté (les mentions légales de Caparéseau exigent un accord écrit) ([ADR-0007](adr/0007-donnees-stockees-et-a-la-demande.md)). |
| 2026-12-05 | Serveur MCP : un 8e outil `enrichir` porte tout l'enrichissement à la demande d'une parcelle ou d'un site (CoSIA, pente, OCS GE, capacité d'accueil, BODACC, RNE) ; `détecter` reste à part pour les modèles ([ADR-0007](adr/0007-donnees-stockees-et-a-la-demande.md), [mcp.md](mcp.md)). |
