# CabanovaHelp: reguli de lucru

Centrul de ajutor Cabanova (help.cabanova.com): Hugo + Pagefind, publicat automat pe GitHub Pages la push pe `main` (`.github/workflows/pages.yml`). Repo **public**. Răspunde în română, scurt; utilizatorul vrea lucru rapid și eficient, cu propuneri proactive.

- Editorul e white label: doar „editorul PRO” și „Cabanova”; numele furnizorului nu apare nicăieri (nici în cod sau comentarii); CI-ul oprește publicarea dacă apare.
- Limbi: RO e sursa, apoi en, de, fr, pt (`[languages]` în `hugo.toml`, `content/<limbă>`, `i18n/<limbă>.toml`). Traducerile au foldere și URL-uri traduse și sunt legate prin `translationKey` (calea articolului RO, de ex. `editorul-pro/mcp-ai`); butonul de limbă duce la traducerea paginii. Orice articol RO nou sau modificat se traduce în toate cele 4 limbi. Capturile pe limbă sunt în `static/img/editor/<limbă>/` (RO direct în `static/img/editor/`), făcute din demo cu interfața editorului în limba respectivă; textele citează butoanele exact ca în interfață. `editorul-vechi/` (legacy, EN) există doar sub `/ro/`; la căutare apare după PRO. Linkurile spre site-ul principal: `main:/<limbă>/<slug>` cu slugurile site-ului principal pe limba respectivă (footer: cheile `slug_*` din i18n).
- Conținut: editorul PRO (din FAQ-ul furnizorului, rescris, fără numele lui); domenii, cont, plăți din cabanova.com și vechiul help; email: doar strictul necesar din kb.newsman.ro. Nu inventa setări tehnice (servere, DNS): cere-le utilizatorului.
- Design: aceleași culori/fonturi ca site-ul nou (Figtree, Plus Jakarta Sans, #4376AB, hero #F2F6FB), header/footer minimale. Linkurile spre site-ul principal folosesc `params.main` (la lansarea cabanova.com nou: `https://www.cabanova.com`).
- Căutarea: Pagefind (`assets/help.js`); conținutul indexat e doar `<article data-pagefind-body>`. URL-urile vechi `/<slug>.html` sunt redirecționate din `layouts/404.html`.
- Toate URL-urile prin `relURL`/`RelPermalink` (site-ul poate rula într-un subfolder pe GitHub Pages).
- Imagini: doar poze (fără video), PNG în `static/img/editor/`, capturi din demo-ul editorului (`https://bldr.cabanova.com/v4.2/brand/1105840/?hosting_plan=shop`, limba Română, 1440×900). Linkurile de acces și codurile QR se blurează. MCP: dialogul **Partajează accesul → MCP (AI)**, server `https://bldr.cabanova.com/mcp`; articolul `editorul-pro/mcp-ai.md`, anunțat pe prima pagină (`layouts/partials/news.html`).
- Google Tag Manager: `params.gtm` (`GTM-TJWN5GZ`, containerul de pe cabanova.com), în `baseof.html`; `help.js` trimite evenimentele `search` și `help_feedback` prin `gtag` în dataLayer. SEO: titlu/descriere per pagină, Open Graph (imaginea implicită `static/img/og.png`, altfel prima poză din articol), JSON-LD (`layouts/partials/schema.html`), `robots.txt` cu sitemap după lansare.
- Test local: `hugo --minify -b http://localhost:8099/ -d /tmp/hp && npx pagefind --site /tmp/hp`, apoi Playwright (Chrome desktop + mobil). Capturi doar când contează aspectul.
- Commit-uri cu autorul utilizatorului (Florian Cosmin Mircea).

## Lansare pe help.cabanova.com

Decizie (Cătălin): la lansare, serverul Cabanova face **reverse proxy** de pe `help.cabanova.com` către GitHub Pages (`newsman.github.io/CabanovaHelp/`); DNS-ul rămâne la Cabanova, nu se pune CNAME spre GitHub. Atunci: în `pages.yml` se construiește cu `--baseURL https://help.cabanova.com/` (nu cu URL-ul de Pages), proxy-ul mapează `/` → `/CabanovaHelp/` și trebuie să transmită și răspunsurile 404 (redirecturile vechilor `/<slug>.html` sunt în 404.html). `params.noindex` devine `false`. `params.main` e `https://www.cabanova.com` (decizia lui Cosmin: cabnew26 nu apare nicăieri în help).

Configurație propusă pentru Caddy (serverul de pe help.cabanova.com), în PR-ul de lansare: rewrite `/` → `/CabanovaHelp/` (vechile `/CabanovaHelp/...` trec neschimbate, deci proxy-ul poate fi pornit înainte de merge) și `header_down Location` ca redirecturile GitHub să rămână pe help.cabanova.com.
