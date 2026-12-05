# Radianz — Inventaire des sources multi-pays (Europe)

*Recherche documentaire arrêtée au 1er décembre 2026. Toutes les pages citées ont été consultées entre le 1er décembre 2026 et la date indiquée dans la fiche, sauf mention contraire.*

---

## Sommaire

0. Méthode, conventions et limites de la recherche
1. Constats clés
2. La licence ODbL et les lignes directrices de l'OSMF (analyse détaillée)
3. Fiches sources
   - 3.1 Socles cartographiques ouverts : OpenStreetMap, Overture Maps
   - 3.2 Cadres réglementaires : INSPIRE, règlement HVD (UE) 2023/138
   - 3.3 Bâtiments et toitures à l'échelle européenne : JRC DBSM R2025, EUBUCCO, Microsoft Global ML Building Footprints, GHSL / GHS-OBAT
   - 3.4 Occupation du sol, relief, ensoleillement : CORINE Land Cover et CLC+ Backbone, HRL Imperviousness, Urban Atlas, Copernicus DEM, PVGIS, Global Solar Atlas
   - 3.5 Unités administratives et zones réglementaires : Eurostat GISCO, Natura 2000, CDDA
   - 3.6 Réseau électrique : carte ENTSO-E, OpenInfraMap, réseau PyPSA-Eur issu d'OSM, GridKit
   - 3.7 Sociétés : GLEIF (LEI), liste ELF (ISO 20275), OpenCorporates, BRIS
4. Réseau électrique : ce qui est commun, ce qui reste national
5. Synthèse « Socle commun » par entité canonique
6. Annexe : points non vérifiés et accès bloqués

---

## 0. Méthode, conventions et limites de la recherche

- **Sources primaires privilégiées** : sites des producteurs (OSMF, wiki OSM, documentation Overture, JRC, AEE, Eurostat, GLEIF, KvK, BKG, etc.), texte du règlement (UE) 2023/138 tel que publié au JO L 19 du 20.1.2023.
- **« non vérifié »** signale tout point que je n'ai pas pu confirmer sur une source primaire. Aucun chiffre n'a été estimé : les pourcentages calculés (part d'OSM dans Overture) le sont à partir des comptages publiés, la formule est indiquée.
- **Accès qui ont échoué pendant la recherche** (ils limitent certaines fiches, détails en annexe) :
  - `inspire-geoportal.ec.europa.eu` (tableaux de suivi INSPIRE par pays) : hôte non résolu depuis cette session. Il faudrait l'autoriser dans les réglages réseau de la session pour obtenir les indicateurs 2025 par pays.
  - `eur-lex.europa.eu` : pages vides via l'outil de lecture. Le texte du règlement 2023/138 a été lu dans une copie PDF du JO L 19 du 20.1.2023 (hébergée par l'OHI). La référence canonique reste https://eur-lex.europa.eu/eli/reg_impl/2023/138/oj.
  - `e-justice.europa.eu` (BRIS) : erreur 403. `land.copernicus.eu` : erreurs 503 répétées. `taginfo.geofabrik.de` : erreur 503.
  - Le quota de recherches web de la session a été épuisé en fin de travail. Les derniers points (directive (UE) 2024/1711, BRIS, Belgique, Portugal) n'ont donc pas pu être recherchés plus avant.
- **Avertissement juridique** : la partie ODbL est une analyse documentaire des textes et des lignes directrices de l'OSMF. Ce n'est pas un avis juridique. Les qualifications marquées « interprétation » sont à valider par un juriste. Le Licensing Working Group (LWG) de l'OSMF peut aussi être consulté.

---

## 1. Constats clés

1. **L'ODbL contamine presque tous les socles « bâtiments » paneuropéens.** Les thèmes Overture *buildings*, *base*, *transportation* et *divisions* sont sous ODbL. Il en va de même pour le JRC DBSM R2025 (fichier `licenseODbL.txt` dans le répertoire de téléchargement), pour EUBUCCO, pour le réseau électrique PyPSA-Eur issu d'OSM et pour les exports GridKit. Passer par Overture ou par le JRC ne supprime pas la contrainte ODbL.
2. **Un serveur MCP qui renvoie des listes d'objets issus d'OSM ne produit pas des « produced works ».** C'est une extraction répétée et systématique, donc « substantielle ». Si la base interne est une base dérivée (fusion, dédoublonnage, filtrage d'une source par OSM), son usage public déclenche le partage à l'identique (ODbL 4.4) et l'obligation d'offrir la base ou les modifications (4.6). Une architecture « base collective » (couches indépendantes, jointures par référence uniquement) permet de garder propriétaires les attributs non issus d'OSM.
3. **Le JRC publie une couche « toitures » prête à l'emploi pour l'UE-27.** Le DBSM R2025 (décembre 2025, GeoPackage par pays : FR 27 Go, DE 49 Go) donne pour chaque bâtiment `rooftop_pv_potential_MWh_per_y`, `technical_capacity_kWp` et le rendement PVGIS. C'est une base P0, mais sous ODbL.
4. **Le règlement HVD (applicable depuis le 9 juin 2024) impose CC BY 4.0, API et téléchargement en masse** pour les parcelles, bâtiments, adresses, unités administratives et registres de sociétés. Il n'impose **ni les propriétaires des parcelles** (hors périmètre, comme dans INSPIRE) **ni la forme de diffusion réelle**. Exemple : le jeu HVD néerlandais KvK (CC BY 4.0) ne contient ni nom ni adresse de la société, seulement le code postal à deux chiffres, et ne couvre que les BV et NV.
5. **La mise en œuvre HVD reste très inégale.** Pour les sociétés : pas de téléchargement en masse du Registro Mercantil espagnol (demande publique toujours « Asignado » au 19/11/2026), consultation unitaire seulement en Allemagne (§ 9 HGB). Pour les parcelles : ouvertes en Espagne (ATOM, hors Pays basque et Navarre), en Italie (WFS et téléchargement GML en CC BY 4.0 depuis février 2025, hors Trento et Bolzano) et aux Pays-Bas (PDOK). En Allemagne, l'ouverture se fait Land par Land : le jeu national FS-DE du BKG est réservé aux administrations fédérales et n'inclut pas la Bavière.
6. **INSPIRE est un bon vocabulaire, pas un modèle de stockage fiable.** Ses modèles CP, BU, AD, AU, US et LU (HILUCS) couvrent les entités Radianz. En revanche, les licences ne sont pas imposées, la conformité repose sur des auto-déclarations jugées « largement non fiables » par le JRC, et la révision en cours (COM(2025) 985, vote du Parlement le 6/10/2026, position du Conseil attendue) supprime les habilitations sur l'interopérabilité et les services réseau.
7. **Overture : GERS est utile comme pivot, mais instable dans les faits.** Les identifiants changent mensuellement (*places* : 6,55 % en novembre 2026), le thème *base* n'a aucune garantie, et les changements de génération d'identifiants ont produit 100 % de renouvellement (juin 2025, *base* en septembre 2026). Les données ne restent que 60 jours sur S3 et Azure. Le thème *places* (90,3 M de lieux) ne contient aucune donnée OSM (CDLA-Permissive 2.0, Apache 2.0, CC0), mais Overture reconnaît des doublons et un taux élevé de lieux erronés.
8. **Les licences changent et doivent être archivées.** Les empreintes Microsoft sont désormais sous CDLA-Permissive 2.0 selon le dépôt (elles étaient sous ODbL), alors qu'Overture et Planetary Computer indiquent encore l'ODbL. Les limites GISCO (NUTS, LAU) sont soumises à une clause « pas d'usage commercial ». La carte ENTSO-E n'est utilisable que pour un usage personnel non commercial.
9. **Le réseau électrique physique se cartographie à l'échelle européenne via OSM ; les capacités d'accueil restent nationales.** PyPSA-Eur, construit sur OSM (ODbL, 220 à 750 kV), est mieux corrélé à l'inventaire ENTSO-E que la carte ENTSO-E elle-même. Il ne couvre toutefois pas les postes HTB/HTA (postes sources) de la requête de référence. Les capacités d'accueil restent publiées pays par pays, dans des formats hétérogènes (Caparéseau en France, « indicatif et non engageant » ; capaciteitskaart aux Pays-Bas).
10. **Pour la forme juridique, GLEIF fournit le pivot multi-pays mais pas la couverture.** La liste ELF (ISO 20275, plus de 3 600 formes juridiques dans plus de 200 juridictions, v1.6 de février 2026) et les données LEI (CC0) permettent d'harmoniser « société » entre pays. Le LEI ne couvre que les entités qui en demandent un. OpenCorporates (ODbL, contrat obligatoire pour les utilisateurs commerciaux) n'est pas une alternative viable.

---

## 2. La licence ODbL et les lignes directrices de l'OSMF

### 2.1 Les notions du texte (ODbL 1.0)

Source : https://opendatacommons.org/licenses/odbl/1-0/

| Notion | Définition (extraits du texte) | Ce que ça implique |
|---|---|---|
| **Database** | « A collection of material (the Contents) arranged in a systematic or methodical way and individually accessible… » | Une table PostGIS ou un jeu GeoParquet est une base. |
| **Derivative Database** | « a database based upon the Database, and includes any translation, adaptation, arrangement, modification… » | Toute base qui modifie, enrichit ou corrige OSM, ou qui le **fusionne** avec d'autres données. |
| **Collective Database** | « this Database in unmodified form as part of a collection of independent databases… » | Plusieurs bases indépendantes assemblées. Le partage à l'identique ne vise que la partie OSM (4.5a). |
| **Produced Work** | « a work (such as an image, audiovisual material, text, or sounds) resulting from using the whole or a Substantial part of the Contents (via a search or other query)… » | Carte, image, texte. N'est pas lui-même soumis au partage à l'identique (4.5b). |
| **Substantial** | « substantial in terms of quantity or quality or a combination of both » | Des extractions répétées et systématiques de parties non substantielles peuvent devenir substantielles. |
| **Extraction / Re-utilisation** | transfert, permanent ou temporaire, de tout ou partie substantielle du contenu ; mise à disposition du public, y compris par transmission en ligne | Une API ou un MCP qui renvoie des données constitue une « re-utilisation ». |
| **Publicly** | à des personnes autres que vous ou que les entités que vous contrôlez (plus de 50 % du capital, ou pouvoir de direction) | Servir des clients externes, c'est un usage public. L'usage interne n'en est pas un. |

