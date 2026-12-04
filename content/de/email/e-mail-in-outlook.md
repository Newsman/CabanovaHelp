---
title: "So richten Sie Ihre E-Mail in Outlook ein"
description: "Fügen Sie Ihre Cabanova-E-Mail-Adresse zu Outlook für Windows oder Mac hinzu."
weight: 4
translationKey: "email/email-outlook"
---
Sie brauchen die E-Mail-Adresse, ihr Passwort und die [E-Mail-Einstellungen](email/e-mail-einstellungen).

## Schritte

1. Öffnen Sie Outlook und wählen Sie **Datei** › **Konto hinzufügen** (auf dem Mac: **Outlook** › **Einstellungen** › **Konten** › **+**).
2. Geben Sie die E-Mail-Adresse ein und öffnen Sie **Erweiterte Optionen** › **Ich möchte mein Konto manuell einrichten**.
3. Wählen Sie den Kontotyp **IMAP**.
4. **Eingehende E-Mail:** Server `imap.cabanova.com`, Port **993**, Verschlüsselung **SSL/TLS**.
5. **Ausgehende E-Mail:** Server `smtp.cabanova.com`, Port **465**, Verschlüsselung **SSL/TLS**.
6. Geben Sie das Passwort der E-Mail-Adresse ein und klicken Sie auf **Verbinden**.

Prüfen Sie in älteren Outlook-Versionen in den Einstellungen des Postausgangsservers (SMTP), dass **Der Postausgangsserver (SMTP) erfordert Authentifizierung** aktiviert ist, mit **Gleiche Einstellungen wie für Posteingangsserver verwenden**.

> Sie empfangen E-Mails, können aber nicht senden? Prüfen Sie den Authentifizierungs-Haken oben und Port 465 mit SSL/TLS.
