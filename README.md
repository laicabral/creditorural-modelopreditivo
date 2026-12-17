# Crédito Rural e Produção Agropecuária — Modelo Preditivo com Machine Learning

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/laicabral/creditorural-modelopreditivo/blob/main/analise_credito__2017_pr_ml.ipynb)

Projeto desenvolvido para o **HowBootcamps (5ª Edição — IA, Análise de Dados e Big Data)** que analisa a relação entre a concessão de crédito rural (BACEN) e o valor da produção agropecuária (IBGE - Censo Agropecuário 2017) na **Região Sul do Brasil**, aplicando **Machine Learning** (`Random Forest Regressor`) para prever o valor da produção municipal.

## Objetivo
- **Análise exploratória (2015–2025):** Investigar o *Paradoxo do Crédito* na Região Sul — a pulverização de pequenos contratos (PRONAF) versus a alta concentração de capital nos grandes produtores.
- **Pipeline de dados e modelagem (2017):** Executar ETL, higienização e cruzamento das bases do BACEN e do IBGE para as culturas de **Arroz, Feijão, Milho e Trigo**.
- **Validação regional:** Treinar um modelo preditivo com dados do **Paraná (PR) e Rio Grande do Sul (RS)** e avaliar sua capacidade de generalização nos dados de **Santa Catarina (SC)**.

## Estrutura do Repositório
```text
├── data/                                   # Bases CSV (ou instruções para download)
├── notebooks/                              # Notebook do Google Colab (.ipynb)
│   └── analise_credito_censo_2017_pr_ml.ipynb
├── models/                                 # Modelo salvo (.joblib)
│   └── pipeline_custo_floresta_otimizado.joblib
├── requirements.txt                        # Bibliotecas necessárias
└── README.md                               # Documentação do projeto
