# Données ouvertes françaises : foncier, bâti, toitures, parkings, propriétaires, entreprises, adresses, unités administratives, imagerie, altimétrie

Inventaire réalisé pour Radianz (requête de référence : toitures > 1 000 m² et parkings > 1 500 m² sans panneaux, près d'un poste source avec capacité, propriétaire = société, en Occitanie, classés par puissance installable).

- **Date de consultation de toutes les sources : 1er décembre 2026.** Les dates de millésime et de mise à jour citées sont celles affichées par les producteurs ce jour-là.
- **Méthode** : lecture des fiches des producteurs (data.gouv.fr, sites IGN/Géoplateforme, INSEE, DGFiP, Cerema, CSTB, ADEME, SDES, INPI), des descriptifs de contenu officiels (PDF/ODT téléchargés et lus), et interrogation directe des API et services officiels (Géoplateforme WFS et service de téléchargement, API BDNB open, API data-fair de l'ADEME, API DiDo du SDES, taginfo OpenStreetMap).
- **« Mesure maison »** : chiffre calculé par nous le 01/12/2026 en interrogeant un service officiel ; la requête est décrite pour pouvoir la refaire.
- **« Non vérifié »** : point que nous n'avons pas pu confirmer sur une source primaire. Aucun chiffre n'a été inventé.
- Note de méthode : le quota de recherches web de la session a été épuisé en cours de travail ; les dernières vérifications ont été faites uniquement par lecture directe d'URL connues. Quelques points restent donc marqués « non vérifié ».

---

## Synthèse

### Tableau des sources

| id-court | Source | Entités alimentées | Priorité | Licence | Dernier millésime / MAJ vue |
|---|---|---|---|---|---|
| `cadastre-etalab` | Cadastre Etalab | Parcelle, Bâtiment, Unité administrative | P0 | Licence Ouverte | PCI sept. 2026 (publié 05/10/2026) |
| `ign-parcellaire-express` | Parcellaire Express (PCI), IGN | Parcelle, Bâtiment | P1 | Licence Ouverte 2.0 | édition 2026-06-01 vue ; fiche MAJ 09/09/2026 |
| `ign-bdtopo-batiment` | BD TOPO, classe Bâtiment | Bâtiment, Toiture | P0 | Licence Ouverte 2.0 | v3.5, édition 2026-09-15 |
| `rnb` | Référentiel national des bâtiments | Bâtiment, Adresse, Parcelle (lien) | P1 | Licence Ouverte 2.0 | export MAJ 29/11/2026 |
| `cstb-bdnb-open` | BDNB open (CSTB) | Bâtiment, Toiture, Organisation, Parcelle | P1 | Licence Ouverte 2.0 | millésime 2026-02.b |
| `ademe-dpe` | Base des DPE (ADEME) | Bâtiment, Installation de production | P2 | Licence Ouverte 2.0 | hebdomadaire, données au 25/11/2026 |
| `ign-lidar-hd` | LiDAR HD (nuages, MNT, MNS, MNH) | Altimétrie, Toiture | P1 | Licence Ouverte 2.0 | MAJ 30/09/2026, couverture en cours |
| `enr-potentiel-solaire-toiture` | Potentiel solaire sur toiture (méthode simplifiée), portail EnR | Toiture, Ensoleillement | P1 | non vérifié | non vérifié |
| `cadastres-solaires-locaux` | Cadastres solaires locaux | Toiture, Ensoleillement, Parking | P2 | variable | variable |
| `ign-ocsge-pv` | OCS GE – Panneaux photovoltaïques | Installation de production | P1 | non vérifié (IGN) | édition 2025-11-01 |
| `ign-bdtopo-parking` | BD TOPO, Équipement de transport « Parking » | Parking | P0 | Licence Ouverte 2.0 | v3.5, édition 2026-09-15 |
| `enr-parkings-sup500` | Parkings de plus de 500 m² (portail EnR) | Parking | P0 | non vérifié | non vérifié |
| `osm-parking` | OpenStreetMap `amenity=parking` | Parking, Installation de production | P1 | ODbL 1.0 | continu (données au 30/11/2026) |
| `pan-bnls` | Base nationale des lieux de stationnement | Parking | P2 | ODbL | obsolète (MAJ 17/09/2025) |
| `ddt-parkings-aper` | Inventaires départementaux parkings > 1 500 m² | Parking | P2 | Licence Ouverte 2.0 | variable (ex. 06/10/2025) |
| `ign-ocsge` | OCS GE | Occupation du sol, Parking (indirect) | P1 | Licence Ouverte 2.0 | 2 millésimes, 3e en préparation |
| `dgfip-pm` | Fichiers des locaux et des parcelles des personnes morales | Organisation, Parcelle | P0 | Licence Ouverte 2.0 | situation au 1er janvier 2026 |
| `cerema-fichiers-fonciers` | Fichiers fonciers | Parcelle, Bâtiment, Organisation | P2 (inaccessible) | accès restreint aux ayants droit | millésime 2025 |
| `dgfip-dvf` | Demandes de valeurs foncières | Transaction | P2 | Licence Ouverte 2.0 + CGU restrictives | MAJ 12/10/2026 (jusqu'au S1 2026) |
| `cerema-dvfplus` | DVF+ open data | Transaction | P2 | Licence Ouverte 2.0 | version 2026.2 annoncée |
| `insee-sirene` | Base Sirene (stocks) | Organisation, Établissement | P0 | Licence Ouverte 2.0 | stock du 01/12/2026 |
| `insee-sirene-geoloc` | Géolocalisation des établissements Sirene | Établissement | P1 | Licence Ouverte 2.0 | MAJ 23/11/2026 |
| `dinum-api-recherche-entreprises` | API Recherche d'entreprises | Organisation, Établissement | P1 | Licence Ouverte (site) | quotidienne |
| `inpi-rne` | Registre national des entreprises | Organisation | P2 | Licence INPI (réutilisation gratuite) | continu |
| `insee-naf-cj` | NAF et catégories juridiques | Organisation | P0 | non vérifié (INSEE) | NAF rév. 2 jusqu'à fin 2026 ; NAF 2025 en janvier 2027 |
| `ban` | Base adresse nationale | Adresse, Parcelle (lien) | P1 | Licence Ouverte 2.0 | MAJ 01/12/2026 |
| `ign-admin-express` | ADMIN EXPRESS | Unité administrative | P0 | Licence Ouverte 2.0 | COG 2026 ; édition mensuelle 2026-11-15 |
| `insee-cog` | Code officiel géographique | Unité administrative | P0 | non vérifié | millésime 2026 |
| `ign-bdortho` | BD ORTHO 20 cm | Imagerie | P0 | Licence Ouverte 2.0 | cycle 3 ans (ex. Haute-Garonne 2025) |
| `ign-rgealti` | RGE ALTI | Altimétrie | P2 | Licence Ouverte 2.0 | MAJ arrêtée en 2024 |
| `sdes-sitadel` | Liste des autorisations d'urbanisme (Sitadel) | Autorisation d'urbanisme, Organisation | P1 | Licence Ouverte | millésime 2026-11 (données à fin oct. 2026) |

### Constats clés

1. **Le chaînon « propriétaire société » existe en open data** : le fichier DGFiP des parcelles et des locaux des personnes morales (situation au 1er janvier 2026, Licence Ouverte 2.0) donne pour chaque parcelle ou local détenu par une personne morale le **SIREN**, le code droit, la forme juridique et la dénomination. Il exclut les sociétés unipersonnelles et les entrepreneurs individuels, et contient des SIREN fictifs (commençant par « U »).
2. **La jointure vers le propriétaire passe toujours par la parcelle (IDU, 14 caractères)**. Le fichier des locaux des personnes morales n'a ni identifiant de local ni identifiant de bâtiment. Il n'existe aucun identifiant administratif qui relie directement un bâtiment ou un parking à un SIREN.
3. **Mesure maison sur la BDNB open (millésime 2026-02.b)** : en Occitanie, **49,9 %** des groupes de bâtiments de plus de 1 000 m² d'emprise ont au moins un SIREN de personne morale propriétaire (34 494 sur 69 129). La part monte à 68 % en Haute-Garonne et 76 % dans l'Hérault, et tombe à 22–28 % dans l'Aveyron, le Gers et le Lot. Ce chiffre inclut les personnes publiques et les SCI : la part de « sociétés » au sens strict reste à mesurer.
4. **Aucune donnée nationale ouverte ne décrit les pans de toit** (pente, orientation, surface utile). La BD TOPO donne l'emprise, la hauteur, les altitudes min/max du toit et un code matériau de toiture issu des fichiers fonciers, renseigné pour environ la moitié des bâtiments seulement. Pente et orientation sont à calculer à partir du LiDAR HD (MNS 50 cm), dont la couverture complète est annoncée pour fin 2026 sans confirmation à ce jour.
5. **Parkings : la BD TOPO ne saisit les parkings privés qu'à partir de 0,5 ha** (5 000 m²). Pour la tranche 1 500–5 000 m² de la loi APER, il faut la couche « Parkings de plus de 500 m² » du portail EnR (86 913 parkings > 1 500 m² en France dont 8 839 en Occitanie, mesure maison), OpenStreetMap (550 523 objets `amenity=parking`, mais sous licence ODbL) ou une détection sur image. Aucune base nationale officielle et maintenue ne recense les parkings visés par la loi APER avec leur propriétaire.
6. **Panneaux existants : aucune couche nationale ouverte des panneaux en toiture ou en ombrière.** On dispose de l'OCS GE « Panneaux photovoltaïques » (installations **au sol** seulement), d'OpenStreetMap (82 777 objets `generator:source=solar`) et d'un champ PV dans les DPE logements. La détection par vision par ordinateur de Radianz est donc un vrai différenciateur, et elle repose sur la BD ORTHO 20 cm (cycle de 3 ans).
7. **Le RNB est la clé pivot bâtiment** : identifiant de 12 caractères, liens vers la BD TOPO, la BDNB, les adresses BAN et les parcelles (lien **géométrique** avec taux de recouvrement), API ouverte à 20 requêtes/s, export national CSV de 10,4 Go. Les DPE de l'ADEME portent déjà l'ID-RNB (43 % des DPE tertiaires, mesure maison).
8. **Risques de licence** : OpenStreetMap et la BNLS sont sous ODbL (partage à l'identique d'une base dérivée), à isoler du reste. Les Fichiers fonciers du Cerema sont réservés aux ayants droit publics : **inutilisables dans un produit commercial**. Les CGU de DVF interdisent la ré-identification des personnes et l'indexation par les moteurs de recherche.
9. **Risques de données personnelles** : les entrepreneurs individuels (catégorie juridique 1000) sont des personnes physiques. Sirene impose de respecter le statut de diffusion le plus récent. Les dirigeants du RNE sont des données personnelles (décret n° 2025-840 sur la confidentialité du domicile). Les dénominations de SCI familiales peuvent contenir des noms de personnes.
10. **Changement de nomenclature imminent** : la NAF rév. 2 s'arrête fin 2026 et la **NAF 2025 entre en vigueur en janvier 2027**. Les codes APE de Sirene vont changer : il faut prévoir les deux nomenclatures.

---

## 1. Foncier et parcelles

### Encadré : format de l'identifiant de parcelle (IDU)

- **Composition** (Parcellaire Express, descriptif de contenu v1.1) : `IDU = CODE_DEP + CODE_COM + COM_ABS + SECTION + NUMERO`, soit code département [2 car.], code commune [3 car.], code de la commune absorbée [3 car.], section [2 car.], numéro de parcelle [4 car.] : **14 caractères**. Pour Paris, Lyon et Marseille, le code commune est remplacé par le **code d'arrondissement** (`CODE_DEP + CODE_ARR + COM_ABS + SECTION + NUMERO`). `COM_ABS` vaut `000` si la commune n'a pas fusionné.
- **Équivalences** : c'est le même identifiant que `idpar` des Fichiers fonciers (« Référence unique de la parcelle sur 14 caractères alphanumériques », Cerema), que l'`id` des parcelles du cadastre Etalab (exemple réel : `31001000AB0021` = commune 31001, préfixe 000, section AB, parcelle 0021) et que le `parcelle_id` de la BDNB (« Concaténation de ccodep, ccocom, ccopre, ccosec, dnupla »).
- **Pièges de reconstruction** depuis les fichiers DGFiP des personnes morales :
  - le préfixe y est « à blanc » quand il n'y a pas de commune absorbée, il faut le remplacer par `000` ;
  - la section peut avoir « 1 lettre cadrée à droite ou 2 lettres, ou – en Alsace Moselle – 2 chiffres ». Il faut la normaliser sur 2 caractères ; le caractère de remplissage exact utilisé par Etalab (« 0 ») n'a pas été vérifié sur échantillon ;
  - le numéro de plan est à compléter sur 4 caractères ;
  - pour les DOM, le code département vaut 97 et c'est le **code direction** (1, 2, 3, 4 ou 6) qui distingue les départements. La reconstruction du code INSEE à 5 caractères est à tester (non vérifié) ;
  - le fichier DGFiP utilise les codes d'arrondissement pour Paris (101–120), Lyon (381–389) et Marseille (201–216).
- **Stabilité** : l'IDU change lors des divisions et réunions de parcelles. Le RNB ne conserve que la dernière version du cadastre (« Le RNB ne contient pas l'historique et la filiation des parcelles »). Des fichiers « Documents de filiation informatisés (DFI) » des parcelles existent sur data.gouv.fr (producteur non vérifié), non étudiés ici.
- Références : https://data.geopf.fr/annexes/ressources/documentation/DC_Parcellaire_Express_%28PCI%29_1-1.pdf ; https://doc-datafoncier.cerema.fr/doc/export/131 ; https://cadastre.data.gouv.fr/data/etalab-cadastre/latest/geojson/communes/31/31001/cadastre-31001-parcelles.json.gz ; https://bdnb.io/schema/latest/bdnb_v07/tables/parcelle.html

### Cadastre Etalab (`cadastre-etalab`)
- **Producteur** : DINUM / Etalab (data.gouv.fr), à partir du PCI Vecteur (EDIGÉO) de la DGFiP. Les données de l'Eurométropole de Strasbourg sont désormais intégrées au PCI Vecteur.
- **Couverture** : France. Selon la fiche, « L'ensemble des communes de France sont couvertes par le PCI Vecteur (depuis le 1er septembre 2025) ».
- **Contenu utile** :
  - couches `parcelles`, `batiments`, `sections`, `feuilles`, `lieux_dits`, `communes`, `prefixes_sections` (bêta), `subdivisions_fiscales` (bêta) ;
  - propriétés vérifiées d'une parcelle : `id`, `commune`, `prefixe`, `section`, `numero`, `contenance` (surface fiscale en m²), `arpente`, `created`, `updated` ;
  - propriétés de la couche `batiments` : non vérifiées (téléchargement refusé par le serveur pendant l'étude). Le bâti cadastral distingue « bâti dur » et « construction légère » d'après le Parcellaire Express.
- **Entités alimentées** : Parcelle, Bâtiment (emprise cadastrale), Unité administrative (commune, section).
- **Géométrie** : polygones en WGS84 (coordonnées lon/lat dans le GeoJSON).
- **Clés de jointure** : `id` = IDU 14 caractères ; `commune` = code INSEE 5 caractères.
- **Mise à jour** :
  - trimestrielle (« Mise à jour tous les 3 mois (selon la livraison par la DGFiP) ») ;
  - dernier millésime affiché « 1er septembre 2026 », publié le 05/10/2026 (« nouveau millésime PCI septembre 2026 ») ; fiche data.gouv.fr mise à jour le 24/11/2026 ;
  - millésimes précédents : 01/07/2026 (PCI juin 2026), 09/04/2026 (PCI mars 2026).
- **Accès et format** :
  - téléchargement par commune, EPCI, département ou France selon la couche, en GeoJSON (gzip), Shapefile, GeoParquet et MBTiles pour les millésimes récents ;
  - volumes : Haute-Garonne `cadastre-31-parcelles.json.gz` 169 Mo, `cadastre-31-batiments.json.gz` 62 Mo (30/09/2026). Il n'y a pas de fichier France pour les parcelles et le bâti ; les fichiers France existent pour les communes (234 Mo), sections (800 Mo) et feuilles (965 Mo).
- **Licence** : « Licence Ouverte / Open Licence » (fiche data.gouv.fr). Obligation : mentionner la source et la date de dernière mise à jour. Le jeu porte le label « Données de forte valeur ».
- **Limites connues** :
  - plan à finalité fiscale ; le guide data.gouv.fr précise que les contours « ne sont pas fiables » (pas de valeur juridique, décalages possibles avec l'imagerie) ;
  - aucune information sur le propriétaire ;
  - la `contenance` est la surface fiscale, pas la surface géométrique.
- **Priorité** : P0. C'est le référentiel parcellaire le plus simple à intégrer (GeoJSON/GeoParquet, `id` = IDU), mis à jour chaque trimestre, base de toute jointure vers le propriétaire.
- **Références** :
  - https://cadastre.data.gouv.fr/datasets/cadastre-etalab
  - https://www.data.gouv.fr/datasets/cadastre
  - https://cadastre.data.gouv.fr/data/etalab-cadastre/latest/geojson/departements/31/
  - https://cadastre.data.gouv.fr/data/etalab-cadastre/latest/geojson/france/
  - https://guides.data.gouv.fr/guides/reutiliser-des-donnees/autour-du-cadastre/comprendre-les-donnees-ouvertes-du-cadastre-et-leurs-usages.md
- **Confiance** : élevée.

### Parcellaire Express (PCI) (`ign-parcellaire-express`)
- **Producteur** : IGN, par assemblage des fichiers PCI Vecteur de la DGFiP.
- **Couverture** : « le territoire national couvert par le cadastre », y compris Saint-Barthélemy et Saint-Martin.
- **Contenu utile** :
  - classes `PARCELLE` (attributs `IDU`, `NUMERO`, `FEUILLE`, `SECTION`, `CODE_DEP`, `NOM_COM`, `CODE_COM`, `COM_ABS`, `CODE_ARR`, `CONTENANCE` en m² « extraite de MAJIC ») ;
  - `LOCALISANT` (point dans la parcelle), `BATIMENT` (attribut `TYPE` : « Bâtiment en dur » ou « Construction légère »), `FEUILLE`, `COMMUNE`, `ARRONDISSEMENT`, `SUBDIVISION_FISCALE`, `BORNE_LIMITE_PROPRIETE` et table `BORNE_PARCELLE`.
- **Entités alimentées** : Parcelle, Bâtiment, Unité administrative.
- **Géométrie** : multi-surfaces 2D en Lambert 93 (métropole) et UTM pour les DROM.
- **Clés de jointure** : `IDU` (14 caractères, voir l'encadré).
- **Mise à jour** :
  - « cycle d'environ 3 mois » calé sur les millésimes DGFiP (descriptif v1.1, révision juin 2022) ;
  - édition 2026-06-01 visible sur le service de téléchargement (ex. D031) ; fiche data.gouv.fr mise à jour le 09/09/2026.
- **Accès et format** : Shapefile par département (Géoplateforme, `data.geopf.fr/telechargement/resource/PARCELLAIRE-EXPRESS`) ; flux WFS `CADASTRALPARCELS.PARCELLAIRE_EXPRESS:*`. Volume total non vérifié.
- **Licence** : Licence Ouverte / Open Licence version 2.0 (mention de la source et de la date de mise à jour).
- **Limites connues** :
  - même source que le cadastre Etalab, donc pas d'information supplémentaire sur le fond ;
  - « ne se substitue pas au plan cadastral », pas de corrections géométriques ;
  - parcelles et bâtiments de moins de 1 m² conservés (la convention IGN/DGFiP interdit leur suppression).
- **Priorité** : P1. Alternative ou contrôle du cadastre Etalab, utile pour les localisants et les géométries en Lambert 93.
- **Références** :
  - https://www.data.gouv.fr/datasets/parcellaire-express-pci
  - https://data.geopf.fr/annexes/ressources/documentation/DC_Parcellaire_Express_%28PCI%29_1-1.pdf
  - https://data.geopf.fr/telechargement/resource/PARCELLAIRE-EXPRESS
- **Confiance** : élevée.

---

## 2. Bâtiments

### BD TOPO – classe Bâtiment (`ign-bdtopo-batiment`)
- **Producteur** : IGN.
- **Couverture** : tous les départements français, plus Saint-Pierre-et-Miquelon, Saint-Barthélemy et Saint-Martin.
- **Contenu utile** (table `batiment`, descriptif de contenu v3.5, révision juillet 2026) :
  - `cleabs` (identifiant stable) ;
  - `nature` (dont « Industriel, agricole ou commercial », « Serre », « Silo », « Indifférenciée »…) ;
  - `usage_1`, `usage_2` (Agricole | Annexe | Commercial et services | Indifférencié | Industriel | Religieux | Résidentiel | Sportif) ;
  - `construction_legere`, `nombre_de_logements`, `nombre_d_etages` ;
  - `materiaux_des_murs`, `materiaux_de_la_toiture` (code 2 caractères issu de la variable `Dmatto` des fichiers fonciers) ;
  - `hauteur` (sol → gouttière ; 0 = inconnue), `altitude_minimale_sol`, `altitude_maximale_sol`, `altitude_minimale_toit` (arête du contour), `altitude_maximale_toit` (faîte, « 9ème décile des valeurs du Modèle Numérique de Surface ») ;
  - `origine_du_batiment` (Cadastre | Imagerie aérienne | Lidar HD) ;
  - `appariement_fichiers_fonciers` (lettre A/B/C selon le nombre de bâtiments sur la parcelle + score 0–1) ;
  - `identifiants_rnb` (identifiants RNB séparés par « / ») ;
  - table de lien `batiment_rnb_lien_bdtopo` (point, `identifiant_rnb` 12 caractères, `liens_vers_batiment`, `informations_rnb` en JSON avec `ext_ids` et `identifiants_ban`) ;
  - la classe `zone_d_activite_ou_d_interet` porte le nom et l'emprise des sites (zones industrielles, commerces…) : utile pour qualifier un site, non détaillé ici.
- **Entités alimentées** : Bâtiment, Toiture (emprise, hauteur, altitudes, matériau), Point d'intérêt (via les zones d'activité).
- **Géométrie** : multipolygones 3D. Contour pris au mur pour les bâtiments d'origine cadastrale, « à la gouttière » pour ceux issus de l'imagerie aérienne.
- **Clés de jointure** : `cleabs` ; `identifiants_rnb` ; pas d'IDU (jointure à la parcelle par intersection spatiale ou via le RNB).
- **Mise à jour** :
  - trimestrielle (BD TOPO), hebdomadaire (BD TOPO Express, diffusée depuis 2025), différentiel trimestriel, archive annuelle (édition de mars) ;
  - le thème bâti « suit le cycle de mise à jour des prises de vues aériennes (de 3 à 4 ans) » avec des mises à jour intermédiaires depuis le cadastre ;
  - dernière édition téléchargeable : **2026-09-15** (v3.5) ; fiche data.gouv.fr mise à jour le 12/11/2026.
- **Accès et format** :
  - Géoplateforme : GeoPackage, SQL et Shapefile par département ou région, GeoPackage France ;
  - GeoParquet et FlatGeobuf France (WGS84) depuis 2026 ;
  - WFS `BDTOPO_V3:batiment` ;
  - volume : GeoPackage France métropolitaine tous thèmes 2026-09-15 = 6 volumes 7z (5 × 4 Gio + 3,5 Go), soit **environ 25 Go compressés**.
- **Licence** : Licence Ouverte / Open Licence version 2.0. Certains bâtiments de l'agglomération lyonnaise proviennent de données ouvertes du Grand Lyon (mention légale du descriptif).
- **Limites connues** :
  - **pas d'attribut de pente, d'orientation ni de surface de toit, pas d'attribut « panneaux solaires »** ;
  - les attributs issus des fichiers fonciers (matériaux, étages, certains usages) ne sont pas renseignés pour environ la moitié des bâtiments : « Pour environ la moitié des bâtiments, l'appariement n'est pas réalisé » (40 % jugés trop petits, 10 % sans local correspondant) ;
  - la nature « Industriel, agricole ou commercial » n'est pas renseignée de façon exhaustive sous 1 000 m² ;
  - un même bâtiment peut être découpé à la parcelle (granularité cadastrale) ;
  - l'actualité du bâti est de 3 à 4 ans.
- **Priorité** : P0. Emprise et hauteur des toitures, filtre « > 1 000 m² », usage non résidentiel, lien natif vers le RNB.
- **Références** :
  - https://www.data.gouv.fr/datasets/bd-topo-r
  - https://data.geopf.fr/annexes/ressources/documentation/DC_BDTOPO_3-5.pdf
  - https://data.geopf.fr/telechargement/resource/BDTOPO
- **Confiance** : élevée.

### Référentiel national des bâtiments (`rnb`)
- **Producteur** : équipe RNB (service public numérique beta.gouv, rnb@beta.gouv.fr).
- **Couverture** : France (« répertorie l'ensemble des bâtiments du territoire »). Nombre de bâtiments : non vérifié, la page de statistiques ne l'affiche pas sans JavaScript.
- **Contenu utile** :
  - `rnb_id` (ID-RNB : « 12 caractères parmi un alphabet restreint, non signifiant ») ;
  - `point` (WGS84), `shape` (enveloppe), `status` (constructed | notUsable | demolished), `is_active` ;
  - `ext_ids` (correspondances BD TOPO et BDNB avec `source`, `source_version`, `id`, `created_at`) ;
  - `addresses` (clé d'interopérabilité BAN et UUID BAN) ;
  - `plots` (parcelles intersectées avec `bdg_cover_ratio`, part de la surface du bâtiment située sur chaque parcelle) ;
  - une « API ADS » est listée dans la documentation (non étudiée ; ADS désigne a priori l'application du droit des sols, non vérifié).
- **Entités alimentées** : Bâtiment (identifiant pivot), Adresse (lien), Parcelle (lien géométrique).
- **Géométrie** : point et polygone/multipolygone WGS84.
- **Clés de jointure** : `rnb_id` ; cleabs BD TOPO et `batiment_construction_id` BDNB dans `ext_ids` ; clé d'interopérabilité BAN ; IDU dans `plots`. Attention : « Le lien bâtiment RNB ↔ parcelle cadastrale est un lien géométrique. Il n'est pas nécessairement un lien administratif. »
- **Mise à jour** :
  - continue (imports BD TOPO, BDNB, autorisations d'urbanisme, contributions) ;
  - parcelles réimportées tous les trois mois depuis le cadastre Etalab ;
  - export data.gouv.fr mis à jour le 29/11/2026 ;
  - API « différentiel entre deux dates » disponible.
- **Accès et format** :
  - export CSV national (10,4 Go zip) et départemental (ex. Ain 106,5 Mo) ;
  - API `https://rnb-api.beta.gouv.fr/api/alpha/buildings/` (filtres `insee_code`, `bbox`, `cle_interop_ban`, `ban_id`, `withPlots=1` ; 100 résultats par page au plus) ;
  - lecture sans jeton, **20 requêtes par seconde et par IP** ;
  - OGC API Features, tuiles vectorielles, bac à sable.
- **Licence** : Licence Ouverte / Open Licence version 2.0 (« licence etalab-2.0 » sur le site).
- **Limites connues** :
  - liens vers les parcelles purement géométriques, avec des décalages possibles (bâtiment « à cheval sur deux parcelles alors qu'il n'appartient qu'à l'une d'entre elles ») ;
  - pas d'attributs métier (usage, hauteur) : il faut passer par la BDNB ou la BD TOPO ;
  - les identifiants peuvent être désactivés (fusion, scission).
- **Priorité** : P1. Clé pivot qui accélère et fiabilise les jointures bâtiment ↔ BD TOPO ↔ BDNB ↔ DPE ↔ BAN ↔ parcelle, sans être indispensable à la requête de référence.
- **Références** :
  - https://rnb.beta.gouv.fr/
  - https://www.data.gouv.fr/datasets/referentiel-national-des-batiments/
  - https://rnb-fr.gitbook.io/documentation/lexique-et-definitions/proprietes-dun-batiment.md
  - https://rnb-fr.gitbook.io/documentation/lexique-et-definitions/proprietes-dun-batiment/parcelles-cadastrales.md
  - https://rnb-fr.gitbook.io/documentation/api-et-outils/export-national-et-departemental.md
  - https://rnb-fr.gitbook.io/documentation/api-et-outils/api-batiments/lister-des-batiments.md
- **Confiance** : élevée.

### BDNB open – Base de données nationale des bâtiments (`cstb-bdnb-open`)
- **Producteur** : CSTB (projet Go-Rénove, programme PROFEEL financé par les certificats d'économies d'énergie).
- **Couverture** : France métropolitaine et Corse (« La BDNB cible pour le moment la France Métropolitaine et la Corse ») ; « 32 millions de bâtiments » résidentiels ou tertiaires.
- **Contenu utile** :
  - croisement géospatial d'« une cinquantaine » de bases publiques ;
  - la vue ouverte `batiment_groupe_complet` contient notamment : `batiment_groupe_id`, `surface_emprise_sol`, `hauteur_mean`, `nb_niveau`, `mat_toit_txt`, `mat_mur_txt`, `annee_construction`, `usage_principal_bdnb_open`, `l_parcelle_id`, `l_siren`, `l_denomination_proprietaire`, `cle_interop_adr_principale_ban`, `identifiant_dpe`, `classe_bilan_dpe`, `type_production_energie_renouvelable`, `batenr_potentiel_prod_solaire_thermique_annuelle`, aléas, `nb_lot_garpark_rnc` ;
  - table ouverte `rel_batiment_groupe_proprietaire_siren_open` (`batiment_groupe_id`, `siren`, `bat_prop_denomination_proprietaire`, `dans_majic_pm`, `is_bailleur`, `nb_locaux_open`) ;
  - table ouverte `rel_batiment_groupe_parcelle` (`parcelle_id`, `parcelle_principale`) ;
  - les tables complètes `proprietaire` (41 M lignes), `rel_batiment_groupe_siren` (18 M lignes, relations propriétaire / exploitant / propriétaire du terrain) et `parcelle_unifiee` ne sont **pas** exposées par l'API open (erreur 404 constatée) ; elles relèvent des versions « Expert » ou « Ayant droit ».
- **Entités alimentées** : Bâtiment, Toiture (matériau, emprise, hauteur), Organisation (SIREN propriétaire personne morale), Parcelle (lien), Adresse.
- **Géométrie** : polygone du groupe de bâtiments (`geom_groupe`) en Lambert 93. Le « groupe de bâtiments » est l'unité de base, pas le bâtiment.
- **Clés de jointure** : `batiment_groupe_id` ; `rnb_id` via la table `batiment_construction` ; `parcelle_id` (IDU 14 caractères) ; `siren` ; clé d'interopérabilité BAN ; identifiant DPE.
- **Mise à jour** :
  - millésimes irréguliers, environ deux par an (2025-07.a, 2026-02.a le 17/05/2026, **2026-02.b le 23/09/2026**) ;
  - sources du 2026-02.b : DPE ADEME 2026-09, Sirene 2026-08, Sitadel 2026-08 ;
  - fiche data.gouv.fr mise à jour le 28/11/2026.
- **Accès et format** :
  - France entière : CSV 37,2 Go, GeoPackage 48,3 Go, pgdump 38,1 Go ;
  - extraits départementaux sur bdnb.io ;
  - API open `https://api.bdnb.io/v1/bdnb/donnees/<table>` (PostgREST ; résultats plafonnés sans clé, constaté ; quotas non vérifiés) ;
  - offres API avancées payantes.
- **Licence** : Licence Ouverte / Open Licence version 2.0 pour la version open. Les données issues des fichiers fonciers sont « régies par les conditions d'accès définies par la DGALN ». Les versions Expert et Ayant droit sont restreintes.
- **Limites connues** :
  - les SIREN propriétaires en open data proviennent du fichier DGFiP des personnes morales (`dans_majic_pm`). Le CSTB signale des « SIREN obsolètes ou fictifs » qu'il réaffecte, et précise que « Le SIREN ne constitue pas un identifiant unique des propriétaires » ;
  - exemple constaté : SIREN `000000851`, manifestement fictif ;
  - les liens bâtiment ↔ parcelle sont géométriques ;
  - `usage_principal_bdnb_open` est souvent vide (constaté) ;
  - format pivot `batiment_groupe` différent du bâtiment BD TOPO ou RNB ;
  - changements de schéma entre millésimes (ex. colonne `personne_id`).
- **Priorité** : P1. Raccourci prêt à l'emploi bâtiment → SIREN propriétaire (déjà joint) et contrôle croisé de notre propre jointure parcelle → personne morale.
- **Références** :
  - https://bdnb.io/
  - https://bdnb.io/blog/23/09/2026/new_millesime_2026_02.b/
  - https://www.data.gouv.fr/datasets/base-de-donnees-nationale-des-batiments/
  - https://bdnb.io/schema/latest/bdnb_v07/tables/proprietaire.html
  - https://bdnb.io/schema/latest/bdnb_v07/tables/rel_batiment_groupe_siren.html
  - https://docs.bdnb.io/faq/index.html
  - https://api.bdnb.io/v1/bdnb/donnees/rel_batiment_groupe_proprietaire_siren_open?limit=1
- **Confiance** : moyenne. Contenu de l'open vérifié par l'API, mais documentation incomplète (« la documentation présente dans ce site n'est pas exhaustive ») et quotas d'API inconnus.

### Base des DPE de l'ADEME (`ademe-dpe`)
- **Producteur** : ADEME (observatoire DPE-Audit).
- **Couverture** : France. Jeux « DPE Logements existants (depuis juillet 2021) » (16 091 409 DPE), « DPE Tertiaire (depuis juillet 2021) » (590 017), « DPE Logements neufs (depuis juillet 2021) » (1 479 672), plus des jeux antérieurs à juillet 2021.
- **Contenu utile** :
  - tertiaire (69 champs) : `numero_dpe`, `id_rnb`, `provenance_id_rnb`, `categorie_erp`, `secteur_activite`, `surface_utile`, `surface_shon`, `etiquette_dpe`, `conso_kwhep_m2_an`, `identifiant_ban`, `coordonnee_cartographique_x_ban`/`y_ban`, `annee_construction` ;
  - logements existants (230 champs) : notamment `presence_production_pv`, `surface_totale_capteurs_pv`, `production_electricite_pv_kwhep_par_an`, `isolation_toiture`.
- **Entités alimentées** : Bâtiment (performance, usage tertiaire), Installation de production (PV déclarée dans les DPE logements).
- **Géométrie** : point (coordonnées BAN).
- **Clés de jointure** : `id_rnb` (rempli pour **43,0 %** des DPE tertiaires, 253 486 sur 590 017, et **50,9 %** des DPE logements existants, mesure maison) ; `identifiant_ban`. **Pas de SIREN** dans le DPE tertiaire.
- **Mise à jour** : hebdomadaire (données au 25/11/2026).
- **Accès et format** : API data-fair `https://data.ademe.fr/data-fair/api/v1/datasets/dpe01tertiaire` (et `dpe03existant`, `dpe02neuf`) ; exports CSV.
- **Licence** : Licence Ouverte / Open Licence version 2.0.
- **Limites connues** :
  - un DPE porte sur un bâtiment, une partie de bâtiment ou un logement : pas d'exhaustivité ;
  - pas d'identification du propriétaire ;
  - le champ PV n'existe que pour les logements ;
  - adresses et caractéristiques de logements : risque de données personnelles indirectes (non analysé en détail).
- **Priorité** : P2. Qualification secondaire des bâtiments tertiaires (activité, surface) ; inutile pour la requête de référence.
- **Références** :
  - https://data.ademe.fr/data-fair/api/v1/datasets/dpe01tertiaire
  - https://data.ademe.fr/data-fair/api/v1/datasets/dpe03existant
  - https://www.data.gouv.fr/datasets/dpe-tertiaire-depuis-juillet-2021/
  - https://rnb.beta.gouv.fr/blog/experimentation-dpe
- **Confiance** : élevée.

---

## 3. Toitures

### Encadré : existe-t-il une donnée nationale sur les toits ?

**Non, pas sous forme de pans de toit** (surface utile, pente, orientation) en open data national. Voici ce qui existe :

- **Emprise et hauteur** : BD TOPO (`hauteur`, `altitude_minimale_toit`, `altitude_maximale_toit`) et BDNB (`surface_emprise_sol`, `hauteur_mean`). L'écart entre altitude max et min du toit donne un indice grossier de toit plat ou pentu (déduction de notre part, non documentée par l'IGN).
- **Matériau** : code `materiaux_de_la_toiture` (BD TOPO) et `mat_toit_txt` (BDNB), tous deux issus des fichiers fonciers et absents pour une grande partie des bâtiments.
- **Potentiel** : couche nationale « Potentiel solaire sur toiture (méthode simplifiée) » du portail EnR, rattachée à la BD TOPO (fiche ci-dessous), méthode non documentée ici ; cadastres solaires locaux hétérogènes.
- **3D fine** : le LiDAR HD (MNS 50 cm, nuages classés avec la classe « bâti ») permet de calculer pente, orientation et ombrage, mais c'est un traitement à faire nous-mêmes.
- **Panneaux existants** : aucune couche nationale ouverte des panneaux en toiture. Sources partielles : OSM (`generator:source=solar`), DPE logements (`presence_production_pv`), OCS GE PV (au sol uniquement).

### LiDAR HD – nuages de points, MNT, MNS, MNH (`ign-lidar-hd`)
- **Producteur** : IGN (programme LiDAR HD).
- **Couverture** :
  - objectif « toute la France métropolitaine et les DROM » hors Guyane ; l'IGN écrit que « L'ensemble du territoire (hors Guyane) devrait être couvert d'ici fin 2026 » (page mise à jour le 12/12/2025) ;
  - **couverture effective à fin 2026 : non vérifiée sur source IGN**. Un calcul tiers (TerraLab, publié sur data.gouv.fr le 06/09/2026, d'après l'index des dalles IGN) indique que le nuage publié couvre **78 % de la surface communale**, que 30 933 communes sur 34 877 sont couvertes à 99 % ou plus et que 3 054 n'ont aucune dalle ;
  - la carte de suivi IGN des MNx est indiquée sur la fiche.
- **Contenu utile** :
  - nuages classés (≥ 10 impulsions/m², 11 classes dont 3 spécifiques : « Sursol pérenne », « points virtuels », « divers bâtis ») ;
  - MNT, MNS et MNH au pas de 50 cm (une version 5 m est prévue pour le MNT) ;
  - produits dérivés annoncés par l'IGN : les quatre ci-dessus, aucun produit « bâti 3D » ou « pans de toit » annoncé.
- **Entités alimentées** : Altimétrie, Toiture (pente, orientation, ombrage, après calcul), Imagerie (indirect).
- **Géométrie** : nuages LAZ ; rasters GeoTIFF en dalles de 1 km × 1 km.
- **Clés de jointure** : aucune (jointure spatiale avec les emprises BD TOPO ou RNB).
- **Mise à jour** : programme d'acquisition unique 2021–2026 (« Sans régularité » sur la fiche) ; nuage classé publié 1 à 2 ans après le vol (selon une fiche IGN, non revérifié) ; fiches data.gouv.fr des nuages et du MNT mises à jour le 30/09/2026.
- **Accès et format** :
  - LAZ 1.4 et GeoTIFF par dalles, via Géoplateforme et data.gouv.fr ;
  - une dalle de 1 km² de nuage pèse « entre 500 et 2 Go » ;
  - volume national non vérifié (de l'ordre de plusieurs centaines de To à 1 Po par extrapolation, non vérifié).
- **Licence** : Licence Ouverte / Open Licence version 2.0.
- **Limites connues** :
  - couverture incomplète à date ;
  - volume considérable ;
  - pas de produit « toiture » prêt à l'emploi ;
  - dates de vol hétérogènes (2021 à 2026), donc les bâtiments récents peuvent manquer.
- **Priorité** : P1. Indispensable pour un classement fin par puissance installable (pente, orientation, ombrage), mais la requête de référence peut d'abord tourner sur l'emprise.
- **Références** :
  - https://www.data.gouv.fr/datasets/nuages-de-points-lidar-hd/informations
  - https://www.data.gouv.fr/datasets/mnt-lidar-hd
  - https://www.data.gouv.fr/datasets/mns-lidar-hd/
  - https://www.data.gouv.fr/datasets/mnh-lidar-hd/informations
  - https://www.ign.fr/institut/lidar-hd-vers-une-nouvelle-cartographie-3d-du-territoire
  - https://macarte.ign.fr/carte/mThSup/diffusionMNxLiDARHD
  - https://www.data.gouv.fr/datasets/carte-du-lidar-hd-de-lign-par-commune-date-du-vol-et-couverture-en-france
- **Confiance** : moyenne. Contenu certain ; couverture à fin 2026 incertaine.

### Potentiel solaire sur toiture – méthode simplifiée, portail EnR (`enr-potentiel-solaire-toiture`)
- **Producteur** : portail cartographique des énergies renouvelables (Cerema et IGN pour le ministère de la Transition écologique, cadre des zones d'accélération de la loi APER). Producteur exact de la couche : non vérifié, les métadonnées n'ont pas été trouvées.
- **Couverture** : nationale ; **49 053 505 objets** dans le flux WFS (mesure maison).
- **Contenu utile** : attributs `cleabs` (identifiant BD TOPO du bâtiment), `dep`, `code_insee`, `puissance` (unité non documentée), `presume_public` (booléen).
- **Entités alimentées** : Toiture, Ensoleillement.
- **Géométrie** : polygones des bâtiments (BD TOPO).
- **Clés de jointure** : `cleabs` BD TOPO, donc via `identifiants_rnb` vers le RNB.
- **Mise à jour** : non vérifiée. Présentations Cerema de 2023 : « potentiel solaire sur toiture (méthode simplifiée) ».
- **Accès et format** : WFS Géoplateforme `POTENTIEL.SOLAIRE.BATIMENT:bati` (`https://data.geopf.fr/wfs/ows`) ; téléchargement en masse non vérifié.
- **Licence** : non vérifiée. Diffusion publique par la Géoplateforme, mais aucune licence trouvée dans les métadonnées du flux.
- **Limites connues** :
  - méthode, unité de `puissance` et millésime non documentés dans ce que nous avons pu lire ;
  - un document de l'État cité par les services déconcentrés précise que le portail « ne tient pas compte de l'ombre crée par les bâtiments situés à proximité » (source secondaire, non revérifiée) ;
  - `presume_public` est une présomption, pas un propriétaire.
- **Priorité** : P1. Premier classement « par puissance installable » à coût nul, à valider contre notre propre calcul.
- **Références** :
  - https://data.geopf.fr/wfs/ows?SERVICE=WFS&VERSION=2.0.0&REQUEST=GetFeature&TYPENAMES=POTENTIEL.SOLAIRE.BATIMENT:bati&COUNT=2&OUTPUTFORMAT=application/json
  - https://www.ecologie.gouv.fr/nouvelle-version-du-portail-cartographique-des-energies-renouvelables
  - https://www.seine-maritime.gouv.fr/index.php/contenu/telechargement/59324/417759/file/Pr%C3%A9sentation%20CEREMA%20du%20portail%20cartographique.pdf
- **Confiance** : faible. Existence et volume certains, sémantique non documentée.

### Cadastres solaires locaux (`cadastres-solaires-locaux`)
- **Producteur** : collectivités et prestataires. Exemples ouverts sur data.gouv.fr : Savoie (CADSOL73, bâtiments **et parkings**), Lorient Agglomération (« BD toitures », par pan de toit) ; Île-de-France (« potentiel solaire des toitures », Institut Paris Region/IGN). Agrégat Esri France des cadastres du Pays basque, de Saint-Brieuc et d'Île-de-France, avec la mention « Source des données : Cerema depuis les géoservices de l'IGN » et « Date des données : 2024 ».
- **Couverture** : locale. **Aucun cadastre solaire régional ouvert trouvé pour l'Occitanie** ; Toulouse Métropole propose un service de consultation, mais pas de jeu de données ouvert identifié.
- **Contenu utile** : variable selon le cadastre. Dans l'agrégat Esri : `Irr_an`, `Irr_an_pen` (irradiation kWh/m²/an), `Pente`, `Surface`, `Surf_expl` (surface exploitable), `Prod`, `Prod_expl` (kWh/an), `type_bati`.
- **Entités alimentées** : Toiture, Ensoleillement, Parking (CADSOL73).
- **Géométrie** : polygones (bâtiments ou pans de toit).
- **Clés de jointure** : variables, souvent aucune clé nationale ; jointure spatiale.
- **Mise à jour** : ponctuelle (ex. 2024 pour l'agrégat).
- **Accès et format** : Shapefile, GeoJSON, services ArcGIS.
- **Licence** : variable (Licence Ouverte pour les jeux data.gouv.fr cités ; licence de l'agrégat Esri non vérifiée).
- **Limites connues** : méthodes hétérogènes, couverture lacunaire, pas d'Occitanie.
- **Priorité** : P2. Utile pour calibrer notre calcul de productible là où ils existent.
- **Références** :
  - https://www.data.gouv.fr/datasets/cadastre-solaire-de-la-savoie
  - https://www.data.gouv.fr/datasets/cadastre-solaire-de-lorient-agglomeration-bd-toitures/
  - https://data.iledefrance.fr/explore/dataset/le-potentiel-solaire-des-toitures/
  - https://services.arcgis.com/d3voDfTFbHOCRwVR/ArcGIS/rest/services/EnR_Cadastres_solaires_locaux/FeatureServer/layers
  - https://metropole.toulouse.fr/demarches/tester-le-potentiel-solaire-de-sa-toiture
- **Confiance** : moyenne.

### OCS GE – Panneaux photovoltaïques (`ign-ocsge-pv`)
- **Producteur** : IGN.
- **Couverture** : métropole et DROM.
- **Contenu utile** : « localiser les installations de production photovoltaïque **au sol** », par « détection automatique par IA, à partir de prises de vues aériennes et avec corrections par des photo-interprètes ». Deux périodes : 2017-2020 et 2021-2023. Une couche de test voisine (`parcs_photovoltaiques`, 3 193 objets) porte des attributs `surf_parc`, `millesime`, `agrivolt`, `siret_port`, mais elle est « destinée qu'à des tests ».
- **Entités alimentées** : Installation de production.
- **Géométrie** : polygones (GeoPackage WGS84).
- **Clés de jointure** : aucune clé métier vérifiée (jointure spatiale).
- **Mise à jour** : édition 2025-11-01 (deux millésimes) ; rythme futur non vérifié.
- **Accès et format** : GeoPackage France (`PHOTOVOLTAIQUE_1-0_2021-2023_GPKG_WGS84G_FRA_2025-11-01`).
- **Licence** : non vérifiée (les données IGN sont en général sous Licence Ouverte 2.0).
- **Limites connues** : **ne couvre pas les toitures** ; prise en compte des ombrières de parking non vérifiée ; données de 2023 au plus récent.
- **Priorité** : P1. Exclure les sites déjà équipés au sol et entraîner ou valider la détection de Radianz.
- **Références** :
  - https://data.geopf.fr/telechargement/resource/OCSGE-PV
- **Confiance** : moyenne.

---

## 4. Parkings

### Encadré : loi APER, parkings visés

- **Obligation** : article 40 de la loi n° 2023-175 du 10 mars 2023, précisé par le décret n° 2024-1023 du 13 novembre 2024 et l'arrêté modifié du 5 mars 2024. Les parcs de stationnement extérieurs de plus de 1 500 m² (métropole, Guadeloupe, Martinique ; 1 000 m² à La Réunion ; 2 500 m² en Guyane) doivent être équipés d'ombrières photovoltaïques sur au moins la moitié de leur surface.
- **Échéances** : 1er juillet 2026 pour les parcs de 10 000 m² et plus, 1er juillet 2028 pour ceux de 1 500 à 10 000 m².
- **Exclusions** : parkings couverts, en silo ou souterrains ; nombreuses exemptions.
- **Responsable** : le propriétaire, ou le concessionnaire quand le parc est concédé.
- **Sanctions** : jusqu'à 20 000 € ou 40 000 € par an.
- Source : https://entreprendre.service-public.gouv.fr/vosdroits/F38187 (vérifiée le 14/08/2025 par l'administration).
- **Aucune base nationale officielle, ouverte et maintenue ne recense les parkings assujettis avec leur propriétaire.** La couche la plus proche est celle du portail EnR (`enr-parkings-sup500`) ; il existe aussi des inventaires de DDT.

### BD TOPO – Équipement de transport « Parking » (`ign-bdtopo-parking`)
- **Producteur** : IGN.
- **Couverture** : France (comme la BD TOPO). **85 110 objets** `nature = 'Parking'` dans le flux WFS (mesure maison).
- **Contenu utile** :
  - classe `equipement_de_transport`, attribut `nature` = « Parking » ;
  - `nature_detaillee` : Aire de camping-cars | Aire de covoiturage | Parking couvert | Parking relais | Parking souterrain | Parking touristique isolé ;
  - `toponyme`, `adresse_postale`, identifiants BAN de voie ;
  - **règle de saisie** : « Tous les parkings publics nommés de plus de 25 places sont inclus » ; « Les parkings de plus de 100 places, associés à des services de transport (gares, aéroports) sont retenus même s'ils n'ont pas de toponyme » ; « **Tous les parkings, même privés, sont saisis à partir d'un demi-hectare** » ;
  - les grands parkings extérieurs (> 5 000 m²) sont traversés de tronçons de route fictifs.
- **Entités alimentées** : Parking.
- **Géométrie** : multipolygones 3D.
- **Clés de jointure** : `cleabs` ; pas d'IDU (jointure spatiale au cadastre).
- **Mise à jour** : celle de la BD TOPO (édition 2026-09-15). Les zones d'activité sont actualisées tous les 1 à 2 ans ; l'actualité propre des parkings n'est pas précisée.
- **Accès et format** : comme la BD TOPO ; WFS `BDTOPO_V3:equipement_de_transport`.
- **Licence** : Licence Ouverte / Open Licence version 2.0.
- **Limites connues** :
  - **exhaustivité garantie seulement au-dessus de 5 000 m² pour les parkings privés** : la tranche APER 1 500–5 000 m² est très incomplète ;
  - les parkings souterrains et couverts (hors champ APER) sont mélangés, à filtrer par `nature_detaillee` ;
  - pas d'information de propriétaire ni de présence d'ombrières.
- **Priorité** : P0. Référentiel officiel pour les grands parkings, notamment la tranche ≥ 10 000 m² de l'échéance 2026.
- **Références** :
  - https://data.geopf.fr/annexes/ressources/documentation/DC_BDTOPO_3-5.pdf (§ 13.3)
  - https://www.data.gouv.fr/datasets/bd-topo-r
- **Confiance** : élevée.

### Parkings de plus de 500 m² – portail cartographique EnR (`enr-parkings-sup500`)
- **Producteur** : portail cartographique des énergies renouvelables (Cerema et IGN). Les présentations du Cerema en 2023 décrivent des « parkings +500m2/+1500m2 (unités foncières) ». Méthode de production et sources (photo-interprétation, OCS GE, fichiers fonciers ?) : **non vérifiées**.
- **Couverture** : France, DROM compris. Mesures maison du 01/12/2026 :
  - 214 649 parkings de plus de 500 m² ;
  - **86 913 de plus de 1 500 m²**, dont 6 720 de 10 000 m² et plus ;
  - Occitanie : **8 839** de plus de 1 500 m², dont **714** de 10 000 m² et plus.
- **Contenu utile** : `surfm2`, `type` (« Parking »), `typologie` (« 500 - 1500m² » / « > 1500m² »), `dpt`, `numcom`, `nomcom`.
- **Entités alimentées** : Parking.
- **Géométrie** : polygones.
- **Clés de jointure** : aucun identifiant stable visible (à part l'identifiant d'objet du flux) ; jointure spatiale vers le cadastre.
- **Mise à jour** : non vérifiée (portail ouvert en mai 2023, enrichi en décembre 2023).
- **Accès et format** : WFS Géoplateforme `PARKING.SUP.500:parkings_sup500m2` (GeoJSON possible) ; téléchargement en masse non vérifié.
- **Licence** : non vérifiée (aucune mention dans les capacités du flux).
- **Limites connues** :
  - méthode, date et précision inconnues ;
  - surface calculée sur l'emprise (ombrières et emprise utile non distinguées) ;
  - présence d'ombrières non renseignée ;
  - pas de propriétaire.
- **Priorité** : P0. Seule couche nationale trouvée qui cible la tranche 1 500–5 000 m² de la loi APER.
- **Références** :
  - https://data.geopf.fr/wfs/ows?SERVICE=WFS&VERSION=2.0.0&REQUEST=GetFeature&TYPENAMES=PARKING.SUP.500:parkings_sup500m2&COUNT=2&OUTPUTFORMAT=application/json
  - https://www.seine-maritime.gouv.fr/index.php/contenu/telechargement/59324/417759/file/Pr%C3%A9sentation%20CEREMA%20du%20portail%20cartographique.pdf
  - https://www.ecologie.gouv.fr/nouvelle-version-du-portail-cartographique-des-energies-renouvelables
- **Confiance** : moyenne. Volumes vérifiés ; provenance et licence non vérifiées.

### OpenStreetMap – `amenity=parking` (`osm-parking`)
- **Producteur** : contributeurs OpenStreetMap (OSM Foundation).
- **Couverture** : mondiale. En France (données au 30/11/2026, taginfo Geofabrik) :
  - **550 523** objets `amenity=parking` (517 248 polygones « ways », 2 949 relations, 30 326 points) ;
  - 345 785 objets `parking=surface` ;
  - **82 777** objets `generator:source=solar`.
  - **Complétude pour les parkings > 1 500 m² : non mesurée** ; aucune étude officielle trouvée. Elle est à mesurer en croisant avec la couche du portail EnR et la BD TOPO.
- **Contenu utile** : `amenity=parking`, `parking=surface|multi-storey|underground`, `access`, `operator`, `capacity`, `covered` ; installations solaires `power=generator` + `generator:source=solar` (toitures et sols, renseignement inégal).
- **Entités alimentées** : Parking, Installation de production (panneaux existants), Point d'intérêt.
- **Géométrie** : polygones (ways/relations) et points.
- **Clés de jointure** : identifiants OSM (instables) ; pas d'IDU ; `operator` en texte libre.
- **Mise à jour** : continue.
- **Accès et format** : extraits PBF (Geofabrik), Overpass API.
- **Licence** : **ODbL 1.0**. Attribution « © OpenStreetMap » et « If you alter or build upon our data, you may distribute the result only under the same license. »
- **Limites connues** :
  - complétude inégale (zones commerciales souvent bien saisies, zones industrielles moins, non vérifié) ;
  - qualité des tags variable ;
  - **risque juridique** : une base dérivée qui mélange OSM et d'autres données et qui est diffusée publiquement peut devoir être partagée sous ODbL. Il faut isoler les données OSM et faire valider le montage (base « collective » plutôt que « dérivée ») par un juriste.
- **Priorité** : P1. Complément utile pour la tranche 1 500–5 000 m² et pour les panneaux déjà saisis, à utiliser avec précaution juridique.
- **Références** :
  - https://taginfo.geofabrik.de/europe:france/api/4/tag/stats?key=amenity&value=parking
  - https://taginfo.geofabrik.de/europe:france/api/4/tag/stats?key=generator:source&value=solar
  - https://www.openstreetmap.org/copyright
- **Confiance** : moyenne. Volumes certains, complétude inconnue.

### Base nationale des lieux de stationnement (`pan-bnls`)
- **Producteur** : Point d'accès national transport.data.gouv.fr.
- **Couverture** : France, stationnement hors voirie, consolidé à partir de publications locales.
- **Contenu utile** : schéma `etalab/schema-stationnement` (géolocalisation, nombre de places, hauteur maximale, gratuité, « le code SIRET de l'établissement gestionnaire du parking »).
- **Entités alimentées** : Parking (essentiellement parkings publics), Organisation (gestionnaire).
- **Géométrie** : points.
- **Clés de jointure** : SIRET du gestionnaire (quand renseigné).
- **Mise à jour** : **obsolète**. « Cette base nationale n'est plus maintenue. » « Nous vous invitons à ne pas utiliser ces données. » Dernière mise à jour le 17/09/2025.
- **Accès et format** : CSV (205 Ko).
- **Licence** : ODbL.
- **Limites connues** : abandonnée, partielle, validation au schéma « invalide », points sans emprise.
- **Priorité** : P2. À ignorer, sauf pour tester des SIRET de gestionnaires de parkings publics.
- **Références** :
  - https://www.data.gouv.fr/datasets/base-nationale-des-lieux-de-stationnement
- **Confiance** : élevée (sur son obsolescence).

### Inventaires départementaux des parkings > 1 500 m² (`ddt-parkings-aper`)
- **Producteur** : directions départementales des territoires. Exemples : DDT de Haute-Savoie (« Parcs de stationnement extérieurs de plus de 1500 m² d'un seul tenant appartenant à un même propriétaire », mis à jour le 06/10/2025) ; DDT du Vaucluse (photo-interprétation BD Ortho 2018 et SPOT par GeographR en 2019).
- **Couverture** : départementale ; aucun inventaire pour l'Occitanie trouvé (recherche limitée).
- **Contenu utile** : polygones des parkings ; attributs non détaillés sur les fiches.
- **Entités alimentées** : Parking.
- **Géométrie** : polygones (Shapefile).
- **Clés de jointure** : non vérifiées.
- **Mise à jour** : ponctuelle.
- **Accès et format** : Shapefile (884,7 Ko pour la Haute-Savoie, 646,3 Ko pour le Vaucluse).
- **Licence** : Licence Ouverte / Open Licence version 2.0.
- **Limites connues** : couverture très partielle, méthodes hétérogènes, millésimes anciens.
- **Priorité** : P2. Jeux de validation locaux.
- **Références** :
  - https://www.data.gouv.fr/datasets/parkings-superieurs-a-1500-m2
  - https://www.data.gouv.fr/datasets/parkings-de-surface-superieure-a-1500-m2
- **Confiance** : moyenne.

---

## 5. Occupation du sol

### OCS GE – Occupation du sol à grande échelle (`ign-ocsge`)
- **Producteur** : IGN (nouvelle génération produite par intelligence artificielle et généralisation).
- **Couverture** : « couvre désormais l'ensemble du territoire national en deux millésimes, avec un troisième en préparation » (fiche data.gouv.fr mise à jour le 22/10/2026). Exemple Haute-Garonne : millésimes 2019 et 2022 et différentiel 2019-2022 diffusé le 2025-06-16.
- **Contenu utile** :
  - couverture (CS) et usage (US) du sol ;
  - **`CS1.1.1.2` « Zones non bâties (Routes, places, parking…) »** : imperméabilisées, unité minimale 500 m², « le taux de recouvrement de la végétation pour les parkings est inférieur à 75% » ;
  - usages `US4.1.1` Routier, `US4.2` logistique et stockage, `US2`/`US3` production et tertiaire (codes non tous vérifiés), `US5` résidentiel ;
  - couche « zone construite » ;
  - dérivés « artificialisation ».
- **Entités alimentées** : Occupation du sol ; Parking (indirect : surfaces imperméables non bâties).
- **Géométrie** : polygones (GeoPackage, Lambert 93).
- **Clés de jointure** : identifiant d'objet stable d'un millésime à l'autre si l'objet n'a pas changé ; pas d'IDU.
- **Mise à jour** : « renouvellement tous les 3 ans au rythme des prises de vues aériennes (BD ORTHO) » ; descriptif révisé en juin 2026.
- **Accès et format** : GeoPackage par département (Géoplateforme `OCSGE`), avec différentiels et patchs correctifs.
- **Licence** : Licence Ouverte / Open Licence version 2.0.
- **Limites connues** :
  - **les parkings ne sont pas distingués des routes et places** ;
  - unité minimale de 500 m² ;
  - décalage temporel de 2 à 5 ans ;
  - sources de production : BD TOPO, BD Forêt, RPG et fichiers fonciers.
- **Priorité** : P1. Repérer des surfaces imperméables non bâties de plus de 1 500 m² hors voirie, candidates « parking » à confirmer par image.
- **Références** :
  - https://www.data.gouv.fr/datasets/ocs-ge
  - https://data.geopf.fr/annexes/ressources/documentation/DC_OCSGE_NG.pdf
  - https://data.geopf.fr/telechargement/resource/OCSGE
- **Confiance** : élevée.

---

## 6. Propriétaires

### Fichiers des locaux et des parcelles des personnes morales (`dgfip-pm`)
- **Producteur** : DGFiP (application MAJIC), diffusé sur data.economie.gouv.fr ; miroir data.gouv.fr non tenu à jour.
- **Couverture** : France, départements et DOM ; « les personnes morales qui apparaissent dans la documentation cadastrale », « à l'exception des sociétés unipersonnelles et des entrepreneurs individuels ». Alsace-Moselle : a priori incluse (le descriptif décrit les sections « en Alsace Moselle – 2 chiffres »), exhaustivité non vérifiée.
- **Contenu utile** (descriptifs 2026) :
  - **parcelles** (fichiers `PM_AA_NB_DDD.csv`) : code départemental, code direction, code INSEE de la commune, nom de la commune, préfixe de section, code section cadastrale, numéro de plan, adresse (numéro de voirie, indice de répétition, code voie MAJIC, code voie Rivoli, nature et nom de voie), contenance (centiares), SUF, nature de culture, contenance de la SUF, **code droit réel ou particulier**, numéro de personne MAJIC, **numéro SIREN**, **groupe personne**, **forme juridique**, forme juridique abrégée, **dénomination** ;
  - **locaux** (fichiers `PM_AA_B_DDD.csv`) : mêmes champs plus lettres de bâtiment, entrée, niveau et numéro de porte. Pas d'identifiant invariant du local, pas de surface, pas de nature du local ;
  - codes droit : P propriétaire, U usufruitier, N nu-propriétaire, B bailleur à construction, R preneur à construction, E emphytéote, G gérant ou mandataire, S syndic de copropriété, O autorisation d'occupation temporaire, C fiduciaire, Z gestionnaire d'un bien de l'État, etc. ;
  - groupes : 0 personnes morales non remarquables, 1 État, 2 région, 3 département, 4 commune, 5 office HLM, 6 SEM, 7 copropriétaires, 8 associés, 9 établissements publics.
- **Entités alimentées** : Organisation (propriétaire personne morale), Parcelle (droits), Bâtiment (locaux, au niveau de la parcelle).
- **Géométrie** : aucune (tabulaire ; jointure au cadastre par la référence cadastrale).
- **Clés de jointure** :
  - IDU à reconstruire (département + commune + préfixe ou `000` + section sur 2 caractères + numéro sur 4 caractères ; arrondissements pour Paris, Lyon et Marseille ; code direction pour les DOM) ;
  - **SIREN** 9 caractères. « Les numéros SIREN commençant par U sont des numéros fictifs mis en place par la DGFiP. »
- **Mise à jour** : annuelle, « situation au 1er janvier de l'année AA ». **Dernier millésime : situation 2026** (fichiers « fichiers des locaux (situation 2026).zip » et parcelles en 3 archives : départements 1–30, 31–60, 61–976). Millésimes 2019 à 2026 disponibles.
- **Accès et format** : archives ZIP de CSV séparés par « ; » (pièces jointes du jeu data.economie.gouv.fr) ; descriptifs ODT ou PDF. Volume : non vérifié.
- **Licence** : « Licence Ouverte v2.0 (Etalab) ». Mentionner la source et la date de mise à jour.
- **Limites connues** :
  - ne couvre **que** les personnes morales (pas les particuliers) et exclut les sociétés unipersonnelles (EURL, SASU, EARL unipersonnelles…) ;
  - SIREN fictifs « U… » ;
  - personnes publiques (groupes 1 à 4 et 9) et SCI incluses : il faut filtrer avec la catégorie juridique Sirene pour ne garder que les « sociétés » ;
  - un même compte peut porter plusieurs SIREN (la BDNB a dû « réaffecter » des SIREN) ;
  - décalage de 0 à 12 mois avec le cadastre trimestriel ;
  - la qualité des dénominations est variable ;
  - pour les copropriétés, seul le syndicat ou les lots de personnes morales apparaissent.
- **Priorité** : P0. C'est le seul lien ouvert parcelle ou local → SIREN du propriétaire. Le critère « propriétaire = société » repose dessus.
- **Références** :
  - https://data.economie.gouv.fr/explore/dataset/fichiers-des-locaux-et-des-parcelles-des-personnes-morales/
  - https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/fichiers-des-locaux-et-des-parcelles-des-personnes-morales
  - https://data.economie.gouv.fr/api/datasets/1.0/fichiers-des-locaux-et-des-parcelles-des-personnes-morales/attachments/fichier_des_parcelles_des_personnes_morales_descriptif_2026_odt
  - https://www.data.gouv.fr/datasets/fichiers-des-locaux-et-des-parcelles-des-personnes-morales
- **Confiance** : élevée.

### Fichiers fonciers (`cerema-fichiers-fonciers`)
- **Producteur** : DGFiP (MAJIC), retraités par le Cerema pour la DGALN.
- **Couverture** : France entière, DROM compris, tous propriétaires (personnes physiques anonymisées dans les versions diffusées), locaux, parcelles, unités foncières (`idtup`).
- **Contenu utile** : très riche (locaux avec surfaces, nature, dates, propriétaires, unités foncières, `idpar`…), mais inaccessible pour Radianz (voir licence).
- **Entités alimentées** : Parcelle, Bâtiment, Organisation (s'ils étaient accessibles).
- **Géométrie** : parcelles et unités foncières géolocalisées.
- **Clés de jointure** : `idpar` (14 caractères), `idtup`, identifiants de local et de personne.
- **Mise à jour** : annuelle ; « Dernier millésime disponible : 2025 ».
- **Accès et format** : demande sur le Portail des données foncières (PortailDF), après acte d'engagement.
- **Licence** : **accès restreint aux ayants droit** :
  - Services de l'État, établissements publics de l'État, collectivités territoriales, agences d'urbanisme, EPF, SAFER, ADIL, OLAP, SCoT, organismes de recherche, infrastructures de données géographiques, autres bénéficiaires de MAJIC ;
  - « ces acteurs ne peuvent utiliser ces données que dans le cadre des politiques inscrites dans l'acte d'engagement » ;
  - les prestataires n'y accèdent que pour le compte d'un ayant droit (acte signé, 6 mois par défaut, d'après une FAQ du Cerema) ;
  - rapprochements autorisés seulement s'ils ne permettent pas « la levée de l'anonymisation ».
- **Limites connues** : **non utilisables dans un produit commercial** (Radianz n'est pas ayant droit ; aucune clause d'usage commercial). Par ricochet, les tables BDNB « Ayant droit » ne sont pas utilisables non plus.
- **Priorité** : P2. Hors d'atteinte : à connaître seulement pour comprendre les sources dérivées (BD TOPO, BDNB, OCS GE) qui en utilisent des extraits anonymisés.
- **Références** :
  - https://datafoncier.cerema.fr/fichiers-fonciers
  - https://doc-datafoncier.cerema.fr/doc/export/188
  - https://datafoncier.cerema.fr/sites/datafoncier/files/fichiers/2019/02/Acte_Engagement_dynamique_2017.pdf
- **Confiance** : élevée.

### Demandes de valeurs foncières – DVF (`dgfip-dvf`)
- **Producteur** : DGFiP.
- **Couverture** : France métropolitaine et DOM « à l'exception de l'Alsace, de la Moselle et de Mayotte » ; cinq dernières années (du second semestre 2021 au premier semestre 2026).
- **Contenu utile** : mutations à titre onéreux issues des actes notariés et du cadastre (date, nature de mutation, valeur foncière, références cadastrales, type de local, surfaces). **Aucune identité d'acheteur ni de vendeur** (contenu des champs non relu sur le dictionnaire).
- **Entités alimentées** : Transaction, Parcelle (lien).
- **Géométrie** : aucune dans le fichier brut (version géolocalisée par Etalab et DVF+).
- **Clés de jointure** : références cadastrales, donc IDU.
- **Mise à jour** : semestrielle (avril et octobre), chaque mise à jour remplace les fichiers ; dernière mise à jour le 12/10/2026.
- **Accès et format** : TXT zippé séparé par « | », par année.
- **Licence** : Licence Ouverte 2.0 **avec des conditions générales d'utilisation restrictives** :
  - « l'utilisation de ces fichiers ne doit pas permettre la ré-identification des personnes concernées, de manière indirecte » (art. R112 A-3 du livre des procédures fiscales) ;
  - « La réutilisation des données ne doit pas permettre l'indexation des données depuis les moteurs de recherche externes » ;
  - décret n° 2018-1350 du 28 décembre 2018 ;
  - « Le fichier DVF contient des données à caractère personnel ».
- **Limites connues** :
  - croiser DVF avec les propriétaires (fichier DGFiP des personnes morales, RNE) pour afficher « qui a acheté quoi » est risqué au regard de ces CGU, au moins pour les personnes physiques ;
  - pas d'Alsace-Moselle.
- **Priorité** : P2. Signal de mutation ou de prix utile plus tard ; pas nécessaire à la requête de référence.
- **Références** :
  - https://www.data.gouv.fr/datasets/demandes-de-valeurs-foncieres
- **Confiance** : élevée.

### DVF+ open data (`cerema-dvfplus`)
- **Producteur** : Cerema et DGALN.
- **Couverture** : celle de DVF.
- **Contenu utile** : DVF restructuré selon le modèle DVF+ (17 tables), géolocalisé avec le PCI, variables calculées (typologies). Dictionnaire en ligne (version 8) non relu.
- **Entités alimentées** : Transaction, Parcelle.
- **Géométrie** : géométries des mutations (GeoPackage).
- **Clés de jointure** : `idpar` (IDU), identifiants de mutation.
- **Mise à jour** : semestrielle supposée (non vérifiée) ; la page d'accueil du Cerema annonce « La nouvelle version DVF+ open-data 2026.2 est disponible ».
- **Accès et format** : SQL PostgreSQL/PostGIS, GeoPackage, CSV.
- **Licence** : Licence Ouverte version 2. Les CGU de DVF s'appliquent au contenu (déduction ; non vérifié sur la page DVF+).
- **Limites connues** : mêmes restrictions de ré-identification que DVF. DV3F, la version enrichie avec les catégories d'acheteurs et de vendeurs, est réservée aux ayants droit.
- **Priorité** : P2.
- **Références** :
  - https://datafoncier.cerema.fr/donnees/autres-donnees-foncieres/dvfplus-open-data
  - https://datafoncier.cerema.fr/
- **Confiance** : moyenne.

---

## 7. Entreprises

### Base Sirene des entreprises et de leurs établissements – stocks (`insee-sirene`)
- **Producteur** : INSEE.
- **Couverture** : France. Unités légales (SIREN) et établissements (SIRET), actifs et cessés.
- **Contenu utile** :
  - fichiers `StockUniteLegale` (catégorie juridique, activité principale APE/NAF, tranche d'effectif, catégorie d'entreprise, état administratif, dénomination…) ;
  - `StockEtablissement` (adresse, APE de l'établissement, effectif, siège) ;
  - historiques, liens de succession, doublons ;
  - noms exacts des variables : non relus dans la documentation (non vérifié).
- **Entités alimentées** : Organisation, Établissement.
- **Géométrie** : aucune dans les stocks (voir `insee-sirene-geoloc`).
- **Clés de jointure** : SIREN (9 caractères), SIRET (14 caractères) ; code commune INSEE.
- **Mise à jour** : stocks mensuels mis en ligne le 1er du mois (stock du 01/12/2026) ; API Sirene en continu.
- **Accès et format** :
  - ZIP contenant un CSV, et Parquet depuis juin 2025 (« Arrêt des livrables au format csv » au second semestre 2027) ;
  - `StockUniteLegale` 943,9 Mo en ZIP, 688,4 Mo en Parquet ; `StockEtablissement` 2,7 Go en ZIP, 2,1 Go en Parquet.
- **Licence** : Licence Ouverte / Open Licence version 2.0, plus les obligations RGPD rappelées par l'INSEE.
- **Limites connues** :
  - « La base Sirene contenant des données à caractère personnel » ;
  - les unités au statut de diffusion « P » font « l'objet d'une diffusion partielle » : identité, adresse et géolocalisation de l'entrepreneur masquées ;
  - « Les données des représentants légaux ne sont pas diffusées en Open Data » ;
  - le réutilisateur doit « tenir compte du statut de diffusion le plus récent de chaque personne physique » ;
  - changement de NAF en janvier 2027 (voir `insee-naf-cj`).
- **Priorité** : P0. Catégorie juridique pour qualifier « société », état administratif (société active ?), activité et taille du propriétaire.
- **Références** :
  - https://www.data.gouv.fr/datasets/base-sirene-des-entreprises-et-de-leurs-etablissements-siren-siret
- **Confiance** : élevée.

### Géolocalisation des établissements Sirene (`insee-sirene-geoloc`)
- **Producteur** : INSEE.
- **Couverture** : France hors Mayotte ; seulement les établissements « dont les données sont diffusibles ».
- **Contenu utile** :
  - SIRET, coordonnées X/Y, variables de qualité de géolocalisation (noms exacts non vérifiés), rattachements IRIS et quartiers prioritaires ;
  - géocodage automatique fondé sur le RIL et la géolocalisation des parcelles cadastrales ;
  - établissements de 200 salariés et plus vérifiés manuellement.
- **Entités alimentées** : Établissement.
- **Géométrie** : point (Lambert 93 en métropole ; autres systèmes dans les DOM).
- **Clés de jointure** : SIRET ; spatiale (établissement situé sur la parcelle ou dans le bâtiment).
- **Mise à jour** : mensuelle (fiche mise à jour le 23/11/2026).
- **Accès et format** : ZIP CSV 1,1 Go, Parquet 786,9 Mo.
- **Licence** : Licence Ouverte / Open Licence version 2.0.
- **Limites connues** :
  - précision variable ; non-diffusibles exclus ;
  - **un établissement présent sur un site en est l'occupant, pas forcément le propriétaire** ;
  - les coordonnées ont été retirées du jeu « Annuaire des entreprises » le 13 mai 2026 au profit de ce fichier.
- **Priorité** : P1. Identifier l'occupant (exploitant) d'un bâtiment ou d'un parking, interlocuteur souvent plus pertinent que la SCI propriétaire.
- **Références** :
  - https://www.data.gouv.fr/datasets/61d5e2d372a52d9f9411ff88
  - https://www.data.gouv.fr/datasets/667ebdd4547ab9bd6e4682d3
- **Confiance** : élevée.

### API Recherche d'entreprises (`dinum-api-recherche-entreprises`)
- **Producteur** : DINUM (partenaires INSEE et INPI) ; elle alimente l'Annuaire des entreprises.
- **Couverture** : entreprises françaises **diffusibles** (« les entreprises non-diffusibles » sont exclues).
- **Contenu utile** : recherche par nom, adresse, « dirigeants et élus », géolocalisation ; réponses par unité légale avec siège et établissements. Liste exacte des champs non relue : l'OpenAPI a renvoyé une erreur 429 pendant l'étude.
- **Entités alimentées** : Organisation, Établissement.
- **Géométrie** : points (non vérifié en détail).
- **Clés de jointure** : SIREN, SIRET.
- **Mise à jour** : données mises à jour quotidiennement (jeu « Annuaire des entreprises »).
- **Accès et format** : API JSON ouverte sans authentification, « 7 appels / seconde. L'administration s'autorise à baisser cette limite en cas de surcharge des serveurs. »
- **Licence** : licence non précisée pour l'API ; site sous « Open Licence 2.0 » sauf mention contraire.
- **Limites connues** :
  - débit inadapté à l'enrichissement de masse : utiliser plutôt les stocks Sirene ;
  - les informations sur les dirigeants sont des données personnelles.
- **Priorité** : P1. Enrichissement à la demande, par exemple quand l'agent IA demande la fiche d'une société.
- **Références** :
  - https://www.data.gouv.fr/dataservices/api-recherche-dentreprises
  - https://recherche-entreprises.api.gouv.fr/docs/
- **Confiance** : moyenne.

### Registre national des entreprises – INPI (`inpi-rne`)
- **Producteur** : INPI (teneur du RNE depuis 2023).
- **Couverture** : toutes les entreprises immatriculées.
- **Contenu utile** : formalités, dirigeants (personnes physiques et morales), bénéficiaires… (contenu exact de l'API non vérifié : la page d'accès data.inpi.fr a renvoyé une erreur 403).
- **Entités alimentées** : Organisation (dirigeants, actes, comptes).
- **Géométrie** : aucune.
- **Clés de jointure** : SIREN.
- **Mise à jour** : continue.
- **Accès et format** : API et SFTP data.inpi.fr après création de compte (source secondaire : forum data.gouv.fr ; non vérifié sur source primaire).
- **Licence** : « Licence de réutilisation des informations de l'INPI – Informations du registre national des entreprises » (PDF daté du 28/08/2024) :
  - « droit non exclusif et gratuit de libre "Réutilisation" … à des fins commerciales ou non » ;
  - mention de la source et de la date de dernière mise à jour ;
  - respect des « restrictions règlementaires de réutilisation relatives aux critères de recherche mentionnés à l'article A.123-69 du code de commerce » (contenu de cet article non vérifié) ;
  - réutilisation des données personnelles seulement « à condition de respecter le cadre légal relatif à la protection des données à caractère personnel ».
- **Limites connues** :
  - **dirigeants personnes physiques = données personnelles** (RGPD : base légale, information des personnes, droit d'opposition à la prospection) ;
  - le RNE « tronque le jour de naissance et masque le lieu » ;
  - le décret n° 2025-840 du 22 août 2025 permet aux dirigeants de demander la confidentialité de leur domicile (question écrite n° 12588, réponse publiée le 26/05/2026).
- **Priorité** : P2. Le nom du dirigeant n'est pas nécessaire à la requête de référence. À n'introduire qu'avec une analyse RGPD.
- **Références** :
  - https://www.inpi.fr/sites/default/files/Licence%20donn%C3%A9es%20RNE_2024_0.pdf
  - https://www.assemblee-nationale.fr/dyn/17/questions/QANR5L17QE12588
  - https://www.inpi.fr/acces-aux-api-et-ftp-data-inpi
- **Confiance** : moyenne.

### Nomenclatures NAF et catégories juridiques (`insee-naf-cj`)
- **Producteur** : INSEE.
- **Couverture** : nationale.
- **Contenu utile** :
  - **catégories juridiques** : 3 niveaux (9, 37 et 260 postes) ; `1000` = « Entrepreneur individuel » (personne physique) ; codes `7xxx` = personnes morales de droit public (ex. 7210 commune). Les SARL et SAS sont au niveau 5 (codes exacts 5499 et 5710 non relus sur la page, non vérifié). Version du 01/09/2022 (fichier `cj_septembre_2022.xls`) ;
  - **NAF** : « NAF rév.2 (en vigueur jusqu'à la fin 2026) » ; « NAF 2025, qui entrera en vigueur en janvier 2027 ».
- **Entités alimentées** : Organisation (qualification « société », secteur).
- **Géométrie** : aucune.
- **Clés de jointure** : codes `categorieJuridiqueUniteLegale` et `activitePrincipaleUniteLegale` de Sirene (noms de variables non revérifiés).
- **Mise à jour** : catégories juridiques révisées ponctuellement (dernière révision 2022) ; NAF 2025 au 1er janvier 2027.
- **Accès et format** : XLS et PDF sur insee.fr.
- **Licence** : non vérifiée (les nomenclatures INSEE sont librement réutilisables en pratique, non vérifié).
- **Limites connues** :
  - définir « société » demande un choix explicite de codes (garder les 5xxx et les sociétés civiles 65xx ? exclure 1000, 4xxx, 7xxx, associations 9xxx ?) ;
  - bascule NAF 2025 en janvier 2027 : prévoir une table de passage.
- **Priorité** : P0. Le filtre « propriétaire = société » s'appuie dessus.
- **Références** :
  - https://www.insee.fr/fr/information/2028129
  - https://www.insee.fr/fr/information/2406147
- **Confiance** : élevée (NAF, structure CJ) ; moyenne (codes précis non relus).

---

## 8. Adresses

### Base adresse nationale (`ban`)
- **Producteur** : Base adresse nationale (IGN, sous l'égide de la DINUM), alimentée principalement par les communes (bases adresses locales).
- **Couverture** : France. « le référentiel d'adresses officiellement reconnu par l'administration ».
- **Contenu utile** :
  - export CSV : `id` (clé d'interopérabilité, ex. `48001_7gf62q_00003`), `numero`, `rep`, `nom_voie`, `code_postal`, `code_insee`, `x`, `y`, `lon`, `lat`, `type_position`, `source_position`, `certification_commune`, **`cad_parcelles`** (parcelles desservies, séparées par « | ») ;
  - export CSV-BAL : `uid_adresse` (UUID d'adresse `@a:`, de voie `@v:` et de commune `@c:`), `cle_interop`, `cad_parcelles`, `source`, `date_der_maj`, `certification_commune`.
- **Entités alimentées** : Adresse ; Parcelle (lien adresse → parcelles).
- **Géométrie** : points (Lambert 93 et WGS84).
- **Clés de jointure** :
  - clé d'interopérabilité (`<INSEE>_<voie>_<numéro>[_suffixe]`) ;
  - identifiants BAN UUID ;
  - `cad_parcelles` (IDU) ;
  - le lien vers le bâtiment passe par le RNB (`addresses`). La table BD TOPO « Lien adresse vers BDTopo » relie l'adresse à la voie ou au support, **pas au bâtiment**.
- **Mise à jour** : continue ; fiche data.gouv.fr mise à jour le 01/12/2026.
- **Accès et format** : CSV et CSV-BAL par département (`https://adresse.data.gouv.fr/data/ban/adresses/latest/csv/`), format Addok, API de géocodage. Exemple : Lozère, 2,3 Mo en gzip.
- **Licence** : Licence Ouverte / Open Licence version 2.0.
- **Limites connues** :
  - `cad_parcelles` incomplet : en Lozère, **66,5 %** des 63 239 adresses ont au moins une parcelle et 91,8 % sont certifiées par la commune (mesure maison du 01/12/2026) ;
  - plusieurs positions possibles par adresse ;
  - grands sites (zones d'activité) souvent adressés de façon imprécise (non vérifié).
- **Priorité** : P1. Affichage et adresse des sites, lien secondaire vers la parcelle.
- **Références** :
  - https://www.data.gouv.fr/datasets/base-adresse-nationale
  - https://adresse.data.gouv.fr/data/ban/adresses/latest/csv/adresses-48.csv.gz
  - https://adresse.data.gouv.fr/data/ban/adresses/latest/csv-bal/adresses-48.csv.gz
  - https://data.geopf.fr/annexes/ressources/documentation/DC_BDTOPO_3-5.pdf (§ 7.2 et 7.3)
- **Confiance** : élevée.

---

## 9. Unités administratives

### ADMIN EXPRESS (`ign-admin-express`)
- **Producteur** : IGN.
- **Couverture** : métropole et départements d'outre-mer.
- **Contenu utile** : communes, communes associées ou déléguées, arrondissements, arrondissements municipaux, cantons, EPCI, départements, régions, collectivités territoriales, chefs-lieux (couches du flux `ADMINEXPRESS-COG.LATEST`).
- **Entités alimentées** : Unité administrative.
- **Géométrie** : polygones (éditions « COG » complètes ; « COG CARTO », « CARTO PE » et « CARTOPLUS » généralisées).
- **Clés de jointure** : codes INSEE (commune, département, région), code SIREN des EPCI (non vérifié dans les attributs).
- **Mise à jour** :
  - ADMIN EXPRESS : extraction mensuelle (éditions 2026-07-20, 2026-08-25, 2026-09-23, 2026-10-15, **2026-11-15**) ;
  - ADMIN EXPRESS COG : édition annuelle selon le COG au 1er janvier (**2026-01-01**) ;
  - fiche data.gouv.fr mise à jour le 23/11/2026.
- **Accès et format** : GeoPackage et Shapefile (Géoplateforme), WFS `ADMINEXPRESS-COG.LATEST:*`.
- **Licence** : Licence Ouverte / Open Licence version 2.0.
- **Limites connues** : contours IGN et non cadastraux (légers écarts avec les parcelles) ; choisir la même édition COG que Sirene et la BAN.
- **Priorité** : P0. Filtre « en Occitanie » et rattachements communaux.
- **Références** :
  - https://www.data.gouv.fr/datasets/admin-express
  - https://data.geopf.fr/telechargement/resource/ADMIN-EXPRESS-COG
  - https://data.geopf.fr/telechargement/resource/ADMIN-EXPRESS
- **Confiance** : élevée.

### Code officiel géographique (`insee-cog`)
- **Producteur** : INSEE.
- **Couverture** : communes, cantons, arrondissements, départements, régions, collectivités d'outre-mer, pays et territoires étrangers.
- **Contenu utile** : codes et libellés officiels et historique des changements (fusions de communes), utiles pour réconcilier des sources de millésimes différents.
- **Entités alimentées** : Unité administrative.
- **Géométrie** : aucune.
- **Clés de jointure** : code commune INSEE (5 caractères, ex. `2A020`, `97118`), codes département et région.
- **Mise à jour** : annuelle ; « millésimes 1999 à 2026 », page mise à jour le 24/02/2026 ; API Métadonnées depuis le 21/12/2020.
- **Accès et format** : fichiers CSV par millésime ; API.
- **Licence** : non vérifiée (non indiquée sur la page).
- **Limites connues** : les communes fusionnées changent de code, à gérer avec la table des mouvements ; les sources n'utilisent pas toutes le même millésime.
- **Priorité** : P0.
- **Références** :
  - https://www.insee.fr/fr/information/2560452
- **Confiance** : élevée.

---

## 10. Imagerie et altimétrie

### BD ORTHO 20 cm (`ign-bdortho`)
- **Producteur** : IGN.
- **Couverture** : « France métropolitaine et DROM ».
- **Contenu utile** : orthophotographies 20 cm en couleurs (RVB) et proche infrarouge (IRC), 8 bits, mosaïquées. Pour la Haute-Garonne : prises de vue 2019, 2022 et 2025.
- **Entités alimentées** : Imagerie (base de la détection de panneaux, de toitures et de parkings par Radianz).
- **Géométrie** : raster (JPEG2000, Lambert 93 en métropole).
- **Clés de jointure** : aucune (géoréférencement).
- **Mise à jour** : « cycle 3 ans » par département ; fiche data.gouv.fr mise à jour le 18/11/2026.
- **Accès et format** :
  - JPEG2000 par département (Géoplateforme `BDORTHO`) ; flux WMTS/WMS (non détaillés) ;
  - volume : `BDORTHO_2-0_RVB-0M20_JP2-E080_LAMB93_D031_2025-01-01` = 8 fichiers, **31,9 Go** pour la seule Haute-Garonne. Ordre de grandeur pour la métropole en RVB : environ 2 à 3 To compressés (extrapolation à la surface, non vérifiée).
- **Licence** : Licence Ouverte / Open Licence version 2.0.
- **Limites connues** :
  - image jusqu'à 3 ans plus ancienne que le terrain (panneaux récents absents) ;
  - dévers des bâtiments hauts ;
  - un millésime « Ortho Express » existe (non étudié).
- **Priorité** : P0. Indispensable au critère « sans panneaux » via la détection maison.
- **Références** :
  - https://www.data.gouv.fr/datasets/bd-ortho-r
  - https://data.geopf.fr/telechargement/resource/BDORTHO/BDORTHO_2-0_RVB-0M20_JP2-E080_LAMB93_D031_2025-01-01
- **Confiance** : élevée.

### RGE ALTI (`ign-rgealti`)
- **Producteur** : IGN.
- **Couverture** : France (métropole et DROM ; détail non vérifié).
- **Contenu utile** : MNT aux pas de 1 m et 5 m, issu « principalement des nuages de points LiDAR depuis 2010 ».
- **Entités alimentées** : Altimétrie.
- **Géométrie** : raster (ASC, TIF).
- **Clés de jointure** : aucune.
- **Mise à jour** : « La mise à jour a été arrêtée en 2024 en attendant la mise en place d'un nouveau référentiel altimétrique » (le LiDAR HD). Exemple Haute-Garonne : 1 m, 2024-11-26.
- **Accès et format** : Géoplateforme `RGEALTI` par département. Exemple Haute-Garonne 1 m TIF : 6,8 Go.
- **Licence** : Licence Ouverte / Open Licence version 2.0.
- **Limites connues** : MNT seulement (pas de surface, donc pas de toits) ; figé depuis 2024.
- **Priorité** : P2. Remplacé par le MNT et le MNS LiDAR HD quand ils sont disponibles.
- **Références** :
  - https://www.data.gouv.fr/datasets/rge-alti-r
  - https://data.geopf.fr/telechargement/resource/RGEALTI
- **Confiance** : élevée.

(Le LiDAR HD, qui alimente aussi l'entité Altimétrie, est décrit dans la section 3, `ign-lidar-hd`.)

---

## 11. Autorisations d'urbanisme

### Liste des permis de construire et autres autorisations d'urbanisme – Sitadel (`sdes-sitadel`)
- **Producteur** : SDES (ministère de la Transition écologique), à partir de la base Sitadel alimentée par les collectivités et les DDT.
- **Couverture** : France (granularité commune) ; autorisations délivrées depuis 2013 ; quatre fichiers : logements, **locaux non résidentiels**, permis d'aménager, permis de démolir.
- **Contenu utile** (fichier « locaux non résidentiels », millésime 2026-11, 802 474 lignes, 141 colonnes) :
  - `TYPE_DAU`, `NUM_DAU`, `ETAT_DAU`, `DATE_REELLE_AUTORISATION`, `DATE_REELLE_DOC` (ouverture de chantier), `DATE_REELLE_DAACT` (achèvement) ;
  - **`SIREN_DEM`, `SIRET_DEM`, `DENOM_DEM`, `CJ_DEM`, `APE_DEM`** (« d'un demandeur avéré en tant que personne morale ») ;
  - adresse du terrain, **`SEC_CADASTRE1…25` / `NUM_CADASTRE1…25`** ;
  - `SUPERFICIE_TERRAIN`, `EMPRISE_SOL_CREEE`, `DESTINATION_PRINCIPALE`, `SURF_ENT_CREEE` (entrepôt), `SURF_IND_CREEE`, `SURF_COM_CREEE` ;
  - **`AGRIVOLTAIQUE`** (« Projet portant sur une installation photovoltaïque »).
- **Entités alimentées** : Autorisation d'urbanisme, Organisation (demandeur), Parcelle (références), Bâtiment (futur).
- **Géométrie** : aucune (commune et références cadastrales).
- **Clés de jointure** :
  - SIREN et SIRET du demandeur personne morale ;
  - IDU **à reconstruire** : `COMM` + préfixe (absent du fichier, `000` par défaut ; risque d'erreur dans les communes fusionnées) + section + numéro.
- **Mise à jour** : mensuelle ; dernière diffusion le 27/11/2026 (données jusqu'au 31/10/2026).
- **Accès et format** : API et explorateur DiDo (CSV, téléchargement) ; dictionnaire des variables `dictionnaire_variables locaux_permis_construire.xls`.
- **Licence** : « fr-lo » (Licence Ouverte) selon les métadonnées DiDo.
- **Limites connues** :
  - le demandeur n'est pas forcément le propriétaire (promoteur, preneur) ;
  - les demandeurs personnes physiques ne sont pas identifiés (seuls les « demandeurs avérés en tant que personne morale » le sont) ;
  - seuls les projets créant de la surface sont couverts ;
  - références cadastrales sans préfixe.
- **Priorité** : P1. Repérer les bâtiments neufs ou étendus (soumis par ailleurs aux obligations de solarisation des bâtiments neufs, non étudiées ici) et les projets PV déjà déposés ; deuxième source de SIREN.
- **Références** :
  - https://www.statistiques.developpement-durable.gouv.fr/liste-des-permis-de-construire-et-autres-autorisations-durbanisme
  - https://data.statistiques.developpement-durable.gouv.fr/dido/api/v1/datafiles/f8f0700f-806c-40a7-83b1-f21cf507e7c4
- **Confiance** : élevée.

---

## Risques de licence et de données personnelles

| Risque | Sources concernées | Ce que ça implique | Parade proposée |
|---|---|---|---|
| Partage à l'identique (ODbL) | OpenStreetMap, BNLS | Une base dérivée publiquement utilisée doit être offerte sous ODbL | Garder les données OSM dans une couche séparée, n'en exposer que des dérivés limités (ex. indicateur « parking présent dans OSM ») ; **faire valider le montage par un juriste** |
| Accès réservé aux ayants droit | Fichiers fonciers, DV3F, BDNB « Ayant droit » et « Expert » | Interdits dans un produit commercial (Radianz n'est pas ayant droit) | S'en tenir au fichier DGFiP des personnes morales et à la BDNB open |
| CGU DVF | DVF, DVF+ | Interdiction de la ré-identification, même indirecte, et de l'indexation par les moteurs de recherche externes | Ne pas associer une mutation DVF à un propriétaire nommé dans l'interface ; pas de pages publiques indexables |
| Données personnelles (RGPD) | Sirene (catégorie 1000, statut « P »), RNE (dirigeants), dénominations de SCI familiales (DGFiP), DPE logements | Base légale, information des personnes, droit d'opposition, respect du statut de diffusion le plus récent | Exclure la catégorie 1000 des listes ; resynchroniser le statut de diffusion chaque mois ; ne pas stocker les dirigeants sans analyse RGPD ; durées de conservation |
| Attribution (Licence Ouverte 2.0) | Presque toutes les sources | Mentionner « la source (a minima le nom du Concédant) » et « la date de la dernière mise à jour » | Joindre ces métadonnées de provenance à chaque réponse du serveur MCP |
| Licence non vérifiée | Parkings > 500 m² et potentiel solaire du portail EnR, OCS GE PV | Usage commercial incertain | Demander confirmation à l'IGN ou au Cerema avant mise en production |
| Restrictions de recherche du RNE | RNE (art. A.123-69 du code de commerce) | Critères de recherche encadrés (contenu non vérifié) | Lire l'article avant toute recherche par nom de personne |

Référence de la Licence Ouverte 2.0 : https://www.data.gouv.fr/pages/legal/licences/etalab-2.0 (réutilisation « à des fins commerciales ou non », mention de la paternité, respect « du cadre légal relatif à la protection des données à caractère personnel »).

---

## Chemins de jointure

### 1. Relier un parking (polygone) à sa ou ses parcelles, puis à la société propriétaire

1. **Polygone du parking.** Sources possibles :
   - BD TOPO `equipement_de_transport` avec `nature = 'Parking'`, en excluant `nature_detaillee` « Parking souterrain » et « Parking couvert », hors champ APER ;
   - couche `parkings_sup500m2` du portail EnR ;
   - OpenStreetMap (sous réserve ODbL) ;
   - détection Radianz sur la BD ORTHO.
2. **Intersection spatiale avec les parcelles du cadastre Etalab** (millésime le plus proche du 1er janvier du fichier propriétaire). Pour chaque couple parking × parcelle, calculer :
   - la part de la surface du parking portée par la parcelle ;
   - la part de la parcelle couverte par le parking.

   Écarter les intersections marginales (seuil à calibrer, par exemple < 5 % de la surface du parking). Garder la surface du parking hors de toute parcelle comme « non cadastrée » : en général domaine public ou voirie, hypothèse non vérifiée.
3. **IDU → fichier DGFiP des parcelles des personnes morales** (situation 2026). L'IDU se reconstruit ainsi : département, commune, préfixe ou `000`, section sur 2 caractères, numéro sur 4 caractères (voir l'encadré IDU). On récupère SIREN, code droit, groupe de personne, forme juridique et dénomination.
   - Garder en priorité le droit `P` (propriétaire).
   - Signaler `B`/`R` (bail à construction) et `E` (emphytéose), où le preneur peut être le bon interlocuteur.
   - Traiter `G` (gestionnaire) et `S` (syndic) à part.
4. **Si l'IDU est absent du fichier** : le propriétaire est une personne physique, une société unipersonnelle, ou la parcelle a changé depuis le 1er janvier. On classe alors le parking en « propriétaire non identifié ». On ne cherche pas à identifier une personne physique.
5. **SIREN → Sirene** (stock mensuel) : catégorie juridique, état administratif, activité, effectif. On applique le filtre « société ». Les SIREN fictifs `U…` restent sans correspondance Sirene : on conserve la dénomination DGFiP.
6. **Agrégation au niveau du parking** :
   - propriétaire majoritaire en surface et nombre de propriétaires ;
   - indicateur « d'un seul tenant, même propriétaire » (formulation reprise de l'inventaire de la DDT de Haute-Savoie) ;
   - le service-public.fr indique que des parcs voisins sur une même « unité foncière » peuvent mutualiser l'obligation.
7. **Compléments** :
   - exploitant ou occupant du site via la géolocalisation Sirene (établissements situés dans l'emprise ou dans la zone d'activité BD TOPO) ;
   - pour les parcs concédés, l'obligation APER pèse sur le concessionnaire, qu'aucune source ouverte nationale ne permet d'identifier systématiquement (BNLS obsolète, tag `operator` d'OSM partiel).

### 2. Relier un bâtiment à la société propriétaire

Trois chemins, à combiner :

- **A. Identifiants puis spatial (recommandé)** :
  - BD TOPO `batiment` (`cleabs`) → `identifiants_rnb` → RNB `plots` (IDU et `bdg_cover_ratio`) ;
  - → fichier DGFiP des personnes morales : **locaux** (propriétaire du bâti, avec lettre de bâtiment) et **parcelles** (propriétaire du terrain) ;
  - → SIREN → Sirene.
- **B. Raccourci BDNB open** :
  - RNB → BDNB (`batiment_construction.rnb_id` → `batiment_groupe_id`) ;
  - → `rel_batiment_groupe_proprietaire_siren_open` (`siren`, `bat_prop_denomination_proprietaire`, `nb_locaux_open`) ou `batiment_groupe_complet.l_siren` → Sirene ;
  - rapide et déjà nettoyé (SIREN réaffectés), mais dépend du millésime BDNB et de son propre appariement géométrique.
- **C. Spatial direct** : emprise du bâtiment ∩ parcelles Etalab → IDU → fichiers DGFiP → Sirene. C'est indispensable pour les bâtiments sans ID-RNB ou mal reliés.

Points d'attention :

- **Propriétaire du bâti et propriétaire du terrain peuvent différer** (bail à construction `B`/`R`, emphytéose `E`, autorisation d'occupation temporaire `O`). Pour une toiture, le titulaire du droit sur le bâti est l'interlocuteur pertinent.
- Le fichier des locaux ne contient **ni identifiant de local, ni surface, ni géolocalisation du bâtiment**. Sur une parcelle portant plusieurs bâtiments ou plusieurs propriétaires (zones d'activité, copropriétés), l'attribution d'un propriétaire à un bâtiment précis reste ambiguë.
- L'indicateur BD TOPO `appariement_fichiers_fonciers` (A, B ou C) donne une idée de la configuration de la parcelle.

### 3. Quel chemin est le plus fiable : jointure spatiale ou identifiants ?

- **Les jointures par identifiant sont les maillons les plus sûrs** quand l'identifiant est administratif et partagé à la source :
  - IDU entre le cadastre et le fichier des personnes morales (même chaîne DGFiP/MAJIC) ;
  - SIREN entre le fichier DGFiP, Sitadel et Sirene.

  Leurs erreurs viennent surtout des décalages de millésime (cadastre trimestriel, fichier propriétaire au 1er janvier), des SIREN fictifs ou obsolètes et des reconstructions d'IDU mal normalisées. Elles se mesurent : taux de correspondance des IDU, taux de SIREN trouvés dans Sirene.
- **Le maillon « objet physique → parcelle » est toujours spatial**, même via un identifiant. Les `plots` du RNB et `rel_batiment_groupe_parcelle` de la BDNB sont des intersections géométriques précalculées ; le RNB écrit que ce lien « n'est pas nécessairement un lien administratif ». L'ID-RNB n'ajoute donc pas de fiabilité sur ce maillon. Il apporte la stabilité, la traçabilité et l'interopérabilité (DPE, BDNB, BD TOPO).
- **Pour les parkings, il n'existe aucun identifiant** : la jointure spatiale est obligatoire.
- **Recommandation : une chaîne hybride.**
  1. Jointure spatiale objet → parcelle, avec taux de recouvrement et seuils, en préférant pour les bâtiments les contours d'origine cadastrale. Ce sont les mêmes levés que les parcelles, avec un contour « au mur » plutôt qu'« à la gouttière » : c'est notre déduction à partir du descriptif BD TOPO.
  2. Jointures par identifiant ensuite (IDU → SIREN → Sirene).
  3. Contrôle croisé avec la BDNB open (`l_siren`) et le RNB.
  4. Un score de confiance par site : recouvrement, nombre de propriétaires, cohérence des millésimes, indicateur `APP_FF`.

### 4. Pour quelle part des grandes toitures et des grands parkings peut-on identifier une société propriétaire ?

**Aucun chiffre officiel n'a été trouvé.** Voici une **mesure maison** pour les bâtiments et un protocole pour les parkings.

**Bâtiments (mesure maison du 01/12/2026, API BDNB open, millésime 2026-02.b).** Requête : nombre de `batiment_groupe_complet` avec `surface_emprise_sol >= 1000`, puis la même requête avec `l_siren` non nul, par département d'Occitanie. Exemple : `https://api.bdnb.io/v1/bdnb/donnees/batiment_groupe_complet?select=batiment_groupe_id&limit=1&code_departement_insee=eq.31&surface_emprise_sol=gte.1000&l_siren=not.is.null` avec l'en-tête `Prefer: count=exact`.

| Département | Groupes ≥ 1 000 m² | dont avec ≥ 1 SIREN propriétaire | Part |
|---|---|---|---|
| 09 Ariège | 1 897 | 860 | 45 % |
| 11 Aude | 3 822 | 2 316 | 61 % |
| 12 Aveyron | 8 907 | 1 960 | 22 % |
| 30 Gard | 5 981 | 4 029 | 67 % |
| 31 Haute-Garonne | 11 505 | 7 848 | 68 % |
| 32 Gers | 5 082 | 1 310 | 26 % |
| 34 Hérault | 9 099 | 6 907 | 76 % |
| 46 Lot | 3 543 | 987 | 28 % |
| 48 Lozère | 1 856 | 545 | 29 % |
| 65 Hautes-Pyrénées | 3 094 | 1 434 | 46 % |
| 66 Pyrénées-Orientales | 4 130 | 2 586 | 63 % |
| 81 Tarn | 6 272 | 2 280 | 36 % |
| 82 Tarn-et-Garonne | 3 941 | 1 432 | 36 % |
| **Occitanie** | **69 129** | **34 494** | **49,9 %** |

Lecture et limites :

- Cette part est un **plafond** pour « propriétaire = société ». Elle inclut les personnes publiques (État, collectivités, HLM, établissements publics) et les sociétés civiles, et compte un groupe dès qu'**au moins un** local appartient à une personne morale, ce qui ne garantit pas la propriété de toute la toiture.
- La part de « sociétés » au sens strict est **à mesurer** en joignant `l_siren` aux catégories juridiques Sirene.
- Les départements ruraux (Aveyron, Gers, Lot, Lozère) ont des parts faibles, probablement à cause des grands bâtiments agricoles détenus par des exploitants personnes physiques ou par des sociétés unipersonnelles exclues du fichier DGFiP. C'est une **hypothèse non vérifiée**. Filtrer les usages non agricoles devrait relever la part, ce qui reste à mesurer, car `usage_principal_bdnb_open` est peu renseigné.
- La BDNB ne couvre pas les DOM ; le « groupe de bâtiments » BDNB n'est pas le bâtiment BD TOPO.

**Parkings : à mesurer.** Protocole proposé :

1. Prendre les 8 839 parkings de plus de 1 500 m² d'Occitanie de la couche du portail EnR, et les parkings BD TOPO.
2. Les croiser avec les parcelles Etalab, puis avec le fichier DGFiP des parcelles des personnes morales (situation 2026).
3. Compter les parkings dont au moins 50 % de la surface repose sur des parcelles de personnes morales, puis ceux dont le propriétaire majoritaire est une « société » selon Sirene.

Aucun ordre de grandeur sourcé n'a été trouvé pour les parkings.

---

## Points non vérifiés ou à mesurer

- Couverture effective du LiDAR HD (nuages et MNx) à fin 2026 : seul un calcul tiers est disponible (78 % de la surface communale au 06/09/2026).
- Méthode, millésime et licence des couches du portail EnR « Parkings de plus de 500 m² » et « Potentiel solaire sur toiture (méthode simplifiée) », et unité de l'attribut `puissance`.
- Licence de l'OCS GE PV et prise en compte des ombrières de parking.
- Volume des fichiers DGFiP des personnes morales ; leur couverture en Alsace-Moselle ; la règle exacte de normalisation des sections à une lettre et la reconstruction de l'IDU dans les DOM.
- Attributs de la couche `batiments` du cadastre Etalab (téléchargement refusé pendant l'étude).
- Nombre de bâtiments du RNB.
- Champs détaillés de l'API Recherche d'entreprises (erreur 429) et de l'API RNE (erreur 403) ; contenu de l'article A.123-69 du code de commerce.
- Codes précis des catégories juridiques (5499, 5710, 6540…) et noms des variables Sirene (non relus).
- Complétude d'OpenStreetMap pour les parkings de plus de 1 500 m² en France.
- Part des grands parkings, et des grandes toitures au sens strict « société », dont le propriétaire est identifiable : **à mesurer** selon le protocole ci-dessus.
