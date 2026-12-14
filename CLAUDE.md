# CabanovaHelp: reguli și decizii

Centrul de ajutor Cabanova, **live pe https://help.cabanova.com din 14.12.2026**. Hugo 0.169 extended + Pagefind 1.6. Un push pe `main` publică automat pe GitHub Pages (`.github/workflows/pages.yml`, ~1 min). Repo **public**: nu pune aici date de clienți, parole sau linkuri de acces.

Lucrăm cu Cosmin (Florian Cosmin Mircea), care scrie cu AI. Cătălin e șeful; el administrează serverul (Caddy) și ia deciziile de lansare. Răspunde în română, pe scurt, și propune singur îmbunătățiri. Commit-urile au autor `Florian Cosmin Mircea <105228071+cosminflrn@users.noreply.github.com>`. Folosim o singură ramură, `main`.

## Găzduire și lansare

- `help.cabanova.com` e un reverse proxy Caddy pe serverul Cabanova către `newsman.github.io/CabanovaHelp/`. DNS-ul rămâne la Cabanova; nu se pune CNAME spre GitHub. Proxy-ul mapează `/` → `/CabanovaHelp/` și transmite și răspunsurile 404 (în 404.html stau redirecturile vechilor `/<slug>.html`). Blocul recomandat:
  ```
  help.cabanova.com {
  	@fara_prefix not path /CabanovaHelp /CabanovaHelp/*
  	rewrite @fara_prefix /CabanovaHelp{uri}
  	reverse_proxy https://newsman.github.io {
  		header_up Host newsman.github.io
  		header_down Location "^https?://newsman\.github\.io/CabanovaHelp/?" "https://help.cabanova.com/"
  	}
  }
  ```
- Build-ul folosește `--baseURL https://help.cabanova.com/`; `params.noindex = false`. Copia de pe github.io nu mai arată corect, iar asta e normal.
- Toate URL-urile se fac prin `relURL`/`RelPermalink`.
- Verificare după orice schimbare de server:
  - `help.cabanova.com` → limba browserului;
  - `/page-password.html` → `/<limbă>/…/page-password/` (de ex. `/ro/editorul-clasic/page-password/`);
  - căutarea funcționează;
  - bara de cookie-uri și GTM apar după Accept;
  - în pagini nu apare `newsman.github.io`.
- `params.main = https://www.cabanova.com`; `cabnew26` (preview-ul site-ului nou) nu apare nicăieri. Cât timp `params.main_live = false`, linkurile spre site duc la paginile site-ului actual: `www.cabanova.com/p/<limbă>/<pagină>.html` (cheile `old_*` din i18n), plus `params.account` per limbă în `hugo.toml`, ca să nu dea „notfound”.
- **Când se lansează site-ul nou**:
  - `main_live = true` (se folosesc cheile `page_*`);
  - actualizezi `account` per limbă;
  - verifici fiecare link spre site.
- Site-ul principal (repo `Newsman/CabanovaSite`) leagă `https://help.cabanova.com` și `/ro/editorul-pro/mcp-ai/`. Nu schimba aceste URL-uri fără să actualizezi și site-ul.

## Conținut

- Folosim **white label**: doar „editorul PRO” și „Cabanova”. Numele furnizorului nu apare nicăieri (nici în cod, comentarii sau capturi); CI-ul oprește publicarea dacă apare.
- **Limbi**:
  - RO e sursa, apoi en, de, fr, pt (`[languages]` în `hugo.toml`, `content/<limbă>`, `i18n/<limbă>.toml`, cu aceleași chei în toate);
  - traducerile au foldere și slug-uri traduse și sunt legate prin `translationKey` = calea articolului RO (de ex. `editorul-pro/mcp-ai`);
  - butonul de limbă (cu steaguri, `static/img/flags/`) duce la traducerea paginii;
  - orice articol RO nou sau modificat se traduce în toate cele 4 limbi.
- **Categorii** (ordinea = `weight` din `_index.md`): primii pași, editorul PRO, magazin online, SEO și statistici, domenii, email, cont și plăți.
- **Editorul clasic** (Cabanova Touch, vechiul editor): 76 de articole importate de pe vechiul help, în toate cele 5 limbi:
  - folderele sunt `ro/editorul-clasic`, `en/classic-editor` (originalul), `de/klassischer-editor`, `fr/editeur-classique` și `pt/editor-classico`;
  - slug-urile rămân în engleză în toate limbile, ca să meargă redirecturile vechilor `/<slug>.html`;
  - capturile sunt doar în engleză (`static/legacy/`), deci butoanele se citează în engleză, ca în capturi;
  - articolele au `legacy: true` și la căutare apar după cele PRO;
  - grupurile vin din `group` (tradus) și sunt ordonate după `weight`.

  Numele „Editorul clasic” e decizia lui Cătălin; nu mai folosim „editorul vechi”.
- Ce acoperă help-ul și de unde vin textele:
  - editorul PRO: rescris din FAQ-ul furnizorului, fără numele lui;
  - domenii, cont, plăți: din cabanova.com și vechiul help;
  - email: doar strictul necesar din kb.newsman.ro;
  - newsletter: NewsMAN, partenerul recomandat.
- Nu inventa setări tehnice (servere, DNS, prețuri): cere-le lui Cosmin. Setările de email confirmate: IMAP `imap.cabanova.com:993`, POP3 `pop.cabanova.com:995`, SMTP `smtp.cabanova.com:465`, toate SSL/TLS, utilizator = adresa completă.
- Pașii din „Contul meu” sunt verificați pe contul real al lui Cosmin. Butoanele se citează exact:
  - **Domeniile mele**: Domeniu nou, Transferați un domeniu deja existent la Cabanova, coloana Atașat la site-ul web, Extinde;
  - **Site-urile mele**: Site nou, Adaugă domeniu, Domeniu pentru motoarele de căutare › schimbă, prelungește, îmbunătățește;
  - **Comenzile mele**: Vizualizează PDF;
  - **Conturile mele de e-mail**: Afișează conturi de e-mail pentru, Adaugă un cont de e-mail, Tip de cont POP3 sau redirecționare. Webmail-ul se deschide tot de aici; nu lega `webmail.cabanova.com`, pentru că dă 403.
