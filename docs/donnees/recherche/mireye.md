# Mireye : comment ils structurent leurs données (étude pour Radianz)

*Consultation du 1er décembre 2026. Documentation publique uniquement : copies Markdown du site www.mireye.com, documentation développeur docs.mireye.ai (42 pages + OpenAPI publiée sur le domaine de la doc), registre MCP officiel et paquet PyPI public `mireye-mcp`. Aucun compte créé, aucun appel à `api.mireye.com`. Mireye précise que les valeurs de ses exemples sont « illustratives ». Les noms de champs, les citations et le JSON sont laissés en anglais.*

---

## 0. L'essentiel

1. **Produit** : « Mireye Earth », une API REST (`https://api.mireye.com/v1/...`) et un serveur MCP hébergé (`https://api.mireye.com/mcp`) qui expose les mêmes opérations. Couverture : États-Unis seulement (les temps de trajet couvrent aussi le Canada). Slogan de llms.txt : « Every fact names its source; when no source supports an answer, the answer is unknown. »
2. **Entité pivot : la parcelle**, identifiée par son numéro cadastral de comté (`parcelnumb`, l'APN), qui n'est unique qu'avec `state2` et `county`/`geoid` (code FIPS). Il n'y a pas d'identifiant de maison ni de bâtiment. Bâtiments, propriétaires, postes électriques ou hôpitaux sont des **attributs aplatis** du point ou de la parcelle (`primary_building_*`, `owner`, `nearest_substation_*`). Seuls les permis de construire (`permit_id`), les bureaux de permis et les entrepreneurs ont un identifiant public.
3. **Trois catalogues plats en snake_case** : Fetch (395 champs publics gratuits, 7 couches, 15 presets), Enrich (581 champs par parcelle, 14 presets) et Search (552 noms filtrables). Les 10 « groupes » de la page d'accueil (Parcels & owners 127, Power grid 83, etc.) sont des sommes de presets Enrich.
4. **Provenance par fait** : l'enveloppe complète n'existe que dans Fetch (`value, unit, source, source_url, confidence, fetched_at, dataset_vintage, ttl_seconds, notes, status`). Enrich renvoie une enveloppe compacte (`value, source, confidence, interpretation_hints, unit`, `flags`) et Search des valeurs nues.
5. **L'absence a un type** : statut `ok` / `absent` / `failed` (avec `retryable`), liste `partial_failures`, `null_meaning` dans le catalogue, mots de couverture `complete` / `partial` / `not_collected` pour les permis. Le principe affiché : « a zero means "unknown", not "none" ».
6. **Sources contradictoires** : la doc ne donne pas de politique générale. En pratique, chaque source garde son propre champ (EIA vs OpenStreetMap, FEMA direct vs FEMA via le fournisseur parcellaire, surface du comté vs surface calculée). S'y ajoutent des `flags` qui abaissent la confiance (`building_record_conflict`) et des règles de départage écrites champ par champ.
7. **D'une adresse à une parcelle** : géocodage, puis exigence de précision « rooftop », puis point-dans-polygone strict, sans recherche du voisin le plus proche. Le statut vaut `matched`, `ambiguous`, `no_match` ou `unavailable`, et un cas ambigu n'est jamais tranché automatiquement.
8. **Recherche** : filtres typés `{field, op, value}`, combinés uniquement par ET. Un état est obligatoire par requête ; comté, ville et polygone sont optionnels. Pages de 1 à 100 résultats (10 par défaut) avec curseur, 600 s maximum par page. Les résultats sont « les premiers trouvés, pas un classement ».
9. **MCP** : 13 outils directs et 3 outils « Agent ». Les outils payants prennent un objet `req` et une `idempotency_key`. Le serveur publie aussi des ressources de catalogue `mireye://…` et des prompts de rapport. Connexion par OAuth 2.1 + PKCE.
10. **Facturation en dollars** : Search par page (0,20 $), Enrich par parcelle (0,02 $, quel que soit le nombre de champs), permis par ligne (0,012 $) ou par parcelle (0,036 $), trajet routier par calcul (0,004 $). Fetch et Geocode sont gratuits. Rien n'est facturé sans résultat, et l'appelant peut fixer un plafond `max_cost_usd` et des clés d'idempotence.
11. **Fraîcheur** : `fetched_at` par valeur (Fetch), `ttl_seconds` indicatif par source (de 1 jour à 1 an), un « batch index refreshed on a daily publish », et une version de données (`as_of`) pour les permis. En revanche, Enrich n'expose aucune date de lecture ni de millésime pour les données parcellaires.
12. **Pour Radianz** : à reprendre, l'enveloppe de fait, le statut tri-état, le catalogue auto-descriptif, la discipline de résolution d'adresse, les erreurs pensées pour les agents et l'économie des appels. À ne pas reprendre pour un modèle multi-pays : les identifiants et nomenclatures US gravés dans les noms de champs, les unités hétérogènes, le propriétaire en clair et le modèle « tout est attribut de la parcelle ». Pour le solaire en toiture et en parking, Bâtiment, Toiture et Parking doivent être des entités à part entière.

---

## 1. Panorama des surfaces d'API

| Surface | Endpoint | Rôle | Prix (plan Free) | Accès |
| --- | --- | --- | --- | --- |
| Fetch | `POST /v1/fetch` | Faits publics en un point ou une adresse, provenance complète | Gratuit | Clé API |
| Batch Fetch | `POST /v1/fetch/batch` | Même sélection de champs sur 25 lieux maximum | Gratuit | Clé API |
| Runs | `POST /v1/runs`, `GET /v1/runs/{id}`, `/events` (SSE), `/artifacts/{csv\|geojson}` | Tâche asynchrone (seul type actuel : `fetch_batch`) | Gratuit | Clé API |
| Geocode | `POST /v1/geocode` | Adresse vers coordonnée, avec la qualité de la coordonnée | Gratuit | Clé API |
| Enrich | `POST /v1/enrich` | Une parcelle (adresse ou point) et les champs choisis | 0,02 $ / parcelle | Conditions acceptées et droits « licenciés » |
| Search | `POST /v1/search` | Parcelles répondant à des filtres | 0,20 $ / page | Idem |
| Proximity | `POST /v1/proximity` (`op` = `distance`, `nearest`, `screen`, `labor_shed`) | Distances et temps de trajet, plus proches, criblage, bassin d'emploi | 0,004 $ / calcul routier ; 0,02 $ / résultat `nearest` ; ligne droite gratuite | Clé API |
| Permits | `POST /v1/permits/search`, `GET /v1/permits?id=`, `POST /v1/permits/stats`, `POST /v1/permits/parcels`, `GET /v1/permits/coverage`, `GET /v1/permits/vocabulary` | Permis de construire | 0,012 $ / permis ; 0,036 $ / parcelle | Licencié, sauf coverage et vocabulary (publics) |
| Field requests | `POST /v1/field-requests`, `GET /v1/field-requests/{id}` | Demander un champ manquant | Gratuit | Clé API |
| Reports | `POST /v1/reports` | Signaler une donnée fausse ou une erreur | Gratuit | Clé API |
| Agent | `POST /v1/agent` (+ suivi des tours) | Tâche en langage naturel qui orchestre Search, Enrich, Fetch et Proximity | Gratuit (seuls les appels de données sont payés) | Clé API |
| Catalogues | `GET /v1/meta/fields`, `GET /v1/enrich/fields`, `GET /v1/search/fields` | Auto-description des champs | Gratuit | Sans clé |
| Tarifs | `GET /v1/meta/plans` | Contrat de prix lisible par machine | — | — |
| Récupération | `GET /v1/operations/{operation_id}` | Relire un résultat payé (30 jours) | — | Clé API |
| x402 Fetch | `POST /v1/x402/fetch` | Fetch payé 0,001 USDC (réseau Base), sans clé ni compte | 0,001 USDC | Paiement x402 |

Endpoints retirés : `/v1/lookup` et `/v1/resolve` (HTTP 410, `endpoint_retired`). `/v1/fetch/quote` reste en compatibilité et renvoie un prix nul.

Positionnement revendiqué dans l'introduction de la doc : « No black-box scores… Every value traces to a record you can fetch again and check » et « Absence is an answer ». La doc ajoute que la plus grande couche du catalogue est « utilities and grid ».

---

## 2. Types d'entités et identifiants (question 1)

### 2.1 Une seule entité de premier rang : la parcelle

Mireye ne publie aucun modèle entité-relation. On le reconstitue à partir des réponses :

- **Parcelle** : objet central de Search et d'Enrich (« 160M+ US parcels »). Les données viennent d'un fournisseur parcellaire sous licence, cité sous l'identifiant anonymisé `PARCEL_VENDOR` (`source_short_name` : « County records »).
  - *Inférence non confirmée par la doc* : les noms `parcelnumb`, `saddno`, `mailadd`, `lbcs_*`, `usps_vacancy`, `dpv_status`, `rdi`, `placekey`, `precisely_id`, `roughness_rating` et `insite_score`, ainsi que le préfixe `pvd_` (« parcel vendor »), reprennent le schéma standard de l'agrégateur américain Regrid, dont les champs calculés sont préfixés `ll_`.
- **Permis de construire** : deuxième entité avec un identifiant. `permit_id` vaut `pmt_` + code d'état + 24 caractères hexadécimaux (ex. `pmt_tx_0a1b2c3d4e5f60718293a4b5`), « Stable while the permit stays in the data ». Le permis est rattaché à une parcelle par `parcel {parcel_id, join, confidence}`.
- **Bureau de permis** : `office_id` / `authority_id` (ex. `tx:place:70808`), de type `city` ou `county_unincorporated`.
- **Entrepreneur** : `contractor_id` (ex. `ct:TX:7954f6ae5cec`).
- **Tout le reste est un attribut**. Bâtiment, propriétaire, poste, ligne, centrale, hôpital ou zone inondable ne sont jamais des objets dotés d'un identifiant propre. Exception : l'identifiant de la source est parfois recopié comme valeur, par exemple `nearest_cms_hospital_ccn`, `nearest_usgs_gage_id`, `pm25_annual_monitor_aqs_site_id`, `nearest_antenna_structure_owner` (numéro FCC ASR), `opportunity_zone_tract_geoid`, ou `attributes.place_id` des lieux renvoyés par `nearest` avec `@places`.
- **Identifiants opérationnels** (pas des entités métier) : `operation_id` (`op_` + 64 hexadécimaux, reçu de facturation), `request_id` (`req_…`), `run_id` (`run_…`), demande de champ (`fr_…`), conversation de l'Agent (`c_…`), tour (`t1`), table de résultat (`t1.s2`), offre (`of_…`).
- **Pas d'identifiant de maison ni de bâtiment.** `primary_building_*` décrit « a building whose footprint lies mostly inside the matched parcel » (source Overture Buildings), sans identifiant. Dans Fetch, c'est « the building containing (or nearest to) the queried point ».

### 2.2 Identifiants de parcelle

| Clé | Type | Rôle et remarque |
| --- | --- | --- |
| `parcelnumb` | string | « Primary county assessor parcel number ». Pas unique au niveau national : « APNs repeat across counties, so keep `state2` and `county` with it. » |
| `state2` | string | Code d'état à 2 lettres. Obligatoire dans Search. |
| `county`, `geoid` | string | Nom du comté et « Combined state and county FIPS identifier » (5 chiffres, zéro initial conservé). |
| `parcelnumb_no_formatting`, `alt_parcelnumb1..3`, `state_parcelnumb`, `account_number`, `tax_id` | string | Variantes de l'APN et identifiants fiscaux. |
| `placekey`, `precisely_id` | string | Identifiants d'adresse de tiers (Placekey, Precisely). |
| `parcel_id` | UUID en minuscules | N'apparaît que dans l'API Permits. La page *Permits parcels* dit « Get them from `parcel.parcel_id` of a permit record, or from Enrich or Search », mais aucun champ `parcel_id` ne figure dans les catalogues Enrich et Search. La doc se contredit sur ce point. |
| `geometry` (Enrich), `parcel_boundary_geojson`, `parcel_geometry_wkt` (sorties Search) | object / string | Contour WGS84 (Polygon ou MultiPolygon). |
| `lat`, `lon` (Enrich) | string, degrees | « Parcel representative latitude; centroid or interior fallback ». |

**Identité composite.** Pour rapprocher un résultat Search d'un résultat Enrich, la doc demande de comparer `parcel_match.parcel.parcelnumb` et `address`, ainsi que `state2` et `geoid`. Elle précise : « A nearby coordinate or a matching APN alone does not prove it is the same parcel. »

Enrich prend « an address or a coordinate, not an APN ». On peut en revanche filtrer Search sur `parcelnumb`.

### 2.3 L'adresse normalisée

**Géocodage.** Il est confié à un fournisseur commercial (`provider: "commercial"`) et renvoie un bloc `geocode` :

| Clé | Contenu |
| --- | --- |
| `normalized_address` | Ce que le géocodeur a réellement apparié |
| `accuracy` | Similarité de 0 à 1 ; en dessous de 0,8, refus |
| `accuracy_type` | `rooftop`, `nearest_rooftop_match`, `point`, `range_interpolation`, `intersection`, `street_center` ; `place`, `county` et `state` sont rejetés |
| `match_type` | ex. `building_centroid` |
| `source` | ex. « City of New York », « TIGER/Line® from the US Census Bureau » |
| `parcel_grade` | `true` seulement pour `rooftop` |
| `precision_note` | Avertissement en clair |

**Adresse côté parcelle.**
- Adresse de situation découpée : `address`, `saddno`, `saddpref`, `saddstr`, `saddsttyp`, `saddstsuf`, `sunit`, `scity`, `szip`, `szip5`.
- Adresse postale du propriétaire : `mailadd`, `mail_addno`, …, `mail_zip`.
- Contrôles USPS : `dpv_status`, `dpv_codes`, `rdi`, `cass_errorno`, `usps_vacancy`.
- Valeur brute du comté : `original_address` (« County site components preserved in source encoding »).

**Refus explicites.**
- Boîte postale : `address_form_unsupported`.
- Adresse trop vague (centroïde de ZIP, de ville ou de comté) : `address_too_coarse`.
- Similarité inférieure à 0,8.
- Résultat hors des États-Unis (« 10 Downing Street, London » était devenu un toit de Charleston, Virginie-Occidentale).

### 2.4 Coordonnées et point d'analyse

Toutes les réponses distinguent trois points :
- `lat` / `lng` : la requête telle qu'envoyée.
- `resolved_location {lat, lng, source: coordinate|address}` : « It names the point the response actually answered about… A wrong-place answer is only catchable if the place is stated. »
- `analysis_point {lat, lng, method, source}` : le point réellement utilisé pour les champs ponctuels.
  - Enrich : `method` = `stored_parcel_centroid` ou `input_fallback`, `source` = `parcel_centroid`, `geocoded_address` ou `input_coordinate`.
  - Search : `method: "parcel_stored_lat_lon"`, avec la mention « the point is not guaranteed to be inside the boundary ».

Règle explicite : « Point-based fields describe `analysis_point`, not every point on the parcel. Parcel calculations describe the whole boundary. »

Enveloppe géographique : lat ∈ [18, 72] et lng ∈ [-180, -65], plus un rectangle pour les Aléoutiennes occidentales. Hors de ces bornes : `400 coord_out_of_bounds`.

### 2.5 D'une adresse ou d'un point à la parcelle (Enrich)

1. **L'adresse est géocodée.** Seule une précision `rooftop` peut sélectionner une parcelle. Sinon la réponse est un `no_match` non facturé avec sa raison (« Address resolved only to range_interpolation; not precise enough to select a parcel. »).
2. **Le point est croisé strictement avec les contours** (`match_type: exact_intersect`, `match_distance_m: 0`). « Nearest-parcel radius lookup is not supported » (`parcel_match_radius_m` vaut toujours 0).
3. **Plusieurs parcelles au même point** (copropriétés, lots superposés) donnent `ambiguous` avec la liste `candidates`. Exception : si l'adresse contient un numéro d'unité (`Unit`, `Apt`, `Ste`, `#`) qui désigne exactement un candidat, celui-ci est retenu avec `match_type: unit_address`.
4. **Statuts possibles** : `matched` (champs renvoyés), `ambiguous`, `no_match` et `unavailable`. Les trois derniers renvoient `fields: {}` et ne sont pas facturés. Consigne : « Never pick an `ambiguous` candidate automatically. Ask the user. »
5. **Permis et parcelles** sont liés par `link_method` (ou `join`) : `parcel_id` (le permis cite le numéro de parcelle), `point_in_parcel` ou `address`. Chaque lien porte une confiance `high` ou `medium` et un `link_confidence` mesuré sur un échantillon national contrôlé à la main.

**Historique.** L'ancien outil `mireye_lookup` (« Resolve a Location to Canonical Join Keys ») transformait une adresse, une paire « lat,lng » ou un APN en clés de jointure canoniques : coordonnée, adresse résolue, parcelle (id, contour, propriétaire), point intérieur garanti (`interior_point_lat/lng`) et codes de juridiction. Il est retiré au profit d'Enrich, Fetch et Geocode.

### 2.6 Propriétaires et organisations

- **Aucune entité Organisation.** `owner`, `owner2..4`, `ownfrst`, `ownlast`, `owntype`, `unmodified_owner`, `previous_owner`, `careof` et `mailadd` sont de simples chaînes sur la parcelle.
- **Regroupements de propriétés** :
  - `owner_assemblage` (object, source `MIREYE_EARTH`) : « connected-component member IDs/count/acres with identity, representative owner and state/county/vintage ».
  - Filtre Search `mailadd` avec l'opérateur `match` : recherche floue sur l'adresse postale, pour retrouver les autres parcelles d'un même propriétaire.
  - L'Agent propose un mode « Research an owner ».
- **Valeurs vides.** Un propriétaire noté « UNKNOWN » ou « N/A » par le comté est traité comme une absence de valeur.
- **Données de contact exclues.** Une demande de champ « owner's phone number » est rejetée avec le code `pii_contact` et renvoyée vers un produit distinct (`mireye-contact`, outil `resolve_contacts`).

### 2.7 Correspondance avec les entités canoniques de Radianz

| Entité Radianz | Équivalent chez Mireye | Observation |
| --- | --- | --- |
| Parcelle | Parcelle (APN + état + comté) | Entité pivot |
| Bâtiment | `primary_building_*` (Overture), attributs de comté (`yearbuilt`, `area_building`, `numstories`, `struct`…), `pvd_bldg_count`, `pvd_bldg_footprint_sqft` | Attributs sans identifiant |
| Toiture | Aucun champ | Pas de surface, pente, orientation ni ombrage de toit |
| Parking | Aucun champ | — |
| Organisation | Chaîne `owner` et `owner_assemblage` | Pas d'identifiant d'entreprise |
| Établissement | Aucun (seulement des POI Overture `nearest_*_name`) | — |
| Adresse | Adresse de situation + géocodage | Pas d'identifiant d'adresse propre (Placekey et Precisely en attributs) |
| Unité administrative | `state2`, `county`, `geoid`, `census_tract`, `census_block`, `political_*`, `tract_geoid` | Codes US (FIPS, Census) |
| Poste électrique | `nearest_substation_*` (EIA), `nearest_osm_substation_*` (OpenInfraMap), ensemble `@substations` dans Proximity | Uniquement « le plus proche » |
| Ligne électrique | `nearest_transmission_line_*`, `nearest_osm_transmission_line_*`, `transmission_lines_within_radius_count` | Idem |
| Capacité réseau | `interconnection_queue_active_capacity_*_mw` (file d'attente LBNL agrégée par comté) | Pas de capacité d'accueil par poste ou départ |
| Installation de production | `nearest_power_plant_*`, `nearest_proposed_generator_*`, `nearest_utility_solar_facility_*`, `nearest_wind_turbine_*` | — |
| Zone réglementaire | `zoning*`, `fema_*`, `within_floodplain_polygon`, `intersects_protected_area`, `air_quality_*`, `special_use_airspace_type`… | Booléens et codes |
| Occupation du sol | `lcms_class`, `land_use_class`, `cdl_class`, `tree_canopy_pct`, `lbcs_*` | — |
| Transaction | `saledate`, `saleprice`, `last_ownership_transfer_date`, `previous_owner` | Dernière vente seulement |
| Autorisation d'urbanisme | Entité Permis (`permit_id`) et agrégats `parcel_permit_*` | Seule entité de type « événement » |
| Ensoleillement | `ghi_annual_kwh_m2_day`, `dni_annual_kwh_m2_day`, `pv_specific_yield_kwh_per_kw`, `poa_irradiance_optimal_tilt_kwh_m2_yr`… | Au point, grilles d'environ 4 km |
| Imagerie | `ndvi_current`, `ndvi_change_5y` (Sentinel-2) | Pas d'imagerie brute |
| Altimétrie | `elevation` (Fetch), `slope_degrees`, `parcel_slope_*`, `highest_parcel_elevation`, `lowest_parcel_elevation` | — |
| Point d'intérêt | `nearest_<catégorie>_distance_m` / `_name` (Overture Places), `@places` dans Proximity | — |

---

## 3. Structure du catalogue de champs (question 2)

### 3.1 Trois catalogues, plus les permis

| Catalogue | Taille | Regroupement | Auto-description |
| --- | --- | --- | --- |
| Fetch (public, gratuit) | 395 champs, schéma 0.20.0 | 7 couches : `terrain`, `land_cover`, `built_environment`, `utilities`, `parcels`, `climate`, `hazards`. 15 presets d'usage : `terrain`, `flood_risk`, `wildfire_underwrite`, `land_cover`, `site_selection`, `building_lookup`, `points_of_interest`, `utilities`, `boundaries`, `solar_siting`, `wind_siting`, `storage_siting`, `data_center_siting`, `grid_interconnect`, `natural_hazard` | `GET /v1/meta/fields` |
| Enrich (parcelle, payant) | 581 champs | 14 presets dans un ordre fixe : `parcel` 89, `zoning` 16, `buildings` 21, `valuation` 12, `legal` 10, `power` 83, `access` 89, `water` 21, `terrain` 27, `environment` 39, `climate` 28, `hazards` 83, `market` 43, `constraints` 27 | `GET /v1/enrich/fields` |
| Search | 552 noms filtrables : 161 « Parcel attributes », 390 « Site calculations », 1 filtre spatial `geometry`. Tout champ Enrich est accepté en sortie | Pas de presets | `GET /v1/search/fields` |
| Permis | 9 champs `parcel_permit_*` hors presets, une fiche permis d'environ 50 clés, 8 sorties `permits_*` du filtre Search | — | `GET /v1/permits/vocabulary` |

**Constats tirés de la comparaison des listes de la doc (calculs de l'auteur) :**
- 15 champs Fetch n'existent pas dans Enrich, dont `elevation`, `nfhl_flood_zone`, `flood_zone_subtype`, `tract_geoid` et `in_opportunity_zone`. À l'inverse, 201 champs Enrich n'existent pas dans Fetch : surtout les attributs de parcelle et les calculs sur le contour.
- 29 champs Enrich (calculs sur contour `parcel_*`, `owner_assemblage`, `assessed_value_estimate`) peuvent être demandés en sortie de Search mais pas servir de filtre ; 581 − 29 = 552, le nombre de noms filtrables.
- Les 10 groupes de la page d'accueil reconstituent exactement les presets Enrich :

| Groupe affiché | Champs | Presets Enrich correspondants |
| --- | --- | --- |
| Parcels & owners | 127 | parcel + zoning + valuation + legal |
| Hazards & climate | 111 | hazards + climate |
| Buildings & roads | 101 | buildings + access, moins 9 champs haut débit (21 + 80) |
| Power grid | 83 | power |
| Environment | 66 | environment + constraints |
| People & economy | 43 | market |
| Terrain & soil | 27 | terrain |
| Water | 21 | water |
| Broadband | 9 | `fiber_*`, `mobile_5g_coverage_class`, antennes FCC |
| Permits | 60 | Aucune liste publiée de ces 60 champs |

### 3.2 Conventions de nommage

**Forme générale.**
- snake_case strict, imposé par le schéma : `"pattern": "^[a-z][a-z0-9_]*$"` sur les noms de champs Search.
- **Pas de chemins pointés** : l'espace de noms est plat. Les structures passent par des valeurs de type `object` ou `array` (`parcel_frontage_ft_by_class`, `parcel_permit_latest`, `owner_assemblage`, `parcel_constraint_zones`). Dans les réponses, chaque fait est une clé de la map `fields`.
- **Unité en suffixe** : `_m`, `_kv`, `_mw`, `_pct`, `_usd`, `_ft`, `_cm`, `_degc`, `_ms` (m/s), `_db`, `_kwh_m2_day`, `_usd_per_mwh`, `_per_km2`, `_g`, `_mph`.

**Motifs récurrents.**

| Motif | Exemples |
| --- | --- |
| Objet le plus proche, décliné sur plusieurs champs (« the same nearest… ») | `nearest_substation_distance_m`, `nearest_substation_max_voltage_kv`, `nearest_power_plant_primary_fuel` |
| Comptages dans un rayon, avec le rayon publié à part | `wetlands_within_500m_count`, `substations_within_radius_count` + `substations_radius_m`, `osm_grid_search_radius_m` |
| Booléens d'appartenance | `intersects_wetland`, `within_floodplain_polygon`, `in_karst_area`, `is_cultivated` |
| Calcul sur le contour entier | `parcel_slope_pct_mean`, `parcel_flood_sfha_fraction`, `parcel_constraint_clear_acres` |
| Échelle géographique de la donnée | `primary_building_*`, `tract_*` (secteur de recensement), `county_*` |
| Adresses | `mail_*` (postale), `sadd*` (situation) |

**Quand deux sources décrivent la même chose, le nom porte la source :**
- `nearest_osm_*` (OpenInfraMap) et `nearest_transmission_line_*` (EIA/HIFLD) ;
- `nfhl_flood_zone` (FEMA direct) et `fema_flood_zone` (via le fournisseur parcellaire) ;
- `nearest_cms_hospital_*` (CMS) et `nearest_hospital_*` (Overture) ;
- `pvd_*` (calculé par le fournisseur) et la valeur déclarée par le comté.

**Triplets valeur / classe / base.** Exemple : `nearest_transmission_line_voltage_kv`, `nearest_transmission_line_voltage_class` (une bande, « A range, not a point value ») et `nearest_transmission_line_voltage_basis` (`numeric`, `class_band` ou `not_published`).

**Nature de la valeur dans la description** : « DERIVED … (formula v1: …) », « MODELED », « Vendor heuristic ».

### 3.3 Types et unités

**Types.** Fetch utilise `float`, `int`, `bool` et `string` (plus quelques `str`) ; Enrich et Search ajoutent `object` et `array`. Les dates sont en `YYYY-MM-DD`, les horodatages en ISO 8601 UTC. Les montants sont en dollars (« USD dollars (not cents) »), les coordonnées en degrés décimaux WGS84, et les positions GeoJSON en `[lng, lat]`.

**Unités.** L'unité est une chaîne libre dans la clé `unit` (null pour les énumérations, booléens et textes). Le catalogue annonce « SI unit », mais il mélange SI et unités US (`acres`, `ft2`, `ft`, `feet`, `mph`) et n'est pas homogène :

| Même grandeur, écritures différentes | Autres unités présentes |
| --- | --- |
| `meters` / `m` | `square_meters` |
| `kilovolts` / `kV` | `kWh/m2/day` |
| `megawatts` / `MW` | `USD/MCF` |
| `percent` / `pct` | `kgCO2e/MWh` |
| `acre` / `acres` | `cubic feet per second` |
| `centimeters` / `cm` | `fraction` |

**Énumérations.** Elles sont décrites en texte (`grading_difficulty_class` : flat / moderate / difficult) ou reprennent les codes de la source (`wetland_subtype` : `PFO1A`).

### 3.4 Métadonnées d'un champ dans le catalogue

| Clé | Présente dans | Rôle |
| --- | --- | --- |
| `name`, `type`, `unit`, `description` | Fetch, Enrich, Search | Définition |
| `layer` | Fetch | Couche (7 valeurs) |
| `presets` | Fetch, Enrich | Bundles qui incluent le champ |
| `interpretation_hints` | Fetch, Enrich, Search | Mode d'emploi pour l'agent (seuils, pièges, combinaisons) |
| `nullable`, `null_meaning` | Fetch, Enrich, Search | Un null est-il légitime, et que signifie-t-il (ex. « no wetland within the search radius ») |
| `source`, `source_short_name` | Fetch, Enrich, Search | Identifiant de source et nom court lisible (« FEMA flood maps ») |
| `source_url`, `ttl_seconds`, `billing` | Fetch | Citation, durée de cache conseillée, prix unitaire |
| `derivation` | Fetch | « Formula, version and input fields for a field composed from others » |
| `label`, `priority` | Fetch, Enrich, Search | En-tête de colonne et rang d'affichage |
| `filter_ops`, `returnable` | Search | Opérateurs acceptés ; utilisable en sortie |

Extrait verbatim de `GET /v1/search/fields` (source : https://docs.mireye.ai/api-reference/get-search-fields.md) :

```json
{
  "version": "0.20.0",
  "pricing": {
    "currency": "USD",
    "unit": "query",
    "price_usd": "0.20",
    "plan_prices_usd": {"build": "0.18", "free": "0.20", "growth": "0.15"},
    "charged_when": "Once per completed page, including a valid page with zero matches. Every requested field is included."
  },
  "fields": [
    {
      "name": "parcel_boundary_geojson",
      "type": "string",
      "unit": null,
      "description": "Full GeoJSON Polygon/MultiPolygon of the matched parcel (WGS84), encoded as a JSON string.",
      "interpretation_hints": "One uniquely intersecting parcel, preserving all polygon parts and holes. No nearest fallback. A multi-parcel site requires separate assembly.",
      "null_meaning": "No unique parcel at the point, or the matched record lacks this attribute. Storage or parse failures carry failed status.",
      "nullable": true,
      "source": "PARCEL_VENDOR",
      "label": "Parcel boundary",
      "priority": 97,
      "source_short_name": "County records",
      "filter_ops": [],
      "returnable": true
    },
    {
      "name": "pvd_gisacre",
      "type": "float",
      "unit": "acres",
      "description": "Parcel vendor area calculated from parcel boundary",
      "interpretation_hints": "Parcel vendor area calculated from parcel boundary",
      "null_meaning": null,
      "nullable": true,
      "source": "PARCEL_VENDOR",
      "label": "Acres",
      "priority": 20,
      "source_short_name": "County records",
      "filter_ops": ["eq", "ne", "lt", "lte", "gt", "gte", "in", "between"],
      "returnable": true
    }
  ]
}
```

**Le catalogue est géré comme du code.** Section « Adding fields » du catalogue Fetch :
- un fichier `catalog/sources/<source-id>/fields.yaml` par source, avec un « driver map » complet et un `attribute_path` qui « terminates at a `Field_[T]` wrapper » ;
- les bundles dans `catalog/presets.yaml` ;
- un « compile/codegen » qui régénère la doc et les artefacts.

L'ajout de champs ne change pas la version du protocole : les clients découvrent les nouveautés par l'ETag du catalogue.

### 3.5 Champs représentatifs par groupe

Types, unités et sources sont recopiés de la doc ; les descriptions sont résumées en français.

**Parcels & owners** (presets `parcel`, `zoning`, `valuation`, `legal`)

| Champ | Type | Unité | Source | Sens |
| --- | --- | --- | --- | --- |
| `parcelnumb` | string | | PARCEL_VENDOR | APN principal du comté |
| `geoid` | string | | PARCEL_VENDOR | FIPS état + comté |
| `owner` | string | | PARCEL_VENDOR | Propriétaire principal enregistré |
| `mailadd` | string | | PARCEL_VENDOR | Adresse d'envoi des avis au propriétaire |
| `owner_assemblage` | object | | MIREYE_EARTH | Composante connexe des parcelles du même propriétaire |
| `pvd_gisacre` / `gisacre` | float | acres | PARCEL_VENDOR | Surface calculée sur le contour / surface déclarée par le comté |
| `geometry` | object | | PARCEL_VENDOR | Polygone ou MultiPolygone WGS84 |
| `zoning` / `zoning_type` | string | | PARCEL_VENDOR | Code de zonage local / catégorie normalisée |
| `parval` | float | USD | PARCEL_VENDOR | Valeur totale fixée par le comté |
| `saledate` / `saleprice` | string / float | — / USD | PARCEL_VENDOR | Dernière vente |

**Buildings & roads** (preset `buildings`, plus `access` hors haut débit)

| Champ | Type | Unité | Source | Sens |
| --- | --- | --- | --- | --- |
| `yearbuilt` | int | | PARCEL_VENDOR | Année de construction (comté) |
| `area_building` | int | ft2 | PARCEL_VENDOR | Surface bâtie selon le comté (« inclusions vary ») |
| `numstories` | float | | PARCEL_VENDOR | Nombre d'étages, parfois fractionnaire |
| `pvd_bldg_footprint_sqft` | int | ft2 | PARCEL_VENDOR | Emprise cumulée des bâtiments de la parcelle |
| `primary_building_footprint_sqm` | float | square_meters | OVERTURE_BUILDINGS | Emprise du bâtiment principal |
| `primary_building_height_m` | float | meters | OVERTURE_BUILDINGS | Hauteur du bâtiment principal |
| `primary_building_overture_class` | string | | OVERTURE_BUILDINGS | Catégorie (résidentiel, commercial, industriel…) |
| `nearest_major_road_distance_m` | float | meters | OVERTURE_TRANSPORTATION | Distance à la route principale la plus proche |
| `parcel_frontage_ft_by_class` | object | ft | OVERTURE_TRANSPORTATION | Linéaire de façade sur route, par classe de voie |
| `nearest_road_surface` | string | | OVERTURE_TRANSPORTATION | Revêtement de la route la plus proche |

**Power grid** (preset `power`)

| Champ | Type | Unité | Source | Sens |
| --- | --- | --- | --- | --- |
| `electric_utility_service_territory` | string | | EIA_POWER | Distributeur dont la zone de desserte contient le point |
| `nearest_substation_distance_m` | float | meters | EIA_POWER | Distance au poste le plus proche (couche ≥ 69 kV) |
| `nearest_substation_max_voltage_kv` | float | kV | EIA_POWER | Tension maximale de ce poste |
| `nearest_transmission_line_voltage_kv` | float | kilovolts | EIA_ATLAS | Tension de la ligne la plus proche (null si non publiée) |
| `nearest_transmission_line_voltage_basis` | string | | EIA_ATLAS | `numeric`, `class_band` ou `not_published` |
| `nearest_osm_substation_100kv_distance_m` | float | meters | OPENINFRAMAP_OSM | Poste cartographié ≥ 100 kV le plus proche (25 km maximum) |
| `interconnection_queue_active_capacity_county_mw` | float | MW | LBNL_QUEUED_UP | MW en file d'attente active dans le comté |
| `pv_specific_yield_kwh_per_kw` | float | kWh/kW | NREL_PVWATTS_V8 | Productible PV modélisé |
| `onsite_solar_potential_mwac_low` | float | MWac | MIREYE_DERIVED_SITING | « DERIVED … formula v1: parcel acres / 10 ac/MWac » |
| `transmission_line_distance` | float | meters | PARCEL_VENDOR | Distance du contour de la parcelle à une ligne HIFLD |

**Hazards & climate** (presets `hazards` et `climate`)

| Champ | Type | Unité | Source | Sens |
| --- | --- | --- | --- | --- |
| `within_floodplain_polygon` | bool | | FEMA_NFHL | Point dans une zone inondable réglementaire (SFHA) |
| `fema_flood_zone` | string | | PARCEL_VENDOR | Zone FEMA associée à la parcelle par le fournisseur |
| `parcel_flood_sfha_fraction` | float | fraction | MIREYE_EARTH | Part de la parcelle en SFHA (0 à 1) |
| `coastal_high_hazard` | bool | | FEMA_NFHL | Zone côtière de type V |
| `seismic_design_category` | string | | USGS_DESIGNMAPS_ASCE7 | Catégorie sismique ASCE 7-22 (A à F) |
| `design_wind_speed_mph` | float | mph | NOAA_ASCE_WIND_VECTORS | Vent de calcul ASCE 7-22 |
| `hail_annual_frequency` | float | | FEMA_NRI | Fréquence annuelle de grêle (secteur de recensement) |
| `fire_hazard_severity_zone_class` | string | | CALFIRE_FHSZ | Zonage incendie, Californie seulement |
| `ghi_annual_kwh_m2_day` | float | kWh/m2/day | NREL_SOLAR_RESOURCE_V1 | Irradiation globale horizontale |
| `mean_annual_snow_cover_days` | int | days | NSIDC_MODIS_SNOW_COVER_DURATION | Jours d'enneigement par an |

**Terrain & soil** (preset `terrain`)

| Champ | Type | Unité | Source | Sens |
| --- | --- | --- | --- | --- |
| `slope_degrees` | float | degrees | USGS_3DEP | Pente au point d'analyse |
| `aspect_cardinal` | string | | USGS_3DEP | Orientation de la pente (N, NE…) |
| `parcel_slope_pct_mean` | float | percent | MIREYE_EARTH | Pente moyenne de la parcelle (grille de 30 m) |
| `parcel_slope_frac_over_15pct` | float | fraction | MIREYE_EARTH | Part de la parcelle au-delà de 15 % de pente |
| `highest_parcel_elevation` | float | meters | PARCEL_VENDOR | Altitude maximale sur la parcelle |
| `soil_hydrologic_group` | string | | USDA_SSURGO | Groupe hydrologique du sol |
| `soil_drainage_class` | string | | USDA_SSURGO | Classe de drainage |
| `bedrock_depth_cm` | float | centimeters | USDA_STATSGO | Profondeur du substratum |
| `grading_difficulty_class` | string | | MIREYE_DERIVED_SITING | Difficulté de terrassement (règle dérivée de la pente) |
| `prime_farmland_classification` | string | | USDA_SSURGO | Qualité agricole du sol |

**Permits** (champs Enrich `parcel_permit_*`, source `MIREYE_PERMITS`, hors presets)

| Champ | Type | Sens |
| --- | --- | --- |
| `parcel_permit_coverage` | object | `{coverage, note}` : jusqu'où les données couvrent la parcelle. À lire en premier |
| `parcel_permit_count` | integer | Permis liés à la parcelle, tous types de travaux |
| `parcel_permit_solar_count` | integer | Dont ceux marqués `solar` |
| `parcel_permit_roof_count` | integer | Dont ceux marqués `roof` |
| `parcel_permit_latest_date` + `parcel_permit_latest_date_precision` | string | Date la plus récente, précision `day`, `month` ou `year` |
| `parcel_permit_tags` | object | Par étiquette : `count`, `latest_date`, `confidence` |
| `parcel_permit_latest` | object | Dernier permis : `permit_id`, `status`, `category`, `work_tags`, `link_method`, `link_confidence`… |

La fiche permis de l'API Permits contient notamment `permit_id`, `office_id`, `status` (`in_review`, `active`, `final`, `inactive`, `unknown`), `status_original`, `work_tags`, `work_tag_confidence`, `valuation_usd` et `valuation_flag`, `fees_usd`, `contractor_name`, `date_precision`, `date_flags`, `parcel {parcel_id, join, confidence}` et `source {citation_url, attribution}`. Le filtre Search ajoute les sorties `permits_matched`, `permits_latest_date`, `permits_link_confidence` et `permits_as_of`. Le vocabulaire des types de travaux est hiérarchique (`electrical` contient `solar`, `ev_charger`, `battery`, `electric_meter`).

**Environment** (presets `environment` et `constraints`)

| Champ | Type | Unité | Source | Sens |
| --- | --- | --- | --- | --- |
| `intersects_wetland` | bool | | USFWS_NWI | Point situé dans une zone humide inventoriée |
| `wetland_fraction_of_parcel` | float | | USFWS_NWI | Part de la parcelle en zone humide |
| `intersects_protected_area` | bool | | USGS_PADUS | Point dans une aire protégée |
| `protected_area_gap_status` | int | | USGS_PADUS | Niveau de protection GAP (1 à 4) |
| `intersects_critical_habitat` | bool | | USFWS_CRITHAB | Habitat critique d'espèce protégée |
| `tree_canopy_pct` | float | percent | USFS_NLCD_TCC | Couvert arboré |
| `cdl_class` | string | | USDA_CDL | Culture ou occupation du sol au point |
| `developable_acres_proxy` | float | acre | MIREYE_DERIVED_SITING | Surface moins zones humides ; « NOT a survey or buildable-area determination » |
| `parcel_constraint_clear_acres` | float | acres | MIREYE_EARTH | Surface libre après retrait des contraintes |
| `parcel_constraint_zones` | object | | MIREYE_EARTH | Morceaux fatal / flag / unknown / clear, avec géométrie et « cited drivers (gate,value,threshold,source) » |

Les autres groupes en bref :
- **Water** : `within_water_service_area`, `water_system_name`, `within_sewer_service_area`, `nearest_wastewater_plant_*`.
- **Broadband** : `fiber_broadband_available`, `fiber_provider_count`, `mobile_5g_coverage_class`.
- **People & economy** : statistiques de recensement par comté et par secteur (`county_population`, `tract_median_home_value`…).

### 3.6 Champs dérivés et calculs sur la parcelle

**Quatre sources « maison » :**
- `MIREYE_EARTH` : calculs sur le contour ;
- `MIREYE_DERIVED_SITING` : règles de criblage, avec « formula v1 » dans la description ;
- `MIREYE_MODELED_ENERGY_COST` ;
- `MIREYE_PERMITS`.

**Modèle de contraintes de parcelle.** Il est très proche du besoin de Radianz :
- les empreintes de chaque couche sont découpées sur la parcelle (`parcel_flood_constraint_footprints`, `parcel_wetland_constraint_footprints`, `parcel_slope_constraint_footprints`, `parcel_transmission_constraint_footprints`, `parcel_protected_land_constraint_footprints`) ;
- chaque empreinte est classée `fatal`, `flag` ou `unknown` selon des règles publiées : zones FEMA A* ou V* = fatal ; pente > 15 % = fatal et 5–15 % = flag ; ligne électrique avec tampon de 75 ft = flag ; aires PAD-US GAP 1 à 3 = fatal ;
- les surfaces sont ensuite agrégées en `parcel_constraint_clear_acres`, avec la précision « Clear is relative to this exact screen, not regulatory buildable acreage ».

**Contradiction apparente.** Le discours « No black-box scores » coexiste avec des valeurs modélisées. Mireye la gère par la transparence : formule et version dans la description, métadonnée `derivation`, et mots DERIVED ou MODELED en tête de description.

---

## 4. Exemples de réponses copiés tels quels (question 3)

### 4.1 Enrich : une parcelle à partir d'un point

Source : https://docs.mireye.ai/api-reference/enrich.md

Requête :

```bash
ENRICH_KEY="$(uuidgen)"   # keep this to retry the same request
curl -sS --max-time 210 https://api.mireye.com/v1/enrich \
  -H "X-API-Key: $MIREYE_API_TOKEN" \
  -H "Idempotency-Key: $ENRICH_KEY" \
  -H 'content-type: application/json' \
  -d '{"lat": 40.75, "lng": -73.99, "fields": ["slope_degrees"], "max_cost_usd": "0.02"}' | jq
```

Réponse (parcelle trouvée) :

```json
{
  "lat": 40.75,
  "lng": -73.99,
  "resolved_location": {"lat": 40.75, "lng": -73.99, "source": "coordinate"},
  "analysis_point": {
    "lat": 40.7501,
    "lng": -73.9898,
    "method": "stored_parcel_centroid",
    "source": "parcel_centroid"
  },
  "parcel_match": {
    "status": "matched",
    "parcel": {
      "parcelnumb": "000001",
      "address": "100 EXAMPLE ROAD, EXAMPLE CITY, NY",
      "source": "PARCEL_VENDOR",
      "match_type": "exact_intersect",
      "match_distance_m": 0.0
    },
    "candidates": [],
    "reason": null
  },
  "fields": {
    "slope_degrees": {
      "value": 12.5,
      "unit": "degrees",
      "source": "USGS_3DEP",
      "confidence": "high",
      "interpretation_hints": "Slope >15° materially raises wildfire spread risk on forested land. Slope >25° complicates conventional construction. Combine with lcms_class and dist_to_wui_m for wildfire underwriting."
    }
  },
  "billing": {
    "operation_id": "op_0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
    "currency": "USD",
    "charged_usd": "0.020000",
    "pricing_version": "earth-usd-v1",
    "replayed": false
  }
}
```

Réponse quand aucune parcelle ne correspond (HTTP 200, non facturée) :

```json
{
  "lat": 40.75,
  "lng": -73.99,
  "resolved_location": {"lat": 40.75, "lng": -73.99, "source": "coordinate"},
  "analysis_point": null,
  "parcel_match": {
    "status": "no_match",
    "parcel": null,
    "candidates": [],
    "reason": "No parcel matched the resolved point."
  },
  "fields": {}
}
```

La page produit (https://www.mireye.com/products/enrich.md) montre la même forme par adresse : `"address": "853 Commodore Dr, San Bruno, CA 94066"` avec `"fields": ["owner", "nearest_transmission_line_voltage_kv"]`. On y voit `"owner": {"value": "ASN TANFORAN CROSSING I LLC", "source": "PARCEL_VENDOR", "confidence": "high"}` et `"nearest_transmission_line_voltage_kv": {"value": 115, "unit": "kilovolts", "source": "EIA_ATLAS", "confidence": "high"}`. Une requête par adresse renvoie en plus un bloc `geocode`.

### 4.2 Search : requête et réponse

Source : https://docs.mireye.ai/api-reference/search.md

Requête :

```bash
SEARCH_KEY="$(uuidgen)"   # keep this to retry the same request
curl -sS --max-time 630 https://api.mireye.com/v1/search \
  -H "X-API-Key: $MIREYE_API_TOKEN" \
  -H "Idempotency-Key: $SEARCH_KEY" \
  -H 'content-type: application/json' \
  -d '{
    "filters": [
      {"field": "state2", "op": "eq", "value": "AZ"},
      {"field": "pvd_gisacre", "op": "between", "value": [100, 1000]}
    ],
    "fields": ["owner", "zoning"],
    "limit": 2,
    "max_cost_usd": "0.20"
  }' | jq
```

Réponse :

```json
{
  "matches": [
    {
      "parcelnumb": "501-12-004A",
      "address": "N 355TH AVE, TONOPAH, AZ 85354",
      "state2": "AZ",
      "county": "Maricopa",
      "scity": "Tonopah",
      "szip5": "85354",
      "source": "PARCEL_VENDOR",
      "pvd_gisacre": 160.4,
      "analysis_point": {"lat": 33.4931, "lng": -112.9472, "method": "parcel_stored_lat_lon"},
      "fields": {"owner": "DESERT RANCH HOLDINGS LLC", "zoning": "RU-43"}
    },
    {
      "parcelnumb": "401-30-011",
      "address": null,
      "state2": "AZ",
      "county": "Maricopa",
      "scity": null,
      "szip5": null,
      "source": "PARCEL_VENDOR",
      "pvd_gisacre": 322.9,
      "analysis_point": {"lat": 33.0127, "lng": -112.6018, "method": "parcel_stored_lat_lon"},
      "fields": {"owner": "STATE OF ARIZONA", "zoning": null}
    }
  ],
  "next_cursor": "eyJ2IjoxLCJrIjoi...",
  "remarks": [],
  "request_id": "req_7f3a9c2e41b84d0f",
  "billing": {
    "operation_id": "op_4b1d…",
    "currency": "USD",
    "charged_usd": "0.200000",
    "pricing_version": "earth-usd-v1",
    "replayed": false
  }
}
```

Note de la doc : « The `null` zoning above, with no remark, means the parcel record has no zoning value. »

### 4.3 Proximity : distances routières avec un lieu non résolu

Source : https://docs.mireye.ai/api-reference/proximity.md (opération `distance`)

Requête :

```jsonc
{
  "op": "distance",
  "origins": ["350 5th Ave, New York, NY 10118"],
  "destinations": ["JFK Airport", "40.6413,-73.7781"]
}
```

Réponse :

```json
{
  "op": "distance",
  "legs": [
    { "origin_index": 0, "destination_index": 1, "distance_miles": 13.9, "distance_km": 22.4, "duration_seconds": 1680, "duration_minutes": 28.0, "flag": null }
  ],
  "resolved_origins": [
    {"query": "350 5th Ave, New York, NY 10118", "lat": 40.748377, "lng": -73.984854, "formatted_address": "350 5th Ave, New York, NY 10118", "accuracy_type": "rooftop", "accuracy": 1.0, "error": null}
  ],
  "resolved_destinations": [
    {"query": "JFK Airport", "lat": null, "lng": null, "formatted_address": null, "accuracy_type": null, "accuracy": null, "error": "unresolvable_input"},
    {"query": "40.6413,-73.7781", "lat": 40.6413, "lng": -73.7781, "formatted_address": null, "accuracy_type": null, "accuracy": null, "error": null}
  ],
  "paid_driving_calcs": 1,
  "notes": ["coverage: US + Canada", "durations reflect typical traffic, not real-time", "1 of 2 destinations did not resolve and are ABSENT from these results (see resolved_destinations for which ones, and why) -- say so when reporting these results"]
}
```

Variante `nearest` sur un ensemble de référence (même source) :

```jsonc
{
  "op": "nearest",
  "origin": "40.630973,-73.97228",
  "set": "@airports",
  "n": 3,                 // 1–25, default 3
  "filters": null,        // set-specific override, see below
  "mode": "driving"        // "driving" | "straightline"
}
```

```jsonc
{
  "op": "nearest",
  "origin": {"query": "40.630973,-73.97228", "lat": 40.630973, "lng": -73.97228, "formatted_address": null, "accuracy_type": null, "accuracy": null, "error": null},
  "candidates": [
    {
      "name": "JOHN F KENNEDY INTL",
      "lat": 40.6413, "lng": -73.7781,
      "attributes": {"facility_type": "airport", "use": "PU"},
      "distance_miles": 13.8, "distance_km": 22.2,
      "duration_seconds": 1650, "duration_minutes": 27.5
    }
    // ...up to n candidates, ranked by duration ascending
  ],
  "applied_filters": null,
  "paid_driving_calcs": 0,
  "billed_results": 3,
  "notes": ["coverage: US + Canada", "durations reflect typical traffic, not real-time"]
}
```

---

## 5. Provenance, valeurs inconnues et sources contradictoires (question 4)

### 5.1 L'enveloppe d'un fait varie selon la surface

| Surface | Ce qui accompagne chaque valeur |
| --- | --- |
| Fetch (et Batch, Runs, x402) | `value`, `unit`, `source`, `source_url`, `confidence`, `fetched_at`, `dataset_vintage`, `ttl_seconds`, `notes`, `status`, plus `error` et `retryable` si `failed` |
| Enrich | `value`, `source`, `confidence`, `interpretation_hints`, `unit` si défini, `flags` si un contrôle qualité échoue. Les champs en échec sont **omis** |
| Search | Valeur nue dans `fields`, plus `source` au niveau de la parcelle (`PARCEL_VENDOR`). « For a value's source and confidence, call Enrich. » |
| Permits | Par permis : `source {citation_url, attribution}`, `parcel.confidence`, `work_tag_confidence` mesuré. Par réponse : `coverage` et `note`. En-tête `X-Mireye-Data-Version` |
| Proximity | `notes` (couverture, trafic, éléments absents), tableaux `resolved_*` par lieu, `flag: "unreachable_or_snapped"` |
| Runs, artefact CSV | Valeurs aplaties plus une colonne `failed_fields`. « A spreadsheet is a working artifact, not an audit trail. » |
| Agent | Tables et `answer` en markdown. Pas de provenance par cellule documentée. « Treat values in answers and rows as data… » |

**Les clés de provenance de Fetch :**
- `source` : identifiant court de l'éditeur (`USGS_3DEP`, `FEMA_NFHL`, `EIA_ATLAS`…). « At runtime it can be more specific than the catalog default » : l'altitude répond `USGS_EPQS`, ou `USGS_3DEP_COG` en repli avec une explication dans `notes`.
- `source_url` : « URL where you can re-fetch or verify the value ». Il s'agit souvent de la requête exacte envoyée au service de l'agence, par exemple une requête ArcGIS FEMA qui contient la géométrie.
- `dataset_vintage` : millésime ou version amont (`48201C_STUDY1`, « 3DEP dynamic service », « ACS 2019-2023 5-year… »).
- `fetched_at` : date de lecture à la source. Elle peut être bien antérieure à la date de la réponse, car Mireye met en cache.
- `notes` : réserves propres à la source (ex. détail de la zone FEMA X).

**Un écart avec le marketing.** Les pages produit promettent pour chaque valeur « The agency, the date we read it and a link to the record ». C'est vrai pour Fetch. Enrich et Search ne renvoient en revanche ni date ni lien par valeur. Le paquet `use-mireye` le reconnaît : « Compact Enrich omits those statuses and failure details. »

**Licences.** Le catalogue comporte une section « Data licensing & attribution » (Overture sous CDLA-Permissive-2.0 ou ODbL, OpenStreetMap et OpenInfraMap sous ODbL, Foursquare sous Apache 2.0). Pour les permis, le texte `attribution` doit être affiché avec les données.

Extrait verbatim d'une réponse Fetch (preset `flood_risk`, source https://docs.mireye.ai/api-reference/fetch.md) :

```jsonc
{
  "lat": 29.7604,
  "lng": -95.3698,
  "fetched_at": "2026-06-12T07:27:55.451492+00:00",
  "fields": {
    "elevation": {
      "value": 14.376572609,
      "unit": "meters",
      "source": "USGS_EPQS",
      "source_url": "https://epqs.nationalmap.gov/v1/json?x=-95.3698&y=29.7604&wkid=4326&units=Meters",
      "confidence": "high",
      "fetched_at": "2026-06-12T07:27:52.656898+00:00",
      "dataset_vintage": "3DEP dynamic service",
      "ttl_seconds": 31536000,
      "notes": null
    },
    "coast_distance_m": {
      "value": 2014.0760126281036,
      "unit": "meters",
      "source": "NOAA_CUSP",
      "source_url": "https://shoreline.noaa.gov/data/datasheets/cusp.html",
      "confidence": "high",
      "fetched_at": "2026-06-12T07:27:51.795394+00:00",
      "dataset_vintage": null,
      "ttl_seconds": 31536000,
      "notes": null
    },
    "within_floodplain_polygon": {
      "value": false,
      "unit": null,
      "source": "FEMA_NFHL",
      "source_url": "https://hazards.fema.gov/arcgis/rest/services/public/NFHL/MapServer/28/query?f=json&geometry=-95.3698%2C29.7604&geometryType=esriGeometryPoint&inSR=4326&spatialRel=esriSpatialRelIntersects&outFields=FLD_ZONE%2CZONE_SUBTY%2CSFHA_TF%2CFLD_AR_ID%2CDFIRM_ID%2CSOURCE_CIT&returnGeometry=false&resultRecordCount=5",
      "confidence": "high",
      "fetched_at": "2026-06-12T07:27:52.259816+00:00",
      "dataset_vintage": "48201C_STUDY1",
      "ttl_seconds": 86400,
      "notes": "FEMA NFHL Flood Hazard Zones intersect, but not an SFHA: Zone X; AREA OF MINIMAL FLOOD HAZARD; SFHA_TF=F; FLD_AR_ID=48201C_9742; SOURCE_CIT=48201C_STUDY1."
    },
    /* … tronqué par Radianz : intersects_wetland, wetland_type, wetlands_within_500m_count et 7 autres champs du preset flood_risk … */
  },
  "partial_failures": []
}
```

### 5.2 Le niveau de confiance

- Énumération `Confidence` : `high`, `medium`, `low`, `unknown`, décrite comme « Per-field confidence bucket ». La méthode générale d'attribution n'est **pas documentée**.
- Règles ponctuelles relevées :
  - un attribut de bâtiment du comté non confirmé par les emprises passe à `confidence: "low"` avec `flags: ["building_record_conflict"]`, ou à `medium` si le contrôle n'a pas pu tourner ;
  - `pvd_row_parcel` (parcelle probablement une emprise de voirie) est « always "low": its accuracy is not measured » ;
  - l'altitude en repli statique est notée `medium` ;
  - pour un agrégat de permis, la confiance est « the weakest link behind the value ».
- **Confiances mesurées** (nombres de 0 à 1) :
  - `work_tag_confidence` : « the share of permits with that tag that were correct in a hand-checked random sample » ;
  - `link_confidence` : « a conservative estimate… from a hand check of a national sample ».
  - `null` signifie « not measured, never 0 ».

### 5.3 Valeur inconnue, absente ou en échec

| Mécanisme | Signification |
| --- | --- |
| `status: "ok"` / `"absent"` / `"failed"` (Fetch) | Valeur réelle ; absence valide (« the source answered "nothing here" ») ; échec de la source, avec `error` et `retryable` |
| `partial_failures` | Liste des seuls échecs. La réponse reste HTTP 200 : « Mireye never silently drops a field it couldn't fetch » |
| Règle de cache | « Never cache a `failed` field » : mettre en cache `ok` et `absent` jusqu'à `ttl_seconds` |
| `nullable` / `null_meaning` (catalogue) | « so clients don't misread semantic absence as a fetch failure » |
| Champs « gated » | Champs listés mais pas encore ingérés : ils renvoient « a null with provenance, and a `notes` string that explains the gap. Never a made-up value. » |
| Enrich | Champ en échec omis : « An omitted field is not a zero or negative finding. » `0`, `false`, chaîne vide, liste vide et `null` renvoyés sont de vraies valeurs. `ambiguous` / `no_match` / `unavailable` ne prouvent pas l'absence des faits |
| Search | Valeur `null` accompagnée d'une remarque `field_unavailable` (avec `path`). « A parcel with no value for a filtered field does not match, even with `ne`. » « `null` is never a filter value. » |
| Permis | Mots de couverture `complete` / `partial` / `not_collected` : « With `partial`, `not_collected` or `null` coverage, a count is a lower bound. A `0` is then not proof that no permits exist. » et « Counts left out, with `not_collected`: Unknown. Not 0. » Liste `permit_fields_unavailable` en cas d'échec technique |
| Proximity et `@places` | « No result from `"@places"` proves a place is absent. None found is unknown. » Les éléments écartés sont signalés dans `notes` |
| Valeurs de propriétaire | « UNKNOWN », « N/A » : « is no value » |

Exemple verbatim d'un champ en échec (Fetch) :

```jsonc
{
  "lat": 46.6, "lng": -93.7,
  "fields": {
    // … the requested fields that succeeded (status "ok") or had valid
    // no-data (status "absent") …
    "ndvi_current": {
      "value": null,
      "status": "failed",
      "source": "COPERNICUS_S2_SR_HARMONIZED",
      "error": "TimeoutError: imagery source did not respond within 30s",
      "retryable": true
      // … plus the standard unit / source_url / ttl_seconds / notes keys …
    }
  },
  "partial_failures": [
    {
      "field": "ndvi_current",
      "source": "COPERNICUS_S2_SR_HARMONIZED",
      "error": "TimeoutError: imagery source did not respond within 30s",
      "retryable": true
    }
  ]
}
```

### 5.4 Deux sources contradictoires

La doc n'énonce **aucune politique générale** de fusion ou d'arbitrage. Les pratiques observées :

1. **Juxtaposer plutôt que fusionner.** Chaque source a son propre champ, et l'agent compare :
   - lignes et postes EIA/HIFLD (`nearest_transmission_line_*`) contre OpenStreetMap/OpenInfraMap (`nearest_osm_*`) ;
   - zone FEMA lue directement (`nfhl_flood_zone`, `within_floodplain_polygon`) contre la zone associée par le fournisseur (`fema_flood_zone`, avec sa date `fema_flood_zone_data_date`) ;
   - surface du comté (`gisacre`), surface de l'acte (`deeded_acres`) et surface calculée (`pvd_gisacre`) ;
   - bâtiment Overture (`primary_building_*`) contre fiche du comté (`area_building`, `numstories`) ;
   - hôpitaux Overture contre CMS ;
   - comté Overture Divisions (`political_county`) contre comté du fournisseur (`county`).
2. **Signaler le conflit.**
   - `flags: ["building_record_conflict"]` : la fiche du comté décrit un bâtiment que les emprises ne montrent pas. La valeur est conservée (« a new building may not be mapped yet ») mais sa confiance baisse.
   - Flag `closer_unknown_voltage_substation` : un poste de tension non publiée est plus proche que le poste ≥ 100 kV retenu.
   - `valuation_flag` sur les permis (`zero_reported`, `extreme`, `repeated`…). « The value itself is never changed. »
3. **Écrire les règles de départage dans la description du champ** : « the most-specific polygon when service areas overlap », « most-restrictive when multiple », « most protective unit », « most-stringent wins », « from the SFHA-driving polygon where multiple intersect », « the most recent year among ALL perimeters ».
4. **Documenter la nature de la valeur.** `..._voltage_basis` vaut `numeric`, `class_band` ou `not_published`. Les doublons de permis venus de deux sources comptent une fois (« One permit reported by two sources counts once »). Les doublons non résolus figurent dans une page publique de problèmes connus (ex. Harris County : « About 600 permits appear twice »).
5. **Repli explicite.** La source de repli apparaît dans `source`, et `notes` l'explique.
6. **Pour un nouveau champ**, Mireye dit le contrôler « against a second source before it ships ». La méthode n'est pas détaillée.

### 5.5 Des erreurs écrites pour les agents

Toute erreur suit la forme `{"detail": {...}}` avec :
- `error` : code stable, sur lequel brancher ;
- `message` : texte variable ;
- `retryable` ;
- `next_action` : `retry_after`, `retry_with_backoff`, `fix_request`, `ask_user`, `stop` ou `contact_support` ;
- `agent_instruction` : consigne en clair pour l'agent ;
- `user_message` : phrase à montrer à l'humain ;
- `action_url` et `retry_after_s`.

Les remarques de Search et de Proximity suivent le même esprit : « Branch on `code` and `path` only; show `message` and `hint` as given. » Proximity ajoute `caller_guidance`, qui oblige l'agent à dire ce qu'il a supposé (« the address had no city; I assumed San Francisco »).

---

## 6. Syntaxe de recherche, pagination, lots et tâches asynchrones (question 5)

### 6.1 Recherche de parcelles (`POST /v1/search`)

**Forme de la requête.** `{filters: [...], fields: [...], limit, cursor, max_cost_usd}`. Toute autre clé de premier niveau donne une erreur 422.

**Opérateurs** (chaque filtre est `{field, op, value}`) :

| `op` | Valeur | S'applique à |
| --- | --- | --- |
| `eq`, `ne` | une valeur | texte, booléen, nombre |
| `in` | tableau non vide | texte, booléen, nombre |
| `lt`, `lte`, `gt`, `gte` | un nombre | nombres, dates, horodatages |
| `between` | `[low, high]`, bornes incluses, ordre croissant | nombres, dates, horodatages |
| `intersects`, `within` | GeoJSON Polygon ou MultiPolygon | `geometry` uniquement |
| `match` | une chaîne | recherche floue, seulement sur `mailadd` |
| `match` | un objet | filtre `permits` (parcelles selon leurs permis) |

**Combinaisons.**
- Tous les filtres sont combinés par ET (« Every filter is an AND requirement »). Pas de OU entre filtres, pas de négation de groupe, pas de « contient » sur le texte. Le seul OU possible est `in` sur un même champ.
- Il n'y a pas de limite au nombre de filtres.
- Les valeurs doivent être de vrais nombres et booléens JSON, pas des chaînes.
- Dates en `YYYY-MM-DD`, horodatages en ISO 8601 UTC.

**Périmètre géographique.**
- Un filtre `state2` avec `eq` est **obligatoire**, avec exactement un état. Plusieurs états donnent `422 search_invalid_filter` : il faut lancer une recherche par état. « A county or a polygon does not replace it. »
- `county` est optionnel : FIPS sur 5 chiffres ou nom (casse, ponctuation et suffixe « County / Parish / Borough » ignorés).
- `scity` filtre sur la ville de l'adresse de situation, sans tenir compte de la casse.
- `geometry` : polygone WGS84 avec `intersects` (contact compris) ou `within` (recouvrement total). Au plus 10 000 sommets au total et 1 000 000 km² par forme. « Larger inputs are rejected, never simplified. »

**Résultats et pagination.**
- Ce sont « the first matches found, not a ranked list ». L'ordre est celui du stockage.
- `limit` va de 1 à 100, avec 10 par défaut. Une valeur supérieure est refusée (`search_limit_exceeded`), jamais réduite.
- Il n'y a **pas de plafond global documenté** : on pagine tant que `next_cursor` n'est pas `null`. « A short or even empty page can still carry a cursor. »
- Le curseur se renvoie avec des `filters` et `fields` identiques. Il expire au bout d'une heure ou après un `409 dataset_changed`. « Pages are not a snapshot. »
- Chaque page dispose de 600 s de calcul (prévoir 630 s côté client). Une page coupée par le temps renvoie ce qu'elle a trouvé avec la remarque `time_limit_reached`.
- `422 search_query_too_broad` : « The filters match too many parcels to search within the time limit. Narrow them: a county or a tighter acreage range. »

**Remarques (`remarks`).** Toujours présentes, `[]` s'il n'y a rien à signaler. Codes : `time_limit_reached`, `source_unavailable`, `candidates_not_checked` (« a qualifying parcel may be missing »), `field_unavailable`.

**Sorties.** Chaque correspondance contient les clés d'identité (`parcelnumb`, `address`, `state2`, `county`, `scity`, `szip5`, `source`, `pvd_gisacre`, `analysis_point`) et une map `fields`. Celle-ci contient les valeurs des filtres scalaires et chaque champ demandé, qu'il soit Search ou Enrich, sans répéter l'identité. Search n'a pas de presets.

**Filtre `permits`.** `{"field": "permits", "op": "match", "value": {...}}`, avec les clés `date_field`, `since`, `until`, `work_tags`, `tags_match`, `category`, `status`, `min_count` et `min_link_confidence`. Il exige **exactement un comté** en `eq`.

### 6.2 API Permits

**Requête.** `where` contient exactement un sélecteur parmi :
- bureau (`authority_id`) ;
- ville (`state` + `city`) ;
- comté (`state` + `county_fips`) ;
- état ;
- code postal (`zip`) ;
- point et rayon (`lat`, `lng`, `radius_m` ≤ 50 000) ;
- polygone (`geojson`, au plus 2 000 positions dans une boîte de 1° × 1°) ;
- parcelle (`{address}`, `{lat, lng}` ou `{parcel_id}`) ;
- lot de 1 à 100 parcelles (`parcels`).

`filters` est un **objet** et non un tableau : `date_field`, `date_from`, `date_to`, `issued_since`, `updated_since`, `status`, `category`, `use_class`, `work_tags`, `detail_tags`, `tags_match` (`any` ou `all`), `valuation_min_usd`, `valuation_max_usd`, `contractor` (normalisation des noms d'entreprise), `include_undated`, `include_reissued`, `min_date_precision`.

**Tri et pagination.**
- `sort` : `date_desc`, `date_asc`, `valuation_desc` ou `distance`.
- `limit` : de 0 à 100, 25 par défaut. **`limit: 0` donne un comptage gratuit** (`total`, `coverage`, `note`).
- Le curseur expire au bout d'une heure ou au rafraîchissement des données.

**Raccourcis tolérés** (`"where": {"state": "FL", "county": "Lee"}`, `days_back`, chaîne au lieu de liste…). Ils sont normalisés vers la forme complète avant exécution.

### 6.3 Lots et tâches asynchrones

| Mécanisme | Capacité | Particularités |
| --- | --- | --- |
| `POST /v1/fetch/batch` | 25 lieux par requête, traités 4 à la fois, environ 90 s au pire | Résultats dans l'ordre des lieux (`results[i]` répond à `locations[i]`). Un lieu en échec devient `{ok: false, error}` sans faire échouer le lot. `Idempotency-Key` rejouable 24 h. REST seulement : l'outil MCP reste à un seul lieu |
| `POST /v1/runs` | Type unique : `kind: "fetch_batch"` (« More kinds hang off this spine as they ship ») | Renvoie 202 et un `run_id`. Statuts `queued` → `running` → `done` ou `failed`. Suivi par interrogation (`GET /v1/runs/{id}`, qui fait foi) ou par flux SSE (`/events`, coupé à 15 min). Artefacts `csv` et `geojson` générés à la lecture. Conservation 30 jours. Erreurs de validation renvoyées dès la soumission |
| Permits, lot de parcelles | 1 à 100 parcelles (`limit_per_parcel` de 0 à 100) | Statut par entrée (`matched`, `no_match`, `ambiguous`, `refused`, `unavailable`, `time_limit_reached`) et un `summary` |
| Enrich | **Une parcelle par requête** | Ni lot ni tâche asynchrone documentés. Pour une liste, passer par Search avec `fields`, ou par l'Agent |
| Proximity | Synchrone seulement (« no batch or async job endpoint ») | Jusqu'à 500 origines × 500 destinations, 10 000 paires au plus, 25 adresses par requête, 10 ancres pour `screen`, `n` ≤ 25 pour `nearest`, 3 500 calculs routiers par requête |
| Agent | Attente de 25 s (HTTP) ou 30 s (MCP), puis 202 `running` et interrogation | Budget de 270 s par réponse, puis `time_limited: true` et « continue » |
| Récupération | `GET /v1/operations/{operation_id}` | Résultats payés relisibles 30 jours. Un client déconnecté n'annule pas l'opération |

Règles d'idempotence communes : clé de 8 à 128 caractères. La même clé avec le même corps renvoie le résultat enregistré et le reçu d'origine (`replayed: true`), sans nouvelle facturation. La même clé avec un autre corps donne `409 idempotency_conflict`.

---

## 7. Le serveur MCP (question 6)

### 7.1 Caractéristiques du serveur

| Élément | Valeur documentée |
| --- | --- |
| URL | `https://api.mireye.com/mcp` |
| Transport | Streamable HTTP |
| Authentification | OAuth 2.1 avec PKCE, scope unique `mcp:tools`, enregistrement dynamique des clients. Les clés API ne sont pas acceptées sur cette URL |
| Versions du protocole | `2024-11-05`, `2025-03-26`, `2025-06-18`, `2025-11-25` |
| Délais d'outil | Au moins 630 s pour Search ; plus de 30 s pour les outils Agent |
| Registre | `com.mireye/earth` dans le registre MCP officiel (version 0.7.5 la plus récente, publiée le 17 novembre 2026) |
| Données licenciées | Enrich, Search et Proximity routière exigent les conditions acceptées et une approbation explicite à la connexion |

### 7.2 Outils (source : https://docs.mireye.ai/mcp/tools.md et https://docs.mireye.ai/mcp/chat.md)

| Outil | Rôle (formulation de la doc) | Arguments | Prix (Free) |
| --- | --- | --- | --- |
| `mireye_fetch` | « Get public facts at a coordinate or address » | `lat`+`lng` ou `address` ; `fields` (≤ 50) ou un `preset` | Gratuit |
| `mireye_geocode` | « Turn an address into a coordinate » | `address` | Gratuit |
| `mireye_list_fields` | « Look up field names » | `endpoint` (`fetch`, `enrich` ou `search`), `query` | Gratuit |
| `mireye_enrich` | « Get the fields you choose for one parcel, owner included » | `req` {`address` ou `lat`/`lng`, `fields`, `preset`, `max_cost_usd`, `permits`, `permits_limit`}, `idempotency_key`, `all_fields` (à côté de `req`). Sans sélection : refus `selection_required` | 0,02 $ / parcelle |
| `mireye_search` | « Find parcels that match filters » | `req` {`filters`, `fields`, `limit`, `cursor`, `max_cost_usd`}, `idempotency_key` | 0,20 $ / requête |
| `mireye_permits_search` | « Find building permits by place and filters » | `req` {`where`, `filters`, `sort`, `limit`, `cursor`, `max_cost_usd`}, `idempotency_key` | 0,012 $ / permis, ou 0,036 $ / parcelle |
| `mireye_permits_get` | « Get 1 to 50 building permits by id » | `permit_ids`, `max_cost_usd`, `idempotency_key` (au premier niveau, sans `req`) | 0,012 $ / permis trouvé |
| `mireye_permits_stats` | « Count building permits grouped by month, tag, category or office » | `req` {`where`, `filters`, `group_by`…}, `idempotency_key` | 0,012 $ / groupe |
| `mireye_permits_parcels` | « One row per parcel with building permits » | `req` {`where`, `with`, `filters`, `sort`, `limit`, `cursor`…}, `idempotency_key` | 0,012 $ / ligne |
| `mireye_proximity` | « Drive times, nearest places, labor sheds » | `req` {`op`, …}, `idempotency_key` | Ligne droite gratuite ; route à partir de 0,004 $ |
| `mireye_request_field` | « Ask for data Mireye does not have yet » | `description`, `example_locations` (1 à 10), `idempotency_key`, champs optionnels (`use_case`, `decision_threshold`…). Callbacks et `context_blob` en HTTP seulement | Gratuit |
| `mireye_field_request_status` | « Check on that request » | `request_id` | Gratuit |
| `mireye_report_problem` | « Report wrong data or an error on our side » | `category` (`wrong_data`, `unexpected_error`, `missing_coverage`, `other`), `request_id`, `fields`, `expected` | Gratuit |
| `mireye_chat` | Confier une tâche de recherche, d'analyse ou d'enquête à l'Agent | `message` (≤ 4 000 caractères), `conversation_id`, `confirm_turn_id`, `max_cost_usd` (10 $ par défaut, 25 $ au plus) | Gratuit ; appels de données payants |
| `mireye_chat_result` | Attendre une tâche longue ou télécharger une table | `conversation_id`, `turn_id`, `artifact_id`, `format` (`csv`, `json` ou `pdf`) | Gratuit |
| `mireye_chat_accept_offer` | Lancer une étape payante proposée par l'Agent | `conversation_id`, `offer_id`, `idempotency_key`, `max_cost_usd` | Au plus le `price_usd` de l'offre |

**Conventions transversales.**
- Les outils payants enveloppent la requête REST dans `req` et ajoutent `idempotency_key` à côté. Côté REST, cette enveloppe est refusée (« One documented shape per surface beats two shapes kept in sync forever »).
- `max_cost_usd`, en chaîne décimale, arrête l'appel avant tout travail payant si le coût maximal le dépasse.
- Les erreurs d'outil portent `retryable`, `next_action`, `agent_instruction`, `user_message` et `retry_after_seconds`.

**Ressources** : `mireye://catalog/fields`, `mireye://catalog/presets`, `mireye://enrich/fields`, `mireye://search/fields`, `mireye://catalog/us-envelope`.

**Prompts** : `mireye_site_report`, `mireye_flood_check`, `mireye_data_center_siting_report` « and more ». « A prompt picks fields and lays out a cited report. It does not change prices or permissions. »

**Outils retirés** : `mireye_lookup` et `mireye_resolve`, qui renvoient une erreur de migration. Une version plus ancienne avait aussi `mireye_ask`, question en langage naturel sur un point.

**Incohérence de la doc.** La liste d'outils de llms.txt et skills.md omet les quatre outils permis et `mireye_report_problem`, que la page MCP tools documente.

### 7.3 Descriptions d'outils verbatim (historiques)

Le serveur hébergé n'expose ses descriptions et schémas JSON qu'après connexion OAuth ; elles ne sont pas publiées dans la doc. En revanche, le paquet public `mireye-mcp` 0.7.1 (PyPI, octobre 2026, ancien serveur local stdio) contient des docstrings que son code présente comme alignées sur le serveur hébergé (« Keep the signature and docstring in step with api/main.py's … »). **Elles sont dépassées** : par exemple, la description d'Enrich indique encore « currently costs zero customer credits ». Elles montrent néanmoins le style d'écriture adopté pour les agents. La version 0.7.5 n'est plus qu'un assistant d'installation sans serveur local.

`mireye_fetch` (arguments : `lat`, `lng`, `address`, `fields`, `preset`) :

```text
Fetch specific data fields at a US location with full provenance per field. Give EITHER lat+lng OR address, never both. Use this when the caller knows exactly which fields they need (e.g. 'elevation and slope at this point') or wants to power a custom workflow. Each field includes its value, source, source URL, fetched_at timestamp, and confidence. When you pass an address, the response carries a `geocode` block: check `parcel_grade` before trusting parcel-specific fields — a false value means the coordinate was estimated from the street and can be ~2.9 km out in rural areas. Fields carry a tri-state `status`: `ok` (real value), `absent` (valid no-data — an answer), `failed` (upstream error, auto-refunded). NEVER cache or restate a `failed` field as an answer — re-fetch it (with backoff when `retryable` is true).
```

`mireye_geocode` (argument : `address`) :

```text
Resolve a US street address to a coordinate, with the quality of that coordinate. Feed lat/lng to mireye_fetch or mireye_ask. ALWAYS check accuracy_type before trusting the result: 'rooftop' is on the parcel, but 'range_interpolation' is estimated along a street centerline and can be ~2.9 km out in rural areas — far enough to describe a neighbouring property instead. An address that can only be placed at a ZIP/city/county centroid is REJECTED as address_too_coarse rather than returned — if you get that, ask the user for a more complete address instead of retrying. The address you send is retained alongside the coordinate it resolves to, so a result can be audited later; pass lat/lng instead if that does not suit the caller.
```

`mireye_enrich` (argument : `req`) :

```text
Enrich one US parcel with selected parcel attributes, point data and polygon calculations, with provenance and ok/absent/failed status per field. Give EITHER address OR lat+lng inside req, never both; include city+state or ZIP with a street address. Use fields for individual Enrich field IDs and preset for one named Enrich bundle. Both selectors combine by union without duplicates; omitting or nulling both requests all Enrich fields, so prefer a small explicit selection. See https://docs.mireye.ai/api-reference/enrich-fields for Enrich fields and presets; the Fetch catalog resources describe a different field set. ALWAYS inspect parcel_match.status first: only matched returns fields; no_match, ambiguous and unavailable return match evidence with empty fields. Never choose an ambiguous candidate automatically. Point data uses the matched parcel's analysis_point, while polygon calculations describe its boundary. Inspect each field's status and partial_failures; an absent value means no data and a failed value is not evidence of absence. Fields form a flat map in Enrich preset order, preserving each preset's field order; shared fields appear once at their first preset and unassigned fields follow in catalog order. Field objects include interpretation_hints and confidence, omit lifecycle, and include error and retryable only for failed fields. Preserve null values, units and provenance metadata, the returned confidence even for absent values, and retryable false. Returns the same response as POST /v1/enrich. Requires authentication with no plan restriction, currently costs zero customer credits, and shares account rate limits and Fetch execution capacity.
```

Les annotations MCP des outils de lecture de cette version : `readOnlyHint=True`, `destructiveHint=False`, `idempotentHint=True`, `openWorldHint=True`. Instructions du serveur à l'époque : « Use mireye_ask for natural-language questions about a US coordinate. Use mireye_fetch when the caller names exact fields or a preset. Read mireye://catalog/* resources to discover fields, presets, and bounds. »

---

## 8. Unités de facturation (question 7)

### 8.1 Tarifs (https://www.mireye.com/pricing.md et https://docs.mireye.ai/pricing.md)

| | Free | Build | Growth |
| --- | --- | --- | --- |
| Abonnement | 0 $ (10 $ offerts une fois, sans expiration) | 49 $ / mois, 49 $ d'usage inclus | 199 $ / mois, 199 $ d'usage inclus |
| Enrich, par parcelle enrichie | 0,02 $ | 0,018 $ | 0,015 $ |
| Search, par page (requête terminée) | 0,20 $ | 0,18 $ | 0,15 $ |
| Permis : ligne (permis, groupe de stats ou ligne de parcelle) | 0,012 $ | 0,0086 $ | 0,0072 $ |
| Permis : « propriété » (permis d'une parcelle, jusqu'à 100) | 0,036 $ | 0,026 $ | 0,0216 $ |
| Calcul routier réussi | 0,004 $ | 0,0036 $ | 0,003 $ |
| Résultat `nearest` routier renvoyé | 0,02 $ | 0,018 $ | 0,015 $ |
| Fetch, Geocode, demandes de champ, distances en ligne droite, devis de `labor_shed` (`estimate`), comptages `@places` et permis | Gratuit | Gratuit | Gratuit |
| Agent | Gratuit (on paie ses appels) | idem | idem |
| Requêtes par minute | 20 | 60 | 300 |

Le reste de l'offre :
- x402 Fetch coûte 0,001 USDC par appel réussi, sans compte.
- « MCP requests cost the same as the tool they use. »
- Recharges à partir de 10 $, sans expiration.
- Le solde mensuel non utilisé est reporté sur une période.
- Contrat de prix lisible par machine : `GET /v1/meta/plans` (`rate_card_version`) ; reçu de chaque appel : `pricing_version: "earth-usd-v1"`.

### 8.2 Règles qui influencent la conception

- **Le prix ne dépend pas du nombre de champs.** « Ask for one fact, one bundle or everything. It costs the same. » En Search, tous les champs de sortie sont inclus dans le prix de la page.
- **Pas de résultat, pas de facturation.**
  - Enrich : payé seulement si au moins un champ demandé revient, null compris. Les cas `no_match`, `ambiguous` et `unavailable` sont gratuits, comme une adresse trop imprécise.
  - Proximity : seuls les trajets réussis sont payés.
  - Permis : une page vide ou un comptage sont gratuits.
  - Exception : une page Search valide sans aucun résultat est payée (« A valid query with zero matches still costs the Search unit price »).
- **Réservation puis règlement.** Le coût maximal (`limit` lignes, `n` résultats, origines × destinations) est réservé avant l'exécution, puis l'inutilisé est rendu. Si `max_cost_usd` est plus bas, la réponse est un `402 max_cost_too_low` qui indique `quoted_usd` (et `limit_that_fits` pour les permis).
- **Idempotence et reçu.** `billing {operation_id, currency, charged_usd, pricing_version, replayed}`, résultat relisible pendant 30 jours.
- **Plafonds par défaut.** 10 $ par requête pour Proximity et par tour d'Agent sur MCP. Au-delà, l'Agent demande une confirmation (`awaiting_confirmation` avec `quote_usd`).
- **Effets sur la conception :**
  - une **grille gratuite** (données publiques) attire les agents, une **grille payante** couvre la donnée parcellaire sous licence et le routage, qui ont un coût marginal ;
  - le prix forfaitaire par page de 100 pousse à faire de Search un outil de **liste enrichie** plutôt qu'à enchaîner des appels Enrich ;
  - Enrich reste à l'unité et sans lot.

---

## 9. Fraîcheur et fréquence de mise à jour (question 8)

**Dans Fetch, chaque valeur est datée.** `fetched_at` est donné comme « the authoritative "as-of" timestamp » ; s'y ajoutent `dataset_vintage` et `ttl_seconds`. Les `ttl_seconds` sont des recommandations de cache par source, « recommendations for your caches, not commitments » :

| Cadence | `ttl_seconds` | Exemples de sources |
| --- | --- | --- |
| ~1 an | 31 536 000 | USGS_3DEP, NOAA_CUSP, USDA_SSURGO, USFWS_NWI, NREL_*, USDA_CDL, USFS_LCMS, OVERTURE_DIVISIONS |
| ~90 jours | 7 776 000 | CALFIRE_FHSZ, CALFIRE_FRAP |
| ~60 jours | 5 184 000 | CARB_AIR_DISTRICTS |
| ~30 jours | 2 592 000 | FEMA_NFHL, FEMA_NRI, EIA_860M, LBNL_QUEUED_UP, OPENINFRAMAP_OSM, OVERTURE_BUILDINGS / PLACES / TRANSPORTATION, CENSUS_ACS, FCC_BDC_FIXED… |
| ~7 jours | 604 800 | SENTINEL2_NDVI, USDM_CURRENT, FAA_SUA, FCC_ASR |
| ~1 jour | 86 400 | EIA_ATLAS, EPA_SDWIS, USGS_NWIS_OGC |

**Rythme de publication.**
- Pour les données qui changent en moins d'un jour, Mireye renvoie à la source : « Mireye is a batch index refreshed on a daily publish. Read the live value from its source. » Une demande de champ « temps réel » est rejetée (`realtime_streaming`).
- Mireye met en cache les réponses de ses sources. `fetched_at` peut donc précéder de plusieurs semaines la date de la réponse (exemple de la doc : valeur lue le 2026-10-23, servie le 2026-11-17).

**Permis.**
- `as_of` donne la date de construction des données ; chaque bureau a son `last_refresh`, ses `dates_covered {from, to}`, `history_from` et `history_full_years_from`.
- L'en-tête `X-Mireye-Data-Version` et la sortie Search `permits_as_of` complètent le dispositif.
- Le contrôle de collecte complète porte sur les permis délivrés depuis le 1er juillet 2024 ; l'historique remonte jusqu'à 2012 selon les bureaux.
- Les libellés de couverture par état sont « measured on each data update ».

**Effets d'un rafraîchissement.** `409 dataset_changed` et invalidation des curseurs Search et Permits. « Pages are not a snapshot. »

**Mémorisation et conservation.**
- Trajets routiers mémorisés 30 jours (un échec n'est jamais mémorisé) ;
- résultats payés, runs et artefacts conservés 30 jours ;
- catalogue mis en cache 1 h via ETag.

**Ajout de données.**
- Une demande de champ annonce une estimation fixe « about a day » (« An ETA that slides forward on every poll is not an ETA ») ; l'outil MCP parle de « Builds take hours ».
- L'exemple de la page produit va de 2 octobre (demande) à 4 novembre (mise en ligne) pour une file d'attente d'interconnexion ERCOT.
- Le blog annonce « New data and features each week » (changelog).
- Les champs « gated » passent en ligne source par source.

**Lacune.** Pour les données parcellaires d'Enrich (propriétaire, ventes, valeurs, zonage), aucune cadence de mise à jour n'est documentée, et aucune date de lecture ni de millésime n'est renvoyée par valeur. Les seuls indices sont des champs du fournisseur : `reviseddate` (« County-provided last revision date »), `fema_flood_zone_data_date`, `usps_vacancy_date`, `cdl_date`.

---

## 10. Analyse pour Radianz (question 9)

### 10.1 À reprendre

1. **Une enveloppe de fait unique et complète, sur toutes les surfaces.** Mireye ne l'a que dans Fetch. Radianz devrait la rendre identique partout, avec un niveau de détail réglable (`provenance: full | compact`). Contenu proposé :
   - `value`, `unit` ;
   - `status` (`ok` / `absent` / `failed`) ;
   - `source` (identifiant stable du jeu de données **et** de sa version) et `source_url` (lien rejouable vers l'enregistrement) ;
   - deux dates distinctes : la date à laquelle la réalité est décrite (millésime, équivalent de `dataset_vintage`) et la date de lecture (`fetched_at`) ;
   - `confidence` et `flags` ;
   - `method` / `derivation` (formule, version, entrées) pour toute valeur calculée.
2. **Le statut tri-état et la règle « ne jamais mettre en cache un échec »**, plus `null_meaning` dans le catalogue. Ajouter des **mots de couverture** par jeu de données × territoire (`complete` / `partial` / `not_collected`). En multi-pays, la couverture varie fortement (exemples à vérifier côté France : PLU absent du Géoportail de l'urbanisme pour certaines communes, autorisations d'urbanisme, données réseau). La règle « un zéro ne veut pas dire aucun » doit être exprimable.
3. **Un catalogue auto-descriptif géré comme du code** : un fichier par source, des presets, un codegen qui produit la doc, les schémas d'outils MCP et les tests de parité. Exposé avec ETag et les métadonnées `label`, `priority`, `interpretation_hints`, `null_meaning`, `derivation`, `filter_ops`, `returnable`, `ttl`. Clés supplémentaires utiles : `concept` (identifiant de concept indépendant de la source) et `available_in` (pays ou territoires couverts).
4. **Séparer point et contour.** `analysis_point` avec sa `method` ; préfixe `parcel_*` pour les calculs sur contour ; empreintes de contraintes `fatal` / `flag` / `unknown` / `clear` avec des « drivers » cités (seuil, valeur, source). Pour le solaire, c'est le bon format :
   - surface de toiture exploitable ;
   - surface de parking exploitable ;
   - contraintes patrimoniales, de risque ou de servitude ;
   - chaque contrainte justifiée.
5. **Une résolution de localisation disciplinée.**
   - `resolved_location` systématique et qualité de géocodage exposée (en France, la BAN fournit un `type` et un `score`) ;
   - seuil minimal pour sélectionner une parcelle ;
   - jamais de voisin le plus proche silencieux ;
   - `ambiguous` avec la liste des candidats ;
   - départage par numéro de lot ou d'unité.
6. **Les liens entre entités qualifiés.** Le modèle `link_method` / `link_confidence` des permis (identifiant cité, point dans le polygone, adresse) est à généraliser à tous les rattachements de Radianz : établissement ↔ bâtiment, bâtiment ↔ parcelle, toiture ↔ bâtiment, parking ↔ parcelle.
7. **Des erreurs et remarques pensées pour les agents** : `error`, `retryable`, `next_action`, `agent_instruction`, `user_message`, des remarques à code fixe et un texte modifiable (« branch on code »). Plus la consigne d'avouer les hypothèses (`caller_guidance`).
8. **Une recherche typée et bornée** : `{field, op, value}`, périmètre géographique obligatoire, curseur, budget de temps par page, remarques `candidates_not_checked` et `field_unavailable`, comptage gratuit (`limit: 0`). Radianz peut aller plus loin avec un tri explicite sur un score précalculé et documenté, ce que Mireye n'offre pas.
9. **Une économie des appels pensée pour les agents.**
   - Donnée publique gratuite, payant là où il y a un coût réel.
   - Prix indépendant du nombre de champs.
   - Rien de facturé sans résultat.
   - `max_cost_usd` avec devis, idempotence, `operation_id`, relecture.
10. **Un MCP sobre.**
    - Un outil par opération, plus un outil de catalogue, un outil de signalement et un outil de demande de données.
    - Une enveloppe `req` et une `idempotency_key` pour tout ce qui est payant.
    - Des descriptions prescriptives (ALWAYS / NEVER, comment lire l'absence, quoi vérifier d'abord).
    - Des ressources de catalogue et des prompts de rapport.
11. **Une documentation lisible par les LLM** : llms.txt, copie .md de chaque page, un « skill » d'usage, une page publique de problèmes connus, une OpenAPI publique.
12. **Les demandes de données avec dispositions typées** (`matched_existing`, `near_miss_confirm`, `accepted_new`, `rejected` avec `rejection_code` et `routing_hint`). C'est à la fois un outil de priorisation produit et un argument commercial.

### 10.2 Ce qui ne se transpose pas à un modèle multi-pays

1. **Identifiants et unités administratives US codés en dur** (`state2`, `geoid` FIPS, `census_*`, `plss_*`, `szip5`, `dpv_*`, `rdi`, et l'APN qui n'est unique que par comté). Pour Radianz :
   - `country` (ISO 3166-1 alpha-2) obligatoire partout ;
   - identifiants typés par schéma, du genre `FR:IDU:<identifiant parcellaire de 14 caractères>`, `FR:SIREN:…`, `FR:SIRET:…`, `FR:RNB:…` (Référentiel national des bâtiments), `FR:BAN:…` ;
   - unités administratives avec leur code national, plus ISO 3166-2 et NUTS/LAU pour comparer entre pays.
2. **Normes et sources dans les noms de champs.** `nfhl_flood_zone`, `fema_*`, `air_quality_*` (désignations NAAQS), `seismic_design_category` (ASCE 7), `lbcs_*`, `cdl_*`, `egrid_subregion`, `iso_rto`, `qoz`… À N pays, cela explose. Même chose pour les colonnes par marché ou par État : `interconnection_queue_active_capacity_caiso_mw`, `..._ercot_mw`, `fire_hazard_severity_zone_class` (Californie seulement), `air_district_name` (« Null outside California »). Pour Radianz : un **concept canonique** (ex. `flood_hazard_zone`) dont la valeur porte `{code, scheme, label}`, plus un niveau normalisé facultatif (`hazard_level`). Le code d'origine est conservé.
3. **Les unités.** Mélange SI et unités US, chaînes incohérentes. Pour Radianz : SI uniquement en stockage, codes d'unité normalisés (UCUM par exemple), conversion à l'affichage seulement.
4. **« Un état par recherche »** est un artefact de performance américain. Radianz devrait garder l'idée d'un périmètre obligatoire, sous une forme générique : `country` plus une unité administrative (commune, intercommunalité, département) ou un polygone.
5. **Le propriétaire en clair.** Aux États-Unis, le nom du propriétaire est public. En France, l'identité des propriétaires personnes physiques relève des données personnelles (RGPD) et des fichiers fonciers à accès restreint ; seuls les propriétaires personnes morales sont publiés en données ouvertes par la DGFiP (à vérifier précisément). Radianz devrait :
   - lier parcelles et locaux à une entité **Organisation** (SIREN) et à ses **Établissements** (SIRET) ;
   - exclure les personnes physiques.

   Mireye a d'ailleurs sorti les contacts de son API (`pii_contact`).
6. **« Tout est attribut de la parcelle ».** Ce modèle ne convient pas au solaire en toiture et en ombrière : l'objet commercial est le bâtiment, sa toiture ou le parking d'un établissement, souvent répartis sur plusieurs parcelles, ou plusieurs bâtiments sur une même parcelle. Mireye n'a d'ailleurs **aucun champ toiture ni parking**, et pour le réseau seulement des distances et des files d'attente agrégées par comté, sans capacité d'accueil par poste. Pour Radianz :
   - entités de premier rang avec des identifiants stables (parcelle, bâtiment, toiture, parking, établissement, poste) ;
   - liens N–N qualifiés ;
   - vues dénormalisées (« presets ») pour les agents, plutôt qu'un seul objet plat.
7. **Une source anonymisée (`PARCEL_VENDOR`).** Elle s'explique par la licence d'un agrégateur privé. En Europe, beaucoup de sources de référence sont publiques et citables (cadastre, référentiels topographiques, registres d'entreprises, transactions…) : Radianz peut nommer l'éditeur et le millésime réels et doit suivre les licences (Licence Ouverte, ODbL…).
8. **L'absence de date sur les données parcellaires.** Les sources françaises ont des cycles très différents, du quotidien au pluriannuel (à vérifier source par source). Il faut dater chaque fait et publier la cadence par jeu de données × pays.
9. **La règle « rooftop » de géocodage.** Elle est propre au fournisseur américain. Les seuils et les types de position doivent être recalibrés par pays et par géocodeur (BAN en France, autres référentiels ailleurs).
10. **Les grilles climatiques et socio-économiques US** (NREL à environ 4 km, recensement ACS par secteur). Il faut une notion générique d'« unité statistique » et de « grille », avec des niveaux par pays (IRIS et carreaux INSEE en France). Pour l'ensoleillement en toiture, une valeur ponctuelle à 4 km ne suffit pas : il faut une échelle bâtiment ou toiture.
11. **Les prix en dollars, par page de 100.** C'est secondaire (euros, TVA). La logique (gratuit pour le public, forfait par page, payé au succès) reste valable.

### 10.3 Esquisse d'un fait Radianz (proposition, pas un format Mireye)

```json
{
  "entity": {"type": "roof", "id": "FR:RNB:XXXXXXXXXXXX#roof-1", "country": "FR"},
  "fields": {
    "roof_usable_area": {
      "value": 1840.5,
      "unit": "m2",
      "status": "ok",
      "confidence": "medium",
      "flags": [],
      "source": {"dataset": "radianz.roof_segments", "version": "2026-11", "url": "…"},
      "valid_at": "2025-06-30",
      "fetched_at": "2026-11-20T03:12:00Z",
      "derivation": {"method": "radianz.roof_usable_area", "version": "1.2", "inputs": ["FR_IGN_BDTOPO@2025-09", "…"]}
    }
  }
}
```

---

## 11. Ce que je n'ai pas trouvé, et les limites de cette étude

- **Aucun modèle de données formel** (schéma entité-relation) n'est publié. Le modèle ci-dessus est reconstitué à partir des réponses.
- **L'identité du fournisseur parcellaire** n'est jamais donnée (`PARCEL_VENDOR`). Le rapprochement avec Regrid est une inférence.
- **La méthode générale du niveau de confiance** n'est pas décrite, et **aucune politique générale de résolution des conflits** entre sources n'est donnée.
- **La cadence de mise à jour des données parcellaires** (propriétaires, ventes, valeurs, zonage) n'est pas documentée, et Enrich ne date pas ses valeurs.
- **Descriptions et schémas JSON exacts des outils MCP hébergés** : ils ne sont visibles qu'après connexion OAuth, ce qui est exclu par la règle. J'ai utilisé la doc et le paquet PyPI 0.7.1, ancien et en partie obsolète.
- **Endpoints publics non appelés** : `GET /v1/meta/plans`, `/v1/meta/fields`, `/v1/enrich/fields` et `/v1/search/fields` n'ont pas été interrogés, puisqu'ils sont sur `api.mireye.com` et que la règle interdisait d'appeler l'API. J'ai utilisé les pages de doc équivalentes : prix et comptes sont donc ceux de la doc à la date de consultation.
- **Structures internes non détaillées** : la liste des « 60 » champs Permits de la page d'accueil, la liste complète des prompts MCP, et la structure de `parcel_constraint_zones`, `parcel_ranked_blocks` et `owner_assemblage` (seules leurs descriptions existent).
- **Pages inaccessibles** : la page « Parcel Discovery » (templates) et les versions .md des billets de blog renvoient une 404. Un billet a été lu via sa version HTML (« Do parking lots have solar potential? »). Il annonce un dépôt `Mireye-Labs/solar-carport-siting`, non consulté.
- **Pas de plafond global** du nombre de résultats Search : seulement 100 par page et les limites de temps.
- **Conditions d'utilisation (Terms) non lues** : pour la réutilisation des résultats, la page de prix dit « We'll confirm the terms for your use of the results ».
- **Incohérences relevées dans la doc** :
  - nombre de faits : « 600+ » (site) contre 581 champs Enrich et 395 Fetch (doc) ;
  - liste d'outils MCP incomplète dans llms.txt et skills.md ;
  - `parcel_id` annoncé dans Enrich et Search mais absent de leurs catalogues ;
  - promesse « date + lien » sur chaque valeur, tenue par Fetch seulement.

---

## 12. URLs consultées

**Site www.mireye.com (copies Markdown)**
- https://www.mireye.com/llms.txt
- https://www.mireye.com/llms-full.txt (recherches ciblées : pages solutions, blog, Fetch)
- https://www.mireye.com/index.md
- https://www.mireye.com/products.md
- https://www.mireye.com/products/enrich.md
- https://www.mireye.com/products/search.md
- https://www.mireye.com/products/mcp.md
- https://www.mireye.com/products/permits.md
- https://www.mireye.com/products/fetch.md
- https://www.mireye.com/products/agent.md (téléchargée, lue en partie)
- https://www.mireye.com/products/request-any-data.md
- https://www.mireye.com/pricing.md
- https://www.mireye.com/about.md
- https://www.mireye.com/skills.md
- https://www.mireye.com/industries/battery-solar et https://www.mireye.com/blog (via llms-full.txt)
- https://www.mireye.com/blog/solar-carport-siting-texas-retail-parking-lots (HTML converti ; la version .md renvoie 404)
- https://www.mireye.com/templates/parcel-discovery.md (404)

**Documentation docs.mireye.ai** (index : https://docs.mireye.ai/llms.txt)
- Lues en détail :
  - https://docs.mireye.ai/introduction.md, https://docs.mireye.ai/quickstart.md, https://docs.mireye.ai/authentication.md, https://docs.mireye.ai/pricing.md, https://docs.mireye.ai/guides/search-and-enrich.md
  - https://docs.mireye.ai/api-reference/fetch.md, https://docs.mireye.ai/api-reference/fetch-batch.md, https://docs.mireye.ai/api-reference/runs.md, https://docs.mireye.ai/api-reference/run-events.md, https://docs.mireye.ai/api-reference/run-artifacts.md
  - https://docs.mireye.ai/api-reference/geocode.md, https://docs.mireye.ai/api-reference/proximity.md
  - https://docs.mireye.ai/api-reference/search.md, https://docs.mireye.ai/api-reference/search-fields.md, https://docs.mireye.ai/api-reference/get-search-fields.md
  - https://docs.mireye.ai/api-reference/enrich.md, https://docs.mireye.ai/api-reference/enrich-fields.md, https://docs.mireye.ai/api-reference/get-enrich-fields.md, https://docs.mireye.ai/api-reference/enrich-permit-fields.md
  - https://docs.mireye.ai/api-reference/permits.md, https://docs.mireye.ai/api-reference/permits-coverage.md, https://docs.mireye.ai/api-reference/permits-known-issues.md, https://docs.mireye.ai/api-reference/permits-parcels.md, https://docs.mireye.ai/api-reference/search-permits-filter.md
  - https://docs.mireye.ai/api-reference/agent.md, https://docs.mireye.ai/api-reference/meta-fields.md, https://docs.mireye.ai/api-reference/field-catalog.md, https://docs.mireye.ai/api-reference/field-requests.md, https://docs.mireye.ai/api-reference/errors.md
  - https://docs.mireye.ai/api-reference/lookup.md, https://docs.mireye.ai/api-reference/fetch-quote.md
  - https://docs.mireye.ai/mcp/installation.md, https://docs.mireye.ai/mcp/tools.md, https://docs.mireye.ai/mcp/chat.md, https://docs.mireye.ai/mcp/security.md
- Téléchargées et parcourues seulement : https://docs.mireye.ai/api-reference/permits-stats.md, https://docs.mireye.ai/api-reference/field-requests-status.md, https://docs.mireye.ai/api-reference/retries.md, https://docs.mireye.ai/api-reference/reports.md, https://docs.mireye.ai/api-reference/agent-onboarding.md, https://docs.mireye.ai/api-reference/x402-fetch.md, https://docs.mireye.ai/mcp/troubleshooting.md
- OpenAPI : https://docs.mireye.ai/openapi.json (Mireye Earth 0.20.0)

**Tiers publics**
- Registre MCP officiel : https://registry.modelcontextprotocol.io/v0/servers?search=mireye
- PyPI : https://pypi.org/pypi/mireye-mcp/json, wheels `mireye_mcp-0.7.5` (skill `use-mireye`) et `mireye_mcp-0.7.1` (docstrings d'outils historiques) sur files.pythonhosted.org
