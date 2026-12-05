# France : réseau électrique, production existante, ensoleillement, urbanisme et contraintes, réglementation créant la demande

Inventaire des sources ouvertes, état au **1er décembre 2026**. Recherche en lecture seule : pages des producteurs, catalogues et API publiques (ODRÉ, opendata.enedis.fr, Agence ORE, Géoplateforme, GPU, Géorisques, Zenodo, Légifrance). Sauf mention contraire, les chiffres (nombre d'objets, dates, champs) viennent d'appels directs aux API faits le 1er décembre 2026.

Limites de cette recherche :
- le budget de recherche web a été épuisé en cours de travail ; les derniers points ont été vérifiés par lecture directe de pages ou d'API connues ;
- plusieurs sites étaient indisponibles ce jour-là : Atlas des patrimoines (HTTP 503), INPN (403, cyberattaque signalée par le MNHN sur data.gouv.fr), carte Enedis des zones en contrainte (blocage Cloudflare), Overpass et taginfo France (connexions coupées) ;
- tout ce qui n'a pas pu être vérifié est marqué « non vérifié ».

---

## 1. Constats principaux

1. **Plus aucune coordonnée officielle ouverte des postes sources.**
   - RTE a retiré la géolocalisation de ses postes et lignes de l'open data « pour des raisons de sécurité publique ». Le jeu ODRÉ « Sites électriques RTE » n'a plus que code, nom, fonction, état, tension et département, sans géométrie. Le retrait est observé depuis l'été 2025.
   - Enedis ne publie aucun jeu « postes sources » sur son nouveau portail : le slug `poste-source` renvoie 404.
   - Le jeu « Postes source » de l'Agence ORE n'est « pas accessible publiquement ».
   - Celui d'EDF SEI est vide « afin de renforcer la sécurité publique ».
2. **Les capacités d'accueil par poste source n'existent que dans Caparéseau.**
   - Il n'y a ni export, ni API, ni licence ouverte. Les mentions légales disent à la fois « réutilisation permise sous réserve de mentionner la source » et « aucune licence, ni aucun autre droit sauf celui de consulter ». L'utilisation d'un contenu exige une autorisation écrite de RTE.
   - C'est le **principal risque de licence** pour la requête de référence.
3. **Une clé de jointure forte existe : le code poste à 5 caractères** (ex. `SSCER`, `A.MOR`). Il est commun au registre national des installations (champ `posteSource`), à Caparéseau et à la liste RTE (`code_poste`). En Occitanie, 98,8 % des installations solaires de 36 kW ou plus du registre ont ce champ renseigné (16 873 sur 17 073).
4. **Pour localiser les postes, il reste deux sources :**
   - la BD TOPO de l'IGN : 4 133 polygones `poste_de_transformation`, dont seulement 202 nommés ;
   - OpenStreetMap, avec les tags `ref:FR:RTE`, sous licence ODbL.
5. **Une carte nationale Enedis/RTE des zones en contrainte**, à la maille poste source, a été présentée le 15 juillet 2026.
   - Rouge : pas de capacité avant au moins 5 ans (environ 10 % du territoire). Gris : capacité possible. Blanc : zones des ELD.
   - Aucun jeu téléchargeable correspondant dans le catalogue opendata.enedis.fr.
6. **Aucune donnée publique de capacité plus fine que le poste source** chez Enedis.
   - La « cartographie des capacités » et « Tester mon raccordement » demandent un compte client.
   - Une ELD, SRD (Vienne), publie toutefois en open data un délai estimatif de raccordement BT par tronçon.
7. **Un inventaire ouvert des panneaux en toiture est apparu** : OpenPVMapper (Zenodo, juillet 2026, CC-BY).
   - 1 135 850 installations, environ 15 GWc, avec l'identifiant RNB du bâtiment.
   - Précision d'environ 74-75 %, qui monte à 98 % quand trois sources concordent.
   - Il intègre des données OSM (ODbL) : point de licence à clarifier.
8. **Les zones d'accélération (ZAER) existent en couche nationale** sur la Géoplateforme (`zaer:zaer`).
   - 1 107 164 zones, dont 691 164 « SOLAIRE_PV » : 529 565 en toiture et 58 654 en ombrière. En Occitanie : 103 947 en toiture et 8 425 en ombrière.
9. **Réglementation des parkings (APER art. 40) modifiée** par la loi n° 2025-1129 du 26 novembre 2025 :
   - procédés mixtes admis : ombrières sur au moins 35 % de la moitié à couvrir, soit 17,5 % de la surface ;
   - délais supplémentaires jusqu'au 1er janvier 2028 (≥ 10 000 m²) ou au 1er janvier 2030 (1 500 à 10 000 m²), sous conditions d'acompte et de bon de commande ;
   - critères des panneaux fixés par le décret n° 2026-842 du 7 septembre 2026 : rendement > 22 %, carbone < 740 kgCO2eq/kWc, provenance.
   - Les échéances de base restent le **1er juillet 2026** et le **1er juillet 2028**.
10. **Il n'existe pas de base officielle des parkings assujettis.** On trouve :
    - une couche Géoplateforme « Parkings de plus de 500 m² » : 214 649 polygones, dont 86 848 de plus de 1 500 m² et 8 831 en Occitanie ; producteur non identifié ;
    - un recensement communautaire fondé sur la BD TOPO (« Obligation Énergie », Licence Ouverte) ;
    - des recensements départementaux de DDT(M).

---

## 2. Raccordement : toiture de 100 à 500 kWc et grande ombrière de plusieurs MWc

### 2.1 Règle : le domaine de tension dépend de la puissance installée

L'arrêté du 9 juin 2020 (article 24, en vigueur depuis le 26 juin 2020) fixe la tension de raccordement de référence selon la **puissance installée**, calculée par point de livraison :

| Domaine | Puissance installée maximale | Remarque |
|---|---|---|
| BT monophasé | 18 kVA | |
| BT triphasé | **250 kVA** | interdiction de raccorder en BT au-delà |
| HTA | **12 MW** | 12 à 17 MW à titre dérogatoire, seulement si l'étude montre un raccordement possible sur un **départ direct depuis le poste source** ; interdiction au-delà de 17 MW (12 MW en ZNI) |
| HTB (RTE) | au-delà de 17 MW | |

La puissance installée est la somme des puissances actives maximales des machines qui peuvent fonctionner en même temps, soit pour le photovoltaïque la somme des puissances maximales des onduleurs (photovoltaique.info, page du 13/04/2026). L'arrêté du 23 avril 2008, qui fixait déjà 250 kVA et 12 MW, a été abrogé le 26 juin 2020.

### 2.2 Toiture de 100 à 500 kWc

**Jusqu'à 250 kVA d'onduleurs : raccordement en BT.**
- Entre 120 et 250 kVA, un **départ dédié au poste HTA/BT** est exigé, sauf raccordement sur un point existant en injection du surplus (tableau photovoltaique.info).
- Selon Hespul, au-delà d'environ 120 kVA, un départ direct au poste HTA/BT sera exigé au minimum.
- La contrainte se situe au **poste HTA/BT de quartier et sur le départ BT**, pas au poste source.

**Une installation de 300 à 500 kWc peut rester en BT** si sa puissance installée (onduleurs) est bridée de façon interne et permanente à 250 kVA. Le registre national le confirme :
- en France, 886 installations solaires de 250 à 500 kW de puissance installée déclarée sont raccordées en BT ;
- leur puissance de raccordement moyenne est de 240 kW ;
- 1 296 installations de la même tranche sont raccordées en HTA.

Pour Enedis, « la valeur de 500 kWc ne correspond pas à un changement de règle de raccordement » : les règles sont les mêmes dès que la puissance dépasse 250 kVA.

**Au-delà de 250 kVA : raccordement en HTA.**
- Il faut un **poste de livraison HTA privé**, payé et entretenu par le producteur (NF C13-100), avec une protection de découplage externe.
- Le contrat d'accès est un CARD-I HTA.
- La **quote-part S3REnR** est due au-delà de 250 kVA : les installations de puissance de raccordement inférieure à 250 kVA en sont exonérées (art. D. 342-22 du code de l'énergie, seuil issu du décret n° 2020-382). Le décret n° 2024-668 étend l'exonération à 250 kVA exactement.

**Ordres de grandeur, registre national, France, installations solaires individuelles de 100 à 500 kW :**
- 44 857 en BT, pour 8,93 GW ;
- 3 687 en HTA, pour 1,0 GW.

**Soutien public :** depuis le 22 septembre 2025, l'**appel d'offres « Petit PV »** (dit simplifié) remplace le tarif d'achat S21 pour les installations de 100 à 500 kWc.
- 2e période, résultats d'octobre 2026 : 871 lauréats, 288 MWc retenus pour 963 MWc déposés.
- Avant, en S21, les demandes complètes de raccordement atteignaient environ 1 200 MWc par trimestre en 2024-2025 (photovoltaique.info).

### 2.3 Grande ombrière de plusieurs MWc

**Raccordement en HTA**, de 250 kVA à 12 MW :
- soit en piquage sur un départ HTA existant, s'il a de la capacité ;
- soit par un départ créé depuis le poste source.

De 12 à 17 MW, le raccordement HTA n'est possible qu'en départ direct depuis le poste source.

Au-delà de 1 MW de puissance installée, un **dispositif d'échange d'informations d'exploitation (DEIE)** est obligatoire (art. 33 de l'arrêté du 9 juin 2020).

**La capacité qui compte** est celle du poste source :
- capacité de transformation HTB/HTA ;
- capacité réservée S3REnR qui reste à affecter, publiée dans Caparéseau ;
- capacité du réseau HTA en amont.

La quote-part S3REnR du poste s'applique.

### 2.4 Données disponibles à chaque niveau

| Niveau | Concerné par | Données publiques | Données sur compte ou non publiques |
|---|---|---|---|
| Départ BT, poste HTA/BT | toitures jusqu'à 250 kVA | positions des postes HTA/BT et tracés BT (Enedis, Licence Ouverte), **sans puissance ni capacité** ; SRD (Vienne) : délai estimatif de raccordement BT par tronçon | Enedis « Tester mon raccordement » (BT et HTA jusqu'à 2 MW) et « Cartographie des capacités » (BT et HTA, mensuelle), sur compte. Enedis a répondu en 2021 qu'une plateforme de données sur les postes HTA/BT « n'est pas prévue ». |
| Départ HTA | de 250 kVA à quelques MW | tracés HTA (Enedis), **sans attribut de capacité ni identifiant de départ** | idem ; aucun équivalent public pour la HTA (Hespul) |
| Poste source | grandes ombrières, effet cumulé des files d'attente | Caparéseau (consultation par poste) ; carte des zones en contrainte (rouge, gris, blanc) ; code poste dans le registre national | |
| Réseau HTB (RTE) | au-delà de 17 MW | liste des sites RTE (sans coordonnées) ; capacité HTB dans Caparéseau (feu tricolore) | |

**Conséquence pour le modèle de données.** Le critère « à moins de 5 km d'un poste source avec capacité » est surtout pertinent pour les projets en HTA, au-delà de 250 kVA. Pour les toitures raccordées en BT, il faut regarder le poste HTA/BT, et aucune donnée publique de capacité n'existe à ce niveau.

Il est plus fiable de rattacher chaque commune à ses postes sources observés dans le registre national (`codeINSEECommune` × `posteSource`) que de raisonner par distance à vol d'oiseau.

