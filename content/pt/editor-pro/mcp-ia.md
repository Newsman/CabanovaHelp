---
title: "Como editar o site a partir do Claude, do ChatGPT ou do Grok (MCP)"
description: "O editor PRO tem um servidor MCP: ligue o seu assistente de IA preferido e diga-lhe no chat o que mudar no site."
weight: 1
news: true
translationKey: "editorul-pro/mcp-ai"
---
**Novo:** o editor PRO tem um **servidor MCP**. Em resumo, liga o seu assistente de IA (Claude, ChatGPT, Grok ou outro compatível com MCP) ao site e diz-lhe no chat o que quer mudar. O assistente faz as alterações diretamente no editor; depois é só verificar e publicar.

## O que o assistente de IA pode fazer

- adicionar, mudar o nome ou apagar páginas;
- escrever e alterar textos, títulos, botões e o menu;
- adicionar imagens, galerias, formulários, mapas e vídeos;
- mudar as cores, os tipos de letra e os estilos do site;
- começar o site a partir de um modelo, se a página estiver vazia;
- adicionar produtos à loja e artigos ao blog.

A publicação fica consigo: o assistente não publica o site. Depois de verificar as alterações, clique em **Publicar** no editor.

## Passo 1: ative o MCP no editor

1. Abra o site no editor PRO.
2. Clique em **Partilhar acesso** na barra de cima do editor.

   ![O botão Partilhar acesso na barra de cima do editor (interface em inglês)](/static/img/editor/en/bara-partajeaza.png)

3. Escolha o separador **MCP (IA)** e marque **Adicione um conector MCP personalizado nas suas definições de IA**.
4. O editor mostra tudo o que precisa, cada item com um botão de cópia:
   - o **endereço do servidor MCP**: `https://bldr.cabanova.com/mcp`;
   - a **mensagem para o chat**, com a ligação de acesso ao seu site.

![O separador MCP (IA) da janela Partilhar acesso](/static/img/editor/pt/mcp-dialog.png)

## Passo 2: adicione o conector no assistente de IA

O endereço do servidor MCP só se adiciona uma vez em cada assistente.

### Claude

1. No Claude (na web ou na aplicação), abra **Customize → Connectors**.
2. Clique em **Add custom connector**.
3. Escreva um nome, por exemplo `Cabanova`, e cole o endereço do servidor MCP.
4. Clique em **Add**.

No plano gratuito do Claude pode adicionar um conector personalizado.

### ChatGPT

1. Abra **Settings → Apps → Advanced settings** e ative o **Developer mode**.
2. Clique em **Create app**, dê-lhe um nome e cole o endereço do servidor MCP.

O Developer mode não está disponível em todos os planos do ChatGPT. Verifique as definições da sua conta.

### Grok e outros assistentes

Procure nas definições a secção de conectores ou **servidores MCP** e adicione um servidor novo (remoto / HTTP) com o mesmo endereço.

> Os menus dos assistentes de IA mudam com frequência. Se não encontrar exatamente estes nomes, procure "connector" ou "MCP" nas definições.

## Passo 3: diga-lhe que site editar

Numa conversa nova, cole a **mensagem para o chat** copiada do editor (começa por "Utilize o MCP para ligar ao construtor via URL"). Assim o assistente sabe em que site está a trabalhar. Depois diga-lhe o que quer, como diria a um colega:

- "Muda o título da página inicial para Cosmética natural."
- "Adiciona uma página Preços com três planos: Basic, Standard e Premium."
- "Reescreve os textos da página Sobre nós num tom mais próximo."
- "Põe os botões a verde e usa um tipo de letra mais moderno nos títulos."

Se tiver o editor aberto ao mesmo tempo e ainda não vir as alterações, recarregue a página (**F5**).

## Segurança

A ligação da mensagem dá acesso de edição ao site a qualquer pessoa que a tenha, tal como o [acesso por ligação](editor-pro/partilhar-acesso).

- Envie-a apenas ao seu assistente de IA. Não a publique nem a envie a outras pessoas.
- Quando terminar, desmarque a opção no separador **MCP (IA)**. A ligação deixa de funcionar e o assistente perde o acesso. Da próxima vez, marque-a de novo e copie a nova mensagem.
- A opção MCP e o acesso por ligação do separador **Ligação** andam juntos: se desligar um, o outro também fica desligado.
- Verifique tudo o que o assistente alterou antes de publicar.

> Dica: antes de grandes alterações, faça uma cópia de segurança em **Publicar ▾ → Restauração de backup** (conforme o plano). Veja também [o que fazer se estragou alguma coisa](editor-pro/recuperar-site).

## Prefere ficar no editor?

O editor PRO tem também um assistente de IA próprio, sem configuração: o separador **Assistente de IA** no painel da direita. O botão **Faça uma pergunta (IA)** na barra de cima abre um chat onde pode perguntar como se faz alguma coisa no editor.

![O separador Assistente de IA no painel da direita do editor](/static/img/editor/pt/asistent-ai.png)
