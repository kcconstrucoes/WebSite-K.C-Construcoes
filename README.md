# Site K.C Construções

Site institucional da K.C Construções, Reformas e Adequações, no padrão do Catálogo de Serviços 2026 e da Apresentação RV.01.

## Estrutura

```
index.html                 → a página inteira (textos, cores, fontes e layout)
assets/kc-logo-branco.png  → logotipo completo em branco
assets/kc-simbolo.png      → símbolo KK (cabeçalho, rodapé e ícone da aba)
assets/hero-kc.jpg         → imagem da abertura
assets/quem-somos.jpg      → imagem da seção Quem Somos
assets/obras/*.jpg         → uma foto por case de obra
README.md                  → este arquivo
```

## Onde mexer no index.html

- **Cores:** no começo, em `:root` — `--gold` (dourado), `--bg` (preto), `--panel` (grafite dos cartões).
- **Fontes:** a linha `fonts.googleapis.com` carrega Carlito (equivalente ao Calibri) e Gelasio (equivalente ao Georgia itálico do slogan). Para trocar, mude o nome nessa linha e em `font:` no `body`.
- **Seções:** cada seção começa com um comentário `<style>` e um `<section id="...">`: inicio, quem-somos, servicos, diferenciais, cases, clientes, contato.
- **Novo case:** copie um bloco `<article class="case">…</article>`, troque textos e a foto em `assets/obras/`.
- **WhatsApp:** procure `5511941385794`.

## Publicação

GitHub Pages: Settings → Pages → Deploy from a branch → `main` / `(root)`.
