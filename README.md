# TCC — Precos Internacionais de Commodities e Desmatamento na Amazonia Legal

TCC de graduacao em Ciencia de Dados (UNIVESP 2026).

## Objetivo

Analisar a relacao entre precos internacionais de commodities (soja, boi gordo, algodao, milho), cambio USD/BRL, politicas publicas e desmatamento na Amazonia Legal (2010-2023).

## Abordagem

- Analise exploratoria (EDA)
- Correlacao (Pearson, Spearman, defasada)
- Deteccao de anomalias (Z-score, IQR)
- Regressao (OLS + Random Forest + SHAP)
- Sistema de alerta por cenarios

## Dados

| Fonte | Descricao | Periodo |
|-------|-----------|---------|
| PRODES (INPE) | Desmatamento anual por estado (km²) | 2008-2023 |
| Bloomberg | Precos de commodities e cambio (mensal) | 2010-2023 |
| Politicas | Dummies para marcos regulatorios (PPCDAm, Codigo Florestal) | 2008-2023 |

**Painel final:** 9 estados x 14 anos = 126 observacoes

## Notebooks

| # | Notebook | Descricao |
|---|----------|-----------|
| 01 | `01_data_preparation.ipynb` | Carga, limpeza, merge, lags |
| 02 | `02_eda.ipynb` | Visualizacoes e estatisticas descritivas |
| 03 | `03_correlation_analysis.ipynb` | Correlacoes, VIF, Pooled OLS |
| 04 | `04_anomaly_detection.ipynb` | Z-score, IQR, tabela de anomalias |
| 05 | `05_regression_model.ipynb` | OLS, RF, SHAP, comparacao, alertas |

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install shap
# para explicabilidade no notebook 05
```

## Estrutura

```
TCC/
├── CLAUDE.md              # Instrucoes para agentes
├── data/
│   ├── processed/         # panel_state_year.csv + PRODES
│   └── raw/               # Bloomberg
├── notebooks/             # 5 notebooks sequenciais
├── outputs/figures/       # Graficos gerados
├── requirements.txt
└── README.md
```

## Referencias

1. Dias et al. (2024) "Predicting the pulse of the Amazon", J. Env. Management
2. Gao (2019) "Deforestation Prediction Using Time Series and LSTM", ITCA

## Licenca

Projeto academico — UNIVESP TCC 2026.
