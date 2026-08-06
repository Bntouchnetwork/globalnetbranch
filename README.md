# GlobalNet Mortgage — Branch License

Landing page de captação para o programa **Branch License** da GlobalNet Mortgage, Inc. (Orlando, FL · Company NMLS 2544747).

Site estático, sem build e sem dependências. Basta hospedar os arquivos.

---

## Estrutura

```
.
├── index.html              página principal
├── 404.html                página de erro
├── favicon.ico
├── site.webmanifest
├── robots.txt
├── sitemap.xml
├── .nojekyll               impede o Jekyll de processar o site no GitHub Pages
├── assets/
│   ├── styles.css          todo o CSS da página principal
│   ├── app.js              ticker, reveal no scroll, botão flutuante
│   ├── 404.css             estilo da página de erro
│   ├── logo-verde.png      logo na paleta da página (usado no site)
│   ├── logo-original.png   logo original azul/prata (materiais oficiais)
│   ├── og-image.jpg        imagem de compartilhamento (1200×630)
│   ├── icon-32.png
│   ├── icon-180.png        ícone iOS
│   └── icon-512.png
└── .github/workflows/deploy.yml
```

---

## ANTES DE PUBLICAR

Estes itens estão com placeholder e precisam ser preenchidos.

### 1. Domínio

Substitua `SEU-DOMINIO.com` em **três arquivos**: `index.html`, `robots.txt` e `sitemap.xml`.

```bash
grep -rl "SEU-DOMINIO.com" . | xargs sed -i '' 's|SEU-DOMINIO.com|branch.globalnetmortgage.com|g'
```

(no Linux, use `sed -i` sem as aspas vazias)

### 2. Links dos botões

Procure por `href="#"` no `index.html`. São quatro pontos de conversão:

| Atributo | Onde aparece | Preencher com |
|---|---|---|
| Rodapé | Política de Privacidade | página legal |
| Rodapé | Termos de Uso | página legal |

Já configurados: o formulário (envia para `info@globalnetmortgage.com`), o WhatsApp em três pontos — botão flutuante, nota do formulário e rodapé — apontando para **+1 (630) 689-8702** com mensagem pré-preenchida, o telefone `(888) 694-5458` e os CTAs internos, que rolam até o formulário.

Para trocar o número do WhatsApp, busque por `wa.me/16306898702` no `index.html`. O formato usa só dígitos, sem `+`, espaços ou traços — `1` de país, `630` de área, e o número.

### 3. Formulário de avaliação

