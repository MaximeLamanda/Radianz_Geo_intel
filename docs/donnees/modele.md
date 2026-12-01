# Modèle de données commun

**Statut** : proposition du 1er décembre 2026, issue de la [recherche](recherche/README.md). Les points marqués **(à trancher)** sont discutés dans la séance de cadrage. Chaque décision prise est consignée dans un ADR.

Voir aussi : le [mappage par pays](mappage.md), le [catalogue des sources françaises](sources-france.md) et l'[ADR-0001](../adr/0001-modele-commun-multi-pays.md).

## Ce que la recherche impose

1. **Les besoins sont communs, les sources sont nationales.** Quelques socles seulement couvrent toute l'Europe : l'ensoleillement (PVGIS), l'occupation du sol (Copernicus), Natura 2000 et OpenStreetMap. Parcelles, propriétaires, registres d'entreprises, capacité du réseau et imagerie se traitent pays par pays.
2. **La licence ODbL d'OpenStreetMap s'étend à presque tous les socles européens** : les thèmes bâtiments, routes et limites d'Overture, le modèle de bâtiments du JRC, EUBUCCO, le réseau PyPSA-Eur, et en partie OpenPVMapper. Une base qui mélange ces données avec d'autres, et qui est servie à des clients, doit être publiée sous la même licence.
3. **Mireye montre quoi reprendre et quoi éviter.**
   - À reprendre : l'enveloppe qui accompagne chaque valeur, l'absence typée, le catalogue de champs auto-descriptif, les erreurs écrites pour les agents.
   - À éviter : tout ramener à la parcelle, et graver des normes nationales dans les noms de champs (`fema_*`, `state2`).
4. **Le serveur actuel ne peut pas tout héberger** : 2 vCPU, 8 Go de RAM, 100 Go de disque.

## Principes

1. **Entités communes, sources nationales** ([ADR-0001](../adr/0001-modele-commun-multi-pays.md)). Le modèle est le même partout ; le mappage de chaque pays dit quelle source remplit quel attribut.
2. **Le site est l'unité de prospection (à trancher).** C'est une toiture ou un parking, pas une parcelle. Un hypermarché repose souvent sur plusieurs parcelles, et une parcelle de zone d'activités porte souvent plusieurs bâtiments.
3. **Un concept, plusieurs codes.** Un attribut porte un nom neutre (`flood_hazard_zone`, `legal_form`). Sa valeur garde le code d'origine et son schéma, par exemple `{code: "AC1", scheme: "FR:SUP", label: "Monument historique"}`. Aucune norme nationale n'apparaît dans les noms de champs.
4. **Chaque valeur est un fait sourcé** : valeur, unité, source et version, millésime, date de lecture, méthode, confiance, licence (voir plus bas).
5. **L'absence est une réponse.** `absent` (la source dit qu'il n'y a rien), `unknown` (aucune source) et `failed` (source injoignable) sont trois statuts distincts. Un zéro ne sert jamais à dire « inconnu ».
6. **Les liens entre entités sont qualifiés.** Chaque lien dit comment il a été établi (identifiant partagé, intersection géométrique, déclaration) et avec quelle confiance, par exemple la part de la surface d'un parking posée sur une parcelle.
7. **Les identifiants sont typés par pays et par schéma** : `FR:IDU:…`, `FR:RNB:…`, `FR:SIREN:…`, `ES:RC:…`. Les identifiants instables, comme ceux d'Overture (6,55 % des lieux renouvelés en novembre 2026), servent de références, jamais de pivot.
8. **Les nomenclatures européennes servent de pivot** : formes juridiques ISO 20275 (ELF), activités NACE, unités SI. Le code national est conservé à côté.
9. **La licence est suivie champ par champ, et OpenStreetMap est isolé (à trancher).** Voir la section Licences.
10. **Deux niveaux de service (à trancher)** : un index de recherche léger servi par le VPS, et des référentiels complets traités ailleurs ou interrogés à la demande.

Convention : les noms techniques (attributs, valeurs énumérées) sont en anglais `snake_case`, car le produit vise plusieurs pays. La documentation reste en français.

## Couches de traitement

| Couche | Contenu | Où |
|---|---|---|
| **Brut** | Les fichiers tels que téléchargés, par source et par millésime, avec une copie de la licence du jour | Stockage de fichiers, hors VPS |
| **National** | Par pays : données nettoyées, typées, reprojetées, avec leurs identifiants nationaux | Machine de calcul, hors VPS |
| **Commun** | Les entités du modèle, leurs faits sourcés et leurs liens qualifiés | Machine de calcul, hors VPS |
| **Index de recherche** | Une ligne par site, avec tous les critères du tri de masse déjà calculés | VPS |
| **Couche OSM** | Les données OpenStreetMap et leurs dérivés, publiés sous ODbL | À part du reste |

