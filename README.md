# Centrul de ajutor Cabanova

![help.cabanova.com](.github/banner.png)

Sursa pentru **[help.cabanova.com](https://help.cabanova.com)**, în 5 limbi: RO, EN, DE, FR, PT. Când modifici ceva pe `main`, site-ul se publică automat în aproximativ un minut (tab-ul **Actions**).

## Cum modifici un articol

1. Deschide pe GitHub fișierul `content/<limbă>/<categorie>/<articol>.md`.
2. Apasă ✏️, modifici textul și apeși **Commit changes**.

Româna e limba sursă. Dacă modifici un articol în română, actualizezi și traducerile lui.

## Articol nou

Pentru un articol nou, creezi fișierul `content/ro/<categorie>/<nume-scurt>.md`:

```markdown
---
title: "Titlul articolului"
description: "O frază care apare sub titlu și în Google."
weight: 3                                 # ordinea în categorie
translationKey: "<categorie>/<nume-scurt>" # leagă traducerile între ele
---
Textul articolului, cu ## subtitluri, liste, **bold**,
[link spre alt articol](alt-articol), ![descriere](img/editor/poza.png)

> Sfat: apare într-un chenar evidențiat.
```

În celelalte limbi, articolul tradus primește același `translationKey`.

## Reguli scurte

- Editorul se numește doar **editorul PRO** sau **Cabanova**. Numele furnizorului nu apare nicăieri; dacă apare, verificarea automată oprește publicarea.
- Folosim doar poze (PNG), fără video.
- Textele interfeței (butoane, meniu, footer) sunt în `i18n/<limbă>.toml`.
- Regulile complete și deciziile luate sunt în [`CLAUDE.md`](CLAUDE.md).