Já está apontado para **info@globalnetmortgage.com**, via [FormSubmit](https://formsubmit.co) — serviço gratuito, sem cadastro e sem limite de envios. O formulário envia por `fetch`, sem recarregar a página.

#### ATIVAÇÃO — passo obrigatório, uma única vez

O FormSubmit só libera o endereço depois de uma confirmação:

1. Publique o site.
2. Preencha e envie o formulário uma vez (pode ser com dados de teste).
3. Chegará um e-mail do FormSubmit em `info@globalnetmortgage.com` com um botão de ativação. Clique nele.
4. A partir daí, todos os envios chegam na caixa de entrada.

**Até a ativação ser feita, nenhuma mensagem é entregue.** Faça esse teste antes de anunciar a página.

#### O que o lead recebe

O campo `_autoresponse` dispara uma resposta automática confirmando o recebimento e informando o prazo de retorno de um dia útil. Edite o texto no `index.html` se quiser outro tom.

#### Ocultar o e-mail (recomendado)

O endereço aparece no código-fonte e pode ser coletado por robôs de spam. Depois de ativar, o FormSubmit fornece um alias aleatório no painel. Troque o endpoint por ele:

```html
data-endpoint="https://formsubmit.co/ajax/SEU-ALIAS"
```

O `data-fallback` pode continuar com o e-mail real — ele só é usado para abrir o programa de e-mail do visitante caso o envio automático falhe.

#### Campos enviados

`nome`, `email`, `telefone`, `pais`, `perfil`, `experiencia`, `prazo`, `mensagem`, `consent`, `origem`.

Já incluídos: validação em português, marcação dos campos com erro, painel de confirmação após o envio, campo-armadilha (`_gotcha`) contra robôs e link de recuperação por e-mail caso o envio falhe.

#### Alternativas

Se preferir outro serviço, troque apenas o `data-endpoint`: **Formspree** (`https://formspree.io/f/SEU-ID`, grátis até 50/mês) ou **Web3Forms** (`https://api.web3forms.com/submit`, exige um campo oculto `access_key`).

### 4. Rastreamento

Cole o GTM/GA4/Meta Pixel antes de `</head>`. Os três atributos `data-cta` acima já permitem separar os eventos por origem do clique.

### 5. Revisão de conteúdo

- **Seção 04 — "Alcance nacional".** Confirme no [NMLS Consumer Access](https://www.nmlsconsumeraccess.org) em quais estados a licença está ativa e ajuste o texto ao alcance real.
- **Seção 07 — perfil do broker.** Os dados (26 anos nos EUA, 18 de profissão, trajetória originador → processador → underwriter → broker) vieram do cliente e não foram verificados em fonte pública.
- **Seção 03 — dados da Flórida.** Fonte: NAR, *2025 Profile of International Transactions in U.S. Residential Real Estate*. Revise ao sair o relatório de 2026.
- **Rodapé.** O texto legal é uma base, não parecer jurídico. Submeta ao compliance antes de publicar.

---

## Deploy no GitHub Pages

### Opção A — via interface (mais simples)

1. Crie um repositório novo no GitHub (pode ser privado).
2. **Add file → Upload files** e arraste **todo o conteúdo desta pasta** (não a pasta em si).
3. **Settings → Pages → Source: Deploy from a branch** → branch `main`, pasta `/ (root)` → **Save**.
4. Aguarde 1–2 minutos. A URL aparece na mesma tela.

### Opção B — via linha de comando

```bash
cd caminho/para/esta/pasta
git init
git add .
git commit -m "Landing page Branch License"
git branch -M main
git remote add origin https://github.com/USUARIO/REPOSITORIO.git
git push -u origin main
```

Depois: **Settings → Pages → Source: GitHub Actions**. O workflow em `.github/workflows/deploy.yml` publica sozinho a cada `push` na `main`.

### Domínio próprio

1. No provedor de DNS, crie um registro `CNAME` apontando o subdomínio para `USUARIO.github.io`.
2. Em **Settings → Pages → Custom domain**, informe o domínio e salve — o GitHub cria o arquivo `CNAME` no repositório.
3. Marque **Enforce HTTPS** (o certificado leva alguns minutos para ser emitido).

---

## Alternativas de hospedagem

Os mesmos arquivos funcionam sem alteração em:

- **Netlify** ou **Vercel** — arraste a pasta na interface; publicação instantânea e HTTPS automático.
- **Cloudflare Pages** — conecte o repositório; build command vazio, output directory `/`.

Nesses três, o arquivo `.nojekyll` é ignorado e não causa problema.

---

## Manutenção

CSS, JavaScript e conteúdo ficam em arquivos separados, sem etapa de build. Para editar:

- **Textos** — `index.html`.
- **Cores** — bloco `:root` no topo de `assets/styles.css`. Trocar `--brand` altera a página inteira.
- **Comportamentos** — `assets/app.js`.
- **Campos do formulário** — `index.html`, dentro de `<form id="avaliacao">`. Ao adicionar um campo, use `name` sem acento; é assim que ele chega no e-mail.

> A classe `js` é aplicada por um script inline de uma linha no `<head>`. Ela precisa chegar antes da renderização, senão os blocos com animação de entrada piscam. Não mova essa linha para o `app.js`.
- **Barra superior em movimento** — edite os `<span>` dentro de `.ticker__set`; a duplicação para o loop é automática.
- **Numeração das seções** — os rótulos `01`–`10` são manuais, dentro de cada `.eyebrow`.

Se alterar a headline, regenere a `assets/og-image.jpg` para o compartilhamento continuar coerente.

---

## Acessibilidade e desempenho

Já contemplados: contraste verificado no texto sobre fundo escuro, foco visível por teclado, `prefers-reduced-motion` respeitado (desliga a barra em movimento, o halo do WhatsApp e as animações de scroll), imagens com `alt`, e HTML semântico com `<nav>`, `<header>`, `<section>` e `<footer>`.

Fontes carregadas do Google Fonts com `display=swap`. Para eliminar essa dependência externa, baixe Anton, Inter e IBM Plex Mono para `assets/fonts/` e troque o `<link>` por `@font-face`.
