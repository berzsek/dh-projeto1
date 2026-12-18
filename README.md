# Rodflix - Projeto I (Design Hipermédia)

Aluno: Rodrigo Mateus Freitas, n.º 2055426, CTeSP TPSI, turma B

Página publicada: https://berzsek.github.io/dh-projeto1/

Código no GitHub: https://github.com/berzsek/dh-projeto1

## 1. Introdução

Este relatório acompanha a fase 1 do Projeto I da UC de Design Hipermédia. O objetivo era criar um protótipo de alta fidelidade de uma plataforma de streaming, só com HTML e CSS, pensado primeiro para telemóvel (320 px) e com atenção à acessibilidade (WCAG 2).

### 1.1 Âmbito
A aplicação, chamada Rodflix, tem:
- uma página inicial (landing) com um botão "Ver catálogo";
- um menu que se abre e fecha, para ir a cada categoria e às configurações;
- um catálogo com todas as categorias numa só página (séries, filmes, curtas, originais e documentários), com 6 títulos em cada uma, em mosaico;
- a possibilidade de ver uma categoria de cada vez, através do menu;
- uma página de detalhe de cada título, com sinopse, ano, avaliação em estrelas e ligação para voltar;
- uma página de configurações com 5 opções (legendas, controlo de velocidade, atalhos, comandos de voz e 2K/4K).

## 2. Arquitetura

**Sistema:** o projeto está guardado no GitHub e a página fica online no GitHub Pages. Quando abrimos o link https://berzsek.github.io/dh-projeto1/ no browser, ele vai buscar o `index.html`, o `estilo.css` e as imagens.

**Estrutura de pastas:**
```
dh-projeto1/
├── index.html      (única página, com todas as secções)
├── estilo.css      (todo o CSS)
├── img/            (capas dos títulos e imagem de destaque)
├── versao-inicial/ (primeira versão, usada no primeiro teste)
├── AccessMonitor/  (relatórios de acessibilidade)
└── README.md       (este relatório)
```

É uma SPA: uma só página com várias secções, ligadas por `id` (`#catalogo`, `#series`, `#detalhe-1`, ...). O CSS mostra apenas a secção que está em `:target`.

## 3. Metodologia
1. Escrevi primeiro a estrutura em HTML semântico (`header`, `nav`, `main`, `section`, `article`, `footer`), sem CSS.
2. Liguei as secções com links para `id` e testei a navegação.
3. Fiz o CSS começando pelos 320 px. As cores, os espaços, o raio dos cantos e a duração das transições estão em variáveis no `:root`, para mudar o aspeto num só sítio.
4. Fiz o mosaico com CSS Grid e depois adaptei a ecrãs maiores (`media query`) e a cartões (`container query`).
5. Testei a página:
   - com o teclado (Tab para percorrer os links e Enter e Esc para abrir e fechar o menu);
   - a 320 px e com zoom a 200 %, sem scroll horizontal;
   - no validador de HTML do W3C, sem erros;
   - no AccessMonitor, com 10 em 10.

## 4. Desafios e soluções
- **Menu que abre e fecha:** o menu aparecia no centro do ecrã. Usei o atributo `popover` e posicionei-o por baixo do botão "Menu" (com um posicionamento alternativo usando `inset` e `margin: 0`).
- **Várias "páginas" sem ficheiros separados:** usei secções com `id` e o seletor `:target`, e `:has()` para esconder o início quando outra secção está ativa.
- **Voltar ao início:** ao escolher "Início", a página ficava vazia, porque o `:has()` escondia a própria secção ativa. Resolvi com `:not(#inicio)`.
- **Catálogo com todas as categorias:** usei `:has(#catalogo:target)` para mostrar todas as categorias quando o catálogo está ativo, sem repetir HTML.
- **Imagens esticadas ou partidas:** defini `width` e `height` nas imagens e `max-width: 100%` e `height: auto` no CSS.
- **Estrelas só com CSS:** usei um pseudo-elemento `::before` com gradiente e uma variável `--nota`, e acrescentei um texto só para leitores de ecrã.

## 5. Observações
O enunciado fala em mosaico de vídeos. Como o professor indicou nas aulas que a imagem pode substituir o vídeo, cada título aparece com uma capa (miniatura). As capas e a imagem de destaque são ilustrações originais, geradas para este projeto (sem direitos de autor). Os textos são provisórios.

Testei o AccessMonitor em duas versões: a inicial (3 séries, cartões sem capas) e a final (30 títulos com capas e catálogo). Os relatórios estão na pasta `AccessMonitor`, e a versão inicial está na pasta `versao-inicial` (online em https://berzsek.github.io/dh-projeto1/versao-inicial/).

Os avisos do AccessMonitor não são erros: são links internos da SPA, o idioma `pt-PT` e indicações para ver manualmente (cabeçalhos e contraste AAA, nível não exigido).

Na aula de 16/12, o professor indicou que a fase 2 (versão final, protótipo de alta fidelidade) poderá incluir:
- um menu lateral e um rodapé;
- navegação dos mosaicos com scroll horizontal;
- animações e sliders;
- realçar o vídeo quando é selecionado com o teclado;
- o uso de nesting, `:is()`, `:where()`, `:has()`, media queries e container queries;
- um novo teste de acessibilidade.

## 6. Conclusão
O projeto cumpre os requisitos da fase 1: HTML semântico, responsividade mobile-first, CSS organizado e acessibilidade. O AccessMonitor deu 10 em 10 em todos os critérios, sem erros, nas duas versões testadas. Aprendi a organizar uma página em secções, a usar o Grid e a testar a acessibilidade. Na fase 2 vou melhorar o projeto de acordo com o que o professor indicar.
