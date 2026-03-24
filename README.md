# 📊 Dashboard Analítico de Vendas - Power BI

Um projeto completo de Business Intelligence focado em visualização de dados, análise de performance comercial e storytelling.

Este dashboard foi desenvolvido para transformar bases de dados transacionais de faturamento em insights interativos, permitindo a análise detalhada de Receita, Custos e Margem de Lucro.

##  Objetivo do Projeto

O principal objetivo deste painel é fornecer uma ferramenta centralizada para acompanhamento de KPIs estratégicos. Ele permite que gestores realizem desde uma visão macro do negócio até uma investigação granular e profunda de transações específicas por cliente, produto e unidade fabril.

##  Destaques Técnicos e Boas Práticas

* **Power Query (ETL):** Limpeza, transformação e estruturação eficiente dos dados brutos importados do Excel.
* **Modelagem de Dados:** Estruturação de tabelas fato e dimensão em um modelo *Star Schema*, garantindo performance nos filtros.
* **DAX Avançado:** Centralização dos cálculos de negócio (Receita, Custo, Margem, Volume) em uma tabela dedicada (`#Medidas`), utilizando inteligência de tempo e métricas dinâmicas.
* **UI/UX Design:** Aplicação de conceitos modernos de design de dashboards, contraste, paleta de cores consistente e alinhamento focado na experiência do usuário para uma navegação intuitiva.

##  Estrutura do Dashboard

O relatório é composto por páginas interativas e camadas de detalhamento que se complementam:

### 1. Sales Overview (Visão Executiva)

Painel principal desenhado para responder a perguntas estratégicas rapidamente. Apresenta os principais KPIs de faturamento e margem com diversas visões de quebra.

* **Indicadores Principais (Cards):** Visão instantânea da Receita, Custo e Margem (absoluta e percentual).
* **Análise de Portfólio:** Gráfico de rosca detalhando o peso das Linhas de Negócio (Aditivos vs. Lubrificantes).
* **Performance Geográfica:** Mapa interativo cruzando o volume de vendas por região e Gráfico de Barras detalhando resultados por planta industrial.
* **Tendência Temporal:** Gráfico de área sobreposto indicando a evolução de vendas mês a mês.

![Visão Geral do Dashboard de Vendas (Overview)](img\sales_overview.png)
*Figura 1: Visão Geral do Dashboard de Vendas (Overview)*

### 2. Sales Detail (Drill-Through Granular)

Página de detalhamento acessada via recurso de *Drill-through*, ideal para investigar anomalias detectadas na visão macro.

* Tabela granular contendo informações a nível de transação: ID do Cliente, Produto, Zona Geográfica e cálculos linha a linha de Custos e Margem de cada operação.

![Sales Detail - Detalhamento Granular](img\sales_detail.png)
*Figura 2: Página de Detalhes Granulares das Transações*

### 3. Interatividade Avançada e UX/UI

A arquitetura do dashboard prioriza a fluidez na navegação e o aproveitamento de espaço em tela através de recursos avançados:

* **Tooltips Personalizadas (Dicas de Ferramenta):** Painéis dinâmicos que aparecem ao passar o mouse sobre os gráficos, oferecendo uma segunda camada de dados detalhados (como o overview mensal) sem a necessidade de mudar de tela.
* **Menus Flutuantes e Padronização:** Sistema de filtros e navegação lateral que otimizam o espaço da tela principal e uso consistente de ícones para facilitar a leitura.

![UX/UI - Destaque para Tooltips](img\tooltips.png)
*Figura 3: Destaque para as Tooltips Personalizadas e sobreposição de telas de análise*

## 📂 Acesso ao Projeto

[CLIQUE AQUI PARA ACESSAR O DASHBOARD INTERATIVO](https://app.powerbi.com/view?r=eyJrIjoiNWE3NjUyMjEtZmI2ZC00MjAzLWJhZmYtYjg2OGYwNGI1ZmVhIiwidCI6IjBkNjMzMGFiLWRiZTktNDhjMC05NjhiLTU4NTlhNDI5ZGQwOCJ9)
## 🤝 Contato
    Desenvolvido por Luiz
