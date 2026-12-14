---
title: "Domaines avec caractères accentués (IDN)"
group: "Domaines et e-mails"
weight: 68
legacy: true
translationKey: "editorul-clasic/internationalized-domains"
---
Un **nom de domaine internationalisé (IDN)** contient au moins un caractère propre à l'alphabet d'une langue, par exemple des trémas. Chez Cabanova, vous pouvez enregistrer des domaines avec les caractères « ü », « ö » et « ä » (trémas) de l'alphabet allemand.

**Toutes les applications, comme les navigateurs et les logiciels de messagerie, ne gèrent pas correctement les domaines avec trémas.**

Par exemple, certains logiciels de messagerie ne peuvent pas envoyer ou recevoir de messages avec des adresses contenant des caractères propres à une langue. Certains navigateurs anciens ne peuvent pas afficher les sites dont le nom de domaine contient des trémas.

Nous vous conseillons d'utiliser un domaine internationalisé seulement comme domaine secondaire, redirigé vers le domaine principal, et un nom standard comme domaine principal.

**Exemple :**

Définissez **buecher.de** comme domaine principal.

Définissez **bücher.de** pour qu'il redirige vers le domaine principal.

Voir aussi [**comment définir le domaine principal**](../domaine-principal/).

**Quelques détails techniques**

Les noms de domaine sont encodés en ASCII (« American Standard Code for Information Interchange »). Les caractères spéciaux comme les trémas n'existent pas en anglais et ne font donc pas partie de l'ASCII. Les domaines ne pourraient donc pas contenir de caractères spéciaux. La solution est la norme IDN (« Internationalizing Domain Names ») : les noms de domaine non conformes à l'ASCII sont convertis en « chaînes ACE », interprétables en ASCII.

**Conséquences :**

Avec l'IDN, le nom de domaine et l'entrée DNS sont deux choses différentes.

**bücher.de** est le nom de domaine,

**xn--bcher-kva.de** est la chaîne ACE, et c'est elle qui est inscrite dans le DNS.

Pour des raisons techniques, la chaîne obtenue est plus longue de quelques caractères que le nom de domaine. Le nom `www.buecher.ch` compte sept caractères, mais la chaîne ACE correspondante en compte 13. Les domaines IDN peuvent compter jusqu'à 63 caractères.

Cabanova ne garantit pas que les domaines IDN fonctionnent avec des programmes comme les navigateurs et les logiciels de messagerie et décline toute responsabilité à ce sujet.
