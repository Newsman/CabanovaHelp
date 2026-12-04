---
title: "Como configurar o e-mail no Outlook"
description: "Adicione o seu endereço de e-mail Cabanova ao Outlook para Windows ou Mac."
weight: 4
translationKey: "email/email-outlook"
---
Precisa do endereço de e-mail, da respetiva palavra-passe e das [definições de e-mail](email/definicoes-email).

## Passos

1. Abra o Outlook e escolha **Ficheiro** › **Adicionar Conta** (no Mac: **Outlook** › **Definições** › **Contas** › **+**).
2. Escreva o endereço de e-mail e abra **Opções avançadas** › **Permitir-me configurar a minha conta manualmente**.
3. Escolha o tipo de conta **IMAP**.
4. **Correio recebido:** servidor `imap.cabanova.com`, porta **993**, encriptação **SSL/TLS**.
5. **Correio enviado:** servidor `smtp.cabanova.com`, porta **465**, encriptação **SSL/TLS**.
6. Introduza a palavra-passe do endereço de e-mail e clique em **Ligar**.

Nas versões mais antigas do Outlook, verifique nas definições do servidor de envio (SMTP) que está marcado **O meu servidor de envio (SMTP) requer autenticação**, com **Utilizar as mesmas definições do servidor de receção**.

> Recebe e-mails mas não consegue enviar? Verifique a autenticação indicada acima e a porta 465 com SSL/TLS.
