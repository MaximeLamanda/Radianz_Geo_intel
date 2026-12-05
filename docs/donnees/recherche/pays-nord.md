# Données ouvertes pour la prospection solaire sur toitures et parkings d'entreprises — Allemagne, Pays-Bas, Belgique, Royaume-Uni

*État des lieux au 1er décembre 2026. Rédigé pour préparer l'extension du modèle de données Radianz au-delà de la France.*

## 0. Matrice de synthèse

Légende : ✅ ouvert et exploitable · ⚠️ partiel, régional ou sous conditions · ❌ indisponible.

| Thème | Allemagne | Pays-Bas | Belgique | Royaume-Uni |
|---|---|---|---|---|
| 1. Parcelles cadastrales | ⚠️ ALKIS ouvert dans 15 Länder sur 16. La Bavière facture (970 000 € pour tout le Land) | ✅ BRK « Kadastrale kaart », CC BY 4.0, mise à jour quotidienne | ✅ Plan parcellaire du SPF Finances, national, mensuel, licence ouverte | ⚠️ INSPIRE Index Polygons : Angleterre et Pays de Galles, pleine propriété seulement, sans numéro de titre |
| 2. Bâtiments officiels | ✅ ALKIS (fonction, étages), emprises et LoD2 ouverts, y compris en Bavière. 16 sources distinctes | ✅ BAG (domaine public) et 3DBAG (hauteurs, toits, CC BY 4.0) | ⚠️ Trois sources régionales (GRB, PICC, UrbIS) aux licences et attributs différents | ⚠️ Emprises OS OpenMap Local sans attributs. Usage et surfaces via la liste VOA sous licence restreinte |
| 3. Lien parcelle ↔ société | ❌ Livre foncier réservé à qui justifie d'un intérêt légitime (§ 12 GBO) | ⚠️ Propriétaire public mais payant à l'unité (3,70 € par objet) | ❌ Extrait par parcelle avec motif (5 €). Accès en masse sur protocole seulement | ⚠️ CCOD/OCOD gratuits (titres détenus par des sociétés) pour l'Angleterre et le Pays de Galles. Lien aux polygones indirect |
| 4. Registre des entreprises | ⚠️ Consultation unitaire gratuite. Téléchargement en masse ouvert le 1er octobre 2026 (conditions non vérifiées) | ⚠️ Jeu HVD anonymisé (ni nom ni numéro KvK). API payante | ✅ BCE/KBO open data mensuel, gratuit après inscription | ✅ Companies House : fichier mensuel gratuit et API |
| 5. Adresses | ⚠️ HK-DE payant (tarif réduit). Adresses textuelles ALKIS ouvertes | ✅ BAG | ✅ BeST Address (géolocalisé, licences régionales) | ⚠️ OS Open UPRN : coordonnées sans libellé. AddressBase payant |
| 6. Réseau et capacité d'accueil | ⚠️ Pas de carte obligatoire en vigueur. Projet de § 17c EnWG (mensuel, niveaux HT) | ⚠️ Capaciteitskaart nationale publique avec export. Licence de l'export non vérifiée | ⚠️ Cartes Elia et Fluvius publiées. Wallonie et Bruxelles non vérifiées | ✅ Cartes LTDS imposées par Ofgem (mai et novembre), CC BY 4.0 chez UKPN |
| 7. Installations PV existantes | ✅ Marktstammdatenregister : unité par unité, quotidien, dl-de/by-2.0 | ❌ Pas de registre public par installation. Agrégats CBS seulement | ⚠️ Fluvius (Flandre) : installation par installation, au code postal | ⚠️ REPD (> 150 kW, coordonnées, type de pose) et statistiques DESNZ |
| 8. Imagerie et LiDAR | ✅ Orthophotos 20 cm et LiDAR ouverts dans les Länder vérifiés | ✅ Orthophotos 8 cm ouvertes, AHN | ⚠️ Régional : Flandre ouverte, Wallonie sous conditions SPW | ⚠️ LiDAR ouvert (Angleterre). Pas d'orthophoto nationale ouverte |
| 9. Urbanisme et contraintes | ⚠️ XPlanung obligatoire mais plans communaux dispersés | ⚠️ Omgevingsloket, Natura 2000 sur PDOK | ⚠️ Régional, non vérifié en détail | ⚠️ Planning Data (Angleterre, 224 jeux, OGL). Autres nations non vérifiées |
| 10. Obligations solaires | ⚠️ Obligations des Länder (BW, BY, NRW, NI vérifiées). Rien au niveau fédéral | ⚠️ Transposition progressive de l'EPBD depuis le printemps 2026. Pas d'obligation parking | ⚠️ Flandre : obligation pour les sites de plus de 1 GWh/an. Wallonie et Bruxelles non vérifiées | ❌ Aucune obligation en vigueur identifiée. Droit de pose facilité pour les ombrières |

**Note d'ingestion** (1 = très difficile, 5 = facile) : Pays-Bas **4**, Royaume-Uni **3**, Belgique **3**, Allemagne **2**. Justification dans le verdict de chaque pays.

---

## Méthode et limites

**Requête de référence (à transposer)** : toitures > 1 000 m² et parkings > 1 500 m² sans panneaux, à moins de 5 km d'un poste source disposant de capacité d'accueil, propriétaire = société, dans une région donnée, classés par puissance installable.

