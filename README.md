# Business Web Studio · Sites para pequenos negócios

Página de apresentação de serviços de desenvolvimento web. Quem visita o site pode comparar modelos, consultar pacotes e iniciar uma conversa pelo WhatsApp.

**Next.js 16 · React 19 · TypeScript · Tailwind CSS**

## O que explorar

A [página inicial](app/page.tsx) organiza a experiência em uma única página. O menu usa âncoras para navegar entre serviços, exemplos, pacotes, processo e contato. As seções usam classes responsivas para ajustar a organização dos elementos à largura da tela.

Para adaptar a página a outro negócio, revise os textos dos serviços, os modelos, os pacotes e o destino dos links de contato.

## Execução local

Com Node.js 22 e npm instalados, execute

```sh
npm install
npm run dev
```

Abra [localhost:3000](http://localhost:3000). Os comandos disponíveis estão no [package.json](package.json).

## Verificação antes de publicar

- Confira a navegação pelas seções no celular e no computador.
- Verifique se o link de contato aponta para o destinatário correto.
- Rode `npm run lint` e `npm run build`. Para testar a versão compilada, use `npm start`.

[Portfólio](https://carolineau-portfolio.vercel.app/pt) · [LinkedIn](https://www.linkedin.com/in/carolineaugusto/)
