# Análise de vendas da Olist com SQL

Projeto de estudo em que coloquei em prática o que venho aprendendo de SQL, usando a base pública de e-commerce da Olist (cerca de 100 mil pedidos feitos entre 2016 e 2018) e dados de população do IBGE.

Minha pergunta principal foi: **por que alguns estados, como o Mato Grosso, compram tão pouco em comparação com São Paulo?**

## Ferramentas
- VS Code com notebooks Jupyter
- Python (Anaconda)
- DuckDB, para rodar SQL direto nos arquivos CSV
- pandas e matplotlib, para tabelas e gráficos

## Dados
Os arquivos de dados não estão no repositório por causa do tamanho. Para rodar o projeto, baixe:

1. **Olist:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle). Extraia os CSVs dentro da pasta `data/`.
2. **IBGE:** população residente por estado, Censo 2022 ([SIDRA, tabela 4709](https://sidra.ibge.gov.br/tabela/4709)). Esse arquivo já está no repositório como `data/populacao_uf.csv`.

## Estrutura
```
projeto-olist/
├── data/                  ← CSVs (Olist + IBGE)
└── notebooks/
    └── analise_vendas.ipynb
```

## Como rodar
1. Baixe os dados da Olist e coloque os CSVs em `data/`.
2. Abra `notebooks/analise_vendas.ipynb` no VS Code ou no Jupyter.
3. Rode todas as células (Run All).

## Principais descobertas
- 97% dos 99.441 pedidos foram entregues. Cancelados e indisponíveis somam pouco mais de 1%.
- Faturamento total de R$ 16 milhões, com ticket médio de R$ 161.
- O melhor mês foi novembro de 2017 (Black Friday), com R$ 1,19 milhão.
- SP concentra 42% dos pedidos. O MT tem menos de 1%, mas, comparando com a população, faz 24,8 pedidos por 100 mil habitantes e fica em 11º lugar, na frente da Bahia.
- No MT a entrega leva 18 dias (contra 8,7 em SP) e o frete custa R$ 28,17 (contra R$ 15,15).
- Quando o pedido atrasa, a nota do cliente cai de 4,29 para 2,57.

## Recomendação
Um ponto de distribuição no Centro-Oeste, talvez com um modelo parecido com o Full do Mercado Livre, para reduzir prazo e frete. Depois disso, expandir a equipe de vendas na região, possivelmente com um parceiro de logística que ofereça transporte e equipe comercial juntos. São ideias que precisariam de um estudo de custos antes de serem colocadas em prática.

Os detalhes de cada análise, os erros que cometi no caminho e o meu raciocínio estão no notebook.
