# Lesbiel

**Lesbiel** é um arquivo digital dedicado à preservação e difusão de textos literários, ensaios e depoimentos de autoras lésbicas e bissexuais — em português e em inglês.

Cada obra está disponível em texto integral no site e em narração original no Spotify, para que a leitura possa ser também uma escuta. O projeto nasce do desejo de tornar visível o que foi silenciado: uma tradição literária rica, contínua, e ainda pouco conhecida do grande público.

> Site: https://lesbiel.com.br  
> Repositório: https://github.com/biancacavsch/lesbiel

---

## Estrutura do repositório

| Arquivo / pasta | Função |
|-----------------|--------|
| `content.js` | **Fonte única de verdade do conteúdo.** Aqui você adiciona episódios da seção Voz, citações, indicações, textos e links. Não edite o HTML à mão. |
| `build.js` | Gera os arquivos estáticos `index.html` e `links.html` a partir de `content.js` + `templates/`. Rode após alterar o conteúdo. |
| `templates/index.html` | Template da home. Os marcadores (`@@VOZ@@`, `@@QUOTES@@`, etc.) são preenchidos pelo `build.js`. |
| `templates/links.html` | Template da página de links (linktree). |
| `render.js` | Monta as seções dinamicamente no navegador (fallback caso o HTML não venha estático). Cuida do carrossel, animações, hover e modal. |
| `script.js` | Barra de progresso, scroll suave, foco por teclado e toggle do menu colapsável da Voz. |
| `style.css` | Todo o visual do site (cores, tipografia, grid, colapsável da Voz, responsividade). |
| `index.html` | Home gerada estaticamente (servida em produção). |
| `links.html` | Página de links gerada estaticamente. |
| `*.html` (raiz) | Páginas de texto integral de cada autora (ex.: `maria-firmina-dos-reis.html`). |
| `text-template.html` | Modelo para criar novas páginas de texto. |
| `assets/img/` | Imagens otimizadas para web usadas nos cards da Voz. |
| `fotos/` | Fotografias originais das autoras (arquivos-fonte). |
| `wrangler.toml` | Configuração do Cloudflare Pages. |
| `CNAME` | Domínio personalizado (`lesbiel.com.br`). |
| `SEGURANCA.md` | Política de segurança do projeto. |

---

## Seção Voz — episódios no Spotify

A seção **Voz** exibe os episódios de áudio no formato de cards. Cada card traz o número do episódio, o retrato da autora, título, subtítulo, descrição e o botão "Escute o episódio completo", que abre o Spotify em uma nova aba.

Os episódios estão cadastrados em `content.js`, dentro do array `voz`. Cada item tem os campos:

- `number` — número do episódio (ex.: `"04"`)
- `img` — caminho da imagem da autora em `assets/img/`
- `alt` — texto alternativo da imagem
- `imgClass` — classe de cor do card (`card-img-verde` ou `card-img-bege-dark`)
- `title` — nome da autora
- `subtitle` — `"Episódio no Spotify"`
- `text` — descrição curta da autora
- `link` — URL do episódio no Spotify

### Como adicionar um novo episódio

1. Coloque o retrato da autora em `assets/img/` (formato JPG, idealmente ≤ 900 px de largura, com `qualidade` reduzida para web).
2. Abra `content.js` e adicione um novo objeto ao array `voz`, seguindo o padrão dos itens existentes.
3. Rode `node build.js` para regenerar `index.html`.
4. Confira o `index.html` gerado e teste localmente.
5. Faça commit e push; o Cloudflare Pages faz o deploy automático ao receber o push na `main`.

### Episódios atualmente publicados

| # | Autora | Link no Spotify |
|---|--------|-----------------|
| 01 | Katherine Mansfield | https://open.spotify.com/episode/6DZ06yDV5CeFYI8AKCNhV1?si=03ab9b8154ee410e |
| 02 | Monique Wittig | https://open.spotify.com/episode/5AVX1jOcVTA9JNTHONkWMS?si=50c6145f5bc24bda |
| 03 | Leslie Feinberg | https://open.spotify.com/episode/380MFYWZtdh1E3BHJP22M5?si=c53e8f9da3ef4d14 |
| 04 | Maria Firmina dos Reis | https://open.spotify.com/episode/4f79iqr6DF7iEvSYIYbBol?si=ca36e75ccd5d4912 |
| 05 | Gloria Anzaldúa | https://open.spotify.com/episode/3yP4gY2aEUpKUzoRTZrdxG?si=112213df96ee43d8 |

---

## Menu colapsável da Voz

Quando a seção Voz tem vários episódios, a grade ocupa bastante espaço na UI. Por isso o rótulo "Voz — episódios em áudio" funciona como um botão colapsável:

- Clicar no rótulo expande/fecha a grade de cards.
- O estado é controlado pelo atributo `aria-expanded` e pela classe `.open` (CSS em `style.css`, JS em `script.js`).
- Não é necessário alterar JavaScript: basta ativar o botão `.voz-toggle` e o container `.voz-collapsible` no template `templates/index.html`.

---

## Desenvolvimento local

### Pré-requisitos
- Node.js (qualquer versão recente)

### Gerar o site estático
```bash
node build.js
```
Isso lerá `content.js` e os templates, produzindo `index.html` e `links.html` com o conteúdo já incorporado (ideal para SEO).

### Testar localmente
Abra o arquivo `index.html` diretamente no navegador ou sirva com um servidor estático simples, ex.:
```bash
npx serve .
# ou
python3 -m http.server 8000
```

### Deploy
O site é hospedado no **Cloudflare Pages**, conectado a este repositório no GitHub. Qualquer push na branch `main` dispara o build e o deploy automático. O domínio personalizado é `lesbiel.com.br` (arquivo `CNAME`).

---

## Créditos

- Tipografia: **General Sans** (via Google Fonts)
- Imagens: retratos das autoras, pastas `assets/img/` e `fotos/`
- Ícones: SVGs inline em `content.js`, `render.js` e `build.js`

---

## Contato e licença

Projeto de extensão da Universidade Estadual de Campinas (UNICAMP).  
Instagram: https://www.instagram.com/lesb.iel
