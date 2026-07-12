# Barbearia Don Gabriel — site

Esse é o projeto completo do site, pronto para publicar no Netlify.

## Por que o arquivo `.jsx` sozinho não funciona no Netlify

O arquivo que você tinha antes (`DonGabriel.jsx`) é só o "coração" do site — um componente React.
Ele roda direto aqui no chat porque o Claude monta tudo em volta dele automaticamente. Mas um site
de verdade precisa de mais peças: uma página HTML, os arquivos de configuração, e um "empacotador"
que transforma tudo isso em algo que o navegador entende. É exatamente isso que esta pasta contém.

## Opção 1 — Sem instalar nada no computador (recomendado)

1. Crie uma conta gratuita em **github.com** (se ainda não tiver).
2. Clique em **New repository**, dê um nome (ex: `barbearia-don-gabriel`) e crie o repositório.
3. Dentro do repositório, clique em **Add file → Upload files**.
4. Arraste **todos os arquivos e pastas** desta pasta (`dongabriel-site`) para dentro — incluindo a pasta `src`.
5. Clique em **Commit changes**.
6. Crie uma conta gratuita em **netlify.com**.
7. Clique em **Add new site → Import an existing project → Deploy with GitHub**.
8. Escolha o repositório que você acabou de criar.
9. O Netlify já detecta as configurações automaticamente (build: `npm run build`, pasta: `dist`) — é só clicar em **Deploy site**.
10. Em 1-2 minutos o site estará no ar com um link tipo `nome-aleatorio.netlify.app`.

Depois disso, qualquer vez que você quiser atualizar o site, basta subir os arquivos novos no GitHub
que o Netlify republica sozinho.

## Opção 2 — Se você tiver Node.js instalado no computador

1. Baixe e instale o Node.js em **nodejs.org** (versão LTS).
2. Abra o terminal dentro desta pasta (`dongabriel-site`).
3. Rode:
   ```
   npm install
   npm run build
   ```
4. Isso vai criar uma pasta `dist`.
5. Vá em **app.netlify.com/drop** e arraste a pasta `dist` para lá.
6. Pronto, o site já estará no ar.

## Trocar o nome do site (domínio Netlify)

Depois de publicado: **Site settings → Change site name** — aí dá pra trocar o
`nome-aleatorio.netlify.app` por algo como `barbeariadongabriel.netlify.app`.
Também dá pra conectar um domínio próprio (ex: `barbeariadongabriel.com.br`) em **Domain settings**.

## Lembrete importante

Esse site ainda é um **protótipo funcional** — o agendamento, pagamento e painel administrativo
funcionam na tela, mas os dados não ficam salvos de verdade (sem banco de dados), os pagamentos
são simulados, e o WhatsApp/e-mail de confirmação também são simulados. Pra virar produto completo
de verdade, precisa de um backend (banco de dados + integração real de pagamento). Posso ajudar
com isso quando quiser avançar.
