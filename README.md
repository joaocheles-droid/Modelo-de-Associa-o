# 🛒 Análise de Regras de Associação (Market Basket Analysis) em R

Este projeto aplica técnicas de **Mineração de Dados (Data Mining)** utilizando o algoritmo **Apriori** na linguagem R para identificar padrões de compra e associações entre produtos (análise de cesta de compras).

## 🎯 Objetivo do Projeto
Descobrir quais produtos costumam ser comprados juntos com maior frequência, calculando métricas fundamentais como **Suporte**, **Confiança** e **Lift** para apoiar decisões de recomendação, layout de loja e promoções cruzadas (*cross-selling*).

## 🛠️ Tecnologias e Pacotes Utilizados
* **Linguagem:** R / R Markdown
* **Manipulação de Dados:** `dplyr`, `data.table`, `readxl`
* **Mineração de Regras:** `arules`
* **Visualização de Dados:** `ggplot2`, `ggrepel`, `arulesViz`

## 📂 Estrutura da Análise
O código está dividido nas seguintes etapas:
1. **Preparação do Ambiente:** Carregamento dos pacotes necessários.
2. **Leitura e Exploração (Formato Basket):** Importação de transações agrupadas e análise estatística inicial.
3. **Mineração de Regras (Apriori):** Geração de regras de associação e filtragem por produtos específicos (ex: cerveja e fraldas).
4. **Análise de Frequência:** Identificação e visualização gráfica dos 10 itens mais vendidos.
5. **Ajuste de Parâmetros e Visualização Customizada:** Flexibilização de suporte/confiança e criação de gráficos de dispersão com `ggplot2`.
6. **Análise por Lift e Gráficos Interativos:** Ordenação pelo poder de associação (`lift`) e visualização em grafos e matrizes (`arulesViz`).
7. **Importação de Outros Formatos:** Exemplos práticos de leitura de bases no formato tabular (`single` em CSV) e planilhas Excel (`.xlsx`).
