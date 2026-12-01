# Données ouvertes pour la prospection solaire sur toitures et parkings d'entreprises : Espagne, Italie, Portugal

Relevé arrêté au **1er décembre 2026**. Les affirmations renvoient à des sources primaires (producteur, portail officiel, texte publié au journal officiel) ; les quelques sources secondaires sont signalées comme telles et les chiffres viennent des documents cités. Quand un point n'a pas pu être contrôlé, il est marqué « non vérifié ».

Requête de référence transposée : « toitures > 1 000 m² et parkings > 1 500 m² sans panneaux, à moins de 5 km d'un poste source avec capacité d'accueil, propriétaire = société, dans une région donnée (Andalousie, Lombardie, Alentejo…), classés par puissance installable ».

## Matrice de synthèse

✅ ouvert et exploitable · ⚠️ partiel, régional ou sous conditions · ❌ indisponible

| Thème | Espagne | Italie | Portugal |
|---|---|---|---|
| 1. Parcelles cadastrales | ✅ Catastro national hors Pays basque et Navarre (cadastres foraux à part : Navarre et Álava en CC BY 4.0, Bizkaia et Gipuzkoa non vérifiés) ; licence à clarifier | ✅ Parcelles de l'Agenzia delle Entrate en CC BY 4.0 (hors provinces de Trente et Bolzano) | ⚠️ Cadastre en CC BY 4.0 mais partiel : 1,83 million de parcelles, surtout au sud du Tage |
| 2. Bâtiments officiels | ✅ Bâtiments du Catastro avec usage et nombre d'étages | ⚠️ Pas de bâtiments nationaux téléchargeables en masse ; bases topographiques régionales, base IGM en ODbL | ⚠️ Carte des constructions issue du LiDAR 2024 (expérimentale, CC BY 4.0, sans usage ni hauteur) ; base bâtiments de l'INE fermée |
| 3. Lien parcelle ↔ société | ❌ Titulaires = données protégées, y compris la raison sociale | ⚠️ « Visura per soggetto » payante à l'unité, par code fiscal du titulaire (usage pour une société déduit, non testé) ; aucune donnée en masse | ❌ Registre foncier payant à l'unité, rien d'ouvert |
| 4. Registre des entreprises | ⚠️ Fiche par société gratuite (portail des registradores), pas de téléchargement en masse ; BORME en PDF | ⚠️ Recherche gratuite, extraits payants, accès en masse sur convention | ❌ Seulement des statistiques agrégées en open data |
| 5. Adresses | ✅ CartoCiudad (IGN) en CC BY 4.0 + adresses du Catastro | ⚠️ ANNCSU en CC BY 4.0 ; coordonnées seulement quand la commune les a fournies | ⚠️ Base Nacional de Moradas (INE) en CC BY 4.0, publiée en 2018, service en maintenance le 1/12/2026 |
| 6. Réseau et capacité d'accueil | ✅ Fichiers mensuels normalisés (CSV/XLSX, coordonnées UTM) imposés par la CNMC + cartes nationales CNMC ; lignes dans la BTN | ⚠️ Cartes qualitatives de saturation (e-distribuzione) et agrégats par microzone (Terna) ; aucune valeur en MW par poste | ✅ Capacité d'accueil par poste HT/MT (E-REDES, trimestriel, CC BY 4.0) + 72 434 postes MT/BT géolocalisés |
| 7. Installations PV existantes | ⚠️ Statistiques par région (MITECO) ; centrales au sol dans la BTN ; pas de registre ouvert | ⚠️ Atlaimpianti (GSE) indisponible le 1/12/2026 et limité aux installations aidées ; open data GSE sous licence non commerciale | ⚠️ Unités d'autoconsommation agrégées par paroisse et code postal (E-REDES, mensuel, CC BY 4.0) |
| 8. Imagerie et LiDAR | ✅ PNOA 25 cm (CC BY 4.0) ; LiDAR 3e couverture à 5 pts/m² en cours de publication | ⚠️ Ortho nationale ouverte de 2012 (50 cm) seulement ; LiDAR national sur demande ; offres régionales | ✅ Ortho 2025 à 25 cm et LiDAR 2024 à 10 pts/m², les deux en CC BY 4.0 |
| 9. Urbanisme et zones protégées | ⚠️ SIU national figé en 2022 ; plans régionaux ; Natura 2000 ouvert | ⚠️ Plans communaux non centralisés ; sources nationales en grande partie non vérifiées | ⚠️ Occupation du sol (COS 2025) ouverte ; PDM, REN et RAN via SNIT avec licence contradictoire |
| 10. Obligations solaires | ⚠️ Obligations régionales datées (Baléares, Communauté valencienne, Navarre) + CTE pour le neuf > 1 000 m² | ⚠️ Obligation pour le neuf et les rénovations lourdes (D.lgs. 199/2021) ; transposition de l'EPBD non vérifiée | ⚠️ Seule l'obligation européenne (EPBD) est vérifiée ; transposition non vérifiée |

Note d'ingestion (thème 12, sur 5) : **Espagne 4**, **Portugal 3**, **Italie 2**.

## Constats transverses

1. **Le lien « parcelle ↔ société propriétaire » n'existe en donnée ouverte dans aucun des trois pays.** C'est le principal écart avec la France (fichier des parcelles des personnes morales). L'Espagne protège même la raison sociale des titulaires (art. 51 de la loi du Catastro). L'Italie est le seul des trois pays où une voie de recherche inverse a été identifiée : une « visura per soggetto » payante, à l'unité, sur le code fiscal du titulaire. Il faudra donc soit déduire la propriété (usage du bâtiment, siège social géocodé, enseignes), soit acheter des données privées, soit laisser le client faire la recherche foncière sur une liste courte.
2. **Les données de forte valeur du règlement (UE) 2023/138 sont publiées de façon inégale.** Parcelles : ouvertes dans les trois pays (avec une licence espagnole contradictoire). Bâtiments : seule l'Espagne publie une base officielle (le Portugal diffuse des emprises expérimentales extraites du LiDAR) ; l'INE portugais déclare sa base bâtiments « HVD » mais en restreint l'accès. Sociétés : aucun des trois pays n'offre de téléchargement en masse gratuit. En Espagne, une demande de mise à disposition déposée le 20/02/2026 sur datos.gob.es est toujours sans réponse en novembre 2026.
3. **Capacité réseau : l'Espagne est en avance.** La résolution CNMC du 30/04/2025 impose à chaque distributeur un fichier mensuel CSV/XLSX au même format, avec coordonnées UTM de chaque poste. Le Portugal publie en open data la capacité par poste HT/MT et la position de chaque poste MT/BT, ce qui sert aussi aux petites installations raccordées en basse tension. L'Italie ne publie que des niveaux de saturation qualitatifs.
4. **Imagerie : le Portugal est le mieux équipé** (ortho 2025 et LiDAR 2024 nationaux, CC BY 4.0, plus une carte des constructions extraite du LiDAR). L'Espagne est solide (PNOA, LiDAR 3e couverture en publication jusqu'en 2027). L'Italie n'a pas d'ortho nationale ouverte récente : la détection des panneaux devra s'appuyer sur des ortho régionales ou commerciales.
5. **Aucun pays n'a de registre ouvert des installations PV par site.** Le critère « sans panneaux » reposera sur la vision par ordinateur dans les trois pays. Les statistiques officielles servent seulement à calibrer la détection.
6. **Parkings : une seule couche officielle trouvée, en Espagne.** La BTN de l'IGN contient une classe « aparcamiento » (aires de stationnement en surface). Rien n'a été trouvé en Italie ni au Portugal (bases régionales italiennes et nomenclature COS non vérifiées) : il faudra OpenStreetMap et la détection sur imagerie.
7. **L'obligation européenne s'applique partout.** L'article 10 de la directive (UE) 2024/1275 (EPBD) impose, quand c'est techniquement et économiquement viable, des installations solaires sur les bâtiments non résidentiels neufs de plus de 250 m² au 31/12/2026, puis sur les bâtiments non résidentiels existants de plus de 500 m² qui font l'objet d'une rénovation importante, au 31/12/2027 ; transposition attendue au 29/05/2026. L'état de transposition n'a été vérifié dans aucun des trois pays (en Espagne, le projet de modification du CTE était encore en consultation fin 2025).

## Méthode et limites

- Sources consultées le 1er décembre 2026, en lecture seule. Certains contrôles ont été faits directement sur les services des producteurs : requêtes WFS (cadastres italien et portugais), API du catalogue SNIG (Portugal), API open data d'E-REDES.
- Le budget de recherche web a été épuisé en cours de travail. La fin du relevé (Italie et Portugal surtout) repose sur la lecture directe d'URL connues et des catalogues officiels ; certains points secondaires n'ont donc pas pu être cherchés et sont marqués « non vérifié ».
- Sites inaccessibles depuis l'environnement de travail : inspire-geoportal.ec.europa.eu et atla.gse.it (bloqués par le réseau de la session), e-justice.europa.eu (403), pages de l'IGM italien (403/503), API OGC de la DGT (délai dépassé), service INSPIRE de l'INE portugais (en maintenance le 1/12/2026), EUR-Lex (contenu vide ; texte de l'EPBD lu dans la copie du JOUE hébergée par le BOE).

---

# Espagne

## 1. Parcelles cadastrales

Le cadastre espagnol est national et géré par la Dirección General del Catastro (DGC), sauf dans les quatre territoires « foraux » (Navarre, Álava, Bizkaia, Gipuzkoa) qui tiennent leur propre cadastre. La DGC publie les thèmes INSPIRE parcelles (CP), adresses (AD) et bâtiments (BU) en téléchargement complet par commune.

**Point d'attention licence** : la fiche de métadonnées officielle du jeu de parcelles (catalogue IDEE, mise à jour le 21/05/2026) indique « CC BY 4.0 DG Catastro » et le classe en donnée de forte valeur. Mais la page INSPIRE du Catastro renvoie toujours à sa « Licencia de Acceso y Uso » de juillet 2016. Celle-ci n'autorise l'usage public et commercial qu'après « transformation » de l'information, interdit de diffuser l'information originale et interdit d'appeler le produit dérivé « cartografía catastral » ou « información catastral ». La licence de téléchargement massif (2011) exige en plus de citer la DGC et la date d'accès. Un protocole Catastro–ASEDIE (BOE du 16/07/2024) prévoit justement d'« analyser la licence et la politique de données ». Pour Radianz, qui transforme et joint les données, l'usage est permis dans les deux cas ; la redistribution brute des géométries ne l'est peut-être pas.

