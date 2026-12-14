---
title: "Domínios com caracteres especiais (IDN)"
group: "Domínios e e-mail"
weight: 68
legacy: true
translationKey: "editorul-clasic/internationalized-domains"
---
Um **nome de domínio internacionalizado (IDN)** contém pelo menos um carácter próprio do alfabeto de uma língua, por exemplo tremas. Na Cabanova pode registar domínios com os caracteres «ü», «ö» e «ä» (tremas) do alfabeto alemão.

**Nem todas as aplicações, como browsers e programas de e-mail, lidam bem com domínios com tremas.**

Por exemplo, alguns programas de e-mail não conseguem enviar ou receber mensagens com endereços que contêm caracteres próprios de uma língua. Alguns browsers antigos não conseguem mostrar sites com tremas no nome do domínio.

Recomendamos usar um domínio internacionalizado só como domínio secundário, redirecionado para o domínio principal, e um nome normal como domínio principal.

**Exemplo:**

Defina **buecher.de** como domínio principal.

Defina **bücher.de** para redirecionar para o domínio principal.

Veja também [**como definir o domínio principal**](../dominio-principal/).

**Alguns detalhes técnicos**

Os nomes de domínio são codificados em ASCII («American Standard Code for Information Interchange»). Os caracteres especiais, como os tremas, não existem em inglês, por isso não fazem parte do ASCII. Assim, os domínios não poderiam ter caracteres especiais. A solução é a norma IDN («Internationalizing Domain Names»): os nomes de domínio que não respeitam o ASCII são convertidos em «cadeias ACE», interpretáveis em ASCII.

**Consequências:**

Com IDN, o nome de domínio e o registo no DNS são duas coisas diferentes.

**bücher.de** é o nome de domínio,

**xn--bcher-kva.de** é a cadeia ACE, e é esta que fica registada no DNS.

Por razões técnicas, a cadeia resultante tem mais alguns caracteres do que o nome de domínio. O nome `www.buecher.ch` tem sete caracteres, mas a cadeia ACE correspondente tem 13. Os domínios IDN podem ter até 63 caracteres.

A Cabanova não garante que os domínios IDN funcionem com programas como browsers e aplicações de e-mail e não assume qualquer responsabilidade a este respeito.
