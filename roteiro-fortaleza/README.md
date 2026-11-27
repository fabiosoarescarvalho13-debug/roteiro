# Roteiro Natal a Fortaleza

Site de um roteiro de viagem (29/11 a 04/12): Natal, Mossoró e Fortaleza, dia após dia.
Uma página só, feita para o celular, com cena 3D animada ao fundo (three.js), progresso das paradas salvo no aparelho, links para o mapa e botão de enviar o roteiro.

## Como ver no seu computador

Abra o arquivo `site/index.html` no navegador. Precisa de internet para carregar o three.js e a fonte.

## Como publicar (GitHub Pages)

Com o [GitHub CLI](https://cli.github.com/) instalado e logado (`gh auth login`), dentro desta pasta:

```bash
git init -b main
git add .
git commit -m "Roteiro Natal a Fortaleza"
gh repo create roteiro-fortaleza --public --source=. --push
gh api -X POST repos/:owner/roteiro-fortaleza/pages -f build_type=workflow
```

Depois que a Action terminar (aba **Actions** do repositório), o site fica em
`https://SEU-USUARIO.github.io/roteiro-fortaleza/`.

Sem o GitHub CLI: crie um repositório público no site do GitHub, envie estes arquivos e, em
**Settings > Pages**, escolha **Source: GitHub Actions**.

## Estrutura

- `site/index.html`: o site inteiro (HTML, CSS e JavaScript em um arquivo).
- `.github/workflows/pages.yml`: publica a pasta `site` no GitHub Pages a cada envio na branch `main`.

## Como editar o roteiro

No começo do `<script>` de `site/index.html`, a lista `D` guarda os dias e as paradas.
Cada parada é `[horário, emoji, título, detalhe, tipo, busca no mapa]`, e o tipo é `go`, `pl` ou `meal` (acrescente `opt` para opcional).

## Tecnologias

HTML, CSS e JavaScript puros, [three.js](https://threejs.org/) r128 (via CDN) e a fonte Outfit (Google Fonts).
