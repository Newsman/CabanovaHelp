---
title: "Domains mit Umlauten (IDN)"
group: "Domains und E-Mail"
weight: 68
legacy: true
translationKey: "editorul-clasic/internationalized-domains"
---
Ein **internationalisierter Domainname (IDN)** enthält mindestens ein Zeichen aus einem sprachspezifischen Alphabet, z. B. Umlaute. Bei Cabanova können Sie Domains mit „ü“, „ö“ und „ä“ registrieren.

**Nicht alle Anwendungen wie Browser und E-Mail-Programme kommen mit Umlaut-Domains richtig zurecht.**

Manche E-Mail-Programme können zum Beispiel keine Nachrichten an Adressen mit sprachspezifischen Zeichen senden oder von ihnen empfangen. Manche ältere Browser können Websites mit Umlauten im Domainnamen nicht anzeigen.

Wir empfehlen, eine internationalisierte Domain nur als Zweitdomain zu nutzen, die auf die Hauptdomain weiterleitet, und als Hauptdomain einen Standardnamen zu verwenden.

**Beispiel:**

Legen Sie **buecher.de** als Hauptdomain fest.

Legen Sie fest, dass **bücher.de** auf die Hauptdomain weiterleitet.

Lesen Sie auch, [**wie Sie die Hauptdomain festlegen**](../primary-domain/).

**Einige technische Details**

Domainnamen werden standardmäßig in ASCII („American Standard Code for Information Interchange“) kodiert. Sonderzeichen wie Umlaute kommen im Englischen nicht vor und gehören daher nicht zu ASCII. Domains könnten also eigentlich keine Sonderzeichen enthalten. Die Lösung ist der Standard IDN („Internationalizing Domain Names“): Domainnamen, die nicht dem ASCII-Standard entsprechen, werden in „ACE-Strings“ umgewandelt, die in ASCII interpretiert werden können.

**Folgen:**

Bei IDN sind Domainname und DNS-Eintrag zwei verschiedene Dinge.

**bücher.de** ist der Domainname,

**xn--bcher-kva.de** ist der ACE-String, und dieser wird im DNS eingetragen.

Aus technischen Gründen ist die umgewandelte Zeichenfolge einige Zeichen länger als der Domainname. Der Name `www.buecher.ch` hat sieben Zeichen, der zugehörige ACE-String 13. IDN-Domains können bis zu 63 Zeichen lang sein.

Cabanova garantiert nicht, dass IDN-Domains mit Programmen wie Browsern und E-Mail-Anwendungen funktionieren, und übernimmt dafür keine Haftung.
