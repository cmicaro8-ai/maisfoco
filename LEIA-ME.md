# Site CT+FOCO — como publicar e editar

Site estático: HTML, CSS e JavaScript, sem etapa de build e sem banco de dados.
Basta enviar o conteúdo da pasta `site/` para qualquer hospedagem.

## 1. Publicar

### Opção A — Netlify (grátis, mais rápido)
1. Acesse https://app.netlify.com/drop
2. Arraste a pasta **`site`** inteira para a página.
3. Pronto: o Netlify gera um endereço `https://nome-aleatorio.netlify.app`.
   Em *Domain settings* você pode trocar o nome ou ligar um domínio próprio.

O arquivo `site/_headers` já configura cache e cabeçalhos de segurança no Netlify.

### Opção B — Hostinger, HostGator, Locaweb ou outro cPanel
1. Abra o *Gerenciador de Arquivos* e entre em `public_html`.
2. Envie **o conteúdo** da pasta `site/` (não a pasta em si). O `index.html` deve ficar direto dentro de `public_html`.
3. O arquivo `.htaccess` já ativa cache, compressão e a página 404.
   Ele começa com ponto e pode ficar oculto no seu computador. Confira se foi enviado.

### Opção C — Vercel ou GitHub Pages
Publique a pasta `site/` como projeto estático. Não precisa de comando de build.

> Para testar no computador, não abra o `index.html` com dois cliques.
> Alguns recursos (mapa e logo da abertura) precisam de um servidor.
> No terminal, dentro de `site/`, rode `python -m http.server 8000` e acesse http://localhost:8000

## 2. Depois de publicar (recomendado)

- **Prévia no WhatsApp, Facebook e Instagram.** No `index.html`, troque o caminho da tag `og:image` pelo endereço completo.
  Exemplo: `https://SEU-DOMINIO.com.br/assets/img/og/ctfoco-og.jpg`.
  Algumas redes só mostram a imagem de prévia com o endereço completo.
- **Google.** Cadastre o domínio no Google Search Console e no Perfil da Empresa no Google (Google Meu Negócio).
- **Instagram.** Coloque o link do site na bio do @ctmaisfoco.

## 3. Ver a abertura de novo

A abertura animada aparece **uma vez por sessão**, para não cansar quem navega.
Para vê-la de novo, feche a aba ou acesse o endereço com `?abertura=1` no final.
Exemplo: `https://seusite.com/?abertura=1`.

Quem configurou o celular ou computador para reduzir animações vê uma versão curta e estática.

## 4. Editar informações

| O que | Onde |
|---|---|
| Preços e itens dos planos | `site/index.html`, seção `<!-- PLANOS -->` (procure por `R$`). |
| Horários (texto) | `site/index.html`: seção HORÁRIOS, rodapé, perguntas frequentes e bloco `openingHoursSpecification` no topo. |
| Horários do "Aberto agora" | `site/assets/js/main.js`, constante `HOR`. Os dias vão de 0 (domingo) a 6 (sábado), em horas cheias. |
| Número do WhatsApp | `site/assets/js/main.js`, constante `WA`, e os links `wa.me` no `index.html`. |
| Mensagens automáticas do WhatsApp | Atributo `data-wa="..."` de cada botão no `index.html`. |
| Endereço | `index.html`: seção CONTATO, rodapé, perguntas frequentes, mapa (`iframe`) e JSON-LD no topo. |
| Fotos | `site/assets/img/fotos/`. Cada foto tem versões AVIF, WebP e JPG em vários tamanhos. |

Depois de alterar horários ou preços, revise também o arquivo **VALIDACAO_COMERCIAL.md**.

## 5. Estrutura

```
site/
├── index.html              página principal
├── 404.html                página de erro
├── site.webmanifest        ícone ao "adicionar à tela inicial"
├── robots.txt, _headers, .htaccess
└── assets/
    ├── css/style.css       design system (cores, fontes, espaçamentos) + layout
    ├── js/main.js          abertura, animações e interações
    ├── vendor/             GSAP, ScrollTrigger, SplitText e Lenis (arquivos locais)
    ├── fonts/              Barlow Condensed e Manrope (arquivos locais)
    └── img/
        ├── logo/           logo vetorizada (SVG), favicons
        ├── fotos/          fotos da academia otimizadas
        └── og/             imagem de compartilhamento (1200×630)
```

Não há chamadas a serviços pagos nem chaves de API.
O único conteúdo externo é o mapa do Google, carregado só quando a seção de contato aparece na tela.
