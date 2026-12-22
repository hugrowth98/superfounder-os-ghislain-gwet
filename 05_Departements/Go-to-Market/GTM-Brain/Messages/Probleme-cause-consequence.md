---
type: pcc
hub: '[[GTM-Brain/Messages/Messages|Messages]]'
source: analyse du 2026-12-22 à partir du site eazytraining.fr, du profil LinkedIn et des posts de la page Eazytraining
maj: '2026-12-22'
---

# Problème, cause, conséquence

Un tableau par tier d'ICP, à poser avant chaque campagne et chaque call. Les symptômes entre guillemets viennent des sources publiques. Les autres sont des hypothèses à confirmer en appel.

## Tier 1 : ESN et cabinets de conseil IT

| Ce qu'il dit (symptôme) | Vrai problème | Cause | Conséquences si rien ne change | Importance |
|---|---|---|---|---|
| "J'avais un profil junior mais on m'attribuait des missions séniors" (page Coaching, côté consultant) | Des consultants placés sur des missions DevOps avant d'en avoir le niveau | Les demandes clients en Kubernetes et Terraform arrivent plus vite que les profils | Contrat non reconduit chez le client, consultant sorti de mission (cas décrits page Coaching) | haute |
| "Je n'arrive pas à staffer mes postes DevOps" (hypothèse) | Le recrutement ne suit pas, alors que des profils système et développement sont déjà dans l'effectif | Aucun parcours interne pour faire passer un administrateur système au DevOps | Appels d'offres perdus, missions refusées | haute |
| "On les a envoyés en formation, ça n'a rien changé" (cas du salarié d'ESN, page Coaching) | Une formation courte sans pratique ne tient pas une fois en mission | Format de 2 à 5 jours, sans projet ni suivi | Budget formation dépensé, même difficulté chez le client | moyenne |
| "Je ne peux pas les sortir de mission" (hypothèse) | Former coûte des jours non facturés | Les stages ont lieu en journée | La formation est repoussée de trimestre en trimestre | haute |

## Tier 2 : éditeurs, PME et ETI

| Ce qu'il dit (symptôme) | Vrai problème | Cause | Conséquences si rien ne change | Importance |
|---|---|---|---|---|
| "Vos équipes manquent de bande passante ou de maîtrise sur les technologies Cloud et DevOps modernes" (post du 09/10/2026) | L'équipe en place ne maîtrise pas la plateforme vers laquelle l'entreprise migre | Administrateurs système formés avant Kubernetes et l'infrastructure as code | Migration qui glisse, dépendance à un prestataire | haute |
| "Kubernetes vous semble encore flou ou trop complexe ?" (post du 15/09/2026) | La connaissance de la plateforme repose sur une ou deux personnes | Apprentissage sur le tas, sans parcours | Incident de production quand ces personnes sont absentes | moyenne |

## Tier 3 : Afrique francophone

| Ce qu'il dit (symptôme) | Vrai problème | Cause | Conséquences si rien ne change | Importance |
|---|---|---|---|---|
| "Nous manquons de profils Cloud formés localement" (hypothèse) | Peu d'offres de formation DevOps en français aux horaires et aux prix locaux | Les organismes européens facturent en euros et en journée | Recours à des prestataires étrangers, départ des talents | [à valider] |

## Recommandation

Ouvrir chaque appel Tier 1 par la première ligne du tableau, racontée du point de vue du consultant, parce que c'est l'histoire d'origine d'Eazytraining et qu'un manager d'ESN reconnaît la situation avant qu'on lui parle de formation.
