# Radianz Geo Intel

Couche de données géographiques publiques, jointes et interrogeables en masse par des agents IA. Elle sert plusieurs cas d'usage avec les mêmes données, construits en parallèle : la recherche de toitures et de parkings d'entreprises où installer du photovoltaïque, et le développement foncier. La France d'abord, puis d'autres pays.

## Langage

### Acteurs

**Client** :
Entreprise qui paie Radianz : installateur ou développeur photovoltaïque, promoteur, aménageur ou foncière.
_À éviter_ : utilisateur (c'est la personne, pas l'entreprise)

**Prospecteur** :
Personne qui, chez un client, cherche des sites pour son métier : des toitures et des parkings à équiper, des terrains à bâtir…
_À éviter_ : commercial, utilisateur

**Agent IA** :
Logiciel conversationnel (Claude, ChatGPT ou agent maison) qui interroge Radianz pour le compte d'un prospecteur.
_À éviter_ : bot, assistant

### Cas d'usage et recherche

**Cas d'usage** :
Métier que Radianz sert avec les données du modèle commun : solaire en toiture et parking, développement foncier…

**Site** :
Ce qu'une recherche renvoie et classe pour un cas d'usage. C'est un assemblage de parcelles et d'objets : une toiture ou un parking avec ses parcelles en solaire, une unité foncière en développement foncier.

**Assemblage** :
La règle par laquelle un cas d'usage regroupe des parcelles et des objets en un site, à partir de leurs liens.

**Critère** :
Indicateur qu'un cas d'usage calcule à partir des faits : puissance installable, surface libre, distance au poste électrique…

**Tri de masse** :
Filtrer tous les sites d'un territoire sur des critères, puis classer ceux qui restent.

### Parcelles et objets du territoire

**Parcelle** :
Unité du cadastre, identifiée par sa référence cadastrale (IDU en France). C'est le pivot des jointures : propriétaires, ventes, permis et zonages s'y rattachent.

**Lien entre parcelles** :
Relation entre deux parcelles qui partagent un bâtiment, un parking, un propriétaire ou une limite. Le lien passe par ce qui est partagé.

**Unité foncière** :
Ensemble de parcelles contiguës appartenant au même propriétaire.

**Filiation** :
Lien entre une parcelle et celles qui la remplacent après une division ou une fusion.

**Toiture** :
Toit d'un bâtiment.

**Parking** :
Aire de stationnement extérieure.

**Ombrière** :
Structure qui couvre des places de stationnement et porte des panneaux photovoltaïques. Pour la détection, c'est un parking où l'on repère des panneaux.

**Installation existante** :
Panneaux déjà posés, connus par un registre ou repérés par une détection.

**Détection** :
Panneaux solaires repérés par vision par ordinateur sur une image aérienne, en toiture ou sur un parking, avec leur contour, leur label et un niveau de confiance. Elle se fait à la demande d'un agent, via l'outil `détecter`, sur un objet ou une liste.
_À éviter_ : prédiction

### Foncier

**Foncier économique** :
Terrains et bâtiments voués aux activités économiques : zones d'activités, sites industriels, entrepôts, commerces et leurs parkings.

**Friche** :
Terrain ou bâtiment d'activité abandonné ou sous-utilisé, qu'un projet peut réutiliser.

### Critères du solaire

**Puissance installable** :
Puissance crête, en kWc, qu'on peut poser sur une toiture ou un parking, estimée à partir de sa surface utile.

**Productible** :
Énergie qu'une installation produirait en un an, en kWh, selon l'ensoleillement du lieu.

### Propriété et occupation

