# JOBSNIPER

Système de recherche d'emploi construit comme un pipeline de données, avec un agent IA (Claude) comme opérateur : collecte des offres par API, dédoublonnage et stockage dans une base de suivi, génération des lettres par script, prise de contact via une chaîne d'outils d'enrichissement, et contrôle de chaque envoi par du code avant qu'il parte.

Ce dépôt présente l'architecture du système. Il ne contient aucune donnée d'entreprise, aucun contact et aucun résultat de candidature.

**Présentation en ligne : https://izimoney9.github.io/jobsniper/**

## Architecture

Cinq couches, chacune ne lisant que la sortie de la précédente :

1. **Sources** : API de recherche LinkedIn, ATS publics (Ashby GraphQL, Greenhouse JSON, Teamtailor), job boards finance et IA.
2. **Sélection** : liste d'exclusion de noms d'entreprise normalisés, filtre de niveau (junior), lecture de la fiche de poste et attribution d'un axe.
3. **Stockage** : une base de documents versionnée, un document par offre (clé `entreprise--poste`), huit statuts de suivi.
4. **Production** : lettres générées en PDF (une page, FR ou EN), formulaires préremplis dans le navigateur, envoi final fait par le candidat.
5. **Prise de contact** : deux contacts par entreprise, invitation LinkedIn après vérification de l'employeur, e-mail trouvé en cascade, brouillon, contrôles, envoi.

## Règles

- Le système ne soumet pas une candidature à la place du candidat.
- Rien n'est envoyé sans accord explicite, et chaque e-mail passe des contrôles automatiques (destinataire, prénom, objet, poste, pièces jointes, signature).
- Aucun compte créé, aucun mot de passe saisi par l'agent.
- Les lettres et messages ne contiennent que des expériences réelles.

## Autre projet

[CODEXTRAINING](https://izimoney9.github.io/codextraining/) : système de pilotage d'entraînement (Obsidian, Dataview, API WHOOP).
