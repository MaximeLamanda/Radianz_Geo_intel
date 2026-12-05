# Catalogue des sources françaises

État au 1er décembre 2026. Chaque source a une fiche détaillée (contenu, champs, clés de jointure, volume, limites, URL) dans les notes de recherche :
- [recherche/fr-foncier-bati.md](recherche/fr-foncier-bati.md) pour le foncier, le bâti, les entreprises et l'imagerie ;
- [recherche/fr-energie-contraintes.md](recherche/fr-energie-contraintes.md) pour le réseau, l'ensoleillement, les contraintes et la réglementation.

Les points d'accès, formats et volumes de chaque source, et la place nécessaire sur le VPS, sont dans l'[inventaire technique](inventaire-technique.md) (5 décembre 2026).

Priorités : **P0** indispensable pour la requête de référence ; **P1** améliore la qualification des sites ; **P2** utile plus tard ou pour d'autres cibles.

## Foncier, bâti, entreprises, imagerie

| Identifiant | Source | Entités alimentées | Priorité | Licence | Dernier millésime vu |
|---|---|---|---|---|---|
| `cadastre-etalab` | Cadastre Etalab | Parcelle, Bâtiment, Unité administrative | P0 | Licence Ouverte | septembre 2026 |
| `ign-parcellaire-express` | Parcellaire Express (PCI), IGN | Parcelle, Bâtiment | P1 | Licence Ouverte 2.0 | juin 2026 |
| `ign-bdtopo-batiment` | BD TOPO, classe Bâtiment | Bâtiment, Toiture | P0 | Licence Ouverte 2.0 | v3.5, septembre 2026 |
| `rnb` | Référentiel national des bâtiments | Bâtiment, Adresse, Parcelle | P1 | Licence Ouverte 2.0 | novembre 2026 |
| `cstb-bdnb-open` | BDNB open (CSTB) | Bâtiment, Toiture, Organisation, Parcelle | P1 | Licence Ouverte 2.0 | 2026-02.b |
| `ademe-dpe` | Base des DPE (ADEME) | Bâtiment, Installation de production | P2 | Licence Ouverte 2.0 | hebdomadaire |
| `ign-lidar-hd` | LiDAR HD | Altimétrie, Toiture | P1 | Licence Ouverte 2.0 | couverture en cours |
| `enr-potentiel-solaire-toiture` | Potentiel solaire sur toiture, portail EnR | Toiture, Ensoleillement | P1 | non vérifiée | non vérifié |
| `cadastres-solaires-locaux` | Cadastres solaires locaux | Toiture, Ensoleillement, Parking | P2 | variable | variable |
| `ign-ocsge-pv` | OCS GE, panneaux photovoltaïques (au sol seulement) | Installation de production | P1 | non vérifiée | novembre 2025 |
| `ign-bdtopo-parking` | BD TOPO, parkings | Parking | P0 | Licence Ouverte 2.0 | v3.5, septembre 2026 |
| `enr-parkings-sup500` | Parkings de plus de 500 m², portail EnR (Géoplateforme) | Parking | P0 | non vérifiée | non vérifié |
| `osm-parking` | OpenStreetMap, `amenity=parking` | Parking, Installation de production | P1 | **ODbL** | continu |
| `pan-bnls` | Base nationale des lieux de stationnement | Parking | P2 | **ODbL** | obsolète (2025) |
| `ddt-parkings-aper` | Inventaires départementaux des parkings de plus de 1 500 m² | Parking | P2 | Licence Ouverte 2.0 | variable |
| `ign-ocsge` | OCS GE | Occupation du sol | P1 | Licence Ouverte 2.0 | 2 millésimes |
| `dgfip-pm` | Fichiers des locaux et des parcelles des personnes morales | Organisation, Parcelle | P0 | Licence Ouverte 2.0 | situation au 1er janvier 2026 |
| `dgfip-dvf` | Demandes de valeurs foncières | Transaction | P2 | Licence Ouverte 2.0 + CGU restrictives | 1er semestre 2026 |
| `cerema-dvfplus` | DVF+ open data | Transaction | P2 | Licence Ouverte 2.0 | 2026.2 annoncée |
| `insee-sirene` | Base Sirene (stocks) | Organisation, Établissement | P0 | Licence Ouverte 2.0 | décembre 2026 |
| `insee-sirene-geoloc` | Géolocalisation des établissements Sirene | Établissement | P1 | Licence Ouverte 2.0 | novembre 2026 |
| `dinum-api-recherche-entreprises` | API Recherche d'entreprises | Organisation, Établissement | P1 | Licence Ouverte | quotidienne |
| `inpi-rne` | Registre national des entreprises | Organisation | P2 | licence INPI | continu |
| `insee-naf-cj` | NAF et catégories juridiques | Organisation | P0 | non vérifiée | NAF 2025 en janvier 2027 |
| `ban` | Base adresse nationale | Adresse, Parcelle | P1 | Licence Ouverte 2.0 | décembre 2026 |
| `ign-admin-express` | ADMIN EXPRESS | Unité administrative | P0 | Licence Ouverte 2.0 | novembre 2026 |
| `insee-cog` | Code officiel géographique | Unité administrative | P0 | non vérifiée | 2026 |
| `ign-bdortho` | BD ORTHO 20 cm | Imagerie | P0 | Licence Ouverte 2.0 | cycle de 3 ans |
| `ign-rgealti` | RGE ALTI | Altimétrie | P2 | Licence Ouverte 2.0 | arrêté en 2024 |
| `sdes-sitadel` | Autorisations d'urbanisme (Sitadel) | Autorisation d'urbanisme, Organisation | P1 | Licence Ouverte | octobre 2026 |

