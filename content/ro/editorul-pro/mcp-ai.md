---
title: "Cum editezi site-ul din Claude, ChatGPT sau Grok (MCP)"
description: "Editorul PRO are server MCP: îți conectezi asistentul AI preferat și îi scrii în chat ce să schimbe pe site."
weight: 1
news: true
translationKey: "editorul-pro/mcp-ai"
---
**Nou:** editorul PRO are **server MCP**. Pe scurt, îți conectezi asistentul AI (Claude, ChatGPT, Grok sau altul compatibil cu MCP) la site și îi scrii în chat ce vrei să schimbi. Asistentul face modificările direct în editor, iar tu verifici și publici.

![Înainte și după: titlul paginii schimbat de asistentul AI la o singură cerere în chat](/static/img/editor/mcp-inainte-dupa.png)

## Ce poate face asistentul AI

- adaugă, redenumește sau șterge pagini;
- scrie și schimbă texte, titluri, butoane și meniul;
- adaugă imagini, galerii, formulare, hărți și videoclipuri;
- schimbă culorile, fonturile și stilurile site-ului;
- pornește site-ul de la un șablon, dacă pagina e goală;
- adaugă produse în magazin și articole în blog.

Publicarea rămâne la tine: asistentul nu publică site-ul. După ce verifici modificările, apeși **Publica** în editor.

## Pasul 1: activează MCP în editor

1. Deschide site-ul în editorul PRO.
2. Apasă **Partajează accesul** în bara de sus a editorului.

   ![Butonul Partajează accesul din bara de sus a editorului](/static/img/editor/bara-partajeaza.png)

3. Alege fila **MCP (AI)** și bifează **Adăugați un conector MCP personalizat în setările AI**.
4. Editorul îți arată tot ce ai nevoie, fiecare cu buton de copiere:
   - **adresa serverului MCP**: `https://bldr.cabanova.com/mcp`;
   - **mesajul pentru chat**, cu linkul de acces la site-ul tău.

![Fila MCP (AI) din fereastra Partajează accesul](/static/img/editor/mcp-dialog.png)

## Pasul 2: adaugă conectorul în asistentul AI

Adresa serverului MCP se adaugă o singură dată în fiecare asistent.

### Claude

1. În Claude (pe web sau în aplicație), deschide **Customize → Connectors**.
2. Apasă **Add custom connector**.
3. Scrie un nume, de exemplu `Cabanova`, și lipește adresa serverului MCP.
4. Apasă **Add**.

Pe planul gratuit Claude poți adăuga un singur conector personalizat.

### ChatGPT

1. Deschide **Settings → Apps → Advanced settings** și activează **Developer mode**.
2. Apasă **Create app**, dă-i un nume și lipește adresa serverului MCP.

Developer mode nu e disponibil pe toate abonamentele ChatGPT. Verifică în setările contului tău.

### Grok și alți asistenți

Caută în setări secțiunea pentru conectori sau **MCP servers** și adaugă un server nou (de tip remote / HTTP) cu aceeași adresă.

> Meniurile asistenților AI se schimbă des. Dacă nu găsești exact denumirile de mai sus, caută „connector” sau „MCP” în setările lor.

## Pasul 3: spune-i ce site editezi

Într-o conversație nouă, lipește **mesajul pentru chat** copiat din editor (începe cu „Folosiți MCP pentru a vă conecta la constructor prin URL”). Așa asistentul știe la ce site lucrează. Apoi îi scrii ce vrei, ca unui coleg:

- „Schimbă titlul de pe prima pagină în Cosmetice naturale.”
- „Adaugă o pagină Prețuri cu trei pachete: Basic, Standard și Premium.”
- „Rescrie textele de pe pagina Despre noi într-un ton mai prietenos.”
- „Fă butoanele verzi și folosește un font mai modern pentru titluri.”

Dacă ai editorul deschis în paralel și nu vezi încă modificările, reîncarcă pagina (**F5**).

## Siguranța

Linkul din mesaj dă acces de editare la site oricui îl are, la fel ca [accesul prin link](acces-colaboratori).

- Trimite-l doar asistentului tău AI. Nu-l publica și nu-l trimite altor persoane.
- Când ai terminat, debifează opțiunea din fila **MCP (AI)**. Linkul nu mai funcționează, iar asistentul nu mai are acces. Data viitoare o bifezi din nou și copiezi mesajul nou.
- Opțiunea MCP și accesul prin link din fila **Link** merg împreună: dacă oprești una, se oprește și cealaltă.
- Verifică tot ce a schimbat asistentul înainte să publici.

> Sfat: înainte de modificări mari, fă o copie de siguranță din **Publica ▾ → Backup/Restaurare** (în funcție de abonament). Vezi și [ce faci dacă ai stricat ceva](site-sters).

## Preferi să rămâi în editor?

Editorul PRO are și un asistent AI propriu, fără nicio configurare: fila **Asistent AI** din panoul din dreapta. Butonul **Pune o întrebare (IA)** din bara de sus deschide un chat în care îl întrebi cum se face un anumit lucru în editor.

![Fila Asistent AI din panoul din dreapta al editorului](/static/img/editor/asistent-ai.png)
