---
title: "Paramètres e-mail pour téléphone et logiciels de messagerie"
description: "Les serveurs, ports et réglages de sécurité nécessaires pour lire vos e-mails Cabanova sur téléphone, dans Outlook ou dans un autre logiciel."
weight: 2
translationKey: "email/setari-email"
---
Utilisez ces paramètres dans n'importe quelle application de messagerie : iPhone, Android, Outlook, Thunderbird et autres.

## Identifiants

- **Adresse e-mail :** votre adresse complète, par exemple `contact@votre-entreprise.fr`
- **Nom d'utilisateur :** également l'adresse e-mail complète
- **Mot de passe :** le mot de passe de l'adresse e-mail (celui choisi lors de la [création de l'adresse](email/creer-adresse-email))

## Serveur de réception (recommandé : IMAP)

- **IMAP :** `imap.cabanova.com`, port **993**, sécurité **SSL/TLS**
- **POP3 :** `pop.cabanova.com`, port **995**, sécurité **SSL/TLS**

Choisissez **IMAP** si vous lisez vos e-mails sur plusieurs appareils : les messages restent sur le serveur et sont identiques partout. POP3 télécharge les messages sur un seul appareil.

## Serveur d'envoi (SMTP)

- **SMTP :** `smtp.cabanova.com`, port **465**, sécurité **SSL/TLS**
- Cochez **Le serveur d'envoi requiert une authentification** et utilisez les mêmes identifiants que pour la réception.

## Webmail

Vous pouvez aussi lire vos e-mails directement dans le navigateur, sans aucun réglage : dans **Mon compte** › **Mes comptes e-mail**, cliquez sur **Webmail** à côté de l'adresse.

> Vous recevez des e-mails mais ne pouvez pas en envoyer ? Il manque presque toujours la case d'authentification du serveur d'envoi (SMTP).

Étapes détaillées : [sur téléphone](email/email-sur-telephone) et [dans Outlook](email/email-dans-outlook).