**Organisation** :
Personne morale (société, association, personne publique), identifiée par son numéro national (SIREN en France).
_À éviter_ : entreprise (on ne sait pas si l'on parle de l'organisation ou de l'établissement)

**Établissement** :
Lieu d'activité d'une organisation, identifié par son numéro national (SIRET en France).

**Propriétaire** :
Organisation qui détient un droit sur une parcelle ou un bâtiment : pleine propriété, bail à construction, emphytéose…

**Portefeuille** :
Ensemble des parcelles d'une même organisation, contiguës ou non.

**Dirigeant** :
Personne qui dirige une organisation (président, gérant…), connue par le registre national des entreprises. Affiché pour information, jamais pour prospecter.

**Contact** :
Coordonnée professionnelle d'une personne dans une organisation, obtenue à la demande auprès d'un fournisseur externe.
_À éviter_ : lead

**Profil d'entreprise** :
Fiche d'une organisation achetée à un fournisseur payant : site web, chiffre d'affaires, effectif, secteur. Elle se rattache à l'organisation du registre national par son numéro national (SIREN en France).

**Point d'intérêt** :
Lieu d'activité tel qu'il apparaît publiquement (commerce, entrepôt, enseigne). Il se rattache à une parcelle par sa position et à un profil d'entreprise par son site web.
_À éviter_ : POI

**Occupant** :
Établissement qui exerce son activité dans un bâtiment ou sur un parking, souvent comme locataire.

### Réseau électrique

**Poste source** :
Poste qui alimente le réseau de distribution HTA depuis le réseau de transport. Il compte pour les installations raccordées en HTA, au-delà de 250 kVA.

**Poste HTA/BT** :
Poste de quartier qui alimente le réseau basse tension. Il compte pour les installations jusqu'à 250 kVA.

**Capacité d'accueil** :
Puissance de production que le réseau peut encore accepter. Selon le pays, elle est publiée par poste (en MW) ou par zone (en classes).

**Zone en contrainte** :
Zone où le réseau ne peut plus accueillir de nouvelle production avant plusieurs années.

### Données

**Source** :
Jeu de données publié par un producteur (IGN, DGFiP, INSEE…), dans une version datée et sous une licence.

**Fait** :
Une valeur sur une entité, accompagnée de sa source, de sa date, de sa méthode et de son niveau de confiance.
_À éviter_ : donnée, information (trop vagues)

**Modèle commun** :
La liste des entités et de leurs attributs, identique dans tous les pays et pour tous les cas d'usage.

**Mappage** :
Pour un pays, la correspondance entre chaque attribut du modèle commun et la source qui le remplit.

**Couverture** :
Part des objets ou du territoire pour laquelle un attribut est connu dans un pays.

## Relations

- Un **Client** emploie un ou plusieurs **Prospecteurs**.
- Un **Agent IA** interroge Radianz pour le compte d'un **Prospecteur**.
- Un **Cas d'usage** déclare sa règle d'**Assemblage** et calcule les **Critères** de ses **Sites**.
- Un bâtiment ou un **Parking** repose sur une ou plusieurs **Parcelles** ; une **Toiture** appartient à un bâtiment.
- Deux **Parcelles** sont liées quand elles partagent un bâtiment, un parking, un **Propriétaire** ou une limite.
- Une **Unité foncière** regroupe des parcelles contiguës d'un même **Propriétaire** ; le **Portefeuille** d'une organisation regroupe toutes ses parcelles.
- Une parcelle a zéro, un ou plusieurs **Propriétaires** connus ; un bâtiment ou un parking a zéro, un ou plusieurs **Occupants**.
- Une installation jusqu'à 250 kVA se raccorde à un **Poste HTA/BT** ; au-delà, au réseau HTA, dans la limite de la **Capacité d'accueil** du **Poste source**.
- Chaque attribut d'une entité est un **Fait**. Le **Mappage** d'un pays dit quelle **Source** fournit chaque fait.

## Exemple de dialogue (fictif)

> **Prospecteur :** « Trouve-moi les parkings de plus de 1 500 m² sans ombrières près de Toulouse, dont le propriétaire est une société. »
> **Agent IA :** « J'en trouve 214. Pour 131, le propriétaire est une société identifiée ; pour les 83 autres, le propriétaire est inconnu, mais je connais l'occupant. Je classe les 131 par puissance installable ? »
> **Prospecteur :** « Et pour l'un de ces propriétaires, montre-moi tout son portefeuille. »
> **Agent IA :** « Cette société possède 42 parcelles en Occitanie, regroupées en 9 unités foncières. Trois portent de grandes toitures sans panneaux, et l'une est une friche de 2 hectares en zone U. »

## Ambiguïtés signalées

- **« Développeur »** a quatre sens dans ce projet : développeur photovoltaïque, développeur foncier, développeur logiciel, développeur d'agents IA. Résolu : on ne l'emploie jamais seul.
- **« Site »** : résolu. Ce n'est pas une entité du modèle commun, mais un assemblage de parcelles et d'objets défini par chaque cas d'usage.
- **« Même société propriétaire, proche ou lointaine »** : résolu. Proche, c'est l'**Unité foncière** (parcelles contiguës) ; lointaine, c'est le **Portefeuille**.
- **Propriétaire et occupant** sont deux notions distinctes : un hypermarché occupe souvent un bâtiment qui appartient à une foncière.
- **Raccordement** : résolu. Jusqu'à 250 kVA, la contrainte est au poste HTA/BT ; au-delà, au poste source.
- **« Entreprise »** désigne tantôt l'organisation, tantôt l'établissement. À éviter au profit de ces deux termes.