## Réseau électrique, production, ensoleillement, contraintes

| Identifiant | Source | Entités alimentées | Priorité | Licence |
|---|---|---|---|---|
| `odre` | Portail ODRÉ (Open Data Réseaux Énergies) | plusieurs | P0 | Licence Ouverte 2.0 |
| `rte-sites` | Sites électriques RTE (sans coordonnées depuis 2025) | Poste électrique | P0 | Licence Ouverte 2.0 |
| `rte-lignes` | Lignes RTE | Ligne électrique | P2 | Licence Ouverte 2.0 |
| `capareseau` | Caparéseau, capacités d'accueil des S3REnR | Capacité réseau | P0 | **aucune licence ouverte** |
| `enedis-zones-contrainte` | Carte des zones en contrainte (Enedis et RTE, juillet 2026) | Capacité réseau | P1 | non vérifiée |
| `enedis-postes-htabt` | Postes HTA/BT (Enedis) | Poste électrique | P1 | Licence Ouverte 2.0 |
| `enedis-lignes-hta` | Lignes HTA (Enedis) | Ligne électrique | P1 | Licence Ouverte 2.0 |
| `enedis-lignes-bt` | Lignes BT (Enedis) | Ligne électrique | P2 | Licence Ouverte 2.0 |
| `enedis-poteaux` | Poteaux HTA et BT (Enedis) | Ligne électrique | P2, à éviter | **ODbL** |
| `bdtopo-energie` | BD TOPO, postes de transformation et lignes | Poste, Ligne électrique | P0 | Licence Ouverte 2.0 |
| `osm-power` | OpenStreetMap, réseau électrique | Poste, Ligne électrique | P0 | **ODbL** |
| `ore-grd-commune` | Gestionnaires de réseau par commune (Agence ORE) | Unité administrative | P1 | Licence Ouverte 2.0 |
| `srd-delai-bt` | Délai de raccordement BT, SRD (Vienne) | Capacité réseau | P2 | Licence Ouverte 2.0 |
| `enedis-outils-compte` | Outils Enedis sur compte client | Capacité réseau | P2 | pas d'open data |
| `registre-national-prod` | Registre national des installations de production | Installation de production, Poste | P0 | Licence Ouverte 2.0 |
| `registre-iris-36kw` | Installations de moins de 36 kW par IRIS | Installation de production | P2 | Licence Ouverte 2.0 |
| `openpvmapper` | OpenPVMapper (Zenodo, juillet 2026) | Installation de production, Toiture | P0 | CC BY 4.0, mais contient de l'OSM |
| `bdappv` | BDAPPV, images annotées | Détection (entraînement) | P2 | CC BY 4.0 annoncée ; images Google |
| `osm-solar` | OpenStreetMap, installations solaires | Installation de production | P1 | **ODbL** |
| `ign-pv-sol` | Installations au sol (IGN) | Installation de production | P2 | Licence Ouverte 2.0 |
| `enedis-parc-file-attente` | Parc et projets en développement (Enedis) | Installation de production | P2 | Licence Ouverte 2.0 |
| `odre-projets-enr` | Projets EnR en développement | Installation de production | P2 | Licence Ouverte 2.0 |
| `sdes-pv` | Tableau de bord du solaire (SDES) | marché | P2 | non indiquée |
| `pvgis` | PVGIS (JRC) | Ensoleillement | P1 | attribution obligatoire |
| `meteofrance-clim` | Météo-France, données horaires | Ensoleillement | P2 | Licence Ouverte 2.0 |
| `cams-rad` | CAMS, rayonnement solaire | Ensoleillement | P2 | CC BY |
| `global-solar-atlas` | Global Solar Atlas | Ensoleillement | P2 | non vérifiée |
| `rte-fc-solaire` | Facteurs de charge solaires (RTE) | Ensoleillement | P2 | Licence Ouverte 2.0 |
| `gpu-zonage` | Géoportail de l'urbanisme, zonages | Zone réglementaire | P1 | Licence Ouverte |
| `gpu-sup` | Géoportail de l'urbanisme, servitudes | Zone réglementaire | P1 | Licence Ouverte |
| `merimee` | Mérimée, monuments historiques | Zone réglementaire | P1 | Licence Ouverte 2.0 |
| `atlas-patrimoines` | Atlas des patrimoines | Zone réglementaire | P2 | non vérifiée |
| `sites-classes-inscrits` | Sites et territoires d'exception | Zone réglementaire | P1 | non vérifiée |
| `georisques` | Géorisques (risques, ICPE) | Zone réglementaire, Établissement | P1 | Licence Ouverte 2.0 |
| `inpn-natura-znieff` | INPN, Natura 2000 et ZNIEFF | Zone réglementaire | P2 | Licence Ouverte |
| `zaer` | Zones d'accélération des énergies renouvelables | Zone réglementaire | P2 | non vérifiée |
| `ofb-exclusions-zaer` | Zonages exclus des zones d'accélération (OFB) | Zone réglementaire | P2 | non vérifiée |

