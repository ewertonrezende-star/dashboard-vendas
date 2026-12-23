# Dashboard de Vendas — COOPSINTRA

Painel de análise comercial da Cooperativa Agrícola de Sintra, com indicadores, gráficos e comparações de vendas por loja, período, família e produto.

- **Dashboard:** https://ewertonrezende-star.github.io/dashboard-vendas/
- **Repositório:** https://github.com/ewertonrezende-star/dashboard-vendas
- **Branch:** `main`

## Objetivo

Disponibilizar uma visão consolidada da atividade comercial para apoiar a análise de desempenho, acompanhar a evolução das vendas e comparar resultados entre lojas e períodos.

## Áreas do painel

A interface inclui áreas de:

- **Visão Geral** — indicadores globais e evolução.
- **Topsellers / Famílias** — análise de produtos e famílias com maior desempenho.
- **Análise de Vendas** — exploração de dados e tendências.
- **Comparativos** — comparação entre períodos.
- **Por Loja** — análise individual e comparativa das lojas.
- **Carregar Dados** — área de atualização/importação dos dados disponibilizada pela aplicação.

## Funcionalidades

- Indicadores de vendas e variações.
- Gráficos de evolução temporal.
- Rankings e análise de produtos/famílias.
- Filtros para explorar os dados por loja, período e categoria.
- Comparação entre lojas e períodos.
- Importação de dados através das opções disponíveis na interface.
- Apresentação de valores e quantidades, conforme os dados carregados.

## Lojas

O painel contempla as lojas da cooperativa, incluindo Albarraque, Arneiro Marinheiro, Colares, Mem Martins, Sintra e Sabugo. A identificação apresentada depende do conjunto de dados carregado.

## Tecnologia e estrutura

- HTML, CSS e JavaScript.
- Chart.js para gráficos.
- SheetJS para leitura de folhas de cálculo.
- Supabase JS para integração com a base de dados configurada.
- Ficheiro principal: `index.html`.
- Logótipo: `logo-coopsintra.png.png`.
- Publicação estática através do GitHub Pages.

## Utilização e atualização

Abrir o dashboard no endereço publicado e utilizar a área **Carregar Dados** para atualizar os dados de análise, seguindo o modelo e as instruções apresentados na própria aplicação.

Antes de carregar um ficheiro, confirmar o período, as lojas, os campos numéricos e a estrutura esperada. Não misturar períodos nem substituir dados históricos sem validação.

## Segurança e manutenção

- Os dados comerciais são informação interna: não publicar ficheiros de origem no repositório.
- Não colocar chaves privadas, passwords ou tokens no código.
- Proteger operações e tabelas através das políticas configuradas no Supabase.
- Validar totais e filtros após cada alteração ao processo de importação.
