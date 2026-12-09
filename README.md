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

## Como o site funciona

O site é dividido em abas (páginas). Cada item do menu abre só a sua seção, e o endereço muda com `#`, então o botão Voltar do navegador funciona e dá para mandar o link direto de uma seção:

| Aba | Endereço | Onde está no index.html |
|---|---|---|
| Início | `.../` ou `.../#inicio` | `<section ... id="inicio">` |
| Quem Somos | `.../#quem-somos` | `<section ... id="quem-somos">` |
| Serviços | `.../#servicos` | `<section ... id="servicos">` |
| Diferenciais | `.../#diferenciais` | `<section ... id="diferenciais">` |
| Cases | `.../#cases` | `<section ... id="cases">` |
| Clientes | `.../#clientes` | `<section ... id="clientes">` |
| Contato | `.../#contato` | `<section ... id="contato">` |
| Solicitar Orçamento | `.../#orcamento` | `<section ... id="orcamento">` |

Cada seção tem o seu bloco `<style>` logo acima. O JavaScript fica todo no `<script>` do fim do arquivo (menu, abas, slides e formulário). Sem bibliotecas externas.

- **Menu no celular:** abaixo de 900 px de largura, o menu vira o botão ⋮ com os itens na vertical.
- **Animações:** se o aparelho estiver com "reduzir movimento" ativado, as animações e a troca automática de fotos ficam desligadas.

## Onde mexer no index.html

- **Cores:** no começo, em `:root` — `--gold` (dourado), `--bg` (preto), `--panel` (grafite dos cartões).
- **Fontes:** a linha `fonts.googleapis.com` carrega Carlito (equivalente ao Calibri) e Gelasio (equivalente ao Georgia itálico do slogan). Para trocar, mude o nome nessa linha e em `font:` no `body`.
- **Novo item de menu/aba:** crie um `<section class="band" id="nova-aba">` dentro do `<main>` e um link `<a href="#nova-aba">` no `<nav class="nav">`. O resto é automático.
- **Fotos do slideshow do Início:** dentro de `<figure class="show">`, um `<img>` por foto. A primeira é a que aparece ao abrir o site; as demais entram a cada 5 segundos.
- **WhatsApp:** procure `5511941385794` (aparece nos botões e no formulário de orçamento).
- **Formulário de orçamento:** na seção `id="orcamento"`. As opções de Tipo de Serviço ficam no `<select id="f-tipo">`; as sugestões de município, no `<datalist id="municipios">`.

## Como adicionar um novo case no carrossel

1. Coloque a foto da obra em `assets/obras/` (de preferência na horizontal, com pelo menos 900 px de largura).
2. Na seção `id="cases"`, copie um bloco inteiro `<article class="case">…</article>` e cole logo abaixo do último.
3. No bloco novo, troque: o caminho e o `alt` da foto, o número da OS (`<span class="tag">`), o nome da obra (`<h3>`), a linha de segmento (`<div class="meta">`) e os textos de Desafio, Solução e Resultado.
4. Pronto: a seta, os pontinhos e o contador (ex.: 09 / 09) se ajustam sozinhos.
5. Se quiser, acrescente a mesma foto no slideshow do Início e a linha da OS na tabela de Clientes.

## Publicação

GitHub Pages: Settings → Pages → Deploy from a branch → `main` / `(root)`.
