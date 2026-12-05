# Appels de modèles de vision

**Statut** : décidé le 4 décembre 2026 en séance de cadrage, consigné dans l'[ADR-0006](../adr/0006-appels-de-modeles-de-vision.md). Les points marqués **(proposé)** restent à confirmer.

Voir aussi : le [modèle commun](modele.md), les [outils du serveur MCP](../mcp.md) et le [schéma 04](schemas.html).

Ce document dit où se placent les appels de modèles de vision dans Radianz : ce qu'on détecte, sur quelle entité, à quel moment du pipeline, ce que la détection écrit dans le modèle commun et comment elle alimente les index.

## Ce qu'on détecte, et ce qu'on ne détecte pas

| Objet | Entité porteuse | Comment | Cas d'usage |
|---|---|---|---|
| **Panneaux solaires en toiture** | Toiture | modèle YOLO de Radianz sur la BD ORTHO | solaire |
| **Panneaux solaires sur parking** (ombrières) | Parking | le même modèle YOLO, sur l'emprise du parking | solaire |
| **Végétation et sols imperméables** | Parcelle | **pas d'appel de modèle** : on lit CoSIA, la couverture du sol produite par l'IGN | foncier, solaire plus tard |

- **Sur un parking, on ne détecte que des panneaux.** Une ombrière, c'est des panneaux posés au-dessus d'un parking : il n'y a pas de classe `canopy` à part. On ne détecte ni le contour des parkings (il vient d'OpenStreetMap, [ADR-0004](../adr/0004-parkings-openstreetmap-couche-separee.md)), ni les arbres sur parking.
- **La végétation n'est pas un appel de modèle** dans la première version. [CoSIA](https://www.data.gouv.fr/datasets/cosia) est déjà produite par IA par l'IGN sur la BD ORTHO, en licence ouverte. Elle devient une source du mappage comme une autre. La couverture de l'Occitanie et le millésime par département restent à vérifier.
- **Écartés pour l'instant** : obstacles en toiture (CVC, lanterneaux), toitures en fibrociment ou végétalisées, stockage extérieur, arbres qui ombragent une toiture.

## À quel moment

**La détection ne tourne qu'à la demande, quand un agent appelle l'outil MCP `détecter`.** Radianz ne lance aucun calcul en lot de son côté, et il n'y a pas de seuil de surface : toute toiture et tout parking peuvent être passés au modèle.

| Qui | Quoi | Comment |
|---|---|---|
| **L'agent, objet par objet** | une toiture ou un parking | il appelle `détecter` sur un site, par exemple avant d'en parler au prospecteur |
| **L'agent, en lot** | une liste d'objets, par exemple le résultat d'une recherche | il appelle `détecter` avec la liste ; Radianz les traite à la suite |

- **Chaque détection est écrite dans le modèle commun** : la prochaine recherche, par n'importe quel agent, en profite. La couverture de la détection grandit avec l'usage.
- **Un objet jamais passé au modèle reste `unknown`** pour la détection. Le filtre « sans panneaux » de `rechercher` s'appuie alors sur les autres sources (OpenPVMapper) et sur les détections déjà faites ; l'agent peut lancer `détecter` sur la liste pour compléter.
- **Rafraîchir** : si la dernière détection d'un objet porte sur une image plus ancienne que la dernière BD ORTHO, `détecter` relance le modèle. Les anciennes détections sont gardées, ce qui permet de dater une pose ou un démontage entre deux images.

CoSIA, elle, n'est pas téléchargée : depuis le 5 décembre 2026, l'outil `enrichir` la lit à la demande dans le service d'images de la Géoplateforme, sur une parcelle ou une liste, et écrit les trois surfaces dans le modèle commun ([ADR-0007](../adr/0007-donnees-stockees-et-a-la-demande.md)).

## Ce que la détection écrit

### L'entité Détection : le brut

Chaque objet repéré par le modèle est une **Détection**. Elle garde tout ce qu'il faut pour redessiner l'image annotée :

| Attribut | Exemple |
|---|---|
| `detected_object` | `pv_panels` (seule classe en V1) |
| `geometry` | polygone des panneaux |
| `label` | classe renvoyée par le modèle, telle quelle |
| `confidence` | 0,87 |
| `model` | `radianz-yolo`, version |
| `image` | dalle BD ORTHO, résolution, date de prise de vue |
| `detected_at` | date de l'inférence |

Identifiant : `RZ:DET:<uuid>`. Lien vers la toiture ou le parking par intersection géométrique.

### Sur la toiture et le parking : trois faits

