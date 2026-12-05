# Mappage par pays

**Statut** : état au 1er décembre 2026, issu de la [recherche](recherche/README.md). Le principe est fixé par l'[ADR-0001](../adr/0001-modele-commun-multi-pays.md) : un modèle commun, et pour chaque pays la source qui remplit chaque attribut.

Légende : ✅ ouvert et exploitable · ⚠️ partiel, régional, payant ou sous conditions · ❌ indisponible.

## 1. Vue d'ensemble : huit pays

| Thème | France | Allemagne | Pays-Bas | Belgique | Royaume-Uni | Espagne | Italie | Portugal |
|---|---|---|---|---|---|---|---|---|
| Parcelles | ✅ | ⚠️ | ✅ | ✅ | ⚠️ | ✅ | ✅ | ⚠️ |
| Bâtiments | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ✅ | ⚠️ | ⚠️ |
| Propriétaire = société | ✅ | ❌ | ⚠️ | ❌ | ⚠️ | ❌ | ⚠️ | ❌ |
| Registre des entreprises | ✅ | ⚠️ | ⚠️ | ✅ | ✅ | ⚠️ | ⚠️ | ❌ |
| Adresses | ✅ | ⚠️ | ✅ | ✅ | ⚠️ | ✅ | ⚠️ | ⚠️ |
| Réseau et capacité d'accueil | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ✅ | ✅ | ⚠️ | ✅ |
| Panneaux existants | ⚠️ | ✅ | ❌ | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ |
| Imagerie ouverte | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | ✅ | ⚠️ | ✅ |
| Urbanisme et contraintes | ✅ | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ |
| Obligations solaires | ✅ | ⚠️ | ⚠️ | ⚠️ | ❌ | ⚠️ | ⚠️ | ⚠️ |
| **Facilité d'intégration (sur 5)** | — | 2 | 4 | 3 | 3 | 4 | 2 | 3 |