### Catastro – Parcelles cadastrales INSPIRE (`es-catastro-cp`)
- **Producteur** : Dirección General del Catastro (ministère des Finances).
- **Couverture** : environ 95 % du territoire (zones urbaines et rurales), tout le régime commun ; exclut le Pays basque et la Navarre.
- **Contenu utile** : parcelles cadastrales et îlots (schéma INSPIRE CP : référence cadastrale nationale, surface, étiquette ; noms exacts des champs non relus dans un fichier téléchargé). Le thème AD associé fournit les adresses rattachées aux parcelles.
- **Entités alimentées** : Parcelle, Adresse, Unité administrative.
- **Géométrie** : polygones.
- **Clés de jointure** : référence cadastrale de 20 caractères, obligatoire dans les actes, les baux et les contrats de fourniture d'électricité. En urbain : 7 caractères pour la parcelle, 7 pour la feuille de plan, 4 pour le bien, 2 de contrôle (exemple 9872023VH5797S0001WX) ; les 14 premiers caractères identifient la parcelle. En rural : province (2), commune (3), secteur (1), polygone (3), parcelle (5), bien (4), contrôle (2). Le Catastro utilise ses propres codes de délégation et de commune (exemple officiel : `del=50&mun=900`) ; prévoir une table de passage vers les codes INE (écart non vérifié commune par commune).
- **Mise à jour** : WMS et WFS à jour ; fichiers ATOM : « Los datos se actualizan 2 veces al año ».
- **Accès et format** : ATOM par commune (GML compressé), WFS `wfsCP.aspx`, WMS ; flux national https://www.catastro.hacienda.gob.es/INSPIRE/CadastralParcels/ES.SDGC.CP.atom.xml. Volume national non vérifié.
- **Licence** : contradictoire (voir ci-dessus) : « CC BY 4.0 DG Catastro » dans les métadonnées ; licence propre de 2016 sur le site du producteur (usage après transformation, citation de la DGC, interdiction de redistribuer l'original et de suggérer un produit officiel).
- **Limites connues** : pas de titulaires (données protégées, thème 3) ; Pays basque et Navarre à intégrer à part ; licence à faire confirmer par écrit avant toute redistribution des géométries.
- **Priorité** : P0, socle de la requête (parcelles et rattachement des bâtiments).
- **Références** : https://www.catastro.hacienda.gob.es/webinspire/index.html · https://www.idee.es/csw-codsi-idee/srv/api/records/ES_SDGC_CP · https://www.catastro.hacienda.gob.es/webinspire/documentos/Licencia.pdf · https://www.catastro.hacienda.gob.es/pdf/ovc/licdescargaES.pdf · https://www.catastro.hacienda.gob.es/es-ES/referencia_catastral.html · https://www.boe.es/diario_boe/txt.php?id=BOE-A-2024-14602
- **Confiance** : élevée sur le contenu et l'accès ; moyenne sur la licence applicable.

### Cadastres foraux de Navarre et du Pays basque (`es-catastros-forales`)
- **Producteur** : Gouvernement de Navarre (Registro de la Riqueza Territorial, diffusion IDENA/SITNA) ; Diputaciones forales d'Álava, de Bizkaia et de Gipuzkoa.
- **Couverture** : Navarre et les trois provinces basques.
- **Contenu utile** : parcelles cadastrales INSPIRE ; la Navarre publie aussi un téléchargement Shapefile.
- **Entités alimentées** : Parcelle (et Bâtiment, Adresse selon les territoires, non vérifié).
- **Géométrie** : polygones.
- **Clés de jointure** : références propres à chaque cadastre foral (format non vérifié).
- **Mise à jour** : non vérifiée.
- **Accès et format** : Navarre : service ATOM INSPIRE et Shapefile ; Álava : service ATOM INSPIRE. Bizkaia et Gipuzkoa : non vérifié.
- **Licence** : CC BY 4.0 pour la Navarre et l'Álava (fiches datos.gob.es) ; non vérifiée pour Bizkaia et Gipuzkoa.
- **Limites connues** : quatre producteurs supplémentaires, modèles et identifiants différents de ceux de la DGC.
- **Priorité** : P1 (P0 seulement si une région pilote inclut ces territoires).
- **Références** : https://datos.gob.es/es/catalogo/e0dat0002-navarra-cadastral-parcels-inspire · https://datos.gob.es/es/catalogo/e0dat0002-servicio-de-descarga-atom-inspire-de-alava
- **Confiance** : moyenne.

## 2. Bâtiments officiels

### Catastro – Bâtiments INSPIRE (`es-catastro-bu`)
- **Producteur** : Dirección General del Catastro.
- **Couverture** : même périmètre que les parcelles (hors Pays basque et Navarre).
- **Contenu utile** : schéma INSPIRE `BuildingExtended2D`. Pour `Building` : `bu-core2d:conditionOfConstruction` (ruin, declined, functional), `bu-core2d:dateOfConstruction`, `bu-core2d:externalReference` (lien vers la fiche cadastrale), `bu-ext2d:currentUse` (valeurs `1_residential`, `2_agriculture`, `3_industrial`, `4_1_office`, `4_2_retail`, `4_3_publicServices`), `bu-ext2d:numberOfBuildingUnits`, `bu-ext2d:numberOfDwellings`, `bu-ext2d:officialArea` (surface construite), `bu-ext2d:document` (photo de façade). Pour `BuildingPart` : `bu-ext2d:numberOfFloorsAboveGround` et `numberOfFloorsBelowGround`. `OtherConstruction` ne contient que les piscines.
- **Entités alimentées** : Bâtiment, Toiture (emprise et volumes par nombre d'étages), Parcelle (rattachement).
- **Géométrie** : polygones (bâtiment et parties de bâtiment).
- **Clés de jointure** : référence cadastrale de la parcelle (14 caractères) portée par le bâtiment.
- **Mise à jour** : deux fois par an (ATOM).
- **Accès et format** : ATOM par commune (fichiers GML `Building`, `BuildingPart`, `OtherConstruction`), WFS `wfsBU.aspx`, WMS ; flux https://www.catastro.hacienda.gob.es/INSPIRE/buildings/ES.SDGC.BU.atom.xml.
- **Licence** : même situation que les parcelles (licence du Catastro de 2016 ; CC BY 4.0 dans les métadonnées des parcelles ; métadonnées propres au jeu bâtiments non relues).
- **Limites connues** : un `Building` est « l'enveloppe de toutes les constructions avec volume au-dessus du sol de chaque parcelle » : plusieurs bâtiments physiques d'une même parcelle sont fusionnés. La hauteur se déduit du nombre d'étages, pas d'une mesure. L'usage est celui du Catastro, pas l'activité réelle.
- **Priorité** : P0, source directe des toitures de plus de 1 000 m² et de leur usage (industriel, bureaux, commerce).
- **Références** : https://www.catastro.hacienda.gob.es/webinspire/index.html · https://www.idee.es/resources/presentaciones/JIIDE17/Apresentacoes_JIIDE2017_Conjunto_datos_edificios_BU_en_la_Direccion_General_del_Catastro_Pablo_Gomez_Dominguez.pdf
- **Confiance** : élevée (attributs décrits par le Catastro lui-même ; présentation de 2017, structure inchangée selon la page INSPIRE actuelle).

La **Base Topográfica Nacional** de l'IGN (fiche `es-btn-energia`, thème 6) contient aussi une couche « 0507S Edificación » et, utile pour les parkings, la classe « 0567S Instalación recreativa » avec la valeur `TIPO_0567 = 10 APARCAMIENTO` (« área en superficie destinada habitualmente a aparcar vehículos », hors stationnement en bord de rue). C'est la seule couche officielle de parkings trouvée dans les trois pays ; son exhaustivité n'a pas été vérifiée.

## 3. Lien parcelle ↔ société propriétaire

**Pas de donnée ouverte.** Le texte refondu de la loi du Catastro (RDL 1/2004, art. 51) classe comme « datos protegidos » le nom, les prénoms, la **raison sociale**, le code d'identification et le domicile des titulaires, ainsi que la valeur cadastrale. L'article 53 n'en ouvre l'accès qu'avec le consentement écrit du titulaire ou pour des intérêts légitimes limités : notaires et registradores, voisins, titulaires de droits sur le bien, héritiers, recherche, administrations. Contrairement à la France, les personnes morales ne sont donc pas exclues de la protection.

Alternatives :
- **Registro de la Propiedad** (Colegio de Registradores) : extraits (« nota simple ») payants, bien par bien ; conditions et tarifs non vérifiés.
- **Déduction** : usage cadastral du bâtiment (`3_industrial`, `4_1_office`, `4_2_retail`) + siège social des sociétés (BORME, registradores) géocodé à l'adresse ; fiable pour les sièges, faible pour les sites secondaires et les bailleurs.
- **Données privées** (bases d'entreprises géocodées) : non évaluées ici.

Références : https://www.boe.es/buscar/act.php?id=BOE-A-2004-4163 (texte consolidé au 24/12/2022, art. 51 et 53). Confiance : élevée.

## 4. Registre des entreprises

### Portail open data des registradores (`es-registradores-opendata`)
- **Producteur** : Colegio de Registradores de la Propiedad, Mercantiles y de Bienes Muebles (CORPME), pour le Registro Mercantil.
- **Couverture** : sociétés inscrites au Registro Mercantil.
- **Contenu utile** : informations de base de chaque société, accessibles « de forma directa y gratuita » en application de l'art. 17.5 du Code de commerce modifié par la loi 11/2023 ; recherche par NIF ou par identifiant registral unique (IRUS). Liste exacte des champs non vérifiée (portail inaccessible depuis l'environnement de travail).
- **Entités alimentées** : Organisation.
- **Géométrie** : aucune (adresse du siège en texte).
- **Clés de jointure** : NIF ; IRUS ; EUID au format « ES + code du registre + . + numéro + chiffre de contrôle » (RD 442/2023).
- **Mise à jour** : non vérifiée.
- **Accès et format** : consultation société par société ; une « API Mercantil » existe mais n'est décrite que dans des conventions avec des administrations (convention avec la Police nationale, BOE du 20/10/2026). **Pas de téléchargement en masse** : une demande d'ouverture en masse au titre du règlement 2023/138, déposée sur datos.gob.es le 20/02/2026, est au statut « Asignado » sans réponse au 19/11/2026.
- **Licence** : non vérifiée.
- **Limites connues** : pas de mise en œuvre en masse des données de forte valeur « sociétés » ; pas de géolocalisation.
- **Priorité** : P0 (qualifier le propriétaire comme société), mais inutilisable en masse aujourd'hui.
- **Références** : https://opendata.registradores.org/ · https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-21848 · https://datos.gob.es/es/solicitud-de-datos/datos-mercantiles-informacion-basica-de-empresas
- **Confiance** : moyenne.

### BORME – Boletín Oficial del Registro Mercantil (`es-borme`)
- **Producteur** : Agencia Estatal Boletín Oficial del Estado (BOE).
- **Couverture** : actes inscrits au Registro Mercantil (constitutions, nominations, changements de siège…), publiés chaque jour ouvré.
- **Contenu utile** : sommaire quotidien en XML ou JSON avec liens vers les publications (PDF par province, non vérifié en détail).
- **Entités alimentées** : Organisation (création, siège, dirigeants, dissolution).
- **Géométrie** : aucune.
- **Clés de jointure** : dénomination sociale ; présence du NIF dans les actes non vérifiée.
- **Mise à jour** : quotidienne.
- **Accès et format** : API `GET /datosabiertos/api/borme/sumario/{aaaammdd}` (XML, JSON), schéma XSD fourni ; les actes eux-mêmes doivent être extraits des PDF.
- **Licence** : conditions de réutilisation du BOE (« aviso legal ») ; nom exact non relu.
- **Limites connues** : reconstitution d'un registre complet par extraction de PDF ; historique à reconstruire.
- **Priorité** : P1.
- **Références** : https://www.boe.es/datosabiertos/ · https://www.boe.es/datosabiertos/documentos/APIsumarioBORME.pdf
- **Confiance** : moyenne.

## 5. Adresses

### CartoCiudad – Adresses (`es-cartociudad`)
- **Producteur** : Instituto Geográfico Nacional (IGN) / CNIG, avec des sources nationales, régionales et locales (dont les gouvernements basque et navarrais).
- **Couverture** : toute l'Espagne.
- **Contenu utile** : adresses (portails et points kilométriques), noms et types de voies officiels, réseau routier, entités de population, unités administratives, îlots cadastraux. Les codes postaux sont visibles mais non téléchargeables.
- **Entités alimentées** : Adresse, Unité administrative.
- **Géométrie** : points (adresses), lignes (voies).
- **Clés de jointure** : identifiants INSPIRE `ad:Address` ; lien avec le Catastro via les îlots cadastraux (non vérifié en détail).
- **Mise à jour** : non indiquée sur la fiche.
- **Accès et format** : téléchargement par province (GeoPackage compressé), API Features https://api-features.idee.es/collections/address, WFS INSPIRE, géocodeur.
- **Licence** : CC BY 4.0 ; jeu classé donnée de forte valeur (catégories Géospatial et Adresses).
- **Limites connues** : codes postaux non téléchargeables.
- **Priorité** : P1 (géocodage des sièges sociaux, présentation des résultats).
- **Références** : https://datos.gob.es/gl/catalogo/e0dat0002-direcciones-postales-de-cartociudad · https://centrodedescargas.cnig.es/CentroDescargas/cartociudad
- **Confiance** : élevée.

## 6. Réseau électrique et capacité d'accueil

Le cadre est le plus abouti des trois pays. La circulaire CNMC 1/2021 (art. 12) oblige les gestionnaires de transport et de distribution à publier **au moins chaque mois**, pour chaque barre de tension supérieure à 1 kV : nom, géoréférencement, tension, capacité d'accès disponible, capacité occupée et capacité des demandes en cours. Depuis la résolution CNMC du 30/04/2025, le format est le même pour tous les distributeurs. Deux points d'actualité :
- **Transport** : la planification du réseau de transport à l'horizon 2030 a été publiée au BOE le 26/11/2026. REE a deux mois pour recalculer les capacités ; pendant ce délai, l'admission des demandes d'accès au réseau de transport est suspendue et ne reprend que le **27/01/2027**. Les capacités affichées avant cette date ne sont plus valables.
- **Demande** : les cartes de capacité firme pour la consommation (résolution CNMC RDC/DE/002/25) sont publiées depuis le 9/09/2025. La CNMC indique que plus de 60 % des demandes d'accès de consommation et de stockage ont été refusées en 2024 (environ 40 GW), faute de capacité.

Pour une toiture d'entreprise, la plupart des projets se raccordent au réseau de distribution, souvent en basse ou moyenne tension : la capacité publiée au poste (> 1 kV) reste un indicateur, pas une garantie.

### Capacité d'accès des distributeurs au format CNMC (`es-capacidad-distribucion`)
- **Producteur** : chaque gestionnaire de réseau de distribution (e-distribución, i-DE, UFD, etc.) ; format fixé par la CNMC.
- **Couverture** : tous les postes et barres de plus de 1 kV des réseaux de distribution (la CNMC compte plus de 300 distributeurs ; les plus petits n'ont pas été contrôlés).
- **Contenu utile** : colonnes imposées pour la production : « Gestor de red », « Provincia », « Municipio », « Coordenada UTM X », « Coordenada UTM Y », « Subestación », « Nivel de Tensión (kV) », « Capacidad disponible (MW) », « Capacidad comprometida por cuestiones regulatorias », « Capacidad ocupada (MW) », « Capacidad admitida y no resuelta (MW) », « Posiciones ocupadas », « Posiciones libres », « Nudo Afección RdT », « Nudo limitado por Scc », « Nudo 0* », « Comentarios ». Fichier équivalent pour la consommation (« Capacidad firme disponible (MW) », etc.).
- **Entités alimentées** : Poste électrique, Capacité réseau.
- **Géométrie** : points (coordonnées ETRS89 UTM, fuseau 30 pour la péninsule, 28 pour les Canaries, 31 pour les Baléares).
- **Clés de jointure** : code du gestionnaire (R1xxx, repris dans le nom de fichier) + nom de poste ; nœud du réseau de transport affecté (« Nudo Afección RdT »).
- **Mise à jour** : mensuelle, dans les cinq premiers jours du mois suivant. Exemple vérifié : e-distribución publie des fichiers datés du 4/11/2026 (« 2026_11_04 »), pour e-distribución (R1299), EASA (R1026) et le distributeur de Ceuta (R1030).
- **Accès et format** : XLSX et CSV nommés « aaaa_mm_dd_R1xxx_generación » / « _demanda », sur le site de chaque distributeur.
- **Licence** : non indiquée sur les pages consultées ; publication imposée par la réglementation (conditions de réutilisation à confirmer).
- **Limites connues** : valeurs indicatives, « ni cumulatives ni simultanées » ; un nœud à 0 MW entraîne le rejet des demandes ; les colonnes « posiciones » ne s'appliquent qu'un an après l'entrée en vigueur de l'obligation côté demande ; collecte nécessaire auprès de chaque distributeur.
- **Priorité** : P0, critère « poste source avec capacité d'accueil ».
- **Références** : https://www.boe.es/diario_boe/txt.php?id=BOE-A-2025-9913 · https://edistribucion.com/en/red-electrica/Nodos_capacidad_acceso.html · https://cnmc.es/prensa/acceso-firme-redes-distribucion-electrica-20250611
- **Confiance** : élevée.

### Cartes nationales de capacité de la CNMC (`es-cnmc-mapas`)
- **Producteur** : Comisión Nacional de los Mercados y la Competencia (CNMC), à partir des données transmises par les gestionnaires (circulaire informative 6/2025 du 7/10/2025).
- **Couverture** : réseaux de transport et de distribution, toute l'Espagne.
- **Contenu utile** : deux cartes interactives (production, consommation) ; filtres par gestionnaire, province, tension, positions libres, nœud réservé, capacité minimale et maximale ; pour le transport, capacité par technologie.
- **Entités alimentées** : Poste électrique, Capacité réseau.
- **Géométrie** : points.
- **Clés de jointure** : non vérifiées.
- **Mise à jour** : mensuelle (communiqué du 15/04/2026).
- **Accès et format** : applications ArcGIS Experience (production : https://experience.arcgis.com/experience/0dac803d644f41519fdd11da11ef10ae ; consommation : https://experience.arcgis.com/experience/c7dc433cb2e44d53a908a8a467523f5a). Aucun fichier téléchargeable proposé ; les services ArcGIS sous-jacents n'ont pas été testés.
- **Licence** : non indiquée ; données affichées « sans engager la CNMC ».
- **Limites connues** : pas de téléchargement officiel ; réutilisation des services sous-jacents à faire valider.
- **Priorité** : P1 (contrôle de cohérence, source unique si la CNMC ouvre un téléchargement).
- **Références** : https://www.cnmc.es/prensa/mapas-capacidad-redes-electricas-20260415 · https://www.cnmc.es/sectores-que-regulamos/energia/supervision-del-mercado-electrico/informe-acceso-y-conexion-redes
- **Confiance** : élevée.

### REE – Capacité d'accès des nœuds du réseau de transport (`es-ree-capacidad`)
- **Producteur** : Red Eléctrica (REE), gestionnaire du réseau de transport.
- **Couverture** : nœuds du réseau de transport (liste non relue).
- **Contenu utile** : liste « Capacidad de acceso disponible y ocupada en los nudos de la red de transporte » ; fichier des seuils WSCR par nœud ; liste des nœuds limités par compensateurs synchrones.
- **Entités alimentées** : Poste électrique, Capacité réseau.
- **Géométrie** : non vérifiée (la liste est citée sans lien direct).
- **Clés de jointure** : nom du nœud ; correspond à « Nudo Afección RdT » des fichiers des distributeurs.
- **Mise à jour** : mensuelle ; recalcul en cours après la planification 2030 (BOE du 26/11/2026), procédures suspendues jusqu'au 27/01/2027.
- **Accès et format** : page web ; seuils WSCR en XLSX ; format de la liste non vérifié.
- **Licence** : non vérifiée.
- **Limites connues** : utile pour les grands projets seulement ; capacités transitoirement caduques.
- **Priorité** : P1.
- **Références** : https://www.ree.es/es/clientes/generador/acceso-conexion/conoce-la-capacidad-de-acceso
- **Confiance** : élevée sur le calendrier, moyenne sur le format.

### Base Topográfica Nacional – thème Énergie (`es-btn-energia`)
- **Producteur** : IGN / CNIG (avec intégration de bases régionales).
- **Couverture** : toute l'Espagne, échelles 1:2 000 à 1:25 000.
- **Contenu utile** : `0710L Línea eléctrica` avec l'attribut de tension `TENSI_0710` (moins de 100 kV, 100-150 kV, 220 kV, 400 kV) ; `0716P Torre de alta tensión` ; `0719S Transformación eléctrica` (sous-stations et transformateurs) ; `0713S Central eléctrica`, dont le type `FOTOVOLTAICA` (centrales au sol). Le même produit contient les bâtiments (`0507S Edificación`) et les parkings de surface (`0567S`, type 10 « APARCAMIENTO »).
- **Entités alimentées** : Ligne électrique, Poste électrique, Installation de production, Bâtiment, Parking, Point d'intérêt.
- **Géométrie** : lignes (tracé capturé de pylône en pylône), polygones (postes, centrales), points (pylônes).
- **Clés de jointure** : identifiants BTN ; noms des sous-stations (jointure avec les fichiers de capacité par nom ou proximité).
- **Mise à jour** : mises à jour périodiques par zone ; date d'alta par objet (`F_ALTA`) ; dernière version non vérifiée.
- **Accès et format** : téléchargement par thème sur le centre de téléchargement du CNIG, services web.
- **Licence** : CC BY 4.0 (« licencia de uso de los productos y servicios geográficos del IGN »), mention de la source obligatoire.
- **Limites connues** : les lignes souterraines ne sont pas capturées ; pas de capacité ; exhaustivité des petites lignes et des parkings non vérifiée.
- **Priorité** : P1 (lignes et postes), P0 pour les parkings faute d'autre source officielle.
- **Références** : https://www.ign.es/resources/docs/IGNCnig/BTN/ESPBTN.pdf · https://www.ign.es/web/es/ign/portal/base-topografica-nacional
- **Confiance** : élevée.

## 7. Installations photovoltaïques existantes

Il n'existe pas de registre ouvert des installations par site. Le registre administratif d'autoconsommation (RD 244/2019) a une finalité statistique ; aucune extraction publique par installation n'a été trouvée. Les centrales au sol figurent dans la BTN (fiche précédente) ; les toitures équipées devront être détectées sur l'imagerie.

### MITECO – Statistique annuelle de l'autoconsommation (`es-miteco-autoconsumo`)
- **Producteur** : Ministerio para la Transición Ecológica y el Reto Demográfico (MITECO), sous-direction des statistiques énergétiques.
- **Couverture** : Espagne, par communauté autonome.
- **Contenu utile** : puissance PV cumulée en autoconsommation par communauté autonome (MW), énergie nette nationale ; stockage. Fin 2025 : **8 840,81 MW** (Andalousie 1 698,74 ; Catalogne 1 390,95 ; Communauté valencienne 1 255,23…). Fin 2024 : 8 255,62 MW. Les valeurs régionales ont été révisées entre les deux éditions (Catalogne : 1 756,66 MW fin 2024), d'où des comparaisons fragiles.
- **Entités alimentées** : Installation de production (agrégats), Unité administrative.
- **Géométrie** : aucune.
- **Clés de jointure** : nom de la communauté autonome.
- **Mise à jour** : annuelle ; l'édition 2025 utilise les informations disponibles au 27/11/2026.
- **Accès et format** : ODS et PDF.
- **Licence** : non indiquée sur la page.
- **Limites connues** : pas de détail par segment (industriel, commercial), ni par commune.
- **Priorité** : P2 (calibrage et argumentaire marché).
- **Références** : https://www.miteco.gob.es/es/energia/estrategia-normativa/balances/publicaciones/estadistica-de-autoconsumo-y-almacenamiento-energetico-anual.html · https://www.miteco.gob.es/content/dam/miteco/es/energia/files-1/balances/Publicaciones/Documents/autoconsumo-2025/Estadistica%20Anual%20Autoconsumo%20y%20Almacenamiento_2025.pdf
- **Confiance** : élevée.

## 8. Imagerie aérienne et LiDAR

### PNOA – Orthophotos « máxima actualidad » (`es-pnoa-orto`)
- **Producteur** : IGN / CNIG, avec les communautés autonomes (Plan Nacional de Ortofotografía Aérea).
- **Couverture** : toute l'Espagne, par zones renouvelées à tour de rôle.
- **Contenu utile** : mosaïques des orthophotos les plus récentes, 25 cm en général (20 cm aux Canaries). Les vols 2025 couvrent la région de Murcie et l'Estrémadure (mosaïques créées en janvier-février 2026). Des « ortoimágenes verdaderas » (orthos vraies, 15 ou 25 cm) existent sur certaines zones (2025 : Murcie, Cartagena, Cáceres, Badajoz). Les fotogramas des vols 2021 à 2025 sont aussi diffusés.
- **Entités alimentées** : Imagerie (détection des panneaux, des parkings, des emprises de toiture).
- **Géométrie** : raster.
- **Clés de jointure** : dalles MTN25, coordonnées.
- **Mise à jour** : plusieurs mises à jour par an selon les zones ; cycle de couverture complète non vérifié.
- **Accès et format** : téléchargement COG ou ECW (centre de téléchargement CNIG), WMS INSPIRE https://www.ign.es/wms-inspire/pnoa-ma, WMTS, tuiles TMS.
- **Licence** : CC BY 4.0 ; jeu classé donnée de forte valeur (Ortoimágenes).
- **Limites connues** : mosaïque de dates et de résolutions hétérogènes (âge à contrôler zone par zone) ; à 25 cm, la détection des panneaux en toiture est réaliste mais doit être validée sur échantillon (appréciation).
- **Priorité** : P0 (critère « sans panneaux », détection des parkings).
- **Références** : https://pnoa.ign.es/pnoa-imagen/productos-a-descarga · https://datos.gob.es/es/catalogo/e0dat0002-ortofotos-pnoa-anual-de-2025-maxima-actualidad · https://datos.gob.es/es/catalogo/e0dat0002-ortoimagenes-verdaderas-de-2025
- **Confiance** : élevée.

### PNOA-LiDAR (`es-pnoa-lidar`)
- **Producteur** : IGN / CNIG et communautés autonomes.
- **Couverture** : toute l'Espagne ; 1re couverture à 0,5 pt/m² ; 3e couverture à **5 pts/m²** homogène.
- **Contenu utile** : nuages de points (produits NPC01 à NPC03), modèles numériques de terrain et de surface, produits dérivés. 3e couverture : Catalogne dès 2021, autres régions à partir de 2023 ; derniers vols terminés en février-mars 2026 (Asturies, Galice, Castille-et-León) ; plusieurs publications prévues entre le second semestre 2026 et le premier semestre 2027 (tableau d'état de septembre 2026).
- **Entités alimentées** : Altimétrie, Toiture (pentes, hauteur, ombrage), Bâtiment.
- **Géométrie** : nuages de points ; rasters MNT/MNS.
- **Clés de jointure** : dalles de 2 × 2 km (coordonnées UTM).
- **Mise à jour** : par couverture (pluriannuelle).
- **Accès et format** : LAZ (1re couverture : dalles de 2 × 2 km, colorisées RVB), centre de téléchargement CNIG.
- **Licence** : conditions d'usage de l'IGN (« Condiciones_licenciaUso_IGN.pdf ») ; les produits IGN sont diffusés en CC BY 4.0 (spécification BTN), application explicite au LiDAR non relue.
- **Limites connues** : publication de la 3e couverture inégale selon les régions jusqu'en 2027 ; classification parfois incomplète (classes « en amélioration »).
- **Priorité** : P1 (calcul de puissance installable fine, ombrage).
- **Références** : https://pnoa.ign.es/pnoa-lidar/tercera-cobertura · https://datos.gob.es/en/catalogo/e00125901-spaignlidarserie2014
- **Confiance** : élevée.

## 9. Urbanisme, contraintes et zones protégées

L'urbanisme relève des communautés autonomes et des communes. Le système national SIU agrège la classification des sols, mais sa dernière mise à jour publiée date de 2022. Les données de chaque communauté autonome (plans régionaux, visualiseurs) n'ont pas été inventoriées ici.

### SIU – Sistema de Información Urbana (`es-siu`)
- **Producteur** : Ministerio de Vivienda y Agenda Urbana (MIVAU), avec les communautés autonomes.
- **Couverture** : Espagne.
- **Contenu utile** : classes de sol, zones de développement urbain et degré de développement.
- **Entités alimentées** : Zone réglementaire.
- **Géométrie** : polygones.
- **Clés de jointure** : codes communaux (non vérifiés).
- **Mise à jour** : semestrielle annoncée ; **dernière mise à jour 1/03/2022** selon datos.gob.es.
- **Accès et format** : Shapefile (378 Mo) depuis le site du ministère ; un lien de téléchargement signalé cassé en mars 2024 par un utilisateur.
- **Licence** : renvoi aux « condiciones de uso » du ministère ; nom de licence non indiqué.
- **Limites connues** : ancienneté ; pas de règlement d'urbanisme détaillé.
- **Priorité** : P2 (le critère urbanisme n'est pas dans la requête de référence).
- **Références** : https://datos.gob.es/es/catalogo/e05233601-siu-datos-graficos
- **Confiance** : moyenne.

### Red Natura 2000 – Banco de Datos de la Naturaleza (`es-natura2000`)
- **Producteur** : MITECO.
- **Couverture** : Espagne (sites transmis à la Commission européenne).
- **Contenu utile** : périmètres des ZEC/LIC et ZEPA, formulaires standard, dictionnaire de données.
- **Entités alimentées** : Zone réglementaire.
- **Géométrie** : polygones.
- **Clés de jointure** : codes de site Natura 2000.
- **Mise à jour** : données mises à jour au 13/12/2024 (fiche INSPIRE citée par le MITECO).
- **Accès et format** : Shapefile, GeoJSON, GML, KMZ.
- **Licence** : non relue.
- **Limites connues** : les autres protections (espaces naturels régionaux, patrimoine) sont dispersées.
- **Priorité** : P2.
- **Références** : https://www.miteco.gob.es/es/biodiversidad/servicios/banco-datos-naturaleza/informacion-disponible/rednatura2000_descargas.html
- **Confiance** : moyenne.

## 10. Obligations solaires

| Texte | Champ | Seuils | Échéances | Source |
|---|---|---|---|---|
| Directive (UE) 2024/1275 (EPBD), art. 10.3 | Tous les États membres | Bâtiments publics et non résidentiels neufs > 250 m² ; non résidentiels existants > 500 m² en cas de rénovation importante ou de travaux soumis à permis (toiture, installation technique) ; parkings couverts neufs adjacents à des bâtiments | 31/12/2026 (neufs) ; 31/12/2027 (existants > 500 m²) ; 31/12/2029 (parkings couverts neufs, résidentiel neuf) ; transposition au 29/05/2026 | https://www.boe.es/doue/2024/1275/L00001-00068.pdf |
| Código Técnico de la Edificación, DB HE5 (RD 450/2022) | Espagne | Bâtiments neufs, extensions et réhabilitations intégrales de plus de 1 000 m² construits ; facteur 0,010 kW/m² hors résidentiel privé (source secondaire ; texte du BOE non relu) | En vigueur ; projet de modification transposant partiellement l'EPBD en consultation du 7/11 au 9/12/2025, adoption non vérifiée | https://www.codigotecnico.org/ · https://normatia.com/es/normativa/cte-db-he/2022/seccion-he-5-generacion-minima-de-energia-electrica-procedente-de-fuentes-renovables/ |
| Baléares, loi 10/2019, art. 53 (modifié par la loi 7/2024) | Îles Baléares | Parkings privés neufs > 1 000 m² en sol urbain : couverts de PV ; **parkings privés existants ≥ 1 500 m² avec ≥ 50 kW souscrits : PV d'autoconsommation** (sur le parking ou en toiture) ; parkings publics > 1 000 m² ; toitures de bâtiments > 5 000 m² construits ou > 1 000 m² d'emprise (neuf, réforme intégrale, changement d'usage) | Neuf : depuis le 1/01/2020 ; **existants : avant le 1/01/2025, ou le 1/01/2027 pour les entreprises ou administrations ayant plus de dix parkings** | https://www.boe.es/buscar/act.php?id=BOE-A-2019-5579 |
| Communauté valencienne, loi 6/2022, art. 55 | Communauté valencienne | Parkings privés neufs > 1 000 m² : couverts de PV si techniquement viable ; existants ≥ 1 500 m² et ≥ 50 kW : simple « promotion » ; parkings publics > 1 000 m² ; toitures des bâtiments de plus de 250 m² d'emprise, obligation visant le neuf et les réformes intégrales ou changements d'usage de plus de 500 m² (rédaction ambiguë) | Aucune échéance trouvée ; l'État a soulevé des objections sur les art. 55 et 56 (commission bilatérale), issue non vérifiée ; texte consolidé au 31/05/2025 | https://www.boe.es/buscar/act.php?id=BOE-A-2023-4378 |
| Navarre, loi forale 4/2022, art. 39 et 42 | Navarre | Parkings privés neufs > 500 m² liés à des bâtiments tertiaires, commerciaux, industriels ou dotationnels : couverts de PV ; **existants ≥ 1 500 m² et ≥ 50 kW : renouvelables couvrant plus de 50 % de la consommation** ; parkings publics > 1 000 m² ; **bâtiments existants à usage commercial, industriel ou dotationnel : PV d'ici 2030 au-delà de 4 000 m² (35 % de la consommation), d'ici 2040 au-delà de 2 000 m² (40 %)** | 2030 et 2040 pour les bâtiments existants ; pas d'échéance dans l'art. 42 pour les parkings (dispositions transitoires non vérifiées) | https://www.boe.es/buscar/act.php?id=BOE-A-2022-6402 |
| Catalogne, décret-loi 16/2019 | Catalogne | Facilite l'implantation (toitures, pergolas de parkings) sans obligation | — | https://www.boe.es/buscar/act.php?id=BOE-A-2020-445 |

Les autres communautés autonomes (Andalousie, Canaries, Madrid…) n'ont pas été vérifiées.

## 11. Organisation territoriale et fragmentation

- 17 communautés autonomes, 2 villes autonomes (Ceuta, Melilla), 50 provinces et **8 132 communes** au 1/01/2025 (INE).
- **Cadastre** : 5 producteurs (DGC + Navarre + 3 provinces basques), avec des formats et des identifiants différents.
- **Réseau** : un fichier mensuel par distributeur (plus de 300 selon la CNMC), heureusement au même format depuis 2025 ; le gros de la population est couvert par quelques grands distributeurs (parts de marché non vérifiées).
- **Urbanisme** : 17 législations régionales et des plans communaux ; seul le SIU (2022) donne une vue nationale.
- **Obligations solaires** : régionales, avec des seuils différents.
- Effort d'ingestion estimé : faible pour le cadastre, les bâtiments, les adresses et l'imagerie (sources nationales uniques) ; moyen pour le réseau (collecte mensuelle multi-distributeurs) ; élevé pour l'urbanisme.

Référence : https://ine.es/daco/daco42/codmun/cod_num_muni_provincia_ccaa.htm

## 12. Verdict Espagne

**Facilité d'ingestion : 4/5.** Les toitures (bâtiments du Catastro avec usage et étages), les parkings de surface (BTN), les postes avec capacité (format CNMC, coordonnées UTM), l'imagerie (PNOA) et le LiDAR sont nationaux, ouverts et homogènes.

**Manques pour la requête de référence :**
1. Propriétaire société : impossible en donnée ouverte (raison sociale protégée) ; registre des sociétés consultable à l'unité seulement.
2. Licence du Catastro ambiguë (licence de 2016 contre CC BY 4.0 dans les métadonnées) : faire valider l'usage commercial et la redistribution.
3. Installations PV existantes : aucun registre par site ; détection obligatoire.
4. Capacité du réseau de transport invalide jusqu'au 27/01/2027 (recalcul après la planification 2030).

**Dynamique du marché (toitures et parkings d'entreprises) :**
- APPA Renovables (note du 17/02/2026) : 1 214 MW d'autoconsommation installés en 2025 (-15 %), dont **846 MW en commercial et industriel (70 %)** ; 9 590 MW cumulés ; troisième année de baisse ; 2 183 GWh non valorisés faute de capacité réseau ou par bridage.
- UNEF (note du 29/01/2026) : 1 139 MW installés en 2025 (-3,7 %), dont **679 MW industriels (+0,7 %) et 176 MW commerciaux (-15 %)** ; environ 9,3 GW cumulés.
- MITECO (statistique officielle) : 8 840,81 MW cumulés fin 2025.
- Les deux associations divergent de 75 MW sur le total (1 214 contre 1 139 MW) mais concordent sur le commercial et industriel (846 contre 855 MW), soit 70 à 75 % des installations annuelles, sur un marché qui se contracte.

Références : https://www.appa.es/wp-content/uploads/2026/02/NdP-APPA-Renovables-El-autoconsumo-consolida-su-aportacion-pero-encadena-tres-anos-de-contraccion-y-reclama-una-fiscalidad-estable_vf.pdf · https://www.unef.es/en/comunicacion/comunicacion-post/solar-self-consumption-in-spain-reaches-93-gw-of-installed-capacity

---

# Italie

## 1. Parcelles cadastrales

L'Agenzia delle Entrate (AdE) publie la cartographie cadastrale des parcelles en donnée de forte valeur : téléchargement en masse, WFS et WMS, sous CC BY 4.0. La presse spécialisée date l'ouverture du téléchargement de février 2025 ; la consultation sous CC BY 4.0 remonte à septembre 2020 (communiqué de l'AdE du 24/09/2020, non relu). Le cadastre est national sauf dans les territoires où les provinces autonomes de Trente et de Bolzano le gèrent par délégation de l'État.

### Agenzia delle Entrate – Cartographie cadastrale des parcelles (`it-ade-particelle`)
- **Producteur** : Agenzia delle Entrate (services cadastraux, cartographiques et de publicité immobilière).
- **Couverture** : Italie, sauf les territoires gérés par les provinces autonomes de Trente et de Bolzano.
- **Contenu utile** : objets `CP:CadastralParcel` et `CP:CadastralZoning` (feuilles). Champs relevés sur le WFS le 1/12/2026 : `INSPIREID_LOCALID` (ex. `IT.AGE.PLA.H501A048800.2`), `INSPIREID_NAMESPACE`, `LABEL` (numéro de parcelle), `NATIONALCADASTRALREFERENCE` (ex. `H501A048800.2`), `ADMINISTRATIVEUNIT` (ex. `H501`). Le téléchargement en masse ne contient **que les parcelles** : ni bâtiments, ni qualité de culture, ni titulaires.
- **Entités alimentées** : Parcelle, Unité administrative.
- **Géométrie** : polygones ; WFS en EPSG:6706 (RDN2008 géographique).
- **Clés de jointure** : référence nationale = code Belfiore de la commune (4 caractères, H501 = Rome) + section + feuille + allegato/développement, puis « . » + numéro de parcelle (découpage interne déduit d'un exemple, non documenté). Pas de lien ouvert avec le Catasto Fabbricati (unités immobilières, catégories).
- **Mise à jour** : téléchargement semestriel ; WFS à jour.
- **Accès et format** : ZIP national ou régional, agrégé par région et province, avec un GML compressé par commune ; WFS https://wfs.cartografia.agenziaentrate.gov.it/inspire/wfs/owfs01.php ; WMS INSPIRE 1.3.0 ; limite de requêtes simultanées. Métadonnées au RNDT et sur dati.gov.it.
- **Licence** : CC BY 4.0 ; « è obbligatorio citarne la titolarità » (citer l'AdE comme titulaire) ; aucune responsabilité de l'AdE.
- **Limites connues** : pas de bâtiments ni de propriétaires ; Trentin-Haut-Adige absent ; des tiers signalent des erreurs et des parcelles manquantes dans certaines communes (non vérifié).
- **Priorité** : P0.
- **Références** : https://www.agenziaentrate.gov.it/portale/download-massivo-cartografia-catastale · https://www.agenziaentrate.gov.it/portale/cartografia-catastale-wfs · https://www.agenziaentrate.gov.it/portale/schede/fabbricatiterreni/consultazione-cartografia-catastale/servizio-consultazione-cartografia · https://www.agenziaentrate.gov.it/portale/open-data
- **Confiance** : élevée.

Le cadastre géré par les provinces autonomes de Trente et de Bolzano n'a pas été vérifié.

## 2. Bâtiments officiels

Il n'existe pas de base nationale ouverte des bâtiments avec usage et hauteur. Le téléchargement cadastral en masse ne contient pas de bâtiments (le contenu du WMS cadastral n'a pas été analysé couche par couche). Deux voies :

### Bases de données géotopographiques régionales (`it-dbgt`)
- **Producteur** : les 20 régions et les 2 provinces autonomes, selon un modèle national commun (décret du 10/11/2011, GU n° 48 du 27/02/2012, suppl. 37).
- **Couverture** : variable selon les régions (couverture, date et licence non inventoriées).
- **Contenu utile** : classes « Unità volumetrica » (UVL, 020101) et « Edificio » (EDI, 020102) du catalogue national ; hauteur et usage portés par ces classes selon les régions (attributs exacts non relus).
- **Entités alimentées** : Bâtiment, Toiture, et selon les régions Parking, Ligne électrique (non vérifié).
- **Géométrie** : polygones (2D ou 2,5D).
- **Clés de jointure** : identifiants régionaux ; pas de lien garanti avec la parcelle cadastrale.
- **Mise à jour** : variable selon les régions (non inventoriée).
- **Accès et format** : géoportails régionaux (formats et services non inventoriés).
- **Licence** : variable ; Emilia-Romagna (DBTR) en CC BY 4.0 d'après ses métadonnées INSPIRE (vues seulement dans des résultats de recherche, fiches non ouvertes). Les autres régions ne sont pas vérifiées.
- **Limites connues** : 21 producteurs, modèles proches mais pas identiques ; dates hétérogènes.
- **Priorité** : P0 pour la région pilote, faute de source nationale.
- **Références** : https://mase.gov.it/sites/default/files/archivio/allegati/decreto_DB_geotopografici_10_11_2011.pdf · https://geoportale.regione.emilia-romagna.it/approfondimenti/contenuti-allegati/specifiche_di_contenuto_dbtr.pdf
- **Confiance** : moyenne.

### IGM – Database di Sintesi Nazionale (`it-igm-dbsn`)
- **Producteur** : Istituto Geografico Militare (IGM).
- **Couverture** : Italie, par province (une bande frontalière manquait en 2023 selon l'IGM).
- **Contenu utile** : base topographique de synthèse construite à partir des bases régionales, avec une couche bâtiments (attributs non vérifiés).
- **Entités alimentées** : Bâtiment (et autres thèmes topographiques).
- **Géométrie** : polygones.
- **Clés de jointure** : identifiants DBSN.
- **Mise à jour** : dernière mise à jour annoncée le 27/06/2025.
- **Accès et format** : géodatabase (GDB) par province, sans inscription.
- **Licence** : Open Database License (ODbL) 1.0 : partage à l'identique de la base dérivée, contrainte à analyser pour un produit commercial.
- **Limites connues** : pages de l'IGM inaccessibles le 1/12/2026 (403/503) : informations reprises des extraits de recherche, non relues en entier.
- **Priorité** : P1.
- **Références** : https://igmi.org/en/dbsn-database-di-sintesi-nazionale
- **Confiance** : faible.

Des emprises mondiales issues de l'apprentissage automatique (Microsoft, Global Building Atlas) existent aussi ; elles n'ont pas été évaluées ici.

## 3. Lien parcelle ↔ société propriétaire

### Agenzia delle Entrate – Visure catastali (`it-ade-visure`)
- **Producteur** : Agenzia delle Entrate.
- **Couverture** : Catasto Terreni et Catasto Fabbricati (hors Trente et Bolzano).
- **Contenu utile** : le service payant « Visura catastale telematica » délivre des « visure attuali per soggetto » (tous les biens d'un titulaire) et des visures par immeuble, actuelles ou historiques. La brochure ne restreint aux personnes physiques que l'inspection hypothécaire : l'usage de la visura per soggetto sur le code fiscal d'une société en est déduit, non testé. Le service gratuit « Risultanze catastali » renvoie les données d'état civil du titulaire et les identifiants des immeubles à partir de son code fiscal, de la province et de la commune.
- **Entités alimentées** : Parcelle ↔ Organisation (titularité), Bâtiment (unités immobilières).
- **Géométrie** : aucune (identifiants cadastraux à joindre aux parcelles).
- **Clés de jointure** : code fiscal du titulaire ; commune, feuille, parcelle, subalterno.
- **Mise à jour** : temps réel.
- **Accès et format** : à l'unité, en ligne (identité numérique ou paiement pagoPA) ou au guichet ; PDF. Tarif en ligne cité par des sources secondaires : 1,35 € par tranche de 10 unités immobilières (non vérifié sur source primaire). Pas d'accès en masse ouvert.
- **Licence** : pas une donnée ouverte ; conditions de réutilisation des visures non vérifiées.
- **Limites connues** : coût et volume (une requête par société) ; réutilisation commerciale à faire valider juridiquement ; seule voie légale identifiée pour lister les biens d'une société à partir de son code fiscal.
- **Priorité** : P0 pour la qualification, mais à réserver aux listes courtes.
- **Références** : https://agenziaentrate.gov.it/portale/documents/20143/3982634/Brochure_VisCat_Mod_pubb_.pdf/a0d10be3-19f9-9f83-a889-5fe763b49cb0
- **Confiance** : moyenne.

## 4. Registre des entreprises

### Registro delle imprese (`it-registro-imprese`)
- **Producteur** : chambres de commerce (CCIAA), gestion informatique par InfoCamere.
- **Couverture** : toutes les entreprises italiennes.
- **Contenu utile** : recherche anagraphique gratuite sur registroimprese.it ; visure ordinaire ou historique payante, achetable sans inscription par carte (prix fixés par barème des CCIAA, non relus sur source nationale) ; statistiques trimestrielles gratuites (Movimprese).
- **Entités alimentées** : Organisation, Établissement (unités locales, non vérifié).
- **Géométrie** : aucune (adresse du siège).
- **Clés de jointure** : code fiscal / numéro de TVA, numéro REA.
- **Mise à jour** : continue.
- **Accès et format** : à l'unité (PDF) ; accès en masse sur convention à conditions standard (CCIAA de Frosinone-Latina ; conditions financières non vérifiées) ; aucun jeu de forte valeur « sociétés » gratuit en masse trouvé (non vérifié).
- **Licence** : non ouverte.
- **Limites connues** : coût du volume ; pas de géolocalisation.
- **Priorité** : P0 (qualifier les propriétaires), P1 en pratique tant que le lien parcelle ↔ société manque.
- **Références** : https://www.rivlig.camcom.gov.it/sites/default/files/contenuto_redazione/SERVIZI%20ALLE%20IMPRESE/Registro%20imprese/Visure%20certificati%20copie%20atti%20elenchi/GUIDA%20VISURE%20E%20CERTIFICATI%201.7.2026.pdf · https://www.registroimprese.it/
- **Confiance** : moyenne.

## 5. Adresses

### ANNCSU – Archivio nazionale dei numeri civici e delle strade urbane (`it-anncsu`)
- **Producteur** : Istat et Agenzia delle Entrate, alimenté par les communes.
- **Couverture** : Italie (contenu fourni commune par commune).
- **Contenu utile** : champs ouverts définis par les spécifications du 17/12/2024 : `PROGRESSIVO NAZIONALE AREA DI CIRCOLAZIONE`, `DUG`, `DUF`, `ODONIMO`, `DENOMINAZIONE LOCALITA'`, `PROGRESSIVO NAZIONALE ACCESSO`, `CIVICO`, `ESPONENTE`, `SPECIFICITA'`, `METRICO`, `LONGITUDINE`, `LATITUDINE`, `QUOTA`, `METODO`.
- **Entités alimentées** : Adresse.
- **Géométrie** : points, **seulement quand la commune a fourni les coordonnées**.
- **Clés de jointure** : progressif national de l'accès ; code de commune.
- **Mise à jour** : services ponctuels quotidiens ; jeux nationaux ou régionaux mensuels (presse spécialisée, février 2025).
- **Accès et format** : API et téléchargement en masse, national ou par région ; consultation ponctuelle libre sur anncsu.gov.it.
- **Licence** : CC BY 4.0 (spécifications Istat).
- **Limites connues** : taux de géocodage par commune inconnu ; lien avec les parcelles et bâtiments à construire.
- **Priorité** : P1.
- **Références** : https://www.istat.it/wp-content/uploads/2022/05/Specifiche-tecniche-anccsu-2024.pdf · https://www.lavoripubblici.it/news/stampa/35094
- **Confiance** : moyenne.

## 6. Réseau électrique et capacité d'accueil

Aucune valeur de capacité en MW par poste n'est publiée en open data. Le distributeur principal publie des niveaux de saturation qualitatifs (règle TICA de l'ARERA) et le gestionnaire de transport des agrégats par microzone. Aucune donnée géographique ouverte des lignes et postes de Terna ou d'e-distribuzione n'a été trouvée (non vérifié) : il faudra OpenStreetMap ou les bases régionales.

### e-distribuzione – Aree critiche (`it-edis-aree-critiche`)
- **Producteur** : e-distribuzione, premier distributeur du pays (part de marché non vérifiée) ; les autres distributeurs n'ont pas été vérifiés.
- **Couverture** : zones desservies par e-distribuzione.
- **Contenu utile** : carte interactive de criticité (blanc, jaune, orange, rouge) ; par province : communes critiques, communes non desservies, sections AT/MT en inversion de flux, communes alimentées avec leur niveau de saturation ; tableaux par poste primaire (nom de la « cabina primaria », code du transformateur, identifiant de la section AT/MT).
- **Entités alimentées** : Capacité réseau (qualitative), Poste électrique (nom, sans coordonnées), Unité administrative.
- **Géométrie** : aplats communaux sur la carte ; pas de géométrie téléchargeable.
- **Clés de jointure** : nom de commune ; nom et code de la cabina primaria.
- **Mise à jour** : saturation mensuelle (au dernier jour du mois précédent), vues trimestre courant et suivant ; liste annuelle des inversions de flux (PDF « Inversioni_di_flusso_2025.pdf ») ; page mise à jour le 25/02/2026.
- **Accès et format** : application web et PDF ; aucun format exploitable par machine.
- **Licence** : non indiquée.
- **Limites connues** : qualitatif ; ne reflète pas les contraintes locales MT et BT ; extraction manuelle.
- **Priorité** : P0 (seul indicateur de capacité disponible), qualité faible.
- **Références** : https://www.e-distribuzione.it/a-chi-ci-rivolgiamo/produttori/aree-critiche.html
- **Confiance** : élevée.

### Terna – TE.R.R.A. et microzones (`it-terna-terra`)
- **Producteur** : Terna, gestionnaire du réseau de transport.
- **Couverture** : Italie, découpée en « microzones » du réseau de transport (méthode du ministère MASE).
- **Contenu utile** : puissance (MW) des installations renouvelables et de stockage en service et des demandes de connexion actives (autorisées ou non), au niveau national, régional et par microzone.
- **Entités alimentées** : Capacité réseau (indirecte : file d'attente de connexion).
- **Géométrie** : microzones (polygones, format non vérifié).
- **Clés de jointure** : identifiant de microzone ; région.
- **Mise à jour** : dernière mise à jour le 31/10/2026.
- **Accès et format** : portail dati.terna.it (export des graphiques, centre de téléchargement) ; conditions d'usage de l'API Terna sur developer.terna.it ; le portail détaillé terra.terna.it est réservé aux administrations.
- **Licence** : non indiquée sur la page (renvoi aux conditions de l'API Terna).
- **Limites connues** : indicateur de saturation de la file d'attente, pas une capacité disponible par poste.
- **Priorité** : P1.
- **Références** : https://dati.terna.it/connessioni/terra · https://www.terna.it/it/sistema-elettrico/rete/econnextion
- **Confiance** : élevée sur le contenu, moyenne sur la réutilisation.

## 7. Installations photovoltaïques existantes

### GSE – Atlaimpianti (`it-gse-atlaimpianti`)
- **Producteur** : Gestore dei Servizi Energetici (GSE).
- **Couverture** : seulement les installations bénéficiant d'un soutien du GSE (pas un registre exhaustif).
- **Contenu utile** : principales données des installations électriques et thermiques renouvelables, par type, source et mécanisme d'aide ; localisation sur carte (précision non vérifiée).
- **Entités alimentées** : Installation de production.
- **Géométrie** : points (non vérifié).
- **Clés de jointure** : non vérifiées.
- **Mise à jour** : non indiquée ; **service indisponible au 1/12/2026** (« in aggiornamento »).
- **Accès et format** : application cartographique ; aucun téléchargement de données.
- **Licence** : contenus du site GSE sous CC BY-NC-SA 3.0 IT (**non commerciale**) ; conditions d'usage propres en PDF (non lues).
- **Limites connues** : indisponible, partiel, licence incompatible avec un usage commercial sans accord.
- **Priorité** : P1.
- **Références** : https://www.gse.it/dati-e-scenari/atlaimpianti · https://www.gse.it/dati-e-scenari/open-data
- **Confiance** : élevée sur l'indisponibilité et la licence du site.

### GSE – Rapport statistique solaire photovoltaïque 2025 (`it-gse-rapporto-fv`)
- **Producteur** : GSE.
- **Couverture** : toutes les installations en service en Italie au 31/12/2025.
- **Contenu utile** : nombre, puissance et production par classe de puissance, région, province, secteur (résidentiel, agricole, industriel, tertiaire) et implantation (au sol ou non) ; surfaces au sol par commune.
- **Entités alimentées** : Installation de production (agrégats), Unité administrative.
- **Géométrie** : aucune.
- **Clés de jointure** : codes de province et de commune (tableaux).
- **Mise à jour** : annuelle ; édition 2025 publiée le 29/10/2026.
- **Accès et format** : PDF et annexe.
- **Licence** : contenus du site GSE sous CC BY-NC-SA 3.0 IT.
- **Limites connues** : agrégats seulement.
- **Priorité** : P2 (calibrage, marché).
- **Références** : https://www.gse.it/dati-e-scenari/statistiche · https://www.gse.it/documenti_site/Documenti%20GSE/Rapporti%20statistici/Solare%20Fotovoltaico%20-%20Rapporto%20Statistico%202025.pdf
- **Confiance** : élevée.

Le registre de toutes les installations raccordées (GAUDÌ, tenu par Terna) n'est pas public par installation (non vérifié).

## 8. Imagerie aérienne et LiDAR

### Géoportail national – Orthophotos 2012 (`it-pcn-ortofoto-2012`)
- **Producteur** : ministère de l'Environnement (MASE), images acquises par l'AGEA (agence des paiements agricoles).
- **Couverture** : Italie.
- **Contenu utile** : orthophotos couleur 2012, pixel de 50 cm.
- **Entités alimentées** : Imagerie.
- **Géométrie** : raster.
- **Clés de jointure** : coordonnées.
- **Mise à jour** : aucune (millésime 2012).
- **Accès et format** : WMS seulement, visible au-delà du 1:100 000.
- **Licence** : « Nessuna condizione applicata » dans les capacités WMS ; pas de licence nommée.
- **Limites connues** : trop ancien pour détecter les panneaux actuels ; pas de téléchargement.
- **Priorité** : P2.
- **Références** : http://wms.pcn.minambiente.it/ogc?map=/ms_ogc/WMS_v1.3/raster/ortofoto_colore_12.map&service=WMS&request=GetCapabilities&version=1.3.0 · https://gn.mase.gov.it/portale/servizio-di-consultazione-wms
- **Confiance** : élevée.

Le LiDAR national du ministère (plan extraordinaire de télédétection) se demande par formulaire (« procedura richiesta dati lidar »). Les orthophotos AGEA récentes et d'éventuels LiDAR régionaux n'ont pas pu être vérifiés : couverture, millésime et licence à inventorier région par région. Pour la détection des panneaux, prévoir une imagerie régionale ou commerciale.

## 9. Urbanisme, contraintes et zones protégées

Non vérifié pour l'essentiel (budget de recherche épuisé). Sources candidates : plans d'urbanisme communaux (PRG/PUC), non centralisés ; plans paysagers régionaux ; Natura 2000 (MASE) ; aléas inondation et glissement de terrain (ISPRA, plateforme IdroGEO, page non lisible sans JavaScript). Le critère urbanisme ne fait pas partie de la requête de référence.

## 10. Obligations solaires

- **D.lgs. 199/2021, art. 26** : les projets de bâtiments neufs et de « ristrutturazioni rilevanti » dont le titre d'urbanisme est demandé plus de 180 jours après le 15/12/2021 doivent couvrir une part de leurs besoins par des renouvelables, selon les principes minimaux de l'annexe III (formule de puissance électrique minimale non relue). Sanction : refus du titre d'urbanisme. Les obligations peuvent être remplies par des installations sur des bâtiments publics (al. 2-bis).
- **EPBD art. 10** : mêmes échéances que pour l'Espagne (voir tableau Espagne) ; transposition italienne non vérifiée.
- **Parkings** : aucune obligation nationale de solarisation des parkings existants identifiée (non vérifié).

Références : https://www.normattiva.it/uri-res/N2Ls?urn:nir:stato:decreto.legislativo:2021-11-08;199~art26 · https://www.boe.es/doue/2024/1275/L00001-00068.pdf

## 11. Organisation territoriale et fragmentation

- 20 régions, dont le Trentin-Haut-Adige formé des 2 provinces autonomes de Trente et de Bolzano ; **7 894 communes** depuis le 21/02/2026 (Istat).
- **Cadastre** : un producteur national (AdE), plus les deux provinces autonomes.
- **Bâtiments** : jusqu'à 21 producteurs régionaux de bases topographiques, de dates et de licences différentes.
- **Réseau** : e-distribuzione et d'autres distributeurs locaux (nombre non vérifié), aucun format commun publié.
- **Urbanisme** : communal, sans agrégation nationale.
- Effort d'ingestion estimé : faible pour les parcelles et les adresses ; élevé pour les bâtiments, la capacité réseau et l'imagerie récente.

Référence : https://www.istat.it/classificazione/codici-dei-comuni-delle-province-e-delle-regioni/

## 12. Verdict Italie

**Facilité d'ingestion : 2/5.** Parcelles et adresses sont nationales et ouvertes ; tout le reste de la requête est partiel, régional ou payant.

**Manques pour la requête de référence :**
1. Bâtiments et toitures : pas de source nationale ouverte ; bases régionales à agréger ou base IGM sous ODbL.
2. Capacité d'accueil : aucune valeur par poste ; localisation des postes primaires non publiée.
3. Imagerie récente ouverte absente au niveau national, donc détection des panneaux et des parkings dépendante de sources régionales ou commerciales.
4. Propriétaire société : seulement par visure payante à l'unité.
5. Installations PV : Atlaimpianti indisponible et sous licence non commerciale.

**Dynamique du marché (GSE, rapport publié le 29/10/2026) :**
- 2 090 496 installations PV et **43 687 MW** au 31/12/2025 (+18 % en un an) ; 6 520 MW installés en 2025, dont plus de la moitié en installations de plus de 1 MW.
- **29 391 MW hors sol** (bâtiments, serres, ombrières), soit 67 % du parc.
- Secteur industriel : 21 305 MW cumulés (48,8 %), dont environ 12 400 MW de producteurs d'électricité ; tertiaire : 142 044 installations et 9 004 MW (20,6 %).
- En 2025, l'industrie a représenté 44,1 % de la puissance installée (2 880 MW) et le tertiaire 30,6 % (environ 1 995 MW).
- Classes typiques des toitures d'entreprise : 9 944 installations de 200 à 500 kW (3 423 MW) et 9 607 de 500 kW à 1 MW (8 099 MW) fin 2025.

Le marché italien est le plus grand des trois pays et le segment des entreprises y croît, mais c'est aussi le moins bien outillé en données ouvertes.

---

# Portugal

## 1. Parcelles cadastrales

Depuis le décret-loi 72/2023 (en vigueur le 21/11/2023), les anciens régimes (cadastre géométrique de la propriété rustique, surtout au sud du Tage, et cadastre expérimental de sept communes) sont convertis en un « cadastro predial » unique, inscrit dans la Carta Cadastral et doté d'un identifiant par bien, le NIC. Le levé est libéralisé (techniciens habilités). Mais la couverture reste partielle : les communes sans cadastre géométrique (surtout au nord et au centre, d'après la répartition des anciens régimes) relèvent des représentations graphiques déclarées au BUPi, qui ne sont pas publiées en open data.

### DGT – Cadastro Predial (`pt-dgt-cadastro`)
- **Producteur** : Direção-Geral do Território (DGT), Sistema Nacional de Informação Cadastral (SNIC), base nationale BDNCP.
- **Couverture** : Portugal continental, biens cadastrés seulement : **1 828 623 parcelles** renvoyées par le WFS le 1/12/2026, concentrées au sud du Tage et dans les sept communes de l'ancien cadastre expérimental (Loulé, Oliveira do Hospital, Paredes, Penafiel, São Brás de Alportel, Seia, Tavira). Madère publie son propre cadastre (« acesso e uso sem condições ») ; aux Açores, le cadastre de São Miguel interdit l'usage commercial sans accord écrit.
- **Contenu utile** : champs relevés sur le WFS : `inspireid` (ex. `PT.DGT.CP.AAA000696588`), `label`, `nationalcadastralreference` (NIC, ex. `AAA000696588`), `areavalue` (m²), `beginlifespanversion` (21/11/2023 pour les biens convertis), `administrativeunit` (ex. `080203`), point de référence.
- **Entités alimentées** : Parcelle, Unité administrative.
- **Géométrie** : multipolygones, EPSG:3763 (PT-TM06/ETRS89).
- **Clés de jointure** : NIC (3 lettres + 9 chiffres d'après les exemples) ; code de paroisse à 6 chiffres (district, commune, paroisse) ; pas d'article matriciel fiscal ni de description du registre foncier dans le jeu ouvert.
- **Mise à jour** : « irrégulière » (conservation au fil des actes) ; révision des métadonnées le 22/08/2024, fiche catalogue mise à jour le 23/10/2026.
- **Accès et format** : WFS et WMS INSPIRE https://snicws.dgterritorio.gov.pt/geoserver/inspire/ows (sorties GML et GeoJSON) ; API OGC Features et Tiles de la DGT ; visualiseur https://snic.dgterritorio.gov.pt/visualizadorCadastro.
- **Licence** : CC BY 4.0 ; mention obligatoire « Carta Cadastral Digital – Sistema Nacional de Informação Cadastral – Direção-Geral do Território » ; jeu classé donnée de forte valeur.
- **Limites connues** : couverture partielle (nord et centre probablement très incomplets, à mesurer) ; pas de propriétaires ; pas de bâtiments.
- **Priorité** : P0, avec un trou de couverture à combler (voir BUPi, emprises LiDAR).
- **Références** : https://www.dgterritorio.gov.pt/cadastro · https://snig.dgterritorio.gov.pt/rndg/srv/por/catalog.search#/metadata/73282c48-7f23-435c-ba41-592a96470080 · https://www.dgterritorio.gov.pt/dados-abertos
- **Confiance** : élevée.

### BUPi – Balcão Único do Prédio (`pt-bupi`)
- **Producteur** : structure de mission eBUPi (État portugais).
- **Couverture** : biens rustiques et mixtes (communes couvertes et nombre de biens non vérifiés : tableau de bord non lisible).
- **Contenu utile** : représentations graphiques géoréférencées (RGG) déclarées gratuitement par les propriétaires, puis inscrites au registre foncier ; alimentent le « Sistema de Informação Cadastral Simplificado ».
- **Entités alimentées** : Parcelle (biens rustiques surtout).
- **Géométrie** : polygones.
- **Clés de jointure** : non vérifiées.
- **Mise à jour** : continue.
- **Accès et format** : « Mapa Público » en consultation ; aucun téléchargement mentionné ; aucune fiche BUPi trouvée dans le catalogue SNIG.
- **Licence** : non ouverte (pas de licence publiée).
- **Limites connues** : non téléchargeable ; surtout des terrains ruraux, peu pertinents pour les toitures.
- **Priorité** : P2.
- **Références** : https://bupi.gov.pt/
- **Confiance** : moyenne.

## 2. Bâtiments officiels

### DGT – Mapa de Construções LiDAR 2024 (`pt-dgt-construcoes-lidar`)
- **Producteur** : DGT, Sistema de Monitorização da Ocupação do Solo (SMOS), financé par le plan de relance (investissement RE-C08-i02).
- **Couverture** : Portugal continental (levé LiDAR du 4/04/2024 au 23/07/2025).
- **Contenu utile** : polygones des constructions extraits automatiquement de la classe LiDAR « 6 – Construções » (bâtiments, ruines, fondations, barrages, cheminées, tours, réservoirs, silos ; hors serres et structures temporaires) ; surface minimale 10 m² ; erreur estimée d'environ 10 %.
- **Entités alimentées** : Bâtiment, Toiture (emprise ; la hauteur se calcule avec les modèles LiDAR).
- **Géométrie** : polygones.
- **Clés de jointure** : aucune clé métier ; jointure spatiale avec les parcelles.
- **Mise à jour** : produit expérimental, publié le 26/08/2026 ; fréquence non définie.
- **Accès et format** : GeoPackage national https://geo2.dgterritorio.gov.pt/lidar/MConst_LiDAR2024_PTcont-gpkg.zip ; mise à disposition annoncée sur le Centro de Dados.
- **Licence** : CC BY 4.0 ; mention « Fonte: Direção-Geral do Território (DGT) » + licence + indication des modifications.
- **Limites connues** : les bâtiments distants de moins d'environ 1 m sont fusionnés (« não deve ser usado para a identificação individual de edifícios ») ; ni usage, ni nombre d'étages ; erreurs de classification possibles (toits classés en eau, bâtiments sous la végétation).
- **Priorité** : P0, seule emprise nationale ouverte et récente ; suffisante pour repérer les toitures de plus de 1 000 m².
- **Références** : https://snig.dgterritorio.gov.pt/rndg/srv/por/catalog.search#/metadata/f3bb61f0-f642-4748-99da-df3b2338cf5c
- **Confiance** : élevée.

### INE – Base Geográfica de Edifícios (`pt-ine-bge`)
- **Producteur** : Instituto Nacional de Estatística (INE).
- **Couverture** : Portugal (continent, Açores, Madère), base du recensement.
- **Contenu utile** : bâtiments avec type d'utilisation (principalement résidentiel ou non résidentiel, au seuil de 50 % de la surface utile).
- **Entités alimentées** : Bâtiment.
- **Géométrie** : non vérifiée.
- **Clés de jointure** : non vérifiées.
- **Mise à jour** : « irrégulière » ; publication du 19/04/2021 (recensement 2021).
- **Accès et format** : accès restreint.
- **Licence** : « Acesso público limitado de acordo com o Artigo 13(1)(f) da Diretiva INSPIRE » (protection des données personnelles), alors que le résumé déclare le jeu donnée de forte valeur.
- **Limites connues** : fermé ; contradiction avec le règlement 2023/138 (qui exige CC BY 4.0) à suivre.
- **Priorité** : P1 si ouvert un jour (usage non résidentiel).
- **Références** : https://snig.dgterritorio.gov.pt/rndg/srv/por/catalog.search#/metadata/ad14e031-a2c1-4673-a85b-3b57b0df3767
- **Confiance** : élevée.

Les cartographies topographiques vectorielles à grande échelle (« CartTop », 1:2 000, 1:5 000…) sont produites projet par projet ou commune par commune, avec des conditions « sous consultation » ; la base bâtiments de l'armée (1:500 000) est sous licence non commerciale et trop générale.

## 3. Lien parcelle ↔ société propriétaire

**Pas de donnée ouverte.** Le cadastre ouvert ne contient pas les titulaires. Le registre foncier (Instituto dos Registos e do Notariado) délivre des certificats payants bien par bien et la « caderneta predial » fiscale relève de l'administration fiscale (accès, conditions et tarifs non vérifiés). Alternatives : jointure spatiale entre emprises de bâtiments et données d'entreprises privées géocodées ; enquête du client sur liste courte.

## 4. Registre des entreprises

Aucun jeu de données société par société n'est publié en open data : sur dados.gov.pt, le ministère de la Justice (DGPJ) ne publie que des statistiques agrégées (« Atos do registo comercial », « Pessoas coletivas inscritas, por natureza jurídica », CC BY, mises à jour le 30/10/2026). Le portail des publications légales des sociétés (publicacoes.mj.pt, depuis le 1/01/2006) permet une recherche acte par acte ; sa gratuité n'est pas indiquée. La mise en œuvre du volet « sociétés » du règlement 2023/138 n'a pas été trouvée (non vérifié). Pas de géolocalisation.

Références : https://dados.gov.pt/datasets/atos-do-registo-comercial · https://publicacoes.mj.pt/ — Confiance : moyenne.

## 5. Adresses

### INE – Base Nacional de Moradas (`pt-ine-bnm`)
- **Producteur** : INE, à partir du fichier national des logements (FNA).
- **Couverture** : Portugal continental, par commune.
- **Contenu utile** : adresses au modèle INSPIRE « Endereços » (attributs non relus : service hors ligne).
- **Entités alimentées** : Adresse.
- **Géométrie** : points.
- **Clés de jointure** : identifiants INSPIRE (non vérifiés).
- **Mise à jour** : « contínuo » selon les métadonnées ; date de publication 1/01/2018.
- **Accès et format** : service ATOM INSPIRE http://inspire.ine.pt/AD/atom/downloadservice.xml, **en maintenance le 1/12/2026**.
- **Licence** : CC BY 4.0 ; jeu classé donnée de forte valeur.
- **Limites connues** : fraîcheur réelle et disponibilité du service à vérifier ; construit à partir des logements, donc probablement moins complet sur les zones d'activité (non vérifié).
- **Priorité** : P1.
- **Références** : https://snig.dgterritorio.gov.pt/rndg/srv/por/catalog.search#/metadata/1b772914-e3e9-4663-8557-a6aef5aa596a
- **Confiance** : moyenne.

## 6. Réseau électrique et capacité d'accueil

Le distributeur E-REDES (continent) publie en open data, sous CC BY 4.0, la capacité d'accueil par poste HT/MT et la position de chaque poste MT/BT. Le gestionnaire de transport REN publie des caractéristiques agrégées du réseau mais ni sa géométrie ni ses capacités d'accueil (non trouvé).

### E-REDES – Capacité de réception du réseau de distribution (`pt-eredes-capacidade`)
- **Producteur** : E-REDES, distributeur du continent.
- **Couverture** : **470 postes HT/MT** (« SE AT ») du réseau de distribution continental.
- **Contenu utile** : `codigo` (ex. `0809S5060500`), `instalacao` (nom du poste), `distrito`, `concelho`, `nut3`, puissances raccordées, engagées et en confirmation (MVA), capacité d'accueil de la production en MT 30/15/10 kV et en HT, « Hosting capacity MV+HV [MVA] » en trois versions (référence « RARI », dernier trimestre, prévision), raccordement au jeu de barres 60 kV du réseau de transport, regroupements de postes.
- **Entités alimentées** : Poste électrique, Capacité réseau.
- **Géométrie** : aucune géométrie dans le jeu (malgré la description) ; localisation par code et nom de poste, commune et district.
- **Clés de jointure** : code d'installation (préfixe district + commune, déduit des exemples) ; commune.
- **Mise à jour** : trimestrielle ; dernière modification le 15/10/2026.
- **Accès et format** : portail Opendatasoft (API REST, CSV, JSON, Excel).
- **Licence** : CC BY 4.0, citer E-REDES.
- **Limites connues** : valeurs approximatives, sans engagement de raccordement ; positions des postes HT/MT à reconstituer (OpenStreetMap, ortho, ou rapprochement avec les postes MT/BT géolocalisés) ; le jeu « carga-na-subestacao » donne la charge et la puissance garantie par poste, sans coordonnées ; le sigle « RARI » n'est pas défini.
- **Priorité** : P0.
- **Références** : https://e-redes.opendatasoft.com/explore/dataset/capacidade-rececao-rnd/
- **Confiance** : élevée.

### E-REDES – Postes de transformation MT/BT (`pt-eredes-ptd`)
- **Producteur** : E-REDES.
- **Couverture** : **72 434 postes MT/BT** du continent.
- **Contenu utile** : `cod_instalacao`, `dis_name`, `con_name`, `coordenadas_geo`, `potencia_transformacao_kva`, `nivel_utilizacao` (taux d'utilisation sur 12 mois, par tranche), `tipo_construtivo`, `potencia_contratada`, `num_clientes`, `potencia_geracao`, `num_produtores`.
- **Entités alimentées** : Poste électrique (distribution), Capacité réseau (indirecte, pour les raccordements en basse tension).
- **Géométrie** : points (WGS84).
- **Clés de jointure** : code d'installation ; codes district et commune.
- **Mise à jour** : modifié le 26/11/2026.
- **Accès et format** : API Opendatasoft, CSV, GeoJSON.
- **Licence** : CC BY 4.0.
- **Limites connues** : pas de capacité d'accueil explicite ; production souvent « N/D ».
- **Priorité** : P1 (proximité et charge des postes pour les installations raccordées en BT).
- **Références** : https://e-redes.opendatasoft.com/explore/dataset/postos-transformacao-distribuicao/
- **Confiance** : élevée.

### REN – DataHub, réseau national de transport (`pt-ren-datahub`)
- **Producteur** : REN – Redes Energéticas Nacionais (gestionnaire de transport).
- **Couverture** : réseau national de transport (RNT).
- **Contenu utile** : caractéristiques agrégées au 31/12/2025 : 9 895 km de lignes (400 kV : 3 465 km ; 220 kV : 3 916 km ; 150 kV : 2 514 km), 71 sous-stations, 15 postes de coupure, capacité de transformation de 40 849 MVA.
- **Entités alimentées** : Ligne électrique, Poste électrique (agrégats seulement).
- **Géométrie** : carte statique uniquement.
- **Clés de jointure** : aucune.
- **Mise à jour** : annuelle (sélecteur 2010-2025).
- **Accès et format** : exports CSV et Excel des caractéristiques ; API documentée pour les données de marché.
- **Licence** : « Termos legais e condições gerais » de REN (non lus) ; pied de page « todos os direitos reservados ».
- **Limites connues** : ni tracé des lignes ni capacité d'accueil du transport.
- **Priorité** : P2.
- **Références** : https://datahub.ren.pt/pt/redes/rede-eletrica/
- **Confiance** : élevée.

## 7. Installations photovoltaïques existantes

### E-REDES – Unités de production en autoconsommation (UPAC) (`pt-eredes-upac`)
- **Producteur** : E-REDES.
- **Couverture** : UPAC certifiées, raccordées au réseau E-REDES et sous contrat actif le dernier jour du mois.
- **Contenu utile** : `data`, `distrito`, `concelho`, `freguesia`, `codigo_postal`, `tipo_de_tecnologia`, `nivel_de_tensao`, `escalao_de_potencia_instalada`, `numero_de_instalacoes`, `potencia_instalada_upac_kw`. Jeu complémentaire « 26-centrais » : nouvelles UPAC par commune et puissance de raccordement, mensuel.
- **Entités alimentées** : Installation de production (agrégats fins), Unité administrative.
- **Géométrie** : aucune (paroisse et code postal).
- **Clés de jointure** : codes de district, commune et paroisse ; code postal.
- **Mise à jour** : mensuelle ; modifié le 16/11/2026 (données jusqu'à octobre 2026).
- **Accès et format** : API Opendatasoft (agrégations possibles), CSV ; 545 498 lignes.
- **Licence** : CC BY 4.0.
- **Limites connues** : pas d'installation individuelle ni de coordonnées ; seulement l'autoconsommation (pas les centrales injectant tout sur le réseau).
- **Priorité** : P1 (calibrage de la détection par code postal, marché).
- **Références** : https://e-redes.opendatasoft.com/explore/dataset/8-total-upac-mensal/ · https://e-redes.opendatasoft.com/explore/dataset/26-centrais/
- **Confiance** : élevée.

## 8. Imagerie aérienne et LiDAR

### DGT – Orthophotos 25 cm Portugal continental 2025 (`pt-dgt-ortos2025`)
- **Producteur** : DGT (financement du plan de relance).
- **Couverture** : Portugal continental ; vols du 29/03 au 26/07/2025 en quatre lots.
- **Contenu utile** : orthophotos 25 cm, 4 bandes (RVB + proche infrarouge), dalles de 8 × 5 km.
- **Entités alimentées** : Imagerie.
- **Géométrie** : raster.
- **Clés de jointure** : dalles, coordonnées.
- **Mise à jour** : « quando necessário » ; couvertures précédentes 2018 (25 cm), 2021 (nord), OrtoSat 2023 (satellite, 30 cm).
- **Accès et format** : Centro de Dados de la DGT (téléchargement), WMS https://geo.dgterritorio.gov.pt/wms/ortos2025, API OGC Maps.
- **Licence** : CC BY 4.0, mention « Fonte: Direção-Geral do Território (DGT) » ; jeu classé donnée de forte valeur.
- **Limites connues** : aucune notable pour l'usage ; Açores et Madère à part (orthos régionales, licences variables).
- **Priorité** : P0.
- **Références** : https://snig.dgterritorio.gov.pt/rndg/srv/por/catalog.search#/metadata/96d83932-f957-40d6-a2ea-3a25751c4b2d · https://cdd.dgterritorio.gov.pt/
- **Confiance** : élevée.

### DGT – LiDAR Portugal continental 2024 (`pt-dgt-lidar2024`)
- **Producteur** : DGT (levé réalisé par des prestataires, financement du plan de relance).
- **Couverture** : Portugal continental, quatre lots.
- **Contenu utile** : nuage de points LAS à **10 pts/m²**, classé en 9 classes (dont « 6 – Construções »), colorisé RVB + PIR ; MNT et MNS à 50 cm et 2 m ; précision 30 cm en planimétrie et 10 cm en altimétrie.
- **Entités alimentées** : Altimétrie, Toiture (pente, orientation, hauteur, ombrage), Bâtiment.
- **Géométrie** : nuages de points, rasters.
- **Clés de jointure** : dalles.
- **Mise à jour** : « não planeado » (millésime 2024).
- **Accès et format** : Centro de Dados de la DGT (collection « LiDAR - Modelos Digitais do Relevo »).
- **Licence** : CC BY 4.0.
- **Limites connues** : volume important ; Açores couverts par un LiDAR régional à 15 pts/m² (CC BY 4.0), Madère non vérifiée.
- **Priorité** : P1 (puissance installable fine), P0 pour compléter les bâtiments.
- **Références** : https://snig.dgterritorio.gov.pt/rndg/srv/por/catalog.search#/metadata/077a8c94-8b46-4a8a-8796-0d7fc4662f0c · https://cdd.dgterritorio.gov.pt/dgt-fe/catalogos/colecoes?filter=LiDAR+-+Modelos+Digitais+do+Relevo
- **Confiance** : élevée.

## 9. Urbanisme, contraintes et zones protégées

### DGT – Carte d'usage et d'occupation du sol, COS (`pt-dgt-cos`)
- **Producteur** : DGT (SMOS).
- **Couverture** : Portugal continental ; série 2 de 2018 à 2025 (COS2025v1 publiée le 31/07/2026).
- **Contenu utile** : occupation du sol en polygones (nomenclature COS ; présence d'une classe « parkings » non vérifiée).
- **Entités alimentées** : Occupation du sol.
- **Géométrie** : polygones.
- **Clés de jointure** : aucune ; jointure spatiale.
- **Mise à jour** : « quando necessário ».
- **Accès et format** : GeoPackage https://geo2.dgterritorio.gov.pt/cos/S2/COS2025/COS2025v1-S2-gpkg.zip, WMS, API OGC Features.
- **Licence** : CC BY 4.0 ; jeu classé donnée de forte valeur.
- **Limites connues** : unité minimale de cartographie non relue.
- **Priorité** : P2.
- **Références** : https://snig.dgterritorio.gov.pt/rndg/srv/por/catalog.search#/metadata/2034ca91-1752-44e6-b1b0-74146640fcfc
- **Confiance** : élevée.

### SNIT – Régime d'usage du sol (CRUS) et servitudes (SRUP : REN, RAN, Natura 2000) (`pt-snit-crus-srup`)
- **Producteur** : DGT (Sistema Nacional de Informação Territorial), à partir des plans directeurs municipaux (PDM) et des servitudes d'utilité publique.
- **Couverture** : Portugal continental ; CRUS publié commune par commune ; SRUP par région (services Norte, Centro, LVT…).
- **Contenu utile** : classification et qualification du sol des PDM (décret réglementaire 15/2015) ; Réserve écologique nationale (REN), Réserve agricole nationale (RAN), Natura 2000, bâtiments d'intérêt public.
- **Entités alimentées** : Zone réglementaire.
- **Géométrie** : polygones.
- **Clés de jointure** : code de commune.
- **Mise à jour** : variable (fiches de 2021 à 2026).
- **Accès et format** : WMS et WFS (servicos.dgterritorio.pt), API OGC (CRUS, SRUP).
- **Licence** : **contradictoire** : le même texte dit que l'information « destina-se à consulta e visualização, sendo interdita a sua comercialização » puis qu'elle est « disponibilizada em regime de dados abertos, ao abrigo da licença CC BY 4.0 ».
- **Limites connues** : licence à clarifier avant tout usage commercial ; les périmètres de l'ICNF (aires protégées, Natura 2000) sont publiés séparément « sem restrições ».
- **Priorité** : P2.
- **Références** : https://snig.dgterritorio.gov.pt/rndg/srv/por/catalog.search#/metadata/ad95b02a-fbd2-4b8e-89b6-f699a9ff3c0d · https://snig.dgterritorio.gov.pt/rndg/srv/por/catalog.search#/metadata/528a3b46-555a-4472-85d3-d06c18c34be5
- **Confiance** : élevée sur la licence affichée.

## 10. Obligations solaires

- **EPBD art. 10** : mêmes échéances que pour l'Espagne (voir tableau Espagne) ; transposition portugaise non vérifiée.
- **Obligations nationales** (bâtiments neufs, parkings) : non vérifiées. Le Journal officiel portugais (diariodarepublica.pt) n'a pas pu être lu depuis l'environnement de travail.

## 11. Organisation territoriale et fragmentation

- 308 communes (liste « municipalities-portugal » d'E-REDES, 308 entrées) ; nombre de paroisses après la réorganisation de 2025 non vérifié. Deux régions autonomes (Açores, Madère) avec leurs propres cadastres, orthos et LiDAR.
- Référentiel administratif officiel : CAOP2025, approuvée le 28/01/2026 et publiée au Diário da República le 18/02/2026 (GeoPackage par territoire).
- **Point fort** : un producteur national unique pour le cadastre, l'imagerie, le LiDAR et l'occupation du sol (DGT), un distributeur principal sur le continent (E-REDES ; part de marché non vérifiée).
- **Point faible** : cadastre géométrique incomplet (probablement surtout au nord et au centre) ; régions autonomes à traiter à part.
- Effort d'ingestion estimé : faible pour l'imagerie, le LiDAR, le réseau et l'occupation du sol ; moyen pour les bâtiments (à dériver du LiDAR) ; élevé pour les parcelles du nord.

Références : https://www.dgterritorio.gov.pt/cartografia/cartografia-tematica/caop · https://e-redes.opendatasoft.com/explore/dataset/municipalities-portugal/

## 12. Verdict Portugal

**Facilité d'ingestion : 3/5.** Imagerie, LiDAR, réseau et occupation du sol sont nationaux, récents et en CC BY 4.0 ; le cadastre et les bâtiments sont incomplets.

**Manques pour la requête de référence :**
1. Parcelles : 1,83 million seulement, surtout au sud ; le nord industriel (Porto, Braga, Aveiro) est probablement mal couvert (déduit de la répartition des anciens régimes cadastraux, à mesurer).
2. Bâtiments : emprises LiDAR qui fusionnent les bâtiments contigus, sans usage ; la sélection des bâtiments d'entreprise demandera une classification maison.
3. Propriétaire société et registre des entreprises : rien d'ouvert.
4. Capacité réseau : bonne au niveau des postes HT/MT mais sans coordonnées dans le jeu ; transport (REN) non publié.

**Dynamique du marché (E-REDES, open data, calcul sur le jeu « 8-total-upac-mensal ») :**
- Autoconsommation raccordée au réseau E-REDES : 1 845,6 MW (236 872 UPAC) en décembre 2024 ; 2 238,9 MW (272 556) en décembre 2025 ; **2 581,3 MW (298 435) en octobre 2026**.
- Tranches de plus de 30 kW (entreprises) : 1 200,8 MW fin 2024, 1 452,4 MW fin 2025 (**+251,6 MW en 2025**), **1 683,8 MW en octobre 2026** (8 883 UPAC, 65 % de la puissance d'autoconsommation).

Marché plus petit mais en croissance régulière, porté par les installations d'entreprises de 30 kW à 1 MW.

---

# Annexes

## A. Pistes à valider avant d'ouvrir un pays

1. **Espagne** : obtenir de la DGC une confirmation écrite de la licence (CC BY 4.0 contre licence de 2016) pour la redistribution des géométries ; automatiser la collecte mensuelle des fichiers CNMC chez les principaux distributeurs ; tester la couche parkings de la BTN sur une province.
2. **Italie** : choisir une région pilote dont la base topographique est ouverte (l'Emilia-Romagna serait en CC BY 4.0, à confirmer) ; inventorier les ortho et LiDAR régionaux ; chiffrer le coût des visures par société ; contacter le GSE sur la réutilisation commerciale d'Atlaimpianti.
3. **Portugal** : mesurer la couverture réelle du cadastre sur une région du nord ; tester la séparation des emprises LiDAR fusionnées ; localiser les 470 postes HT/MT ; vérifier les obligations nationales et la transposition de l'EPBD au Diário da República.

## B. Points non vérifiés (récapitulatif)

- Licence effective du Catastro espagnol (contradiction entre métadonnées et licence du producteur).
- Cadastres de Bizkaia et Gipuzkoa ; cadastre des provinces de Trente et de Bolzano.
- Obligations solaires des communautés autonomes non citées ; dispositions transitoires navarraises ; transposition de l'EPBD dans les trois pays ; obligations nationales portugaises.
- Licence des fichiers de capacité des distributeurs espagnols ; services ArcGIS de la CNMC.
- Bases topographiques régionales italiennes hors Emilia-Romagna ; base IGM (pages inaccessibles) ; ortho AGEA récentes ; LiDAR régionaux ; sources italiennes d'urbanisme et de risques.
- Tarifs des visures italiennes et des certificats portugais ; gratuité de publicacoes.mj.pt.
- Contenu détaillé de la Base Nacional de Moradas (service en maintenance) et chiffres du BUPi (tableau de bord non lisible).
