# Benchmark : plateformes de données foncières et géographiques

Relevé du 1er décembre 2026 sur les sites publics des éditeurs. Les chiffres cités sont des **déclarations commerciales, non vérifiées**.

## Comparatif

| | **Radianz** (nous) | **Mireye** | **Searchland** | **Kel Foncier** |
|---|---|---|---|---|
| **Pays couverts** | France | États-Unis | Angleterre, Écosse, Pays de Galles | France |
| **Accès** | API et MCP, clé gratuite | API, MCP, agent conversationnel, console web | Application cartographique, API, MCP | Application cartographique, CRM, appli mobile |
| **Cible affichée** | Agents IA et ceux qui les construisent ; blog orienté prospection solaire B2B | Concepteurs d'agents ; recherche de sites (data centers, bornes de recharge, stockage, solaire) ; immobilier commercial | Agents fonciers, promoteurs, ENR et stockage, immobilier commercial, bailleurs | Promoteurs, bailleurs sociaux, ENR, aménageurs, marchands de biens, immobilier d'entreprise |
| **Volume annoncé** | 100 M+ parcelles, 11+ sources | 160 M+ parcelles avec propriétaires, 600+ attributs, 100+ sources, 50 M+ permis | 28 M+ titres de propriété, « 200+ sources » | PLU des 35 000 communes, 250 réglementations |
| **Recherche à grande échelle** | Promise : « Trouvez n'importe quelle parcelle de France en une phrase » | Recherche par État, 100 résultats par page, traitement par lots, tâches asynchrones | Filtres à l'échelle nationale, recherches sauvegardées, tableaux de projets | Recherche multicritère (50+ critères), alertes d'opportunités |
| **IA** | Langage naturel via MCP ; détection de panneaux citée dans le blog | Agent multi-étapes, langage naturel → filtres, temps de trajet ; pas de vision | « Ask AI » (langage naturel → filtres), résumés de dossiers d'urbanisme | Aucune. Faisabilité calculée par 7 ex-instructeurs de permis, contrôle par 30 cartographes |
| **Propriétaires** | « Pas de données nominatives sur des personnes physiques » | Inclus | Titres du Land Registry, registre des sociétés (Companies House) | Nom, coordonnées, occupants (bases « publiques et privées ») |
| **Prix** | Non publié ; « 500 appels / mois » affiché | Gratuit (10 $ de crédit), 49 $/mois, 199 $/mois, plus paiement à l'usage : 0,20 $ la page de 100 résultats, 0,02 $ par enrichissement | À partir de 195 £/mois par licence, engagement 12 mois | Non publié ; essai gratuit de 48 h |
| **Signes de traction** | Aucun client nommé | Soutenu par Y Combinator ; logos clients | « 2 000 utilisateurs », ISO 27001 | 10 ans ; témoignages Nexity, Vinci Immobilier, Marignan |

## Observations

1. **Radianz reprend la structure produit de Mireye** : les trois appels search / enrich / proximity, la promesse « du contexte réel pour vos agents », la clé gratuite. Mireye ne couvre que les États-Unis.
2. **Aucun des trois concurrents n'est multi-pays.** Chacun s'appuie à fond sur les données d'un seul pays.
3. **Aucun ne met en avant de vision par ordinateur** sur les pages lues. Mireye et Searchland misent sur la traduction du langage naturel en filtres.
4. **Searchland et Kel Foncier vendent un outil de travail complet** : carte, CRM, courriers aux propriétaires. Mireye vend la donnée à l'appel, avec à part un service de recherche de sites sur devis.
5. **Le site Radianz mélange deux offres** : la plateforme de données (page d'accueil) et une agence IA et web (pages contact et blog).
6. **Le site promet déjà** 100 M+ parcelles, 11+ sources, 500 appels par mois et une « première réponse en 2 minutes ». Le dépôt Radianz_Geo_intel est vide à ce jour.

## Pages consultées

- Radianz : https://radianz.tech/fr (accueil, contact, articles, article « prospection solaire B2B 2026 »). Les pages d'études de cas (`/fr/case-studies/solar-detection` et autres) renvoyaient une erreur 404.
- Mireye : https://www.mireye.com/ (accueil, pricing, products/agent, products/search, about, llms.txt)
- Searchland : https://searchland.co.uk/ (accueil, pricing, features/site-sourcing-workflow, api, mcp, features/ownership-data)
- Kel Foncier : https://www.kelfoncier.com/ (accueil, logiciel, faq, promoteur-immobilier)
