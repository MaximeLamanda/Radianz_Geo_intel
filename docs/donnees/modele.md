# Modèle de données commun

**Statut** : proposition du 1er décembre 2026, issue de la [recherche](recherche/README.md). Les points marqués **(à trancher)** ou **(proposé)** sont discutés dans la séance de cadrage. Chaque décision prise est consignée dans un ADR.

Voir aussi : le [mappage par pays](mappage.md), le [catalogue des sources françaises](sources-france.md), l'[ADR-0001](../adr/0001-modele-commun-multi-pays.md) (un modèle pour tous les pays), l'[ADR-0002](../adr/0002-modele-independant-des-cas-d-usage.md) (un modèle pour tous les cas d'usage) et l'[ADR-0003](../adr/0003-parcelle-pivot-et-liens.md) (la parcelle comme pivot). Les appels de modèles de vision sont décrits dans [detection.md](detection.md) ([ADR-0006](../adr/0006-appels-de-modeles-de-vision.md)).

## Ce que la recherche impose

1. **Les besoins sont communs, les sources sont nationales.** Quelques socles seulement couvrent toute l'Europe : l'ensoleillement (PVGIS), l'occupation du sol (Copernicus), Natura 2000 et OpenStreetMap. Parcelles, propriétaires, registres d'entreprises, capacité du réseau et imagerie se traitent pays par pays.
2. **La licence ODbL d'OpenStreetMap s'étend à presque tous les socles européens** : les thèmes bâtiments, routes et limites d'Overture, le modèle de bâtiments du JRC, EUBUCCO, le réseau PyPSA-Eur, et en partie OpenPVMapper. Une base qui mélange ces données avec d'autres, et qui est servie à des clients, doit être publiée sous la même licence.
3. **Mireye montre quoi reprendre et quoi éviter.**
   - À reprendre : l'enveloppe qui accompagne chaque valeur, l'absence typée, le catalogue de champs auto-descriptif, les erreurs écrites pour les agents.
   - À éviter : tout ramener à la parcelle, et graver des normes nationales dans les noms de champs (`fema_*`, `state2`).
4. **Le serveur actuel ne peut pas tout héberger** : 2 vCPU, 8 Go de RAM, 100 Go de disque.

## Principes

1. **Entités communes, sources nationales** ([ADR-0001](../adr/0001-modele-commun-multi-pays.md)). Le modèle est le même partout ; le mappage de chaque pays dit quelle source remplit quel attribut.
2. **Le modèle commun ne connaît aucun métier** ([ADR-0002](../adr/0002-modele-independant-des-cas-d-usage.md)). Il décrit le territoire. Chaque cas d'usage (solaire, développement foncier…) déclare ses sites, ses critères et son index de recherche.
3. **La parcelle est le pivot des jointures, et les sites naissent des liens entre parcelles** ([ADR-0003](../adr/0003-parcelle-pivot-et-liens.md)). Voir la section « Parcelles, liens et sites ».
4. **Une entité n'entre dans le modèle commun que si un cas d'usage déclaré en a besoin (proposé).** Le modèle grandit cas d'usage par cas d'usage, sans chercher à tout décrire d'avance.
5. **Un concept, plusieurs codes.** Un attribut porte un nom neutre (`flood_hazard_zone`, `legal_form`). Sa valeur garde le code d'origine et son schéma, par exemple `{code: "AC1", scheme: "FR:SUP", label: "Monument historique"}`. Aucune norme nationale n'apparaît dans les noms de champs.
6. **Chaque valeur est un fait sourcé** : valeur, unité, source et version, millésime, date de lecture, méthode, confiance, licence (voir plus bas).
7. **L'absence est une réponse.** `absent` (la source dit qu'il n'y a rien), `unknown` (aucune source) et `failed` (source injoignable) sont trois statuts distincts. Un zéro ne sert jamais à dire « inconnu ».
8. **Les liens entre entités sont qualifiés.** Chaque lien dit comment il a été établi (identifiant partagé, intersection géométrique, déclaration) et avec quelle confiance, par exemple la part de la surface d'un parking posée sur une parcelle.
9. **Les identifiants sont typés par pays et par schéma** : `FR:IDU:…`, `FR:RNB:…`, `FR:SIREN:…`, `ES:RC:…`. Les identifiants instables, comme ceux d'Overture (6,55 % des lieux renouvelés en novembre 2026), servent de références, jamais de pivot.
10. **Les nomenclatures européennes servent de pivot** : formes juridiques ISO 20275 (ELF), activités NACE, unités SI. Le code national est conservé à côté.
11. **La licence est suivie champ par champ, et OpenStreetMap est isolé (à trancher).** Voir la section Licences.
12. **Deux niveaux de données** ([ADR-0007](../adr/0007-donnees-stockees-et-a-la-demande.md), 5 décembre 2026) : on stocke les critères de tri et les sources nationales légères ; CoSIA, LiDAR HD, BD ORTHO, OCS GE et les API (BODACC, RNE, Treg) sont lus à la demande sur un objet ou un top N, puis écrits comme faits datés. La capacité d'accueil est lue sur Caparéseau sans être stockée.

Convention : les noms techniques (attributs, valeurs énumérées) sont en anglais `snake_case`, car le produit vise plusieurs pays. La documentation reste en français.

## Trois niveaux

| Niveau | Rôle | Solaire | Développement foncier |
|---|---|---|---|
| **Modèle commun** | Décrire le territoire, sans métier | toitures, parkings, parcelles, organisations, postes électriques… | parcelles, bâtiments, zones d'urbanisme, ventes, permis… |
| **Cas d'usage** | Déclarer les sites et calculer les critères | sites : toitures et parkings ; critères : puissance installable, panneaux existants, propriétaire… | sites : parcelles et unités foncières ; critères : surface libre, zonage, dernière vente, propriétaire… |
| **Index de recherche** | Une table par cas d'usage, une ligne par site, critères déjà calculés | de quelques centaines de milliers à deux millions de lignes en France | des dizaines de millions de parcelles en France : à dimensionner |

## Couches de traitement

| Couche | Contenu | Où |
|---|---|---|
| **Brut** | Les fichiers tels que téléchargés, par source et par millésime, avec une copie de la licence du jour | Stockage de fichiers, hors VPS |
| **National** | Par pays : données nettoyées, typées, reprojetées, avec leurs identifiants nationaux | Machine de calcul, hors VPS |
| **Commun** | Les entités du modèle, leurs faits sourcés et leurs liens qualifiés | Machine de calcul, hors VPS |
| **Index de recherche** | Un index par cas d'usage, une ligne par site | VPS |
| **Couche OSM** | Les données OpenStreetMap et leurs dérivés, publiés sous ODbL | À part du reste |

Depuis l'[ADR-0007](../adr/0007-donnees-stockees-et-a-la-demande.md), la base nationale et commune de la zone pilote tient sur le VPS (environ 70 Go pour l'Occitanie, voir l'[inventaire technique](inventaire-technique.md)) ; le brut peut être effacé après import ou archivé ailleurs. Pour repère côté solaire : l'Occitanie compte 69 129 bâtiments de plus de 1 000 m² d'emprise, et la France 86 848 parkings de plus de 1 500 m² (couche de la Géoplateforme). Cet index tient largement sur le VPS ; les référentiels complets, non.

## Entités du modèle commun

Colonne « Cas d'usage » : **S** solaire, **F** développement foncier.

| Entité | Définition | Attributs principaux | Identifiant | Cas d'usage |
|---|---|---|---|---|
| **Parcelle** | Unité du cadastre | `area` (m²), `cadastral_reference`, `vegetation_area`, `woody_area`, `impervious_area` (m², CoSIA) | national (FR : IDU) | S, F |
| **Unité foncière** | Ensemble de parcelles contiguës appartenant au même propriétaire | `area` (m²), nombre de parcelles | `RZ:UF:<uuid>` | F |
| **Bâtiment** | Construction couverte | `footprint_area` (m²), `height` (m), `building_use`, `roof_material`, `construction_year` | national (FR : RNB) | S, F |
| **Toiture** | Toit d'un bâtiment. Version 0 : une toiture par bâtiment ; les pans viendront avec le LiDAR | `roof_area` (m²), `slope` (°), `azimuth` (°), `existing_pv` (`yes`, `no`, `unknown`), `pv_area` (m²), `pv_coverage` | `<id du bâtiment>#roof-1` | S |
| **Parking** | Aire de stationnement extérieure | `area` (m²), `parking_type` (`surface`, `multi_storey`, `underground`), `existing_pv`, `pv_area` (m²), `pv_coverage` (panneaux détectés, donc ombrières) | national s'il existe, sinon `RZ:PARKING:<uuid>` | S |
| **Droit** | Lien entre une parcelle (ou un local) et une organisation | `right_type` (pleine propriété, bail à construction, emphytéose, gestionnaire…), `valid_at` | — | S, F |
| **Organisation** | Personne morale : société, association, personne publique | `name`, `legal_form` (ELF + code national), `activity` (NACE + code national), `status` (active, cessée), `headcount_band`, `is_company`, `is_public_body` | national (FR : SIREN) ; LEI s'il existe | S, F |
| **Établissement** | Lieu d'activité d'une organisation, souvent l'occupant d'un bâtiment ou d'un parking | `activity`, `status`, position | national (FR : SIRET) | S, F |
| **Adresse** | Adresse normalisée | position, qualité du géocodage | national (FR : identifiant BAN) | S, F |
| **Unité administrative** | Commune, département, région… | `level`, `national_code`, codes NUTS et LAU | code national (FR : code INSEE) | S, F |
| **Zone réglementaire** | Urbanisme, patrimoine, risque, protection de la nature | `zone_category` (concept commun), code national (ex. `FR:SUP:AC1`, zone `AU` d'un PLU), règles propres au pays | national | S, F |
| **Transaction** | Vente d'un bien (FR : DVF) | `date`, `price`, `property_type`, `area` | national | F |
| **Autorisation d'urbanisme** | Permis de construire, d'aménager, de démolir… | `permit_type`, `date`, `status`, demandeur s'il est une personne morale | national | F |
| **Poste électrique** | Poste source, poste HTA/BT ou poste de transport | `substation_type`, `voltage` (kV), `operator`, code du gestionnaire | national (FR : code poste RTE à 5 caractères) | S |
| **Capacité réseau** | Capacité d'accueil publiée pour un poste ou pour une zone | valeur (MW) **ou** classe (disponible, saturé…), géométrie ponctuelle **ou** zonale, `indicative` | — | S |
| **Installation de production** | Installation photovoltaïque existante, connue par un registre | `capacity` (kWc), `commissioning_date`, niveau d'agrégation | registre national | S |
| **Détection** | Objet repéré par vision par ordinateur sur une image aérienne | `detected_object` (`pv_panels`), polygone, `label`, `confidence`, version du modèle, image source et sa date — voir [detection.md](detection.md) | `RZ:DET:<uuid>` | S |
| **Profil d'entreprise** | Fiche d'une organisation achetée à un fournisseur payant (companydata.com ou autre) | SIREN, site web (URL), chiffre d'affaires, effectif, secteur | rattaché par le SIREN | S, F |
| **Point d'intérêt** | Lieu d'activité tel qu'il apparaît publiquement (commerce, entrepôt, enseigne), issu d'Overture | nom, catégorie, marque, site web (URL), confiance | identifiant Overture (instable, référence seulement) | S, F |
| **Ensoleillement** | Ressource solaire d'un point ou d'une maille | `irradiation` (kWh/m²/an), `specific_yield` (kWh/kWc/an) | — | S |

Le modèle ne contient ni `installable_capacity` ni « constructibilité » : ce sont des critères, calculés par un cas d'usage.

## Parcelles, liens et sites

Décidé par l'[ADR-0003](../adr/0003-parcelle-pivot-et-liens.md).

- **La parcelle est le pivot des jointures.** Propriétaires, ventes, permis, zonages et servitudes s'y rattachent par la référence cadastrale.
- **Les objets physiques restent des entités**, reliées aux parcelles avec la part de leur surface sur chacune. Exemple : une parcelle de zone d'activités porte huit bâtiments, dont deux ont des panneaux. Si les toitures devenaient des attributs de la parcelle, le critère « sans panneaux » deviendrait faux.
- **Deux parcelles sont liées quand elles partagent quelque chose**, et le lien passe par l'objet partagé :

  | Lien | Ce qui est partagé | Exemple |
  |---|---|---|
  | Bâtiment | un bâtiment à cheval sur plusieurs parcelles | un entrepôt construit sur trois parcelles |
  | Parking | un parking à cheval sur plusieurs parcelles | le parking d'un centre commercial sur six parcelles et trois propriétaires |
  | Propriétaire proche | une organisation et une limite commune | l'unité foncière d'une société |
  | Propriétaire lointain | une organisation | les douze entrepôts d'un logisticien dans la région |
  | Contiguïté | une limite commune | deux parcelles voisines de propriétaires différents |

  Ces liens ne sont pas stockés deux à deux : une organisation qui possède 3 000 parcelles créerait 4,5 millions de liens. On les obtient en passant par l'objet partagé.
- **Un site est un assemblage**, selon une règle propre à chaque cas d'usage :
  - foncier : l'unité foncière (parcelles contiguës d'un même propriétaire), étendue aux parcelles qui portent un même bâtiment ;
  - solaire : la toiture ou le parking, avec les parcelles qu'il recouvre et leurs propriétaires.
- **Le portefeuille** d'une organisation est l'ensemble de ses parcelles, contiguës ou non. En solaire, il permet d'aborder une société pour douze toitures d'un coup ; en foncier, de voir tout ce qu'un propriétaire détient.
- **La filiation** relie une parcelle à celles qui la remplacent après une division ou une fusion. Sans elle, les ventes et les permis enregistrés sous l'ancienne référence se perdent. Elle est à reconstituer par comparaison géométrique entre millésimes, faute de filiation ouverte connue (à vérifier).
- **Limite** : l'unité foncière et le portefeuille ne se calculent que pour les organisations. Les parcelles des particuliers restent sans propriétaire identifié.

## Cas d'usage

### Solaire en toiture et parking (premier cas d'usage)

- **Sites** : toitures et parkings.
- **Critères** :
  - surface utile, puissance installable (kWc), productible (kWh/an) ;
  - panneaux ou ombrières existants ;
  - statut du propriétaire (société identifiée, personne publique, inconnu) et occupant ;
  - niveau de raccordement (BT ou HTA), poste électrique et capacité réseau ;
  - effet des zones réglementaires sur le solaire (`blocking`, `to_check`, `none`), par exemple « à vérifier » dans le périmètre d'un monument historique.
- **Requête de référence** : voir le [cadrage](../cadrage.md).

### Développement foncier (construit en parallèle du solaire)

- **Sites** : parcelles et unités foncières.
- **Premier client** : le foncier économique détenu par des sociétés (voir le [cadrage](../cadrage.md)).
- **Critères possibles** : surface, part non bâtie, zonage d'urbanisme, risques, dernière vente et son prix, permis récents à proximité, propriétaire personne morale ou non identifié, desserte.
- **Limites connues** :
  - les propriétaires sont souvent des particuliers : leur identité n'est pas publique, et Radianz ne l'expose pas (statut « non identifié ») ;
  - une unité foncière suppose de connaître le propriétaire : on ne peut la calculer que pour les personnes morales ;
  - les règles du PLU (hauteur, emprise…) sont locales et difficiles à normaliser, même en France ;
  - les conditions d'utilisation de DVF interdisent de ré-identifier les personnes.

### Autres cas d'usage possibles

Stockage par batteries, bornes de recharge, data centers : ils réutilisent les parcelles, le réseau électrique et les organisations. Ce sont les cibles du critère de pivot (voir le [cadrage](../cadrage.md)).

## Critères partagés

Un critère utile à plusieurs cas d'usage est calculé une seule fois. Exemples :
- distance au poste électrique : solaire, batteries, data centers ;
- propriétaire personne morale : solaire, foncier ;
- contraintes de patrimoine et de risques : tous les cas d'usage.

## Liens

| Lien | Méthode habituelle | Qualification |
|---|---|---|
| Toiture → Bâtiment | construction | — |
| Bâtiment → Parcelles | intersection géométrique (le RNB et la BDNB la précalculent en France) | part de l'emprise sur chaque parcelle |
| Parking → Parcelles | intersection géométrique (aucun identifiant n'existe) | part de la surface sur chaque parcelle |
| Unité foncière → Parcelles | contiguïté et même propriétaire | — |
| Parcelle → Organisation, via un Droit | identifiant partagé (FR : IDU → SIREN) | type de droit, millésime |
| Bâtiment ou Parking → Établissement occupant | position de l'établissement dans l'emprise | distance, nombre de candidats |
| Transaction ou Autorisation d'urbanisme → Parcelles | identifiant partagé (FR : IDU) | — |
| Parcelle → Parcelles qui la remplacent (filiation) | comparaison géométrique entre millésimes | part de recouvrement |
| Objet → Poste électrique | rattachement de la commune à ses postes (FR : registre national des installations) ou distance | méthode, distance |
| Point d'intérêt → Parcelle | intersection géométrique | — |
| Profil d'entreprise → Organisation | SIREN (code national) | — |
| Point d'intérêt → Profil d'entreprise | site web (URL) commun | confiance du rapprochement |
| Objet → Détection | intersection géométrique | confiance de la détection |

## L'enveloppe d'un fait

Proposition, à confronter à la conception du MCP. Exemple fictif, sur un critère du cas d'usage solaire :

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

## Licences (décidé pour les parkings : [ADR-0004](../adr/0004-parkings-openstreetmap-couche-separee.md))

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

1. Les règlements des PLU : zonage seul, ou extraction des règles (hauteur, emprise, reculs) ?
2. L'architecture de licence.
3. La reformulation du critère réseau de la requête de référence.
4. Les identifiants, et la stabilité des objets d'un millésime à l'autre.
5. La granularité de la provenance.
6. Le partage entre index de recherche et référentiels.
7. Propriétaire ou occupant : qui le prospecteur doit-il contacter ?
8. Le format du mappage : un document, ou un fichier déclaratif lu par le code.
9. La filiation des parcelles : existe-t-il une source ouverte, ou faut-il la reconstituer ?