Communs à tous ces pays :
- **Ensoleillement** : PVGIS (JRC).
- **Toitures** : le modèle de bâtiments du JRC (DBSM R2025) donne la puissance installable de chaque bâtiment de l'UE-27, mais sous ODbL.
- **Parkings** : une couche officielle existe en Espagne (BTN de l'IGN) et aux Pays-Bas ; ailleurs, il faut OpenStreetMap (ODbL) ou la détection.

### Ce que la matrice change pour le modèle

1. **« Propriétaire = société » n'est faisable en open data qu'en France et au Royaume-Uni** (Angleterre et pays de Galles). Ailleurs, il faut acheter la donnée à l'unité (3,70 € par objet aux Pays-Bas, « visura » payante en Italie) ou s'arrêter à l'occupant. Le modèle doit prévoir le statut « occupant connu, propriétaire inconnu ».
2. **« Sans panneaux » exige une détection presque partout.** Seule l'Allemagne a un registre suffisant (Marktstammdatenregister, coordonnées au-delà de 30 kW). La détection a besoin d'orthophotos ouvertes : c'est le cas en France, en Allemagne, aux Pays-Bas, en Flandre, en Espagne et au Portugal. Ce n'est pas le cas au Royaume-Uni ni en Italie, où la seule ortho nationale ouverte date de 2012.
3. **La capacité réseau a deux formes** : une valeur en MW par poste (Royaume-Uni, Espagne, Portugal, réseau d'Elia en Belgique) ou une classe par zone (Pays-Bas). L'entité Capacité réseau accepte les deux.
4. **Une obligation européenne crée la demande partout.** La directive EPBD (art. 10) impose le solaire, quand c'est faisable, sur les bâtiments non résidentiels neufs de plus de 250 m² au 31 décembre 2026, puis sur les existants de plus de 500 m² en rénovation importante au 31 décembre 2027. Sa transposition n'a pas été vérifiée pays par pays.

## 2. France : mappage détaillé

Les identifiants de sources renvoient au [catalogue des sources françaises](sources-france.md).

| Entité · attribut | Source | Méthode | Couverture et limites | Licence |
|---|---|---|---|---|
| Bâtiment · emprise, hauteur | `ign-bdtopo-batiment` | géométrie, champ `hauteur` | national | Licence Ouverte 2.0 |
| Bâtiment · identifiant | `rnb` | identifiant RNB, liens vers BD TOPO, BDNB, BAN et parcelles | national ; export de 10,4 Go | Licence Ouverte 2.0 |
| Toiture · matériau | `ign-bdtopo-batiment` | code repris des fichiers fonciers | renseigné pour environ la moitié des bâtiments | Licence Ouverte 2.0 |
| Toiture · pente, orientation | `ign-lidar-hd` | calcul sur le modèle de surface à 50 cm | couverture en cours (78 % en septembre 2026, selon un calcul tiers) | Licence Ouverte 2.0 |
| Critère solaire · puissance installable | calcul | surface utile × ratio : 60 à 180 Wc/m² en toiture, 90 à 120 Wc/m² en ombrière | ratios à calibrer | — |
| Critère solaire · productible | `pvgis` | grille régionale précalculée, plutôt qu'un appel par site | toute l'Europe | attribution obligatoire |
| Toiture · panneaux existants | `openpvmapper`, puis détection Radianz sur `ign-bdortho` | rattachement par `rnb_id` ; précision d'environ 75 %, 98 % quand trois sources concordent | 1 135 850 installations en toiture | CC BY 4.0 annoncée, mais contient des données OSM : à clarifier |
| Parking · ombrières existantes | détection Radianz sur `ign-bdortho` | — | probablement absentes d'OpenPVMapper | — |
| Parking · contour, surface | `enr-parkings-sup500` (Géoplateforme), `ign-bdtopo-parking`, OSM, détection | 214 649 parkings de plus de 500 m², dont 86 848 de plus de 1 500 m² | la BD TOPO ne relève les parkings privés qu'au-delà de 5 000 m² ; producteur et licence de la couche Géoplateforme inconnus | variable (OSM : ODbL) |
| Parcelle · contour, référence | `cadastre-etalab` | IDU (14 caractères) | national, trimestriel | Licence Ouverte |
| Droit · société propriétaire | `dgfip-pm` | IDU → SIREN, code droit, forme juridique | situation au 1er janvier 2026 ; sans les sociétés unipersonnelles ; SIREN fictifs « U… » ; plafond de 49,9 % des bâtiments de plus de 1 000 m² en Occitanie | Licence Ouverte 2.0 |
| Droit · raccourci par bâtiment | `cstb-bdnb-open` | table `rel_batiment_groupe_proprietaire_siren_open` | millésime 2026-02.b ; hors DOM | Licence Ouverte 2.0 |
| Organisation · forme, activité, état | `insee-sirene` | catégorie juridique, code APE, état, tranche d'effectif | stock mensuel ; NAF 2025 en janvier 2027 ; exclure les entrepreneurs individuels | Licence Ouverte 2.0 |
| Établissement · occupant | `insee-sirene-geoloc` | SIRET dont la position tombe dans l'emprise | qualité de géocodage variable | Licence Ouverte 2.0 |
| Poste électrique · identité | `rte-sites` | code poste à 5 caractères, nom, tension | **sans coordonnées depuis 2025** | Licence Ouverte 2.0 |
| Poste électrique · position | `bdtopo-energie`, `osm-power` (`ref:FR:RTE`) | 4 133 polygones dans la BD TOPO, dont 202 nommés | OSM sous ODbL | Licence Ouverte 2.0 ou ODbL |
| Commune → poste source | `registre-national-prod` | couples `codeINSEECommune` × `posteSource` | champ renseigné pour 98,8 % des installations solaires de 36 kW ou plus en Occitanie | Licence Ouverte 2.0 |
| Capacité réseau · poste source | `capareseau` | capacité réservée restante par poste | **consultation seule ; accord écrit de RTE requis pour réutiliser** | aucune licence ouverte |
| Capacité réseau · zone | `enedis-zones-contrainte` | zones rouges (environ 10 % du territoire), grises, blanches | aucun téléchargement trouvé | non vérifiée |
| Poste HTA/BT · position | `enedis-postes-htabt` | position, sans capacité | réseau Enedis | Licence Ouverte 2.0 |
| Gestionnaire du réseau | `ore-grd-commune` | Enedis ou entreprise locale de distribution, par commune | national | Licence Ouverte 2.0 |
| Zone réglementaire · patrimoine | `gpu-sup` (servitudes AC1, AC2, AC4), `merimee` | intersection géométrique | couverture du Géoportail de l'urbanisme partielle | Licence Ouverte |
| Zone réglementaire · urbanisme | `gpu-zonage` | zones U, AU, N, A | couverture partielle | Licence Ouverte |
| Zone réglementaire · risques, ICPE | `georisques` | PPR, zones inondables, ICPE (avec SIRET) | national | Licence Ouverte 2.0 |
| Zone réglementaire · zones d'accélération | `zaer` (Géoplateforme) | 58 654 zones pour les ombrières, 529 565 pour les toitures | licence non indiquée | non vérifiée |
| Unité administrative | `ign-admin-express`, `insee-cog` | commune, département, région ; codes NUTS et LAU en attributs | mise à jour mensuelle | Licence Ouverte 2.0 |
| Imagerie | `ign-bdortho` | orthophoto à 20 cm | renouvelée tous les 3 ans par département | Licence Ouverte 2.0 |

## 3. Autres pays : l'essentiel

- **Allemagne** (2/5). Parcelles ouvertes dans 15 Länder, la Bavière vend les siennes. Aucune donnée ouverte sur les propriétaires. Registre des entreprises en consultation unitaire. Le Marktstammdatenregister recense les installations (export quotidien, coordonnées au-delà de 30 kW). La carte des capacités de raccordement (§ 17c EnWG) n'est encore qu'un projet de loi. Premier marché : +17,9 GW installés en 2025.
- **Pays-Bas** (4/5). Cadastre, bâtiments (surfaces de toit dans 3DBAG), parkings et orthophotos à 8 cm sont nationaux et ouverts. Le jeu ouvert du registre des entreprises n'a ni nom ni numéro : il faut l'API payante (0,02 € par requête). Le propriétaire coûte 3,70 € par objet. Pas de registre des installations. Capacité publiée par zone. Marché en chute (1,4 GWc en 2025 contre 5,2 en 2023), réseau très congestionné.
- **Belgique** (3/5). Cadastre (CaPaKey) et registre des entreprises (BCE) fédéraux et ouverts. Bâtiments, imagerie et distribution d'électricité sont régionalisés. La Flandre impose le solaire aux sites consommant plus de 1 GWh par an, première échéance le 1er avril 2026.
- **Royaume-Uni** (3/5). Seul autre pays avec une liste ouverte des biens détenus par des sociétés (CCOD, Angleterre et pays de Galles). Companies House ouvert. Cartes de capacité par poste imposées par l'Ofgem deux fois par an. La base REPD recense 3 031 toitures de plus de 150 kW autorisées mais non construites. Pas d'orthophoto ouverte. Searchland y est installé.
- **Espagne** (4/5). Parcelles et bâtiments du Catastro (avec usage et nombre d'étages), mais sa licence est contradictoire et les propriétaires sont protégés, y compris les sociétés. Chaque distributeur publie chaque mois sa capacité par poste, au format fixé par la CNMC. Couche officielle des parkings dans la BTN. Orthophotos PNOA à 25 cm et LiDAR ouverts. Marché des entreprises : 846 à 855 MW en 2025, en baisse.
- **Italie** (2/5). Parcelles ouvertes (CC BY 4.0), mais pas de base nationale des bâtiments. Propriétaire par « visura » payante à l'unité. Capacité du réseau seulement qualitative. Seule orthophoto nationale ouverte : 2012. Gros marché : 6,5 GW en 2025, dont 2,9 GW dans l'industrie.
- **Portugal** (3/5). Cadastre partiel. E-REDES publie la capacité de 470 postes HT/MT et la position de 72 434 postes MT/BT (CC BY 4.0). Orthophotos 2025 à 25 cm et LiDAR 2024 ouverts. Aucun registre ouvert des entreprises. Marché : +252 MW d'autoconsommation au-delà de 30 kW en 2025.
