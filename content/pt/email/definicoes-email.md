---
title: "Definições de e-mail para telemóvel e programas de e-mail"
description: "Os servidores, portas e a segurança de que precisa para ler o e-mail Cabanova no telemóvel, no Outlook ou noutro programa."
weight: 2
translationKey: "email/setari-email"
---
Use estas definições em qualquer aplicação de e-mail: iPhone, Android, Outlook, Thunderbird e outras.

## Dados de acesso

- **Endereço de e-mail:** o seu endereço completo, por exemplo `contacto@a-sua-empresa.pt`
- **Nome de utilizador:** também o endereço de e-mail completo
- **Palavra-passe:** a palavra-passe do endereço de e-mail (a escolhida ao [criar o endereço](email/criar-endereco-email))

## Servidor de receção (recomendado: IMAP)

- **IMAP:** `imap.cabanova.com`, porta **993**, segurança **SSL/TLS**
- **POP3:** `pop.cabanova.com`, porta **995**, segurança **SSL/TLS**

Escolha **IMAP** se lê o e-mail em vários dispositivos: as mensagens ficam no servidor e vê-as iguais em todo o lado. O POP3 descarrega as mensagens para um único dispositivo.

## Servidor de envio (SMTP)

- **SMTP:** `smtp.cabanova.com`, porta **465**, segurança **SSL/TLS**
- Marque **O servidor de envio requer autenticação** e use os mesmos dados que na receção.

## Webmail

Também pode ler o e-mail diretamente no navegador, sem nenhuma definição: em **A minha conta** › **As minhas contas de e-mail**, clique em **Webmail** ao lado do endereço.

> Recebe e-mails mas não consegue enviar? Quase sempre falta marcar a autenticação no servidor de envio (SMTP).

Passos detalhados: [no telemóvel](email/email-no-telemovel) e [no Outlook](email/email-no-outlook).