Clauses déterminantes :
- **4.2 (avis)** : diffuser publiquement la base, une base dérivée ou une base collective impose d'inclure la licence (ou son URI) et de conserver les mentions.
- **4.3 (Produced Work)** : l'usage public d'un produced work impose un avis indiquant que le contenu vient de la base et qu'il est disponible sous ODbL.
- **4.4 (partage à l'identique)** :
  - (a) toute base dérivée utilisée publiquement doit être sous ODbL (ou une licence compatible) ;
  - (b) extraire tout ou partie substantielle vers une nouvelle base crée une base dérivée ;
  - (c) **une base dérivée est réputée utilisée publiquement si un produced work qui en est issu l'est** ;
  - (d) on ne peut pas ajouter à une base dérivée des contenus sous licence incompatible.
- **4.5 (limites)** : (a) une base collective n'a pas à être entièrement sous ODbL ; (b) créer un produced work ne crée pas, en soi, une base dérivée.
- **4.6 (accès)** : en cas d'usage public d'une base dérivée, ou d'un produced work issu d'une base dérivée, il faut offrir une copie lisible par machine de toute la base dérivée, ou un fichier des modifications (ou la méthode). L'offre est gratuite si la diffusion se fait par Internet.
- **4.7** : (a) pas de conditions ni de mesures techniques qui restreignent les droits ODbL ; (b) mesures techniques admises seulement si une copie non restreinte est offerte en parallèle ; (c) **l'hébergement derrière une authentification ou un mot de passe est permis**, sans restreindre les droits.

### 2.2 Les lignes directrices de l'OSMF (statut et contenu)

Index : https://osmfoundation.org/wiki/Licence/Community_Guidelines (dernière modification 21/11/2022 ; l'index présente toutes les lignes directrices comme « endorsed by the OSMF board »).

| Ligne directrice | Statut | Règle essentielle | Portée pour Radianz |
|---|---|---|---|
| **Substantial** | Approuvée le 06/06/2014 | Moins de 100 objets (« features ») : non substantiel si l'extraction est ponctuelle. 100 objets ou plus : non substantiel seulement si l'extraction est non systématique et fondée sur vos propres critères qualitatifs. Prendre « tous les X d'une zone » est systématique. Les petites extractions répétées comptent comme une seule grande. Une zone de 1 000 habitants au plus est non substantielle. | Une requête « toutes les toitures et tous les parkings d'Occitanie » est substantielle par construction. La répétition de requêtes par des agents se cumule. |
| **Horizontal Map Layers** | Approuvée le 06/06/2014 | Par **type d'objet** : si toutes les données d'un type viennent de sources non OSM, pas de partage à l'identique pour ce type. Si OSM et une autre source couvrent le même type, partage à l'identique, même en couches séparées. Exemple qui impose le partage : une couche « cimetières non trouvés dans OSM ». | Une couche « installations PV » qui fusionne OSM et un registre national devient ODbL dans son ensemble. |
| **Regional Cuts** | Approuvée le 06/06/2014 | Pour les cartes 2D sur de très grandes zones : on peut utiliser OSM dans une région (au moins un pays, sans trou, frontière nette) et d'autres sources ailleurs. | Ne vaut que pour les **cartes**. Le principe est repris pour les bases dans la Collective Database Guideline. |
| **Produced Work** | Approuvée le 06/06/2014 | Test d'**intention** : un résultat publié « destiné à l'extraction des données d'origine » est une base, pas un produced work. Exemples de produced works : PNG, JPG, PDF, SVG, carte imprimée. Les dumps sont des bases. | Une réponse API ou MCP structurée (JSON avec géométries et attributs) est destinée à l'extraction, donc c'est **une base**. Un rapport PDF ou une image de carte reste un produced work. |
| **Collective Database** | Approuvée le 17/06/2016 | Les données OSM et non OSM sont indépendantes **si, pour un type de données, tout est OSM ou tout est non OSM dans une même découpe régionale**. Cas collectifs : bases sans référence mutuelle ; type remplacé entièrement par une source non OSM ; ajout d'un nouveau type sans donnée OSM ; **ajout d'une propriété à un objet OSM à partir d'une base non OSM, si cette propriété ne contient aucune donnée OSM** (ou que de l'OSM). Une « référence » peut être une clé de jointure, y compris technique. Exemple non soumis : téléphones de restaurants rattachés aux restaurants OSM par référence. Exemple soumis : liste propriétaire de restaurants fusionnée avec OSM et dédoublonnée. | Rattacher à un parking OSM le SIREN du propriétaire issu du cadastre, **par référence**, reste collectif (*interprétation*). Fusionner ou dédoublonner OSM avec une autre source pour un même type rend l'ensemble dérivé. |
| **Geocoding** | Approuvée le 24/08/2017 | Les résultats individuels d'un géocodeur public sont des extraits non substantiels. Les coordonnées ajoutées à des données tierces ne rendent pas ces données ODbL, sauf agrégation en copie substantielle d'OSM ou reconstitution systématique. Le géocodeur et l'application doivent créditer OSM. | Géocoder les adresses avec Nominatim ou un équivalent n'est pas un problème. Constituer une base générale d'adresses à partir d'OSM en est un. |
| **Trivial Transformations** | **Statut incohérent** : l'index la présente comme approuvée, la page elle-même indique « at the proposal stage » | Chargement en base, conversion de format, reprojection, filtrage, généralisation et calculs géométriques ou de graphe utilisant **uniquement** OSM sont triviaux. Ajouter ou corriger des données, ou mobiliser une autre source, ne l'est jamais. | Calculer la surface d'un parking OSM ou la distance entre un parking OSM et un poste OSM est trivial. Croiser un parking OSM avec le cadastre ne l'est pas. |
| **Attribution Guidelines** | Adoptées le 25/06/2021 | Crédit « OpenStreetMap » avec lien vers openstreetmap.org/copyright. Pour une base : attribution et texte ou lien ODbL dans un fichier README ou dans les métadonnées. Géocodeurs et routeurs doivent créditer OSM. **Apprentissage automatique** : attribution dans la documentation du modèle ; un jeu d'entraînement substantiel est une base dérivée ; les **prédictions ne sont pas couvertes** par l'ODbL, sauf si le modèle reproduit des parties substantielles d'OSM. | Mettre la mention ODbL dans les métadonnées de chaque réponse MCP. Utiliser OSM comme étiquettes d'entraînement est une voie licite pour produire des couches non ODbL. |

URLs :
- Substantial : https://osmfoundation.org/wiki/Licence/Community_Guidelines/Substantial_-_Guideline
- Horizontal Map Layers : https://osmfoundation.org/wiki/Licence/Community_Guidelines/Horizontal_Map_Layers_-_Guideline
- Regional Cuts : https://osmfoundation.org/wiki/Licence/Community_Guidelines/Regional_Cuts_-_Guideline
- Produced Work : https://osmfoundation.org/wiki/Licence/Community_Guidelines/Produced_Work_-_Guideline
- Collective Database : https://osmfoundation.org/wiki/Licence/Community_Guidelines/Collective_Database_Guideline_Guideline
- Geocoding : https://osmfoundation.org/wiki/Licence/Community_Guidelines/Geocoding_-_Guideline
- Trivial Transformations : https://osmfoundation.org/wiki/Licence/Community_Guidelines/Trivial_Transformations_-_Guideline
- Attribution : https://osmfoundation.org/wiki/Licence/Attribution_Guidelines
- FAQ juridique OSMF : https://osmfoundation.org/wiki/Licence/Licence_and_Legal_FAQ. On y lit que l'usage interne (« within your school, organisation or company ») n'est pas un usage public. La FAQ ne traite pas explicitement des API de requête.

### 2.3 Ce qui déclenche (ou non) le partage à l'identique

**Déclenche le partage à l'identique** : réunir deux conditions, une base **dérivée** (OSM modifié, corrigé, enrichi, fusionné ou dédoublonné avec d'autres sources, ou utilisé pour sélectionner les compléments d'une autre source) **et** son **usage public**, direct ou via un produced work (4.4c). Conséquences : licence ODbL pour la base dérivée, offre de la base ou des modifications (4.6), avis (4.2).

**Ne déclenche pas** :
- l'usage interne ;
- un extrait non substantiel ;
- une base collective (seule la partie OSM et ses dérivés restent sous ODbL) ;
- un produced work tiré d'OSM **non modifié** (seul l'avis 4.3 est requis) ;
- les résultats individuels de géocodage ;
- les prédictions d'un modèle entraîné sur OSM.

