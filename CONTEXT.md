# Radianz Geo Intel

Couche de données géographiques publiques, jointes et interrogeables en masse par des agents IA. Premier usage : trouver des toitures et des parkings d'entreprises où installer du photovoltaïque, en France d'abord, puis dans d'autres pays.

## Langage

### Acteurs

**Client** :
Entreprise qui paie Radianz, aujourd'hui un installateur ou un développeur photovoltaïque.
_À éviter_ : utilisateur (c'est la personne, pas l'entreprise)

**Prospecteur** :
Personne qui, chez un client, cherche des sites à équiper de panneaux solaires.
_À éviter_ : commercial, utilisateur

**Agent IA** :
Logiciel conversationnel (Claude, ChatGPT ou agent maison) qui interroge Radianz pour le compte d'un prospecteur.
_À éviter_ : bot, assistant

### Cibles de prospection

**Toiture** :
Toit d'un bâtiment, candidat à une installation photovoltaïque.

**Parking** :
Aire de stationnement extérieure, candidate à des ombrières photovoltaïques.

**Ombrière** :
Structure qui couvre des places de stationnement et porte des panneaux photovoltaïques.

**Puissance installable** :
Puissance crête, en kWc, qu'on peut poser sur une toiture ou un parking, estimée à partir de sa surface utile.

**Productible** :
Énergie qu'une installation produirait en un an, en kWh, selon l'ensoleillement du lieu.

**Installation existante** :
Panneaux déjà posés, connus par un registre ou repérés par une détection.

**Détection** :
Objet repéré par vision par ordinateur sur une image aérienne (panneaux, ombrière, parking), avec un niveau de confiance.

**Tri de masse** :
Filtrer tous les sites d'un territoire sur des critères, puis classer ceux qui restent.

### Propriété et occupation

**Organisation** :
Personne morale (société, association, personne publique), identifiée par son numéro national (SIREN en France).
_À éviter_ : entreprise (on ne sait pas si l'on parle de l'organisation ou de l'établissement)

**Établissement** :
Lieu d'activité d'une organisation, identifié par son numéro national (SIRET en France).

**Propriétaire** :
Organisation qui détient un droit sur une parcelle ou un bâtiment : pleine propriété, bail à construction, emphytéose…

**Occupant** :
Établissement qui exerce son activité sur un site, souvent comme locataire.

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
La liste des entités et de leurs attributs, identique dans tous les pays.

**Mappage** :
Pour un pays, la correspondance entre chaque attribut du modèle commun et la source qui le remplit.

**Couverture** :
Part des objets ou du territoire pour laquelle un attribut est connu dans un pays.

**Couche OSM** :
Les données issues d'OpenStreetMap, gardées à part du reste à cause de leur licence (ODbL).

**Index de recherche** :
Table pré-calculée, une ligne par site, sur laquelle tourne le tri de masse.

## Relations

- Un **Client** emploie un ou plusieurs **Prospecteurs**.
- Un **Agent IA** interroge Radianz pour le compte d'un **Prospecteur**.
- Un **Prospecteur** cherche des **Toitures** et des **Parkings**.
- Une **Toiture** appartient à un bâtiment ; un bâtiment ou un **Parking** repose sur une ou plusieurs parcelles.
- Une parcelle a zéro, un ou plusieurs **Propriétaires** connus ; un site a zéro, un ou plusieurs **Occupants**.
- Une installation jusqu'à 250 kVA se raccorde à un **Poste HTA/BT** ; au-delà, au réseau HTA, dans la limite de la **Capacité d'accueil** du **Poste source**.
- Chaque attribut d'une entité est un **Fait**. Le **Mappage** d'un pays dit quelle **Source** fournit chaque fait.

## Exemple de dialogue (fictif)

> **Prospecteur :** « Trouve-moi les parkings de plus de 1 500 m² sans ombrières près de Toulouse, dont le propriétaire est une société. »
> **Agent IA :** « J'en trouve 214. Pour 131, le propriétaire est une société identifiée ; pour les 83 autres, le propriétaire est inconnu, mais je connais l'occupant. Je classe les 131 par puissance installable ? »
> **Prospecteur :** « Et la même chose en Espagne ? »
> **Agent IA :** « En Espagne, le propriétaire des parcelles n'est pas publié. Je peux filtrer sur l'occupant, pas sur le propriétaire. »

## Ambiguïtés signalées

- **« Développeur »** a trois sens dans ce projet : développeur photovoltaïque, développeur logiciel, développeur d'agents IA. Résolu : on ne l'emploie jamais seul.
- **« Site »** : proposition en discussion, « une toiture ou un parking candidat ». À confirmer.
- **Propriétaire et occupant** sont deux notions distinctes : un hypermarché occupe souvent un bâtiment qui appartient à une foncière.
- **Raccordement** : résolu. Jusqu'à 250 kVA, la contrainte est au poste HTA/BT ; au-delà, au poste source.
- **« Entreprise »** désigne tantôt l'organisation, tantôt l'établissement. À éviter au profit de ces deux termes.