- Chaque fait chiffré ou daté renvoie à une source primaire (producteur, portail officiel, texte de loi, document parlementaire). Les rares sources secondaires utilisées sont signalées comme telles.
- Plusieurs jeux ont été interrogés directement (API OGC de PDOK, API Opendatasoft de Fluvius et d'UK Power Networks, fichiers REPD et ET 6.3 du DESNZ, en-tête du fichier Companies House, documentation MaStR). Les chiffres obtenus par calcul sont marqués « calcul Radianz ».
- Plusieurs sites officiels ont refusé les requêtes automatisées : service « Use land and property data » du HM Land Registry (HTTP 403), pages du SPF Economie et du SPF Finances (captcha), site d'Elia (403), EUR-Lex (réponse vide). Le budget de recherche web de la session a été épuisé en fin de travail. Les points qui n'ont pas pu être confirmés sur une source primaire portent la mention **« non vérifié »**.
- Les éléments de notoriété publique non revérifiés (noms de gestionnaires de réseau, par exemple) sont signalés par **(nr)**.

---

## 1. Cadre commun aux pays de l'UE (Allemagne, Pays-Bas, Belgique)

- **Données de forte valeur** : le règlement d'exécution (UE) 2023/138 désigne notamment les parcelles cadastrales, les bâtiments, les adresses et les données de base des sociétés. Il s'applique depuis le 9 juin 2024. La mise en œuvre diverge fortement : la Bavière estime que ses parcelles échappent à l'obligation de gratuité (voir § 2.1) ; le registre néerlandais publie un jeu sans nom ni numéro de société (§ 3.4) ; le ministère fédéral allemand de la Justice dit avoir ouvert un téléchargement en masse le 1er octobre 2026 (§ 2.4). Texte : https://eur-lex.europa.eu/eli/reg_impl/2023/138/oj (non relu ici, EUR-Lex inaccessible) ; FAQ allemande : https://www.govdata.de/informationen/hochwertige-datensaetze
- **Transparence sur la capacité de raccordement** : l'art. 31, § 3, de la directive 2019/944, modifiée par la directive (UE) 2024/1711, et l'art. 50, § 4a, du règlement 2019/943, modifié par le règlement (UE) 2024/1747 (directement applicable), imposent aux gestionnaires de réseau de publier la capacité disponible pour de nouveaux raccordements. C'est le projet de loi allemand qui cite ces textes ([BR-Drs. 471/26](https://dserver.bundestag.de/brd/2026/0471-26.pdf)). Le délai de transposition n'a pas été vérifié.
- **Directive sur la performance énergétique des bâtiments (UE) 2024/1275, art. 10** : panneaux solaires, si c'est techniquement et économiquement faisable, sur les bâtiments publics et non résidentiels neufs de plus de 250 m² au 31/12/2026 ; sur les bâtiments non résidentiels existants de plus de 500 m² lors d'une rénovation importante au 31/12/2027 ; sur les bâtiments publics existants par paliers (plus de 2 000 m² en 2027, plus de 750 m² en 2028, plus de 250 m² en 2030) ; sur les logements neufs et les **parkings couverts neufs attenants aux bâtiments** au 31/12/2029. Transposition au plus tard le 29 mai 2026. Sources : https://energy.ec.europa.eu/topics/energy-efficiency/energy-performance-buildings/energy-performance-buildings-directive/solar-energy-buildings_en et https://energy.ec.europa.eu/topics/energy-efficiency/energy-performance-buildings/energy-performance-buildings-directive_en
- **Sources transverses (les quatre pays)** : OpenStreetMap pour les parkings, points d'intérêt et postes (licence ODbL (nr), exhaustivité non vérifiée). PVGIS du Centre commun de recherche pour l'ensoleillement (https://re.jrc.ec.europa.eu/pvg_tools/en/ accessible, licence non vérifiée).

---

## 2. Allemagne

**En bref** : le cadastre, les bâtiments, l'imagerie et le LiDAR relèvent des 16 Länder ; le registre des installations (MaStR) est national et excellent. Il n'existe aucune donnée ouverte de propriété. La Bavière fait payer ses parcelles. L'obligation de publier une carte des capacités de raccordement est encore au stade du projet de loi.

### 2.1 Parcelles cadastrales

Le cadastre (ALKIS) est tenu par chaque Land. D'après une question écrite au Landtag de Bavière, non contredite par le gouvernement, « tous les autres Länder » publient leurs parcelles gratuitement sous licence ouverte. La Bavière continue de les facturer : 1,80 € par parcelle, 970 000 € pour tout le Land (barème publié au GVBl. n° 12/2026). Le gouvernement bavarois ne prévoit pas de gratuité. Il estime que la loi sur l'utilisation des données (DNG) ne s'applique pas à ces données en raison de l'art. 11 de la loi bavaroise sur le cadastre (VermKatG). Le Land a tiré 18,5 M€ de ses ventes de produits cadastraux en 2025, administrations comprises.

#### ALKIS des Länder, schéma simplifié AdV (`de-alkis`)
- **Producteur** : les 16 administrations du cadastre des Länder (par exemple LGLN en Basse-Saxe, LGL en Bade-Wurtemberg, Geobasis NRW, LVermGeo en Rhénanie-Palatinat, LDBV en Bavière).
- **Couverture** : chaque Land pour son territoire. Libre dans 15 Länder ; payant en Bavière.
- **Contenu utile** : schéma simplifié de la spécification AdV « ALKIS-WFS und Ausgabeformate ».
  - Couche `Flurstueck` : `flstkennz` (identifiant de parcelle), `flaeche` (surface officielle), `flstnrzae`/`flstnrnen` (numéro), `gemarkung`/`gemaschl` (section cadastrale), `gmdschl` (code commune), `kreisschl`, `regbezschl`, `abwrecht`, `lagebeztxt` (adresse textuelle), `aktualit`.
  - Couche `GebaeudeBauwerk` : `funktion` (fonction du bâtiment, par exemple « Gebäude für Wirtschaft oder Gewerbe »), `gfkzshh` (code de fonction, par exemple `31001_2000`), `anzahlgs` (étages hors sol), `rellage` (situation par rapport au sol), `name`, `lagebeztxt`.
  - Couches `Nutzung` (`nutzart`, `bez`), `KatasterBezirk` et `VerwaltungsEinheit`.
  - Jamais de propriétaire.
- **Entités alimentées** : Parcelle, Bâtiment, Occupation du sol, Unité administrative, Adresse (texte), Parking (« Platz » dans la couche Nutzung, à confirmer).
- **Géométrie** : polygones. ETRS89/UTM32 (EPSG:25832) ou UTM33 selon le Land. Les arcs de cercle sont convertis.
- **Clés de jointure** : `flstkennz` sur 20 caractères (Land, section, numéro, suffixe ; la structure varie selon le Land, par exemple `083310___19489001500` en Bade-Wurtemberg). `oid` ALKIS sur 16 caractères (par exemple `DEBYvAAAAAAiTZL8`). Code commune `gmdschl` sur 8 chiffres.
- **Mise à jour** : variable. Mensuelle pour le WFS de Rhénanie-Palatinat. Paquet NRW daté du 01/01/2026.
- **Accès et format** : WFS (100 000 objets au plus par requête en Rhénanie-Palatinat), GeoPackage, Shape, NAS (XML natif). La Basse-Saxe propose une API STAC et un WFS simplifié (https://opendata.lgln.niedersachsen.de/doorman/noauth/alkis_wfs_einfach). Volume national : environ 54 millions de parcelles (voir `de-zshh`).
- **Licence** : propre à chaque Land. CC BY 4.0 en Basse-Saxe depuis le 09/06/2024 ; Datenlizenz Deutschland by-2.0 ou zero-2.0 ailleurs, d'après les métadonnées. Bavière : licence payante avec usage interne et externe simple, sans revente.
- **Limites connues** : 16 chaînes d'ingestion. Les champs de section (Flur) et de suffixe (Folge) ne sont pas tenus partout. Lacunes et chevauchements aux limites de Land. Coût bavarois.
- **Priorité** : P0. C'est la base de la Parcelle et du Bâtiment.
- **Références** :
  - https://www.bayern.landtag.de/www/ElanTextAblage_WP19/Drucksachen/Schriftliche%20Anfragen/19_0012189.pdf
  - https://www.verkuendung-bayern.de/files/gvbl/2026/12/anhang/2013-2-9-F_GebOVerm_Anlage.pdf
  - https://ldbv.bayern.de/mam/ldbv/dateien/alkis-shape_datenformatbeschreibung.pdf
  - https://lvermgeo.rlp.de/fileadmin/lvermgeo/pdf/produktblaetter/WFS_ALKIS_Vereinfacht.pdf
  - https://ckan.open.nrw.de/dataset/3e8cf42f-7faa-4bee-b71a-fc6c01d26213
  - https://lgln.niedersachsen.de/download/210733/Praesentation_zur_Infoveranstaltung_zu_entgeltfreien_Produkten_des_LGLN.pdf
  - https://www.baden-wuerttemberg.de/de/service/presse/pressemitteilung/pid/land-stellt-geobasisdaten-kostenlos-zu-verfuegung-1
- **Confiance** : élevée pour la Bavière, la Basse-Saxe, NRW, la Rhénanie-Palatinat et le Bade-Wurtemberg. Moyenne pour l'ouverture des 15 Länder, qui repose sur la question au Landtag.

#### Produits nationaux de la ZSHH : FS-DE, HU-DE, LoD2-DE, HK-DE (`de-zshh`)
- **Producteur** : Zentrale Stelle Hauskoordinaten und Hausumringe (ZSHH), hébergée par le LDBV bavarois. Elle agrège les données des 16 Länder. Le BKG redistribue FS-DE aux administrations fédérales.
- **Couverture** : Allemagne. FS-DE exclut la Bavière.
- **Contenu utile** : FS-DE, environ 53,8 millions de parcelles (`flstkennz`, `flstnrzae`, `flstnrnen`, `gemaschl`, `flurschl`, adresses). HU-DE : environ 56 millions d'emprises de bâtiments. LoD2-DE : environ 56 millions de modèles 3D avec formes de toit normalisées. HK-DE : environ 22 millions de coordonnées d'adresses.
- **Entités alimentées** : Parcelle, Bâtiment, Toiture, Adresse.
- **Géométrie** : polygones UTM32 (EPSG:25832). LoD2 en CityGML.
- **Clés de jointure** : `flstkennz` (20 caractères), identifiants ALKIS.
- **Mise à jour** : FS-DE, version produit 2026-09, données sources de 06/2026 ; historique depuis 2022-12.
- **Accès et format** : FS-DE en Shape (environ 9,5 Go compressés), FileGDB (environ 19 Go), GeoPackage (environ 32 Go), livré sur support physique.
- **Licence** : gratuite pour les administrations fédérales (contrat V GeoBund). Pour les autres utilisateurs, tarif réduit selon la directive tarifaire AdV 4.0.1, en vigueur depuis le 9 juin 2024. Montants non vérifiés. Mention obligatoire « © GeoBasis-DE / BKG (année) ».
- **Limites connues** : payant ; la Bavière manque dans FS-DE.
- **Priorité** : P1. Raccourci d'ingestion possible si le budget le permet.
- **Références** :
  - https://sg.geodatenzentrum.de/public/gdz/dokumentation/deu/fs-de.pdf
  - https://sg.geodatenzentrum.de/public/gdz/lizenz/deu/nutzungsbedingungen_fs-de.pdf
  - https://laiv-mv.de/static/LAIV/Geoinformation/Dateien/Blickpunkte/PM-Daten_der_Zentralen_Stellen_OD.pdf
- **Confiance** : élevée, sauf pour les tarifs.

### 2.2 Bâtiments officiels

Les bâtiments ALKIS (fonction, nombre d'étages) font partie des données ouvertes des Länder (voir `de-alkis`). En Bavière, les emprises de bâtiments et le modèle 3D LoD2 sont gratuits depuis le 1er janvier 2023 : 5,49 millions de tuiles LoD2 de 2 km × 2 km téléchargées en 2025.

#### Modèles 3D LoD2 des Länder (`de-lod2`)
- **Producteur** : administrations du cadastre des Länder. Agrégat national LoD2-DE par la ZSHH.
- **Couverture** : Allemagne. Ouverture vérifiée en Bavière et en Bade-Wurtemberg (« modèles 3D de bâtiments » cités dans le communiqué du 06/06/2024). Non vérifié pour les autres Länder.
- **Contenu utile** : bâtiments en 3D avec formes de toit simplifiées et normalisées, hauteurs. Noms d'attributs : profil CityGML de l'AdV, non détaillé ici.
- **Entités alimentées** : Bâtiment, Toiture (pans, inclinaison, surface utile), Altimétrie.
- **Géométrie** : solides 3D en CityGML.
- **Clés de jointure** : identifiants de bâtiment ALKIS (concordance à confirmer).
- **Mise à jour** : livraison annuelle de la ZSHH au BKG. Rythme des Länder variable.
- **Accès et format** : tuiles CityGML (2 km × 2 km en Bavière).
- **Licence** : open data des Länder (Bavière : gratuit, « offene Standardlizenzen »).
- **Limites connues** : toits simplifiés ; superstructures absentes ; date d'acquisition hétérogène.
- **Priorité** : P0. Base de calcul de la surface de toit et de la puissance installable.
- **Références** :
  - https://www.bayern.landtag.de/www/ElanTextAblage_WP19/Drucksachen/Schriftliche%20Anfragen/19_0012189.pdf
  - https://www.baden-wuerttemberg.de/de/service/presse/pressemitteilung/pid/land-stellt-geobasisdaten-kostenlos-zu-verfuegung-1
  - https://www.geodaten.bayern.de/opengeodata/
- **Confiance** : moyenne.

### 2.3 Lien parcelle ↔ société propriétaire

Il n'existe **aucune donnée ouverte**. Le livre foncier ne peut être consulté que par une personne qui « justifie d'un intérêt légitime » (§ 12 de la loi sur le livre foncier, GBO). Le cadastre bavarois vend les « Angaben zum Eigentum » à 1,80 € par feuillet foncier (600 000 € pour tout le Land), avec des restrictions sur les données personnelles. Aucun Land n'a été trouvé qui publie les propriétaires.

**Alternatives** :
1. Les **exploitants d'installations** du MaStR (`de-mastr`) : raison sociale, tribunal d'enregistrement et numéro au registre du commerce, publics pour les personnes morales. Utile seulement pour les sites déjà équipés.
2. Les **adresses des sociétés** (siège, établissement) rapprochées des bâtiments : on identifie l'occupant, pas le propriétaire.
3. Une demande au livre foncier au cas par cas pour une liste courte de sites, si un intérêt légitime peut être justifié. Le démarchage commercial ne semble pas en être un (non vérifié).

#### Propriété : livre foncier et ALKIS-Eigentum (`de-eigentum`)
- **Producteur** : tribunaux cantonaux (livre foncier) et administrations du cadastre.
- **Couverture** : Allemagne.
- **Contenu utile** : propriétaires inscrits, par feuillet foncier (Buchungsblatt).
- **Entités alimentées** : lien Organisation ↔ Parcelle (si l'accès était obtenu).
- **Géométrie** : aucune. Jointure par `flstkennz`.
- **Clés de jointure** : feuillet foncier, `flstkennz`.
- **Mise à jour** : continue.
- **Accès et format** : extrait sur intérêt légitime. Vente de données cadastrales de propriété (Bavière : CSV « Eigentumssachdaten », 1,20 € par parcelle).
- **Licence** : payante, usage restreint.
- **Limites connues** : protection des données personnelles ; pas d'accès en masse pour un démarcheur.
- **Priorité** : P0. C'est le manque majeur.
- **Références** :
  - https://www.gesetze-im-internet.de/gbo/__12.html
  - https://www.verkuendung-bayern.de/files/gvbl/2026/12/anhang/2013-2-9-F_GebOVerm_Anlage.pdf
- **Confiance** : élevée.

### 2.4 Registre des entreprises

Depuis le 1er août 2022, le registre du commerce se consulte gratuitement fiche par fiche sur le portail commun des Länder. Le § 9 du code de commerce (HGB) n'autorise que des consultations individuelles. Le portail limite les requêtes à 60 par heure (IHK Köln). Pour les données de forte valeur, le ministère fédéral de la Justice (BMJV) a répondu le 8 octobre 2026, dans une demande d'accès publiée sur FragDenStaat, qu'un **téléchargement en masse existe depuis le 1er octobre 2026** via Bundesanzeiger Verlag GmbH. Le demandeur conteste sa conformité au règlement. Le format, la licence et le contenu n'ont pas été vérifiés.

#### Registre du commerce et Unternehmensregister (`de-hr`)
- **Producteur** : tribunaux d'enregistrement des Länder (portail handelsregister.de). Unternehmensregister tenu par Bundesanzeiger Verlag pour le BMJV.
- **Couverture** : Allemagne.
- **Contenu utile** : raison sociale, forme juridique, siège, numéro (tribunal et HRA/HRB), dirigeants, statut. Pas de code d'activité normalisé (non vérifié).
- **Entités alimentées** : Organisation (Établissement : non).
- **Géométrie** : aucune. Adresse du siège à géocoder.
- **Clés de jointure** : tribunal d'enregistrement + type + numéro (par exemple « Amtsgericht München HRB 123456 ») (nr) ; EUID (nr). Le même couple tribunal + numéro figure dans les champs `Registergericht` et `Registernummer` du MaStR.
- **Mise à jour** : continue. Rythme du téléchargement en masse non vérifié.
- **Accès et format** : fiche par fiche (60 par heure). Téléchargement en masse depuis le 01/10/2026, modalités non vérifiées.
- **Licence** : non vérifiée pour le téléchargement en masse.
- **Limites connues** : pas de géolocalisation ; pas de lien vers les parcelles ; conformité au règlement contestée.
- **Priorité** : P0 (Organisation).
- **Références** :
  - https://fragdenstaat.de/en/request/antrag-nach-ss-1-informationsfreiheitsgesetz-ifg-umsetzung-von-ss-9-dng-vo-eu-2023-138-fuer-das-unternehmensregister/
  - https://www.ihk.de/koeln/hauptnavigation/recht-steuern/gefahr-missbrauch-registerdaten-5644100
  - https://www.gesetze-im-internet.de/hgb/__9.html
- **Confiance** : moyenne.

### 2.5 Adresses

L'adresse textuelle des parcelles et des bâtiments (`lagebeztxt`) est ouverte avec ALKIS. Les coordonnées d'adresses consolidées (HK-DE, environ 22 millions) sont payantes à tarif réduit (voir `de-zshh`). La Bavière facture ses coordonnées d'adresses 0,15 € l'unité (27 000 € pour le Land, plus TVA). Les « droits de tiers » sur les adresses (Deutsche Post) sont signalés dans les supports HVD des Länder.

#### Coordonnées d'adresses : HK-DE et produits des Länder (`de-hk`)
- **Producteur** : ZSHH ; cadastres des Länder.
- **Couverture** : Allemagne.
- **Contenu utile** : adresse et point de l'entrée du bâtiment.
- **Entités alimentées** : Adresse.
- **Géométrie** : points.
- **Clés de jointure** : code commune, clé de rue, numéro (non détaillé ici).
- **Mise à jour** : non vérifiée.
- **Accès et format** : fichiers et services.
- **Licence** : payante (tarif réduit AdV). Gratuité de certains Länder non vérifiée.
- **Limites connues** : coût ; droits de tiers.
- **Priorité** : P1. ALKIS (`lagebeztxt`) et MaStR suffisent pour un premier géocodage.
- **Références** :
  - https://laiv-mv.de/static/LAIV/Geoinformation/Dateien/Blickpunkte/PM-Daten_der_Zentralen_Stellen_OD.pdf
  - https://www.verkuendung-bayern.de/files/gvbl/2026/12/anhang/2013-2-9-F_GebOVerm_Anlage.pdf
- **Confiance** : moyenne.

### 2.6 Réseau électrique et capacité d'accueil

- **Gestionnaires** : quatre gestionnaires de transport, 50Hertz, Amprion, TenneT et TransnetBW (nr). Environ **851 gestionnaires de distribution**, chiffre retenu par le projet de loi pour estimer son coût.
- **VNBdigital** : plateforme commune des gestionnaires de distribution, obligatoire depuis le 1er janvier 2023 (§ 14e de la loi sur l'énergie, EnWG) et exploitée par la BDEW. Elle indique quel gestionnaire dessert une adresse et publie les conditions techniques de raccordement depuis le 1er janvier 2025. Pas de carte de capacité vérifiée.
- **Projet « Netzanschlusspaket »** (Bundesrat, Drucksache 471/26 du 14/08/2026 ; adoption en conseil des ministres le 29/07/2026 et audition au Bundestag le 7/10/2026 selon des sources secondaires) :
  - le nouveau **§ 17c EnWG** obligerait chaque gestionnaire à publier sur une **carte** la capacité disponible en injection et en soutirage aux niveaux THT/HT (niveau 2) et HT/MT (niveau 4), **mise à jour chaque mois**, avec les critères de calcul et sans droit opposable ;
  - à partir du 1er janvier 2028, chaque gestionnaire de distribution devrait proposer un outil en ligne de renseignement non contraignant pour les raccordements de 135 kW et plus ;
  - l'adoption définitive au 1er décembre 2026 n'a pas été vérifiée.
- **Postes et lignes** : aucune donnée géographique officielle ouverte des postes n'a été identifiée. Recours à OSM (non vérifié). Le MaStR publie des tables « Lokationen » et « Netzanschlusspunkte » (points de raccordement), sans coordonnées vérifiées.

#### Projet de § 17c EnWG : cartes de capacité (`de-enwg-17c`)
- **Producteur** : tous les gestionnaires de réseau (environ 4 de transport et 851 de distribution).
- **Couverture** : Allemagne, une fois la loi en vigueur.
- **Contenu utile** : capacité disponible (ni occupée ni réservée) en injection et en soutirage par poste HT/MT et THT/HT ; zones de raccordement prioritaire facultatives.
- **Entités alimentées** : Poste électrique, Capacité réseau.
- **Géométrie** : carte géographique sur le site de chaque gestionnaire. Format machine non imposé.
- **Clés de jointure** : non définies (nom ou identifiant de poste propre à chaque gestionnaire).
- **Mise à jour** : mensuelle.
- **Accès et format** : environ 855 sites web distincts. Pas de format commun imposé dans le texte.
- **Licence** : non définie.
- **Limites connues** : pas encore en vigueur (au 01/12/2026, non vérifié) ; extrême dispersion ; aucun droit opposable sur les valeurs.
- **Priorité** : P0. Indispensable pour le critère « poste source avec capacité ».
- **Références** :
  - https://dserver.bundestag.de/brd/2026/0471-26.pdf
  - https://www.bundestag.de/dokumente/textarchiv/2026/kw41-pa-wirtschaft-energiewirtschaftsrecht-1217934 (audition, non consultée directement)
  - https://www.bdew.de/energie/vnbdigital-gemeinsame-internetplattform-gestartet/
- **Confiance** : élevée sur le texte du projet ; faible sur son entrée en vigueur.

### 2.7 Installations photovoltaïques existantes

#### Marktstammdatenregister (`de-mastr`)
- **Producteur** : Bundesnetzagentur (§ 111e EnWG ; règlement MaStRV).
- **Couverture** : Allemagne, toutes les unités de production d'électricité, y compris le PV de toute taille.
- **Contenu utile** : table `EinheitenSolar`.
  - Identification et exploitant : `EinheitMastrNummer`, `LokationMaStRNummer`, `AnlagenbetreiberMastrNummer`.
  - Localisation : `Bundesland`, `Gemeindeschluessel`, `Postleitzahl`, `Gemarkung`, `FlurFlurstuecknummern`, `Strasse`, `Hausnummer`, `Laengengrad`, `Breitengrad`.
  - Puissance et état : `Bruttoleistung`, `Nettonennleistung` (kW), `Inbetriebnahmedatum`, `EinheitBetriebsstatus`.
  - Description technique : `ArtDerSolaranlage`, `SolaranlagenKategorie`, `Nutzungsbereich` (usage du bâtiment), `Hauptausrichtung`, `HauptausrichtungNeigungswinkel`, `AnzahlModule`, `Leistungsbegrenzung`, `SpeicherAmGleichenOrt`, `LichteHoehe`, `EegMaStRNummer`.
  - Table `Marktakteure` (exploitants) : `Firmenname`, `Rechtsform`, `Registergericht`, `Registernummer`, adresse, `HauptwirtdschaftszweigAbteilung`, `Kmu`.
- **Entités alimentées** : Installation de production, Organisation (exploitant), Bâtiment (usage), Toiture (orientation et inclinaison).
- **Géométrie** : points (longitude, latitude) quand ils sont publics.
- **Clés de jointure** : numéros MaStR des unités, sites et acteurs (préfixes `SEE`, `ABR`…). `Gemeindeschluessel` (code commune). Section et parcelle, convertibles en `flstkennz` après normalisation. Registre du commerce de l'exploitant.
- **Mise à jour** : export complet **quotidien** (vers 5 h). Dernier export : 01/12/2026, environ 3,2 Go compressés. Documentation révision 26.2.1 du 16/11/2026.
- **Accès et format** : ZIP de fichiers XML, avec schéma XSD.
- **Licence** : Datenlizenz Deutschland, attribution, version 2.0 (`dl-de/by-2.0`).
- **Limites connues** : selon le § 15 MaStRV, la rue, le numéro, la parcelle et les coordonnées ne sont **pas publiés pour les unités de 30 kW ou moins**, et les acteurs qui sont des personnes physiques ne sont pas publiés. Les données sont déclaratives (erreurs de localisation possibles). Pour savoir si une toiture est « sans panneaux », il faut croiser avec l'imagerie, car les petites unités ne sont localisées qu'au code postal.
- **Priorité** : P0. Seul registre des quatre pays à la fois exhaustif et localisé.
- **Références** :
  - https://www.marktstammdatenregister.de/MaStR/Datendownload
  - https://www.marktstammdatenregister.de/MaStRHilfe/files/gesamtdatenexport/Dokumentation%20MaStR%20Gesamtdatenexport/Dokumentation%20MaStR%20Gesamtdatenexport.pdf
  - https://www.gesetze-im-internet.de/mastrv/__15.html
- **Confiance** : élevée.

### 2.8 Imagerie aérienne et LiDAR

Les orthophotos à 20 cm (DOP20), les modèles de surface et de terrain (DOM, DGM1) et les nuages de points LiDAR sont produits par les Länder.
- **Bavière** : modèle de terrain DGM1 et données laser ouverts depuis le 01/01/2023, DOP20 depuis juillet 2024, modèle de surface DOM20 depuis novembre 2024. 15,6 millions de tuiles DGM1 et 2,37 millions de tuiles DOP20 téléchargées en 2025.
- **Bade-Wurtemberg** : photos aériennes et modèles de terrain et de surface libérés le 06/06/2024.
- **Basse-Saxe** : services WMS des orthophotos sur opendata.lgln.
- **Autres Länder** : non vérifiés.
- **Niveau fédéral** : la ZSGT du BKG diffuse DOP20 et DGM1 pour toute l'Allemagne « contre de faibles redevances » (communiqué de juin 2024).

#### Orthophotos et modèles d'élévation des Länder (`de-dop-dgm`)
- **Producteur** : administrations du cadastre des Länder ; agrégats nationaux par la ZSGT/BKG.
- **Couverture** : par Land (ouverture vérifiée en Bavière, Bade-Wurtemberg et Basse-Saxe).
- **Contenu utile** : DOP20 RVB ou infrarouge couleur, DOM (surface), DGM1 (terrain), nuages de points.
- **Entités alimentées** : Imagerie, Altimétrie, Toiture (détection de panneaux, pentes).
- **Géométrie** : rasters, tuiles de 1 km × 1 km (Bavière).
- **Clés de jointure** : spatiales.
- **Mise à jour** : cycles de vol de 2 à 3 ans selon le Land (non vérifié).
- **Accès et format** : téléchargement en masse (Metalink en Bavière), WMS/WMTS.
- **Licence** : open data des Länder (licences ouvertes standard). Version nationale payante.
- **Limites connues** : millésimes hétérogènes ; 16 sources.
- **Priorité** : P1. Indispensable pour le critère « sans panneaux » sur les petites unités.
- **Références** :
  - https://www.bayern.landtag.de/www/ElanTextAblage_WP19/Drucksachen/Schriftliche%20Anfragen/19_0012189.pdf
  - https://www.geodaten.bayern.de/opengeodata/
  - https://www.baden-wuerttemberg.de/de/service/presse/pressemitteilung/pid/land-stellt-geobasisdaten-kostenlos-zu-verfuegung-1
  - https://lgln.niedersachsen.de/download/210733/Praesentation_zur_Infoveranstaltung_zu_entgeltfreien_Produkten_des_LGLN.pdf
  - https://laiv-mv.de/static/LAIV/Geoinformation/Dateien/Blickpunkte/PM-Daten_der_Zentralen_Stellen_OD.pdf
- **Confiance** : moyenne.

**Ensoleillement** : le service météorologique allemand (DWD) publie des grilles annuelles de rayonnement global jusqu'à 2025 sur son serveur de données ouvertes (https://opendata.dwd.de/climate_environment/CDC/grids_germany/annual/radiation_global/). Licence non vérifiée. P1.

### 2.9 Urbanisme, contraintes et zones protégées

- **Plans d'urbanisme** : XPlanung est le « standard de données juridiquement contraignant » pour les plans (https://xleitstelle.de/xplanung). Les plans locaux d'urbanisme (Bebauungspläne) restent publiés commune par commune, environ 10 700 communes (nr). Aucun portail national unique n'a été identifié (non vérifié).
- **Zones protégées** : l'agence fédérale pour la nature (BfN) diffuse un service « Schutzgebiete in Deutschland » (https://geodienste.bfn.de/schutzgebiete). Contenu et licence non vérifiés. Les Länder publient les zones de protection des eaux et les monuments (non vérifié).
- **Priorité** : P1. **Confiance** : faible.

### 2.10 Obligations solaires (Länder)

Il n'existe pas d'obligation fédérale pour les entreprises. Les obligations des Länder ont été vérifiées sur les textes ou des documents officiels pour quatre d'entre eux :

| Land | Toitures | Parkings | Base |
|---|---|---|---|
| Bade-Wurtemberg | Bâtiments non résidentiels neufs (permis déposé dès le 01/01/2022) ; rénovation complète de toiture (travaux dès le 01/01/2023) | Parkings ouverts neufs de **plus de 35 places** dès le 01/01/2022 | § 23 de la loi climat KlimaG BW et règlement PVPf-VO |
| Bavière | Bâtiments exclusivement commerciaux ou industriels neufs dès le 01/03/2023 ; autres non résidentiels dès le 01/07/2023 | Pas d'obligation spécifique | Art. 44a BayBO, version en vigueur au 01/05/2026 |
| Rhénanie-du-Nord-Westphalie | Non résidentiels neufs (permis après le 01/01/2024) ; réfection complète de couverture commencée après le 01/01/2026 (bâtiments communaux dès le 01/07/2024) ; exclus en dessous de 50 m² | Parkings de **plus de 35 places obligatoires** desservant un bâtiment non résidentiel | § 42a et § 48, al. 1a, BauO NRW (version au 01/09/2026) |
| Basse-Saxe | Depuis le 01/01/2025, **50 % de la toiture** pour tout bâtiment neuf de 50 m² de toit ou plus, et lors d'une surélévation, d'une extension ou d'une réfection de couverture | Parkings ou parkings à étages ouverts de **plus de 25 places**, neufs ou rénovés à 50 % ou plus | § 32a NBauO (FAQ du ministère du 12/09/2024) |

Les autres Länder sont **non vérifiés** sur texte primaire. Un tableau du WWF, source secondaire, signale des obligations parking à Hambourg, en Hesse, en Rhénanie-Palatinat, au Schleswig-Holstein et ailleurs, avec des seuils de 35 à 100 places.

**Intérêt pour Radianz** : ces obligations augmentent la probabilité d'équiper les bâtiments neufs et rénovés. Elles signalent aussi les parkings à cibler en Bade-Wurtemberg, NRW et Basse-Saxe.

**Références** :
- https://www.stuttgart.de/medien/ibs/63-merkblatt-photovoltaikpflicht-stand-9.2025.pdf
- https://www.baden-wuerttemberg.de/de/service/presse/pressemitteilung/pid/photovoltaik-pflicht-fuer-alle-neubauten-ab-2022
- https://www.gesetze-bayern.de/Content/Document/BayBO-44a
- https://recht.nrw.de/lrgv/gesetz/01092026-landesbauordnung-2018-bauo-nrw-2018/
- https://www.mw.niedersachsen.de/download/210775/FAQ-Katalog_NBauO_Stand_12.September_.pdf
- Source secondaire : https://wwf.de/fileadmin/fm-wwf/Publikationen-PDF/Klima/Anlage-1-%C3%9Cbersicht-Landesregelungen-im-Vergleich-zur-EPBD.pdf

**Confiance** : élevée pour les quatre Länder vérifiés ; faible pour les autres.

### 2.11 Organisation territoriale et effort d'ingestion

- **Cadastre, bâtiments, imagerie, LiDAR, urbanisme** : 16 Länder, chacun avec sa licence (CC BY 4.0, dl-de/by, dl-de/zero), ses portails et parfois ses formats (NAS ou schéma simplifié). Il faut prévoir **16 connecteurs par thème**, plus un contrat payant avec la Bavière. Les produits nationaux de la ZSHH peuvent remplacer une partie de ces connecteurs contre paiement.
- **Réseau** : environ 855 gestionnaires. Une fois le § 17c entré en vigueur, il faudra récupérer environ 855 cartes sans format commun imposé.
- **National et simple** : MaStR (une seule chaîne d'ingestion), DWD, registre du commerce (téléchargement en masse à confirmer).
- **Effort estimé** : élevé.

### 2.12 Verdict Allemagne

- **Facilité d'ingestion : 2/5.**
- **Principaux manques pour la requête de référence** :
  1. Propriétaire de la parcelle introuvable en données ouvertes.
  2. Capacité des postes : pas d'obligation de carte en vigueur ; § 17c en projet.
  3. Parcelles bavaroises payantes.
  4. Accès en masse au registre du commerce récent et de conformité contestée.
  5. Géométrie des postes sources non publiée officiellement.
- **Atout** : le MaStR, avec puissance, orientation, usage du bâtiment, coordonnées au-delà de 30 kW et exploitant. Il permet d'exclure finement les toits déjà équipés.
- **Dynamique du marché** :
  - plus de **120 GW** de PV installés fin 2025 ; **+17,9 GW** en 2025, juste sous le record de 2024 (environ 18,3 GW) ([UBA/AGEE-Stat](https://www.umweltbundesamt.de/themen/klima-energie/erneuerbare-energien/erneuerbare-energien-in-zahlen), page du 19/10/2026) ;
  - la répartition par segment (toitures d'entreprises, parkings) n'a pas été vérifiée. Elle peut être calculée à partir du MaStR (`Nutzungsbereich`, `SolaranlagenKategorie`, puissance) ;
  - les obligations des Länder soutiennent les toitures neuves et rénovées.

---

## 3. Pays-Bas

**En bref** : c'est le pays le plus simple. Le cadastre, les bâtiments, les adresses, la topographie (dont les parkings), l'imagerie et le LiDAR sont nationaux, ouverts et servis par PDOK via des API OGC. Deux manques : le propriétaire est payant à l'unité et le registre ouvert des sociétés est anonymisé. La congestion du réseau est massive et réduit fortement le nombre de sites éligibles au critère de capacité.

### 3.1 Parcelles cadastrales

#### BRK, carte cadastrale (`nl-brk`)
- **Producteur** : Kadaster, diffusé par PDOK.
- **Couverture** : Pays-Bas.
- **Contenu utile** : collection `perceel` avec :
  - identifiant : `identificatie_namespace` (`NL.IMKAD.KadastraalObject`) et `identificatie_lokaal_id` (par exemple `10000002370000`) ;
  - désignation cadastrale : `akr_kadastrale_gemeente_code_waarde` (par exemple `TTR00`), `kadastrale_gemeente_waarde`, `sectie`, `perceelnummer` ;
  - surface : `kadastrale_grootte_waarde` (m²) et `soort_grootte_waarde` (surface « vastgesteld », c'est-à-dire arrêtée) ;
  - statut et dates : `status_historie_waarde`, `begin_geldigheid`.
  - Autres collections : `kadastralegrens`, `bebouwing` (bâti issu de la BGT), `openbareruimtenaam`, `nummeraanduidingreeks`.
- **Entités alimentées** : Parcelle.
- **Géométrie** : polygones (RD New / ETRS89).
- **Clés de jointure** : désignation cadastrale « code commune cadastrale + section + numéro » (par exemple `TTR00 A 23`) et identifiant local du Kadaster.
- **Mise à jour** : limites et numéros à J+1 ; autres informations mensuelles. API annoncée « Dagelijks ».
- **Accès et format** : API OGC Features et tuiles, WMS/WFS, Download API avec fichiers de mutations.
- **Licence** : CC BY 4.0.
- **Limites connues** : pas de propriétaire.
- **Priorité** : P0.
- **Références** :
  - https://api.pdok.nl/kadaster/brk-kadastrale-kaart/ogc/v1
  - https://www.pdok.nl/introductie/-/article/kadastrale-kaart
- **Confiance** : élevée (API interrogée le 01/12/2026).

### 3.2 Bâtiments officiels

#### BAG, registre des adresses et bâtiments (`nl-bag`)
- **Producteur** : communes (sources), registre national tenu par le Kadaster, diffusé par PDOK.
- **Couverture** : Pays-Bas.
- **Contenu utile** :
  - `pand` (bâtiment) : `identificatie` sur 16 chiffres (par exemple `0003100000117485`), `bouwjaar`, `status`, `gebruiksdoel`, `aantal_verblijfsobjecten` ;
  - `verblijfsobject` (local) : `gebruiksdoel` (par exemple `industriefunctie`, `kantoorfunctie`, `woonfunctie`), `oppervlakte` (m²), `hoofdadres_identificatie`, `postcode`, `huisnummer` ;
  - autres collections : `adres`, `ligplaats`, `standplaats`, `woonplaats`.
- **Entités alimentées** : Bâtiment, Adresse, Établissement (usage).
- **Géométrie** : polygones (`pand`), points (`verblijfsobject`).
- **Clés de jointure** : identifiants BAG à 16 chiffres (`pand`, `verblijfsobject`, `nummeraanduiding`). Le KvK y fait référence (voir 3.4).
- **Mise à jour** : BAG Extract quotidien ou mensuel ; GeoPackage national mensuel.
- **Accès et format** : API OGC v2, GeoPackage, Extract (XML), API d'interrogation individuelle.
- **Licence** : Public Domain Mark 1.0 (API OGC v2).
- **Limites connues** : pas de hauteur ni de forme de toit (voir 3DBAG) ; usage déclaré au niveau du local et non du bâtiment.
- **Priorité** : P0.
- **Références** :
  - https://api.pdok.nl/kadaster/bag/ogc/v2
  - https://www.kadaster.nl/zakelijk/registraties/basisregistraties/bag/bag-producten
- **Confiance** : élevée.

#### 3DBAG (`nl-3dbag`)
- **Producteur** : groupe 3D geoinformation de TU Delft et 3DGI, à partir de la BAG et de l'AHN.
- **Couverture** : Pays-Bas.
- **Contenu utile** :
  - hauteurs : `b3_h_max`, `b3_h_50p`, `b3_h_70p`, `b3_h_nok` (faîtage), `b3_h_maaiveld` (sol) ;
  - toit : `b3_dak_type`, `b3_opp_dak_plat` et `b3_opp_dak_schuin` (surfaces de toit plat et en pente), `b3_hellingshoek` (pente), `b3_azimut` ;
  - source LiDAR : `b3_pw_bron` (AHN3, AHN4, AHN5), `b3_pw_datum`, indicateurs de changement entre versions de l'AHN.
- **Entités alimentées** : Bâtiment, Toiture, Altimétrie.
- **Géométrie** : LoD1.2, LoD1.3, LoD2.2.
- **Clés de jointure** : `identificatie` = `NL.IMBAG.Pand.<16 chiffres>`.
- **Mise à jour** : « régulière ». Version et date non vérifiées.
- **Accès et format** : CityJSON, GeoPackage, OBJ, FlatGeobuf, WMS/WFS.
- **Licence** : CC BY 4.0.
- **Limites connues** : produit académique et non officiel ; décalage avec la BAG selon le millésime.
- **Priorité** : P0. Il donne directement la surface des toits plats, à la base de la puissance installable.
- **Références** :
  - https://docs.3dbag.nl/en/
  - https://docs.3dbag.nl/en/schema/attributes/
- **Confiance** : élevée.

#### BGT, topographie à grande échelle, pour les parkings (`nl-bgt`)
- **Producteur** : gestionnaires de la BGT (communes, provinces, Rijkswaterstaat…), diffusée par PDOK.
- **Couverture** : Pays-Bas.
- **Contenu utile** : collection `wegdeel` avec `functie` = `parkeervlak` (surface de stationnement), `fysiek_voorkomen` (revêtement), `lokaal_id`, `bronhouder`, `eind_registratie`. Autres collections : `pand`, `overigbouwwerk`, etc.
- **Entités alimentées** : Parking, Occupation du sol, Bâtiment.
- **Géométrie** : polygones.
- **Clés de jointure** : `lokaal_id` ; lien `pand` vers la BAG.
- **Mise à jour** : continue (date non vérifiée).
- **Accès et format** : API OGC (`/lv/bgt/ogc/v1`), téléchargements.
- **Licence** : CC0 1.0.
- **Limites connues** : l'API renvoie aussi des objets historiques ; il faut filtrer sur `eind_registratie` vide. Une place n'a pas d'identité « parking d'entreprise » : il faut la croiser avec les parcelles et la BAG.
- **Priorité** : P0 (parkings de plus de 1 500 m²).
- **Références** : https://api.pdok.nl/lv/bgt/ogc/v1
- **Confiance** : élevée.

### 3.3 Lien parcelle ↔ société propriétaire

Le registre foncier néerlandais est **public** : n'importe qui peut acheter l'« Eigendomsinformatie » d'un objet. Ce document donne le propriétaire, les droits d'usage, les restrictions (monument), le bail emphytéotique, la surface et le dernier prix de vente connu. Il coûte **3,70 €** par la boutique en ligne et 19,85 € ou 22,25 € par formulaire. Le barème du Kadaster a été modifié au Staatscourant 2025 n° 40405 (en vigueur le 01/01/2026). Aucun jeu ouvert en masse « parcelle ↔ société » n'a été identifié.

**Stratégie** :
1. Filtrer d'abord par la géométrie (toit, parking, capacité).
2. Approcher la société occupante par le KvK : l'établissement porte l'identifiant BAG (voir 3.4).
3. Acheter l'information de propriété seulement pour la liste courte (environ 3,70 € par objet).

#### Eigendomsinformatie du Kadaster (`nl-eigendom`)
- **Producteur** : Kadaster.
- **Couverture** : Pays-Bas.
- **Contenu utile** : propriétaire et titulaires de droits, restrictions, emphytéose, surface, prix du dernier acte.
- **Entités alimentées** : lien Organisation ↔ Parcelle, Transaction (dernier prix).
- **Géométrie** : aucune (par objet).
- **Clés de jointure** : désignation cadastrale.
- **Mise à jour** : temps réel.
- **Accès et format** : boutique en ligne (PDF) et services professionnels. Conditions d'un accès en masse non vérifiées.
- **Licence** : produit payant.
- **Limites connues** : coût à l'unité ; données personnelles des propriétaires particuliers.
- **Priorité** : P0 (qualification finale).
- **Références** :
  - https://www.kadaster.nl/producten/woning/eigendomsinformatie
  - https://zoek.officielebekendmakingen.nl/stcrt-2025-40405.pdf
- **Confiance** : élevée.

### 3.4 Registre des entreprises

Pour les données de forte valeur, le KvK publie un **jeu ouvert anonymisé** sous CC BY 4.0, limité aux BV et NV. Il ne contient **ni la raison sociale ni le numéro KvK**, et l'adresse est réduite aux deux premiers chiffres du code postal. Il est interdit de l'enrichir pour réidentifier des personnes. Les données nominatives passent par l'**API payante** : 6,20 € par mois, plus 0,02 € par requête (profil de base ou profil d'établissement), dans la limite de 300 000 requêtes par mois. Le **profil d'établissement** (`Vestigingsprofiel`) contient un bloc `geoData` avec l'**identifiant BAG**, les coordonnées GPS et les coordonnées nationales RD : c'est une jointure directe vers les bâtiments. La conformité du jeu anonymisé à l'annexe « sociétés » du règlement 2023/138 n'a pas été vérifiée.

#### Jeu ouvert KvK « basis bedrijfsgegevens » (`nl-kvk-hvd`)
- **Producteur** : Kamer van Koophandel (KvK).
- **Couverture** : BV et NV néerlandaises.
- **Contenu utile** : `datumAanvang`, `actief`, `insolventieCode`, `rechtsvormCode`, `postcodeRegio` (2 chiffres), `activiteiten` (`sbiCode`, `soortActiviteit`), `lidstaat`.
- **Entités alimentées** : Organisation (statistique seulement).
- **Géométrie** : aucune.
- **Clés de jointure** : aucune exploitable dans le fichier (numéro KvK absent). L'API attend un numéro KvK en entrée.
- **Mise à jour** : non vérifiée. Fiche data.overheid modifiée le 17/02/2025.
- **Accès et format** : CSV en masse (kvk.nl) ; API JSON limitée à 1 requête par minute et par adresse IP.
- **Licence** : CC BY 4.0, avec interdiction de réidentification.
- **Limites connues** : inutilisable pour cibler une société.
- **Priorité** : P2.
- **Références** :
  - https://developers.kvk.nl/documentation/open-dataset-basis-bedrijfsgegevens-api
  - https://data.overheid.nl/dataset/kvk-handelsregister-open-dataset-basis-bedrijfsgegevens
- **Confiance** : élevée.

#### API KvK : profil de base et profil d'établissement (`nl-kvk-api`)
- **Producteur** : KvK.
- **Couverture** : toutes les entités inscrites.
- **Contenu utile** : raison sociale, numéro KvK (8 chiffres), forme juridique, codes d'activité SBI, établissements. Pour chaque établissement, `geoData` : identifiant BAG, GPS et coordonnées RD.
- **Entités alimentées** : Organisation, Établissement, lien vers Adresse et Bâtiment.
- **Géométrie** : points.
- **Clés de jointure** : numéro KvK, numéro d'établissement (12 chiffres (nr)), identifiants BAG.
- **Mise à jour** : temps réel.
- **Accès et format** : API REST avec clé.
- **Licence** : contrat KvK payant.
- **Limites connues** : coût et plafond (300 000 requêtes par mois) ; pas d'export en masse gratuit.
- **Priorité** : P0 (Organisation).
- **Références** :
  - https://developers.kvk.nl/pricing
  - https://developers.kvk.nl/documentation/vestigingsprofiel-api
- **Confiance** : élevée.

### 3.5 Adresses

La BAG (voir `nl-bag`) est la référence. Elle est ouverte et nationale ; les adresses (`nummeraanduiding`) sont liées aux locaux et aux bâtiments. **✅ P0.**

### 3.6 Réseau électrique et capacité d'accueil

- **Gestionnaires** : TenneT pour le transport ; Liander, Stedin, Enexis, Westland Infra, Coteq et Rendo pour la distribution (nr).
- **Carte nationale** : la **Capaciteitskaart** de Netbeheer Nederland présente la capacité disponible en soutirage et en injection, en quatre classes (de « disponible sans file d'attente » à « pénurie avec file d'attente »). Elle comporte une vue nationale, une couche TenneT haute tension et une couche des gestionnaires régionaux, avec recherche par code postal.
- **Export et modèle** : l'export des données existe depuis 2023. Le modèle d'information v2.1 (LinkML, schéma JSON) est en partie inspiré du modèle britannique des cartes LTDS.
- **Licences** : celle de l'export n'a pas été vérifiée. Un jeu de Liander sur la rareté de capacité est sous CC BY 4.0.

#### Capaciteitskaart, Netbeheer Nederland (`nl-capaciteitskaart`)
- **Producteur** : Netbeheer Nederland (association des gestionnaires), TenneT et gestionnaires régionaux.
- **Couverture** : Pays-Bas.
- **Contenu utile** : classe de capacité par zone (injection et soutirage), file d'attente, renforcements prévus avec date de mise en service et niveau de tension du goulot.
- **Entités alimentées** : Capacité réseau, Poste électrique (zones de desserte).
- **Géométrie** : zones de desserte (`EnergyArea`) et zones de code postal (`PostcodeArea`) dans le modèle.
- **Clés de jointure** : codes postaux ; identifiants de zone du modèle.
- **Mise à jour** : capacité au moins **trimestrielle**, file d'attente **mensuelle** (Solar Magazine, source secondaire, 12/11/2024).
- **Accès et format** : visualiseur web, export des données. Modèle publié en JSON Schema.
- **Licence** : export non vérifié. Licence Apache 2.0 pour le site du modèle d'information.
- **Limites connues** : granularité par zone plutôt que par poste (à confirmer) ; pas de « capacité en MW » garantie.
- **Priorité** : P0.
- **Références** :
  - https://capaciteitskaart.netbeheernederland.nl/
  - https://modellen.netbeheernederland.nl/capaciteitskaart/2.1/index.html
  - https://data.overheid.nl/en/dataset/transportschaarste-beschikbare-capaciteit-elektriciteitsnet
  - Source secondaire : https://solarmagazine.nl/nieuws-zonne-energie/i39001/landelijke-capaciteitskaart-stroomnet-uitgebreid-met-situatie-hoogspanningsnet
- **Confiance** : moyenne.

**Postes et lignes** : les jeux ouverts des gestionnaires (postes MT, câbles) n'ont pas été vérifiés. Recours à OSM (non vérifié).

### 3.7 Installations photovoltaïques existantes

Aucun registre public par installation n'a été identifié. Le CBS publie des **agrégats** par région, entre entreprises et logements, et par classe de puissance (table StatLine 85005NED, chiffres 2025 provisoires ajoutés le 09/03/2026).

**Conséquence** : le critère « sans panneaux » doit reposer sur la **détection par imagerie**. Les orthophotos à 8 cm sont ouvertes (voir 3.8).

#### CBS 85005NED, électricité solaire (`nl-cbs-zon`)
- **Producteur** : CBS (office statistique).
- **Couverture** : Pays-Bas, par région (communes, provinces).
- **Contenu utile** : nombre d'installations, puissance des panneaux (kWc), puissance des onduleurs et production, par secteur (entreprises ou logements) et par classe de puissance.
- **Entités alimentées** : Installation de production (agrégée), Unité administrative.
- **Géométrie** : aucune (codes de régions).
- **Clés de jointure** : codes de régions CBS.
- **Mise à jour** : annuelle, avec révisions (2024 révisé de 4,3 à 3,3 GWc).
- **Accès et format** : StatLine, OData.
- **Licence** : non vérifiée.
- **Limites connues** : pas de localisation des installations.
- **Priorité** : P2.
- **Références** :
  - https://www.cbs.nl/nl-nl/cijfers/detail/85005NED
  - https://www.cbs.nl/nl-nl/nieuws/2025/32/grootste-deel-zonnepanelen-ligt-bij-bedrijven
- **Confiance** : élevée.

### 3.8 Imagerie aérienne et LiDAR

#### Beeldmateriaal Nederland et AHN (`nl-luchtfoto-ahn`)
- **Producteur** : Beeldmateriaal Nederland (orthophotos, diffusion PDOK et Kadaster) ; Rijkswaterstaat et les wateringues (AHN).
- **Couverture** : Pays-Bas.
- **Contenu utile** :
  - orthophotos annuelles RVB et infrarouge à 25 cm et à 8 cm (5 cm sur certaines zones). Un jeu « Luchtfoto Beeldmateriaal 2026 5cm-8cm RGB » est référencé sur data.overheid (fiche inaccessible le 01/12/2026). L'imagerie haute résolution est « librement accessible » depuis le 12/06/2025 ;
  - AHN : nuages de points LiDAR, modèles de terrain et de surface. AHN4 sous CC0 ; première tranche de l'**AHN6** (nord-est) disponible depuis le 13/10/2025.
- **Entités alimentées** : Imagerie, Altimétrie, Toiture (détection de panneaux), Ensoleillement (ombrages).
- **Géométrie** : rasters, nuages de points.
- **Clés de jointure** : spatiales.
- **Mise à jour** : orthophotos annuelles ; AHN par cycles pluriannuels.
- **Accès et format** : WMS/WMTS, téléchargements (GeoTIFF, LAZ).
- **Licence** : orthophotos sous CC BY 4.0 selon data.overheid. AHN : CC0 pour l'AHN4 ; licence de l'AHN5 et de l'AHN6 non vérifiée (CC BY selon des miroirs tiers).
- **Limites connues** : la licence exacte de la très haute résolution est à confirmer par millésime.
- **Priorité** : P0 pour la détection des panneaux ; P1 pour le LiDAR.
- **Références** :
  - https://www.ahn.nl/
  - https://data.overheid.nl/en/dataset/58529-luchtfoto-beeldmateriaal-2025-5cm---7-5cm-infrarood-open-data
- **Confiance** : moyenne.

### 3.9 Urbanisme, contraintes et zones protégées

- **Natura 2000** : 162 zones, dont 4 en mer du Nord. WMS, WFS, API OGC et téléchargement ATOM sur PDOK ; dernière modification de limite le 01/12/2025. Licence non affichée. https://www.pdok.nl/introductie/-/article/natura-2000
- **Plans d'aménagement (omgevingsplannen)** : publiés via le système numérique de la loi sur l'environnement (DSO, avec l'Omgevingsloket et « Regels op de kaart »). La date d'entrée en vigueur de la loi (01/01/2024), les API publiques et le sort des anciens plans de zonage sur ruimtelijkeplannen.nl sont **non vérifiés**.
- **Monuments** : non vérifié.
- **Priorité** : P1. **Confiance** : faible à moyenne.

### 3.10 Obligations solaires

D'après RVO (pages vérifiées le 20/04/2026 et le 23/10/2026) :
- la directive EPBD IV est introduite « pas à pas à partir du printemps 2026 ». Elle crée des obligations solaires pour les bâtiments neufs, les grands bâtiments publics existants et les grands bâtiments utilitaires rénovés avec permis. **Seuils néerlandais non publiés par RVO** ; seuils européens au § 1 ;
- l'**obligation d'économies d'énergie** impose le solaire (mesures reconnues GH1 et FK1) seulement si le toit dépasse 2 000 m², peut accueillir 300 kW, et si l'entreprise applique la liste des mesures reconnues (seuils : 50 000 kWh ou 25 000 m³ de gaz par an) ;
- **aucune obligation pour les parkings** n'a été trouvée.

Références :
- https://www.rvo.nl/onderwerpen/zonne-energie/wetgeving
- https://www.rvo.nl/onderwerpen/zonne-energie/gebouwen

### 3.11 Organisation territoriale et effort d'ingestion

- 12 provinces et environ 340 communes (nr). Les **registres de base sont nationaux** (BRK, BAG, BGT, AHN, orthophotos) et servis de façon homogène par PDOK : **un connecteur par thème**.
- **Réseau** : une seule carte nationale.
- **Restent fragmentés** : les plans d'aménagement communaux (DSO) et, éventuellement, les jeux ouverts propres à chaque gestionnaire de réseau.
- **Effort** : faible.

### 3.12 Verdict Pays-Bas

- **Facilité d'ingestion : 4/5.**
- **Principaux manques pour la requête de référence** :
  1. Propriétaire : public mais payant à l'unité (3,70 €), donc à réserver à la qualification finale.
  2. Société : noms et numéros disponibles seulement par l'API payante (0,02 € par requête, 300 000 par mois).
  3. Pas de registre des installations PV : détection par imagerie obligatoire.
  4. Licence de l'export de la carte des capacités non vérifiée.
  5. Congestion : le critère « poste avec capacité » éliminera une grande partie du territoire.
- **Dynamique du marché** :
  - **29,4 GWc** installés fin 2025, mais seulement **+1,4 GWc en 2025**, contre 3,3 GWc en 2024 et 5,2 GWc en 2023. RVO prévoit environ 1,3 GWc par an de 2026 à 2028 ([RVO](https://www.rvo.nl/nieuws/minder-groei-zonne-energie-2025)) ;
  - fin 2024, environ **59 % de la puissance** (16,9 GWc) était installée chez des entreprises, et 70 % des ajouts 2024 leur revenaient ([CBS, 05/08/2025](https://www.cbs.nl/nl-nl/nieuws/2025/32/grootste-deel-zonnepanelen-ligt-bij-bedrijven) ; le chiffre des ajouts 2024 a depuis été révisé de 4,3 à 3,3 GWc) ;
  - les freins cités par RVO : **congestion du réseau**, fin du compteur net (« saldering ») au 01/01/2027, **581 heures de prix négatifs** en 2025 ;
  - le marché des grandes toitures commerciales ralentit, alors même que les données y sont les meilleures.

---

## 4. Belgique

**En bref** : le cadastre (SPF Finances), le registre des entreprises (BCE/KBO) et les adresses (BeST) sont **fédéraux et ouverts**. Les bâtiments, l'imagerie, l'urbanisme et la distribution d'électricité sont **régionaux** (Flandre, Wallonie, Bruxelles), avec des licences inégales. Le propriétaire n'est pas ouvert. La Flandre impose le PV aux gros consommateurs d'électricité et publie ses installations PV.

### 4.1 Parcelles cadastrales

#### Parcelles cadastrales, situation mensuelle, SPF Finances (`be-capa`)
- **Producteur** : SPF Finances, Administration générale de la documentation patrimoniale (AGDP), base CadGIS.
- **Couverture** : Belgique entière ; extraction par Région.
- **Contenu utile** : classe `Bpn_CaPa` avec `CaPaKey`, `Type` (`PR` domaine privé, `PP` domaine public), `CaSeKey` (section), `FiscSitId` (situation fiscale au 1er janvier), `UpdDate`, `Shape_area` (surface graphique en m²), plus la table `Tbl_FiscSit`. Autres produits du même portail : plan complet (situation au 1er janvier), occupation du sol.
- **Entités alimentées** : Parcelle, Unité administrative (division et section cadastrales).
- **Géométrie** : polygones, Lambert 72 (EPSG:31370) et Lambert 2008 (EPSG:3812).
- **Clés de jointure** : `CaPaKey` sur **17 caractères**, format `11111A2222/33B444` : code de division (codification de Statbel), section, radical, bis, exposants. Exemple : `11111A0001/00_000`.
- **Mise à jour** : **mensuelle**. Spécification v34.0, référence 04/08/2025.
- **Accès et format** : shapefiles compressés en téléchargement libre. Métadonnées : https://www.geo.be/catalog/details/1d797df0-c988-11ed-abc3-0050569393d1
- **Licence** : licence open data du plan cadastral du SPF Finances : gratuite, mondiale, non exclusive, avec mention du SPF Finances comme auteur. Texte consulté sur une copie de 2018 ; version en vigueur non vérifiée.
- **Limites connues** : surface graphique et non juridique ; aucune donnée de propriété.
- **Priorité** : P0.
- **Références** :
  - https://opendata.fin.belgium.be/download/TechnicalSpecifications/CadastralParcelsMonthlySituation_20250804_TechSpec_FR.pdf
  - https://wiki.openstreetmap.org/w/images/b/b7/BE_Cadastre_opendata_Licence_plan_FR.pdf (copie de la licence)
- **Confiance** : élevée pour le contenu ; moyenne pour la licence.

### 4.2 Bâtiments officiels

| Région | Source | Statut |
|---|---|---|
| Flandre | GRB (`Gbg` = bâtiment au sol, avec `OIDN`, `TYPE`, `LENGTE`), 3D GRB LOD1 (hauteur tirée des modèles DHMV I/II), registre des bâtiments et adresses (API `api.basisregistraties.vlaanderen.be/v2`, `functie` souvent « nietGekend ») | Ouvert (licence gratuite open data Vlaanderen v1.02) |
| Wallonie | PICC (bâtiments 3D, « nature des bâtiments » issue du LiDAR 2021-2022) | Gratuit au téléchargement, sous **conditions d'utilisation du SPW** par jeu (type C, juillet 2024) ; pas de CC BY confirmé |
| Bruxelles | UrbIS (« Parcels and buildings », « 3D buildings ») | Ouvert ; licence par produit (la classe parcelles relève de la licence du SPF Finances) |

#### GRB et 3D GRB, Flandre (`be-grb`)
- **Producteur** : Digitaal Vlaanderen.
- **Couverture** : Flandre.
- **Contenu utile** : `Gbg` (bâtiment au sol) avec `OIDN` (identifiant à 15 chiffres), `TYPE` (bâtiment principal, annexe…), `LENGTE`, date de version. 3D GRB en LOD1 (hauteur par bâtiment).
- **Entités alimentées** : Bâtiment, Toiture (approchée), Altimétrie.
- **Géométrie** : polygones ; blocs 3D.
- **Clés de jointure** : `OIDN` ; lien au registre des bâtiments via identifiants (à confirmer).
- **Mise à jour** : continue (date non vérifiée).
- **Accès et format** : GRBgis (téléchargement), WMS/WFS.
- **Licence** : licence gratuite open data Vlaanderen v1.02. Mention : « Bron: Grootschalig Referentie Bestand Vlaanderen, Digitaal Vlaanderen ».
- **Limites connues** : usage du bâtiment peu renseigné ; LOD1 sans forme de toit.
- **Priorité** : P0.
- **Références** :
  - https://www.vlaanderen.be/digitaal-vlaanderen/onze-diensten-en-platformen/basiskaart-vlaanderen-grb/grb-downloaden-bestellen
  - https://www.vlaanderen.be/digitaal-vlaanderen/onze-diensten-en-platformen/basiskaart-vlaanderen-grb/objectenhandboek-basiskaart-vlaanderen-grb/gebouw-aan-de-grond-gbg
  - https://www.vlaanderen.be/digitaal-vlaanderen/onze-diensten-en-platformen/basiskaart-vlaanderen-grb/3d-grb
  - https://www.vlaanderen.be/datavindplaats/catalogus/wfs-gebouwenregister
- **Confiance** : élevée.

#### PICC, Wallonie (`be-picc`)
- **Producteur** : Service public de Wallonie (SPW), Géoportail de la Wallonie.
- **Couverture** : Wallonie.
- **Contenu utile** : bâtiments (dont la « nature des bâtiments »), voirie, altimétrie ; carte de l'« âge du PICC » ; détection par IA des bâtiments manquants (présentation du 16/12/2025).
- **Entités alimentées** : Bâtiment, Altimétrie, Occupation du sol.
- **Géométrie** : 3D (vecteur).
- **Clés de jointure** : identifiants PICC (non vérifiés) ; lien ICAR pour les bâtiments et adresses (volet « B » annoncé).
- **Mise à jour** : production modernisée en continu (rythme non vérifié).
- **Accès et format** : téléchargement et services sur le Géoportail.
- **Licence** : conditions SPW propres à chaque jeu (type B ou C). Pas de licence Creative Commons vérifiée.
- **Limites connues** : licence propriétaire à valider avant revente ; mises à jour hétérogènes.
- **Priorité** : P0 en Wallonie.
- **Références** :
  - https://geoportail.wallonie.be/PICC
  - https://geoportail.wallonie.be/files/PDF/PICC/picc20251216/4%20-%20Actualit%c3%a9s.pdf
  - https://geoportail.wallonie.be/files/PDF/Conditions%20d'utilisation%20Type%20C.pdf
- **Confiance** : moyenne.

#### UrbIS, Bruxelles (`be-urbis`)
- **Producteur** : paradigm.brussels (UrbIS).
- **Couverture** : Région de Bruxelles-Capitale.
- **Contenu utile** : parcelles et bâtiments, bâtiments 3D, adresses.
- **Entités alimentées** : Bâtiment, Parcelle, Adresse.
- **Géométrie** : polygones et 3D.
- **Clés de jointure** : identifiants UrbIS ; `CaPaKey` pour les parcelles.
- **Mise à jour** : spécification « Buildings » du 01/05/2024, d'après un extrait de recherche (le PDF renvoyait une erreur 404 le 01/12/2026). Rythme non vérifié.
- **Accès et format** : fichiers compressés et WFS (datastore).
- **Licence** : open data ; licence par produit (CC0 ou CC BY selon les fiches ; parcelles sous licence SPF Finances).
- **Limites connues** : licences hétérogènes d'une fiche à l'autre.
- **Priorité** : P0 à Bruxelles.
- **Références** :
  - https://be.brussels/fr/propos-de-la-region/les-donnees-urbis
- **Confiance** : moyenne.

### 4.3 Lien parcelle ↔ société propriétaire

**Non ouvert.** Les données de propriété d'un tiers s'obtiennent **parcelle par parcelle**, avec un formulaire motivé (formulaire 434 : acte, succession, voisinage, urbanisme…). Le prix est de 20 € sur papier ou 5 € via MyMinfin par parcelle. L'accès en masse via MyMinfin suppose un **accord de collaboration ou un protocole** avec le SPF Finances (géomètres, notaires). Source : page du SPF Finances, lue via un extrait de moteur de recherche (la page renvoie un captcha) → **confiance moyenne**. Rien n'indique que la prospection commerciale soit un motif recevable (non vérifié).

**Alternative** : identifier l'**occupant** via les unités d'établissement de la BCE (adresse) et la Flandre (consommation par secteur NACE, Fluvius), sans le propriétaire.

#### Extraits cadastraux, données du propriétaire (`be-proprietaire`)
- **Producteur** : SPF Finances (AGDP).
- **Couverture** : Belgique.
- **Contenu utile** : identité du ou des titulaires de droits réels.
- **Entités alimentées** : lien Organisation ↔ Parcelle.
- **Géométrie** : aucune.
- **Clés de jointure** : `CaPaKey`.
- **Mise à jour** : continue.
- **Accès et format** : formulaire 434 ou MyMinfin ; masse sur protocole.
- **Licence** : payant, usage lié au motif.
- **Limites connues** : non massifiable pour un acteur privé.
- **Priorité** : P0 (manque).
- **Références** : https://fin.belgium.be/fr/particuliers/habitation/donnees-cadastrales
- **Confiance** : moyenne.

### 4.4 Registre des entreprises

#### BCE/KBO Open Data (`be-kbo`)
- **Producteur** : SPF Economie, Banque-Carrefour des Entreprises.
- **Couverture** : toutes les entités **actives** inscrites.
- **Contenu utile** : tables `enterprise` (`EnterpriseNumber`, `JuridicalForm`, `StartDate`…), `establishment` (`EstablishmentNumber`, `EnterpriseNumber`), `address` (`TypeOfAddress`, `Zipcode`, `MunicipalityFR`/`NL`, `StreetFR`/`NL`, `HouseNumber`…), `activity` (`NaceVersion`, `NaceCode`, `Classification`), `denomination`, `contact`, `code`. Noms des champs d'après un schéma tiers, à confirmer sur le guide officiel.
- **Entités alimentées** : Organisation, Établissement, Adresse (texte).
- **Géométrie** : aucune (à géocoder via BeST).
- **Clés de jointure** : numéro d'entreprise (10 chiffres, format `0xxx.xxx.xxx`) ; numéro d'unité d'établissement.
- **Mise à jour** : fichier complet **mensuel**, publié le lundi qui suit le premier dimanche du mois, plus un fichier de mises à jour.
- **Accès et format** : CSV en téléchargement après inscription gratuite ; SFTP sur demande.
- **Licence** : licence open data de la BCE (nom exact et clauses non vérifiés). La réutilisation des données personnelles à des fins de **marketing direct serait interdite** (source secondaire, non vérifié).
- **Limites connues** : entités actives seulement ; pas de coordonnées ; personnes physiques (entreprises individuelles) à traiter selon le RGPD.
- **Priorité** : P0.
- **Références** :
  - https://kbopub.economie.fgov.be/kbo-open-data
  - Schéma tiers : https://github.com/aerodynamica/KBOdatabase
- **Confiance** : moyenne.

Le statut de la BCE au regard du règlement 2023/138 n'a pas été vérifié.

### 4.5 Adresses

#### BeST Address (`be-best`)
- **Producteur** : registres régionaux (Flandre, Wallonie, Bruxelles), agrégés par le SPF BOSA.
- **Couverture** : Belgique. Source authentique en vertu d'un accord de coopération entre l'État fédéral et les Régions.
- **Contenu utile** : adresses, rues et communes, avec position.
- **Entités alimentées** : Adresse.
- **Géométrie** : points.
- **Clés de jointure** : identifiants BeST (préfixés par Région) ; code postal ; code INS de la commune.
- **Mise à jour** : quotidienne à Bruxelles (fichiers de changements). Ailleurs non vérifié.
- **Accès et format** : fichiers XML publics et API (BOSA).
- **Licence** : régionales (Flandre : licence de réutilisation gratuite ; Bruxelles : CC0 selon Geobru ; Wallonie non vérifiée). Mention de la source requise.
- **Limites connues** : licences différentes selon la Région ; la version consolidée de Statbel ne suit pas les spécifications BeST.
- **Priorité** : P0.
- **Références** :
  - https://transportdata.be/dataset/address-points-belgium-best-address
  - https://urbisdownload.datastore.brussels/BeSt/TechSpec/BeStAddress_TechSpec_EN20240601.pdf
- **Confiance** : moyenne.

### 4.6 Réseau électrique et capacité d'accueil

- **Gestionnaires** : Elia pour le transport ; Fluvius en Flandre ; ORES, RESA, AIEG, AIESH et REW en Wallonie ; Sibelga à Bruxelles (nr).
- **Elia** : cartes de capacité d'accueil (capacité réservée et attribuée, capacité restante non cumulative), situation fin février 2026, avec export de toutes les valeurs par site, année, profil et niveau de flexibilité. Le site renvoie une erreur 403 aux requêtes automatisées : ces informations viennent d'un extrait de moteur de recherche (confiance moyenne).
- **Fluvius** : « Capaciteitswijzer », carte de la capacité disponible en soutirage et en production sur le réseau moyenne tension (30, 15, 10 et 6 kV), en open data avec API. Photographie de l'état actuel du réseau, hors projets réservés.
- **Wallonie et Bruxelles** : cartes d'ORES, RESA et Sibelga non vérifiées.

#### Cartes de capacité d'Elia et de Fluvius (`be-capacite`)
- **Producteur** : Elia (réseau de transport) ; Fluvius (distribution en Flandre).
- **Couverture** : Belgique pour Elia ; Flandre pour Fluvius.
- **Contenu utile** : capacité disponible par poste (Elia) ; capacité en moyenne tension par zone desservie par un poste (Fluvius).
- **Entités alimentées** : Capacité réseau, Poste électrique.
- **Géométrie** : points de postes (Elia) ; zones ou parcelles (carte Fluvius « map_perceel »).
- **Clés de jointure** : noms et codes de postes (non vérifiés).
- **Mise à jour** : Elia, situation fin février 2026 (rythme non vérifié). Fluvius, mensuelle selon une source secondaire.
- **Accès et format** : export (Elia) ; open data et API (Fluvius).
- **Licence** : Elia non vérifiée. Fluvius : « Open data license - FLUVIUS ».
- **Limites connues** : la carte Fluvius surestime la capacité, car elle ignore les réservations. La Wallonie et Bruxelles manquent.
- **Priorité** : P0.
- **Références** :
  - https://www.elia.be/en/customers/connection/grid-hosting-capacity
  - https://opendata.fluvius.be/pages/map_perceel/
  - Source secondaire : https://www.tsodsoplatform.eu/capacitypedia/belgium/fluvius
- **Confiance** : moyenne.

### 4.7 Installations photovoltaïques existantes

#### Production décentralisée raccordée au réseau Fluvius (`be-fluvius-pv`)
- **Producteur** : Fluvius.
- **Couverture** : Flandre (réseau Fluvius).
- **Contenu utile** : jeu `1_20`, 1 133 302 enregistrements, date de référence 31/10/2026, avec `jaartal_in_dienstname` (année de mise en service), `type` (par exemple « Photovoltaic - Photovoltaic »), `postcode`, `geinstalleerd_productievermogen_kva`, `spanningsniveau_net` (basse ou moyenne tension). Jeu `1_33` : nombre et puissance par commune et par technologie. En octobre 2026 : **1 131 089 installations solaires, 8 000 750 kVA**.
- **Entités alimentées** : Installation de production (au code postal).
- **Géométrie** : aucune (code postal ou commune).
- **Clés de jointure** : code postal, commune.
- **Mise à jour** : mensuelle (jeux modifiés le 01/12/2026).
- **Accès et format** : API Opendatasoft, CSV/JSON.
- **Licence** : « Open data license - FLUVIUS » (clauses non lues).
- **Limites connues** : **ni adresse ni coordonnées**, donc la détection par imagerie reste nécessaire. Ce n'est pas une photographie des seules installations actives. La Wallonie et Bruxelles ne sont pas couvertes (sources non vérifiées).
- **Priorité** : P1. Utile pour estimer la saturation par code postal et l'activité en moyenne tension.
- **Références** :
  - https://opendata.fluvius.be/explore/dataset/1_20-lijst-van-decentrale-productie-installaties-gekoppeld-aan-het-distributiene/
  - https://opendata.fluvius.be/explore/dataset/1_33-lp-open-data-fluvius/
- **Confiance** : élevée (API interrogée le 01/12/2026).

### 4.8 Imagerie aérienne et LiDAR

- **Flandre** : orthophotos « middenschalig » d'hiver **annuelles** et d'été **tous les trois ans**, gratuites en open data, avec la mention « Bron: Luchtopnamen Vlaanderen, Digitaal Vlaanderen ». Modèle numérique de hauteur : DHMV I (2001-2004), **DHMV II (2013-2015)**, DHMV III en cours. Licence du DHMV non affichée sur la page.
- **Wallonie** : LiDAR 2021-2022 (utilisé pour le PICC) ; orthophotos 2024 (couverture incomplète) et 2025, sous conditions du SPW.
- **Bruxelles** : orthophotos et 3D UrbIS (non vérifiés en détail).

Références :
- https://www.vlaanderen.be/digitaal-vlaanderen/onze-diensten-en-platformen/luchtopnamen
- https://www.vlaanderen.be/digitaal-vlaanderen/onze-diensten-en-platformen/digitaal-hoogtemodel-dhm
- https://geoportail.wallonie.be/files/PDF/PICC/picc20251216/4%20-%20Actualit%c3%a9s.pdf

**Priorité** : P1 (P0 pour la détection de panneaux). **Confiance** : moyenne.

**Ensoleillement** : la Flandre publie une « Zonnekaart » (potentiel solaire par toit) (https://www.vlaanderen.be/bouwen-wonen-en-energie/groene-energie/zonnekaart-is-uw-dak-geschikt-voor-zonneboiler-of-zonnepanelen) et la Wallonie une « cartographie solaire » (présentation PICC de décembre 2024). Leur statut open data n'a pas été vérifié.

### 4.9 Urbanisme, contraintes et zones protégées

Compétence régionale :
- Flandre : plans d'exécution spatiaux (RUP) et plan régional (gewestplan) ;
- Wallonie : plan de secteur ;
- Bruxelles : PRAS ;
- Natura 2000 et patrimoine dans chaque Région.

**Non vérifié** pendant cette recherche (budget épuisé). Priorité P1, confiance faible.

### 4.10 Obligations solaires

#### Obligation PV flamande (`be-pv-verplichting`)
- **Producteur** : Vlaams Energie- en Klimaatagentschap (VEKA).
- **Couverture** : Flandre.
- **Contenu utile** :
  - qui est visé : propriétaires, emphytéotes et superficiaires de bâtiments raccordés à un point EAN dont le **prélèvement sur le réseau dépasse 1 GWh par an** (compté depuis 2021). Seuil de 250 MWh pour les organismes publics, abaissé à 100 MWh à partir de 2030 ;
  - puissance exigée : **12,5, puis 18,75, puis 25 Wc par m² de toit horizontal** ;
  - échéances : pour un dépassement en 2021 ou 2022, 01/04/2026, puis 01/01/2030, puis 01/01/2035. Première étape au 01/01/2027 pour un dépassement en 2023, au 01/01/2028 pour 2024, au 01/01/2029 pour 2025 ;
  - lieux de pose admis : toitures, façades, ombrières de parking, terrain ;
  - pas d'obligation propre aux parkings ; amende en cas de manquement.
- **Entités alimentées** : Zone réglementaire, Bâtiment (critère), Organisation.
- **Géométrie** : aucune. La liste des sites visés n'est pas publique.
- **Clés de jointure** : point EAN (non public).
- **Mise à jour** : modification du décret publiée le 27/04/2026 ; arrêté ministériel du 01/04/2026.
- **Accès et format** : page réglementaire, manuel (avril 2026), calculateur (août 2026).
- **Licence** : sans objet.
- **Limites connues** : on peut approcher les sites visés avec les consommations par secteur NACE publiées par Fluvius, mais sans identifier les sites.
- **Priorité** : P1. Signal fort pour cibler les grands sites flamands.
- **Références** :
  - https://www.vlaanderen.be/bouwen-wonen-en-energie/groene-energie/zonnepanelen/pv-verplichting
  - Base légale citée : décret sur l'énergie, art. 7.7.3 ; arrêté sur l'énergie, art. 6.7.1 à 6.7.10/1 ; arrêtés ministériels du 08/05/2023 et du 01/04/2026.
- **Confiance** : élevée.

Wallonie et Bruxelles : obligations éventuelles **non vérifiées**. La transposition de l'EPBD par les trois Régions n'a pas été vérifiée.

### 4.11 Organisation territoriale et effort d'ingestion

- **Fédéral, une source** : cadastre, BCE, BeST, Elia.
- **Régional, trois sources** : bâtiments, imagerie, LiDAR, urbanisme, distribution d'électricité. Les licences diffèrent : licence gratuite flamande, conditions SPW en Wallonie, UrbIS à Bruxelles.
- **Langues** : NL et FR.
- **Réseau** : un gestionnaire de transport et environ sept de distribution (nr).
- **Effort** : moyen, avec un point dur juridique en Wallonie (licence SPW à valider pour un usage commercial).

### 4.12 Verdict Belgique

- **Facilité d'ingestion : 3/5.**
- **Principaux manques pour la requête de référence** :
  1. Propriétaire inaccessible en masse.
  2. Installations PV sans adresse (Flandre) ou non vérifiées (Wallonie, Bruxelles).
  3. Capacité réseau limitée à Elia et Fluvius dans cette recherche.
  4. Licences wallonnes.
- **Dynamique du marché (Flandre, calcul Radianz sur le jeu Fluvius `1_20`)** :

| Année de mise en service | PV, toutes tensions | dont PV en moyenne tension (≈ grands sites) |
|---|---|---|
| 2023 | 177 827 installations, ≈ 1 236 MVA | 1 694 installations, ≈ 333 MVA |
| 2024 | 81 016 installations, ≈ 763 MVA | 1 634 installations, ≈ 338 MVA |
| 2025 | 60 435 installations, ≈ 631 MVA | 1 213 installations, ≈ 310 MVA |
| 2026 (janvier à octobre) | 42 652 installations, ≈ 419 MVA | 775 installations, ≈ 165 MVA |

Le résidentiel recule fortement depuis 2023. Les raccordements en moyenne tension, approximation des grandes toitures d'entreprises et des parcs, restent d'environ 300 MVA par an jusqu'en 2025. L'obligation flamande (première échéance au 01/04/2026) devrait soutenir ce segment. Le total belge n'a pas été vérifié.

---

## 5. Royaume-Uni

**En bref** : c'est le seul pays où un **lien ouvert et massif entre biens immobiliers et sociétés** existe (CCOD et OCOD du HM Land Registry). Le registre des sociétés, les cartes de capacité imposées par le régulateur et les données d'urbanisme (Angleterre) sont excellents. En revanche, les bâtiments (attributs), les adresses et l'imagerie aérienne sont payants ou réservés au secteur public. Le droit est fragmenté entre l'Angleterre et le Pays de Galles, l'Écosse et l'Irlande du Nord. Le règlement européen sur les données de forte valeur ne s'applique pas.

### 5.1 Parcelles cadastrales

#### INSPIRE Index Polygons, HM Land Registry (`uk-inspire`)
- **Producteur** : HM Land Registry (HMLR).
- **Couverture** : Angleterre et Pays de Galles, **biens enregistrés en pleine propriété (freehold) seulement**. Écosse (Registers of Scotland) et Irlande du Nord : non ouverts (non vérifié).
- **Contenu utile** : polygone de l'emprise du titre et « Land Registry-INSPIRE ID ». Le **numéro de titre n'est pas indiqué** comme fourni.
- **Entités alimentées** : Parcelle (titre de propriété).
- **Géométrie** : polygones (GML).
- **Clés de jointure** : INSPIRE ID. La correspondance avec le numéro de titre n'est pas publiée en open data (la vente d'un jeu « National Polygon Service » avec les numéros de titre n'a pas été vérifiée).
- **Mise à jour** : mensuelle.
- **Accès et format** : téléchargement GML par autorité locale via le service « Use land and property data », qui bloque les requêtes automatisées (403).
- **Licence** : conditions d'utilisation propres au HMLR (contenu non relu ; une clarification de l'Ordnance Survey date de 2017).
- **Limites connues** : pas de baux (leasehold) ; une parcelle = un titre ; pas d'identifiant de titre.
- **Priorité** : P0.
- **Références** :
  - https://www.gov.uk/guidance/inspire-index-polygons-spatial-data
  - https://use-land-property-data.service.gov.uk/datasets/inspire
- **Confiance** : moyenne.

### 5.2 Bâtiments officiels

- **OS OpenMap - Local** : gratuit, échelle 1:10 000, Shape/GeoPackage/GML, mise à jour **semestrielle**. Fond de plan avec bâtiments ; la couche d'emprises et ses attributs n'ont pas été vérifiés sur la page produit. Les attributs riches (hauteur, usage) sont dans OS NGD, payant ou réservé au secteur public (nr).
- **Liste VOA des locaux non résidentiels (business rates)** : listes 2026, 2023, 2017 et 2010 ; état complet tous les deux mois et changements chaque semaine. Fichiers CSV délimités par « * », plus de 2 millions de lignes. **Licence VOA restreinte** (pas l'OGL), acceptée par un clic « I Agree » ; transmission à un tiers seulement si celui-ci accepte les mêmes conditions. Adresse, description de l'usage et valeur locative sont attendues ; noms des champs non vérifiés (spécification technique à part).

#### Liste VOA des locaux non résidentiels (`uk-voa`)
- **Producteur** : Valuation Office Agency.
- **Couverture** : Angleterre et Pays de Galles (nr).
- **Contenu utile** : entrées de la liste et résumés d'évaluation (usage, surfaces, valeur locative). Champs non vérifiés.
- **Entités alimentées** : Établissement, Bâtiment (usage, surfaces), Adresse.
- **Géométrie** : aucune (adresse à géocoder).
- **Clés de jointure** : identifiant VOA (UARN, nr) ; adresse et code postal.
- **Mise à jour** : état complet tous les deux mois ; changements hebdomadaires (fichiers de la semaine décalés au 03/12/2026).
- **Accès et format** : ZIP de CSV.
- **Licence** : licence VOA restreinte.
- **Limites connues** : pas de géométrie ; licence à valider pour une redistribution via MCP.
- **Priorité** : P1. Identifie les entrepôts, usines et bureaux, et leurs surfaces.
- **Références** : https://voaratinglists.blob.core.windows.net/html/rlidata.htm
- **Confiance** : moyenne.

#### OS OpenMap - Local et OS Open UPRN (`uk-os-open`)
- **Producteur** : Ordnance Survey.
- **Couverture** : Grande-Bretagne (UPRN). OpenMap - Local : couverture non indiquée sur la page.
- **Contenu utile** : fond cartographique 1:10 000 (bâtiments, emprises d'équipements, routes) ; **UPRN** (identifiant unique de bien) avec point, environ 40 millions de lieux adressables.
- **Entités alimentées** : Bâtiment (emprise), Adresse (point sans libellé), Point d'intérêt.
- **Géométrie** : polygones et points.
- **Clés de jointure** : **UPRN** (pivot national), identifiants OS.
- **Mise à jour** : OpenMap semestriel ; Open UPRN toutes les 6 semaines.
- **Accès et format** : SHP, GPKG, GML ; CSV et GPKG pour l'UPRN.
- **Licence** : « Free to use for everyone » (OGL probable, non vérifié sur la page).
- **Limites connues** : pas d'attributs d'usage ni de hauteur ; l'UPRN n'a pas de libellé d'adresse.
- **Priorité** : P0 (emprises et pivot UPRN).
- **Références** :
  - https://www.ordnancesurvey.co.uk/products/os-open-map-local
  - https://www.ordnancesurvey.co.uk/products/os-open-uprn
- **Confiance** : moyenne.

### 5.3 Lien parcelle ↔ société propriétaire

C'est le cas cité dans la mission, et c'est **le plus favorable des quatre pays**. Le jeu « UK companies that own property in England and Wales » (CCOD, anciennement Commercial and Corporate Ownership Data) liste les titres en pleine propriété ou en bail dont le propriétaire inscrit n'est **pas un particulier**. Le jeu OCOD couvre les sociétés étrangères. Accès gratuit avec un compte sur « Use land and property data ».

Les champs attendus sont le numéro de titre, le type de droit, l'adresse, le code postal, le prix payé, le nom du propriétaire, son **numéro de société** et sa catégorie (jusqu'à quatre propriétaires). Ils sont **non vérifiés** : la spécification est hébergée sur le service bloqué. La fréquence (mensuelle) et la licence exacte sont aussi **non vérifiées**.

**Jointure à la géométrie** : le numéro de titre ne figure pas dans les polygones INSPIRE. Il faut passer par l'adresse ou le code postal (géocodage, UPRN) puis par une jointure spatiale avec les polygones, ou acheter un produit avec les numéros de titre (non vérifié). L'Écosse et l'Irlande du Nord ne sont pas couvertes.

#### CCOD et OCOD (`uk-ccod`)
- **Producteur** : HM Land Registry.
- **Couverture** : Angleterre et Pays de Galles ; titres détenus par des personnes morales (CCOD) et par des sociétés étrangères (OCOD).
- **Contenu utile** : voir le texte ci-dessus (champs non vérifiés).
- **Entités alimentées** : lien Organisation ↔ Parcelle, Transaction (prix payé).
- **Géométrie** : aucune (adresse).
- **Clés de jointure** : numéro de titre ; **numéro Companies House** ; code postal.
- **Mise à jour** : non vérifiée (mensuelle attendue).
- **Accès et format** : CSV après connexion.
- **Licence** : non vérifiée (site inaccessible aux requêtes automatisées).
- **Limites connues** : lien aux polygones indirect ; Écosse et Irlande du Nord absentes ; le propriétaire n'est pas l'occupant.
- **Priorité** : P0.
- **Références** :
  - https://www.gov.uk/guidance/hm-land-registry-uk-companies-that-own-property-in-england-and-wales
  - https://use-land-property-data.service.gov.uk/datasets/ccod
- **Confiance** : moyenne.

### 5.4 Registre des entreprises

#### Companies House, Free Company Data Product (`uk-ch`)
- **Producteur** : Companies House.
- **Couverture** : sociétés en activité au Royaume-Uni.
- **Contenu utile** (en-tête vérifié) : `CompanyName`, `CompanyNumber`, `RegAddress.AddressLine1`, `RegAddress.PostTown`, `RegAddress.PostCode`, `CompanyCategory`, `CompanyStatus`, `IncorporationDate`, `Accounts.AccountCategory`, `SICCode.SicText_1` à `SicText_4`, `URI`, anciens noms, échéances.
- **Entités alimentées** : Organisation, Adresse (siège).
- **Géométrie** : aucune (code postal à géocoder).
- **Clés de jointure** : `CompanyNumber` (8 caractères, par exemple `09844354`), le même que dans le CCOD.
- **Mise à jour** : **mensuelle**, au plus tard 5 jours ouvrés après la fin du mois ; dernier fichier du 01/12/2026 (471 Mo compressés, ou 7 parties).
- **Accès et format** : ZIP de CSV ; API REST (nr).
- **Licence** : non nommée sur la page (« provided free of charge and will not be supported »). Licence exacte non vérifiée.
- **Limites connues** : siège social et non sites d'activité ; pas d'établissements.
- **Priorité** : P0.
- **Références** : https://download.companieshouse.gov.uk/en_output.html
- **Confiance** : élevée.

### 5.5 Adresses

- OS Open UPRN : coordonnées sans libellé (voir `uk-os-open`).
- Les adresses complètes (AddressBase, PAF) sont payantes (nr).
- En pratique, les jointures se font sur le **code postal** et l'**UPRN**. Le centroïde des codes postaux par OS Code-Point Open n'a pas été vérifié.
- Classement **⚠️, P0**.

### 5.6 Réseau électrique et capacité d'accueil

- **Gestionnaires** : NGESO/NESO pour l'exploitation du système ; NGET, SP Transmission et SSEN Transmission pour le transport ; UKPN, NGED, SSEN, SPEN, Northern Powergrid et ENWL pour la distribution ; NIE Networks en Irlande du Nord (nr).
- **Obligation réglementaire** : la direction d'**Ofgem sur les plans de développement à long terme (LTDS)**, publiée le 25/11/2024 et mise à jour le 26/11/2026, impose aux gestionnaires de distribution :
  - un modèle de réseau au format CIM ;
  - des **cartes de capacité (« Capacity Heatmaps ») publiées au 31 mai et au 30 novembre** de chaque année, selon un modèle d'information commun ;
  - une étape 3 (modèle de réseau complet) reportée à novembre 2028.
- **Exemple UKPN** : portail open data sous **CC BY 4.0** comprenant la carte LTDS (première publication lors du cycle de novembre 2026, mise à jour le 30/11/2026), les registres de capacité raccordée (« Embedded Capacity Register »), les tables LTDS, les zones desservies par les postes et des indicateurs de file d'attente.

#### Cartes de capacité LTDS, UK Power Networks (`uk-ltds-heatmap`)
- **Producteur** : UK Power Networks (même obligation pour les autres gestionnaires de distribution).
- **Couverture** : zones de licence UKPN (Londres, est et sud-est de l'Angleterre (nr)). Autres gestionnaires : même format, non vérifiés un par un.
- **Contenu utile** : `name`, `mrid`, `type` (point de raccordement au transport, poste source, poste primaire), `bsp`, `gsp`, `latitude`, `longitude`, `voltages`, `demandavailablecapacity`, `generationavailablecapacity`, `generationconstraint`, `generationconstraintlimitingfactor`, `reversepowerflowavailablecapacity`, devis et offres de raccordement (nombre et capacité), `geometry_wkt_epsg4326`.
- **Entités alimentées** : Poste électrique, Capacité réseau.
- **Géométrie** : points des postes et polygones des zones desservies.
- **Clés de jointure** : `mrid` (identifiant CIM), noms de postes.
- **Mise à jour** : **semestrielle** (31 mai et 30 novembre).
- **Accès et format** : API Opendatasoft, JSON ; **inscription et connexion requises**.
- **Licence** : CC BY 4.0.
- **Limites connues** : sept portails distincts (un par gestionnaire) ; la réforme des raccordements de 2025 modifie les files d'attente.
- **Priorité** : P0. Il répond directement au critère « poste avec capacité à moins de 5 km ».
- **Références** :
  - https://www.ofgem.gov.uk/decision/long-term-development-statement-direction
  - https://ukpowernetworks.opendatasoft.com/explore/dataset/ukpn-capacity-heatmap/
  - https://ukpowernetworks.opendatasoft.com/explore/dataset/ukpn-embedded-capacity-register-1-under-1mw/
- **Confiance** : élevée.

### 5.7 Installations photovoltaïques existantes

#### Renewable Energy Planning Database (`uk-repd`)
- **Producteur** : ministère de l'Énergie (DESNZ), géré par Barbour ABI.
- **Couverture** : Royaume-Uni, **projets de plus de 150 kW** (seuil de 1 MW avant 2021), à tous les stades : planification, construction, exploitation.
- **Contenu utile** : `Ref ID`, `Operator (or Applicant)`, `Site Name`, `Technology Type`, `Installed Capacity (MWelec)`, **`Mounting Type for Solar`** (Roof, Ground, Floating), `Development Status`, `Address`, `Post Code`, `X-coordinate`, `Y-coordinate`, `Planning Authority`, `Planning Application Reference`, dates des étapes, `Solar Site Area (sqm)`.
- **Entités alimentées** : Installation de production, Autorisation d'urbanisme, Organisation (exploitant, en texte).
- **Géométrie** : points (coordonnées britanniques X/Y).
- **Clés de jointure** : `Ref ID` ; référence de la demande de permis ; code postal.
- **Mise à jour** : **trimestrielle**. Édition d'octobre 2026, publiée le 13/11/2026.
- **Accès et format** : CSV (4,98 Mo) et XLSX.
- **Licence** : OGL (nr ; page gov.uk).
- **Limites connues** : les toitures de 150 kW ou moins sont absentes. Calcul Radianz sur l'édition d'octobre 2026 : 7 649 lignes solaires, dont **3 839 « Roof »** ; parmi elles, seulement **182 en service (≈ 196 MW)** et **3 031 « Awaiting Construction »** (projets autorisés non construits).
- **Priorité** : P0 pour exclure les toits équipés ou à exclure, et comme gisement de prospects (toitures autorisées non construites).
- **Références** : https://www.gov.uk/government/publications/renewable-energy-planning-database-monthly-extract
- **Confiance** : élevée.

**Statistiques** : la série « Solar photovoltaics deployment » (tableau ET 6.3, mise à jour le 26/11/2026) donne la puissance et le nombre d'installations par classe de taille et par région. Elle **exclut une partie des installations non subventionnées de moins de 150 kW**. Elle n'est pas localisée.

### 5.8 Imagerie aérienne et LiDAR

- **LiDAR, Angleterre** : programme national de l'Environment Agency. Résolution 1 m sur toute l'Angleterre, 302 blocs, campagnes de janvier 2017 à février 2023. Nuages de points LAZ, modèles de terrain et de surface (dont premier retour), GeoTIFF en tuiles de 5 km. **OGL**. Page mise à jour le 12/09/2025. https://www.data.gov.uk/dataset/f0db0249-f17b-4036-9e65-309148c97ce4/national-lidar-programme
- **Écosse et Pays de Galles** : portails LiDAR publics (Scottish Remote Sensing Portal, DataMapWales (nr)). Contenu non vérifié.
- **Orthophotos** : l'APGB (Bluesky), cycle de deux ans, est réservée aux membres et décrite comme « for government » (https://www.apgb.co.uk/). **Aucune orthophoto nationale ouverte et récente identifiée** : une couverture ouverte de l'Environment Agency (nr) n'a pas été vérifiée.
- **Conséquence** : pas d'imagerie ouverte pour vérifier l'absence de panneaux. Il faut une source commerciale ou satellitaire (non évaluée).
- **Priorité** : P0 pour l'imagerie (manque) ; P1 pour le LiDAR. **Confiance** : élevée pour le LiDAR, moyenne pour l'imagerie.

### 5.9 Urbanisme, contraintes et zones protégées

#### Planning Data, ministère du Logement (MHCLG) (`uk-planning-data`)
- **Producteur** : Ministry of Housing, Communities and Local Government (MHCLG), qui agrège autorités locales, Historic England, Natural England et l'Environment Agency.
- **Couverture** : **Angleterre** (service en bêta).
- **Contenu utile** : 224 jeux, dont `conservation-area` (10 710 entités), `listed-building` (382 391), `article-4-direction-area` (7 639), `flood-risk-zone` (780 636), `green-belt`, `site-of-special-scientific-interest`, `special-area-of-conservation`, `special-protection-area`, `ramsar`, `national-park`, `area-of-outstanding-natural-beauty`, `tree-preservation-zone`, `local-plan`, `brownfield-land`.
- **Entités alimentées** : Zone réglementaire, Autorisation d'urbanisme (partiellement).
- **Géométrie** : polygones et points.
- **Clés de jointure** : identifiants d'entité de la plateforme ; codes des autorités locales.
- **Mise à jour** : continue selon les jeux.
- **Accès et format** : API et téléchargement en masse.
- **Licence** : **OGL v3**, avec mention selon le jeu (Historic England, Crown copyright, OS open data).
- **Limites connues** : complétude variable selon les autorités locales ; Écosse, Pays de Galles et Irlande du Nord absents.
- **Priorité** : P1.
- **Références** :
  - https://www.planning.data.gov.uk/
  - https://www.planning.data.gov.uk/dataset.json
- **Confiance** : élevée.

### 5.10 Obligations solaires

Aucune obligation **en vigueur** pour les toitures ou parkings d'entreprises n'a été identifiée. La feuille de route solaire du DESNZ (juin 2025) prévoit :
- une **ambition de 45 à 47 GW en Grande-Bretagne en 2030**, avec 9 à 10 GW de toitures supplémentaires possibles ;
- un nouveau **droit de pose sans permis (« permitted development ») pour les ombrières** sur les parkings non résidentiels hors voirie en Angleterre ;
- un appel à contributions sur une **obligation d'ombrières pour les parkings extérieurs au-delà d'une certaine taille**, alors « en cours d'analyse » ;
- deux options pour le « Future Buildings Standard » qui conduiraient au solaire sur les bâtiments non résidentiels neufs, avec une réponse annoncée pour l'automne 2025. **Le résultat de cette réponse et du « Future Homes Standard » n'a pas été vérifié.**

Références :
- https://www.gov.uk/government/publications/solar-roadmap
- https://assets.publishing.service.gov.uk/media/685d6e483e6b7941f4e00afb/35.87_DESNZ_UK_Solar_Roadmap_final.pdf

### 5.11 Organisation territoriale et effort d'ingestion

- **Quatre nations aux régimes différents** :
  - foncier : HMLR pour l'Angleterre et le Pays de Galles ; Registers of Scotland ; LPS en Irlande du Nord (nr) ;
  - urbanisme : dévolu ; Planning Data ne couvre que l'Angleterre.
- **Réseau** : 6 groupes de distribution, 14 zones de licence (nr), plus l'Irlande du Nord sous un autre régulateur (nr). La carte LTDS a un format commun, mais il y a un portail par gestionnaire.
- **Effort** : moyen pour l'Angleterre et le Pays de Galles, élevé pour couvrir tout le Royaume-Uni. Licences hétérogènes (OGL, CC BY, VOA restreinte, conditions du HMLR).

### 5.12 Verdict Royaume-Uni

- **Facilité d'ingestion : 3/5.**
- **Principaux manques pour la requête de référence** :
  1. Pas d'imagerie aérienne ouverte, donc « sans panneaux » invérifiable en dessous de 150 kW.
  2. Attributs des bâtiments et adresses payants.
  3. Lien entre titre et polygone indirect.
  4. Écosse et Irlande du Nord peu couvertes.
- **Atouts** : CCOD (propriétaire = société avec numéro Companies House), cartes LTDS normalisées, REPD avec type de pose, Planning Data.
- **Dynamique du marché** :
  - **23,6 GW** installés fin octobre 2026 (2 189 000 installations, +1,9 GW sur un an). **+2,7 GW en 2025**, le plus fort ajout annuel depuis 2015. Le résidentiel pèse 31 % de la puissance ; le photovoltaïque au sol environ 59 % ([DESNZ ET 6.3](https://www.gov.uk/government/statistics/solar-photovoltaics-deployment)) ;
  - **classe 50 kW à 5 MW** (proxy des toitures commerciales et petits parcs) : 3 902 MW fin 2024, 3 981 MW fin 2025, 4 006 MW fin octobre 2026. Croissance quasi nulle dans les statistiques, à relativiser : la série sous-compte les installations non subventionnées de moins de 150 kW ;
  - **classe 10 à 50 kW** : 1 443 MW, puis 1 704 MW, puis 1 996 MW ;
  - **3 031 toitures de plus de 150 kW autorisées et non construites** dans le REPD (calcul Radianz) ;
  - la feuille de route cite l'Association britannique de l'entreposage (UKWA) : les 20 % plus grands entrepôts offrent 75 millions de m² de toiture, soit environ 15 GW.

---

## 6. Conséquences pour le modèle de données Radianz

1. **Identifiants à prévoir, multiples et propres à chaque pays**

   | Entité | Allemagne | Pays-Bas | Belgique | Royaume-Uni |
   |---|---|---|---|---|
   | Parcelle | `flstkennz` (20 car.) | code commune cadastrale + section + numéro ; identifiant local du Kadaster | `CaPaKey` (17 car.) | INSPIRE ID ; numéro de titre (CCOD) |
   | Bâtiment | `oid` ALKIS | identifiant BAG du bâtiment (16 chiffres) | `OIDN` GRB ; identifiants PICC et UrbIS | UPRN ; identifiants OS |
   | Organisation | tribunal + HRB ; numéro d'acteur MaStR | numéro KvK (8 chiffres) ; numéro d'établissement | numéro d'entreprise BCE ; numéro d'unité d'établissement | `CompanyNumber` |

2. **Capacité réseau : deux modèles à concilier**
   - par **poste**, avec coordonnées et MW disponibles : Royaume-Uni (LTDS), Belgique (Elia), Allemagne à terme (§ 17c) ;
   - par **zone**, avec une classe de disponibilité : Pays-Bas.

   L'entité « Capacité réseau » doit accepter une géométrie ponctuelle ou surfacique et une valeur numérique ou une classe. Le modèle d'information néerlandais v2.1 et celui des cartes LTDS britanniques ont une base commune (`HeatmapDataSet`).
3. **Critère « sans panneaux »** :
   - registre suffisant en **Allemagne** (MaStR au-delà de 30 kW) ;
   - registre partiel au **Royaume-Uni** (REPD au-delà de 150 kW) et en **Flandre** (code postal) ;
   - inexistant aux **Pays-Bas**.

   Un module de **détection sur orthophotos** est donc nécessaire. Il dispose d'imagerie ouverte aux Pays-Bas, en Allemagne et en Flandre, pas au Royaume-Uni.
4. **Critère « propriétaire = société »** :
   - données ouvertes seulement au **Royaume-Uni** (CCOD, Angleterre et Pays de Galles) ;
   - achat à l'unité aux **Pays-Bas** (3,70 €) ;
   - indisponible en **Allemagne** et en **Belgique**.

   Il faut prévoir un statut « occupant connu, propriétaire inconnu » et une étape de qualification payante.
5. **Licences à tracer par objet** : mention de la source obligatoire (dl-de/by, CC BY, OGL, licence Fluvius, licence de réutilisation flamande). Usage restreint pour la VOA et les conditions du SPW. Licence non vérifiée pour le téléchargement en masse du registre allemand et l'export de la carte néerlandaise. Le serveur MCP doit restituer la mention de source dans ses réponses.

## 7. Points non vérifiés à reprendre en priorité

- Allemagne : adoption définitive du § 17c EnWG ; conditions du téléchargement en masse de l'Unternehmensregister ; tarifs de la ZSHH ; ouverture des orthophotos et du LoD2 dans les 13 Länder non vérifiés ; obligations solaires des Länder autres que BW, BY, NRW et NI.
- Pays-Bas : licence de l'export de la Capaciteitskaart ; licence de l'AHN5 et de l'AHN6 ; seuils néerlandais de l'EPBD ; jeux ouverts des postes de Liander, Stedin et Enexis ; API publiques des plans d'aménagement.
- Belgique : licence exacte de la BCE ; cartes de capacité d'ORES, RESA et Sibelga ; installations PV en Wallonie et à Bruxelles ; obligations wallonne et bruxelloise ; urbanisme des trois Régions ; total PV belge.
- Royaume-Uni : champs, fréquence et licence du CCOD ; licence des données Companies House ; statut 2026 du Future Buildings Standard et de l'obligation d'ombrières de parking ; couches de bâtiments d'OS OpenMap - Local ; portails LiDAR de l'Écosse et du Pays de Galles.
