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
assets/clientes/*.jpg      → logotipos dos Principais Clientes (16:10)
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

## Como adicionar um novo case na Vitrine

A aba Cases mostra os cases na "Vitrine Central": o case ativo grande no meio, os vizinhos menores e esmaecidos nas laterais e, abaixo, o selo da OS, o segmento e Desafio/Solução/Resultado. Tudo é montado a partir dos blocos `<article class="case">` da seção `id="cases"`.

1. Coloque a foto da obra em `assets/obras/` (na horizontal, com pelo menos 900 px de largura; a Vitrine usa o formato 16:10).
2. Na seção `id="cases"`, copie um bloco inteiro `<article class="case">…</article>` e cole logo abaixo do último.
3. No bloco novo, troque:
   - a foto: `src` e `alt` do `<img>`;
   - dentro de `<div class="cap">` (a legenda sobre a foto): o número da OS (`<span class="tag">`) e o nome da obra (`<h3>`);
   - dentro de `<div class="body">`: a linha de segmento/descrição (`<div class="meta">`) e os textos de Desafio, Solução e Resultado.
4. Pronto: os traços indicadores, as setas, os vizinhos laterais e o painel de baixo se ajustam sozinhos.
5. Se quiser, acrescente a linha da OS em `CLIENTES_POR_ANO` (veja abaixo).

## Dados editáveis (início do script)

No fim do `index.html` há um bloco marcado **DADOS DO SITE — edite aqui**. Tudo o que muda com frequência fica nele:

- **`PROPOSTAS_POR_ANO` e `ORDENS_POR_ANO`:** números por ano dos contadores da aba Clientes. O total grande é a soma automática dos anos, e a linha pequena "2023: 1 · 2024: 11 · …" também é gerada sozinha. Para um ano novo, acrescente `2027: 5,` por exemplo.
- **`METRAGEM`:** metragem executada de cada serviço, exibida nos cartões da aba Serviços. O campo `servico` tem de ser igual ao título do cartão. Use ponto como separador decimal (ex.: `9068.22`). Com `valor: null`, o cartão fica sem contador. `CASAS_DECIMAIS` define se aparece `9.068 m²` (0) ou `9.068,22 m²` (2).
- **`ANO_ATUAL` e `CLIENTES_DO_ANO`:** tabela "Clientes Atendidos" da aba Clientes, no formato `['OS', 'Cliente', 'Segmento', 'Descrição']`. O ano aparece no título e no botão do painel. Na virada do ano, troque `ANO_ATUAL` (ex.: `2027`) e zere a lista, deixando só `[ ]`, para recomeçar.
- **`PRINCIPAIS_CLIENTES`:** painel "Empresas que Confiam na K.C" (botão "Principais Clientes"). Ele é independente da tabela.

## Como adicionar um cliente em "Principais Clientes"

1. Prepare a imagem do logotipo no formato 16:10 (ex.: 640 × 400 px), com o fundo da própria marca. Use JPG ou PNG e um nome simples, sem espaços nem acentos (ex.: `construtora-exemplo.jpg`).
2. Suba a imagem para a pasta `assets/clientes/`. No GitHub: abra a pasta, clique em **Add file → Upload files** e confirme.
3. No `index.html`, no bloco **DADOS DO SITE**, acrescente uma linha na lista `PRINCIPAIS_CLIENTES`:
   `{ arquivo: 'construtora-exemplo.jpg', nome: 'Construtora Exemplo' },`
4. Pronto. O cartão aparece com o logotipo em cima e o nome embaixo, e entra na animação em ordem sorteada. Para tirar um cliente, apague a linha dele (e, se quiser, a imagem).

## Publicação

GitHub Pages: Settings → Pages → Deploy from a branch → `main` / `(root)`.