| Attribut | Valeurs | Calcul |
|---|---|---|
| `existing_pv` | `yes`, `no`, `unknown` | `yes` si au moins une détection recoupe l'objet ; `unknown` si l'objet n'a jamais été passé au modèle |
| `pv_area` | m² | surface de l'union des polygones de panneaux dans l'emprise |
| `pv_coverage` | 0 à 1 | `pv_area` / surface de la toiture ou du parking |

Chaque valeur est un fait sourcé, avec `method.type = "detected"`, la version du modèle et la date de l'image en `valid_at`.

`has_canopy` disparaît du parking : il est remplacé par ces trois attributs.

### Sur la parcelle : la couverture du sol

| Attribut | Source | Calcul |
|---|---|---|
| `vegetation_area` | CoSIA | surface des classes végétales dans la parcelle |
| `woody_area` | CoSIA | surface des feuillus, conifères et broussailles |
| `impervious_area` | CoSIA | surface des zones imperméables |

Ici `method.type = "observed"` : on lit une source publiée, on ne fait pas tourner de modèle.

### Ce qui n'est pas écrit dans le modèle commun

La **puissance existante** (kWc) n'est pas stockée : c'est un critère, calculé par le cas d'usage solaire à partir de `pv_area` ([ADR-0002](../adr/0002-modele-independant-des-cas-d-usage.md)).

## Plusieurs sources pour les mêmes panneaux

Pour une toiture, on aura OpenPVMapper, la détection Radianz, et plus tard des registres. **Chaque source reste un fait séparé**. L'index solaire calcule la valeur retenue avec une règle explicite :

| Situation | `existing_pv` retenu | Confiance |
|---|---|---|
| les sources concordent | leur valeur | `high` |
| une seule source | sa valeur | `medium` |
| les sources se contredisent | `to_check` | — |

La fiche d'un site montre toutes les sources. Un désaccord est une information pour le prospecteur : des panneaux posés ou démontés depuis la date de l'image, par exemple.

## Comment ça alimente les index

**Index solaire** (une ligne par toiture ou parking) :
- `existing_pv` (règle de concordance ci-dessus) et `pv_coverage` servent au filtre « sans panneaux » ou « peu équipé » ;
- surface encore libre = surface utile − `pv_area` ;
- puissance installable restante et puissance existante, calculées depuis ces surfaces ;
- date de l'image, pour que l'agent sache de quand date l'information.

**Index foncier** (une ligne par unité foncière) :
- `vegetation_area`, `woody_area` et `impervious_area` sommés sur les parcelles de l'unité foncière ;
- ils servent la part non bâtie, le repérage des friches et le futur critère de renaturation.

## Côté serveur MCP

- **`détecter`** (7e outil) : l'agent donne une toiture, un parking ou une liste de ces objets (c'est ainsi qu'un lot est possible). Radianz lance le modèle sur la dernière BD ORTHO si besoin, écrit le résultat dans le modèle commun, et renvoie les trois faits et l'image annotée.
- **`fiche`** : renvoie les faits de détection de chaque source et l'image annotée de la dernière détection. Elle ne lance pas le modèle : si l'objet n'a pas de détection, elle répond `existing_pv: unknown` et l'agent peut appeler `détecter`.
- **L'image annotée est générée à la demande** : extrait de la BD ORTHO centré sur l'objet, polygones et labels dessinés par-dessus. On ne stocke pas d'image par objet : les polygones suffisent, et l'image suit toujours la dernière détection.

## Où tourne le modèle

Le modèle YOLO est léger et tourne sur CPU : pas besoin de GPU. Le service de détection peut tourner sur le VPS, à côté du serveur MCP. Le temps de traitement d'une longue liste reste à mesurer.

## Licences

- Les détections Radianz sont des données propres. Selon les lignes directrices de l'OSMF, elles ne relèvent pas de l'ODbL, même quand elles portent sur un parking dont le contour vient d'OSM : elles y sont rattachées par référence, comme les autres attributs Radianz ([ADR-0004](../adr/0004-parkings-openstreetmap-couche-separee.md)).
- BD ORTHO et CoSIA : licences ouvertes de l'IGN, à archiver au téléchargement comme les autres sources.

## Questions ouvertes

1. Le coût et le temps d'un appel `détecter`, surtout sur une liste : faut-il le facturer comme `contacts`, et limiter la taille d'une liste ?
2. La couverture de CoSIA en Occitanie, et son millésime par département.
3. Dans les autres pays : la détection suppose une orthophoto ouverte, absente au Royaume-Uni et en Italie (voir le [mappage](mappage.md)).
