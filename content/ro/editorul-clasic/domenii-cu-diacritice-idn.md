---
title: "Domenii cu diacritice (IDN)"
group: "Domenii și email"
weight: 68
legacy: true
translationKey: "editorul-clasic/internationalized-domains"
---
Un **nume de domeniu internaționalizat (IDN)** conține cel puțin un caracter dintr-un alfabet specific unei limbi, de exemplu umlauturi. La Cabanova poți înregistra domenii cu caracterele „ü”, „ö” și „ä” (umlauturi) din alfabetul german.

**Nu toate aplicațiile, cum ar fi browserele și programele de email, lucrează corect cu domeniile care conțin umlauturi.**

De exemplu, unele programe de email nu pot trimite sau primi mesaje la adrese cu caractere specifice unei limbi. Unele browsere mai vechi nu pot afișa site-uri cu umlauturi în nume.

Îți recomandăm să folosești domeniul internaționalizat doar ca domeniu secundar, care trimite la domeniul principal, iar ca domeniu principal să folosești un nume standard.

**Exemplu:**

Setează **buecher.de** ca domeniu principal.

Setează **bücher.de** să trimită la domeniul principal.

Vezi și [**cum setezi domeniul principal**](../domeniul-principal/).

**Câteva detalii tehnice**

Numele de domenii se codifică standard în ASCII („American Standard Code for Information Interchange”). Caracterele speciale, cum ar fi umlauturile, nu se folosesc în engleză, deci nu fac parte din ASCII. Asta ar însemna că domeniile nu pot conține caractere speciale. Problema o rezolvă standardul IDN („Internationalizing Domain Names”): domeniile care nu respectă standardul ASCII sunt transformate în „șiruri ACE”, care pot fi interpretate în ASCII.

**Consecințe:**

La IDN, numele domeniului și înregistrarea din DNS sunt două lucruri diferite.

**bücher.de** este numele domeniului,

**xn--bcher-kva.de** este șirul ACE, iar acesta e trecut în DNS.

Din motive tehnice, șirul rezultat e cu câteva caractere mai lung decât numele domeniului. Numele `www.buecher.ch` are șapte caractere, dar șirul ACE corespunzător are 13. Domeniile IDN pot avea cel mult 63 de caractere.

Cabanova nu garantează că domeniile IDN funcționează corect cu programe precum browserele și aplicațiile de email și nu își asumă nicio răspundere în această privință.
