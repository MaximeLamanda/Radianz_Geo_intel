# Radianz Geo Intel

Couche de données géographiques publiques, jointes et interrogeables en masse par des agents IA. Premier usage : trouver des toitures et des parkings d'entreprises où installer du photovoltaïque.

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

### Réseau électrique

**Poste source** :
Poste électrique qui alimente le réseau de distribution depuis le réseau de transport ; les grandes installations de production s'y raccordent.

**Capacité d'accueil** :
Puissance de production que le réseau peut encore accepter à un poste source.

## Relations

- Un **Client** emploie un ou plusieurs **Prospecteurs**.
- Un **Agent IA** interroge Radianz pour le compte d'un **Prospecteur**.
- Un **Prospecteur** cherche des **Toitures** et des **Parkings**.
- Une grande installation sur une **Toiture** ou un **Parking** se raccorde via un **Poste source**, dans la limite de sa **Capacité d'accueil**.

## Exemple de dialogue (fictif)

> **Prospecteur :** « Trouve-moi les parkings de plus de 1 500 m² sans ombrières près de Toulouse, dont le propriétaire est une société. »
> **Agent IA :** « 214 parkings correspondent. 38 sont à moins de 5 km d'un poste source qui a encore de la capacité d'accueil. Je les classe par puissance installable ? »

## Ambiguïtés signalées

- **« Développeur »** a trois sens dans ce projet : développeur photovoltaïque (entreprise qui monte des projets solaires), développeur logiciel, développeur d'agents IA. Résolu : on ne l'emploie jamais seul.
- **« Site »** : toiture, parking, parcelle ou propriété entière ? À trancher avec le modèle de données.
- **Raccordement** : les petites installations se raccordent au réseau basse tension ; la capacité du poste source ne suffit pas à juger leur faisabilité. À préciser avec les sources sur le réseau électrique.