## Sources exclues ou à risque

| Source | Problème | Conduite |
|---|---|---|
| Fichiers fonciers, DV3F, BDNB « ayant droit » | réservés aux ayants droit publics | ne pas utiliser |
| Caparéseau | consultation seule ; réutilisation soumise à l'accord écrit de RTE | lu à la demande pour la fiche, jamais stocké, sans demande à RTE : risque accepté le 5 décembre 2026 ([ADR-0007](../adr/0007-donnees-stockees-et-a-la-demande.md)) |
| OpenStreetMap, BNLS, poteaux Enedis | ODbL : partage à l'identique de toute base dérivée diffusée | couche séparée (voir le [modèle](modele.md)) |
| OpenPVMapper | CC BY 4.0 annoncée, mais contient des données OSM | clarifier avec les auteurs |
| Couches Géoplateforme sans métadonnées (parkings de plus de 500 m², ZAER, sites d'exception) | producteur et licence inconnus | demander confirmation à l'IGN ou au Cerema |
| DVF | CGU : pas de ré-identification, pas d'indexation par les moteurs de recherche | ne pas relier une vente à un propriétaire nommé |
| Sirene, RNE, dénominations de SCI | données personnelles possibles (entrepreneurs individuels, dirigeants, SCI familiales) | exclure la catégorie juridique 1000 ; respecter le statut de diffusion ; pas de dirigeants sans analyse RGPD |

Toutes les sources sous Licence Ouverte imposent de citer la source et la date de mise à jour : chaque réponse du serveur MCP doit les porter.
