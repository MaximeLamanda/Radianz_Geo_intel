# Bases complémentaires autour de la parcelle : vérification sur sources primaires

Vérifications faites le 2 décembre 2026. Outils : WebSearch, WebFetch, et appels directs (curl) aux API publiques (DiDo/SDES, ADEME data-fair, Géorisques, API Carto GPU, API Recherche d'entreprises, échantillon BODACC). Aucun appel payant : Composio n'a pas été utilisé, donc le coût est nul.

Conventions :
- **Vérifié** : constaté dans le fichier, l'API ou le document officiel (URL donnée).
- **Non vérifié** : je n'ai pas pu le contrôler sur une source primaire.
- Les chiffres de remplissage viennent de mes propres extractions, qui sont datées.

Rappel IDU (14 caractères) = code INSEE de la commune (5) + préfixe de section (3, « 000 » par défaut) + section (2) + numéro de parcelle (4).

---

## 1. Sitadel : liste des autorisations d'urbanisme (SDES)

| Rubrique | Contenu |
|---|---|
| Producteur | SDES (ministère de la Transition écologique), base Sitadel. Production en Sitadel3 depuis mars 2026. |
| Jeu de données | « Liste des permis de construire et autres autorisations d'urbanisme ». 4 fichiers : logements (PC/DP), locaux non résidentiels (PC/DP), permis d'aménager (PA), permis de démolir (PD). Chaque fichier a son dictionnaire XLS. |
| URL | https://www.data.gouv.fr/datasets/689c42fa521ccf80ce954f83/ (métadonnées modifiées le 27/11/2026) ; catalogue DiDo : https://www.statistiques.developpement-durable.gouv.fr/catalogue?page=datafile&datafileRid=f8f0700f-806c-40a7-83b1-f21cf507e7c4 |
| Licence | Licence Ouverte (fr-lo), d'après data.gouv.fr. |
| Mise à jour | Mensuelle. Millésime DiDo « 2026-11 », couverture temporelle du 2013-01-01 au 2026-10-31 (fichier locaux, API DiDo). |
| Accès | CSV complet ou filtré par l'API DiDo. Filtre vérifié : `https://data.statistiques.developpement-durable.gouv.fr/dido/api/v1/datafiles/{rid}/csv?millesime=2026-11&DEP_CODE=eq:31&withColumnName=true`. Les dictionnaires sont dans `dido/api/files/{id}`. |

**Champs utiles (noms exacts, d'après les dictionnaires XLS de 2026-10/11)** :
- Identification : `NUM_DAU` (ou `NUM_PA` / `NUM_PD`), 13 caractères : code commune (6) + année (2) + numéro d'ordre (5). `TYPE_DAU` (PC, DP, plus rarement PA). `ETAT_DAU` (2 autorisé, 4 annulé, 5 commencé, 6 terminé).
- Dates : `DATE_REELLE_AUTORISATION`, `DATE_REELLE_DOC`, `DATE_REELLE_DAACT`, `AN_DEPOT`, `DR_DEPOT` (ajouté en avril 2026), `DPC_AUT`, `DPC_DOC`, `DPC_DERN`.
- Localisation : `REG_CODE`, `DEP_CODE`, `COMM` (code commune tiré du numéro de la DAU), `ADR_NUM_TER`, `ADR_LIBVOIE_TER`, `ADR_LIEUDIT_TER`, `ADR_LOCALITE_TER`, `ADR_CODPOST_TER`.
- **Cadastre : de `SEC_CADASTRE1`/`NUM_CADASTRE1` à `SEC_CADASTRE25`/`NUM_CADASTRE25`.** Les rangs 1 à 3 existaient déjà. Les rangs 4 à 25 sont « introduits en octobre 2026 ». La section fait 2 caractères, le numéro 4. Le dictionnaire précise : « Les préfixes sont en général absents de Sitadel ».
- Demandeur : `SIREN_DEM`, `SIRET_DEM`, `DENOM_DEM`, `CJ_DEM`, `APE_DEM`, `CODPOST_DEM`, `LOCALITE_DEM`. Ces champs sont « Indisponible[s] pour les personnes physiques, les personnes morales assimilées à des personnes physiques, et les demandeurs non retrouvés dans Sirène ».
- Projet : `SUPERFICIE_TERRAIN`, `EMPRISE_SOL_AVANT/CREEE/SUPPRIMEE`, `NATURE_PROJET_DECLAREE`, `NATURE_PROJET_COMPLETEE`, `DESTINATION_PRINCIPALE`, surfaces `SURF_{HAB,COM,BUR,IND,ENT,AGR,PUB,HEB,LOC}_{AVANT,CREEE,ISSUE_TRANSFO,DEMOLIE,TRANSFORMEE}`, et `AGRIVOLTAIQUE` (« Projet portant sur une installation photovoltaïque », ajouté en octobre 2026).
- Lotissement et ZAC : `ZONE_OP` (1 = lotissement, 2 = ZAC, 3 = AFU, 4 = hors zone ou ne sait pas). Le dictionnaire le qualifie de « Très insuffisamment renseigné ».
- Le fichier PA contient les mêmes blocs (demandeur, adresse, cadastre 1-25, `SUPERFICIE_TERRAIN`, `ZONE_OP`). Je n'y ai pas trouvé de champ « nombre de lots ».

**Mesure faite sur un échantillon** : fichier locaux, Haute-Garonne (31), millésime 2026-11, 16 572 lignes, autorisations du 2013-01-02 au 2026-11-06.
- `SEC_CADASTRE1` est rempli dans 96,5 % des lignes, `SIREN_DEM` dans 61 % (75 % pour les PA). `SEC_CADASTRE4` ne l'est que dans 0,7 % des lignes : les rangs 4 et suivants ne sont pas rétroactifs, ou très peu.
- Formats observés : 4 051 sections sur 1 caractère (par exemple « E »), à compléter en « 0E ». Les numéros ne sont pas complétés par des zéros (« 173 »). 124 numéros contiennent des lettres (« 347P », « 1A ») : ce sont des erreurs de saisie.
- Répartition de `ZONE_OP` : 16 508 lignes à 4, 33 lotissements, 31 ZAC.

**Jointure à la parcelle** : on reconstruit l'IDU ainsi : `COMM` + « 000 » + section complétée à 2 caractères + numéro complété à 4 caractères.
- Le préfixe est absent. L'IDU est donc faux pour les communes associées ou déléguées, qui ont un préfixe différent de 000.
- `COMM` reprend le code commune au moment du dépôt. Après une fusion de communes, il faut repasser par une table de passage du COG.
- Il faut toujours valider l'IDU obtenu contre le PCI ou Etalab Cadastre.

**Limites, d'après la note de présentation du SDES (PDF, 28/07/2025)** :
- Ne sont pas diffusés : les demandes refusées ou abandonnées, les extensions d'habitation sans nouveau logement, et les **PC et DP ne créant pas de surface de plancher**. La plupart des DP de panneaux en toiture ou d'ombrières de parking en sont donc probablement absentes. C'est une conséquence logique de la règle, que je n'ai pas mesurée.
- La note mentionne aussi l'exclusion des « autorisations antérieures à 2017 », mais les fichiers actuels remontent à 2013 (vérifié).
- Les annulations, ouvertures de chantier et achèvements sont incomplets : environ 15 % des mises en chantier, un tiers des achèvements et près de la moitié des annulations ne remontent jamais dans Sitadel.
- La note justifie la diffusion de l'adresse et des références cadastrales : ce sont des données « communicables » au sens de l'article L.311-1 du CRPA.

Documents : note https://data.statistiques.developpement-durable.gouv.fr/dido/api/files/52ce326b-45b2-42ce-a2e7-4a60554ef559 ; dictionnaire PA https://data.statistiques.developpement-durable.gouv.fr/dido/api/files/9b3be806-351e-4a2c-afa0-2260943be910 ; dictionnaire locaux …/38ca96c1-c8af-42db-bba1-13cd4bc713f3 ; dictionnaire logements …/ab799b04-0b03-4f96-949c-eb23c478a8e8 ; dictionnaire PD …/fafd6542-ecc2-4ee3-9130-f17f7de8da09.

**Confiance** : élevée pour les champs, la licence et la fréquence. Moyenne pour le taux de reconstruction de l'IDU, mesuré sur un seul département.

### 1bis. Périmètres de ZAC (Géoportail de l'urbanisme)

- Sitadel ne permet pas d'identifier les ZAC (`ZONE_OP` est trop peu renseigné). La source à utiliser est l'**information surfacique des PLU au standard CNIG** : `TYPEINF` = « 02 », `STYPEINF` = « 00 » pour « Zone d'aménagement concerté » (article R151-52 8°), d'après le standard CNIG PLU v2024-01 : https://cnig.gouv.fr/IMG/pdf/231220_standard_cnig_plu_v2024-01.pdf
- Accès par point ou polygone avec l'API Carto, module GPU : `https://apicarto.ign.fr/api/gpu/info-surf?geom=…`. Testé à Toulouse : champs `libelle`, `typeinf`, `stypeinf`, `partition`, `datvalid`, `nomfic`.
- La couverture dépend du versement des PLU au GPU. Il n'existe pas de couche nationale unique des ZAC, seulement des couches locales (77, 57, Grand Poitiers…).
- Licence des données GPU : non vérifiée.
- Confiance : moyenne.

---

## 2. Dirigeants à partir du SIREN : RNE (INPI) et API Recherche d'entreprises

### 2a. RNE, INPI

| Rubrique | Contenu |
|---|---|
| Producteur | INPI, teneur du Registre national des entreprises (article L.123-50 du code de commerce). Le RNE a succédé au RNCS le 01/01/2023. |
| Accès | API « formalités » en JSON, après création d'un compte gratuit sur data.inpi.fr. Production : `https://registre-national-entreprises.inpi.fr`. Points d'accès : `/api/sso/login` (POST), `/api/companies/{siren}`, `/api/companies?siren[]=…&companyName=…`, `/api/companies/diff` (flux, pagination `searchAfter`), `/api/companies/diff/count`. Il existe une API historique et un FTP/SFTP de fichiers en masse ; le détail du SFTP n'est pas vérifié. Le code 429 signale le dépassement des « quotas journaliers » ; le montant du quota n'est pas vérifié. |
| Mise à jour | Quotidienne pour les entreprises (pages INPI du 07/04/2025 et du 13/05/2025). |
| Licence | Licence de réutilisation INPI, gratuite, à signer (licences@inpi.fr). Le PDF « Licence données RNE 2024 » n'a pas pu être lu (HTTP 503) : texte intégral non vérifié. |

**Champs des dirigeants** (documentation « Accéder aux formalités données saisies JSON », version 3.0, janvier 2024) :
- Chemin : `formality.content.personneMorale.composition.pouvoirs[]`. Chaque élément contient `typeDePersonne` (INDIVIDU ou ENTREPRISE), `roleEntreprise` (code), `libelleRoleEntreprise`, `secondRoleEntreprise`, `dateEffet` et `beneficiaireEffectif`.
- Pour une personne physique : `individu.descriptionPersonne.{nom, prenoms[], nomUsage, pseudonyme, genre, titre, dateDeNaissance, nationalite, role, dateEffetRoleDeclarant}`. Il existe aussi `adresseDomicile` (BlocAdresse).
- Pour une personne morale : `entreprise` (dénomination, SIREN), `adresseEntreprise`, `representant`.
- Indicateurs de diffusion : `diffusionCommerciale` vaut false si le déclarant s'oppose à la prospection, `diffusionINSEE` vaut « N » si l'entreprise est non diffusible.

**Ce qui est diffusé** (INPI, « Éléments de conformité au chapitre III RGPD – RNE », document de mars 2023) : « Seules celles prévues à l'article L. 123-52 [...] sont diffusées (nom, nom d'usage, pseudonyme, prénoms, mois, année de naissance et commune de résidence et pièces annexes) ».
- La date de naissance publique est donc partielle (mois et année).
- L'adresse personnelle n'est pas diffusée. Page INPI du 27/08/2025 : « Le RNE ne diffuse pas les adresses personnelles des représentants d'entreprises ».
- Les données confidentielles sont réservées aux entités habilitées (articles L.123-52 et R.123-318).

**Clause clé de la documentation INPI** (p. 3, version 3.0) : « Le Licencié s'engage à ne pas faire un usage des données à caractère personnel qui serait contraire aux dispositions de la loi n° 78-17 [...] il s'engage notamment à ne pas utiliser les données à des fins de prospection, notamment commerciale ». La même page exige le respect de l'opposition (article R.123-320) et interdit de rediffuser les entreprises non diffusibles.

**Restrictions récentes** :
- **Décret n° 2025-840 du 22 août 2025** (JO du 24/08/2025, en vigueur le 25/08/2025), « relatif à la protection des informations relatives au domicile de certaines personnes physiques mentionnées au RCS ». Les dirigeants et associés indéfiniment responsables en fonction peuvent demander l'occultation de leur adresse personnelle au RCS et au RNE, y compris dans les actes déposés (version publique expurgée), via le Guichet unique. Le texte ne vaut pas pour le registre des bénéficiaires effectifs. Les autorités listées (fiscalité, douanes, TRACFIN, OPJ…) gardent l'accès.
- Sources : CCI Paris IDF https://www.entreprises.cci-paris-idf.fr/web/reglementation/protection-des-donnees-personnelles-des-dirigeants-entree-en-vigueur-du-dispositif-d-occultation-des-adresses-personnelles ; INPI https://www.inpi.fr/ressources/formalites-dentreprises/anonymisation-actes-et-donnees-personnelles
- Le texte du décret n'a pas été lu sur Légifrance (page non trouvée) : les articles modifiés ne sont pas vérifiés.
- **Article A.123-69 du code de commerce** (en vigueur depuis le 21/01/2009, arrêté du 14/01/2009), https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000020165113. Pour l'application de l'article R.123-151, il interdit d'utiliser comme critères de recherche : la capacité des personnes, les décisions de procédures collectives prononçant des sanctions personnelles ou patrimoniales, les interdictions de gérer ou d'exercer, et les poursuites ou sanctions pénales.
- Les licences INPI renvoient à cet article (projet de licence PI et RNE, mentionné dans les résultats de recherche ; texte non lu). En pratique : pas de moteur de recherche ni de filtre « dirigeant sanctionné ou interdit de gérer ».

### 2b. API Recherche d'entreprises (DINUM)

| Rubrique | Contenu |
|---|---|
| URL | `https://recherche-entreprises.api.gouv.fr/search?q={siren}` ; spécification OpenAPI : https://recherche-entreprises.api.gouv.fr/openapi.json |
| Accès | Sans compte. « au maximum 7 requêtes par seconde par adresse IP », et 30 par seconde par ASN. Au-delà : code 429 avec en-tête `Retry-After`. |
| Licence | L'OpenAPI indique « MIT License », ce qui vise le service. Pour les dirigeants, la source est l'INPI et les obligations de la licence RNE s'appliquent : c'est mon interprétation, non confirmée par un texte. |
| Champs dirigeants (vérifiés sur un appel réel) | Personne physique : `nom`, `prenoms`, `annee_de_naissance`, `date_de_naissance` (format « AAAA-MM »), `qualite` (par exemple « Président du directoire »), `nationalite`, `type_dirigeant`. Personne morale : `siren`, `denomination`, `qualite`. Pas d'adresse. |
| Champs de diffusion | `statut_diffusion` (O = diffusible, P = partiel), `opposition_diffusion_commerciale` (true = opposition à la prospection selon le RGPD, null = absent du RNE), `date_mise_a_jour_rne`. Les dirigeants qui s'opposent à la diffusion apparaissent avec la mention `[PROTÉGÉ]`. |
| Recherche | Paramètres `nom_personne`, `prenoms_personne`, `date_naissance_personne_min/max` (précision au mois), `type_personne` (dirigeant ou élu). |

### 2c. Position de la CNIL sur la prospection B2B

- Recommandations du 12/06/2024 (délibération n° 2024-041) sur la réutilisation de données publiées sur Internet, avec une fiche de cas d'usage « prospection commerciale » : https://www.cnil.fr/fr/ouverture-et-reutilisation-de-donnees-personnelles-sur-internet-la-cnil-publie-ses-recommandations
  - Les données publiquement accessibles restent des données personnelles.
  - Sans consentement, la collecte suppose que les personnes puissent « raisonnablement s'y attendre ». La CNIL donne un faisceau d'indices : finalité, type de données, nature de la source, CGU ou licence de la source, lien entre l'objet de la prospection et l'activité professionnelle, possibilité de s'opposer laissée par la source.
  - Le droit d'opposition à la prospection est discrétionnaire (article 21.3 du RGPD).
- **La fiche « réutilisation des données d'entreprises » a été mise en consultation mais n'est « pas adoptée » ni publiée** (même page). Je n'ai trouvé aucune adoption ultérieure jusqu'à fin 2026 (non vérifié de façon exhaustive). Le projet de guide de 2023 évoquait l'intérêt légitime pour la prospection B2B, sous réserve que les intérêts des personnes ne prévalent pas.
- Règles de canal (https://cnil.fr/fr/la-prospection-commerciale) : par courriel ou SMS vers des professionnels, une information préalable et un droit d'opposition suffisent. **Les règles de prospection téléphonique ont changé le 11/08/2026** : le contenu du nouveau régime n'est pas vérifié sur cette page.
- **Conclusion pratique** : la licence INPI interdit en toutes lettres l'usage des données personnelles du RNE « à des fins de prospection, notamment commerciale ». Il faut aussi filtrer `diffusionCommerciale` / `opposition_diffusion_commerciale` et la non-diffusibilité INSEE. Utiliser le nom d'un dirigeant issu du RNE pour de la prospection B2B présente donc un risque contractuel (licence) en plus du risque RGPD. À faire valider par un juriste.

**Confiance** : élevée pour les champs et les points d'accès. Moyenne pour la licence (PDF 2024 non lu) et la position de la CNIL (fiche non adoptée).

---

## 3. BODACC (DILA)

| Rubrique | Contenu |
|---|---|
| Producteur | DILA. Annonces transmises par les greffes, tribunaux et mandataires (article R.123-209 du code de commerce). |
| URL | https://www.data.gouv.fr/datasets/bodacc (licence fr-lo, métadonnées du 31/07/2026) ; API : https://bodacc-datadila.opendatasoft.com/explore/dataset/annonces-commerciales/api/ ; fichiers : https://echanges.dila.gouv.fr/OPENDATA/BODACC/ (FluxHistorique de `BODACC_2008.tar` à `2025.tar.gz`, et FluxAnneeCourante) |
| Licence | Licence Ouverte. La DILA renvoie à un avertissement sur les données personnelles : le réutilisateur reste soumis à la loi Informatique et Libertés et doit traiter les demandes de mise à jour publiées sur le forum data.gouv. |
| Mise à jour | Parution 5 fois par semaine. Jeu Opendatasoft traité le 02/12/2026, 51 618 910 annonces. |
| Volumes par `familleavis` (API, 02/12/2026) | collective 3 383 746 ; vente 903 009 ; creation 6 726 464 ; immatriculation 739 848 ; modification 8 658 038 ; radiation 4 345 995 ; dpc 26 860 185 ; conciliation 4 364 ; retablissement_professionnel 1 314. |
| Champs | `id`, `publicationavis` (A/B/C), `parution` (année + numéro de parution, par exemple « 20260231 » : ce n'est pas une date), `dateparution`, `numeroannonce`, `typeavis` (annonce, rectificatif…), `familleavis`, `familleavis_lib`, `numerodepartement`, `region_code`, `tribunal`, `commercant`, `ville`, `cp`, **`registre`** (SIREN, avec et sans espaces), `listepersonnes` (JSON), `listeetablissements` (JSON, avec l'origine des fonds et le prix), `jugement` (JSON : nature, date, mandataire), `acte`, `listeprecedentproprietaire`, `listeprecedentexploitant`, `modificationsgenerales`, `radiationaurcs`, `depot`, `parutionavisprecedent`, `url_complete`. |
| Jointure | Par SIREN (`registre`, ou le numéro RCS dans `listepersonnes`). Pas de parcelle ; l'adresse des établissements se trouve dans `listeetablissements`, à géocoder. Exemple vérifié : une cession de branche d'activité entre deux SIREN à Toulouse, avec prix, dans `listeprecedentproprietaire`. |
| Limites | Les annonces civiles (rétablissements personnels, successions) sont exclues de la base. Les procédures collectives visent aussi des entrepreneurs personnes physiques (données personnelles). Selon l'article A.123-69, les sanctions personnelles ne doivent pas servir de critère de recherche sur les personnes. Le PDF de présentation de 2026 est une image (non lu). |
| Confiance | Élevée. |

---

## 4. DPE (ADEME)

| Rubrique | Contenu |
|---|---|
| Producteur | ADEME (collecte obligatoire depuis 2013, décret n° 2011-807). |
| Jeux (API data-fair, 02/12/2026) | « DPE Logements existants (depuis juillet 2021) », id `meg-83tjwtg8dyz4vv7h1dqe`, 16 091 409 lignes ; « DPE Tertiaire (depuis juillet 2021) », `j9ol0fwjqckyf49vr29nknbu`, 590 017 lignes ; « DPE Logements neufs (depuis juillet 2021) », `g3cgx7jb3cmys5voxz1mrm22`, 1 479 672 lignes ; archives `dpe-france` et `dpe-tertiaire` (avant juillet 2021, figées en décembre 2022). |
| Licence | Licence Ouverte 2.0 pour les jeux 2021+ ; Licence Ouverte pour les archives. |
| Mise à jour | Données mises à jour le 25/11/2026 (`dataUpdatedAt`) ; rythme non vérifié. |
| Accès | `https://data.ademe.fr/data-fair/api/v1/datasets/{id}/lines?qs=…`, export CSV, agrégations `values_agg`. |
| Champs clés | `numero_dpe`, `date_etablissement_dpe`, `numero_dpe_remplace`, `numero_dpe_immeuble_associe`, **`id_rnb`**, **`provenance_id_rnb`** (« Reprise RNB » ou « Logiciel »), `etiquette_dpe`, `etiquette_ges`, `annee_construction`, adresse BAN (`identifiant_ban`, `adresse_ban`, `code_insee_ban`, `coordonnee_cartographique_x_ban/y_ban`, `score_ban`, `_geopoint`). Tertiaire : `secteur_activite`, `categorie_erp`, `surface_utile`, `surface_shon`. Logements : `surface_habitable_*`, `surface_totale_capteurs_pv`, `categorie_enr`. |
| Remplissage de `id_rnb` (mesuré) | Logements existants : 8 190 206 sur 16 091 409 (environ 51 %), dont 7 171 317 « Reprise RNB » et 1 018 889 « Logiciel ». Tertiaire : 253 486 sur 590 017 (environ 43 %). |
| Jointure à la parcelle | Pas d'IDU dans le DPE. Deux chemins : `id_rnb` vers le RNB puis vers la parcelle (lien RNB-parcelle non vérifié ici), ou `identifiant_ban` et le point géocodé croisés avec les parcelles. Pas de SIREN du propriétaire ni du commanditaire. |
| Limites | Le DPE tertiaire n'est pas concerné par la réforme de 2021 et reste peu représentatif du parc. Plusieurs DPE peuvent exister pour un même bâtiment (`numero_dpe_remplace`). |
| Confiance | Élevée. |

---

## 5. Prix médian au m²

**Indicateurs ouverts déjà agrégés** :

1. **« Statistiques DVF » (data.gouv.fr / Etalab)** : https://www.data.gouv.fr/datasets/statistiques-dvf (Licence Ouverte 2.0, ressources mises à jour le 21/10/2026).
   - Fichiers : `https://data-pipeline-open.s3.sbg.io.cloud.ovh.net/dvf/stats_whole_period.csv` et `…/dvf/stats_dvf.csv` (mensuel, environ 272 Mo).
   - Échelles (`echelle_geo`) : nation, departement, epci, commune, **section** (code de section sur 10 caractères, par exemple `010010000A`). **Pas d'IRIS.**
   - Champs : `nb_ventes_*`, `moy_prix_m2_*`, `med_prix_m2_*` pour maison, appartement, apt_maison et local.
   - Période mesurée dans le fichier mensuel : de 2021-07 à 2026-06. La description, qui annonce juillet 2018 à juin 2023, n'est plus à jour.
   - Méthode : ventes, VEFA et adjudications ; mutations portant sur un seul bien ; prix inférieur à 100 k€/m² ; terrains à bâtir exclus.
2. **Indicateurs DV3F (Cerema, DGALN)** par commune, EPCI, département et région, annuels depuis 2010 (moyennes sur 3 ans pour les communes), annoncés en accès libre dans l'« API données foncières » (bêta) : https://www.data.gouv.fr/fr/dataservices/api-donnees-foncieres/. Je n'ai pas pu vérifier le point d'accès : 404 sur mes essais, Swagger en 503.
3. **DVF+ open-data (Cerema)**, semestriel, Licence Ouverte 2.0 : https://www.data.gouv.fr/datasets/dvf-open-data. Ce sont des mutations géolocalisées, pas des indicateurs.

**Conclusion** : pour la commune ou la section et pour le logement ou le local, l'indicateur agrégé d'Etalab suffit. Il faut **calculer depuis DVF** pour l'IRIS, pour le foncier économique (terrains, entrepôts, locaux d'activité ventilés) ou pour une fenêtre glissante.

**Confiance** : élevée pour Etalab ; faible pour le point d'accès Cerema.

---

## 6. « Composition des sols » : pédologie, géologie, argiles

| Source | Contenu et échelle | Licence | Lien à la parcelle | URL |
|---|---|---|---|---|
| **Référentiel régional pédologique harmonisé Occitanie** (OPenIG, INRAE, GIS Sol) | Unités cartographiques de sols (UCS), unités typologiques de sols (UTS), base DoneSol, au **1/250 000** ; couche .shp et base .mdb/.csv | Licence Ouverte 2.0 (data.gouv) | Intersection spatiale seulement. Le producteur prévient : « la base de données n'a pas la précision requise pour une expertise à l'échelle infra-communale » | https://www.data.gouv.fr/datasets/referentiel-regional-pedologique-harmonise-de-la-region-occitanie (données 2022) |
| BDSol L-R (Donesol 3) | Base sémantique des sols de l'ex-Languedoc-Roussillon | « Autre (Attribution) », compte OPenIG requis | Spatial | https://www.data.gouv.fr/datasets/bdsol-l-r-version-donesol-3 |
| **BD Charm-50** (BRGM) | Carte géologique vectorisée et harmonisée au 1/50 000 par département (lithologie, âge) | Licence non vérifiée : les copies data.gouv affichent LO 2.0 ou « non spécifiée » ; à vérifier sur InfoTerre | Spatial, précision de l'ordre du 1/50 000 | https://www.data.gouv.fr/datasets/66631d4a67b5b112fafd0f8a |
| **Retrait-gonflement des argiles, carte d'exposition 2026** (BRGM, Géorisques) | Mise à jour de la carte de 2020 par **l'arrêté du 9 janvier 2026**. S'applique aux ventes de terrains non bâtis constructibles et aux contrats de construction de maison individuelle conclus **à partir du 01/07/2026**. Shapefile Lambert 93 par département, région ou France | etalab-2.0 (mention du site Géorisques) | Spatial ; API par point : `https://georisques.gouv.fr/api/v1/rga?latlon=lon,lat` renvoie `codeExposition` et `exposition` (vérifié) | https://www.georisques.gouv.fr/donnees/bases-de-donnees/retrait-gonflement-des-argiles-version-2026 |

**Conclusion** : aucune source ouverte ne décrit la nature des sols *à l'échelle de la parcelle*. Le meilleur proxy réglementaire est l'exposition aux argiles (2026). La pédologie au 1/250 000 et la géologie au 1/50 000 ne servent qu'à du contexte.

**Confiance** : élevée pour les argiles et le RRP Occitanie ; moyenne pour la licence de BD Charm-50.

---

## 7. Sites pollués et installations classées (Géorisques)

Licence : « Sauf mention contraire, tous les contenus de ce site sont sous licence etalab-2.0 ». Les mentions légales appliquent la Licence Ouverte aux téléchargements. API : `https://georisques.gouv.fr/api/v1/…`, sans clé lors de mes essais ; limite de débit non vérifiée.

| Base | Accès en masse | Géométrie | Champs et jointure | Mise à jour |
|---|---|---|---|---|
| **CASIAS** (ex-BASIAS, anciens sites industriels) | CSV national, régional ou départemental ; API `/api/v1/ssp/casias?code_insee=` | **MultiPolygon** dans l'API (champ `geom`) | `identifiant_ssp`, `identifiant_casias`, `nom_etablissement`, `activite_principale`, `adresse`, `code_insee`, `statut`, `fiche_risque`, `date_maj`. **Pas de SIRET.** Jointure spatiale à la parcelle | Non précisée sur la page CASIAS (`date_maj` 2026-02-13 sur l'échantillon) |
| **SIS** (secteurs d'information sur les sols) | CSV ; API `/api/v1/ssp/conclusions_sis` | MultiPolygon et `superficie` | `identifiant_ssp`, `id_sis`, `nom`, `adresse`, `code_insee`, `statut_classification`, `fiche_risque`. Spatial. Les fiches SIS des arrêtés préfectoraux listent les parcelles, mais l'API n'expose pas d'IDU (non vérifié dans les fiches) | Quotidienne |
| **SSP « instructions »** (ex-BASOL) | XLSX et shapefile ; API `/api/v1/ssp/instructions` | MultiPolygon (emprise de l'instruction) | Instructions : identifiant, statut, dates, code INSEE, XY, géométrie, **code NAF**. Actions : milieu, paramètres Sandre, mesures de gestion. Pas de SIRET visible | Quotidienne |
| **ICPE** (installations industrielles) | CSV et shapefile (WGS84 ou projections locales) ; API `/api/v1/installations_classees?code_insee=…` ou `?siret=…` (vérifié) | Point (`longitude`/`latitude`, `coordonneeXAIOT`/`YAIOT`) | `codeAIOT`, **`siret`**, `raisonSociale`, `adresse1-3`, `codeInsee`, `codeNaf`, `regime` (Autorisation, Enregistrement, Non ICPE, autres régimes), `statutSeveso`, `ied`, `etatActivite`, `rubriques[]`, `inspections[]` (lien vers le rapport PDF publiable), `date_maj`. Jointure par SIREN (les 9 premiers caractères du SIRET) vers le propriétaire DGFiP, ou spatiale | Quotidienne |

- Volumes à Toulouse (31555), via l'API : 3 203 CASIAS, 50 instructions SSP, 19 SIS, 237 ICPE (tous régimes confondus).
- **Limites** : CASIAS est un inventaire historique (potentiel de pollution, pas une pollution avérée). Les combinaisons de critères de recherche sont interdites (« pas possible de combiner deux types de recherche »).
- **Confiance** : élevée.

---

## 8. Cartofriches (Cerema)

| Rubrique | Contenu |
|---|---|
| Producteur | Cerema (programme national Friches), avec des sources nationales et des observatoires locaux. |
| URL | https://www.data.gouv.fr/datasets/sites-references-dans-cartofriches (modifié le 24/11/2026) ; ressources `friches-standard.csv` (07/10/2026) et `friches-surfaces.gpkg` (environ 70 Mo) ; dictionnaire : https://doc-datafoncier.cerema.fr/doc/friches/Cartofriches |
| Licence | **Licence Ouverte 2.0** pour les données (data.gouv). La documentation sur doc-datafoncier est sous **CC BY-NC-SA** : ne pas confondre les deux. |
| Mise à jour | Trimestrielle. |
| Champs clés | `site_id`, `site_nom`, `site_type`, `site_statut` (avec ou sans projet, reconvertie : modalités exactes non vérifiées), `site_surface`, **`unite_fonciere_refcad`** (identifiants des parcelles de l'unité foncière, séparés par « \| »), `unite_fonciere_surface`, `proprio_type`, `proprio_personne`, `proprio_nom` (personnes morales seulement ; **pas de SIREN**), `date_mutation`, `site_numero_basias`, `site_numero_basol`, `sol_pollution_*`, `urba_zone_type`, `urba_doc_type`, `site_zaer` (zone d'accélération des ENR), `P_PV` (potentiel photovoltaïque en %), `distanceposteelect_m`, `bati_*`, `emprise_sol_bati`, `source_nom`, `site_actu_date`, `lat`, `long`, `comm_insee`. |
| Jointure à la parcelle | Directe par `unite_fonciere_refcad`. Le format exact (IDU sur 14 caractères ou non) n'est pas vérifié, car je n'ai pas pu télécharger le CSV (static.data.gouv.fr est bloqué par le proxy). |
| Limites | La couverture est hétérogène : plus dense là où il existe un observatoire local. La liste est indicative et non exhaustive (« près de 3 000 sites » d'origine nationale). Champs harmonisés mais incomplets. Le CSV échoue à la validation data.gouv (colonne `urba_zaer` manquante). |
| Confiance | Moyenne à élevée pour les champs ; format de `refcad` non vérifié. |

---

## Synthèse (deux lignes par point)

1. **Permis (Sitadel)** : oui, la section et le numéro cadastral sont fournis (`SEC_CADASTREn`/`NUM_CADASTREn`, jusqu'à 25 depuis octobre 2026), ainsi que le SIREN et le SIRET du demandeur personne morale, en mensuel depuis 2013 sous Licence Ouverte. Sur le département 31 : section remplie à 96 %, SIREN à 61 %. Le préfixe de section manque, donc l'IDU est à valider. Les DP sans surface de plancher (souvent le PV) et les ZAC (`ZONE_OP` peu renseigné) ne sont pas couverts : pour les ZAC, utiliser le GPU (`TYPEINF` 02).
2. **Dirigeants** : l'API RNE de l'INPI (compte gratuit, licence) et l'API Recherche d'entreprises (sans compte, 7 requêtes par seconde) donnent nom, prénoms, qualité, mois et année de naissance, sans adresse personnelle. Le décret 2025-840 permet en plus d'occulter le domicile au RCS. La licence INPI interdit la prospection avec ces données personnelles et l'opposition doit être respectée ; la fiche CNIL sur les données d'entreprises n'est pas adoptée.
3. **BODACC** : en accès ouvert (Licence Ouverte) par API Opendatasoft et fichiers XML depuis 2008. Procédures collectives et ventes de fonds sont joignables par SIREN (champ `registre`), mais il n'y a pas de parcelle : l'adresse est à géocoder.
4. **DPE** : les jeux ADEME logements existants, neufs et tertiaires depuis 2021 (Licence Ouverte 2.0) contiennent `id_rnb`, rempli à environ 51 % pour les logements existants et 43 % pour le tertiaire, et l'adresse BAN. Il n'y a ni IDU ni SIREN : la jointure passe par le RNB ou la BAN.
5. **Prix au m²** : un agrégat ouvert existe (« Statistiques DVF », Etalab, LO 2.0), avec médiane et moyenne mensuelles par commune et **section cadastrale** pour maison, appartement et local, de 2021-07 à 2026-06. Il n'y a pas d'IRIS et rien pour le foncier économique : pour ces besoins, calculer depuis DVF ou DVF+.
6. **Sols** : aucune source ouverte à l'échelle de la parcelle. Le meilleur proxy est la carte argiles 2026 (Géorisques, etalab-2.0, API par point) ; le RRP Occitanie au 1/250 000 (LO 2.0) et BD Charm-50 au 1/50 000 (licence à confirmer) donnent le contexte.
7. **Sites pollués et ICPE** : Géorisques (etalab-2.0) fournit des CSV, shapefiles et une API, mis à jour quotidiennement, avec des polygones pour CASIAS, SIS et SSP et des points pour les ICPE. Seules les ICPE portent un SIRET ; pour les autres, la jointure à la parcelle est spatiale.
8. **Cartofriches** : Licence Ouverte 2.0, trimestriel, avec les parcelles listées dans `unite_fonciere_refcad`, le type de propriétaire, `P_PV` et `site_zaer`. Il n'y a pas de SIREN et la couverture est hétérogène et non exhaustive.
