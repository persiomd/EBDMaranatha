# Presbiterianismo Puro e Simples — Aula 01 · versão mobile

Página HTML única, responsiva e **100% offline**, adaptada da apresentação
`Presbiterianismo_Puro_e_Simples_Aula_01.pptx` (o arquivo original não foi alterado).

## Como abrir

- Navegador no computador: dê dois cliques em `index.html`.
- Celular: copie a pasta inteira (ou descompacte o `.zip`) e abra `index.html`.
  Também funciona publicado em qualquer hospedagem estática — basta manter a pasta `assets/` ao lado do HTML.
- Não há CDN, fontes externas, rastreadores ou qualquer requisição de rede.

## O que tem na página

- **Abertura** com capa, tema da aula e atalhos para começar a leitura ou abrir o índice.
- **8 blocos de leitura:** 01 O tema · 02 Diagnóstico · 03 A aliança · 04 Os cinco elementos do pacto ·
  05 O pacto através das Escrituras · 06 A Ceia do Senhor · 07 Panorama da aliança · 08 Conclusão.
- **Navegação:** barra de progresso de leitura, topo fixo com botão **Índice** (gaveta em celular/tablet),
  trilho lateral fixo em telas com 1120 px ou mais e botão **voltar ao topo**.
- **3 infográficos originais** ampliáveis em lightbox, com zoom (toque em qualquer pôster para abrir).
- **Referências** ao final (Han, Horton, Robertson, Van Groningen e a Escritura).

## Conteúdo e imagens

O texto foi transcrito e organizado a partir dos slides; as citações mantêm os destaques visuais do material
original. As imagens vêm da própria apresentação e foram recortadas, recompostas ou recomprimidas em WebP/PNG:

- capa e retratos (slides 1, 3–5, 7–10 e 19) e fotos históricas da tese (slide 6);
- infográficos dos slides 11, 18 e 20 (pôsteres WebP em alta definição);
- ícones dourados dos elementos do pacto e das etapas da aliança, recortados e limpos.
- Tipografia local: **Fraunces** (títulos) e **Inter** (texto), em `assets/*.woff2` (licença SIL Open Font License).

## Acessibilidade e desempenho

- Marcação semântica, link “Pular para o conteúdo”, textos alternativos, foco visível e navegação por teclado
  (a gaveta e o lightbox fecham com `Esc`; o foco retorna ao elemento de origem).
- Respeita `prefers-reduced-motion` e tem folha de estilo de impressão.
- Sem bibliotecas: CSS e JavaScript embutidos no HTML; imagens abaixo do topo carregam sob demanda (`loading="lazy"`).
- Pacote completo com menos de 1 MB.

## Verificação realizada

- Chrome headless 159: viewports de 320 a 1920 px sem rolagem horizontal, sem erros de console e sem falhas de rede.
- Todas as imagens e fontes carregando via `file://` (33 arquivos em `assets/`).
- Testados: índice/gaveta, âncoras, seção ativa, lightbox (abrir, ampliar, reduzir, fechar por botão, `Esc` e clique fora),
  barra de progresso e botões de retorno ao topo.
