# AluraStore - Análise de Vendas e Desempenho de Lojas

## 📖 Sobre o Projeto

Este projeto foi desenvolvido como o primeiro desafio da **Especialização em Data Science da Alura + ONE (Oracle Next Education)**. O objetivo é realizar uma análise de dados das quatro lojas da rede fictícia "AluraStore" para auxiliar o proprietário, Sr. João, na tomada de decisão sobre qual unidade vender para investir em um novo empreendimento.

A análise foca em métricas chave de desempenho para identificar a loja com a menor eficiência e, com base nos resultados, fornecer uma recomendação clara e fundamentada em dados.

## 📊 Tabela de Conteúdos
* [Sobre o Projeto](#-sobre-o-projeto)
* [Análises Realizadas](#-análises-realizadas)
* [Ferramentas e Bibliotecas](#-ferramentas-e-bibliotecas)
* [Como Utilizar](#-como-utilizar)
* [Estrutura dos Dados](#-estrutura-dos-dados)
* [Resultados e Conclusão](#-resultados-e-conclusão)
* [Visualizações de Dados](#-visualizações-de-dados)

## 📈 Análises Realizadas

Para determinar a loja com o menor desempenho, foram avaliadas as seguintes métricas:

1.  **Faturamento Total por Loja:** Comparação da receita total gerada por cada uma das quatro lojas.
2.  **Vendas por Categoria:** Identificação das categorias de produtos mais e menos populares em cada unidade.
3.  **Média de Avaliação dos Clientes:** Análise da satisfação do cliente com base nas avaliações de compra.
4.  **Produtos Mais e Menos Vendidos:** Levantamento dos produtos com maior e menor volume de vendas por loja.
5.  **Custo Médio do Frete:** Comparação do valor médio de frete entre as lojas.

## 🛠️ Ferramentas e Bibliotecas

O projeto foi desenvolvido inteiramente em um ambiente de notebook, utilizando as seguintes ferramentas:

- **Linguagem:** Python 3
- **Ambiente:** Google Colab
- **Bibliotecas Principais:**
  - `pandas` para manipulação e análise dos dados.
  - `matplotlib` e `seaborn` para criação de visualizações gráficas.

## 🚀 Como Utilizar

O projeto está contido em um único Jupyter Notebook (`.ipynb`). Para executá-lo, siga os passos abaixo:

1.  Faça o download do arquivo `.ipynb` deste repositório.
2.  Abra o Google Colab ([colab.research.google.com](https://colab.research.google.com/)).
3.  No menu, clique em `Arquivo > Upload de notebook...` e selecione o arquivo baixado.
4.  Com o notebook aberto, clique em `Ambiente de execução > Executar tudo`.

O notebook já contém os links para os datasets em formato CSV, hospedados no GitHub, portanto, não é necessário baixar os dados separadamente. Todas as análises e visualizações serão geradas diretamente no ambiente.

## 🗃️ Estrutura dos Dados

Os dados de vendas de cada loja estão em arquivos CSV separados, mas compartilham a mesma estrutura de colunas:

| Coluna | Descrição |
| :--- | :--- |
| `Produto` | Nome do produto vendido. |
| `Categoria do Produto` | Categoria à qual o produto pertence. |
| `Preço` | Preço unitário do produto. |
| `Frete` | Custo do frete para a entrega. |
| `Data da Compra` | Data em que a compra foi realizada. |
| `Vendedor` | Nome do vendedor responsável. |
| `Local da compra` | Estado (UF) onde a compra foi efetuada. |
| `Avaliação da compra` | Nota de avaliação dada pelo cliente (1 a 5). |
| `Tipo de pagamento` | Método de pagamento utilizado. |
| `Quantidade de parcelas`| Número de parcelas da compra. |
| `lat`, `lon` | Coordenadas geográficas do local da compra. |

## 📈 Resultados e Conclusão

Após a análise detalhada das métricas, a recomendação para o Sr. João é a **venda da Loja 4**.

**Justificativa:**

Apesar de ter o frete médio mais competitivo, a Loja 4 apresentou o **menor faturamento total** entre as quatro unidades. Além disso, a análise dos produtos mais vendidos revelou uma **dificuldade em comercializar itens de maior valor agregado**, como eletrônicos e eletrodomésticos, que são cruciais para a lucratividade das outras lojas. A avaliação média dos clientes, embora positiva, não se destacou a ponto de compensar as desvantagens financeiras.

A venda desta unidade permitirá a realocação de capital para fortalecer as operações das lojas mais rentáveis (especialmente a Loja 1, líder em faturamento) e otimizar o desempenho geral da rede AluraStore.

## 📊 Visualizações de Dados

Foram gerados diversos gráficos para facilitar a compreensão dos dados. Abaixo estão alguns exemplos:

**1. Faturamento Total por Loja**
*Gráfico de barras comparando a receita de cada loja.*
![Faturamento Total por Loja](assets/g1.png)

**2. Vendas por Categoria**
*Gráfico de barras comparando a quantidade de vendas por categoria de produto em cada loja.*
![Vendas por Categoria](assets/g10.png)

**3. Produtos Mais Vendidos**
*Gráficos de pizza mostrando os 5 produtos mais vendidos em cada loja.*
![Produtos Mais Vendidos Loja 1](assets/g2.png)
![Produtos Mais Vendidos Loja 2](assets/g3.png)
![Produtos Mais Vendidos Loja 3](assets/g4.png)
![Produtos Mais Vendidos Loja 4](assets/g5.png)