Références : [arrêté du 9 juin 2020, art. 24 (Légifrance)](https://www.legifrance.gouv.fr/loda/article_lc/LEGIARTI000042036956/2026-06-13) · [arrêté du 23 avril 2008, abrogé (Légifrance)](https://www.legifrance.gouv.fr/loda/id/JORFTEXT000018698004) · [photovoltaique.info, seuils (13/04/2026)](https://www.photovoltaique.info/fr/realiser-une-installation/raccordement/bien-choisir-sa-puissance-de-raccordement/connaitre-les-seuils-techniques-et-reglementaires/) · [photovoltaique.info, 100 à 500 kW](https://www.photovoltaique.info/fr/realiser-une-installation/raccordement/bien-choisir-sa-puissance-de-raccordement/quelles-conditions-de-raccordement-entre-100-et-500-kw/) · [photovoltaique.info, HTA (17/02/2026)](https://www.photovoltaique.info/fr/realiser-une-installation/raccordement/raccordement-en-hta/conditions-specifiques-en-hta/) · [photovoltaique.info, quote-part S3REnR](https://www.photovoltaique.info/fr/tarifs-dachat-et-autoconsommation/couts-reglementaires/couts-de-raccordement-au-reseau/installations-250-kva-et-s3renr/) · [CRE, S3REnR, art. D. 342-22](https://CRE.fr/fileadmin/Edito/Electricite/LES_SCHEMAS_REGIONAUX_DE_RACCORDEMENT.pdf) · [photovoltaique.info, outils réseau (06/10/2026)](https://www.photovoltaique.info/fr/tarifs-dachat-et-autoconsommation/couts-reglementaires/couts-de-raccordement-au-reseau/outils-de-simulation-du-reseau/) · [photovoltaique.info, AO Petit PV](https://www.photovoltaique.info/fr/tarifs-dachat-et-autoconsommation/appels-doffres/appel-doffres-simplifie-100-500-kwc/principes-et-conditions-deligibilite/) · [AO Petit PV, résultats (15/10/2026)](https://www.photovoltaique.info/fr/tarifs-dachat-et-autoconsommation/appels-doffres/appel-doffres-simplifie-100-500-kwc/resultats/) · [reseaux.photovoltaique.info, capacités](https://reseaux.photovoltaique.info/fr/decrypter-le-jeu-dacteurs/planification-des-reseaux-publics/donnees-et-diagnostic/donnees-sur-les-capacites-daccueil/)

---

## 3. Réseau électrique

### Portail ODRÉ – Open Data Réseaux Énergies (`odre`)
- **Producteur** : plateforme commune de RTE, NaTran (ex-GRTgaz), Teréga, Enedis, Agence ORE et autres. Pour l'électricité, les jeux sont publiés par RTE, Enedis, EDF SEI et les ELD.
- **Couverture** : France, métropole et ZNI selon les jeux.
- **Contenu utile** : 184 jeux au 1/12/2026. Jeux utiles ici :
  - registre national des installations ;
  - installations de moins de 36 kW par IRIS ;
  - sites et lignes RTE ;
  - projets en développement ;
  - facteurs de charge solaires ;
  - parc régional éolien et solaire.
  - **Aucun jeu de capacités d'accueil S3REnR.**
- **Entités alimentées** : Installation de production, Poste électrique, Ligne électrique, Capacité réseau (indirectement), Ensoleillement (facteurs de charge).
- **Géométrie** : selon les jeux. **Les jeux RTE n'ont plus de géométrie.**
- **Clés de jointure** : selon les jeux (code poste, code INSEE, code IRIS, code EIC).
- **Mise à jour** : par jeu (mensuelle pour le registre).
- **Accès et format** : API Opendatasoft v2.1 (`/api/explore/v2.1/catalog/datasets/{id}/records` et `/exports`) ; exports CSV, JSON, GeoJSON, Parquet. Connexions instables observées (resets) : prévoir des reprises.
- **Licence** : Licence Ouverte v2.0 (Etalab) pour 183 jeux sur 184. Obligation : citer la source et la date de mise à jour.
- **Limites connues** : pas de capacités d'accueil ; pas de géométrie RTE depuis 2025.
- **Priorité** : P0, car il héberge le registre et la table de référence des codes postes.
- **Références** : https://opendata.reseaux-energies.fr/ · API https://opendata.reseaux-energies.fr/api/explore/v2.1/catalog/datasets
- **Confiance** : élevée

### Sites électriques RTE et points de piquage (`rte-sites`)
- **Producteur** : RTE, sur ODRÉ.
- **Couverture** : France métropolitaine. Tous les sites dont RTE est propriétaire ou copropriétaire, plus les sites non RTE où aboutit une ligne RTE. Cela inclut donc les **postes sources Enedis** : par exemple ST-CERE (`SSCER`), RISCLE (`RISCL`), AIGUES-MORTES (`A.MOR`), tous présents.
- **Contenu utile** : champs `code_poste`, `nom_poste`, `fonction`, `etat`, `tension` (tension la plus élevée du site) et `departement`. Répartition :
  - 4 164 « Poste de transformation » en exploitation ;
  - 68 en « ACCORD ADMINISTRATIF » (projets autorisés) ;
  - 803 « Point de piquage » en exploitation et 7 en projet.
- **Entités alimentées** : Poste électrique, sans géométrie.
- **Géométrie** : **aucune**. RTE indique avoir « fait évoluer l'accès aux données GPS des infrastructures du réseau public de transport pour des raisons de sécurité publique ».
- **Clés de jointure** : `code_poste` (5 caractères, nomenclature RTE), identique à `posteSource` du registre national et au code poste de Caparéseau ; `departement` (libellé, pas un code).
- **Mise à jour** : jeu daté « au 16 juin 2026 » (modifié le 16/06/2026).
- **Accès et format** : API et exports ODRÉ ; 5 042 lignes.
- **Licence** : Licence Ouverte v2.0 (Etalab).
- **Limites connues** :
  - pas de coordonnées ni de commune ;
  - pas de puissance de transformation ;
  - le libellé de département doit être normalisé.
- **Priorité** : P0. C'est la table de référence des postes (codes et tensions), à géolocaliser par d'autres sources.
- **Références** : https://opendata.reseaux-energies.fr/explore/dataset/postes-electriques-rte/ · retrait des coordonnées : https://teamopendata.org/t/des-infos-du-travail-en-cours-drte-sur-les-goemetries-des-lignes-electriques-capareseaux/4809 et https://www.data.gouv.fr/reuses/la-carte-interactive-du-reseau-electrique-rte-pour-les-professionnels
- **Confiance** : élevée

### Lignes aériennes et souterraines RTE – nouveau découpage (`rte-lignes`)
- **Producteur** : RTE, sur ODRÉ.
- **Couverture** : France métropolitaine, réseau public de transport (63 à 400 kV).
- **Contenu utile** : `type_ouvrage`, `code_ligne` (identifiant de liaison de transit, ex. `CHAFAL42CZELL`), `nom_ligne`, `etat`, `tension`, `nombre_circuit`, codes et noms des lignes 2 à 5 sur pylônes partagés, `source`. 9 221 tronçons aériens et 3 825 souterrains.
- **Entités alimentées** : Ligne électrique, sans géométrie.
- **Géométrie** : **aucune exposée dans le schéma**, contrairement aux versions antérieures.
- **Clés de jointure** : `code_ligne` ; les noms des liaisons citent les postes d'extrémité, sans code poste séparé.
- **Mise à jour** : « au 16 juin 2026 ».
- **Accès et format** : API et exports ODRÉ.
- **Licence** : Licence Ouverte v2.0 (Etalab).
- **Limites connues** : sans géométrie, le jeu sert peu à la prospection. Les tracés aériens HTB restent dans la BD TOPO de l'IGN (classe `ligne_electrique`, voir `bdtopo-energie`).
- **Priorité** : P2, car il est peu utile sans tracé.
- **Références** : https://opendata.reseaux-energies.fr/explore/dataset/lignes-aeriennes-rte-nv/ · https://opendata.reseaux-energies.fr/explore/dataset/lignes-souterraines-rte-nv/
- **Confiance** : élevée

### Caparéseau – capacités d'accueil des S3REnR (`capareseau`)
- **Producteur** : RTE, éditeur du site, avec les gestionnaires de réseaux de distribution.
- **Couverture** : France métropolitaine continentale. L'index d'autocomplétion du site recense 3 116 postes, dont **360 en Occitanie** ; niveaux affichés HTA, HTA/HTB1, HTB1.
- **Contenu utile** : fiche par poste, avec la commune, le S3REnR et une date « mis à jour le ». Sections de la fiche :
  - « Suivi des EnR » : puissance EnR déjà raccordée ; puissance des projets EnR en développement (file d'attente) ; capacité d'accueil réservée au titre du S3REnR qui reste à affecter ;
  - « Capacité d'accueil du réseau public de transport » : dans et hors S3REnR, avec un feu tricolore de saturation HTB ;
  - « Capacité d'accueil du réseau public de distribution », pour un ou deux GRD par poste, et pour la distribution HTB : notamment la **capacité de transformation HTB/HTA restante**, qui ne tient compte ni de la file d'attente ni de la capacité réservée restante.
  - Le code source de la page utilise des codes internes `INFO_NA`, `INFO_FAS3R`, `INFO_ESS3R`, dont le sens exact n'est pas vérifié.
- **Entités alimentées** : Capacité réseau, Poste électrique.
- **Géométrie** : points des postes et lignes sur la carte du site (fond OSM), sans téléchargement.
- **Clés de jointure** : code poste à 5 caractères, identique au registre national (`posteSource`) et à RTE (`code_poste`).
- **Mise à jour** : mensuelle selon Hespul/photovoltaique.info ; date affichée par poste. Les capacités sont indicatives et « pas engageantes pour les gestionnaires ».
- **Accès et format** :
  - consultation web uniquement ; **aucun export ni API documentés** ;
  - le site fonctionne avec des fichiers internes chargés par la carte, non prévus pour la réutilisation ;
  - le jeu « Capacité d'accueil du réseau électrique » de la DDT 45 sur data.gouv.fr n'en est qu'un extrait cartographique simplifié et ancien.
- **Licence** : **pas de licence ouverte.** Mentions légales :
  - « Les données publiées […] sont publiques et leur réutilisation est permise sous réserve de mentionner la source » ;
  - mais « aucune licence, ni aucun autre droit sauf celui de consulter les informations, n'est conféré » ;
  - et l'utilisation d'un contenu suppose « l'autorisation préalable et écrite de RTE » ;
  - le pied de page indique en outre : « Données administratives © IGN Paris 2002 Licence n°2220 - copie et reproduction interdite ».
- **Limites connues** :
  - pas de données en masse ;
  - données indicatives, à l'instant T, sans historique ;
  - capacité réservée S3REnR différente de la capacité technique ;
  - une version « allégée » remise en ligne en 2025 après retrait des localisations (fil #TeamOpenData, non officiel).
- **Priorité** : **P0.** C'est la seule source publique de capacité par poste source, mais elle est juridiquement fragile pour une réutilisation en masse. Une autorisation écrite de RTE est recommandée avant toute intégration.
- **Références** : https://www.capareseau.fr/ · https://www.capareseau.fr/region/76 · https://www.capareseau.fr/mentions-legales · https://reseaux.photovoltaique.info/fr/decrypter-le-jeu-dacteurs/planification-des-reseaux-publics/donnees-et-diagnostic/donnees-sur-les-capacites-daccueil/ · https://www.data.gouv.fr/datasets/capacite-dacceuil-du-reseau-electrique
- **Confiance** : moyenne. Le contenu et les conditions sont vérifiés ; la sémantique exacte des champs internes ne l'est pas.

### Carte des zones en contrainte pour les nouveaux projets EnR, Enedis et RTE (`enedis-zones-contrainte`)
- **Producteur** : Enedis, avec RTE.
- **Couverture** : France métropolitaine, zone de desserte Enedis.
- **Contenu utile** : statut par **poste source** :
  - rouge : « pas de capacité disponible avant au moins 5 ans » ;
  - gris : capacité possiblement restante ;
  - blanc : zones des ELD, sans données Enedis.
  - Le statut tient compte des projets raccordés, en file d'attente, et des travaux S3REnR.
  - Environ 10 % du territoire est en rouge (point presse Enedis/RTE du 15/07/2026).
- **Entités alimentées** : Capacité réseau.
- **Géométrie** : zones de desserte des postes sources (polygones visualisés).
- **Clés de jointure** : non vérifié (probablement poste source).
- **Mise à jour** : « régulièrement » selon Enedis/RTE ; présentée en juillet 2026.
- **Accès et format** : visualisation sur Open services, qui redirige vers observatoire.enedis.fr (page bloquée par Cloudflare le 1/12/2026). **Aucun jeu correspondant dans le catalogue opendata.enedis.fr** au 1/12/2026 ; téléchargement non vérifié.
- **Licence** : non vérifiée.
- **Limites connues** : information binaire, rouge ou gris ; ne couvre pas les ELD.
- **Priorité** : P1 ; P0 si un téléchargement sous licence ouverte est obtenu, car ce serait l'alternative la plus propre à Caparéseau pour le filtre « avec capacité ».
- **Références** : https://openservices.enedis.fr/service/carte-zones-contrainte-projets-enr/ · https://www.banquedesterritoires.fr/raccordement-des-energies-renouvelables-10-du-territoire-francais-deja-sature · https://www.photovoltaique.info/fr/actualites/detail/publication-de-la-carte-des-zones-en-contrainte-pour-le-raccordement-de-nouvelles-installations-enr/
- **Confiance** : moyenne

### Enedis – Postes électriques HTA/BT (`enedis-postes-htabt`)
- **Producteur** : Enedis.
- **Couverture** : zone de desserte Enedis, soit environ 92 % des communes : 32 173 sur 34 920 selon l'Agence ORE.
- **Contenu utile** :
  - points des postes de distribution publique HTA/BT ;
  - attributs administratifs seulement : `code_iris`, `nom_iris`, `code_commune`, `nom_commune`, `code_epci`, `code_departement`, `code_region`, `x`, `y`.
  - **Ni puissance du transformateur, ni identifiant, ni capacité.**
- **Entités alimentées** : Poste électrique.
- **Géométrie** : point (RGF93).
- **Clés de jointure** : codes INSEE commune, IRIS, EPCI, département et région ; pas d'identifiant du poste.
- **Mise à jour** : semestrielle ; dernière le **03/07/2026**.
- **Accès et format** :
  - nouveau portail data-fair (Koumoul), avec 135 jeux Enedis ;
  - API `https://opendata.enedis.fr/data-fair/api/v1/datasets/poste-electrique` (`/lines`, exports) ;
  - l'ancienne API Opendatasoft n'est plus que partiellement compatible ;
  - 976 678 objets.
- **Licence** : Licence Ouverte v2.0. Données « à titre purement indicatif », sans dispense des procédures DT-DICT.
- **Limites connues** : sans puissance ni capacité, la donnée ne sert que de proxy de proximité au réseau BT.
- **Priorité** : P1. Utile pour les toitures en BT (distance au poste HTA/BT), sans dire s'il reste de la capacité.
- **Références** : https://opendata.enedis.fr/ · https://opendata.enedis.fr/data-fair/api/v1/datasets/poste-electrique · https://www.data.gouv.fr/datasets/postes-electriques-postes-hta-bt
- **Confiance** : élevée

### Enedis – Lignes HTA aériennes et souterraines (`enedis-lignes-hta`)
- **Producteur** : Enedis.
- **Couverture** : zone Enedis.
- **Contenu utile** : segments de lignes HTA, aériennes (`reseau-hta`, 1 036 732 segments) et souterraines (`reseau-souterrain-hta`, 1 863 552 segments). Attributs administratifs seulement : IRIS, commune, EPCI, département, région. **Pas d'identifiant de départ, pas de poste source d'origine, pas de section, pas de capacité.**
- **Entités alimentées** : Ligne électrique.
- **Géométrie** : polylignes segmentées (EPSG 2154 à la source).
- **Clés de jointure** : codes INSEE et IRIS.
- **Mise à jour** : semestrielle ; dernière le **03/07/2026**.
- **Accès et format** : API data-fair et exports (GeoJSON, CSV, etc.) ; volumineux.
- **Licence** : Licence Ouverte v2.0.
- **Limites connues** : impossible de reconstituer les départs HTA ni de les rattacher à un poste source sans travail topologique.
- **Priorité** : P1, pour la distance au réseau HTA des projets de plus de 250 kVA.
- **Références** : https://opendata.enedis.fr/data-fair/api/v1/datasets/reseau-hta · https://opendata.enedis.fr/data-fair/api/v1/datasets/reseau-souterrain-hta
- **Confiance** : élevée

### Enedis – Lignes BT aériennes et souterraines (`enedis-lignes-bt`)
- **Producteur** : Enedis.
- **Couverture** : zone Enedis.
- **Contenu utile** : segments BT aériens (`reseau-bt`, 3 932 896 segments) et souterrains (`reseau-souterrain-bt`, 7 389 691 segments), avec attributs administratifs seulement.
- **Entités alimentées** : Ligne électrique.
- **Géométrie** : polylignes.
- **Clés de jointure** : codes INSEE et IRIS.
- **Mise à jour** : semestrielle ; derniers millésimes du 06/07/2026 (aérien) et du 07/07/2026 (souterrain).
- **Accès et format** : API data-fair et exports.
- **Licence** : Licence Ouverte v2.0.
- **Limites connues** : pas de capacité ; volume très élevé.
- **Priorité** : P2. La distance au poste HTA/BT suffit pour un premier tri.
- **Références** : https://opendata.enedis.fr/data-fair/api/v1/datasets/reseau-bt · https://opendata.enedis.fr/data-fair/api/v1/datasets/reseau-souterrain-bt
- **Confiance** : élevée

### Enedis – Position des poteaux HTA et BT (`enedis-poteaux`)
- **Producteur** : Enedis.
- **Couverture** : zone Enedis.
- **Contenu utile** : 6 261 000 poteaux.
- **Entités alimentées** : Ligne électrique (support).
- **Géométrie** : point.
- **Clés de jointure** : codes INSEE.
- **Mise à jour** : semestrielle ; dernière le 07/07/2026.
- **Accès et format** : API data-fair.
- **Licence** : **ODbL**, et non Licence Ouverte. Partage à l'identique des bases dérivées.
- **Limites connues** : peu utile pour le solaire.
- **Priorité** : P2, à éviter à cause du piège de licence.
- **Références** : https://opendata.enedis.fr/data-fair/api/v1/datasets/position-geographique-des-poteaux-hta-et-bt
- **Confiance** : élevée

### Postes sources de distribution : lacune (`postes-sources-gap`)
- **Producteur** : Enedis, Agence ORE et EDF SEI.
- **Couverture** : sans objet. Ce n'est pas une source mais une **lacune**.
- **Contenu utile** :
  - **Enedis** : aucun jeu « postes sources » dans le catalogue (135 jeux Enedis ; le slug `poste-source` renvoie 404). Des copies anciennes ou locales existent sur data.gouv.fr : CA du Puy-en-Velay (2024, sans licence) et DDT 43 (Licence Ouverte).
  - **Agence ORE** : le jeu `postes-source` répond « n'est pas accessible publiquement. Veuillez vous connecter ».
  - **EDF SEI** (ZNI) : jeu `postes-sources` sans données, avec la mention « mises à jour afin de renforcer la sécurité publique ».
- **Entités alimentées** : Poste électrique (manquant).
- **Géométrie** : sans objet.
- **Clés de jointure** : sans objet.
- **Mise à jour** : constat au 1/12/2026.
- **Accès et format** : sans objet.
- **Licence** : sans objet.
- **Limites connues** : la date exacte de retrait chez Enedis n'est pas documentée (non vérifié).
- **Priorité** : P0, car c'est la lacune à combler pour la requête de référence, via `bdtopo-energie` et `osm-power`.
- **Références** : https://opendata.agenceore.fr/data-fair/api/v1/datasets/postes-sources · https://www.data.gouv.fr/datasets/postes-sources-distribution · https://www.data.gouv.fr/datasets/postes-sources-denedis-en-haute-loire
- **Confiance** : élevée pour le constat

### BD TOPO – Postes de transformation et lignes électriques (`bdtopo-energie`)
- **Producteur** : IGN. Les lignes viennent de RTE (`sources` = « RTE 2024 », « RTE 2022 ») ; une partie des postes vient de Strasbourg Électricité Réseaux (« SER 2020 »).
- **Couverture** : France.
- **Contenu utile** :
  - `poste_de_transformation` : 4 133 polygones d'enceintes ; seulement **202 nommés** (`toponyme`), surtout en Alsace ; attributs `importance`, `etat_de_l_objet`, `sources`, `identifiants_sources`.
  - `ligne_electrique` : 14 486 objets, avec `voltage`, `gestionnaire` et `siren_gestionnaire` (RTE 444619258).
  - La BD CARTO V5 contient aussi des lignes électriques (édition du 15/03/2026).
- **Entités alimentées** : Poste électrique, Ligne électrique.
- **Géométrie** : MultiSurface pour les postes, ligne pour les lignes.
- **Clés de jointure** : `cleabs` ; aucun code poste RTE. Le rapprochement avec les codes à 5 caractères demande un appariement spatial avec OSM ou une inférence.
- **Mise à jour** : BD TOPO trimestrielle (date de l'édition non vérifiée).
- **Accès et format** : WFS Géoplateforme `https://data.geopf.fr/wfs/ows`, couches `BDTOPO_V3:poste_de_transformation` et `BDTOPO_V3:ligne_electrique` (pages de 5 000 objets) ; téléchargement en masse de la BD TOPO.
- **Licence** : Licence Ouverte 2.0 (IGN, données ouvertes ; non revérifiée sur la fiche du produit).
- **Limites connues** : postes non identifiés ; lignes HTA et BT absentes. On ignore si les postes sources Enedis sont tous présents (4 133 polygones pour 4 164 postes de transformation RTE en exploitation).
- **Priorité** : **P0**, comme seule géométrie ouverte (Licence Ouverte) des enceintes de postes HTB.
- **Références** : https://data.geopf.fr/wfs/ows?SERVICE=WFS&VERSION=2.0.0&REQUEST=DescribeFeatureType&TYPENAMES=BDTOPO_V3:poste_de_transformation
- **Confiance** : moyenne

### OpenStreetMap – réseau électrique, postes avec `ref:FR:RTE` (`osm-power`)
- **Producteur** : contributeurs OpenStreetMap.
- **Couverture** : mondiale ; postes RTE largement cartographiés en France (non quantifié : taginfo France et Overpass inaccessibles le 1/12/2026).
- **Contenu utile** :
  - `power=substation` avec `ref:FR:RTE`, le code RTE à 5 caractères (ex. `RECOU`), et `ref:FR:RTE_nom` ;
  - `voltage` (ex. `400000;225000;63000`), `substation=transmission/distribution`, `operator` ;
  - `ref:FR:gdo` pour certains postes HTA/BT ;
  - lignes `power=line` avec tension.
- **Entités alimentées** : Poste électrique, Ligne électrique.
- **Géométrie** : polygones ou points des postes, lignes.
- **Clés de jointure** : `ref:FR:RTE`, identique à `code_poste` RTE, au code Caparéseau et au `posteSource` du registre.
- **Mise à jour** : continue.
- **Accès et format** : extraits Geofabrik, Overpass, planet.
- **Licence** : **ODbL 1.0.** Attribution, et partage à l'identique de toute base dérivée diffusée. Une base qui « mélange » OSM et d'autres données et qui est rendue publique ou servie à des tiers peut devoir être publiée en ODbL.
- **Limites connues** : exhaustivité non garantie ; une partie des tags provient d'imports RTE anciens (`source=data.gouv.fr:RTE - 04/2017`).
- **Priorité** : P0, technique : c'est le meilleur pont entre le code poste et sa localisation. Le risque juridique est élevé.
- **Références** : https://wiki.openstreetmap.org/wiki/Key:ref:FR:RTE · https://wiki.openstreetmap.org/wiki/FR:Tag:power%3Dsubstation · https://www.openstreetmap.org/copyright
- **Confiance** : moyenne

### Agence ORE – Distributeurs d'électricité et de gaz par commune (`ore-grd-commune`)
- **Producteur** : Agence ORE (association des gestionnaires de réseaux de distribution).
- **Couverture** : France. 34 920 enregistrements de communes, référentiel INSEE au 01/01/2025.
- **Contenu utile** :
  - `grd_elec`, `grd_elec_eic`, `code_grd_elec_1`, `code_grd_elec_2` (communes à deux GRD), `grd_gaz`, `code_insee_commune`, `epci`, `geom`.
  - 110 distributeurs d'électricité distincts.
  - **Enedis : 32 173 communes (92,1 %).** ELD principales : Strasbourg Électricité Réseaux (375), SRD (279), Gérédis (273), SICAE Oise (240)…
  - **Occitanie : 4 335 communes Enedis sur 4 446 ; 111 communes en ELD** : Coopérative de Saint-Martin-de-Londres (59), OYA Énergies (28), régies municipales de l'Ariège, des Pyrénées-Orientales, etc.
  - Référentiel associé `referentiel-distributeurs-denergie` : 135 distributeurs, avec code EIC.
- **Entités alimentées** : Unité administrative × gestionnaire de réseau (attribut de Capacité réseau).
- **Géométrie** : contour communal (`geom`).
- **Clés de jointure** : code INSEE commune ; code EIC du GRD, identique à `codeGestionnaire` du registre.
- **Mise à jour** : irrégulière ; dernière le 19/04/2026 (data.gouv.fr indique le 07/10/2025, ressource du 17/12/2025).
- **Accès et format** : API data-fair `https://opendata.agenceore.fr/data-fair/api/v1/datasets/distributeurs-denergie-par-commune` ; CSV d'environ 5,7 Mo.
- **Licence** : Licence Ouverte v2.0.
- **Limites connues** : maille communale ; le cas des communes à deux distributeurs reste à traiter.
- **Priorité** : P1. Permet de savoir qui raccorde, de repérer les zones blanches de la carte des contraintes, et de sortir les ELD des règles propres à Enedis.
- **Références** : https://opendata.agenceore.fr/data-fair/api/v1/datasets/distributeurs-denergie-par-commune · https://www.data.gouv.fr/datasets/distributeurs-de-gaz-et-delectricite-par-commune
- **Confiance** : élevée

### ELD – exemple de données plus fines que le poste source : SRD (Vienne) (`srd-delai-bt`)
- **Producteur** : SRD, ELD de la Vienne, diffusé via le portail de l'Agence ORE.
- **Couverture** : zone de desserte SRD (279 communes).
- **Contenu utile** : « Délai estimatif de raccordement producteur BT supérieur à 36 kVA » pour 588 tronçons BT, champ `elongation` :
  - `<1` : 227 tronçons ;
  - `1-2` : 26 ;
  - `2-3` : 88 ;
  - `>3` : 109 ;
  - `SansObjet` : 138.
  - Unité supposée en années (non vérifié).
  - SRD publie aussi sa file d'attente par filière et les EnR raccordées par IRIS.
- **Entités alimentées** : Capacité réseau (BT).
- **Géométrie** : `geo_shape` des tronçons.
- **Clés de jointure** : spatiale.
- **Mise à jour** : 30/11/2026 (date de moissonnage par l'Agence ORE).
- **Accès et format** : API data-fair Agence ORE ; source `srd.opendatasoft.com`.
- **Licence** : Licence Ouverte v2.0. Attention : certains jeux SRD voisins sont en **ODbL** (puissance et énergie EnR par IRIS).
- **Limites connues** : couvre une seule ELD ; **aucun équivalent Enedis public**.
- **Priorité** : P2. Montre qu'une donnée BT ouverte est possible ; utile en Vienne seulement.
- **Références** : https://opendata.agenceore.fr/data-fair/api/v1/datasets/reseau-bt-delai-prod-racc-2 · https://srd.opendatasoft.com/explore/dataset/reseau-bt-delai-prod-racc/
- **Confiance** : moyenne

### Outils Enedis sur compte : cartographie des capacités et « Tester mon raccordement » (`enedis-outils-compte`)
- **Producteur** : Enedis.
- **Couverture** : zone Enedis.
- **Contenu utile** :
  - **Cartographie des capacités** : capacité d'accueil restante BT et HTA, en injection et en soutirage, « actualisée mensuellement », par bâtiment ou zone de desserte. Import CSV possible jusqu'à 1 000 projets.
  - **Tester mon raccordement** : complexité du raccordement jusqu'à 2 MW, en BT et en HTA ; coût estimé seulement pour les raccordements simples jusqu'à 36 kVA.
- **Entités alimentées** : Capacité réseau.
- **Géométrie** : non applicable (outil).
- **Clés de jointure** : adresse ou position.
- **Mise à jour** : mensuelle pour la cartographie.
- **Accès et format** : **espace client Enedis**, compte gratuit pour entreprises et collectivités. Hors champ de cette recherche : aucun compte n'a été créé.
- **Licence** : non vérifiée ; il ne s'agit **pas d'open data**.
- **Limites connues** : résultats indicatifs ; usage en masse et réutilisation probablement exclus (non vérifié).
- **Priorité** : P2 pour Radianz, sauf si un client fournit son propre accès.
- **Références** : https://www.photovoltaique.info/fr/tarifs-dachat-et-autoconsommation/couts-reglementaires/couts-de-raccordement-au-reseau/outils-de-simulation-du-reseau/ · https://mon-compte-entreprise.enedis.fr/cartographie-capacites-reseau
- **Confiance** : moyenne, d'après la description de photovoltaique.info

---

## 4. Installations de production existantes et files d'attente

### Registre national des installations de production et de stockage d'électricité (`registre-national-prod`)
- **Producteur** : RTE, au titre de l'article L142-9-1 du code de l'énergie, avec Enedis, EDF SEI et les ELD (liste nominative des ELD dans la fiche).
- **Couverture** : France métropolitaine et ZNI.
- **Contenu utile** :
  - **Identification et localisation** : `nomInstallation` (souvent « Confidentiel »), `codeEICResourceObject` (ex. `17W000002521173Z`), `codeIRIS`, `codeINSEECommune`, `codeEPCI`, `codeIRISCommuneImplantation`, `codeINSEECommuneImplantation`.
  - **Raccordement** : `codeS3RENR`, **`posteSource` (code à 5 caractères)**, `tensionRaccordement` (BT, HTA, 63 kV…), `modeRaccordement`.
  - **Dates** : `dateRaccordement`, `dateMiseEnService`, `dateDeraccordement`.
  - **Technique** : `codeFiliere` (`SOLAI`), `codeTechnologie` (`PHOTV`), `puisMaxInstallee` et `puisMaxRac` (kW), `productible`, `regime`.
  - **Gestionnaire** : `codeGestionnaire` (EIC) et `gestionnaire`.
  - **Énergie** : `energieAnnuelleGlissanteInjectee`, etc.
  - **Granularité** :
    - installations individuelles à partir de 36 kW ;
    - installations de moins de 36 kW **agrégées** en lignes « Agrégation des installations de moins de 36KW », par IRIS, commune ou EPCI selon les cas observés, avec `nbInstallations`.
  - 143 712 lignes au 30/09/2026.
  - Occitanie : 17 073 installations solaires individuelles, dont 16 873 avec `posteSource`.
- **Entités alimentées** : Installation de production, Poste électrique (via le code), Capacité réseau (puissance raccordée par poste).
- **Géométrie** : **aucune** ; maille IRIS ou commune.
- **Clés de jointure** : `posteSource` (code RTE et Caparéseau) ; codes INSEE et IRIS ; EIC du GRD (Agence ORE). **Pas de SIREN ni d'adresse.**
- **Mise à jour** : **mensuelle** (`accrualperiodicity` = Mensuelle). Version courante « au 30/09/2026 », modifiée le 13/10/2026 ; millésimes annuels au 31/12 de 2017 à 2025 (celui de 2025 publié le 02/03/2026). Le jeu est marqué « HVD » (jeu de forte valeur).
- **Accès et format** : API et exports ODRÉ ; copies sur le portail Enedis (« au 31/08/2026 ») et sur celui de l'Agence ORE.
- **Licence** : Licence Ouverte v2.0 (Etalab).
- **Limites connues** :
  - pas de position ;
  - noms souvent masqués ;
  - `puisMaxInstallee` semble correspondre à la puissance crête : 886 installations en BT de 250 à 500 kW ont une puissance de raccordement moyenne de 240 kW (non vérifié) ;
  - l'agrégation des petites installations empêche tout rattachement à une toiture.
- **Priorité** : **P0.** Il donne, pour les communes, le lien entre poste source et installations et la puissance déjà raccordée. Il permet d'exclure les sites déjà équipés de 36 kW ou plus par recoupement avec le nom et la commune.
- **Références** : https://opendata.reseaux-energies.fr/explore/dataset/registre-national-installation-production-stockage-electricite-agrege/ · https://opendata.reseaux-energies.fr/api/explore/v2.1/catalog/datasets/registre-national-installation-production-stockage-electricite-agrege
- **Confiance** : élevée

### Nombre d'installations de moins de 36 kW par IRIS (`registre-iris-36kw`)
- **Producteur** : RTE, Enedis, EDF SEI et ELD, sur ODRÉ.
- **Couverture** : France.
- **Contenu utile** : `codeIRIS`, `codeINSEEcommune`, `nbInstallations`. Publication imposée par l'arrêté du 7 juillet 2016. 68 866 lignes au 31/12/2025.
- **Entités alimentées** : Installation de production (agrégée).
- **Géométrie** : aucune (maille IRIS).
- **Clés de jointure** : code IRIS, code INSEE.
- **Mise à jour** : deux fois par an ; millésime au 31/12/2025, publié le 11/03/2026.
- **Accès et format** : ODRÉ.
- **Licence** : Licence Ouverte v2.0.
- **Limites connues** : comptage seulement ; essentiellement résidentiel.
- **Priorité** : P2.
- **Références** : https://opendata.reseaux-energies.fr/explore/dataset/nombre-installation-production-stockage-electricite-3112025/
- **Confiance** : élevée

### OpenPVMapper – base nationale ouverte des installations PV en toiture (`openpvmapper`)
- **Producteur** : Gabriel Kasmi et contributeurs (dépôt Zenodo). Base issue de :
  - DeepPVMapper, détection par IA sur la BD ORTHO de l'IGN ;
  - OpenStreetMap ;
  - FRPV, probabilité par parcelle cadastrale ;
  - corrections manuelles.
- **Couverture** : France métropolitaine. **1 135 850 installations**, environ **15,0 GWc** estimés.
- **Contenu utile** : `array_id`, `insee`, `dpt`, **`rnb_id`** (identifiant du Référentiel national des bâtiments, quand l'appariement existe), `sources` (DPVM, OSM, FRPV, correction), `surface` (m²), `tilt`, `azimuth`, `kWp`, `frpv_proba`. Les détections brutes sont disponibles par département et par millésime.
- **Entités alimentées** : Installation de production, Toiture (occupée), Bâtiment (via le RNB).
- **Géométrie** : polygones (EPSG:4326).
- **Clés de jointure** : `rnb_id`, code INSEE.
- **Mise à jour** : juillet 2026 (Zenodo du 24/07/2026). Fréquence future non vérifiée.
- **Accès et format** : GeoJSON zippés : enriched environ 298 Mo, raw environ 651 Mo, latest-dpvm environ 59 Mo. Code de reproduction sur GitHub.
- **Licence** : **CC-BY** (4.0 sur Zenodo). **Point d'attention** : la base intègre des objets OSM (ODbL) ; la compatibilité CC-BY/ODbL de la partie issue d'OSM n'est pas claire.
- **Limites connues** :
  - précision globale d'environ 74-75 % ; 71,5 % avec une seule source, 96,9 % avec deux, 98,2 % avec trois ;
  - 430 940 installations (38 %) corroborées par au moins deux sources ;
  - millésimes d'orthophotos variables ;
  - les ombrières de parking ne sont probablement pas couvertes (base « rooftop » ; non vérifié).
- **Priorité** : **P0** pour le critère « sans panneaux » sur les toitures, comme référence de base et jeu de validation de la détection maison.
- **Références** : https://zenodo.org/records/21534856 · https://zenodo.org/records/21611312 · descripteur cité : https://arxiv.org/abs/2607.25153 (non consulté)
- **Confiance** : moyenne. Métadonnées vérifiées ; contenu non téléchargé.

### BDAPPV – jeu d'images aériennes annotées et métadonnées d'installations (`bdappv`)
- **Producteur** : Kasmi, Saint-Drenan, Trebosc, Jolivet, Leloux, Sarr et Dubus (Mines Paris, RTE, BDPV…). Métadonnées issues de la base associative BDPV.
- **Couverture** : France (installations surtout résidentielles).
- **Contenu utile** :
  - métadonnées de plus de 28 000 installations ;
  - 13 303 masques sur images Google et 7 686 sur images IGN ;
  - environ 8 000 installations avec métadonnées appariées (puissance, orientation, inclinaison…).
- **Entités alimentées** : Installation de production, Imagerie (jeu d'entraînement).
- **Géométrie** : masques sur imagettes.
- **Clés de jointure** : faibles.
- **Mise à jour** : 2022-2023 (version du 25/11/2022 ; article dans Scientific Data en 2023).
- **Accès et format** : Zenodo (`bdappv.zip` environ 8,2 Go ; `data.zip`).
- **Licence** : CC-BY 4.0 annoncé. **Risque** : les images Google sont soumises aux conditions de Google (non vérifiées).
- **Limites connues** : peu représentatif des grandes toitures tertiaires ; ancien.
- **Priorité** : P2, comme données d'entraînement.
- **Références** : https://zenodo.org/records/7358126 · https://www.nature.com/articles/s41597-023-01951-4
- **Confiance** : moyenne

### OpenStreetMap – générateurs et centrales solaires (`osm-solar`)
- **Producteur** : contributeurs OSM.
- **Couverture** : mondiale. 6 326 257 objets `generator:source=solar` dans le monde au 01/12/2026 (taginfo). Nombre en France non vérifié.
- **Contenu utile** : `power=generator` avec `generator:source=solar`, `generator:output:electricity`, `generator:method=photovoltaic` ; `power=plant` avec `plant:source=solar`.
- **Entités alimentées** : Installation de production.
- **Géométrie** : polygones ou points.
- **Clés de jointure** : spatiale.
- **Mise à jour** : continue.
- **Accès et format** : Geofabrik, Overpass.
- **Licence** : **ODbL** (partage à l'identique).
- **Limites connues** : exhaustivité très hétérogène ; puissance rarement renseignée.
- **Priorité** : P1, en complément d'OpenPVMapper ; licence à isoler.
- **Références** : https://taginfo.openstreetmap.org/api/4/tag/stats?key=generator:source&value=solar · https://www.openstreetmap.org/copyright
- **Confiance** : moyenne

### Installations photovoltaïques au sol, IGN (`ign-pv-sol`)
- **Producteur** : IGN. Détection par IA, puis corrections par des photo-interprètes ; informations administratives issues des déclarations des porteurs de projets.
- **Couverture** : France métropolitaine et DROM. Deux millésimes, à partir de la BD ORTHO 2017-2023.
- **Contenu utile** : emprises des centrales au sol (champs détaillés non vérifiés).
- **Entités alimentées** : Installation de production, Occupation du sol.
- **Géométrie** : polygones.
- **Clés de jointure** : spatiale.
- **Mise à jour** : 01/11/2025.
- **Accès et format** : data.gouv.fr (4 ressources).
- **Licence** : Licence Ouverte v2.0.
- **Limites connues** : hors toitures et ombrières.
- **Priorité** : P2.
- **Références** : https://www.data.gouv.fr/datasets/installations-photovoltaiques-au-sol
- **Confiance** : moyenne

### Enedis – Parc de production et projets en développement par département (`enedis-parc-file-attente`)
- **Producteur** : Enedis.
- **Couverture** : zone Enedis, mailles régionale et départementale.
- **Contenu utile** :
  - **File d'attente** (`repartition-de-la-file-dattente-producteur-par-departement`) : `type_production`, `type_injection`, `tranche`, `fa_en_cours_nbr`, `fa_en_cours_puiss`, `entree_fa_*`, `sortie_fa_*`, `fin_de_trimestre`.
  - **Parc** (`parc-des-installations-de-production-raccordees-par-departement`) : `nombre_installations`, `puissance_mw` par tranche.
  - Séries historiques associées.
- **Entités alimentées** : Installation de production (agrégée), Capacité réseau (pression de la file).
- **Géométrie** : aucune.
- **Clés de jointure** : codes de département et de région.
- **Mise à jour** : trimestrielle ; dernière le **20/10/2026**.
- **Accès et format** : API data-fair Enedis.
- **Licence** : Licence Ouverte v2.0.
- **Limites connues** : maille trop grossière pour juger un poste.
- **Priorité** : P2.
- **Références** : https://opendata.enedis.fr/data-fair/api/v1/datasets/repartition-de-la-file-dattente-producteur-par-departement · https://opendata.enedis.fr/data-fair/api/v1/datasets/parc-des-installations-de-production-raccordees-par-departement
- **Confiance** : élevée

### ODRÉ – Projets en développement en électricité renouvelable (`odre-projets-enr`)
- **Producteur** : RTE, Enedis et Agence ORÉ.
- **Couverture** : France, par région et filière.
- **Contenu utile** : `projets_en_developpement_au_31_12_2024_mw` par région, filière et réseau. 193 lignes.
- **Entités alimentées** : Capacité réseau (file d'attente agrégée).
- **Géométrie** : aucune.
- **Clés de jointure** : code de région.
- **Mise à jour** : données au 31/12/2024, publiées le 25/06/2025 ; millésime 2025 non trouvé.
- **Accès et format** : ODRÉ.
- **Licence** : Licence Ouverte v2.0.
- **Limites connues** : régional et daté.
- **Priorité** : P2.
- **Références** : https://opendata.reseaux-energies.fr/explore/dataset/suivi-projet-raccordement-enr/
- **Confiance** : élevée

### SDES – Tableau de bord trimestriel du solaire photovoltaïque (`sdes-pv`)
- **Producteur** : SDES (ministère de la Transition écologique).
- **Couverture** : France, par région et département.
- **Contenu utile** : puissance et nombre d'installations raccordées par département et région, en séries trimestrielles depuis 2005. Au 30/09/2026 : **35,4 GW** de parc ; 4,6 GW raccordés sur les trois premiers trimestres 2026. Depuis le 2e trimestre 2026, la méthode s'appuie davantage sur le registre national.
- **Entités alimentées** : Installation de production (agrégée).
- **Géométrie** : aucune.
- **Clés de jointure** : codes de département et de région.
- **Mise à jour** : trimestrielle ; publication du 26/11/2026 (T3 2026).
- **Accès et format** : fichier xlsx d'environ 498 Ko et note méthodologique PDF.
- **Licence** : non indiquée sur la page (non vérifiée).
- **Limites connues** : agrégé.
- **Priorité** : P2, pour le contexte de marché.
- **Références** : https://www.statistiques.developpement-durable.gouv.fr/tableau-de-bord-solaire-photovoltaique-troisieme-trimestre-2026
- **Confiance** : élevée

Autres inventaires :
- **ADEME** : aucun inventaire national des installations PV identifié (non vérifié, faute de budget de recherche).
- **Lauréats des appels d'offres CRE** (bâtiments de plus de 500 kWc, « Petit PV » de 100 à 500 kWc) : listes publiées par la CRE et le ministère ; format structuré non vérifié. Utiles pour repérer les projets à venir (P2).

---

## 5. Ensoleillement et puissance installable

### PVGIS du JRC (`pvgis`)
- **Producteur** : Commission européenne, Centre commun de recherche (JRC).
- **Couverture** : Europe, Afrique et Asie (SARAH3) ; monde via ERA5.
- **Contenu utile** :
  - **Outils** : `PVcalc` (productible d'un système raccordé au réseau), `seriescalc` (séries horaires), `MRcalc`, `DRcalc`, `tmy`, `printhorizon`.
  - **Bases** : PVGIS-SARAH3 (satellite Meteosat, environ 4 km au nadir), PVGIS-ERA5 (environ 30 km).
  - **Relief** : horizon à 3 secondes d'arc (environ 90 m). Les ombrages locaux (bâtiments, arbres) ne sont pas modélisés.
  - **Pertes système recommandées** : 14 %.
  - **Productibles calculés le 01/12/2026** avec l'API v5.3 (SARAH3 2005-2023, 1 kWc, pertes de 14 %), en kWh/kWc/an, pour un plan incliné à 10° plein sud et pour l'inclinaison optimale :

    | Ville | 10° sud | Optimal |
    |---|---|---|
    | Montpellier | 1 359 | 1 513 (39°) |
    | Perpignan | 1 342 | 1 496 |
    | Rodez | non calculé (connexion coupée) | 1 336 |
    | Toulouse | 1 204 | 1 316 (37°) |
    | Paris | 1 032 | 1 135 |
    | Lille | 972 | 1 074 |

- **Entités alimentées** : Ensoleillement.
- **Géométrie** : à la demande par point ; rasters disponibles au téléchargement (résolution non vérifiée).
- **Clés de jointure** : latitude et longitude.
- **Mise à jour** :
  - version de production **5.3** (SARAH3, 2005-2023) ;
  - **PVGIS 6 en bêta**, période 2014-2025, avec un backend Python publié sur code.europa.eu ;
  - depuis le 25/09/2024, l'adresse `/api/` sans version pointe vers la 5.2 de façon transitoire ; la 5.1 est supprimée.
- **Accès et format** :
  - API `https://re.jrc.ec.europa.eu/api/v5_3/{outil}`, en GET seulement, sortie JSON ou CSV ;
  - **30 appels par seconde et par IP** (HTTP 429 au-delà ; 529 si le service est saturé) ;
  - appels AJAX interdits ;
  - GeoTIFF dans le catalogue de données du JRC.
- **Licence** :
  - usage gratuit, « aucune restriction d'utilisation », **usage commercial autorisé** ;
  - attribution obligatoire, par exemple « Data and calculations based on PVGIS – © European Union, Joint Research Centre » ;
  - interdiction de suggérer un soutien de la Commission ;
  - aucun accord de niveau de service (SLA) ;
  - les rasters indiquent « PVGIS © European Communities, 2001-2026 ».
- **Limites connues** : pas de calcul en masse officiel (au-delà du débit autorisé) ; ombrages proches ignorés ; service sans garantie.
- **Priorité** : P1. Le productible sert à classer les sites en kWh ; la requête de référence classe en kWc. Il est préférable de **précalculer une grille régionale** plutôt que d'interroger l'API site par site.
- **Références** : https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis_en · https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/getting-started-pvgis/api-non-interactive-service_en · https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/general-information/usage-conditions-data-protection_en · https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/general-information/data-sources-calculation-methods_en · https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/general-information/geospatial-data-download_en
- **Confiance** : élevée

### Météo-France – Données climatologiques de base horaires (`meteofrance-clim`)
- **Producteur** : Météo-France.
- **Couverture** : stations de métropole et d'outre-mer, depuis leur ouverture.
- **Contenu utile** : paramètres horaires par station. La page indique que « l'ensemble des paramètres est fourni » ; la présence du rayonnement global (GLO) et de l'insolation est **non vérifiée** (fichier de description des champs inaccessible le 1/12/2026).
- **Entités alimentées** : Ensoleillement (mesures ponctuelles).
- **Géométrie** : points des stations.
- **Clés de jointure** : identifiant de station.
- **Mise à jour** :
  - quotidienne pour les deux dernières années ;
  - mensuelle pour la décennie en cours ;
  - annuelle pour les décennies passées ;
  - dernière le 01/12/2026.
- **Accès et format** : CSV compressés (`.csv.gz`) par département et par période, via data.gouv.fr et meteo.data.gouv.fr.
- **Licence** : Licence Ouverte v2.0.
- **Limites connues** : réseau de stations ponctuel, peu dense pour le rayonnement.
- **Priorité** : P2, pour calibrer.
- **Références** : https://www.data.gouv.fr/datasets/donnees-climatologiques-de-base-horaires/
- **Confiance** : moyenne

### CAMS – séries temporelles de rayonnement solaire (`cams-rad`)
- **Producteur** : Copernicus Atmosphere Monitoring Service (ECMWF).
- **Couverture** :
  - tout-ciel : champ de vue des satellites MSG (Europe, Afrique…) et Himawari ;
  - ciel clair : monde entier.
- **Contenu utile** : GHI, BHI, DHI et BNI, en ciel clair et tout-ciel, au pas de 1 min, 15 min, 1 h, 1 jour ou 1 mois, depuis février 2004.
- **Entités alimentées** : Ensoleillement.
- **Géométrie** : séries par point.
- **Clés de jointure** : latitude et longitude.
- **Mise à jour** : continue (fréquence non précisée).
- **Accès et format** : CSV ou netCDF via l'Atmosphere Data Store ; compte ADS probablement requis (non vérifié).
- **Licence** : CC-BY ; citation par DOI 10.24381/5cab0912.
- **Limites connues** : interrogation point par point.
- **Priorité** : P2.
- **Références** : https://ads.atmosphere.copernicus.eu/datasets/cams-solar-radiation-timeseries
- **Confiance** : moyenne

### Global Solar Atlas (`global-solar-atlas`)
- **Producteur** : Solargis, pour la Banque mondiale (ESMAP). Couches « © 2025 Solargis ».
- **Couverture** : mondiale.
- **Contenu utile** : PVOUT (kWh/kWc), GHI, DNI, DIF, GTI, inclinaison optimale, température.
- **Entités alimentées** : Ensoleillement.
- **Géométrie** : rasters (résolution non vérifiée).
- **Clés de jointure** : latitude et longitude.
- **Mise à jour** : 2025 d'après les mentions des couches.
- **Accès et format** : application web et téléchargements GIS.
- **Licence** : **non vérifiée** ; la page des conditions n'est pas lisible sans JavaScript.
- **Limites connues** : licence et attribution à confirmer avant tout usage commercial.
- **Priorité** : P2 ; PVGIS suffit.
- **Références** : https://globalsolaratlas.info/ · https://globalsolaratlas.info/support/terms-of-use
- **Confiance** : faible

### RTE – Facteurs de charge solaires mensuels nationaux (`rte-fc-solaire`)
- **Producteur** : RTE, sur ODRÉ.
- **Couverture** : France, national et mensuel.
- **Contenu utile** : `fc_moyen_solaire` et `tc_moyen_solaire`. Facteur de charge annuel pondéré, calculé à partir des valeurs mensuelles :
  - **12,7 % en 2024**, soit environ 1 120 kWh/kW ;
  - **13,6 % en 2025**, soit environ 1 190 kWh/kW.
- **Entités alimentées** : Ensoleillement (calibrage du productible réel).
- **Géométrie** : aucune.
- **Clés de jointure** : mois.
- **Mise à jour** : mensuelle ; dernière donnée : octobre 2026.
- **Accès et format** : ODRÉ.
- **Licence** : Licence Ouverte v2.0.
- **Limites connues** : moyenne nationale.
- **Priorité** : P2, pour un contrôle de cohérence.
- **Références** : https://opendata.reseaux-energies.fr/explore/dataset/fc-tc-nationaux-mensuels-eolien-solaire/
- **Confiance** : élevée

### Ratios usuels pour estimer la puissance installable

| Support | Ratio | Source |
|---|---|---|
| Module photovoltaïque | environ 200 Wc/m² de module (module de 390 Wc de 1,05 m × 1,85 m, rendement d'environ 20 %, technologie courante en 2022) ; plage de 150 à 200 Wc/m² | photovoltaique.info, « Estimer la puissance » (26/11/2024) |
| Modules récents | rendement **supérieur à 22 %** exigé pour le report de l'obligation sur les parkings, soit plus de 220 Wc/m² de module | décret n° 2026-842 |
| **Toiture** | **60 à 180 Wc/m² de toiture dégagée**, hors encombrement et ombrages | photovoltaique.info |
| **Ombrière de parking** | **90 à 120 Wc/m² de parking, voiries comprises**, soit **200 à 250 kWc pour 100 places**, c'est-à-dire 2 à 2,5 kWc par place | photovoltaique.info |
| Ombrière (autre formulation) | 35 à 50 places pour 100 kWc, soit environ 2 à 2,9 kWc par place | photovoltaique.info, « Quel parking pour mon projet » (20/11/2024) |
| Centrale au sol, pour mémoire | 0,7 à 1,0 MWc/ha | photovoltaique.info |
| Productible en Occitanie | environ 1 200 à 1 360 kWh/kWc à 10° plein sud (Toulouse à Montpellier) ; 1 320 à 1 510 à l'inclinaison optimale | PVGIS 5.3, calcul du 01/12/2026 |
| Productible national réel | environ 1 120 kWh/kW (2024) et 1 190 kWh/kW (2025) | RTE, facteurs de charge sur ODRÉ |

Exemple indicatif, à partir des ratios ci-dessus (calcul Radianz, pas une donnée publiée) :
- une toiture de 1 000 m² dégagés offre entre 60 et 180 kWc ;
- un parking de 1 500 m² offre entre 135 et 180 kWc, et un parking de 10 000 m² environ 0,9 à 1,2 MWc.

Références : https://www.photovoltaique.info/fr/realiser-une-installation/analyse-de-la-faisabilite-technique/potentiel-solaire-dun-toit-ou-dun-terrain/estimer-la-puissance-photovoltaique/ · https://www.photovoltaique.info/fr/preparer-un-projet/quel-type-de-projet/photovoltaique-en-ombriere-de-parking/quel-parking-pour-mon-projet/ · https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000054803961

---

## 6. Urbanisme et contraintes réglementaires

### Géoportail de l'urbanisme – zonages des documents d'urbanisme (`gpu-zonage`)
- **Producteur** : IGN pour le portail ; collectivités compétentes pour les données (PLU, PLUi, cartes communales, PSMV, SCoT) ; standard CNIG.
- **Couverture** :
  - 35 011 communes, dont 6 569 au règlement national d'urbanisme (RNU) ;
  - **26 177 communes couvertes par un document publié** ;
  - par type : PLU 9 341, PLUi 15 007, carte communale 2 619, POS 2, PSMV 38 ;
  - statistiques mises à jour le 01/12/2026.
- **Contenu utile** :
  - **Zones** (`zone-urba`) : `libelle`, `libelong`, `typezone` (U, AU, A, N), `idurba`, `datvalid`, `nomfic` (règlement PDF) ;
  - prescriptions et informations surfaciques, linéaires et ponctuelles ;
  - secteurs de cartes communales.
- **Entités alimentées** : Zone réglementaire, Autorisation d'urbanisme (contexte).
- **Géométrie** : polygones (zones), polygones, lignes et points (prescriptions).
- **Clés de jointure** : code INSEE (partition `DU_<INSEE>`), `idurba` ; jointure spatiale avec la parcelle.
- **Mise à jour** : continue, au fil des publications ; **export national hebdomadaire**.
- **Accès et format** :
  - **export hebdomadaire de toute la base en GeoPackage par couche (standard CNIG)** : `https://www.geoportail-urbanisme.gouv.fr/api/extraction/download-latest` ;
  - WFS `https://data.geopf.fr/wfs/ows`, paginé et limité à 5 000 objets par requête ;
  - WMS `https://data.geopf.fr/wms-v/ows` ;
  - ATOM ;
  - téléchargement par partition ;
  - API Carto GPU `https://apicarto.ign.fr/api/gpu/*` (requête par géométrie, GeoJSON).
- **Licence** : **Licence Ouverte** (lien vers la version Etalab 2014 dans les CGU) pour les données d'urbanisme. Les web-services sont soumis aux CGU de l'API Géoportail.
- **Limites connues** :
  - 6 569 communes au RNU, sans zonage ;
  - règlements en PDF, non structurés ;
  - un « incident en cours sur l'alimentation » était affiché le 01/12/2026.
  - Rappel : depuis la loi n° 2025-1129, un PLU ne peut plus « interdire ou limiter » les ombrières ni les dispositifs de végétalisation des parkings visés.
- **Priorité** : P1, pour qualifier les sites : zones U et AU, et repérer les zones N et A pour les ombrières.
- **Références** : https://www.geoportail-urbanisme.gouv.fr/statistics/france/ · https://www.geoportail-urbanisme.gouv.fr/services/ · https://www.geoportail-urbanisme.gouv.fr/cgu/ · https://apicarto.ign.fr/api/doc/gpu
- **Confiance** : élevée

### Géoportail de l'urbanisme – Servitudes d'utilité publique (`gpu-sup`)
- **Producteur** : gestionnaires de servitudes (services de l'État, notamment les UDAP pour le patrimoine) ; diffusion par le GPU.
- **Couverture** : **88 963 actes de SUP publiés** (01/12/2026), répartition **très inégale** selon les catégories.
- **Contenu utile** :
  - **Couches** : `assiette-sup-s/l/p`, `generateur-sup-s/l/p`, `acte-sup`.
  - **Champs** : `suptype` (ex. `ac1`), `idgen`, `idass`, `nomass`, `typeass` (ex. « Périmètre des abords », « Périmètre du SPR », « Enveloppe des zonages réglementaires »), `modegeoass` (ex. « Zone tampon »), `paramcalc` (ex. 500 m), `nomsuplitt`, `fichier`.
  - **SUP gênantes pour le solaire en toiture ou en ombrière** (nombre d'actes publiés) :

    | Code | Objet | Actes publiés | Effet sur un projet solaire |
    |---|---|---|---|
    | AC1 | abords et immeubles protégés au titre des monuments historiques | 42 004 | avis de l'ABF, conforme en cas de covisibilité ou dans un PDA |
    | AC2 | sites inscrits et classés | 6 678 | |
    | AC4 | sites patrimoniaux remarquables | 1 271 (et 17 AC4bis) | avis conforme de l'ABF |
    | PM1 | plans de prévention des risques naturels | 6 602 | |
    | PM3 | plans de prévention des risques technologiques | 443 | |
    | T5 | servitudes aéronautiques de dégagement | 374 | à confirmer pour l'éblouissement |
    | T4 et T7 | servitudes aéronautiques | 0 publié | |
    | I4 | lignes électriques | 10 633 | utile aussi pour repérer des tracés |

  - Libellés : AC1, AC4 et PM1 sont vérifiés par l'API (`typeass`). Les autres libellés viennent de la nomenclature nationale annexée au livre Ier, partie réglementaire, du code de l'urbanisme, sans relecture détaillée ici.
- **Entités alimentées** : Zone réglementaire.
- **Géométrie** : polygones, lignes et points (assiettes et générateurs).
- **Clés de jointure** : `idgen`, `idass` ; partition `SUP` par gestionnaire et département ; jointure spatiale.
- **Mise à jour** : continue ; horodatage `gpu_timestamp` par document (ex. AC1 de la Haute-Garonne : 2026-11-03).
- **Accès et format** : mêmes services que pour le zonage ; couches WFS `wfs_sup:assiette_sup_s`, etc.
- **Licence** : Licence Ouverte (CGU du GPU).
- **Limites connues** :
  - **couverture incomplète et inégale** : aucune servitude aéronautique T7 publiée ; aucune SUP aéronautique trouvée au point testé près de l'aéroport de Toulouse-Blagnac, où seul un PM1 est apparu ;
  - pourtant, seules les SUP annexées au PLU ou publiées sur le GPU sont opposables (art. L. 152-7 du code de l'urbanisme) ;
  - les abords de 500 m sont souvent calculés par zone tampon.
- **Priorité** : P1. AC1, AC2 et AC4 sont les filtres patrimoniaux les plus discriminants pour la faisabilité.
- **Références** : https://www.geoportail-urbanisme.gouv.fr/infos_sup/ · https://www.geoportail-urbanisme.gouv.fr/statistics/france/ · https://apicarto.ign.fr/api/gpu/assiette-sup-s · https://www.photovoltaique.info/fr/realiser-une-installation/demarches-administratives/autorisations-durbanisme/protection-du-patrimoine-abf/
- **Confiance** : élevée pour les chiffres ; moyenne pour l'effet de chaque catégorie

### Mérimée – Immeubles protégés au titre des monuments historiques (`merimee`)
- **Producteur** : ministère de la Culture (base Mérimée, plateforme POP).
- **Couverture** : France ; édifices classés ou inscrits depuis 1840.
- **Contenu utile** : plus de 100 champs, dont `Reference`, la dénomination, `Code Insee`, l'adresse, la nature, la typologie et la date de protection, et des **coordonnées WGS84** (« en cours de renseignement » pour une partie).
- **Entités alimentées** : Zone réglementaire (générateur), Point d'intérêt.
- **Géométrie** : point (partiel).
- **Clés de jointure** : référence Mérimée ; code INSEE. La correspondance avec `idgen` des AC1 du GPU est non vérifiée.
- **Mise à jour** : **hebdomadaire** (chaque jeudi) ; dernière le 26/11/2026.
- **Accès et format** : CSV d'environ 95,6 Mo (`https://ministere-culture.s3.sbg.io.cloud.ovh.net/POP/merimee.csv`).
- **Licence** : Licence Ouverte v2.0.
- **Limites connues** :
  - points seulement ;
  - pour les périmètres de protection (500 m ou PDA), utiliser les AC1 du GPU ;
  - coordonnées incomplètes.
- **Priorité** : P1, en complément des AC1 et pour les toitures elles-mêmes protégées.
- **Références** : https://www.data.gouv.fr/datasets/immeubles-proteges-au-titre-des-monuments-historiques-2
- **Confiance** : élevée

### Atlas des patrimoines (`atlas-patrimoines`)
- **Producteur** : ministère de la Culture.
- **Couverture** : France ; « une partie » des zonages patrimoniaux (abords, PDA, SPR…) selon photovoltaique.info.
- **Contenu utile** : périmètres patrimoniaux (contenu détaillé non vérifié).
- **Entités alimentées** : Zone réglementaire.
- **Géométrie** : polygones (non vérifié).
- **Clés de jointure** : non vérifiées.
- **Mise à jour** : non vérifiée.
- **Accès et format** : **site indisponible le 01/12/2026 (HTTP 503)** ; services WMS et WFS non vérifiés.
- **Licence** : non vérifiée.
- **Limites connues** : couverture partielle reconnue ; disponibilité incertaine.
- **Priorité** : P2. Le GPU (AC1, AC4) et la couche « Sites et territoires d'exception » sont à privilégier.
- **Références** : http://atlas.patrimoines.culture.fr/
- **Confiance** : faible

### Sites et territoires d'exception de métropole (`sites-classes-inscrits`)
- **Producteur** : non indiqué dans les métadonnées WFS (probablement le ministère de la Transition écologique ; non vérifié).
- **Couverture** : France métropolitaine. 7 753 objets.
- **Contenu utile** : sites inscrits et classés, grands sites de France (validés et en projet), biens du patrimoine mondial ; champs `idsup`, `nomgen`, `typesite`, `surfdclha`, `datecrea`, `gestnom`.
- **Entités alimentées** : Zone réglementaire.
- **Géométrie** : MultiSurface.
- **Clés de jointure** : `idsup` (correspondance avec les SUP AC2 non vérifiée).
- **Mise à jour** : GeoPackage du 26/01/2026.
- **Accès et format** : WFS Géoplateforme `sites_metropole_gpkg_26-01-2026_wfs:STE_Metropole`.
- **Licence** : non indiquée dans les capacités WFS (non vérifiée).
- **Limites connues** : producteur et licence à confirmer.
- **Priorité** : P1, en complément des AC2 du GPU.
- **Références** : https://data.geopf.fr/wfs/ows?SERVICE=WFS&VERSION=2.0.0&REQUEST=GetCapabilities
- **Confiance** : moyenne

### Géorisques – risques naturels et technologiques, ICPE (`georisques`)
- **Producteur** : ministère de la Transition écologique (DGPR) ; site opéré par le BRGM.
- **Couverture** : France.
- **Contenu utile** :
  - **API v1** :
    - `gaspar/pprn`, `pprt`, `pprm` : procédures par commune ;
    - `gaspar/azi` (atlas des zones inondables), `tri_zonage`, `zonage_sismique`, `rga` (retrait-gonflement des argiles), `radon`, `cavites`, `ssp` (sites et sols pollués) ;
    - **`installations_classees`** : `raisonSociale`, **`siret`**, **`codeAIOT`**, `codeNaf`, `longitude`, `latitude`, `regime` (Autorisation, Enregistrement…), `statutSeveso`, `etatActivite`, `rubriques`, inspections.
  - **Téléchargements** : bases ICPE, IREP, CASIAS, SIS, TRI (cycles 2013, 2020 et 2025).
- **Entités alimentées** : Zone réglementaire (PPR, zones inondables), Établissement et Organisation (ICPE via SIRET), Point d'intérêt.
- **Géométrie** : points pour les ICPE ; zonages selon les jeux. Les zonages réglementaires des PPRN sont aussi dans le GPU (SUP PM1).
- **Clés de jointure** : SIRET, code AIOT, code INSEE.
- **Mise à jour** : continue, selon les bases (ex. `date_maj` par ICPE).
- **Accès et format** :
  - **API v1 sans jeton**, limitée à 5 appels par seconde (1 par seconde pour les rapports) ;
  - **API v2 avec jeton Bearer**, donc inscription, limitée à 20 appels par seconde ;
  - téléchargements CSV et SIG.
- **Licence** : **Licence Ouverte v2.0** (CGU et mentions légales), sauf données de tiers signalées.
- **Limites connues** :
  - les procédures GASPAR par commune ne donnent pas les zonages ;
  - le régime ICPE ne dit pas directement si le photovoltaïque est autorisé en toiture. Les ICPE font l'objet de règles spécifiques : arrêté du 5 février 2020, modifié le 21 novembre 2024 ; exclusion si les dispositifs de sécurité occupent plus de 70 % de la toiture (photovoltaique.info).
- **Priorité** : P1 pour les ICPE (identifier les grandes toitures industrielles par SIRET et les règles spécifiques) ; P2 pour les PPR et zones inondables en toiture, P1 pour les ombrières en zone inondable.
- **Références** : https://www.georisques.gouv.fr/doc-api · https://www.georisques.gouv.fr/api/v3/api-docs/georisques-api-v1 · https://www.georisques.gouv.fr/cgu · https://www.georisques.gouv.fr/mentions-legales
- **Confiance** : élevée

### INPN, PatriNat – Natura 2000 et ZNIEFF (`inpn-natura-znieff`)
- **Producteur** : MNHN et PatriNat (OFB, MNHN, CNRS).
- **Couverture** : France, terre et mer. Couches WFS Géoplateforme :
  - SIC : 1 355 ;
  - ZPS : 407 ;
  - ZNIEFF de type I : 17 626 ;
  - ZNIEFF de type II : 2 271.
- **Contenu utile** : périmètres et identifiants des sites.
- **Entités alimentées** : Zone réglementaire.
- **Géométrie** : polygones.
- **Clés de jointure** : code de site (FRxxxxxxx pour Natura 2000, identifiant national ZNIEFF).
- **Mise à jour** : fiches data.gouv.fr mises à jour le 01/12/2026 ; millésime exact des shapefiles non vérifié.
- **Accès et format** :
  - shapefiles INPN (`https://inpn.mnhn.fr/docs/Shape/sic.zip`, `zps.zip`, `znieff1.zip`…) ;
  - WFS Géoplateforme `patrinat_sic:sic`, `patrinat_zps:zps`, `patrinat_znieff1:znieff1`, `patrinat_znieff2:znieff2`.
  - **INPN inaccessible le 01/12/2026** : HTTP 403, avec une « attaque informatique » signalée par le MNHN sur data.gouv.fr.
- **Licence** : Licence Ouverte (fiches INPN sur data.gouv.fr : `fr-lo`, soit la Licence Ouverte v1.0).
- **Limites connues** : effet direct limité pour les toitures existantes ; plus pertinent pour les ombrières en périphérie.
- **Priorité** : P2.
- **Références** : https://www.data.gouv.fr/datasets/inpn-donnees-du-programme-natura-2000 · https://www.data.gouv.fr/datasets/inpn-donnees-du-programme-znieff
- **Confiance** : moyenne

### Zones d'accélération des énergies renouvelables, couche nationale (`zaer`)
- **Producteur** : communes, puis référents préfectoraux ; couche nationale « issue du portail EnR », diffusée sur la Géoplateforme. Les DDT publient aussi des couches départementales sous Licence Ouverte (Ardennes, Allier, Puy-de-Dôme, Marne, Charente, Alpes-de-Haute-Provence…).
- **Couverture** : France. **1 107 164 zones**, dont **691 164 en `filiere='SOLAIRE_PV'`** :
  - `detail_filiere1` = TOIT : 529 565 ;
  - OMBRIERE : 58 654 ;
  - SOL, AUTRE : non comptés.
  - **Occitanie** : 124 933 zones solaires, dont 103 947 en toiture et 8 425 en ombrière.
- **Contenu utile** : `nom`, `filiere`, `detail_filiere1..3`, `cog` (code commune), `epci`, `dep`, `reg`, `productible`, `puissance` (souvent vides), `usage_sol`, `create_date`, `valid_date` (de 2024-03 à 2026-09).
- **Entités alimentées** : Zone réglementaire, Toiture et Parking (signal de zone d'accélération).
- **Géométrie** : MultiSurface (EPSG:4326).
- **Clés de jointure** : `cog` (INSEE), jointure spatiale.
- **Mise à jour** : au fil des arrêtés ; plus récente `valid_date` observée : septembre 2026.
- **Accès et format** : WFS `https://data.geopf.fr/wfs/ows`, couche `zaer:zaer`.
- **Licence** : non indiquée dans les capacités WFS (non vérifiée). Les couches DDT sont sous Licence Ouverte v2.0.
- **Limites connues** :
  - hétérogénéité de saisie : certaines communes ont délimité des polygones de toiture, d'autres des zones larges ;
  - la valeur juridique pour un projet en toiture est faible ; c'est surtout un signal d'intention locale.
- **Priorité** : P2, avec un intérêt pour repérer les ombrières en zone d'accélération.
- **Références** : https://data.geopf.fr/wfs/ows?SERVICE=WFS&VERSION=2.0.0&REQUEST=DescribeFeatureType&TYPENAMES=zaer:zaer · https://www.data.gouv.fr/datasets/zones-dacceleration-des-energies-renouvelables
- **Confiance** : moyenne

### OFB – zonages exclus des zones d'accélération sauf toiture (`ofb-exclusions-zaer`)
- **Producteur** : OFB, dans le cadre de l'application de la loi APER.
- **Couverture** : France. 373 objets.
- **Contenu utile** : zonages environnementaux où toutes les EnR sont exclues des zones d'accélération, sauf en toiture.
- **Entités alimentées** : Zone réglementaire.
- **Géométrie** : polygones.
- **Clés de jointure** : spatiale.
- **Mise à jour** : non vérifiée.
- **Accès et format** : WFS `OFB_ZONES.EXCLUES.SAUF.TOITURE:zones_exclues_aires_acceleration_sauf_toiture`.
- **Licence** : non vérifiée.
- **Limites connues** : concerne les zones d'accélération, pas l'autorisation d'un projet.
- **Priorité** : P2 ; à envisager pour les ombrières.
- **Références** : https://data.geopf.fr/wfs/ows?SERVICE=WFS&VERSION=2.0.0&REQUEST=GetCapabilities
- **Confiance** : faible

---

## 7. Réglementation qui crée la demande

### 7.1 Parcs de stationnement extérieurs : loi APER, article 40

Version consolidée en vigueur, modifiée par la **loi n° 2025-1129 du 26 novembre 2025, article 8**, en vigueur depuis le 28 novembre 2025.

**Champ.** Parcs de stationnement **extérieurs de plus de 1 500 m²** :
- existants au 1er juillet 2023 ;
- neufs dont la demande d'autorisation d'urbanisme a été déposée à partir du 1er décembre 2024 (décret n° 2024-1023).

L'obligation pèse sur le propriétaire ; en concession, délégation de service public ou autorisation d'occupation du domaine public, elle pèse sur le concessionnaire ou le titulaire. Les voies empruntées par les poids lourds de plus de 7,5 t sont déduites.

**Obligation.** Équiper **au moins la moitié de la superficie** d'ombrières intégrant un procédé de production d'EnR sur toute leur partie supérieure. Variantes admises :
- **procédés mixtes** : ombrières couvrant au moins 35 % de cette moitié, soit 17,5 % de la surface, complétées par de la végétalisation. C'est **nouveau depuis la loi n° 2025-1129** ; la FAQ ministérielle d'avril 2025 l'excluait encore ;
- production équivalente sans ombrières, dans le périmètre du parc, hors toiture du bâtiment associé ;
- mutualisation entre parcs adjacents.

**Échéances :**

| Parc | Échéance de base | Délai supplémentaire possible |
|---|---|---|
| Au moins 10 000 m² | **1er juillet 2026** | installation avant le **1er janvier 2028**, si contrat d'engagement avec acompte au plus tard le 30 juin 2026 et bon de commande avant le 31 décembre 2026 |
| 1 500 à 10 000 m² | **1er juillet 2028** | installation avant le **1er janvier 2030**, si acompte au plus tard le 30 juin 2027 et bon de commande avant le 31 décembre 2027 |
| Concession ou DSP | à la conclusion ou au renouvellement du contrat : au 1er juillet 2026 si avant cette date, sinon au 1er juillet 2028 | |
| Parcs concernés par certaines opérations d'aménagement | report par le préfet de 5 ans au plus, prorogeable une fois de 2 ans | |

**Critères des panneaux ouvrant droit au délai supplémentaire** : décret n° 2026-842 du 7 septembre 2026, publié au JO du 8 septembre 2026, en vigueur le 9.
- rendement strictement supérieur à 22 % ;
- dégradation annuelle inférieure à 0,4 % après la première année ;
- évaluation carbone simplifiée inférieure à 740 kgCO2eq/kWc ;
- garantie produit d'au moins 12 ans et garantie de performance d'au moins 30 ans à 80 % ;
- critères d'assemblage et de résilience d'approvisionnement : pays tiers représentant plus de 50 % de l'approvisionnement de l'UE ; assemblage dans l'EEE pour les parcs de 1 500 à 10 000 m².
- Ce décret **abroge le décret n° 2024-1104 du 3 décembre 2024**.

**Exemptions** (II de l'article 40 et décret n° 2024-1023, articles 4 à 11) :
- contraintes techniques, de sécurité, architecturales, patrimoniales, environnementales ou paysagères ;
- coût économiquement inacceptable. Selon photovoltaique.info :
  - **cas 1** : surcoût net sur 20 ans supérieur à 15 % du coût des travaux du parc, ou à 10 % de sa valeur vénale pour un parc existant ;
  - **cas 2** : coût actualisé de l'énergie supérieur à 1,2 fois le tarif d'achat de référence ;
  - **cas 3** : viabilité économique du propriétaire compromise.
  - Ces modalités viennent de l'arrêté du 5 mars 2024, modifié par l'arrêté du 4 décembre 2024 (JO du 13 décembre 2024).
- ombrage par des arbres sur au moins 50 % de la surface. L'article 9 du décret répute la condition remplie s'il y a un arbre à canopée large pour trois places ;
- suppression ou transformation programmée du parc.

Les parties accueillant des poids lourds sont exonérées temporairement, en attendant un arrêté sur la cohabitation entre ombrières et recharge des poids lourds prévu au plus tard le 30 juin 2026. Sa parution n'a pas été vérifiée.

**Sanctions** : jusqu'à **20 000 € par an** (moins de 10 000 m²) ou **40 000 € par an** (10 000 m² et plus), jusqu'à la mise en conformité.

**Autres textes cumulatifs :**
- **article L. 111-19-1 du code de l'urbanisme** : parcs neufs ouverts au public de plus de 500 m² et parcs associés à des bâtiments soumis aux obligations. Obligations d'ombrage et de gestion des eaux pluviales ; sanctions de 1 200 € à 300 000 € selon photovoltaique.info.
- **PLU** : il ne peut plus « interdire ou limiter » ces dispositifs (loi n° 2025-1129).
- **Guide ministériel** : celui de mai 2024 n'intègre pas les lois n° 2025-391 et 2025-1129.

Références : [Article 40 consolidé (Légifrance)](https://www.legifrance.gouv.fr/loda/article_lc/LEGIARTI000052866747) · [version initiale](https://www.legifrance.gouv.fr/jorf/article_jo/JORFARTI000047294291) · [décret n° 2026-842](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000054803961) · [décret n° 2024-1023 (Banque des territoires)](https://www.banquedesterritoires.fr/ombrieres-photovoltaiques-sur-parkings-le-decret-pris-en-application-de-larticle-40-de-la-loi-aper) · [arrêté du 4 décembre 2024](https://www.banquedesterritoires.fr/ombrieres-photovoltaiques-sur-parkings-les-modalites-dexoneration-precisees-par-arrete) · [FAQ du ministère, avril 2025](https://www.ecologie.gouv.fr/sites/default/files/documents/FAQ%20-%20Avril%202025.pdf) · [photovoltaique.info, parkings (16/09/2026)](https://www.photovoltaique.info/fr/preparer-un-projet/quel-type-de-projet/obligations-de-solarisation/obligation-de-solarisation-des-parcs-de-stationnement-exterieurs/) · [Gide, loi n° 2025-1129 (08/01/2026)](https://www.gide-realestate.com/retour-sur-les-principales-mesures-de-la-loi-de-simplification-du-droit-de-lurbanisme-et-du-logement-3-3-photovoltaique/)

Confiance : élevée pour l'article 40 et le décret n° 2026-842, vérifiés sur Légifrance. Moyenne pour les seuils économiques, vérifiés sur des sources secondaires.

### 7.2 Toitures : bâtiments neufs, extensions et rénovations lourdes (article L. 171-4 du CCH)

**Bâtiments visés et seuils d'emprise au sol** (photovoltaique.info, page du 04/09/2026) :

| Bâtiments | Seuil | Depuis |
|---|---|---|
| Commerce, industrie, artisanat, entrepôts et hangars fermés au public exploités commercialement | plus de 500 m² | janvier 2024 |
| Bureaux | plus de 1 000 m², puis plus de 500 m² | janvier 2024, puis janvier 2025 |
| Bâtiments administratifs, hospitaliers, sportifs, de loisirs, scolaires et universitaires | plus de 500 m² | janvier 2025 |
| Parcs de stationnement couverts accessibles au public | plus de 500 m² | janvier 2024 |

**Proportion de toiture à équiper**, en EnR ou en végétalisation, selon la date de la demande d'autorisation :
- **30 %** ;
- **40 % à partir du 1er juillet 2026** ;
- **50 % à partir du 1er juillet 2027**.

**Textes d'application :**
- décret n° 2023-1208 du 18 décembre 2023, articles R. 171-32 à R. 171-42 du CCH ;
- arrêté du 19 décembre 2023 ;
- pour les ICPE : arrêté du 5 février 2020, modifié par l'arrêté du 21 novembre 2024.

**Exemptions** : contraintes techniques, de sécurité ou patrimoniales (accord de l'ABF), ou économiques : surcoût sur 20 ans supérieur à 15 %, ou coût actualisé de l'énergie supérieur à 1,2 fois le tarif.

**Vérification** : article L. 171-4 **non relu directement sur Légifrance** (identifiant d'article non retrouvé). Confiance moyenne.

### 7.3 Toitures : bâtiments existants (article L. 171-5 du CCH, créé par l'article 43 de la loi APER)

Vérifié sur Légifrance : version « à venir », applicable au **1er janvier 2028**.

**Bâtiments visés.** Bâtiments existants d'**emprise au sol d'au moins 500 m²** :
- commerciaux, industriels, artisanaux, administratifs, bureaux, entrepôts ;
- hangars non ouverts au public exploités commercialement ;
- hôpitaux, équipements sportifs, récréatifs et de loisirs, bâtiments scolaires et universitaires ;
- parcs de stationnement couverts accessibles au public.

Sont concernés les bâtiments existant au 1er juillet 2023, et ceux dont la demande d'autorisation a été déposée entre la promulgation de la loi et le 1er juillet 2023.

**Obligation.** En toiture, un procédé de production d'EnR, un système de végétalisation, ou tout dispositif équivalent, sur une surface **« définie par décret »**. Selon photovoltaique.info (septembre 2026), **le taux reste à fixer par décret** : aucun décret identifié au 01/12/2026 (non vérifié).

**Exemptions** : contraintes techniques, de sécurité, architecturales ou patrimoniales, ou coût économiquement inacceptable, selon des critères fixés par décret en Conseil d'État. Un arrêté peut écarter ou conditionner l'obligation pour les ICPE.

**Délai et contrôle.**
- Le préfet peut accorder un délai supplémentaire en cas de retard non imputable au propriétaire, par exemple des difficultés d'approvisionnement.
- Contrôle par les agents mentionnés à l'article L. 142-21 du code de l'énergie.

**Modification.** L'article 43 de la loi APER a été modifié par la **loi n° 2025-391 du 30 avril 2025** (DDADUE, art. 24-V), en vigueur depuis le 3 mai 2025. Le contenu exact de la modification n'a pas été vérifié.

Références : [L. 171-5 (Légifrance)](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000047298141/2026-12-01) · [loi APER (Légifrance)](https://www.legifrance.gouv.fr/loda/id/JORFTEXT000047294244) · [photovoltaique.info, bâtiments](https://www.photovoltaique.info/fr/preparer-un-projet/quel-type-de-projet/obligations-de-solarisation/obligation-de-solarisation-des-batiments/)

### 7.4 Changements en 2025 et 2026

| Date | Texte | Effet |
|---|---|---|
| 30/04/2025 | loi n° 2025-391 (DDADUE), art. 24 | modifie l'article 43 de la loi APER (bâtiments existants 2028) ; contenu exact non vérifié |
| 22/09/2025 | appel d'offres « Petit PV » | remplace le tarif S21 pour les installations de 100 à 500 kWc |
| 26/11/2025 | loi n° 2025-1129 (simplification du droit de l'urbanisme et du logement, dite « Huwart »), art. 8 | parkings : procédés mixtes (≥ 35 % de la moitié), délais supplémentaires avec acompte (2028 ou 2030), PLU sans effet d'interdiction ; **échéances de 2026 et 2028 maintenues** |
| 15/07/2026 | carte Enedis/RTE des zones en contrainte | environ 10 % du territoire sans capacité avant 5 ans |
| 07/09/2026 | décret n° 2026-842 | critères des panneaux pour le délai supplémentaire ; abroge le décret n° 2024-1104 |
| Septembre 2026 | projet de loi DDADUE en discussion (photovoltaique.info) | pourrait modifier les obligations sur les bâtiments, notamment pour transposer la directive européenne sur la performance énergétique des bâtiments ; **non vérifié** |

### 7.5 Existe-t-il une base des parkings ou bâtiments assujettis ?

**Non, aucune base officielle nationale des assujettis n'a été identifiée.** L'assujettissement dépend de la propriété, de la gestion, des exemptions et de la nature extérieure du parc, qu'aucune base ne renseigne.

Approximations disponibles :
- **Couche Géoplateforme « Parkings de plus de 500 m² »** (`PARKING.SUP.500:parkings_sup500m2`, mots-clés « parking », « solaire ») :
  - 214 649 polygones, avec `surfm2`, `typologie` (« 500 - 1500m² », « > 1500m² »), `dpt`, `numcom`, `nomcom` ;
  - **86 848 de plus de 1 500 m², 6 720 de 10 000 m² ou plus** ; en Occitanie, 21 161 dont **8 831 de plus de 1 500 m²** ;
  - producteur, méthode, date et licence **non identifiés**.
- **BD TOPO** (`equipement_de_transport`, nature « Parking ») : 85 110 polygones, Licence Ouverte.
- **« Parkings de plus de 1 500 m² concernés par la loi APER, France entière »** (organisation « Obligation Énergie », data.gouv.fr, Licence Ouverte v2.0, 04/11/2026) :
  - recensement à partir de la BD TOPO, avec l'équipement le plus proche (BPE 2025) ;
  - « au moins 31 000 parkings », présentés comme un minimum ;
  - le jeu reconnaît sous-estimer les parkings de 1 500 à 10 000 m² : 343 contre 902 dans le recensement de la DDTM de la Manche.
- **Recensements départementaux des DDT(M)** : par exemple Loiret (2023) et Bouches-du-Rhône (2023), sous Licence Ouverte. Ils montrent que les services de contrôle font leurs propres inventaires.
- **Bâtiments** : aucune base des assujettis à L. 171-4 ou L. 171-5. L'approximation passe par les bâtiments de plus de 500 m² d'emprise (BD TOPO ou RNB) croisés avec l'usage ou l'activité (Sirene, fichiers fonciers).

Références : https://www.data.gouv.fr/datasets/parkings-de-plus-de-1-500-m2-concernes-par-la-loi-aper-ombrieres-france-entiere · https://www.data.gouv.fr/datasets/parkings-de-plus-de-1500m2 · https://www.data.gouv.fr/datasets/parkings-de-plus-de-1500-metres-carres-a-potentiel-pour-les-ombrieres-photovoltaiques-dans-les-bouches-du-rhone · https://data.geopf.fr/wfs/ows?SERVICE=WFS&VERSION=2.0.0&REQUEST=DescribeFeatureType&TYPENAMES=PARKING.SUP.500:parkings_sup500m2

---

## 8. Requête de référence : chaîne de jointure recommandée pour les critères de ce périmètre

1. **Postes sources** :
   - prendre `rte-sites` (code, nom, tension) ;
   - le géolocaliser par appariement avec `osm-power` (`ref:FR:RTE`, ODbL) ou `bdtopo-energie` (polygones sans nom, Licence Ouverte) ;
   - le vérifier avec le registre (communes des installations rattachées à chaque `posteSource`).
2. **« Avec capacité »** :
   - Caparéseau par code poste, à condition d'obtenir l'autorisation écrite de RTE pour une réutilisation systématique ;
   - à défaut, la carte des zones en contrainte (rouge ou gris), si un téléchargement ouvert existe.
   - Sortir les communes en ELD via `ore-grd-commune`.
3. **« Sans panneaux »** : `openpvmapper` (toitures, `rnb_id`), complété par `osm-solar` et le registre (installations de 36 kW ou plus par commune), puis la détection maison. Les ombrières existantes sont probablement absentes d'OpenPVMapper.
4. **« Puissance installable »** : surfaces multipliées par les ratios du §5 (toiture de 60 à 180 Wc/m² ; parking de 90 à 120 Wc/m²). Le productible PVGIS sert en option pour classer en kWh.
5. **Qualification** : AC1, AC2 et AC4 du GPU, zonage du PLU, ICPE (SIRET), PPR et zones inondables pour les ombrières.
6. **Distance de 5 km** : pertinente surtout au-delà de 250 kVA (raccordement en HTA). En BT, la contrainte est le poste HTA/BT. On peut se servir de `enedis-postes-htabt` pour la distance, sans donnée de capacité.

---

## 9. Risques, surtout de licence

| Source | Risque | Gravité |
|---|---|---|
| Caparéseau | aucune licence ouverte ; « droit de consulter » seulement ; utilisation de contenu soumise à autorisation écrite ; pas d'export ; fonds IGN « copie et reproduction interdite » | **élevée** |
| OSM, Enedis poteaux, SRD (jeux IRIS) | **ODbL** : partage à l'identique de la base dérivée si elle est diffusée publiquement ; contamination possible du « modèle unique » de Radianz | **élevée** si mélange |
| OpenPVMapper | CC-BY annoncé, mais intégration de données OSM (ODbL) | moyenne |
| BDAPPV | images Google incluses | moyenne |
| Global Solar Atlas | licence non vérifiée | moyenne |
| PVGIS | attribution visible obligatoire, pas d'appui de la Commission à suggérer, pas de SLA | faible |
| Couches Géoplateforme sans métadonnées (ZAER, parkings de plus de 500 m², sites d'exception, exclusions OFB) | licence et producteur non identifiés | moyenne |
| GPU | Licence Ouverte ; CGU de l'API Géoportail pour les web-services | faible |
| Enedis (hors poteaux), ODRÉ, Agence ORE, Géorisques, Mérimée, IGN | Licence Ouverte v2.0 : citer la source et la date | faible |
| Sécurité | retrait progressif des géométries du réseau (RTE en 2025, EDF SEI, Agence ORE) : **risque que les géométries ouvertes encore disponibles, OSM et BD TOPO, soient elles aussi restreintes**, et risque d'image à diffuser massivement des localisations de postes | moyenne |

---

## 10. Points non vérifiés, à reprendre

- **Caparéseau** : sens exact des codes internes ; existence d'un accès en masse convenu avec RTE. Une demande à RTE serait à faire par l'équipe, pas par l'agent.
- **Carte des zones en contrainte** : téléchargement ouvert et licence.
- **Enedis** : date et motif du retrait du jeu « postes sources ».
- **BD TOPO** : couverture exacte des postes sources Enedis dans `poste_de_transformation` ; date d'édition.
- **OSM** : volume de `power=substation` avec `ref:FR:RTE` et de `generator:source=solar` en France ; taginfo et Overpass étaient inaccessibles.
- **Météo-France** : présence des paramètres GLO et INS par station.
- **Global Solar Atlas** : licence.
- **L. 171-4** : texte consolidé sur Légifrance.
- **L. 171-5** : décret fixant la surface.
- **Loi n° 2025-391** : contenu de la modification de l'article 43.
- **Projet de loi DDADUE 2026**, transposition de la directive européenne sur la performance énergétique des bâtiments : non vérifiés.
- **Couches Géoplateforme** `PARKING.SUP.500`, `zaer:zaer` et `STE_Metropole` : producteur, méthode et licence.
- **ADEME** : inventaire éventuel des installations PV ; **CRE** : format structuré des lauréats des appels d'offres.
- **Arrêté sur la cohabitation entre ombrières et recharge des poids lourds** (attendu au plus tard le 30/06/2026) : parution non vérifiée.
