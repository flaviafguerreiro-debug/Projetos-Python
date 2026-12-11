# 🔧 Lab Python 01: Limpeza e Manipulação de Dados com Pandas

Este projeto demonstra um fluxo prático de **ETL (Extração, Transformação e Carga)** e análise exploratória de dados utilizando **Python** e a biblioteca **Pandas**, desenvolvido no Google Colab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/flaviafguerreiro-debug/Projetos-Python/blob/main/lab_python_01_pandas.ipynb)

---

## 🎯 Objetivo

Consolidar dados de vendas e estoque provenientes de fontes distintas (`.csv` e `.xlsx`), aplicando técnicas de tratamento de valores ausentes, padronização de esquemas, cruzamento de tabelas e agregação de métricas para apoiar a tomada de decisão.

---

## 🛠️ Tecnologias Utilizadas

* **Python 3**
* **Pandas** (manipulação, limpeza, `merge`, `groupby` e `pivot_table`)
* **Google Colab** (ambiente de desenvolvimento)

---

## 📋 Etapas do Projeto

1. **Importação e Inspeção (`read_csv`, `read_excel`, `info`, `head`):**
   * Carregamento das bases `sales_data.csv` (vendas) e `product_inventory.xlsx` (estoque).
   * Verificação de tipos de dados, colunas e identificação de registros nulos.
2. **Limpeza e Padronização (`fillna`, `rename`):**
   * Imputação de valores ausentes na coluna `Price` utilizando a média dos preços.
   * Renomeação da chave `Product_ID` para `ProductID` a fim de padronizar o cruzamento entre as tabelas.
3. **Cruzamento de Tabelas (`merge`):**
   * Junção à esquerda (*Left Join*) entre os dados de vendas e o catálogo de produtos para enriquecer a base com nomes e níveis de estoque.
4. **Agrupamento e Agregação (`groupby`, `agg`):**
   * Cálculo do volume total vendido (`Quantity`) e soma de preços por produto (`ProductName`).
5. **Tabela Dinâmica (`pivot_table`):**
   * Criação de uma matriz cruzando **Produtos × Datas de Venda** para visualizar a distribuição diária de saídas.

---

## 📂 Estrutura do Repositório

* `lab_python_01_pandas.ipynb`: Notebook completo com códigos, comentários e saídas executadas.
* `README.md`: Documentação do projeto.

---

## 🚀 Como Executar

1. Clique no botão **Open in Colab** no topo deste arquivo (ou baixe o `.ipynb` para rodar localmente).
2. Execute as células em sequência (`Ambiente de execução > Executar tudo`).
3. Faça o upload dos arquivos de entrada (`product_inventory.xlsx` e `sales_data.csv`) quando solicitado na **Tarefa 1**.

---

## 👩‍💻 Autora

**Flávia Guerreiro**  
* [LinkedIn](https://www.linkedin.com/in/flaviafguerreiro)  
* [GitHub](https://github.com/flaviafguerreiro-debug)
