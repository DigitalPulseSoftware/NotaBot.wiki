## Description

Le module `userinfo` affiche des informations sur un membre du serveur ou sur un utilisateur discord.

## Utilisation

La commande s'utilise ainsi:

`<prefix>userinfo [discord_id]`

Lorsque l'argument `discord_id` n'est pas fournit, l'identifiant du compte qui a executé la commande est utilisé. Il est possible d'utiliser un identifiant ou une mention en paramètre.

## Détails

Les informations affichées pour un membre sont:

- L'identifiant discord
- Le nom complet (pseudo)
- Le surnom (pseudo sur le serveur)
- L'image de profil
- Le status de présence
- La date de création du compte
- La date à laquelle le compte a rejoint le serveur
- Les rôles que possède ce compte
- L'ordre d'arrivée relative sur le serveur

> [!NOTE]
> L'ordre d'arrivée affiché est relative aux autres membres et dépend de la dernière date d'arrivée sur le serveur.

> [!IMPORTANT]
> Pour afficher le status de présence, le bot a besoin de la permission "Presence Intent".

Les informations affichées pour un utilisateur sont:

- L'identifiant discord
- Le nom complet (pseudo)
- La date de création du compte