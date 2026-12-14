---
title: "How to set up your email in Outlook"
description: "Add your Cabanova email address to Outlook for Windows or Mac."
weight: 4
translationKey: "email/email-outlook"
---
You need your email address, its password and the [email settings](email/email-settings).

## Steps

1. Open Outlook and choose **File** › **Add Account** (on Mac: **Outlook** › **Settings** › **Accounts** › **+**).
2. Type your email address and open **Advanced options** › **Let me set up my account manually**.
3. Choose the **IMAP** account type.
4. **Incoming mail:** server `imap.cabanova.com`, port **993**, encryption **SSL/TLS**.
5. **Outgoing mail:** server `smtp.cabanova.com`, port **465**, encryption **SSL/TLS**.
6. Enter your email password and click **Connect**.

In older versions of Outlook, check in the outgoing server (SMTP) settings that **My outgoing server (SMTP) requires authentication** is ticked, with **Use same settings as my incoming mail server**.

> Receiving emails but can't send? Check the authentication tick above and port 465 with SSL/TLS.
