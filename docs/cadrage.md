# Cadrage du projet

Document vivant, rempli au fil des séances de cadrage. Chaque décision est datée dans le journal en bas de page.

## Vision

Rassembler les données publiques géographiques de plusieurs pays dans une seule couche de données, interrogeable en masse par des agents IA via un serveur MCP unique, et l'enrichir d'intelligence maison (vision par ordinateur, scores).

## Premier marché

**Cible** : les équipes de prospection solaire qui cherchent des toitures et des parkings d'entreprises à équiper (installateurs et développeurs photovoltaïques).

**Pays** : la France d'abord.

**Requête de référence**, celle que le produit doit savoir traiter en premier :

> « Toutes les toitures de plus de 1 000 m² et les parkings de plus de 1 500 m² sans panneaux, à moins de 5 km d'un poste source qui a de la capacité d'accueil, dont le propriétaire est une société, en Occitanie. Classées par puissance installable. »

Les seuils et la région sont des exemples ; la région pilote reste à choisir.

**Pourquoi ce marché**

1. **Preuve existante** : Radianz a déjà fait de la détection de panneaux et publié sur la prospection solaire B2B. Aucun concurrent étudié ne met en avant de vision par ordinateur (voir le [benchmark](benchmark.md)).
2. **Urgence réglementaire** : la loi APER oblige à équiper de panneaux les parkings existants de plus de 1 500 m², avec des échéances de 2026 à 2028.
3. **Cadre légal simple** : les propriétaires visés sont surtout des sociétés, identifiables avec le fichier des parcelles des personnes morales et Sirene, sans données nominatives sur des personnes physiques.
4. **Transposable à d'autres pays** : toiture, parking, réseau électrique et ensoleillement sont des critères communs à toute l'Europe, contrairement à la faisabilité au regard du PLU.
5. **Le tri de masse est le besoin central** : les prospecteurs veulent des listes de centaines de sites, pas une fiche à la fois.

**Écartés comme premier marché** (pas définitivement)

- **Promoteurs immobiliers** : concurrent installé (Kel Foncier), besoin de données sur les particuliers, règles d'urbanisme propres à chaque pays.
- **Développeurs d'agents IA** (le modèle de Mireye) : bon canal de distribution grâce au MCP, mais petits contrats et besoin d'une large couverture avant de payer.
- **Clients de l'agence** : chiffre d'affaires rapide, mais pas un produit.

## Critères de réussite

_En discussion._

## Risques et questions ouvertes

1. **Cible non validée par des clients** : aucun prospect réel n'a encore été cité.

## Journal des décisions

| Date | Décision |
|---|---|
| 2026-12-01 | Premier marché : la prospection solaire sur toitures et parkings d'entreprises, en France d'abord. |
