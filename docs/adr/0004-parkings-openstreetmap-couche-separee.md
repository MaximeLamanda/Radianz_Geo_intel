# Les parkings viennent d'OpenStreetMap, dans une couche séparée publiée sous ODbL

**Statut** : accepté le 2 décembre 2026.

OpenStreetMap est la seule source de parkings qui couvre tous les pays, et ses tags (type, capacité, places de recharge, gestionnaire, accès) sont utiles au tri. Sa licence ODbL impose de publier toute couche qui mélange des parkings OSM avec une autre source. Les contours de parkings viennent donc uniquement d'OSM, dans une couche publiée sous ODbL. Les attributs de Radianz (propriétaire, occupant, ombrière détectée, puissance installable) y sont rattachés par référence et ne sont pas publiés. Les parkings repérés par la détection mais absents d'OSM sont ajoutés à OSM ou rangés dans une couche de détections, elle aussi publiée sous ODbL. Un juriste valide ce montage avant la mise en production.

**Alternatives écartées** : mélanger OSM avec la BD TOPO et la Géoplateforme, ce qui oblige à publier toute la couche ; se passer d'OSM, ce qui prive de ses tags et de sa couverture multi-pays.
