# Inventaire technique des sources : accès, volumes et place sur le VPS

*Relevé du 5 décembre 2026. Les tailles viennent des pages et API des producteurs, lues ce jour-là : API de data.gouv.fr (champ `filesize` des ressources), index de cadastre.data.gouv.fr, flux Atom de téléchargement de la Géoplateforme (`data.geopf.fr/telechargement/resource/…`), WFS du Géoportail de l'urbanisme (`RESULTTYPE=hits`), Geofabrik, opendata.enedis.fr, ODRÉ et data.ademe.fr. Aucun fichier n'a été téléchargé : un volume « vérifié » est la taille annoncée par le producteur, pas une mesure sur disque. Les volumes en base et les totaux sont des **estimations**, signalées comme telles, avec leur règle de calcul. Mo et Go en puissances de 10.*

Ce document complète le [mappage France](mappage-france.html), qui dit quelle source remplit quel attribut, et le [catalogue des sources françaises](sources-france.md). Il répond à deux questions : a-t-on bien toutes les sources du mappage, et combien de place faut-il pour les héberger ?

---

## 0. L'essentiel

1. **Le mappage France utilise une trentaine de sources à stocker** et cinq services interrogés à la demande (API Recherche d'entreprises, RNE, BODACC, Treg, service d'images de la Géoplateforme). Chacune a ici son point d'accès, son format, son millésime et son volume. Trois attributs du mappage n'ont pas encore de source utilisable : la capacité réseau (le fichier Caparéseau existe, 3 119 postes, mais sa réutilisation demande l'accord écrit de RTE ; les zones en contrainte d'Enedis n'ont pas de fichier), la pente et l'orientation des toitures (LiDAR HD trop lourd en l'état, voir le point 6) et la couche Géoplateforme des parkings de plus de 500 m², gardée en contrôle de couverture.
2. **Téléchargement brut, Occitanie : environ 29 Go**, dont 12,7 Go pour la seule CoSIA. **France entière : environ 180 Go**, dont environ 95 Go de CoSIA (extrapolé). Sans CoSIA, le brut de l'Occitanie tombe à 17 Go.
3. **En base PostGIS, Occitanie : environ 25 Go** index compris (estimation). La parcelle domine : environ 14 millions de parcelles en Occitanie (estimation), 93,9 millions en France. **France : environ 155 Go**.
4. **Les index de recherche sont petits** : environ 1 Go pour l'Occitanie, une douzaine de Go pour la France. C'est le seul niveau que le [modèle](modele.md) place d'office sur le VPS.
5. **Total sur le VPS, Occitanie, tout compris** (base, index, système, marge de réimport, une sauvegarde) : **environ 75 Go si le brut est effacé après import, environ 105 Go s'il est gardé**. Le KVM 2 actuel (100 Go, 8 Go de RAM) passe donc tout juste, sans garder le brut et en traitant CoSIA département par département.
6. **Trois sources ne tiennent sur aucun VPS raisonnable et ne doivent pas y être copiées** : la BD ORTHO (31,75 Go pour la seule Haute-Garonne, environ 370 Go pour l'Occitanie, environ 2,8 To pour la France, extrapolé), le LiDAR HD (de 500 Mo à 2 Go par km² de nuage, selon l'IGN) et la BDNB complète (40 Go compressés pour n'en garder qu'une table).
7. **Le YOLO n'a pas besoin d'images stockées.** Il travaille à la demande sur un extrait de BD ORTHO centré sur l'objet, lu dans le service d'images de la Géoplateforme. Un extrait de toiture pèse de 50 à 200 Ko ; un cache borné à 5 Go suffit. Les détections elles-mêmes (polygones) pèsent quelques centaines de Mo, même après des centaines de milliers d'appels.
8. **Le vrai risque de place n'est pas le brut, c'est l'enveloppe des faits.** Stocker chaque valeur comme une ligne (valeur, source, millésime, méthode, confiance…) multiplie la base par 5 à 10 : 14 millions de parcelles × 20 faits × 100 octets font 28 Go pour la seule Occitanie. Il faut stocker les valeurs en colonnes et rattacher la provenance au lot (source × millésime), pas à chaque valeur.
9. **Recommandation VPS** : le **KVM 4** (4 vCPU, 16 Go de RAM, 200 Go NVMe, 12,99 $/mois sur 24 mois) pour le pilote Occitanie, avec le brut conservé et de la RAM pour les jointures spatiales. Pour la France entière, le **KVM 8** (8 vCPU, 32 Go, 400 Go) suffit **à condition de ne pas garder le brut sur le VPS** ; le brut et les sauvegardes vont sur un stockage objet ou sur une machine de l'agence.
10. **Points à vérifier avant de commander** : le nombre exact de parcelles et de bâtiments en Occitanie (mesure après un premier import d'un département), le débit et les quotas du service d'images de la Géoplateforme pour le YOLO, et la possibilité de passer d'un plan Hostinger à l'autre sans réinstaller.

---

## 1. Méthode et conventions

**Périmètre.** Toutes les sources du [mappage France](mappage-france.html) du 2 décembre 2026, y compris les bases ajoutées ce jour-là (permis, BODACC, DPE, sols, friches, prix au m²) et la détection du 4 décembre ([detection.md](detection.md)). Les sources des autres pays ne sont pas traitées.

**Deux zones.** L'**Occitanie** (13 départements : 09, 11, 12, 30, 31, 32, 34, 46, 48, 65, 66, 81, 82), zone pilote, et la **France métropolitaine**, pour savoir où mène l'extension prévue par le cadrage.

**Trois volumes par source.**

| Volume | Définition | Comment il est obtenu |
| --- | --- | --- |
| **Brut** | Ce qu'on télécharge, compressé | Taille annoncée par le producteur (vérifiée) ou extrapolée (signalée « ≈ ») |
| **Décompressé** | Ce qu'il faut de place pendant l'import | Ratio usuel : × 3 pour un GeoPackage en 7z, × 4 à × 6 pour un GeoJSON en gzip |
| **En base** | Table PostGIS avec index spatial et index sur l'identifiant | Estimation : nombre d'objets × taille moyenne d'une ligne (voir § 6.1) |

**Statut** : **V1** (dans le mappage actuel), **option** (citée dans le mappage ou le brainstorm, pas encore décidée), **à la demande** (interrogée par API, rien de stocké hormis un cache).

---

## 2. Inventaire par source

Les identifiants sont ceux du [catalogue](sources-france.md). « Occ. » = Occitanie, « Fr. » = France métropolitaine.

### 2.1 Parcelles, bâtiments, adresses

| Identifiant | Accès | Format | Millésime vu | Brut Occ. | Brut Fr. | Ce qu'on garde | En base Occ. / Fr. | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `cadastre-etalab` | `https://cadastre.data.gouv.fr/data/etalab-cadastre/latest/geojson/departements/{dep}/cadastre-{dep}-parcelles.json.gz` | GeoJSON gzip, par département | 2026-09-01 (fichiers du 30/09/2026), trimestriel | **1,82 Go** (13 fichiers parcelles) | ≈ 12 Go | parcelles : IDU, contour, contenance, commune | ≈ 5,5 / 38 Go | V1 |
| `ign-bdtopo-batiment` (+ parkings, énergie, routes) | flux `data.geopf.fr/telechargement/resource/BDTOPO?zone=D{ddd}&format=GPKG` | GeoPackage tous thèmes, 7z | v3.5 du 2026-09-15, trimestriel | **4,05 Go** (13 départements) | **24,97 Go** (`FXX`) | classes bâtiment, poste de transformation, ligne électrique, tronçons d'autoroute et échangeurs ; le reste est jeté | ≈ 3 / 25 Go | V1 |
| `rnb` | data.gouv.fr, jeu `referentiel-national-des-batiments` | CSV zippé, par département ou national | 5 décembre 2026, en continu | **1,22 Go** (13 exports départementaux) | **11,16 Go** | identifiant RNB, point, identifiants BD TOPO / BDNB / BAN, parcelles avec taux de recouvrement | ≈ 1 / 8 Go | V1 |
| `ban` | `https://adresse.data.gouv.fr/data/ban/adresses/latest/csv/` | CSV gzip, par département | décembre 2026 | ≈ 0,15 Go | ≈ 1,5 Go | adresse, point, code INSEE, parcelles liées | ≈ 0,5 / 4 Go | option (géocodage d'entrée) |
| `ign-admin-express` | flux `data.geopf.fr/telechargement/resource/ADMIN-EXPRESS?zone=FXX` | GeoPackage 7z | 4.0 du 2026-10-15 | **0,25 Go** (national, on prend tout) | 0,25 Go | communes, départements, régions | ≈ 0,3 / 0,5 Go | V1 |
| `cstb-bdnb-open` | data.gouv.fr, jeu `base-de-donnees-nationale-des-batiments` | CSV, GPKG ou pgdump en tar.gz, France seulement | 28/11/2026 | — | **39,9 Go** (CSV) | une seule table : `rel_batiment_groupe_proprietaire_siren_open` | < 0,5 Go | option ; **ne pas télécharger le tout sur le VPS** : extraire ailleurs ou passer par l'API BDNB |

**Contrôle.** Les bâtiments du cadastre (0,36 Go en Occitanie) ne sont pas repris : la BD TOPO et le RNB les remplacent. Le Parcellaire Express de l'IGN, cité au catalogue, fait doublon avec le cadastre Etalab et n'est pas téléchargé.

### 2.2 Propriétaires, organisations, établissements

| Identifiant | Accès | Format | Millésime vu | Brut (national) | Ce qu'on garde | En base Occ. / Fr. | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `dgfip-pm` | data.gouv.fr, jeu `fichiers-des-locaux-et-des-parcelles-des-personnes-morales-version-unifiee` | Parquet : `parcelles_personnes_morales_latest.parquet` (383,5 Mo), `locaux_personnes_morales_latest.parquet` (203,1 Mo) ; archives 2022 à 2025 (≈ 360 Mo chacune) | situation au 1er janvier 2026 | **0,59 Go** | IDU, SIREN, code droit, forme juridique ; pas les millésimes passés en V1 | ≈ 0,3 / 1,5 Go | V1 |
| `insee-sirene` | data.gouv.fr, jeu `base-sirene-des-entreprises-et-de-leurs-etablissements-siren-siret` | Parquet ou CSV zippé, mensuel | 2 décembre 2026 | **2,79 Go** (Parquet : unités légales 0,69 + établissements 2,1) | unités légales de France entière (un propriétaire peut avoir son siège ailleurs), sans les entrepreneurs individuels ; établissements actifs de la zone | ≈ 3,1 / 6 Go | V1 |
| `insee-sirene-geoloc` | data.gouv.fr, jeu `geolocalisation-des-etablissements-du-repertoire-sirene-pour-les-etudes-statistiques` | Parquet (825 Mo) ou CSV zippé (1,23 Go) | 23 novembre 2026 | **0,83 Go** | SIRET, point Lambert 93, qualité | inclus ci-dessus | V1 |
| `overture-places` | `s3://overturemaps-us-west-2/release/2026-11-18.0/theme=places/` (lecture par emprise avec DuckDB) | GeoParquet, mensuel | 2026-11-18 | ≈ 0,03 / 0,25 Go (≈ 2,27 millions de lieux en France selon NextGIS) | nom, catégorie, marque, confiance | ≈ 0,07 / 0,6 Go | V1 (occupant) |
| `inpi-rne`, `dinum-api-recherche-entreprises` | API (compte gratuit INPI ; Recherche d'entreprises sans compte, 7 requêtes/s) | JSON | continu | — | rien : dirigeants lus à la demande pour la fiche | cache seulement | à la demande |
| `bodacc` | API `bodacc-datadila.opendatasoft.com`, dataset `annonces-commerciales` | JSON | quotidien | — (≈ 4,3 millions d'annonces « collective » et « vente » si on voulait tout prendre) | rien en V1 : lecture par SIREN des propriétaires ; un cache des annonces lues | ≈ 0,1 Go | à la demande |
| contacts (Treg) | routeur Treg | JSON | — | — | rien, par décision ([ADR-0005](../adr/0005-dirigeants-et-contacts.md)) | 0 | à la demande |

### 2.3 Réseau électrique, installations, ensoleillement

| Identifiant | Accès | Format | Millésime vu | Brut Occ. / Fr. | Objets | En base Occ. / Fr. | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `enedis-postes-htabt` | opendata.enedis.fr, jeu `poste-electrique` (copie sur l'Agence ORE) | export CSV, GeoJSON ou Parquet (Opendatasoft) | semestriel | ≈ 0,02 / 0,1 Go | **976 678 postes** sur le réseau Enedis | ≈ 0,02 / 0,15 Go | V1 |
| `registre-national-prod` | ODRÉ, jeu `registre-national-installation-production-stockage-electricite-agrege` | export CSV ou Parquet | mise à jour périodique | < 0,05 Go | **143 712 lignes** | < 0,05 Go | V1 |
| `ore-grd-commune` | `opendata.agenceore.fr/data-fair/api/v1/datasets/distributeurs-denergie-par-commune` | CSV | annuel | 5,7 Mo | une ligne par commune | négligeable | V1 |
| `openpvmapper` | Zenodo (juillet 2026) | GeoJSON zippé : « enriched » 298 Mo, « raw » 651 Mo | juillet 2026 | 0,3 Go (fichier national) | 1 135 850 installations en toiture | ≈ 0,15 / 1 Go | V1 |
| `osm-parking`, `osm-power`, `osm-solar` | Geofabrik : `midi-pyrenees-latest.osm.pbf` (349 Mo) et `languedoc-roussillon-latest.osm.pbf` (259 Mo) ; `france-latest.osm.pbf` (4,8 Go) | PBF, quotidien | 5 décembre 2026 | **0,61 / 4,8 Go** | on n'extrait que `amenity=parking`, `power=*`, `generator:source=solar` (osmium) ; le PBF est jeté | ≈ 0,3 / 2,5 Go, **dans une base séparée** ([ADR-0004](../adr/0004-parkings-openstreetmap-couche-separee.md)) | V1 |
| `pvgis` | API PVGIS du JRC | JSON | — | — | grille précalculée : environ 2 900 points à 5 km pour l'Occitanie (72 724 km²), environ 22 000 pour la France | négligeable | V1 (calcul une fois) |
| `capareseau` | www.capareseau.fr : fichier national CSV par poste source (version du 8 juillet 2026, 3 119 postes, coordonnées Lambert 93) ; republié par la Géoplateforme en couche `CAPACITE.ACCUEIL.ELECTRIQUE` (WMS-V et WMTS, « capacité d'accueil … S3REnR (en MW) ») | CSV ; image | en vigueur par région | < 5 Mo | 3 119 postes sources : capacité réservée, restant à affecter, disponible sans travaux, en file d'attente, raccordée | 0 (rien n'est stocké) | **à la demande, décision du 5/12/2026** : lecture en direct pour la fiche d'un site, sans stockage ni critère de tri. Risque juridique accepté : les mentions légales exigent toujours une « autorisation préalable et écrite de RTE » pour réutiliser le contenu (lues le 5/12/2026) ; la licence de la couche Géoplateforme n'est pas indiquée dans ses métadonnées |
| `enedis-zones-contrainte` | aucun fichier trouvé au 1/12/2026 | — | juillet 2026 | — | — | 0 | **manquant** |

### 2.4 Urbanisme, risques, sols, environnement

| Identifiant | Accès | Format | Objets (France) | Brut Occ. / Fr. | En base Occ. / Fr. | Statut |
| --- | --- | --- | --- | --- | --- | --- |
| `gpu-zonage` | WFS `https://data.geopf.fr/wfs/ows`, couche `wfs_du:zone_urba` ; règlements PDF par lien | GML / GeoJSON paginé | **1 346 210 zones** | ≈ 0,3 / 3 Go | ≈ 0,4 / 3 Go | V1 |
| `gpu-sup` | même WFS, couche `wfs_sup:assiette_sup_s` (AC1, AC2, AC4…) | idem | **140 077 assiettes** | ≈ 0,05 / 0,5 Go | ≈ 0,1 / 0,6 Go | V1 |
| ZAC (`development_zone`) | même WFS, informations surfaciques, `TYPEINF` 02 | idem | non compté | < 0,1 Go | < 0,1 Go | V1 |
| prescriptions du PLU | même WFS, `wfs_du:prescription_surf` | idem | **4 288 131 prescriptions** | ≈ 0,5 / 5 Go | ≈ 0,6 / 6 Go | option (brainstorm) |
| `merimee` | `https://ministere-culture.s3.sbg.io.cloud.ovh.net/POP/merimee.csv` | CSV | — | 95,6 Mo (national) | ≈ 0,03 Go | V1 |
| `georisques` (zones inondables, PPR, CASIAS, SIS, ICPE, argiles) | API et téléchargements Géorisques ; argiles : jeu `alea-retrait-gonflement-des-argiles-1` (CSV, JSON, GeoJSON) | divers | 3 203 CASIAS, 19 SIS et 237 ICPE pour la seule Toulouse | ≈ 0,5 / 4 Go | ≈ 1 / 6 Go | V1 |
| `cartofriches` | data.gouv.fr, `friches-surfaces.gpkg` | GeoPackage | — | 0,07 Go (national) | ≈ 0,05 Go | V1 |
| `cosia` (végétation, sols imperméables) | flux `data.geopf.fr/telechargement/resource/COSIA?zone=D{ddd}` | GeoPackage 7z, par département | millésimes 2024 (11, 30, 34, 66) et 2025 (les 9 autres) | **12,66 Go** | ≈ 95 Go (extrapolé à 96 départements) | ≈ 0,5 / 3,5 Go **une fois agrégée par parcelle** ; les polygones bruts ne sont pas gardés | V1 |
| `ign-ocsge` | flux `…/resource/OCSGE?zone=D{ddd}` | GeoPackage 7z | 2022 à 2025 selon le département | **1,76 Go** | ≈ 13 Go | ≈ 0,3 / 2 Go agrégé par parcelle | option (lecture ZAN) |
| `inpn-natura-znieff`, `zaer`, `ofb-exclusions-zaer` | INPN ; WFS Géoplateforme (`zaer:zaer`) | divers | 529 565 + 58 654 ZAER | ≈ 0,3 / 1,5 Go | ≈ 0,3 / 1,5 Go | option |

Détail CoSIA par département (Go compressés) : 09 : 0,63 · 11 : 1,46 · 12 : 1,21 · 30 : 1,33 · 31 : 0,82 · 32 : 0,49 · 34 : 1,76 · 46 : 0,78 · 48 : 1,18 · 65 : 0,60 · 66 : 1,35 · 81 : 0,58 · 82 : 0,46.

### 2.5 Vie de la parcelle et du bâtiment

| Identifiant | Accès | Format | Millésime vu | Brut Occ. / Fr. | Ce qu'on garde | En base Occ. / Fr. | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `dgfip-dvf` (géolocalisé) | data.gouv.fr, jeu `demandes-de-valeurs-foncieres-geolocalisees` | CSV gzip ; fichier « juillet 2021 – juin 2026 » de 609 Mo | 5 décembre 2026, semestriel | ≈ 0,07 / 0,61 Go | mutations sur 5 ans par IDU, sans aucun nom | ≈ 0,3 / 2,5 Go | V1 |
| statistiques DVF | `https://data-pipeline-open.s3.sbg.io.cloud.ovh.net/dvf/stats_dvf.csv` | CSV, mensuel | 2026 | 0,27 Go (national) | prix médian au m² par commune et section | ≈ 0,2 / 0,5 Go | V1 |
| `sdes-sitadel` | API DiDo, filtrable par département (`DEP_CODE=eq:31`) | CSV | millésime 2026-11 | ≈ 0,1 / 0,5 Go | PC, DP, PA, PD depuis 2013 ; références cadastrales, SIREN du demandeur | ≈ 0,2 / 1 Go | V1 |
| `ademe-dpe` | `https://data.ademe.fr/data-fair/api/v1/datasets/dpe03existant/lines` et `dpe01tertiaire` | API ; export avec sélection de colonnes | hebdomadaire | **16 140 637 DPE logements, 592 808 DPE tertiaires** ; ≈ 0,2 / 1,5 Go en ne demandant que 6 colonnes | id_rnb, étiquette, date, présence de PV | ≈ 0,2 / 1,7 Go | V1 |

Le fichier DPE complet compte plus de 200 colonnes : il faut passer par l'API avec la liste des colonnes, sinon le brut dépasse 10 Go (estimation).

### 2.6 Imagerie et détection

| Identifiant | Accès | Format | Volume | Ce qu'on fait | Statut |
| --- | --- | --- | --- | --- | --- |
| `ign-bdortho` | flux `…/resource/BDORTHO?zone=D{ddd}` (téléchargement) ; service d'images WMS/WMTS de la Géoplateforme (lecture à la demande) | JPEG 2000, 20 cm | **31,75 Go pour la Haute-Garonne** ; ≈ 370 Go pour l'Occitanie et ≈ 2,8 To pour la France (extrapolé à la surface) | **aucun téléchargement** : le service `détecter` lit l'extrait centré sur l'objet dans le service d'images | V1 |
| `ign-lidar-hd` | Géoplateforme | nuages LAZ, MNS | 500 Mo à 2 Go par km² de nuage (IGN) | pas en V1 ; pour la pente et l'orientation, calculer hors VPS sur les seuls grands bâtiments, à partir du MNS | option |
| détections Radianz | produites par le YOLO | polygones en base | ≈ 2 Ko par objet détecté | gardées toutes (historique des poses et démontages) | V1 |

---

## 3. Contrôle de complétude

Chaque ligne du [mappage France](mappage-france.html) a été rapprochée d'une source de l'inventaire.

| Attribut du mappage | Source de l'inventaire | État |
| --- | --- | --- |
| Parcelle · référence, contour, surface, filiation | `cadastre-etalab` (et millésimes successifs) | ✅ ; la filiation demande de garder le millésime précédent des parcelles (+ 5,5 Go en Occitanie) |
| Parcelle · végétation, ligneux, imperméable | `cosia` | ✅ ; le plus gros téléchargement |
| Unité foncière | calcul : parcelles × `dgfip-pm` | ✅ |
| Bâtiment · emprise, hauteur, usage, identifiant, parcelles, part bâtie | `ign-bdtopo-batiment`, `rnb`, calcul | ✅ |
| Toiture · matériau | `ign-bdtopo-batiment` | ✅ (la moitié des bâtiments) |
| Toiture · pente, orientation | `ign-lidar-hd` | ⚠️ **pas de chaîne de calcul prévue** ; à décider |
| Toiture et parking · `existing_pv`, `pv_area`, `pv_coverage` | `openpvmapper` + détection YOLO sur `ign-bdortho` | ✅ |
| Parking · contour, surface, type, capacité, accès | `osm-parking` | ✅ (base ODbL séparée) |
| Parking · contrôle de couverture | couche Géoplateforme « parkings de plus de 500 m² », `ign-bdtopo-parking` | ⚠️ la couche Géoplateforme n'a pas été localisée dans les flux de téléchargement ce jour ; la BD TOPO est dans le GeoPackage |
| Droit et propriétaire | `dgfip-pm` | ✅ |
| Organisation · nom, forme, activité, état | `insee-sirene` | ✅ |
| Établissement · occupant | `insee-sirene-geoloc`, `overture-places` | ✅ |
| Zone réglementaire · zonage, règlement, patrimoine | `gpu-zonage`, `gpu-sup`, `merimee` | ✅ |
| Zone réglementaire · inondation, PPR | `georisques` | ✅ |
| Transaction · dernière vente, prix du secteur | `dgfip-dvf`, statistiques DVF | ✅ |
| Permis, ZAC | `sdes-sitadel`, GPU informations | ✅ |
| Vie de la société · BODACC | `bodacc` | ✅ à la demande |
| Dirigeants, contacts | RNE, Recherche d'entreprises, Treg | ✅ à la demande, rien stocké |
| Bâtiment · DPE | `ademe-dpe` | ✅ |
| Pollution et sols · CASIAS, SIS, ICPE, friches, argiles | `georisques`, `cartofriches` | ✅ |
| Réseau · poste HTA/BT le plus proche | `enedis-postes-htabt` | ✅ |
| Réseau · poste source de la commune | `registre-national-prod` | ✅ |
| Réseau · capacité d'accueil | `capareseau` (fichier national ou couche Géoplateforme), `enedis-zones-contrainte` | ⚠️ données disponibles et légères (3 119 postes), réutilisation soumise à l'accord écrit de RTE ; zones en contrainte sans fichier |
| Installations existantes, productible | `registre-national-prod`, `pvgis` | ✅ |
| Unité administrative | `ign-admin-express` | ✅ |
| Desserte · distance à l'autoroute | BD TOPO, tronçons de route | ✅ (dans le GeoPackage BD TOPO) |

**Sources du brainstorm absentes de l'inventaire** : inventaires des zones d'activités économiques (publication inégale, pas de jeu national), bruit des aéroports (PEB, non vérifié), fibre (ARCEP), copropriétés. Elles pèsent peu ; aucune ne change l'ordre de grandeur.

---

## 4. Ce qui ne va pas sur le VPS

| Source | Pourquoi | À la place |
| --- | --- | --- |
| BD ORTHO | ≈ 370 Go pour l'Occitanie | lecture à la demande dans le service d'images de la Géoplateforme, extrait par objet |
| LiDAR HD | des centaines de Go par département | calcul hors VPS, sur une liste de bâtiments, résultat stocké (2 valeurs par toiture) |
| BDNB complète | 40 Go pour une seule table utile | extraction sur une autre machine, ou API BDNB |
| CoSIA brute | 12,7 Go compressés pour l'Occitanie, ≈ 95 Go pour la France | traitement département par département, on garde 3 surfaces par parcelle, les polygones sont effacés |
| PBF OpenStreetMap | 4,8 Go pour la France, dont on n'utilise qu'une petite partie | filtrage osmium, puis effacement |

---

## 5. Images pour la détection YOLO

**Pas de dalles stockées.** [detection.md](detection.md) prévoit déjà que l'image annotée est générée à la demande. La même logique vaut pour l'image d'entrée : le service `détecter` demande au service d'images de la Géoplateforme un extrait centré sur l'emprise de l'objet, à 20 cm.

| Objet | Emprise + marge de 20 m | Taille de l'extrait à 20 cm | Poids (JPEG) |
| --- | --- | --- | --- |
| Toiture de 1 000 m² | ≈ 72 × 72 m | ≈ 360 × 360 px | ≈ 50 à 80 Ko |
| Toiture de 10 000 m² | ≈ 140 × 140 m | ≈ 700 × 700 px | ≈ 150 à 250 Ko |
| Parking de 5 000 m² | ≈ 110 × 110 m | ≈ 550 × 550 px | ≈ 100 à 150 Ko |

Estimations : 20 cm par pixel, compression JPEG usuelle d'une orthophoto.

- **Cache d'extraits** : 5 Go bornés (environ 50 000 extraits), purgés du plus ancien au plus récent. Utile quand un agent relance `détecter` sur une liste déjà vue.
- **Détections** : ≈ 2 Ko par objet. 300 000 objets passés au modèle font environ 0,6 Go.
- **Modèle et service** : poids YOLO de quelques dizaines de Mo, image Docker du service de l'ordre de 2 à 3 Go (PyTorch CPU ou ONNX Runtime).
- **À vérifier** : la résolution effective servie par le service d'images (20 cm natifs ou rééchantillonnés), ses quotas de requêtes, et le millésime de prise de vue renvoyé, nécessaire pour remplir `image` et `valid_at` dans la détection. Si le service ne donne pas le millésime, il faut le lire dans le tableau d'assemblage de la BD ORTHO (un fichier léger par département).

---

## 6. Estimation du stockage

### 6.1 Règles de calcul

| Élément | Règle | Source de la règle |
| --- | --- | --- |
| Parcelles en Occitanie | ≈ 14 millions : 1,82 Go de GeoJSON gzip à ≈ 130 octets par parcelle | calcul de l'auteur ; à mesurer au premier import |
| Parcelles en France | 93 858 965 (métropole et DROM) | SOGEFI, d'après le PCI de la DGFiP ; l'IGN annonce « 100 millions » |
| Ligne de parcelle en PostGIS | ≈ 400 octets : polygone en Lambert 93 (≈ 12 sommets × 16 octets), attributs, index GiST et index sur l'IDU | estimation |
| Ligne de bâtiment | ≈ 600 octets (géométrie plus détaillée, hauteur, usages) | estimation |
| Provenance | une colonne de valeur par attribut, et une référence vers un **lot** (source × millésime × date de lecture) ; + 30 % sur la base | estimation ; voir le point 8 de l'essentiel |
| Index de recherche | ≈ 500 octets par site | estimation |

### 6.2 Totaux par couche

| Couche | Occitanie | France | Remarque |
| --- | --- | --- | --- |
| Brut téléchargé | **≈ 29 Go** (dont CoSIA 12,7) | **≈ 180 Go** (dont CoSIA ≈ 95) | volumes vérifiés pour l'Occitanie, sauf BAN, Sitadel, Géorisques, GPU (estimés) |
| Pic de décompression pendant un import | ≈ 10 Go | ≈ 75 Go (BD TOPO France décompressée) | à traiter département par département pour rester sous 10 Go |
| Base PostGIS (national + commun) | ≈ 19 Go de données, **≈ 25 Go** avec provenance et gonflement | ≈ 120 Go, **≈ 155 Go** | |
| Millésime précédent des parcelles (filiation) | ≈ 5,5 Go | ≈ 38 Go | seulement si la filiation est calculée sur le VPS |
| Index de recherche | ≈ 1 Go | ≈ 12 Go | solaire : centaines de milliers de lignes ; foncier : quelques millions |
| Base OSM séparée | ≈ 0,3 Go | ≈ 2,5 Go | déjà comptée dans la base |
| Détection (cache d'extraits + détections) | ≈ 5,5 Go | ≈ 10 Go | |
| Système, Docker, journaux, WAL de PostgreSQL | ≈ 15 Go | ≈ 15 Go | |
| Marge de travail (réimport d'une source à côté de l'ancienne, VACUUM, réindexation) | ≈ 15 Go | ≈ 75 Go | la moitié de la base |
| Une sauvegarde locale compressée | ≈ 8 Go | ≈ 45 Go | à doubler hors du VPS |

### 6.3 Scénarios

| Scénario | Ce qui est sur le VPS | Disque | RAM conseillée | Plan Hostinger |
| --- | --- | --- | --- | --- |
| **A. Index seuls** (ce que prévoit le [modèle](modele.md)) | index, détection, serveur MCP ; base et brut sur une autre machine | ≈ 35 Go (Occitanie), ≈ 50 Go (France) | 4 à 8 Go | KVM 2 actuel |
| **B. Occitanie complète, brut effacé après import** | base, index, détection, marge, une sauvegarde | **≈ 75 Go** | 8 Go minimum, 16 Go confortable | KVM 2 (100 Go) tout juste ; KVM 4 recommandé |
| **C. Occitanie complète, brut gardé, filiation** | B + brut + millésime précédent | **≈ 110 Go** | 16 Go | **KVM 4** (200 Go) |
| **D. France complète, brut hors VPS** | base, index, détection, marge, une sauvegarde | **≈ 310 Go** | 32 Go | **KVM 8** (400 Go) |
| **E. France complète, brut gardé** | D + brut | ≈ 490 Go | 32 Go | au-delà du KVM 8 : brut sur stockage objet |

Offres relevées sur hostinger.com le 5 décembre 2026 (prix sur 24 mois, hors taxes, renouvellement plus cher) : KVM 2 = 2 vCPU, 8 Go, 100 Go NVMe, 8,79 $/mois ; KVM 4 = 4 vCPU, 16 Go, 200 Go, 12,99 $/mois ; KVM 8 = 8 vCPU, 32 Go, 400 Go, 25,99 $/mois.

**Pourquoi la RAM compte autant que le disque.** Les jointures du pivot (parcelle × bâtiment, parcelle × CoSIA, parcelle × zonage) se font sur des millions de polygones. Avec 8 Go, PostgreSQL et le service YOLO se partagent la mémoire, et une jointure sur un département entier risque de passer sur disque. Les 4 vCPU du KVM 4 permettent aussi de faire tourner le YOLO sans bloquer les requêtes MCP.

**Recommandation.** Passer au **KVM 4** pour le pilote Occitanie (scénario C). Il laisse de la place pour garder le brut, refaire un import et tester la France sur deux ou trois départements de plus. Le KVM 8 ne se justifie qu'au moment d'étendre à toute la France, et même alors le brut doit partir hors du VPS.

### 6.4 Deux niveaux : stocké et à la demande (décision du 5 décembre 2026)

**Règle retenue** : on stocke les critères qui filtrent ou classent dans les [requêtes de référence](../cadrage.md), plus toutes les sources nationales légères (moins de 1 Go compressé pour la zone). Le reste est lu **à la demande** par l'outil MCP `enrichir` (la BD ORTHO par `détecter`), sur un objet ou sur le top N d'une recherche, dans les services publics de la Géoplateforme ou par API. Chaque résultat est écrit comme un fait, comme pour la détection : la base s'enrichit à mesure qu'elle sert.

| Niveau | Sources | Comment |
| --- | --- | --- |
| **Stocké** (tri de masse et fiche) | cadastre, BD TOPO (classes utiles), RNB, BAN, ADMIN EXPRESS, DGFiP personnes morales, Sirene et sa géolocalisation, Overture, postes Enedis, registre national, ORE, OpenPVMapper, OSM (base séparée), PVGIS (grille), GPU (zonage, servitudes, ZAC), Mérimée, Géorisques, Cartofriches, DVF et ses statistiques, Sitadel, DPE (colonnes utiles), INPN et ZAER | téléchargement, import PostGIS, mise à jour au rythme de la source (§ 7) |
| **À la demande** | **CoSIA** (végétation, ligneux, imperméable) | service WMS-R de la Géoplateforme, couche `IGNF_COSIA_2024-2026` : une image PNG sur l'emprise de la parcelle, puis comptage des pixels par couleur de classe dans le contour. Testé le 5/12/2026 sur 200 × 200 m à Toulouse : réponse en PNG de 60 Ko, classes lisibles. |
| | **Pente et orientation des toitures** | même service, couche `ELEVATION.ELEVATIONGRIDCOVERAGE.HIGHRES.MNS` : le service annonce un TIFF « style normal pour des valeurs brutes » (format `image/x-bil;bits=32` disponible) ; calcul de la pente et de l'azimut sur l'emprise du bâtiment |
| | **BD ORTHO pour le YOLO** | extrait par objet (§ 5) ; le WFS `ORTHOIMAGERY.ORTHOPHOTOS.GRAPHE-MOSAIQUAGE:graphe_bdortho` donne la date de prise de vue |
| | **OCS GE** | 1,76 Go pour l'Occitanie : au-dessus du seuil, lue à la demande comme CoSIA |
| | BODACC, dirigeants (RNE, Recherche d'entreprises), contacts (Treg), BDNB | API, par SIREN ou par identifiant RNB |
| | **Capacité d'accueil du poste source** (Caparéseau) | fichier national CSV de Caparéseau, sans compte : `https://www.capareseau.fr/medias/27F7C201-1CD6-C0F6-8293-A6E5539F6A1E` (lu le 5/12/2026 ; point-virgule, deux lignes d'en-tête : codes puis libellés ; une ligne par poste source, clé `Code` à 5 caractères). Colonnes utiles : `INFO_NA` (capacité réservée qui reste à affecter, MW), `GRD1_CDR` (restante sans travaux côté Enedis), `RTE_CDR`, `INFO_FAS3R` (file d'attente), `INFO_ESS3R` (en service), `INFO_QP` (quote-part). Chaîne de lecture : commune du site → poste source de la commune (registre national) → code du poste (rapprochement par le nom, à fiabiliser) → ligne du CSV. Le fichier est relu à chaque fiche avec un cache court en mémoire, jamais écrit en base (décision du 5/12/2026). Positions des postes : jeu Enedis « Postes source et postes de répartition HTA/HTA » (Licence Ouverte). L'identifiant `/medias/…` est lu dans la page du site : sa stabilité n'est pas garantie. |

**Effet sur la place (Occitanie, estimation)** : le brut passe d'environ 29 Go à **environ 15 Go** (CoSIA et OCS GE sortent), la base perd moins de 1 Go, le pic de décompression tombe à environ 5 Go (un département de BD TOPO). Total sur le VPS : **environ 70 Go sans garder le brut, environ 85 Go en le gardant**. Le KVM 2 actuel (100 Go) suffit pour le pilote ; le KVM 4 ou un équivalent (§ 6.3) redevient utile pour la RAM des jointures et pour la France.

**Ce que ce choix introduit** : une dépendance à la disponibilité et aux quotas des services de la Géoplateforme (non vérifiés), un temps de réponse par objet (plusieurs appels pour un top 20), et des faits datés de leur lecture, à rafraîchir quand la source change de millésime.

---

## 7. Mises à jour et millésimes

| Rythme | Sources | Effet sur la place |
| --- | --- | --- |
| Quotidien à hebdomadaire | OSM, DPE, BODACC, RNB | remplacement en place ; OSM et RNB refaits par diff ou par département |
| Mensuel | Sirene, géolocalisation Sirene, Overture, statistiques DVF, Sitadel | remplacement ; Overture renouvelle 6,55 % de ses identifiants par mois |
| Trimestriel | cadastre Etalab, BD TOPO, ADMIN EXPRESS | garder **un** millésime précédent des parcelles pour la filiation |
| Semestriel | DVF, postes Enedis | remplacement |
| Annuel | DGFiP personnes morales (1er janvier), ORE | garder l'année précédente pour dater les changements de propriétaire (≈ 0,4 Go en Parquet) |
| Pluriannuel | BD ORTHO (3 ans par département), CoSIA, OCS GE | rien à garder côté VPS, hormis les détections |

Le [modèle](modele.md) prévoit d'archiver le brut « par source et par millésime, avec une copie de la licence du jour ». Sur un an, cela représente environ 4 millésimes de cadastre et de BD TOPO, 12 de Sirene : **≈ 60 Go par an pour l'Occitanie, ≈ 300 Go pour la France**. Cet archivage est une raison de plus pour garder le brut hors du VPS.

---

## 8. Points à reprendre

1. **Mesurer au lieu d'estimer** : importer un département (la Haute-Garonne) et relever la taille réelle des tables. Les règles du § 6.1 seront corrigées à partir de cette mesure.
2. **Nombre de parcelles et de bâtiments en Occitanie** : à compter au premier import.
3. **Services de la Géoplateforme** (images, CoSIA, MNS) : résolution servie, quotas et disponibilité, dont dépend tout le niveau « à la demande » (voir § 5 et § 6.4).
4. **Couche Géoplateforme des parkings de plus de 500 m²** : nom de la ressource dans les flux de téléchargement non trouvé ce jour.
5. **Pente et orientation des toitures** : choisir entre un calcul LiDAR HD hors VPS sur les seuls grands bâtiments, ou abandonner l'attribut en V1.
6. **Capacité d'accueil** : le fichier Caparéseau est léger et la Géoplateforme l'affiche, mais RTE demande toujours une autorisation écrite (grt-webmaster-rte@rte-france.com). Les zones en contrainte d'Enedis n'ont toujours aucun fichier téléchargeable.
7. **Stockage des faits** : l'enveloppe par valeur du [modèle](modele.md#lenveloppe-dun-fait) doit être servie par l'API, mais stockée par lot. Ce choix de stockage n'est pas encore écrit dans un ADR.
8. **Changement de plan Hostinger** : vérifier qu'on peut passer du KVM 2 au KVM 4 sans réinstaller le serveur.
9. **Volumes estimés et non relevés** : BAN, Sitadel, Géorisques, WFS du GPU, BODACC, et toutes les valeurs « France » de CoSIA, OCS GE et du cadastre.
