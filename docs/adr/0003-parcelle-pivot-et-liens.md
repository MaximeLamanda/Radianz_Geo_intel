# La parcelle est le pivot des jointures ; les sites naissent des liens entre parcelles

**Statut** : accepté le 1er décembre 2026.

En France, presque toutes les données se rattachent à la parcelle par sa référence cadastrale (IDU) : propriétaires personnes morales, ventes (DVF), permis (Sitadel), zonages et servitudes. C'est aussi l'unité de travail de Kel Foncier et, au Royaume-Uni, celle de Searchland, sous la forme du titre de propriété.

## Décision

- **La parcelle est le pivot des jointures.** Les faits sur le foncier, le droit et l'urbanisme s'y rattachent.
- **Les objets physiques restent des entités à part entière** : bâtiments, toitures, parkings. Ils sont reliés aux parcelles avec la part de leur surface sur chacune, et ne deviennent pas des attributs de la parcelle. Une parcelle de zone d'activités peut porter huit bâtiments, dont deux seulement ont des panneaux.
- **Deux parcelles sont liées quand elles partagent quelque chose** : un bâtiment, un parking, un propriétaire, une limite. Le lien passe par l'objet partagé ; il n'est pas stocké deux à deux. Sinon, une organisation qui possède 3 000 parcelles créerait 4,5 millions de liens.
- **Un site est un assemblage de parcelles et d'objets**, selon une règle propre à chaque cas d'usage ([ADR-0002](0002-modele-independant-des-cas-d-usage.md)) :
  - foncier : l'unité foncière, c'est-à-dire les parcelles contiguës d'un même propriétaire, étendue aux parcelles qui portent un même bâtiment ;
  - solaire : la toiture ou le parking, avec les parcelles qu'il recouvre et leurs propriétaires.
- **Le portefeuille d'une organisation** est l'ensemble de ses parcelles, contiguës ou non.

## Conséquences

- Une référence cadastrale change quand la parcelle est divisée ou fusionnée. Il faut garder la **filiation** entre millésimes, pour que les ventes et les permis enregistrés sous l'ancienne référence suivent la parcelle.
- L'unité foncière et le portefeuille ne se calculent que pour les organisations : les parcelles des particuliers restent sans propriétaire identifié.

## Alternative écartée

Faire de la parcelle une fiche plate qui porte tout, comme Mireye. C'est simple, mais on perd le détail par toiture et par parking dont le solaire a besoin.