**Opérations typiques de Radianz** (qualification d'après les lignes directrices ; *interprétation à valider*) :

| Opération | Qualification probable | Effet |
|---|---|---|
| Importer OSM, reprojeter, filtrer `amenity=parking` + `parking=surface` | Transformation triviale | Les données restent sous ODbL, sans obligation d'ajout |
| Surface d'un parking OSM, distance entre un parking OSM et un `power=substation` OSM | Calcul géométrique sur OSM seul | Le résultat est OSM-dérivé, donc ODbL |
| Ajouter à un parking OSM le SIREN du propriétaire (cadastre), par une clé de référence | Collective Database : propriété ajoutée sans donnée OSM | Le SIREN reste hors ODbL ; la géométrie du parking reste ODbL |
| Ajouter à un poste OSM la capacité d'accueil publiée par le gestionnaire (correspondance par nom ou code) | Idem (ajout de propriété par référence) | La capacité reste hors ODbL |
| Fusionner les panneaux OSM avec un registre national et dédoublonner | Même type d'objet issu de deux sources | Toute la couche « Installation de production » devient dérivée, donc ODbL, **y compris les données du registre** |
| Bâtiments non OSM (cadastre ou DBSM) filtrés « sans panneau selon OSM » | Propriété `a_des_panneaux` calculée entièrement à partir d'OSM | Cette propriété est OSM-dérivée (ODbL) ; les bâtiments restent indépendants. La table « id bâtiment → indicateur » est à publier sous ODbL en cas d'usage public |
| Couche « parkings détectés absents d'OSM » | Complément d'OSM pour le même type (cas des cimetières) | Partage à l'identique obligatoire |
| Corriger des polygones OSM à partir d'orthophotos | Correction, donc base dérivée | Partager, et idéalement contribuer à OSM |
| Renvoyer par MCP la liste des parkings de plus de 1 500 m² en Occitanie (géométrie et attributs) | Extraction systématique, donc substantielle, d'une base dérivée | ODbL sur la partie OSM-dérivée, avis 4.2, offre 4.6 |
| Afficher une carte raster ou un PDF de synthèse | Produced work | Avis 4.3. Si la carte est tirée d'une base dérivée, 4.4(c) et 4.6 s'appliquent à cette base |

### 2.4 Conséquences pour un produit qui vend des résultats de requêtes par API ou MCP

1. **Vendre l'accès est permis.** L'ODbL n'interdit ni la vente ni l'authentification (4.7c). En revanche, les conditions d'utilisation ne peuvent pas interdire aux clients de redistribuer la **partie ODbL** des réponses (4.7a). Toute exclusivité commerciale doit donc porter sur les données non OSM, le calcul, la fraîcheur, le niveau de service et la qualification.
2. **Les réponses MCP ne sont pas des produced works.** Elles sont structurées et destinées à l'exploitation par des agents (test d'intention). Les agents interrogent en masse, donc les extractions sont systématiques et cumulées : il faut raisonner en « base utilisée publiquement ».
3. **L'avis doit accompagner chaque réponse.** Prévoir un champ `attribution`/`license` dans les métadonnées des réponses MCP et dans la description du serveur : « © OpenStreetMap contributors, ODbL 1.0 », lien vers https://www.openstreetmap.org/copyright, plus les autres sources. L'OSMF préfère n'attribuer que les objets réellement issus d'OSM.
4. **L'offre 4.6 doit être opérationnelle** pour toute base dérivée : dump téléchargeable gratuit ou fichier des modifications, ou description de la méthode (scripts).
5. **Compatibilité des intrants.** On ne peut pas verser dans une base dérivée ODbL des données sous licence incompatible (4.4d). Sont à exclure ou à isoler : CC BY-NC (sous-ensemble Abruzzes d'EUBUCCO), clauses « non commercial » (GISCO, site ENTSO-E), ShareAlike d'une autre licence (Prague dans EUBUCCO en CC BY-SA 2.0 ; cartes Solargis en CC BY-SA 4.0). La compatibilité de CC BY 4.0, de la Licence Ouverte 2.0 et de CDLA-Permissive 2.0 avec une redistribution sous ODbL est **à valider juridiquement (non vérifié)**.
6. **Utiliser Overture ne lève pas l'ODbL** pour les thèmes *buildings*, *transportation*, *base* et *divisions*. Overture applique d'ailleurs lui-même la séparation : thèmes ODbL d'un côté, thème *places* sans OSM de l'autre.

### 2.5 Architectures conformes

| Architecture | Principe | Avantages | Coûts et risques |
|---|---|---|---|
| **A. Socle non ODbL, couche OSM séparée et publiée** (recommandée) | Entités cœur (Parcelle, Bâtiment, Adresse, Organisation, Zones, Occupation du sol, Ensoleillement) issues de sources CC BY, CC0, Licence Ouverte ou CDLA (HVD nationaux, JRC CC BY, Microsoft CDLA-P 2.0, Overture *places*). OSM seulement pour les types sans alternative (Parking, Poste, Ligne, panneaux observés), dans une **base « Radianz-OSM » publiée sous ODbL** (dump et diffs). Jointures **par référence** uniquement, sans fusion de types | Les attributs à forte valeur (propriétaire, capacité, score) restent propriétaires. Conforme à la Collective Database Guideline | Discipline de lignage stricte (licence par champ). Interdiction de dédoublonner OSM avec d'autres sources pour un même type. Indicateurs calculés depuis OSM à publier |
| **B. Tout ODbL assumé** | La base analytique entière est dérivée, publiée sous ODbL, et monétisée par le service (API, MCP, SLA, calcul, fraîcheur) | Simplicité juridique, pas de risque de requalification | Concurrents et clients peuvent reprendre la base. Tous les intrants doivent être compatibles |
| **C. OSM comme signal d'apprentissage** | Entraîner des détecteurs (parkings, panneaux) sur des orthophotos ouvertes (HVD « orthoimagery ») avec OSM comme étiquettes. Seules les **prédictions** sont servies | Selon les Attribution Guidelines, les prédictions ne relèvent pas de l'ODbL. Permet de remplacer à terme la couche OSM | Coût ML. Le jeu d'entraînement, s'il est diffusé, est une base dérivée. Risque si le modèle « reproduit » OSM. Attribution dans la documentation du modèle |
| **D. Découpe régionale** | Par pays et par type, soit tout OSM, soit tout non OSM (Collective Database Guideline) | Permet d'utiliser une source nationale propriétaire dans un pays et OSM ailleurs | Pas de mélange possible au sein d'un pays pour un même type. La découpe minimale est le pays (Regional Cuts) |
| **E. Produced works uniquement** | Ne diffuser que des cartes, rapports ou scores agrégés | Avis 4.3 seulement, à condition qu'il n'y ait **pas** de base dérivée en amont | Incompatible avec un MCP qui renvoie des listes de sites. 4.4(c) s'applique si la base source est dérivée |

**Recommandation** : architecture A dès le départ, préparée pour basculer progressivement vers C sur Parking et Installation de production. Concrètement :
- un champ `source`/`license` par attribut ;
- un graphe de licences calculé à chaque réponse ;
- une publication mensuelle de la base Radianz-OSM ;
- une revue juridique avant la mise en production.

---

## 3. Fiches sources

### 3.1 Socles cartographiques ouverts

### OpenStreetMap (`osm`)
- **Producteur** : contributeurs OpenStreetMap ; base opérée par l'OpenStreetMap Foundation (OSMF).
- **Couverture** : mondiale, Europe entière ; complétude très hétérogène selon les pays et les thèmes.
- **Contenu utile** (étiquettes, d'après le wiki OSM) :
  - **Parkings** : `amenity=parking` avec `parking=surface` (valeur supposée si `parking=*` est absent), `multi-storey`, `underground`, `rooftop`, `carports`, `lane`, `street_side`… ; `capacity`, `access`, `operator`, `operator:type` (`government`/`private`), `fee`. À tracer en surface ; « never use both a node and an area for the same facility ».
  - **Solaire en toiture** : `power=generator` + `generator:source=solar` + `generator:method=photovoltaic` + `generator:type=solar_photovoltaic_panel` + `generator:output:electricity` + `location=roof` (`generator:place=roof` existe, « less established »). Valeur suggérée pour les petites installations : `generator:output:electricity=small_installation`.
  - **Centrales solaires** : `power=plant` + `plant:source=solar` + `plant:method=photovoltaic` + `plant:output:electricity` (avec unité, par exemple `24 MW`). `ref:EU:ENTSOE_EIC` pour les grandes installations européennes.
  - **Réseau** :
    - `power=substation` avec `substation=transmission|distribution|minor_distribution|converter…`, `voltage` (liste décroissante, par exemple `400000;225000;63000`), `operator`, `owner`, `ref`, `name`, `location` ;
    - `power=line` (pylônes ; toujours `line` au-delà de 150 kV), `power=minor_line` (poteaux), `power=cable` (souterrain), avec `voltage`, `cables`, `circuits`, `operator` ;
    - `power=transformer` (point ; `voltage:primary`, `voltage:secondary`, `rating`).
  - **Occupation du sol** : `landuse=industrial|commercial|retail|garages|brownfield|landfill|quarry|farmyard`.
  - **Opérateur** : `operator=*` (« An operator isn't necessarily the owner ») et `owner=*`, avec `operator:wikidata`. OSM n'est pas une source de propriété.
  - **Bâtiments** : `building=*`. Attributs de hauteur et de niveaux très peu renseignés (voir Limites).
- **Entités alimentées** : Parking (P0), Installation de production (panneaux observés, P0), Poste électrique, Ligne électrique, Bâtiment et Toiture (partiel), Occupation du sol, Point d'intérêt.
- **Géométrie** : nœuds, chemins, relations (multipolygones) en WGS84. Parkings et postes surtout en surfaces, lignes en chemins.
- **Clés de jointure** : type et identifiant numérique de l'objet (node, way, relation) ; `ref`, `ref:EU:ENTSOE_EIC`, `operator:wikidata`. Pas d'engagement de stabilité comparable à GERS (non vérifié sur une source OSMF).
- **Mise à jour** :
  - modifications en continu ;
  - fichier planet hebdomadaire (derniers fichiers datés du 26/11/2026) ;
  - diffs de réplication `minute/`, `hour/`, `day/` mis à jour le 01/12/2026 ;
  - extraits Geofabrik quotidiens (vers 21 h CET), avec fichiers `.osc.gz` par région.
- **Accès et format** :
  - planet : PBF 89 Go, XML bz2 168 Go, historique complet, changesets ;
  - Geofabrik : Europe 33,2 Go (`.osm.pbf`), France 4,8 Go, Allemagne 4,6 Go, Italie 2,1 Go, Espagne 1,4 Go, Pays-Bas 1,3 Go, Belgique 668 Mo, Portugal 410 Mo. Les fichiers publics n'ont plus les métadonnées d'utilisateur depuis le 3 mai 2018 ;
  - Overpass pour les petits extraits.
- **Licence** : **ODbL 1.0** (fichiers publiés après le 12 septembre 2012 ; CC BY-SA 2.0 avant). Attribution selon les Attribution Guidelines (2021). Partage à l'identique des bases dérivées utilisées publiquement (voir section 2).
- **Limites connues** :
  - Je n'ai trouvé **aucune étude publiée sur la complétude des parkings OSM à l'échelle européenne**.
  - Pour le photovoltaïque, l'étude britannique de référence (Stowell et al., *Scientific Data*, 13/11/2020) compte 264 641 installations OSM, soit environ 86 % de la capacité estimée (données à septembre 2020). Elle signale une forte dépendance à quelques contributeurs : environ 95 % des installations viennent des 11 plus actifs sur 343. Plus de 200 000 petites installations sont saisies en points, avec 3 kW par défaut.
  - Un exposé SotM 2024 (Belgique, Irlande) ne publie pas de taux de complétude pour le solaire dans son résumé.
  - Hauteur des bâtiments renseignée à **moins de 2 %** dans la plupart des pays de l'UE (Italie environ 9 %, Estonie environ 4 %, Espagne environ 2 %) et nombre d'étages sous 10 % dans la plupart des pays (JRC, *IJGI* 15(6) 252, 04/06/2026).
  - Comptages mondiaux taginfo au 01/12/2026 (pas de ventilation européenne vérifiée, le taginfo Geofabrik étant indisponible) : `amenity=parking` 6 984 606 objets, `generator:source=solar` 6 326 257, `power=substation` 898 577.
- **Priorité** : **P0**. C'est la seule source multi-pays pour les parkings, les panneaux observés et les postes électriques. Sa licence structure toute l'architecture.
- **Références** :
  - https://wiki.openstreetmap.org/wiki/Tag:amenity=parking
  - https://wiki.openstreetmap.org/wiki/Tag:generator:source=solar
  - https://wiki.openstreetmap.org/wiki/Tag:power=plant
  - https://wiki.openstreetmap.org/wiki/Tag:power=substation
  - https://wiki.openstreetmap.org/wiki/Tag:power=line
  - https://wiki.openstreetmap.org/wiki/Tag:power=transformer
  - https://wiki.openstreetmap.org/wiki/Key:landuse
  - https://wiki.openstreetmap.org/wiki/Key:operator
  - https://planet.openstreetmap.org/ et https://planet.openstreetmap.org/replication/
  - https://download.geofabrik.de/europe.html et https://download.geofabrik.de/technical.html
  - https://taginfo.openstreetmap.org/api/4/tag/stats?key=amenity&value=parking
  - https://pmc.ncbi.nlm.nih.gov/articles/PMC7666217/
  - https://2024.stateofthemap.org/sessions/MKPJFW/
  - https://www.mdpi.com/2220-9964/15/6/252
- **Confiance** : élevée sur les étiquettes, l'accès et la licence ; faible sur la complétude européenne (pas d'étude dédiée).

### Overture Maps Foundation (`overture`)
- **Producteur** : Overture Maps Foundation (projet de la Linux Foundation).
- **Couverture** : mondiale. En Europe :
  - *addresses* (alpha) : 41 pays au total, dont AT, BE, CH, CZ, DE, DK, EE, ES, FI, FR, HR, IT, LT, LU, LV, NL, NO, PL, PT, SI, SK… ; l'Allemagne n'est couverte que partiellement ;
  - *places* : extension de BrightQuery à l'Allemagne, l'Italie et le Danemark (septembre 2026), puis à l'Europe de l'Ouest (octobre 2026).
- **Contenu utile** (schéma v2.0.0) :

| Thème | Types | Contenu clé | Licence du thème | Part d'OSM (release 2026-11-18.0) |
|---|---|---|---|---|
| addresses (alpha) | `address` | `number`, `street`, `unit`, `postcode`, `address_levels`, `country`, `sources[]` (`provider`, `resource`, `version` depuis v2.0.0) | licences par source (CC BY 4.0, CC0, Etalab 2.0 pour la France, DL-DE…) | aucune mention d'OSM ; plus de 175 sources (OpenAddresses, AddressForAll…) |
| base | `infrastructure`, `land`, `land_use`, `land_cover`, `water`, `bathymetry` | infrastructures, usages et couverture du sol, eau | **ODbL** | majoritaire (part exacte non vérifiée) ; `land_cover` issu d'ESA WorldCover, bathymétrie d'ETOPO et GLOBathy |
| buildings | `building`, `building_part` | `height`, `num_floors`, `num_floors_underground`, `min_height`, `roof_shape`, `roof_height`, `roof_direction`, `roof_orientation`, `roof_material`, `subtype`, `class`, `has_parts`, `is_underground` | **ODbL** | OSM 711 692 283 sur 2 544 125 628, soit **environ 28 %**. Google 35,3 %, Microsoft 27,1 %, Zenodo (Asie de l'Est) 8,3 %, Esri 0,8 %, IGN Espagne 0,5 %. OSM est prioritaire dans la conflation ; `building_part` vient uniquement d'OSM |
| divisions | `division`, `division_area`, `division_boundary` | limites administratives | **ODbL** | OSM avec geoBoundaries, Esri, LINZ (part exacte non vérifiée) |
| places | `place` | `names`, `taxonomy` (`primary`, `hierarchy`, `alternates`, environ 2 300 catégories), `basic_category` (environ 280), `confidence` (0 à 1), `operating_status`, `addresses`, `phones` | licences par source : **CDLA-Permissive 2.0** (Meta, Microsoft, BrightQuery, PinMeTo…), **Apache 2.0** (Foursquare), **CC0** (AllThePlaces) | **0 %** (« The theme does not include OpenStreetMap data ») |
| transportation | `segment`, `connector` | réseau routier, ferré et fluvial | **ODbL** | 769 107 174 objets sur 780 528 949, soit **98,5 %** des objets (97,9 % des kilomètres) ; le reste vient de TomTom |

- **Bases du schéma** :
  - `id` : identifiant GERS, un UUID aléatoire de 128 bits sans sémantique ;
  - `sources[]` : provenance par objet (jeu de données, `record_id`, `update_time`, `license`) ;
  - `confidence` (*places*) : probabilité d'existence, « not calibrated to be strictly comparable across providers » ;
  - taxonomie : `categories` a été **supprimé** en septembre 2026 (v2.0.0) au profit de `taxonomy` et de `basic_category`.
- **Entités alimentées** : Bâtiment et Toiture (empreintes, P0 en complément), Point d'intérêt et Établissement (*places*, proxy), Adresse, Unité administrative, Occupation du sol.
- **Géométrie** : GeoParquet (WKB) en WGS84 ; points (*places*, *addresses*), polygones (*buildings*, *divisions*, *base*), lignes (*transportation*).
- **Clés de jointure** :
  - **GERS ID** : le registre couvre `building`, `division`, `division_area`, `division_boundary`, `place`, `segment` et `connector`. Le thème *base* et `building_part` n'ont « aucun engagement de stabilité ». Les adresses sont exclues tant que le thème n'est pas en disponibilité générale.
  - **Fichiers « bridge »** (`id`, `record_id`, `dataset`, `provider`…) : relient les GERS aux identifiants sources (OSM, Meta, Microsoft, Esri). Exclus : Microsoft ML, Google, TomTom…
  - Les anciens identifiants hexadécimaux (antérieurs à la release `2025-06-25.0`) « will not resolve against current data ».
- **Stabilité des GERS d'une version à l'autre** :
  - un bâtiment est rapproché par IoU > 0,5 : un bâtiment de la taille d'une maison déplacé de 10 m change d'identifiant ;
  - en cas de scission ou de fusion, l'ancien identifiant disparaît **sans table de correspondance** (la traçabilité a été « parked » en février 2025) ;
  - taux de renouvellement publiés : *places* 6,55 % (+3 835 684, −1 958 051) en novembre 2026 ; *addresses* 0,99 % ; *transportation* 0,71 à 0,80 % ; *divisions* 0,38 à 1,29 % (septembre 2026) ;
  - *base* : 100 % en septembre 2026 (changement de génération des UUID) ;
  - bascule de juin 2025 : 100 % « by design », avec une table de correspondance publiée une seule fois.
- **Mise à jour** : release mensuelle depuis octobre 2023. Dernière : **`2026-11-18.0`** (schéma v2.0.0). Prochaine : `2026-12-16.0`, réservée aux changements cassants trimestriels. **Seules les deux dernières releases restent sur S3 et Azure (60 jours)** ; changelogs et fichiers bridge restent publics.
- **Accès et format** :
  - GeoParquet partitionné en mode Hive : `s3://overturemaps-us-west-2/release/<release>/theme=<thème>/type=<type>/` ;
  - bridge files sur S3 et Azure (`https://overturemapswestus2.blob.core.windows.net/bridgefiles/<release>`). Le chemin Azure des releases n'a pas été vérifié ;
  - catalogue STAC `https://stac.overturemaps.org/catalog.json`, fichier `latest.ddb` (DuckDB), CLI Python `overturemaps download --bbox` ;
  - miroirs : BigQuery, Databricks, Fused, Snowflake, Wherobots ;
  - DuckDB : `read_parquet(... , hive_partitioning=1)` avec filtre sur `bbox.xmin/ymin`.
  - Volume total d'une release : non vérifié.
- **Licence** : voir le tableau. Crédit OSM : « © OpenStreetMap contributors, Overture Maps Foundation ». Les sources de *places* et *addresses* imposent leurs propres attributions.
- **Limites connues** :
  - Hauteurs en Europe : « very low values for most of the countries ». `num_floors` sous 10 % dans la plupart des pays ; OSM y fait généralement mieux qu'Overture (JRC 2026).
  - *Places* : « known to contain duplicates, a high junk rate, and low property completeness » ; statistiques par pays « in progress ».
  - Les identifiants d'adresse changent à chaque modification ; pas d'attributs fusionnés entre sources pour les adresses.
  - Les règles d'exclusion ML des bâtiments peuvent supprimer des structures ressemblant à « car ports, solar panels ».
- **Priorité** : **P0** pour *buildings* (complément d'empreintes) et pour GERS comme identifiant pivot facultatif ; **P1** pour *places*, *addresses* et *divisions*.
- **Références** :
  - https://docs.overturemaps.org/attribution/
  - https://docs.overturemaps.org/release-calendar/
  - https://docs.overturemaps.org/blog/2026/11/18/release-notes/
  - https://docs.overturemaps.org/blog/2026/09/23/release-notes/
  - https://docs.overturemaps.org/gers/
  - https://docs.overturemaps.org/gers/stability/
  - https://docs.overturemaps.org/gers/bridge-files/
  - https://docs.overturemaps.org/getting-data/
  - https://docs.overturemaps.org/guides/places/
  - https://docs.overturemaps.org/guides/buildings/
  - https://docs.overturemaps.org/guides/addresses/
  - https://docs.overturemaps.org/schema/reference/buildings/building/
  - https://www.mdpi.com/2220-9964/15/6/252
- **Confiance** : élevée (documentation officielle datée de novembre 2026).

### 3.2 Cadres réglementaires

### INSPIRE — directive 2007/2/CE (`inspire`)
- **Producteur** : autorités publiques des États membres, chacune sur ses données ; coordination par la Commission (DG ENV) et le JRC.
- **Couverture** : UE (et pays EEE). Disponibilité réelle très inégale selon les pays et les thèmes.
- **Contenu utile** (thèmes et modèles utiles à Radianz) :

| Thème (annexe) | Objets et attributs clés | Intérêt Radianz |
|---|---|---|
| Cadastral Parcels, CP (I) | `CadastralParcel` : `inspireId` (1), `nationalCadastralReference` (1, « Must ensure the link to the national cadastral register »), `label` (1), `geometry` (1), `areaValue` (0..1, voidable), `referencePoint`, `validFrom`/`validTo`, `beginLifespanVersion`. Autres objets : `BasicPropertyUnit`, `CadastralZoning`, `CadastralBoundary`. **« Rights and owners are out of the INSPIRE scope »** | Parcelle (géométrie, identifiant national) ; pas de propriétaire |
| Buildings, BU (III) | `inspireId`, `conditionOfConstruction`, `dateOfConstruction`, `heightAboveGround`, `elevation`, `externalReference`, `currentUse`, `buildingNature`, `numberOfFloorsAboveGround`, `numberOfDwellings`, `numberOfBuildingUnits`. Profils 2D, 3D et étendus | Bâtiment, usage, étages |
| Addresses, AD (I) | adresses (structure locator et composants ; détail non relu ici) | Adresse |
| Administrative Units, AU (I) | unités administratives et codes nationaux (détail non relu ici) | Unité administrative |
| Utility and Governmental Services, US (III) | réseau électrique : `ElectricityCable` (`operatingVoltage`, `nominalVoltage`), liste de codes `ElectricityAppurtenanceTypeValue` (équipements). **Aucun attribut de capacité d'accueil** | Ligne et poste (rarement publiés, non vérifié) |
| Production and Industrial Facilities, PF (III) | installations de production (détail non relu) | Installation de production |
| Energy Resources, ER (III) | ressources énergétiques (détail non relu) | Ensoleillement (marginal) |
| Protected Sites, PS (I) | sites protégés (détail non relu) | Zone réglementaire |
| Land Use, LU (III) | nomenclature **HILUCS**, multi-niveaux et obligatoire « at the most appropriate level » ; 6 classes de premier niveau (1 à 6) ; `2_4` = production d'énergie (correspond au NACE D35) ; `4_3` = infrastructures techniques ; `4_3_1` correspond par exemple aux postes de transformation (« Umspannstation ») | Occupation du sol, usage des terrains |
| Natural Risk Zones, NZ (III) | zones de risque (détail non relu) | Zone réglementaire |

- **Notions clés du modèle** :
  - `inspireId` est un identifiant externe composé d'un `namespace` et d'un `localId` (et d'un `versionId` facultatif). C'est l'identifiant de l'objet, pas celui du phénomène réel.
  - Identifiants thématiques : `nationalCadastralReference`.
  - Attributs « voidable » (absents mais déclarés) et attributs de cycle de vie (`beginLifespanVersion`/`endLifespanVersion`).
  - Les listes de codes sont désormais servies par EU Vocabularies (op.europa.eu, version 20260826-0 pour HILUCS et pour le thème US).
- **Entités alimentées** : Parcelle, Bâtiment, Adresse, Unité administrative, Ligne et Poste (théorique), Installation de production, Zone réglementaire, Occupation du sol, Altimétrie, Imagerie (orthoimagerie).
- **Géométrie** : selon le thème (surfaces pour CP et BU, points pour AD, lignes pour US). Encodage GML par défaut ; GeoJSON et GeoPackage admis comme alternatives (JRC 2025).
- **Clés de jointure** : `inspireId` ; codes nationaux (`nationalCadastralReference`) ; références externes (`externalReference` pour BU).
- **Mise à jour** : variable selon le producteur. Le suivi annuel moissonne les métadonnées au 15 décembre.
- **Accès et format** : services de consultation et de téléchargement (WMS, WFS, ATOM, OGC API Features). Plus de 100 000 jeux référencés en juin 2025 (JRC). Les tableaux de suivi par pays sont sur `inspire-geoportal.ec.europa.eu/mr/mr2025...`, **inaccessibles depuis cette session**.
- **Disponibilité réelle des téléchargements dans les 7 pays** (thèmes Parcelles, Bâtiments, Adresses) :

| Pays | Ce qui a été vérifié | Licence | Confiance |
|---|---|---|---|
| France | Plan cadastral informatisé (DGFiP) en téléchargement (EDIGÉO, DXF ; millésime du 01/09/2026 ; 34 700 communes sur un peu plus de 35 000, Strasbourg et alentours hors PCI). Services INSPIRE IGN et Géoplateforme : non vérifiés ici | la page cadastre.data.gouv.fr ne mentionne pas de licence (non vérifié ici) | moyenne |
| Espagne | Catastro : services INSPIRE WMS, WFS (à jour en continu, pas fait pour la masse) et **ATOM (téléchargement par commune)** pour CP, BU et AD, mis à jour deux fois par an. **Hors Pays basque et Navarre** (services des diputaciones forales, par exemple Álava en CC BY 4.0) | CC BY 4.0 indiquée dans une fiche du géoportail INSPIRE (vue via un moteur de recherche, non relue directement) | moyenne |
| Italie | Agenzia delle Entrate : **WFS** des parcelles (à jour en continu) et **téléchargement en masse GML** (semestriel) par commune, région ou pays, **hors provinces autonomes de Trento et Bolzano** ; adresses ANNCSU mensuelles. Annonce du 26/02/2025 | **CC BY 4.0** (source : presse spécialisée relayant l'annonce de l'Agence) | moyenne |
| Allemagne | Parcelles ouvertes **Land par Land** (ALKIS ; dl-de/by-2.0 à Berlin, Brandebourg, Saxe, Thuringe ; dl-de/zero en Hesse selon une fiche INSPIRE). Le jeu national **FS-DE** du BKG (≈ 53,8 M de parcelles, source 06/2026, SHP/GDB/GPKG, ≈ 32 Go en GPKG) existe, mais **hors Bavière** et **réservé aux administrations fédérales** (V GeoBund). Bavière : le produit FS-BY figure dans la grille tarifaire du LDBV (01/05/2025) ; son ouverture n'est pas vérifiée | hétérogène | moyenne |
| Pays-Bas | Kadaster, « Kadastrale Percelen (INSPIRE geharmoniseerd) » sur PDOK : WMS, WFS, **OGC API Features**, **ATOM** ; limites et numéros mis à jour quotidiennement | « open data beleid van het Kadaster » (licence exacte non indiquée sur la page) | moyenne |
| Belgique | non vérifié (aucune source primaire accessible pour CadGIS/AGDP, Digitaal Vlaanderen ou la Wallonie) | non vérifié | faible |
| Portugal | DGT : le cadastre prédial est en vigueur depuis le 21/11/2023 (DL 72/2023). Seul accès public décrit : la visionneuse « Carta Cadastral » (consultation et impression gratuites) ; **aucun service de téléchargement mentionné** | non indiquée | faible |

- **Licence** : INSPIRE **n'impose pas** de licence ; « it is not mandatory on Inspire to establish the licence and the conditions of use » (rapport data.europa.eu, 23/11/2023). Pour les thèmes entrant dans le règlement HVD, la licence CC BY 4.0 (ou plus permissive) s'impose depuis le 9 juin 2024.
- **INSPIRE peut-il servir de modèle de référence multi-pays ?**
  - *Forces* :
    - modèles définis juridiquement pour la plupart des entités Radianz ;
    - identifiants normalisés (`inspireId`, `nationalCadastralReference`) ;
    - listes de codes communes (HILUCS, types d'équipements électriques) ;
    - le règlement HVD définit son périmètre géospatial **par référence aux thèmes INSPIRE** ;
    - attributs de cycle de vie adaptés au suivi des changements.
  - *Faiblesses* :
    - modèles UML/GML lourds, nombreux attributs « voidable » souvent vides ;
    - ni propriétaire (CP), ni capacité réseau (US), ni attribut solaire ou de toiture ;
    - pas de licence imposée ;
    - indicateurs de suivi fondés sur des auto-déclarations « largely unreliable ». Certains États ont même **retiré des jeux non harmonisés pour améliorer leurs pourcentages** (JRC, 2025) ;
    - la **révision en cours** (COM(2025) 985 du 10/12/2025, procédure 2025/0393(COD), adoptée par le Parlement le 06/10/2026, en attente de la position du Conseil en première lecture) supprime les habilitations sur l'interopérabilité, les services réseau, le partage des données et le rapportage. Les quatre actes d'exécution correspondants seraient abrogés. La Commission ne serait plus tenue d'exploiter un géoportail (l'accès passerait par data.europa.eu).
  - *Conclusion* : utiliser INSPIRE comme **vocabulaire pivot et cible de correspondance** (noms, identifiants, listes de codes), pas comme format de stockage ni comme garantie de disponibilité. Construire le modèle canonique de Radianz de façon plus simple, avec des tables de correspondance documentées vers INSPIRE CP, BU, AD, AU et LU.
- **Limites connues** : voir les faiblesses ci-dessus ; tableau de bord 2025 par pays non consulté (hôte bloqué).
- **Priorité** : **P0** comme cadre et vocabulaire pour Parcelle, Bâtiment et Adresse ; P1 pour les autres thèmes.
- **Références** :
  - https://inspire-mif.github.io/technical-guidelines/data/cp/dataspecification_cp.pdf
  - https://inspire-mif.github.io/technical-guidelines/data/bu/dataspecification_bu.html
  - https://inspire-mif.github.io/technical-guidelines/data/us/dataspecification_us.pdf
  - https://inspire-mif.github.io/technical-guidelines/data/lu/dataspecification_lu.html
  - https://op.europa.eu/en/web/eu-vocabularies/concept-scheme/-/resource?uri=http%3A%2F%2Finspire.ec.europa.eu%2Fcodelist%2FHILUCSValue
  - https://isprs-archives.copernicus.org/articles/XLVIII-4-W13-2025/179/2025/ (Minghini, Escriu, Kotsev, JRC, 2025)
  - https://oeil.europarl.europa.eu/oeil/en/procedure-file?reference=2025/0393(COD)
  - https://oeil.europarl.europa.eu/oeil/en/document-summary?id=1878164
  - https://www.catastro.hacienda.gob.es/webinspire/index.html
  - https://datos.gob.es/catalogo/e05250001-servicio-de-parcelas-catastrales-inspire
  - https://www.lavoripubblici.it/news/stampa/35094
  - https://sg.geodatenzentrum.de/public/gdz/dokumentation/deu/fs-de.pdf
  - https://sg.geodatenzentrum.de/public/gdz/lizenz/deu/nutzungsbedingungen_fs-de.pdf
  - https://www.pdok.nl/introductie/-/article/kadastrale-percelen-inspire-geharmoniseerd-
  - https://www.dgterritorio.gov.pt/cadastro
  - https://cadastre.data.gouv.fr/datasets/plan-cadastral-informatise
  - https://data.europa.eu/sites/default/files/report/Report%20on%20data%20homogenisation%20for%20high-value%20datasets_ENG.pdf
- **Confiance** : élevée sur les modèles et la révision ; moyenne sur la disponibilité par pays.

### Règlement d'exécution (UE) 2023/138 — ensembles de données de forte valeur (`hvd-2023-138`)
- **Producteur** : Commission européenne (acte d'exécution de la directive (UE) 2019/1024). Les données sont fournies par les organismes publics des États membres.
- **Couverture** : UE-27 (les pays hors UE ne sont pas concernés).
- **Contenu utile** :
  - **Six catégories** : géospatial ; observation de la Terre et environnement ; météorologie ; statistiques ; **sociétés et propriété des sociétés** ; mobilité.
  - **Géospatial** (annexe, section 1) : unités administratives, noms géographiques, adresses, **bâtiments**, **parcelles cadastrales**, parcelles de référence, parcelles agricoles. Granularité : jusqu'au 1:5 000 ; couverture du territoire national une fois les jeux combinés. Attributs clés :
    - *Bâtiments* : « Unique identifier; Geometry (footprint of the building); Number of floors; Type of use » ;
    - *Parcelles cadastrales* : « Unique identifier; Geometry (boundary of cadastral parcels or basic property units); Parcel or basic property unit code; A reference to the administrative unit of lowest administrative level… ». **Aucun propriétaire** ;
    - *Adresses* : identifiant, géométrie, numéro, voie, unité administrative, code postal, date de dernière mise à jour ;
    - *Unités administratives* : identifiant, type, géométrie, statut de limite, code national, code du niveau supérieur, nom officiel, code pays.
  - **Observation de la Terre et environnement** : thèmes INSPIRE dont Protected sites, Elevation, Land cover, **Orthoimagery**, Area management/restriction zones, **Energy Resources**, **Land Use**, **Natural risk zones**, **Production and industrial facilities**…
  - **Sociétés** (section 5) : « Name of the company », « Company status », « Registration date », « Registered office address », « **Legal form** », « Registration number », « Member State where the company is registered », « Activity… such as the NACE code ». S'y ajoutent les documents comptables (états financiers, dont la liste des participations). **Pas les bénéficiaires effectifs.**
- **Obligations** :
  - article 4(3) : CC0, **CC BY 4.0** ou toute licence « equivalent or less restrictive » ; l'attribution peut être exigée ;
  - article 3 : API documentées, conditions d'utilisation et qualité de service publiées, point de contact ;
  - annexe : **API et téléchargement en masse** (géospatial et sociétés), version la plus à jour, formats ouverts ; données sociétés « at individual company level », avec des conditions spécifiques possibles pour les données personnelles ;
  - **application** : 16 mois après l'entrée en vigueur (JO du 20/01/2023, entrée en vigueur 20 jours après), soit le **9 juin 2024** ;
  - premier rapport des États membres dû deux ans après l'entrée en vigueur (9 février 2025).
- **Entités alimentées** : Parcelle, Bâtiment, Adresse, Unité administrative, Organisation, Occupation du sol, Zone réglementaire, Altimétrie, Imagerie.
- **Géométrie** : 2D minimum (note 6 de l'annexe).
- **Clés de jointure** : identifiant unique et code national par jeu ; numéro d'immatriculation des sociétés ; vocabulaires contrôlés recommandés (Core Business Vocabulary).
- **Mise à jour** : « most up-to-date version » ; pour les sociétés, « without undue delay after the latest update ».
- **Accès et format** : API et téléchargement en masse ; métadonnées DCAT-AP HVD.
- **Licence** : CC BY 4.0 ou plus permissive (CC0 possible).
- **État réel de mise en œuvre** :
  - *Global (auto-déclaratif, Open Data Maturity 2025, décembre 2025)* :
    - maturité moyenne : statistiques 82 %, géospatial 79 %, observation de la Terre 77 %, mobilité 75 %, **sociétés 72 %**, météorologie 70 % ;
    - aspects techniques : API 73 %, téléchargement en masse 73 % ;
    - pays en tête (95 % ou plus) : DK, EE, FR, LV, LT, FI ; en retard (moins de 50 %) : BG, HR, HU.
    - Le JRC (2025) note des « substantial differences » dans les premiers rapports. Dans certains cas, l'accès « is still to be provided ».
  - *Par pays* (vérifié) :

| Pays | Sociétés | Parcelles cadastrales |
|---|---|---|
| France | SIRENE (INSEE), **Licence Ouverte 2.0**, label « Données de forte valeur », stock mensuel ZIP/CSV et Parquet (fin du CSV prévue au second semestre 2027), API. Diffusion partielle pour les personnes physiques opposées | PCI (DGFiP) téléchargeable (voir fiche INSPIRE) |
| Espagne | **Pas de téléchargement en masse du Registro Mercantil.** Demande publique sur datos.gob.es (20/02/2026) toujours « Asignado » au 19/11/2026. Extraction massive seulement par convention (service API Mercantil, BOE du 28/11/2024) | Catastro INSPIRE ATOM ouvert (hors Pays basque et Navarre) |
| Italie | Accès massif au Registro Imprese soumis à une convention (chambres de commerce) ; publication HVD **non vérifiée** | WFS et téléchargement GML en CC BY 4.0 depuis février 2025 (hors Trento et Bolzano) |
| Allemagne | Handelsregister **gratuit depuis le 01/08/2022**, mais par « einzelne Abrufe » (§ 9 al. 1 HGB) ; **aucun téléchargement en masse officiel trouvé** (non vérifié) | Länder (hétérogène) ; FS-DE fédéral restreint (voir fiche INSPIRE) |
| Pays-Bas | **KvK HVD « Open Dataset Basis Bedrijfsgegevens »** : CC BY 4.0, CSV en masse et API (1 requête par minute et par IP). **Seulement les BV et NV, sans nom ni adresse** (code postal à 2 chiffres), avec `rechtsvormCode`, `sbiCode`, `actief`, `insolventieCode`, `datumAanvang`. Interdiction d'enrichir pour réidentifier des personnes | Kadaster sur PDOK (ATOM, OGC API) |
| Belgique | BCE/KBO : fichier « Open Data » gratuit (CSV des entités actives, SFTP sur demande) ; conditions de licence exactes non vérifiées (page en captcha) | non vérifié |
| Portugal | non vérifié | pas de téléchargement mentionné par la DGT |

- **Limites connues** : le règlement fixe des attributs minimaux, pas la complétude utile (cas KvK). Le propriétaire des parcelles est hors champ. Les exemptions temporaires de gratuité sont possibles (article 14(5) de la directive) ; leur usage par pays n'a pas été vérifié.
- **Priorité** : **P0**. C'est le levier juridique qui rend possibles des socles nationaux homogènes en CC BY 4.0 (parcelles, bâtiments, adresses, sociétés).
- **Références** :
  - https://eur-lex.europa.eu/eli/reg_impl/2023/138/oj (texte lu dans la copie du JO L 19 du 20.1.2023 : https://iho.int/uploads/user/Inter-Regional%20Coordination/IENWG%20and%20EC%20-%20IHO%20Cooperation/IENWG13/IENWG13_2023_03B_Commission_Implementing_Regulation_21122022.pdf)
  - https://data.europa.eu/sites/default/files/2025-12/2025_odm_report_5.pdf
  - https://isprs-archives.copernicus.org/articles/XLVIII-4-W13-2025/179/2025/
  - https://www.data.gouv.fr/fr/datasets/base-sirene-des-entreprises-et-de-leurs-etablissements-siren-siret/
  - https://datos.gob.es/es/solicitud-de-datos/datos-mercantiles-informacion-basica-de-empresas
  - https://boe.es/boe/dias/2024/11/28/pdfs/BOE-A-2024-24833.pdf
  - https://www.gesetze-im-internet.de/hgb/__9.html
  - https://data.overheid.nl/en/dataset/kvk-handelsregister-open-dataset-basis-bedrijfsgegevens
  - https://developers.kvk.nl/documentation/open-dataset-basis-bedrijfsgegevens-api
  - https://economie.fgov.be/en/themes/enterprises/crossroads-bank-enterprises/services-everyone/public-data-available-reuse/cbe-open-data
- **Confiance** : élevée sur le texte ; moyenne sur l'état par pays (Belgique et Portugal faibles).

### 3.3 Bâtiments et toitures à l'échelle européenne

### JRC — Digital Building Stock Model R2025 avec potentiel PV des toitures (`jrc-dbsm`)
- **Producteur** : Commission européenne, Centre commun de recherche (JRC).
- **Couverture** : **UE-27**, y compris Açores, Madère et Canaries (27 fichiers pays).
- **Contenu utile** :
  - empreintes et attributs de bâtiments : hauteur, usage, époque, compacité ;
  - `floor_area_m2` (empreinte × hauteur ÷ 3) ;
  - **`rooftop_pv_potential_MWh_per_y`** (hypothèse : 25 % de la toiture utilisable en résidentiel, 40 % en non résidentiel) ;
  - `pv_data` avec **`technical_capacity_kWp`** (234,19 Wc/m², rendement des modules 22 %) et `potential_pvgis_kWh_per_kWp` (rendement PVGIS pour un toit orienté plein sud incliné de 20°, 14 % de pertes) ;
  - champs de provenance `eub_data`, `osm_data`, `msb_data` (EUBUCCO, OSM, Microsoft).
  - Article associé : Kakoulaki et al., *Nature Energy*, DOI 10.1038/s41560-025-01947-x.
- **Entités alimentées** : **Toiture** (potentiel PV, P0), Bâtiment, Ensoleillement (rendement PVGIS).
- **Géométrie** : polygones d'empreinte (GeoPackage).
- **Clés de jointure** : identifiants internes non vérifiés ; provenance par source ; pas de clé cadastrale nationale vérifiée.
- **Mise à jour** :
  - fichiers pays datés du 12/12/2025 ; journal des modifications (fichier modifié le 12/01/2026) ;
  - 06/10/2025 : retrait de deux sources (Prague, Abruzzes) « for licensing simplicity » ;
  - 24/11/2025 : ajout des champs PV ;
  - entrée datée « 12/01/2025 » (probablement janvier 2026) : ajout du PV pour l'Italie et la Tchéquie.
  - Version précédente : R2023.
- **Accès et format** : téléchargement libre, GeoPackage par pays (France 27 Go, Allemagne 49 Go, Pays-Bas 24 Go, Italie 23 Go, Espagne 10 Go, Belgique 4,8 Go, Portugal 2,9 Go). La page du catalogue JRC renvoie « Request Rejected » depuis cette session.
- **Licence** : le répertoire contient **`licenseODbL.txt`** (texte ODbL) **et** `copyright.txt` (avis générique de la Commission : CC BY 4.0). La base contient des données OSM et EUBUCCO, elles-mêmes sous ODbL : **traiter l'ensemble comme ODbL**. Le partage des notices n'a pas été clarifié par le JRC (non vérifié).
- **Limites connues** :
  - potentiel PV fondé sur des ratios forfaitaires de surface utilisable ;
  - pas d'orientation ni de pente réelles des pans ;
  - qualité dépendante des sources d'empreintes ;
  - attributs « remote-sensing-derived » complets (> 90 % pour la hauteur dans la plupart des pays) mais à sémantique grossière (JRC 2026).
- **Priorité** : **P0**. C'est la seule couche « toiture et puissance installable » homogène pour l'UE-27 ; son ODbL impose l'architecture A ou B (section 2.5).
- **Références** :
  - https://jeodpp.jrc.ec.europa.eu/ftp/jrc-opendata/DBSM/DBSM_Europe_R2025/
  - https://jeodpp.jrc.ec.europa.eu/ftp/jrc-opendata/DBSM/DBSM_Europe_R2025/Changelog_DBSMR2025.txt
  - https://jeodpp.jrc.ec.europa.eu/ftp/jrc-opendata/DBSM/DBSM_Europe_R2025/per-country/
  - https://data.jrc.ec.europa.eu/dataset/a601a4a8-9289-4fc4-983a-25d54f957f3a
  - https://publications.jrc.ec.europa.eu/repository/handle/JRC142880
- **Confiance** : élevée sur le contenu et les fichiers ; moyenne sur la licence (double notice).

### EUBUCCO (`eubucco`)
- **Producteur** : équipe de recherche EUBUCCO (article de référence : Milojevic-Dupont et al., *Scientific Data* 10, 147, 2023). Le développement depuis la v0.2 est mené par F. Nachtigall.
- **Couverture** : 30 pays (UE-27, Royaume-Uni, Norvège, Suisse) ; **plus de 322 M de bâtiments** (v0.2).
- **Contenu utile** :
  - `type` (résidentiel ou non), sous-type (industrial, commercial, public, agricultural, detached, apartment…), hauteur, étages (100 % de couverture, en partie **estimés par ML** : type 54,5 %, hauteur 56,7 %, étages 79,9 %) ;
  - année de construction (15,9 %) ;
  - colonne de provenance `geometry_source`.
- **Entités alimentées** : Bâtiment, Toiture (indirectement).
- **Géométrie** : polygones (WKB, EPSG:3035).
- **Clés de jointure** : identifiants EUBUCCO ; provenance par jeu source (55 jeux ouverts : administrations 62,2 %, Microsoft 20,4 %, OSM 17,4 %).
- **Mise à jour** : v0.1 (2022-2023), puis v0.2 (date de publication non indiquée sur la page de téléchargement).
- **Accès et format** : Parquet (et GPKG, SHP) par région ; CLI de synchronisation ; DuckDB ; Zenodo pour les instantanés ; fichier `eubucco_lat_lon.parquet` de 15 Go.
- **Licence** : **ODbL 1.0**, avec deux exceptions régionales : **Prague (CC BY-SA 2.0)** et **Abruzzes (CC BY-NC 2.0, usage non commercial)**. On peut les exclure en filtrant sur `geometry_source`.
- **Limites connues** : forte part d'attributs estimés par ML ; ODbL même sur les sous-ensembles d'origine administrative. Il vaut mieux remonter aux sources nationales (HVD) pour éviter l'ODbL.
- **Priorité** : **P1** (référence de comparaison et de comblement ; ODbL).
- **Références** :
  - https://eubucco.com/
  - https://docs.eubucco.com/latest/
  - https://docs.eubucco.com/latest/license/
  - https://eubucco.com/data/download
  - https://zenodo.org/record/6524781
- **Confiance** : élevée.

### Microsoft Global ML Building Footprints (`ms-buildings`)
- **Producteur** : Microsoft (détection sur imagerie Bing Maps, dont Maxar, Airbus et Vexcel).
- **Couverture** : mondiale, 225 régions. Mises à jour européennes récentes : Belgique (1,8 M), Pays-Bas (1,6 M) et Allemagne (1,1 M) le 09/01/2026 ; Italie (33 000) le 24/07/2026 ; Allemagne (138 000), Suisse et France le 12/11/2026.
- **Contenu utile** : empreintes ; hauteur estimée (`height`, `null` si non mesurée depuis le 12/11/2026, -1 auparavant) ; `confidence`.
- **Entités alimentées** : Bâtiment, Toiture (empreinte).
- **Géométrie** : polygones (EPSG:4326).
- **Clés de jointure** : aucun identifiant stable documenté (non vérifié) ; tuiles quadkey.
- **Mise à jour** : mises à jour successives ; la dernière est du **12/11/2026** (`dataset-links.csv`).
- **Accès et format** : GeoJSON par ligne (fichiers `.csv.gz`) ; Planetary Computer.
- **Licence** : le fichier LICENSE du dépôt indique « **CDLA Permissive 2.0** ». Les anciennes publications étaient sous ODbL ; la notice d'Overture et le catalogue STAC de Planetary Computer mentionnent encore l'ODbL. **Archiver la licence au moment du téléchargement.**
- **Limites connues** : faux positifs estimés à 1,4 % en Europe (début 2022) ; moins bon en zone urbaine dense ; images de 2014 à 2024-2026 selon les zones.
- **Priorité** : **P1**. Comble les manques d'empreintes **sans partage à l'identique**, si la licence actuelle est confirmée.
- **Références** :
  - https://github.com/microsoft/GlobalMLBuildingFootprints
  - https://raw.githubusercontent.com/microsoft/GlobalMLBuildingFootprints/main/LICENSE
- **Confiance** : moyenne (licence affichée récente, sources secondaires contradictoires).

### GHSL et GHS-OBAT (`ghsl`)
- **Producteur** : JRC (Global Human Settlement Layer).
- **Couverture** : mondiale.
- **Contenu utile** :
  - grilles GHS-BUILT (surface, hauteur, volume), GHS-SMOD R2023A (degré d'urbanisation), base des centres urbains UCDB R2024A ;
  - **GHS-OBAT R2024A** : table d'attributs pour **2,3 milliards d'empreintes Overture** : `height` (issue de GHS-BUILT-H, au moins 2,5 m), `use` (résidentiel ou non résidentiel), `epoch` (tranches jusqu'à 2010-2020), `shapefactor`, et `id` = **GERS à 32 caractères hexadécimaux**. Année de référence 2020. Erreur absolue moyenne sur la hauteur : 2,89 m (sous-estimation).
- **Entités alimentées** : Bâtiment (attributs), Occupation du sol (urbanisation).
- **Géométrie** : rasters (GHS-BUILT, SMOD) ; CSV et GPKG par pays (OBAT).
- **Clés de jointure** : GERS **ancien format**. Ces identifiants ne se résolvent plus sur les données Overture actuelles : il faut passer par la table de correspondance publiée une seule fois en juin 2025.
- **Mise à jour** : OBAT de décembre 2024 (statistiques par grille de juin 2026) ; édition SMOD v1.2 du 10/06/2026.
- **Accès et format** : FTP JRC open data (CSV, GPKG) ; Google Earth Engine (catalogue communautaire).
- **Licence** : GHSL : « Reuse of this data is authorised with proper acknowledgment of the source ». GHS-OBAT : **CC BY 4.0** selon le catalogue communautaire et le `copyright.txt` JRC (non relu pour ce répertoire). Les GPKG qui contiennent des géométries Overture relèvent probablement aussi de l'ODbL (non vérifié).
- **Limites connues** : attributs issus de rasters à 100 m, donc grossiers ; usage binaire ; clé GERS obsolète.
- **Priorité** : **P2** (P1 si l'on veut des hauteurs homogènes hors DBSM).
- **Références** :
  - https://human-settlement.emergency.copernicus.eu/download.php
  - https://jeodpp.jrc.ec.europa.eu/ftp/jrc-opendata/GHSL/GHS_OBAT_GLOBE_R2024A/
  - https://gee-community-catalog.org/projects/ghs_obat/
  - https://publications.jrc.ec.europa.eu/repository/handle/JRC140737
- **Confiance** : moyenne.

### 3.4 Occupation du sol, relief, ensoleillement

### CORINE Land Cover et CLC+ Backbone (`clc`)
- **Producteur** : Service Copernicus de surveillance des terres (CLMS), mis en œuvre par l'AEE.
- **Couverture** : Europe (pays de l'AEE et coopérants ; périmètre exact non vérifié, site land.copernicus.eu en erreur 503).
- **Contenu utile** :
  - **CLC** : 44 classes ; unité minimale de cartographie 25 ha (largeur minimale 100 m) ; couches de changement à 5 ha ;
  - **CLC+ Backbone 2023** : raster à 10 m, 11 classes, issu de Sentinel-2 (fenêtre du 01/10/2022 au 31/03/2024).
- **Entités alimentées** : Occupation du sol.
- **Géométrie** : polygones (CLC) ; raster à 10 m (CLC+).
- **Clés de jointure** : codes de classes CLC.
- **Mise à jour** :
  - CLC tous les 6 ans ; **CLC2024 annoncé pour le troisième trimestre 2026, publication non vérifiée** au 01/12/2026 ;
  - CLC+ Backbone 2018, 2021, 2023 ; millésime 2025 prévu au premier trimestre 2027.
- **Accès et format** : téléchargement CLMS (raster et vecteur).
- **Licence** : politique de données Copernicus « free, full and open », y compris pour un usage commercial, avec mention de la source (d'après les pages CLMS vues via un moteur de recherche ; page de politique de données non relue, erreur 503).
- **Limites connues** : 25 ha, beaucoup trop grossier pour des parkings ou des toitures.
- **Priorité** : **P2**.
- **Références** :
  - https://land.copernicus.eu/en/products/corine-land-cover
  - https://library.land.copernicus.eu/products/CLCplus_Backbone_2023_PUM_v1.html
  - https://eu-space.europa.eu/news/observer-corine-land-cover-key-input-many-copernicus-services
  - https://land.copernicus.eu/en/data-policy
- **Confiance** : moyenne.

### HRL Imperviousness — couche haute résolution d'imperméabilisation (`hrl-imperviousness`)
- **Producteur** : CLMS (AEE).
- **Couverture** : pays EEA38 et Royaume-Uni.
- **Contenu utile** : densité d'imperméabilisation (Imperviousness Density) à **10 m** et couche de bâti imperméable (Impervious Built-up). **Millésime 2024 publié**, dans la continuité de 2021.
- **Entités alimentées** : Occupation du sol ; aide à la détection de **Parking** (grandes surfaces imperméables non bâties).
- **Géométrie** : raster à 10 m.
- **Clés de jointure** : aucune (raster).
- **Mise à jour** : 2018, 2021, 2024 (rythme triennal).
- **Accès et format** : CLMS (GeoTIFF).
- **Licence** : politique Copernicus (voir fiche CLC).
- **Limites connues** : une surface imperméable n'est pas forcément un parking ; 10 m reste grossier pour les petites emprises.
- **Priorité** : **P1** (filtre et contrôle de cohérence pour Parking).
- **Références** : https://land.copernicus.eu/en/news/product-update-high-resolution-layer-imperviousness-2024
- **Confiance** : moyenne (annonce vue via un moteur de recherche ; page en erreur 503).

### Urban Atlas, dont Building Height (`urban-atlas`)
- **Producteur** : CLMS (AEE).
- **Couverture** : aires urbaines fonctionnelles (FUA). Building Height 2012 : cœurs urbains des capitales (EEA38 et Royaume-Uni, sauf Vaduz).
- **Contenu utile** : usage du sol urbain détaillé. Building Height 2012 : raster à 10 m issu de stéréo IRS-P5 (v3 d'octobre 2022). Un « Building Block Height 2021 » est listé dans un catalogue de l'AEE (janvier 2026), sans vérification de son contenu.
- **Entités alimentées** : Occupation du sol ; Bâtiment (hauteur, très partiel).
- **Géométrie** : polygones (Urban Atlas) ; raster à 10 m (hauteur).
- **Clés de jointure** : codes FUA.
- **Mise à jour** : 2012, 2018 ; statut 2021 annoncé pour 2026 (non vérifié).
- **Accès et format** : CLMS, par FUA.
- **Licence** : politique Copernicus.
- **Limites connues** : couverture limitée aux villes ; hauteur 2012 seulement pour les capitales.
- **Priorité** : **P2**.
- **Références** :
  - https://land.copernicus.eu/local/urban-atlas/building-height-2012
  - https://land.copernicus.eu/en/feature-articles/and-thats-a-wrap-a-look-back-at-clms-in-2025
- **Confiance** : moyenne.

### Copernicus DEM (`copernicus-dem`)
- **Producteur** : programme Copernicus (UE et ESA) ; données WorldDEM © DLR et Airbus Defence and Space.
- **Couverture** : mondiale (GLO-30, GLO-90) ; Europe (EEA-10).
- **Contenu utile** : modèle numérique de surface à 30 m et 90 m ; EEA-10 à 10 m.
- **Entités alimentées** : Altimétrie (pente et exposition des terrains ; secondaire pour les toitures).
- **Géométrie** : raster.
- **Clés de jointure** : aucune.
- **Mise à jour** : produits statiques (version 2024_1 mentionnée par Google Earth Engine, non vérifiée).
- **Accès et format** : Copernicus Data Space Ecosystem ; registre AWS Open Data. Le service de consultation GLO-30 est restreint aux catégories d'utilisateurs autorisées depuis le 28/07/2026 (vu via un moteur de recherche).
- **Licence** : GLO-30 gratuit, avec droits de reproduction, distribution, communication au public et adaptation, sans limitation de durée et dans le monde entier. Mentions obligatoires : « © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved », et « produced using Copernicus WorldDEM-30 © … » pour les données modifiées. Ne pas laisser entendre une approbation officielle. **EEA-10 réservé aux utilisateurs éligibles.**
- **Limites connues** : modèle de surface (inclut bâtiments et végétation) ; 30 m inutilisable pour l'analyse de toiture.
- **Priorité** : **P2**.
- **Références** :
  - https://documentation.dataspace.copernicus.eu/APIs/SentinelHub/Data/DEM/resources/license/License-COPDEM-30.pdf
  - https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM
- **Confiance** : élevée (licence lue).

### PVGIS — JRC (`pvgis`)
- **Producteur** : Commission européenne, JRC.
- **Couverture** : mondiale.
- **Contenu utile** : rayonnement solaire et production PV (raccordé au réseau, suiveurs, hors réseau), séries horaires, année météorologique type (TMY), horizon. Outils API : `PVcalc`, `SHScalc`, `MRcalc`, `DRcalc`, `seriescalc`, `tmy`, `printhorizon`.
- **Entités alimentées** : Ensoleillement ; production attendue d'une Toiture ou d'un Parking.
- **Géométrie** : requête ponctuelle (latitude, longitude).
- **Clés de jointure** : coordonnées.
- **Mise à jour** : **version de production 5.3** ; **PVGIS 6 en bêta depuis juin 2026**, version complète annoncée pour 2027, données 2014-2025 (contre 2005-2023 en 5.3).
- **Accès et format** :
  - API `https://re.jrc.ec.europa.eu/api/v5_3/<outil>?...` (GET seulement), sortie CSV, JSON, basic ou EPW ;
  - **30 appels par seconde et par IP** (HTTP 429 au-delà ; 529 en cas de surcharge) ;
  - **pas d'appel AJAX** (CORS refusé) : appels côté serveur uniquement ;
  - pas d'inscription.
- **Licence** (conditions d'utilisation) : « free and there are no restrictions on its use ». **Usage dans un logiciel commercial autorisé** si la source est clairement citée (par exemple « Data and calculations based on PVGIS – © European Union, Joint Research Centre ») et sans suggérer d'approbation de la Commission. Pas de SLA ; le JRC peut appliquer des limites techniques.
- **Limites connues** : pas d'engagement de service ; un calcul massif sur des millions de toitures demande un cache ou un pré-calcul (le DBSM fournit déjà `potential_pvgis_kWh_per_kWp`).
- **Priorité** : **P1**. La requête de référence classe par puissance installable (kWc), qui dépend de la surface ; PVGIS sert à estimer la production.
- **Références** :
  - https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis_en
  - https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/getting-started-pvgis/api-non-interactive-service_en
  - https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/general-information/usage-conditions-data-protection_en
  - https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/using-pvgis-6_en
- **Confiance** : élevée.

### Global Solar Atlas (`global-solar-atlas`)
- **Producteur** : Banque mondiale (ESMAP), avec des données Solargis.
- **Couverture** : mondiale.
- **Contenu utile** : GHI, DNI, DIF, GTI (environ 250 m, 9 secondes d'arc) ; PVOUT et TEMP (environ 1 km) ; OPTA (environ 4 km). Version v2.
- **Entités alimentées** : Ensoleillement.
- **Géométrie** : raster (GeoTIFF, EPSG:4326 ; AAIGrid).
- **Clés de jointure** : aucune.
- **Mise à jour** : métadonnées du catalogue Banque mondiale mises à jour le 25/01/2023.
- **Accès et format** : téléchargement des fichiers mondiaux (268 Mo pour le GHI en GeoTIFF). API commerciale : non vérifiée.
- **Licence** : catalogue Banque mondiale : « **Creative Commons Attribution 4.0** », avec des conditions détaillées dans les métadonnées PDF et XML (et, selon des sources secondaires, un complément « mandatory and binding » et une exclusion de responsabilité pour les engagements financiers, non vérifiés). **Attention** : les cartes diffusées par Solargis lui-même sont sous **CC BY-SA 4.0**.
- **Limites connues** : résolution kilométrique pour PVOUT ; conditions complémentaires non relues.
- **Priorité** : **P2** (PVGIS suffit).
- **Références** :
  - https://datacatalog.worldbank.org/search/dataset/0038645
  - https://solargis.com/maps-and-gis-data/download/world
  - https://globalsolaratlas.info/support/terms-of-use (contenu non lisible par l'outil)
- **Confiance** : moyenne.

### 3.5 Unités administratives et zones réglementaires

### Eurostat GISCO — NUTS, LAU, communes, pays (`gisco`)
- **Producteur** : Eurostat (GISCO) ; limites dérivées de données EuroGeographics.
- **Couverture** : UE et pays associés.
- **Contenu utile** : unités statistiques NUTS et LAU, communes, pays, codes postaux, villes et FUA.
- **Entités alimentées** : Unité administrative (codes NUTS et LAU comme clé de rattachement statistique).
- **Géométrie** : polygones multi-échelles.
- **Clés de jointure** : codes NUTS et LAU.
- **Mise à jour** : selon les versions NUTS et LAU (non détaillé ici).
- **Accès et format** : téléchargement GISCO.
- **Licence** : droit non exclusif et non cessible, **« on condition that the data will not be used for commercial purposes »**, avec mention obligatoire « © EuroGeographics for the administrative boundaries ». **Pour un usage commercial : contacter EuroGeographics.** Les Open Maps for Europe d'EuroGeographics (EuroBoundaryMap 2025, correspondant aux NUTS 2024) sont annoncés sous une « EuroGeographics Open Data Licence », dont le texte n'a pas été lu (non vérifié).
- **Limites connues** : la clause non commerciale est **bloquante pour Radianz**. Utiliser les **unités administratives HVD nationales** (CC BY 4.0) et ne reprendre de GISCO que les **codes** (tables de correspondance LAU/NUTS, sous réserve de vérifier leur statut).
- **Priorité** : **P1** (codes) avec un **risque de licence élevé** sur les géométries.
- **Références** :
  - https://ec.europa.eu/eurostat/web/gisco/geodata/administrative-units
  - https://ec.europa.eu/eurostat/web/gisco/geodata/statistical-units
  - https://www.mapsforeurope.org/licence
  - https://sdi.eea.europa.eu/catalogue/srv/api/records/edc83573-94c5-4e2a-afc1-3484f710e46e
- **Confiance** : élevée sur la clause GISCO ; faible sur la licence EuroGeographics.

### Natura 2000 — AEE (`natura2000`)
- **Producteur** : États membres, compilation et validation par l'AEE ; droits : DG Environnement.
- **Couverture** : UE (le Royaume-Uni est soumis à la licence JNCC).
- **Contenu utile** : sites des directives Habitats et Oiseaux (limites et données tabulaires).
- **Entités alimentées** : Zone réglementaire.
- **Géométrie** : polygones.
- **Clés de jointure** : code de site Natura 2000.
- **Mise à jour** : une publication par an. **« End 2024 »** : vecteur publié le **01/12/2025** ; tabulaire « rev. 01 » le 05/03/2026.
- **Accès et format** : Shapefile, GeoPackage, CSV.
- **Licence** : **CC BY 4.0** (fiches du catalogue de l'AEE).
- **Limites connues** : décalage d'environ un an ; certaines données d'espèces retirées par des États membres.
- **Priorité** : **P1** (contrainte environnementale pour les centrales au sol et les ombrières).
- **Références** :
  - https://www.eea.europa.eu/en/datahub/datahubitem-view/6fc8ad2d-195d-40f4-bdec-576e7d1268e4
  - https://sdi.eea.europa.eu/catalogue/srv/api/records/6fc8ad2d-195d-40f4-bdec-576e7d1268e4
- **Confiance** : moyenne (pages vues via un moteur de recherche ; la page du datahub a expiré).

### CDDA — aires protégées nationales, AEE (`cdda`)
- **Producteur** : États membres et pays du réseau Eionet, compilation par l'AEE.
- **Couverture** : Europe. Version publique **v23 (2025)** ; certains sites d'Estonie, d'Irlande et de Turquie ne peuvent pas être diffusés.
- **Contenu utile** : aires protégées nationales, type de désignation.
- **Entités alimentées** : Zone réglementaire.
- **Géométrie** : polygones (GeoPackage, GDB) ; CSV pour le tabulaire.
- **Clés de jointure** : `SITE_CODE`, aligné sur l'identifiant WDPA.
- **Mise à jour** : annuelle (publication publique d'août 2025 ; une définition Eionet datée de décembre 2025 annonce une diffusion le 15/01/2026).
- **Accès et format** : datahub de l'AEE.
- **Licence** : **non vérifiée**.
- **Limites connues** : hétérogénéité des désignations nationales ; exclusions de diffusion.
- **Priorité** : **P1**.
- **Références** :
  - https://sdi.eea.europa.eu/catalogue/srv/api/records/81f265d0-0734-4315-af0f-63721e937f57
  - https://dd.eionet.europa.eu/datasets/latest/CDDA
- **Confiance** : moyenne.

### 3.6 Réseau électrique

### Carte du réseau de transport ENTSO-E (`entsoe-map`)
- **Producteur** : ENTSO-E (gestionnaires de réseau de transport européens).
- **Couverture** : pays membres d'ENTSO-E.
- **Contenu utile** : lignes et câbles HT, postes, convertisseurs, centrales existants et en construction, « not placed at their exact locations » (schématique).
- **Entités alimentées** : Ligne électrique, Poste électrique (schématique).
- **Géométrie** : carte interactive et PDF ; pas de fichier de données téléchargeable.
- **Clés de jointure** : aucune publiée.
- **Mise à jour** : date de version non indiquée.
- **Accès et format** : PDF (page de téléchargements).
- **Licence** : **pas de données ouvertes**. Contenu « owned and copyrighted by ENTSO-E… all rights reserved ». Téléchargement autorisé « only for non-commercial, personal use » ; autorisation écrite requise pour les images et graphiques.
- **Limites connues** : schématique, non ouverte ; les extractions historiques (GridKit, 2016) étaient faites à partir de la carte interactive.
- **Priorité** : **P2** (inutilisable commercialement ; contrôle visuel seulement).
- **Références** :
  - https://www.entsoe.eu/data/map/
  - https://www.entsoe.eu/about/legal-and-regulatory/disclaimer/
- **Confiance** : élevée.

### OpenInfraMap (`openinframap`)
- **Producteur** : projet individuel (« I'm Russ »).
- **Couverture** : mondiale (visualisation d'OSM).
- **Contenu utile** : réseau électrique, télécommunications, pétrole et gaz tels que cartographiés dans OSM.
- **Entités alimentées** : aucune directement (outil de contrôle visuel des couches Poste et Ligne).
- **Géométrie** : tuiles cartographiques.
- **Clés de jointure** : identifiants OSM.
- **Mise à jour** : non indiquée.
- **Accès et format** : pas d'API ; renvoie vers Overpass ou vers le traitement d'OSM brut. Exports SIG commerciaux vendus par Infrageomatics.
- **Licence** : données « © OpenStreetMap contributors, ODbL » ; analyses « © Open Infrastructure Map, CC-BY ».
- **Limites connues** : pas de source de données en soi.
- **Priorité** : **P2**.
- **Références** : https://openinframap.org/about
- **Confiance** : élevée.

### Réseau haute tension PyPSA-Eur issu d'OSM (`pypsa-eur-osm`)
- **Producteur** : équipe PyPSA-Eur (Xiong, Fioriti, Neumann, Riepin, Brown, *Scientific Data* 12, 277, 2025).
- **Couverture** : membres d'ENTSO-E sauf Chypre, Islande et Turquie (inclut NO, CH, UA, MD, GB).
- **Contenu utile** : réseau **220 à 750 kV en courant alternatif** et toutes les liaisons à courant continu :
  - 6 737 nœuds, dont 4 931 polygones de postes OSM ;
  - 8 994 lignes et câbles AC ; 37 liaisons DC ; 875 transformateurs simplifiés ;
  - 283 974 km de tracé.
  - Validation : meilleure corrélation avec l'inventaire ENTSO-E 2023 que la carte ENTSO-E (longueurs de circuits ρ = 0,9980 contre 0,9862).
- **Entités alimentées** : Poste électrique, Ligne électrique (transport uniquement).
- **Géométrie** : CSV (bus, lines, links, transformers, converters) avec géométries.
- **Clés de jointure** : identifiants OSM des postes.
- **Mise à jour** : régénérable depuis OSM (Overpass). Version v0.6 sur Zenodo (10.5281/zenodo.14144752) ; versions ultérieures publiées (enregistrement du 11/02/2026, non détaillé).
- **Accès et format** : Zenodo, code MIT.
- **Licence** : données **ODbL 1.0** ; code MIT.
- **Limites connues** : **ne couvre pas les postes HTB/HTA** (postes sources de 63 à 90 kV en France) de la requête de référence ; il faut repartir d'OSM brut. Topologie simplifiée.
- **Priorité** : **P1**.
- **Références** :
  - https://pmc.ncbi.nlm.nih.gov/articles/PMC11830763/
  - https://zenodo.org/records/14144752
- **Confiance** : élevée.

### GridKit (`gridkit`)
- **Producteur** : B. Wiegmans (projet SciGRID).
- **Couverture** : exports Europe et Amérique du Nord.
- **Contenu utile** : scripts PostGIS qui transforment les objets `power=*` d'OSM en modèle de réseau ; extrait de la carte ENTSO-E.
- **Entités alimentées** : Poste et Ligne (historique).
- **Géométrie** : réseau topologique.
- **Clés de jointure** : identifiants OSM.
- **Mise à jour** : **exports du 14/03/2016** ; dépendances anciennes (Python 2.7, PostgreSQL 9.4) ; aucune maintenance récente constatée.
- **Accès et format** : GitHub, Zenodo.
- **Licence** : code MIT ; exports « licensed under the Open Database License because they derive from OpenStreetMap data ». Le statut de l'extrait ENTSO-E n'est pas vérifié ; il est probablement soumis aux droits ENTSO-E.
- **Limites connues** : obsolète ; remplacé de fait par la chaîne OSM de PyPSA-Eur.
- **Priorité** : **P2**.
- **Références** :
  - https://github.com/bdw/GridKit
  - https://zenodo.org/record/47317
- **Confiance** : élevée.

### 3.7 Sociétés

### GLEIF — Legal Entity Identifier (`gleif-lei`)
- **Producteur** : Global Legal Entity Identifier Foundation (GLEIF).
- **Couverture** : mondiale, mais seulement les entités qui ont obtenu un LEI (nombre en Europe non vérifié).
- **Contenu utile** :
  - **niveau 1** (LEI-CDF, « who is who ») : nom légal, adresses, juridiction, **code ELF** ;
  - **niveau 2** (RR-CDF, « who owns whom ») : société mère directe et ultime, quand elles ont un LEI, et « reporting exceptions ».
- **Entités alimentées** : Organisation (identifiant international, forme juridique harmonisée, liens capitalistiques).
- **Géométrie** : aucune (adresses textuelles).
- **Clés de jointure** : **LEI** (ISO 17442, 20 caractères) ; identifiants de registres nationaux associés (non vérifié ici).
- **Mise à jour** : **trois Golden Copies par jour**, avec quatre fichiers delta (8 h, 24 h, 7 jours, 31 jours).
- **Accès et format** : Golden Copy en téléchargement (formats CDF ; aussi RDF) ; API GLEIF.
- **Licence** : « The data available through the Access Service are provided under the **CC0 licence** » (conditions d'utilisation des données LEI, section II.3).
- **Limites connues** : couverture biaisée vers les entités financières ou cotées ; le LEI ne remplace pas un registre national.
- **Priorité** : **P1**.
- **Références** :
  - https://www.gleif.org/en/lei-data/gleif-golden-copy/download-the-golden-copy
  - https://www.gleif.org/en/meta/lei-data-terms-of-use
- **Confiance** : élevée.

### Liste ELF — ISO 20275 Entity Legal Forms (`elf-iso20275`)
- **Producteur** : GLEIF, secrétariat de l'agence de maintenance ISO 20275.
- **Couverture** : **plus de 3 600 formes juridiques dans plus de 200 juridictions**.
- **Contenu utile** : un code alphanumérique de **4 caractères** par forme juridique et par juridiction (par exemple GmbH, SA), libellés en langue locale. Codes réservés : `8888` (demande de nouveau code) et `9999` (pas de forme juridique distincte). Les territoires d'outre-mer français utilisent les formes de la France.
- **Entités alimentées** : Organisation. Le code permet d'harmoniser « personne morale » et « société » entre pays, ce qui sert directement le critère « propriétaire est une société » de la requête de référence.
- **Géométrie** : aucune.
- **Clés de jointure** : code ELF (présent dans les enregistrements LEI-CDF 2.1).
- **Mise à jour** : **v1.6 de février 2026** (fichiers du 19/02/2026).
- **Accès et format** : téléchargement sur gleif.org.
- **Licence** : **non indiquée sur la page de la liste**. La couverture par la licence CC0 des données LEI n'est pas vérifiée.
- **Limites connues** : libellés en langue locale uniquement ; aucune table officielle vers les catégories nationales (par exemple la catégorie juridique INSEE) n'a été trouvée : à construire.
- **Priorité** : **P1** (P0 dès que le modèle passe au multi-pays).
- **Références** : https://www.gleif.org/en/about-lei/code-lists/iso-20275-entity-legal-forms-code-list
- **Confiance** : élevée sur le contenu, faible sur la licence.

### OpenCorporates (`opencorporates`)
- **Producteur** : OpenCorporates Ltd.
- **Couverture** : mondiale (agrégation de registres).
- **Contenu utile** : fiches de sociétés agrégées.
- **Entités alimentées** : Organisation.
- **Géométrie** : aucune.
- **Clés de jointure** : juridiction et numéro d'immatriculation.
- **Mise à jour** : non vérifiée.
- **Accès et format** : site et API (clé obligatoire).
- **Licence** : base sous **ODbL** (partage à l'identique, lien obligatoire « from OpenCorporates » avec une taille de police minimale), contenu du site sous CC BY-SA 3.0. **Seuls les journalistes, ONG et universitaires** (« Permitted Users ») ont un accès gratuit ; entreprises, institutions financières et administrations doivent **signer un contrat** ; licence non share-alike payante ; **scraping interdit** ; pas d'extraction de gros volumes en peu de temps. Date des conditions non indiquée (pied de page © 2024).
- **Limites connues** : pour Radianz, à la fois ODbL et contrat commercial obligatoire.
- **Priorité** : **P2** (à éviter ; préférer les registres HVD et GLEIF).
- **Références** : https://opencorporates.com/terms-of-use-2/
- **Confiance** : élevée.

### BRIS — système d'interconnexion des registres du commerce (`bris`)
- **Producteur** : Commission européenne et registres nationaux, via le portail e-Justice.
- **Couverture** : UE et EEE (non vérifié).
- **Contenu utile** : recherche de sociétés dans les registres nationaux. Un socle d'informations gratuites est prévu par la directive (UE) 2017/1132 modifiée (nom, forme juridique, siège, numéro d'immatriculation, EUID, statut…). Liste exacte **non vérifiée** : e-justice.europa.eu a renvoyé une erreur 403.
- **Entités alimentées** : Organisation (contrôle unitaire).
- **Géométrie** : aucune.
- **Clés de jointure** : **EUID** (identifiant unique européen) ; format non vérifié.
- **Mise à jour** : celle des registres nationaux (non vérifié).
- **Accès et format** : recherche unitaire sur le portail ; **aucun téléchargement en masse ni API ouverte aux tiers identifiés** (non vérifié).
- **Licence** : non vérifiée.
- **Limites connues** : outil de consultation, pas source de masse ; les évolutions de la directive (UE) 2025/25 n'ont pas été vérifiées.
- **Priorité** : **P2**.
- **Références** : https://e-justice.europa.eu/topics/registers-business-insolvency-land/business-registers-search-company-eu_en (403 lors de la consultation)
- **Confiance** : faible.

---

## 4. Réseau électrique : ce qui est commun, ce qui reste national

**Commun à tous les pays (infrastructure physique)**
- **OSM** est la seule couche ouverte homogène pour les postes (`power=substation`, `substation=transmission|distribution`, `voltage`), les lignes et câbles (`power=line|minor_line|cable`) et les transformateurs (sous ODbL).
- **PyPSA-Eur OSM** en fournit une version topologique validée pour le transport (220 à 750 kV).
- Le modèle **INSPIRE US** (`ElectricityCable`, tensions, équipements) donne un vocabulaire commun. Je n'ai trouvé aucun exemple vérifié de publication nationale complète du réseau électrique sous ce thème (non vérifié).
- **ENTSO-E** : carte schématique et non ouverte. À exclure.

**Reste national (et très hétérogène)**
- **Capacités d'accueil et de raccordement** : publiées par les gestionnaires de transport et de distribution de chaque pays, sans modèle commun. Deux exemples :
  - France, **Caparéseau** (RTE et gestionnaires de distribution) : capacités « mises à disposition à titre indicatif », « non engageantes » ; données administratives IGN avec « copie et reproduction interdite ».
  - Pays-Bas, **capaciteitskaart** de Netbeheer Nederland : catégories de capacité de transport avec ou sans file d'attente, distinction soutirage et injection, vues « Regionale Netbeheerder » et « TenneT » ; licence et téléchargement non indiqués.
  - Espagne, Italie, Allemagne, Belgique, Portugal : non vérifiés.
- **Liste officielle des postes sources et de leurs codes** : nationale (gestionnaires). Il faut la rapprocher des postes OSM par référence (nom ou code). Pour rester dans le cadre de la Collective Database Guideline, il faut **ajouter** la capacité comme propriété, pas fusionner les géométries.
- **Obligation européenne de publication des capacités** : la réforme du marché de l'électricité (directive (UE) 2024/1711) contiendrait une obligation de publication par les gestionnaires de réseau ; **non vérifié** (EUR-Lex inaccessible et quota de recherche épuisé). À vérifier en priorité, car elle conditionne une future couche « Capacité réseau » européenne.

---

## 5. Synthèse « Socle commun » par entité canonique

Légende : **Base Europe** = source utilisable partout en Europe ; **National** = ce qui reste propre à chaque pays. Les risques de licence sont en gras.

| Entité | Base Europe (licence) | Ce qui reste national | Priorité | Remarques |
|---|---|---|---|---|
| **Parcelle** | Aucune donnée paneuropéenne. **Modèle commun** : INSPIRE CP (`inspireId`, `nationalCadastralReference`, `areaValue`, géométrie). **Cadre juridique commun** : HVD (CC BY 4.0, API et téléchargement en masse) | Toutes les données : DGFiP (FR), Catastro (ES, hors Pays basque et Navarre), Agenzia delle Entrate (IT, hors Trento et Bolzano), Länder (DE ; FS-DE fédéral non ouvert ; Bavière non vérifiée), Kadaster (NL), BE et PT non vérifiés. **Propriétaires hors INSPIRE et HVD** : uniquement par des dispositifs nationaux (non couverts ici) | P0 | Identifiant canonique : code pays + `nationalCadastralReference` |
| **Bâtiment** | JRC DBSM R2025 (**ODbL**) ; EUBUCCO (**ODbL** + exceptions NC et SA) ; Overture buildings (**ODbL**) ; Microsoft (CDLA-P 2.0, à confirmer) ; GHS-OBAT (CC BY 4.0, clé GERS ancienne) | Bâtiments HVD nationaux (empreinte, étages, usage ; CC BY 4.0), qui sont les sources les plus sûres juridiquement | P0 | Les socles européens sont presque tous ODbL ; le socle non ODbL passe par les HVD nationaux et Microsoft |
| **Toiture** | **JRC DBSM R2025** : `technical_capacity_kWp`, `rooftop_pv_potential_MWh_per_y`, rendement PVGIS (**ODbL**) | Pans, orientation et pente réelles : LiDAR et cadastres solaires nationaux (non couverts ici) ; OSM `roof:shape` peu renseigné | P0 | Ratios forfaitaires (25 % ou 40 %) à remplacer par des données nationales quand elles existent |
| **Parking** | OSM `amenity=parking` + `parking=surface` (**ODbL** ; complétude non mesurée en Europe) ; HRL Imperviousness 2024 à 10 m (filtre) | Orthophotos nationales (catégorie HVD observation de la Terre et environnement, orthoimagerie) pour la détection par ML ; bases topographiques nationales (non vérifié) | P0 | Architecture C recommandée à terme (prédictions non ODbL) |
| **Organisation** | GLEIF LEI (CC0, couverture partielle) ; **ELF ISO 20275** comme pivot de forme juridique ; Overture places (BrightQuery) comme indice seulement | Registres nationaux HVD : SIRENE (FR, Licence Ouverte 2.0) ; KBO (BE) ; KvK (NL, **sans nom ni adresse**) ; pas de téléchargement en masse en ES et DE ; IT par convention ; PT non vérifié | P0 | Critère « société » = table ELF ↔ catégories nationales, à construire |
| **Établissement** | Aucun registre européen. Overture places (CDLA-P 2.0, Apache 2.0, CC0 ; filtrer sur `confidence`) comme proxy de point d'intérêt | Fichiers d'établissements nationaux (SIRENE établissements en FR ; ailleurs non vérifié) | P1 | |
| **Adresse** | Overture addresses (alpha ; licences par source ; identifiants instables) ; OSM `addr:*` (**ODbL**) | Registres d'adresses HVD nationaux (CC BY 4.0) | P1 | Prendre comme référence les identifiants nationaux, pas ceux d'Overture |
| **Unité administrative** | Overture divisions et OSM (**ODbL**) ; GISCO NUTS et LAU (**non commercial**) ; EuroGeographics EBM (licence non vérifiée) | Unités administratives HVD nationales (CC BY 4.0) | P1 | Garder les codes NUTS et LAU comme attributs, pas les géométries GISCO |
| **Poste électrique** | OSM `power=substation` (**ODbL**) ; PyPSA-Eur OSM pour 220 kV et plus (**ODbL**) | Liste officielle des postes sources et codes des gestionnaires de transport et de distribution | P0 | Les postes HTB/HTA ne sont pas dans PyPSA-Eur |
| **Ligne électrique** | OSM `power=line|minor_line|cable` (**ODbL**) ; PyPSA-Eur | Données des gestionnaires de réseau (non vérifié) | P1 | |
| **Capacité réseau** | Aucune | **Entièrement national** (Caparéseau FR ; capaciteitskaart NL ; autres non vérifiés) ; obligation européenne non vérifiée (directive (UE) 2024/1711) | P0 | Formats et sémantiques non comparables entre pays |
| **Installation de production** | OSM `generator:source=solar`, `plant:source=solar` (**ODbL** ; Royaume-Uni environ 86 % de la capacité en 2020) | Registres nationaux d'installations (non vérifiés ici) ; détection sur imagerie | P0 (exclusion « sans panneaux ») | Ne pas fusionner OSM et registre dans une même couche (ODbL) |
| **Zone réglementaire** | Natura 2000 (CC BY 4.0, publication annuelle) ; CDDA v23 (licence non vérifiée) | Urbanisme, servitudes, risques (INSPIRE PS, NZ et zones de gestion, publications nationales) | P1 | |
| **Occupation du sol** | CLC (25 ha), CLC+ Backbone (10 m), HRL Imperviousness (10 m), Urban Atlas (FUA) ; licence Copernicus ouverte | Données nationales détaillées (INSPIRE LU, nomenclature HILUCS) | P1 | |
| **Transaction** | Aucune (hors du champ HVD) | National uniquement (non couvert ici) | P2 | |
| **Autorisation d'urbanisme** | Aucune | National ou local uniquement (non couvert ici) | P2 | |
| **Ensoleillement** | **PVGIS** (API, usage commercial autorisé avec citation) ; Global Solar Atlas (CC BY 4.0 selon la Banque mondiale) ; champs PVGIS du DBSM | Cadastres solaires locaux (non couverts ici) | P1 | Pré-calculer et mettre en cache, compte tenu de la limite de 30 appels par seconde |
| **Imagerie** | Sentinel-2 Copernicus (non vérifié ici) | Orthophotos nationales (HVD, thème INSPIRE orthoimagerie, CC BY 4.0) | P1 | Indispensable pour l'architecture C |
| **Altimétrie** | Copernicus DEM GLO-30 (gratuit, mentions obligatoires) ; EEA-10 restreint | LiDAR et MNT nationaux (HVD, thème élévation) | P2 | |
| **Point d'intérêt** | Overture places (CDLA-P 2.0, Apache 2.0, CC0 ; 90,3 M de lieux ; doublons) ; OSM (**ODbL**) | Annuaires nationaux | P1 | Filtrer sur `confidence` ; scores non comparables entre fournisseurs |

**Lecture d'ensemble**
- **Commun et solide** : ensoleillement (PVGIS), occupation du sol (Copernicus), zones Natura 2000, cadre juridique et modèles (HVD, INSPIRE), forme juridique (ELF), et toitures via le DBSM, ce dernier sous ODbL.
- **Commun mais sous ODbL** : parkings, panneaux observés, postes et lignes (OSM) ; bâtiments paneuropéens (DBSM, EUBUCCO, Overture).
- **National par nature** : parcelles et **propriétaires**, registres de sociétés (avec une qualité HVD très variable), **capacités d'accueil**, transactions, autorisations d'urbanisme, LiDAR et orthophotos.

---

## 6. Annexe : points non vérifiés et accès bloqués

**Non vérifié**
- Indicateurs INSPIRE 2025 par pays : le géoportail INSPIRE n'est pas résolu depuis la session ; il faut autoriser `inspire-geoportal.ec.europa.eu`.
- Belgique (parcelles, licence du fichier KBO Open Data) ; Portugal (registre des sociétés, téléchargement cadastral) ; Italie (publication HVD du Registro Imprese).
- Directive (UE) 2024/1711 et obligation de publier les capacités de raccordement : EUR-Lex inaccessible, quota de recherche épuisé.
- BRIS : contenu gratuit exact, EUID, absence d'API (e-Justice en 403).
- Publication effective de CLC2024 (annoncée pour le troisième trimestre 2026).
- Licence exacte de la CDDA, de la liste ELF, de l'EuroGeographics Open Data Licence et des conditions complémentaires du Global Solar Atlas.
- Compatibilité juridique entre l'ODbL et CC BY 4.0, la Licence Ouverte 2.0 et CDLA-Permissive 2.0 pour un versement dans une base dérivée ODbL.
- Part exacte d'OSM dans les thèmes Overture *base* et *divisions*, et part d'OSM dans les bâtiments Overture par pays européen.
- Ventilation européenne des comptages taginfo (Geofabrik taginfo en 503).
- Statut juridique précis du DBSM R2025 (deux notices : ODbL et CC BY 4.0).

**Sources consultées non citées ailleurs**
- https://www.capareseau.fr/
- https://capaciteitskaart.netbeheernederland.nl/
- https://osmfoundation.org/wiki/Licence/Licence_and_Legal_FAQ