- Abonamentele se plătesc în avans pe 1, 2 sau 5 ani, cu card (Stripe) sau PayPal, și nu se reînnoiesc automat. Drept de retragere 14 zile (OUG 34/2014). Contact: info@cabanova.com.
- **MCP**:
  - din dialogul **Partajează accesul → MCP (AI)**; serverul e `https://bldr.cabanova.com/mcp`;
  - bifa MCP e aceeași cu cea de partajare prin link (dacă oprești una, se oprește și cealaltă);
  - asistentul nu poate publica site-ul;
  - articolul e `editorul-pro/mcp-ai`, anunțat pe prima pagină (`news: true`, `partials/news.html`).
- **Demo**: articolul `primii-pasi/incearca-editorul` trimite la `https://bldr.cabanova.com/v4.2/<limbă>/brand/1105840/?hosting_plan=shop` (fără cont; se resetează după 24 h). Același link e și pe site-ul principal, în secțiunea „Încearcă editorul” de pe Acasă.
- Linkurile spre site-ul principal din articole: `main:contact|terms|privacy|prices` (partialul `main-url.html`).

## Imagini

- Doar poze PNG, fără video. Capturile sunt făcute din demo la 1440×900, cu interfața editorului în limba articolului:
  - RO în `static/img/editor/`;
  - celelalte limbi în `static/img/editor/<limbă>/`;
  - dacă lipsește captura într-o limbă, folosești varianta EN.
- Evidențierile au contur portocaliu (249,115,22). Imaginile au max. 1200 px lățime, cuantizate la 256 de culori.
- **Confidențialitate**: linkurile de acces, mesajul MCP și codurile QR se blurează complet (Gaussian r≥18 pe link). Din capturile contului real ale lui Cosmin se publică doar bara editorului (`bara-partajeaza.png`, RO și EN); datele clienților (domenii, emailuri, comenzi) nu ajung niciodată în repo.
- **Cum refaci capturile** (Playwright + Chrome, demo-ul de mai sus):
  - Limba editorului se schimbă din `.lang-selector` din lista de șabloane.
  - Șablonul folosit e cel cu imaginea „Healthy Skin” (categoria a 8-a, `.wb-tpl-cats-item`).
  - Un meniu se deschide cu `{nod} .spd-dropdown:visible`, ca să nu prinzi dropdown-ul din bara de unelte. Iconițele se găsesc după `.spd-menu-node:has(> .spd-mn-content > .ti-sparkles-2)` (asistent AI) și `.ti-shopping-cart` (Comerț).
  - Dialogul de partajare se deschide cu `wb_builder.api.openShareAccess()` (în demo butonul lipsește); bifa MCP e `.wb-share-mcp input[type=checkbox]`.
  - Folosește doar elemente vizibile (`locator("visible=true")`).

## Tehnic

- **Căutare**: Pagefind (`assets/help.js`); se indexează doar `<article data-pagefind-body>`.
- **Rădăcina**: `layouts/alias.html` trimite la limba browserului: ro dacă româna e oriunde în lista de limbi a browserului (Chrome: Settings → Languages), altfel prima limbă din listă pe care o avem, altfel en. Limba de afișare a Chrome nu contează.
- **404**: `layouts/404.html`, copiat la rădăcină în CI. Trimite vechile `/<slug>.html` la articolul din editorul clasic, în limba browserului (aceeași regulă ca la rădăcină).
- **Google Tag Manager**:
  - `params.gtm = GTM-TJWN5GZ`, același container ca pe cabanova.com (GA4 `G-VW98BCLH35`, fără filtru de hostname);
  - e activ doar dacă baseURL e help.cabanova.com (`partials/gtm-id.html`);
  - se încarcă doar după „Accept” în bara de cookie-uri (`partials/cookie.html`, cookie `cb_consent` pe `.cabanova.com`, 6 luni); „Setări cookie-uri” din footer o redeschide;
  - `help.js` trimite evenimentele `search` și `help_feedback`.
- **SEO**:
  - titlu și descriere per pagină;
  - Open Graph (`static/img/og.png`, altfel prima poză din articol);
  - hreflang, JSON-LD (`partials/schema.html`);
  - `robots.txt` cu sitemap când noindex e false.
- **Design** la fel ca site-ul nou: Figtree, Plus Jakarta Sans, #4376AB, hero #F2F6FB, bara de cookie-uri #154168, header și footer minimale.
- **Mobil**: la ≤360 px header-ul se strânge (fără eticheta „Ajutor”, logo mai mic); se verifică la 320, 390 și 1440 px.
- **Test local**: `hugo --minify -b http://localhost:8099/ -d /tmp/hp && cp /tmp/hp/ro/404.html /tmp/hp/ && npx pagefind --site /tmp/hp`, apoi Playwright (Chrome desktop și mobil 390 px). Verifici linkurile interne și white label-ul. Faci capturi doar când contează aspectul.
- **Curățenie**: după fiecare publicare, jobul `curatenie` din `pages.yml` păstrează doar ultimul deployment și ultimele 5 rulări din Actions. Istoria modificărilor rămâne în commit-uri.
- `.github/banner.png` e imaginea din README (captura paginii RO în fereastră de browser). Refă-o dacă prima pagină se schimbă vizibil.
