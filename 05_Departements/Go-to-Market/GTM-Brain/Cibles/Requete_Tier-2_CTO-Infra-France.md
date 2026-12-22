---
type: requete
statut: a-tester
hub: '[[Requetes-booleennes]]'
source: construite le 2026-12-22 avec le script construire_requete_salesnav.py
outil: sales-navigator
icp: '[[ICP_Tier-2_Editeurs-PME-50-1000]]'
volume: null
url: ''
maj: '2026-12-22'
---

# Requête Tier 2 : CTO et responsables infrastructure en France

## Constat

Champ Titre (poste actuel) :

```
("CTO" OR "Chief Technology Officer" OR "Directeur technique" OR "Head of Infrastructure" OR "Head of Platform" OR "Head of Engineering" OR "Engineering Manager" OR "Responsable infrastructure" OR "Responsable production" OR "VP Engineering") NOT ("assistant" OR "stagiaire" OR "alternant" OR "freelance" OR "consultant" OR "recruteur")
```

Filtres : région France, effectif 51-200, 201-500, 501-1000. Secteurs à cocher : Développement de logiciels, Technologies et services de l'information. Exclure le secteur "Services et conseil en informatique", déjà couvert par le Tier 1.

## Recommandation

Ajouter le filtre "A changé de poste dans les 90 derniers jours" pour la première vague, parce qu'un CTO qui vient d'arriver fait l'état des compétences de son équipe dans ses premiers mois.

Volume : à lire dans Sales Navigator au premier lancement.

## Liens

<!-- gtm:liens -->
- **ICP (tiers)** : [[ICP_Tier-2_Editeurs-PME-50-1000]]
<!-- gtm:liens-fin -->
