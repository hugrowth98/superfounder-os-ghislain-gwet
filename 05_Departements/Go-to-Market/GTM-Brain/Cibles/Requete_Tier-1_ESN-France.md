---
type: requete
statut: a-tester
hub: '[[Requetes-booleennes]]'
source: construite le 2026-12-22 avec le script construire_requete_salesnav.py
outil: sales-navigator
icp: '[[ICP_Tier-1_ESN-20-500]]'
volume: null
url: https://www.linkedin.com/sales/search/people?query=(filters%3AList((type%3ACURRENT_TITLE%2Cvalues%3AList((text%3A%2528%2522Practice%2520Manager%2522%2520OR%2520%2522Directeur%2520technique%2522%2520OR%2520%2522CTO%2522%2520OR%2520%2522Directeur%2520d%2527agence%2522%2520OR%2520%2522Directeur%2520des%2520op%25C3%25A9rations%2522%2520OR%2520%2522Responsable%2520formation%2522%2520OR%2520%2522Head%2520of%2520Cloud%2522%2520OR%2520%2522Head%2520of%2520DevOps%2522%2529%2520NOT%2520%2528%2522assistant%2522%2520OR%2520%2522stagiaire%2522%2520OR%2520%2522alternant%2522%2520OR%2520%2522freelance%2522%2520OR%2520%2522recruteur%2522%2529%2CselectionType%3AINCLUDED)))%2C(type%3AREGION%2Cvalues%3AList((id%3A105015875%2Ctext%3AFrance%2CselectionType%3AINCLUDED)))%2C(type%3ACOMPANY_HEADCOUNT%2Cvalues%3AList((id%3AC%2Ctext%3A11-50%2CselectionType%3AINCLUDED)%2C(id%3AD%2Ctext%3A51-200%2CselectionType%3AINCLUDED)%2C(id%3AE%2Ctext%3A201-500%2CselectionType%3AINCLUDED)))))&viewAllFilters=true
maj: '2026-12-22'
---

# Requête Tier 1 : décideurs d'ESN en France

## Constat

Champ Titre (poste actuel) :

```
("Practice Manager" OR "Directeur technique" OR "CTO" OR "Directeur d'agence" OR "Directeur des opérations" OR "Responsable formation" OR "Head of Cloud" OR "Head of DevOps") NOT ("assistant" OR "stagiaire" OR "alternant" OR "freelance" OR "recruteur")
```

Filtres : région France, effectif 11-50, 51-200, 201-500. L'URL du frontmatter ouvre cette recherche.

À ajouter à la main dans l'interface : Secteur "Services et conseil en informatique". L'identifiant de ce secteur n'a pas été résolu par le script.

## Recommandation

Découper par région (Île-de-France, Auvergne-Rhône-Alpes, Occitanie, Pays de la Loire) si le total dépasse 2 500 résultats, parce que Sales Navigator n'affiche pas au-delà.

Commencer par Lyon et sa région, parce que le siège d'Eazytraining y est et qu'une proximité géographique se dit en une ligne dans un message.

Volume : à lire dans Sales Navigator au premier lancement.

## Liens

<!-- gtm:liens -->
- **Campagnes** : [[ESN-qui-recrutent-DevOps]]
- **ICP (tiers)** : [[ICP_Tier-1_ESN-20-500]]
<!-- gtm:liens-fin -->
