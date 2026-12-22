---
type: exclusions
hub: '[[Cibles]]'
source: analyse du 2026-12-22 à partir du site eazytraining.fr, du profil LinkedIn et des posts de la page Eazytraining
maj: '2026-12-22'
---

# Qui on ne cible pas, et comment filtrer

## 1. Exclus de la cible

| Exclu | Comment le repérer dans les données | Appliqué par |
|---|---|---|
| Concurrents | Secteur "Formation professionnelle" ou "E-learning", noms : Global Knowledge, ORSYS, Jedha, AFPA, DataScientest, OpenClassrooms | filtre secteur, puis relecture des noms |
| B2C | Non exclu : un éditeur qui vend aux particuliers reste dans la cible s'il a une équipe technique de 5 personnes ou plus | lecture de l'effectif technique |
| Pas décisionnaire | Titres : consultant, ingénieur, développeur, chargé de, assistant, stagiaire, alternant, freelance | exclusions du booléen |
| Trop grande | Plus de 5 000 salariés (Tier 1 : plus de 500) | filtre effectif |
| Trop petite | Moins de 10 salariés | filtre effectif |
| Recrutement et intérim | Secteur "Recrutement et placement", titres "Talent Acquisition", "Recruteur" | filtre secteur et booléen |

## 2. Exclus de la liste, même s'ils sont dans la cible

| Exclu | Comment le repérer | Appliqué par |
|---|---|---|
| Clients en cours | [à valider : où vit la liste de vos clients entreprises ?] | dédoublonnage contre le CRM |
| Déjà en discussion | Affaires ouvertes dans le CRM | dédoublonnage contre le CRM |
| Ne plus contacter | Liste de désinscription | à créer si elle n'existe pas |
| Doublons | Même URL LinkedIn ou même domaine d'entreprise | dédoublonnage avant envoi |

## 3. Comment trier une liste, dans l'ordre

1. Garder les décideurs de la cible.
2. Retirer les exclus de la cible.
3. Dédoublonner contre le CRM.
4. Donner un tier et trier par date du dernier signal.

## Recommandation

Garder les consultants et ingénieurs dans une liste séparée au lieu de les supprimer, parce qu'ils sont la cible du bootcamp en individuel et la source du signal le plus chaud ([[Signal_Salarie-inscrit-a-titre-personnel]]).

## Liens

<!-- gtm:liens -->
- **Signaux** : [[Signal_Salarie-inscrit-a-titre-personnel]]
<!-- gtm:liens-fin -->
