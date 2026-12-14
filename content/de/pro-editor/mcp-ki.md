---
title: "So bearbeiten Sie Ihre Website mit Claude, ChatGPT oder Grok (MCP)"
description: "Der PRO-Editor hat einen MCP-Server: Verbinden Sie Ihren KI-Assistenten und sagen Sie ihm im Chat, was er auf Ihrer Website ändern soll."
weight: 1
news: true
translationKey: "editorul-pro/mcp-ai"
---
**Neu:** Der PRO-Editor hat einen **MCP-Server**. Kurz gesagt: Sie verbinden Ihren KI-Assistenten (Claude, ChatGPT, Grok oder einen anderen MCP-fähigen Assistenten) mit Ihrer Website und sagen ihm im Chat, was Sie ändern möchten. Der Assistent nimmt die Änderungen direkt im Editor vor, Sie prüfen sie und veröffentlichen.

## Was der KI-Assistent kann

- Seiten hinzufügen, umbenennen oder löschen;
- Texte, Überschriften, Buttons und das Menü schreiben und ändern;
- Bilder, Galerien, Formulare, Karten und Videos hinzufügen;
- Farben, Schriften und Stile der Website ändern;
- die Website mit einer Vorlage starten, wenn die Seite leer ist;
- Produkte im Shop und Beiträge im Blog hinzufügen.

Das Veröffentlichen bleibt bei Ihnen: Der Assistent veröffentlicht die Website nicht. Nachdem Sie die Änderungen geprüft haben, klicken Sie im Editor auf **Veröffentlichen**.

## Schritt 1: MCP im Editor aktivieren

1. Öffnen Sie Ihre Website im PRO-Editor.
2. Klicken Sie in der oberen Leiste des Editors auf **Zugriff teilen**.

   ![Der Button Zugriff teilen in der oberen Leiste des Editors (englische Oberfläche)](/static/img/editor/en/bara-partajeaza.png)

3. Wählen Sie den Tab **MCP (KI)** und setzen Sie den Haken bei **Fügen Sie in Ihren KI-Einstellungen einen benutzerdefinierten MCP-Anschluss hinzu**.
4. Der Editor zeigt alles, was Sie brauchen, jeweils mit einem Kopier-Button:
   - die **MCP-Serveradresse**: `https://bldr.cabanova.com/mcp`;
   - die **Nachricht für den Chat**, mit dem Zugangslink zu Ihrer Website.

![Der Tab MCP (KI) im Fenster Zugriff teilen](/static/img/editor/de/mcp-dialog.png)

## Schritt 2: den Connector im KI-Assistenten hinzufügen

Die MCP-Serveradresse fügen Sie in jedem Assistenten nur einmal hinzu.

### Claude

1. Öffnen Sie in Claude (im Web oder in der App) **Customize → Connectors**.
2. Klicken Sie auf **Add custom connector**.
3. Geben Sie einen Namen ein, zum Beispiel `Cabanova`, und fügen Sie die MCP-Serveradresse ein.
4. Klicken Sie auf **Add**.

Im kostenlosen Claude-Tarif können Sie einen benutzerdefinierten Connector hinzufügen.

### ChatGPT

1. Öffnen Sie **Settings → Apps → Advanced settings** und aktivieren Sie den **Developer mode**.
2. Klicken Sie auf **Create app**, vergeben Sie einen Namen und fügen Sie die MCP-Serveradresse ein.

Der Developer mode ist nicht in jedem ChatGPT-Tarif verfügbar. Prüfen Sie Ihre Kontoeinstellungen.

### Grok und andere Assistenten

Suchen Sie in den Einstellungen den Bereich für Connectoren oder **MCP-Server** und fügen Sie einen neuen Server (remote / HTTP) mit derselben Adresse hinzu.

> Die Menüs der KI-Assistenten ändern sich oft. Wenn Sie genau diese Bezeichnungen nicht finden, suchen Sie in den Einstellungen nach „Connector“ oder „MCP“.

## Schritt 3: sagen Sie ihm, welche Website es bearbeiten soll

Fügen Sie in einer neuen Unterhaltung die aus dem Editor kopierte **Nachricht für den Chat** ein (sie beginnt mit „Verwenden Sie MCP, um über URL eine Verbindung zum Builder herzustellen“). So weiß der Assistent, an welcher Website er arbeitet. Danach sagen Sie ihm, was Sie möchten, wie einem Kollegen:

- „Ändere die Überschrift auf der Startseite in Naturkosmetik.“
- „Füge eine Seite Preise mit drei Paketen hinzu: Basic, Standard und Premium.“
- „Schreibe die Texte auf der Seite Über uns in einem freundlicheren Ton.“
- „Mach die Buttons grün und nimm für Überschriften eine modernere Schrift.“

Wenn der Editor gleichzeitig geöffnet ist und Sie die Änderungen noch nicht sehen, laden Sie die Seite neu (**F5**).

## Sicherheit

Der Link in der Nachricht gibt jedem, der ihn hat, Bearbeitungszugriff auf Ihre Website, genau wie der [Zugriff per Link](pro-editor/zugriff-teilen).

- Senden Sie ihn nur an Ihren KI-Assistenten. Veröffentlichen Sie ihn nicht und geben Sie ihn nicht an andere weiter.
- Wenn Sie fertig sind, entfernen Sie den Haken im Tab **MCP (KI)**. Der Link funktioniert dann nicht mehr und der Assistent verliert den Zugriff. Beim nächsten Mal setzen Sie den Haken wieder und kopieren die neue Nachricht.
- Die MCP-Option und der Zugriff per Link im Tab **Verknüpfung** gehören zusammen: Wenn Sie eins ausschalten, ist auch das andere aus.
- Prüfen Sie alle Änderungen des Assistenten, bevor Sie veröffentlichen.

> Tipp: Machen Sie vor großen Änderungen ein Backup über **Veröffentlichen ▾ → Backup/Wiederherstellen** (je nach Tarif). Siehe auch [Was tun, wenn etwas kaputtgegangen ist](pro-editor/website-wiederherstellen).

## Lieber im Editor bleiben?

Der PRO-Editor hat auch einen eigenen KI-Assistenten, ohne Einrichtung: den Tab **KI-Assistent** im rechten Bereich. Der Button **Stelle eine Frage (KI)** in der oberen Leiste öffnet einen Chat, in dem Sie fragen können, wie etwas im Editor funktioniert.

![Der Tab KI-Assistent im rechten Bereich des Editors](/static/img/editor/de/asistent-ai.png)
