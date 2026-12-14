---
title: "How to edit your website from Claude, ChatGPT or Grok (MCP)"
description: "The PRO editor has an MCP server: connect your favorite AI assistant and tell it in the chat what to change on your website."
weight: 1
news: true
translationKey: "editorul-pro/mcp-ai"
---
**New:** the PRO editor has an **MCP server**. In short, you connect your AI assistant (Claude, ChatGPT, Grok or any other MCP-compatible assistant) to your website and tell it in the chat what you want to change. The assistant makes the changes right in the editor, and you check them and publish.

## What the AI assistant can do

- add, rename or delete pages;
- write and change texts, headings, buttons and the menu;
- add pictures, galleries, forms, maps and videos;
- change the colors, fonts and styles of your website;
- start the website from a template, if the page is empty;
- add products to your store and posts to your blog.

Publishing stays with you: the assistant doesn't publish the website. After you check the changes, click **Publish** in the editor.

## Step 1: turn on MCP in the editor

1. Open your website in the PRO editor.
2. Click **Share access** in the editor's top bar.

   ![The Share access button in the editor's top bar](/static/img/editor/en/bara-partajeaza.png)

3. Choose the **MCP (AI)** tab and tick **Add a custom MCP connector in your AI settings**.
4. The editor shows everything you need, each with a copy button:
   - the **MCP server address**: `https://bldr.cabanova.com/mcp`;
   - the **chat message**, with the access link to your website.

![The MCP (AI) tab in the Share access window](/static/img/editor/en/mcp-dialog.png)

## Step 2: add the connector to your AI assistant

You add the MCP server address only once in each assistant.

### Claude

1. In Claude (on the web or in the app), open **Customize → Connectors**.
2. Click **Add custom connector**.
3. Enter a name, for example `Cabanova`, and paste the MCP server address.
4. Click **Add**.

On Claude's free plan you can add one custom connector.

### ChatGPT

1. Open **Settings → Apps → Advanced settings** and turn on **Developer mode**.
2. Click **Create app**, give it a name and paste the MCP server address.

Developer mode isn't available on every ChatGPT plan. Check your account settings.

### Grok and other assistants

Look in the settings for the connectors or **MCP servers** section and add a new server (remote / HTTP) with the same address.

> AI assistants change their menus often. If you can't find these exact names, search for "connector" or "MCP" in their settings.

## Step 3: tell it which website to edit

In a new conversation, paste the **chat message** copied from the editor (it starts with "Using MCP connect to builder via URL"). This way the assistant knows which website it's working on. Then tell it what you want, as you would a colleague:

- "Change the heading on the home page to Natural cosmetics."
- "Add a Pricing page with three plans: Basic, Standard and Premium."
- "Rewrite the texts on the About us page in a friendlier tone."
- "Make the buttons green and use a more modern font for headings."

If you have the editor open at the same time and don't see the changes yet, reload the page (**F5**).

## Security

The link in the message gives edit access to your website to anyone who has it, just like [link access](pro-editor/share-access).

- Send it only to your AI assistant. Don't publish it or send it to other people.
- When you're done, untick the option in the **MCP (AI)** tab. The link stops working and the assistant loses access. Next time, tick it again and copy the new message.
- The MCP option and the link access in the **Link** tab go together: turning one off turns off the other.
- Check everything the assistant changed before you publish.

> Tip: before big changes, make a backup from **Publish ▾ → Backup/Restore** (depending on your plan). See also [what to do if you broke something](pro-editor/restore-website).

## Prefer to stay in the editor?

The PRO editor also has its own AI assistant, with no setup needed: the **AI assistant** tab in the right-hand panel. The **Ask a Question (AI)** button in the top bar opens a chat where you can ask how to do something in the editor.

![The AI assistant tab in the editor's right-hand panel](/static/img/editor/en/asistent-ai.png)
