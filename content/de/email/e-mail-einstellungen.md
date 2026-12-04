---
title: "E-Mail-Einstellungen für Handy und E-Mail-Programme"
description: "Server, Ports und Sicherheit, die Sie brauchen, um Ihre Cabanova-E-Mails auf dem Handy, in Outlook oder in einem anderen Programm zu lesen."
weight: 2
translationKey: "email/setari-email"
---
Verwenden Sie diese Einstellungen in jeder E-Mail-App: iPhone, Android, Outlook, Thunderbird und andere.

## Anmeldedaten

- **E-Mail-Adresse:** Ihre vollständige Adresse, zum Beispiel `kontakt@ihre-firma.de`
- **Benutzername:** ebenfalls die vollständige E-Mail-Adresse
- **Passwort:** das Passwort der E-Mail-Adresse (das beim [Erstellen der Adresse](email/e-mail-adresse-erstellen) gewählte)

## Posteingangsserver (empfohlen: IMAP)

- **IMAP:** `imap.cabanova.com`, Port **993**, Sicherheit **SSL/TLS**
- **POP3:** `pop.cabanova.com`, Port **995**, Sicherheit **SSL/TLS**

Wählen Sie **IMAP**, wenn Sie Ihre E-Mails auf mehreren Geräten lesen: Die Nachrichten bleiben auf dem Server und sind überall gleich. POP3 lädt die Nachrichten auf ein einziges Gerät herunter.

## Postausgangsserver (SMTP)

- **SMTP:** `smtp.cabanova.com`, Port **465**, Sicherheit **SSL/TLS**
- Aktivieren Sie **Postausgangsserver erfordert Authentifizierung** und verwenden Sie dieselben Daten wie beim Posteingang.

## Webmail

Sie können Ihre E-Mails auch direkt im Browser lesen, ohne Einstellungen: Klicken Sie unter **Mein Konto** › **Meine E-Mail-Konten** neben der Adresse auf **Webmail**.

> Sie empfangen E-Mails, können aber nicht senden? Fast immer fehlt der Haken für die Authentifizierung beim Postausgangsserver (SMTP).

Ausführliche Schritte: [auf dem Handy](email/e-mail-auf-dem-handy) und [in Outlook](email/e-mail-in-outlook).
