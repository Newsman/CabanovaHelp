---
title: "Comment modifier votre site depuis Claude, ChatGPT ou Grok (MCP)"
description: "L'éditeur PRO dispose d'un serveur MCP : connectez votre assistant IA préféré et dites-lui dans le chat ce qu'il faut changer sur votre site."
weight: 1
news: true
translationKey: "editorul-pro/mcp-ai"
---
**Nouveau :** l'éditeur PRO dispose d'un **serveur MCP**. En bref, vous connectez votre assistant IA (Claude, ChatGPT, Grok ou tout autre assistant compatible MCP) à votre site et vous lui dites dans le chat ce que vous voulez changer. L'assistant fait les modifications directement dans l'éditeur, vous vérifiez et vous publiez.

## Ce que l'assistant IA peut faire

- ajouter, renommer ou supprimer des pages ;
- écrire et modifier des textes, titres, boutons et le menu ;
- ajouter des images, galeries, formulaires, cartes et vidéos ;
- changer les couleurs, les polices et les styles du site ;
- démarrer le site à partir d'un modèle, si la page est vide ;
- ajouter des produits à la boutique et des articles au blog.

La publication reste entre vos mains : l'assistant ne publie pas le site. Après avoir vérifié les modifications, cliquez sur **Publier** dans l'éditeur.

## Étape 1 : activez MCP dans l'éditeur

1. Ouvrez votre site dans l'éditeur PRO.
2. Cliquez sur **Partager l’accès** dans la barre du haut de l'éditeur.

   ![Le bouton Partager l’accès dans la barre du haut de l'éditeur (interface en anglais)](/static/img/editor/en/bara-partajeaza.png)

3. Choisissez l'onglet **MCP (IA)** et cochez **Ajoutez un connecteur MCP personnalisé dans vos paramètres d'IA**.
4. L'éditeur affiche tout ce dont vous avez besoin, chaque élément avec un bouton de copie :
   - l'**adresse du serveur MCP** : `https://bldr.cabanova.com/mcp` ;
   - le **message pour le chat**, avec le lien d'accès à votre site.

![L'onglet MCP (IA) de la fenêtre Partager l’accès](/static/img/editor/fr/mcp-dialog.png)

## Étape 2 : ajoutez le connecteur dans votre assistant IA

L'adresse du serveur MCP s'ajoute une seule fois dans chaque assistant.

### Claude

1. Dans Claude (sur le web ou dans l'application), ouvrez **Customize → Connectors**.
2. Cliquez sur **Add custom connector**.
3. Saisissez un nom, par exemple `Cabanova`, et collez l'adresse du serveur MCP.
4. Cliquez sur **Add**.

Avec l'offre gratuite de Claude, vous pouvez ajouter un connecteur personnalisé.

### ChatGPT

1. Ouvrez **Settings → Apps → Advanced settings** et activez le **Developer mode**.
2. Cliquez sur **Create app**, donnez-lui un nom et collez l'adresse du serveur MCP.

Le Developer mode n'est pas disponible avec toutes les offres ChatGPT. Vérifiez les paramètres de votre compte.

### Grok et autres assistants

Cherchez dans les paramètres la section des connecteurs ou **serveurs MCP** et ajoutez un nouveau serveur (distant / HTTP) avec la même adresse.

> Les menus des assistants IA changent souvent. Si vous ne trouvez pas exactement ces noms, cherchez « connector » ou « MCP » dans leurs paramètres.

## Étape 3 : indiquez-lui quel site modifier

Dans une nouvelle conversation, collez le **message pour le chat** copié depuis l'éditeur (il commence par « Utilisez MCP pour vous connecter au constructeur via URL »). Ainsi, l'assistant sait sur quel site il travaille. Ensuite, dites-lui ce que vous voulez, comme à un collègue :

- « Remplace le titre de la page d'accueil par Cosmétiques naturels. »
- « Ajoute une page Tarifs avec trois formules : Basic, Standard et Premium. »
- « Réécris les textes de la page À propos sur un ton plus chaleureux. »
- « Mets les boutons en vert et utilise une police plus moderne pour les titres. »

Si l'éditeur est ouvert en même temps et que vous ne voyez pas encore les modifications, rechargez la page (**F5**).

## Sécurité

Le lien du message donne un accès en modification à votre site à toute personne qui le possède, exactement comme l'[accès par lien](editeur-pro/partager-acces).

- Envoyez-le uniquement à votre assistant IA. Ne le publiez pas et ne le transmettez pas à d'autres personnes.
- Quand vous avez terminé, décochez l'option dans l'onglet **MCP (IA)**. Le lien ne fonctionne plus et l'assistant perd l'accès. La fois suivante, cochez-la à nouveau et copiez le nouveau message.
- L'option MCP et l'accès par lien de l'onglet **Lien** vont ensemble : si vous désactivez l'un, l'autre est désactivé aussi.
- Vérifiez tout ce que l'assistant a modifié avant de publier.

> Astuce : avant de grosses modifications, faites une sauvegarde via **Publier ▾ → Sauvegarder/Restaurer** (selon votre offre). Voir aussi [que faire si vous avez cassé quelque chose](editeur-pro/restaurer-site).

## Vous préférez rester dans l'éditeur ?

L'éditeur PRO a aussi son propre assistant IA, sans aucune configuration : l'onglet **Assistant IA** du panneau de droite. Le bouton **Poser une question (IA)** de la barre du haut ouvre un chat où vous pouvez demander comment faire quelque chose dans l'éditeur.

![L'onglet Assistant IA dans le panneau de droite de l'éditeur](/static/img/editor/fr/asistent-ai.png)
