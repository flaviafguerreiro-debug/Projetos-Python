# 🔧 Projetos em Python e Pandas

Este repositório reúne notebooks práticos desenvolvidos no **Google Colab** com foco em **ETL (Extração, Transformação e Carga)**, limpeza, manipulação e análise exploratória de dados com **Python** e **Pandas**.

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/flaviafguerreiro-debug/Projetos-Python/blob/main/lab_python_01_pandas.ipynb)

---

## 📚 Atividades do Repositório

### 1. Lab Python 01: Limpeza e Manipulação de Dados com Pandas (`lab_python_01_pandas.ipynb`)
Consolidação de dados de vendas e estoque a partir de arquivos `.csv` e `.xlsx`, aplicando:
* **Importação e inspeção:** `read_csv`, `read_excel`, `info` e `head` em `sales_data.csv` e `product_inventory.xlsx`.
* **Limpeza e padronização:** tratamento de valores ausentes (`fillna` com a média em `Price`) e renomeação de colunas (`rename` de `Product_ID` para `ProductID`).
* **Cruzamento de tabelas:** junção à esquerda (*Left Join* com `merge`) entre vendas e catálogo de produtos.
* **Agrupamento e tabela dinâmica:** agregações com `groupby` e `agg` (volume de `Quantity` e soma de `Price` por `ProductName`) e matriz cruzando **Produtos × Datas de Venda** com `pivot_table`.

### 2. Lab Python 02: Análise de Pedidos e Departamentos com Pandas (`lab_python_02_pandas.ipynb`)
Geração de bases simuladas em CSV (`pedidos_loja.csv` e `categorias_itens.csv`), limpeza, filtragem de pedidos pagos, cruzamento e resumo por departamento:
* **Geração, importação e inspeção:** criação dos arquivos CSV, leitura com `pd.read_csv()` e inspeção inicial com `.head()`, `.info()` e `.columns` (identificando valor ausente em `valor_total`).
* **Limpeza, padronização e filtro:** preenchimento de valor nulo em `valor_total` com `.fillna(pedidos['valor_total'].mean())`, renomeação de `codItem` para `cod_item` com `.rename()` e filtragem dos registros com `status == 'Pago'`.
* **Cruzamento e agrupamento:** junção à esquerda (*Left Join* com `pd.merge(..., how='left')` em `cod_item`) e agregação por `departamento` com `.groupby('departamento').agg(...)` somando `qtd` e `valor_total`.
* **Matriz / tabela dinâmica:** criação de `pivot_table` cruzando `nome_item` × `data_pedido` para `qtd` (`aggfunc='sum'`) com preenchimento de vazios via `.fillna('')`.

---

## 🛠️ Tecnologias Utilizadas

* **Python 3**
* **Pandas** (`read_csv`, `read_excel`, `fillna`, `mean`, `rename`, `merge`, `groupby`, `agg`, `pivot_table`)
* **Google Colab**

---

## 📂 Estrutura do Repositório

* `lab_python_01_pandas.ipynb` — Limpeza, cruzamento, agrupamento e tabela dinâmica com Pandas.
* `lab_python_02_pandas.ipynb` — Análise de pedidos pagos, resumo por departamento e matriz de itens por data com Pandas.
* `README.md` — Documentação do repositório.

---

## 🚀 Como Executar

1. Abra o notebook desejado (`lab_python_01_pandas.ipynb` ou `lab_python_02_pandas.ipynb`) no repositório [`Projetos-Python`](https://github.com/flaviafguerreiro-debug/Projetos-Python/tree/main).
2. Abra no **Google Colab** (ou baixe o `.ipynb` para executar localmente).
3. Execute as células em sequência (**Ambiente de execução > Executar tudo**); no `lab_python_02_pandas.ipynb`, os arquivos `pedidos_loja.csv` e `categorias_itens.csv` são gerados automaticamente na primeira célula.

---

## 👩‍💻 Autora

**Flávia Guerreiro**  
* [LinkedIn](https://www.linkedin.com/in/flaviafguerreiro)  
* [GitHub](https://github.com/flaviafguerreiro-debug)