Ordre de grandeur de l'index pour la France : de quelques centaines de milliers à deux millions de sites. Pour repère, l'Occitanie compte 69 129 bâtiments de plus de 1 000 m² d'emprise, et la France 86 848 parkings de plus de 1 500 m² (couche de la Géoplateforme). L'index tient largement sur le VPS ; les référentiels complets, non.

## Entités

| Entité | Définition | Attributs principaux | Identifiant |
|---|---|---|---|
| **Site** | Surface candidate à une installation photovoltaïque : une toiture ou un parking. Unité des résultats de recherche | `site_type` (`roof`, `parking`), `usable_area` (m²), `installable_capacity` (kWc), `annual_yield` (kWh/an), `existing_pv` (`yes`, `no`, `unknown`), `owner_status`, `grid_connection_level` (BT, HTA), `constraints` | `RZ:SITE:<uuid>` |
| **Bâtiment** | Construction couverte | `footprint_area` (m²), `height` (m), `building_use`, `roof_material`, `construction_year` | national (FR : RNB) |
| **Toiture** | Toit d'un bâtiment. Version 0 : une toiture par bâtiment ; les pans viendront avec le LiDAR | `roof_area` (m²), `slope` (°), `azimuth` (°), `usable_area` (m²), méthode (forfait ou LiDAR) | `<id du bâtiment>#roof-1` |
| **Parking** | Aire de stationnement extérieure | `area` (m²), `parking_type` (`surface`, `multi_storey`, `underground`), `has_canopy` | national s'il existe, sinon `RZ:PARKING:<uuid>` |
| **Parcelle** | Unité du cadastre | `area` (m²), `cadastral_reference` | national (FR : IDU) |
| **Droit** | Lien entre une parcelle (ou un local) et une organisation | `right_type` (pleine propriété, bail à construction, emphytéose, gestionnaire…), `valid_at` | — |
| **Organisation** | Personne morale : société, association, personne publique | `name`, `legal_form` (ELF + code national), `activity` (NACE + code national), `status` (active, cessée), `headcount_band`, `is_company`, `is_public_body` | national (FR : SIREN) ; LEI s'il existe |
| **Établissement** | Lieu d'activité d'une organisation, souvent l'occupant d'un site | `activity`, `status`, position | national (FR : SIRET) |
| **Adresse** | Adresse normalisée | position, qualité du géocodage | national (FR : identifiant BAN) |
| **Unité administrative** | Commune, département, région… | `level`, `national_code`, codes NUTS et LAU | code national (FR : code INSEE) |
| **Poste électrique** | Poste source, poste HTA/BT ou poste de transport | `substation_type`, `voltage` (kV), `operator`, code du gestionnaire | national (FR : code poste RTE à 5 caractères) |
| **Capacité réseau** | Capacité d'accueil publiée pour un poste ou pour une zone | valeur (MW) **ou** classe (disponible, saturé…), géométrie ponctuelle **ou** zonale, `indicative` | — |
| **Installation de production** | Installation photovoltaïque existante, connue par un registre | `capacity` (kWc), `commissioning_date`, niveau d'agrégation | registre national |
| **Détection** | Objet repéré par vision par ordinateur sur une image aérienne | `detected_object` (`pv_panels`, `canopy`, `parking`), `confidence`, version du modèle, date de l'image | `RZ:DET:<uuid>` |
| **Zone réglementaire** | Patrimoine, risque, protection de la nature, urbanisme | `zone_category` (concept commun), code national (ex. `FR:SUP:AC1`), `solar_effect` (`blocking`, `to_check`, `none`) | national |
| **Ensoleillement** | Ressource solaire d'un point ou d'une maille | `irradiation` (kWh/m²/an), `specific_yield` (kWh/kWc/an) | — |

Plus tard, selon les cibles : Occupation du sol, Transaction, Autorisation d'urbanisme, Point d'intérêt.

## Liens

