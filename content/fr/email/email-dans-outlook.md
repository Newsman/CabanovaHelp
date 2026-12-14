---
title: "Comment configurer votre e-mail dans Outlook"
description: "Ajoutez votre adresse e-mail Cabanova à Outlook pour Windows ou Mac."
weight: 4
translationKey: "email/email-outlook"
---
Vous avez besoin de l'adresse e-mail, de son mot de passe et des [paramètres e-mail](email/parametres-email).

## Étapes

1. Ouvrez Outlook et choisissez **Fichier** › **Ajouter un compte** (sur Mac : **Outlook** › **Réglages** › **Comptes** › **+**).
2. Saisissez l'adresse e-mail et ouvrez **Options avancées** › **Me laisser configurer mon compte manuellement**.
3. Choisissez le type de compte **IMAP**.
4. **Courrier entrant :** serveur `imap.cabanova.com`, port **993**, chiffrement **SSL/TLS**.
5. **Courrier sortant :** serveur `smtp.cabanova.com`, port **465**, chiffrement **SSL/TLS**.
6. Saisissez le mot de passe de l'adresse e-mail et cliquez sur **Se connecter**.

Dans les anciennes versions d'Outlook, vérifiez dans les paramètres du serveur sortant (SMTP) que **Mon serveur sortant (SMTP) requiert une authentification** est coché, avec **Utiliser les mêmes paramètres que mon serveur de courrier entrant**.

> Vous recevez des e-mails mais ne pouvez pas en envoyer ? Vérifiez la case d'authentification ci-dessus et le port 465 avec SSL/TLS.
