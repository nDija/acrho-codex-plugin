---
name: acrho
description: Consulter les courses, classements, statistiques et résultats ACRHO, y compris les données du compte connecté.
---

Utilise les outils du serveur MCP ACRHO (lecture seule) pour répondre aux demandes de données. Réponds dans la langue de l'utilisateur.

## Identifiants
- La plupart des outils prennent une année (`year`).
- `my_vdot` et `my_achievements` prennent un `seasonId`, pas une année : appelle d'abord `seasons` et reprends l'`id` de l'année voulue.
- `results` prend un `routeId` (ou un `raceId`, qui résout vers le parcours de challenge) : appelle `races` pour l'année et reprends `routes[].routeId` (pas l'`id` de la course). Une course peut avoir plusieurs parcours.
- `runner` prend un `runnerId`. Il n'existe pas de recherche par nom ; si le coureur n'est pas classé, les champs sont `null` (pas d'erreur).

## Saison par défaut
L'année en cours peut être une saison ouverte sans résultats (début d'année, intersaison). Dans ce cas, propose la dernière saison clôturée et précise laquelle tu utilises.

## Limites
- `standings` donne le top 10 et le total ; `results` donne le top 20 et le total. Ne présente pas ces extraits comme complets.
- Une course `CANCELLED` n'a pas eu lieu : exclue-la des totaux.

## Données personnelles
Les outils `my_*` exigent une clé API. En cas d'échec d'authentification, indique qu'il faut configurer la clé dans la configuration du client. Ne demande jamais à l'utilisateur de la coller dans la conversation.

## Présentation
Tableaux courts pour les classements, distances en km, dates au format français. Pour un bilan de saison : participations, rang, points, puis évolution.