| Lien | Méthode habituelle | Qualification |
|---|---|---|
| Toiture → Bâtiment | construction | — |
| Bâtiment → Parcelles | intersection géométrique (le RNB et la BDNB la précalculent en France) | part de l'emprise sur chaque parcelle |
| Parking → Parcelles | intersection géométrique (aucun identifiant n'existe) | part de la surface sur chaque parcelle |
| Parcelle → Organisation, via un Droit | identifiant partagé (FR : IDU → SIREN) | type de droit, millésime |
| Site → Établissement occupant | position de l'établissement dans l'emprise | distance, nombre de candidats |
| Site → Poste électrique | rattachement de la commune à ses postes (FR : registre national des installations) ou distance | méthode, distance |
| Site → Détection | intersection géométrique | confiance de la détection |

## L'enveloppe d'un fait

Proposition, à confronter à la conception du MCP. Exemple fictif :

```json
{
  "installable_capacity": {
    "value": 276,
    "unit": "kWc",
    "status": "ok",
    "confidence": "medium",
    "method": {"type": "computed", "name": "usable_area_x_ratio", "version": "0.1"},
    "sources": [
      {"dataset": "FR:IGN:BDTOPO", "version": "3.5 (2026-09-15)", "license": "Licence Ouverte 2.0"}
    ],
    "valid_at": "2026-09-15",
    "fetched_at": "2026-11-20"
  }
}
```

- `status` : `ok`, `absent`, `unknown` ou `failed`.
- `method.type` : `observed` (lu dans une source), `computed` (calculé), `detected` (vision par ordinateur) ou `declared` (registre).
- `valid_at` : la date à laquelle la valeur décrit la réalité (millésime). `fetched_at` : la date de lecture.
- Un mode compact (la valeur seule) sert au tri de masse ; le mode complet sert à la fiche d'un site.

## Identifiants par pays

| Entité | France | Allemagne | Pays-Bas | Belgique | Royaume-Uni | Espagne |
|---|---|---|---|---|---|---|
| Parcelle | IDU (14 caractères) | `flstkennz` (20 caractères) | référence du Kadaster | CaPaKey (17 caractères) | identifiant INSPIRE ; numéro de titre | référence cadastrale |
| Bâtiment | identifiant RNB (12 caractères) | `oid` ALKIS | identifiant BAG (16 chiffres) | OIDN (GRB, Flandre) | UPRN | référence cadastrale |
| Organisation | SIREN | tribunal + numéro HRB ; numéro d'acteur MaStR | numéro KvK (8 chiffres) | numéro d'entreprise BCE | `CompanyNumber` | à préciser |

Italie et Portugal : à préciser.

## Nomenclatures

| Concept | Pivot européen | France |
|---|---|---|
| Forme juridique | ISO 20275 (liste ELF du GLEIF) | catégorie juridique de l'INSEE |
| Activité | NACE | NAF rév. 2, puis NAF 2025 à partir de janvier 2027 |
| Territoire | ISO 3166 ; codes NUTS et LAU gardés comme attributs | codes INSEE (COG) |
| Usage du sol | HILUCS (INSPIRE) | zonage du PLU |
| Unités | SI, codes UCUM | — |

Les géométries GISCO (NUTS, LAU) sont interdites d'usage commercial : on ne garde que leurs codes.

## Licences (à trancher)

Proposition issue de l'analyse de l'ODbL et des lignes directrices de l'OSMF (détail dans [recherche/multi-pays.md](recherche/multi-pays.md), section 2) :

1. **Un socle sans ODbL** pour les entités principales : sources nationales ouvertes (Licence Ouverte, CC BY 4.0, OGL…), lieux d'Overture (CDLA-Permissive 2.0), PVGIS, Copernicus.
2. **Une couche OSM séparée**, publiée sous ODbL, seulement pour ce qui n'a pas d'alternative (certains parkings, postes électriques, panneaux observés). On la relie au socle **par référence**. On ne fusionne jamais, pour un même type d'objet et dans un même pays, des données OSM avec une autre source.
3. **À terme, nos propres détections** sur orthophotos ouvertes remplacent la couche OSM. Selon les lignes directrices de l'OSMF, les prédictions d'un modèle ne sont pas soumises à l'ODbL, même si OSM a servi à l'entraînement.
4. **La licence est tracée champ par champ et archivée au téléchargement**, car les licences changent : les empreintes de bâtiments de Microsoft sont passées de l'ODbL à la CDLA-Permissive 2.0.
5. **Un juriste relit le montage avant la mise en production.**

**Sources écartées** :
- Fichiers fonciers, DV3F et BDNB « ayant droit » : réservés aux ayants droit publics.
- Géométries GISCO et carte ENTSO-E : usage commercial interdit.
- Caparéseau, tant que RTE n'a pas donné son accord écrit.

## Questions ouvertes

Elles sont traitées une par une dans la séance de cadrage :

1. Le site comme unité de prospection.
2. L'architecture de licence.
3. La reformulation du critère réseau de la requête de référence.
4. Les identifiants, et la stabilité des sites d'un millésime à l'autre.
5. La granularité de la provenance.
6. Le partage entre index de recherche et référentiels.
7. Propriétaire ou occupant : qui le prospecteur doit-il contacter ?
8. Le format du mappage : un document, ou un fichier déclaratif lu par le code.
