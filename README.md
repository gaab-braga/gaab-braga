# Gabriel Braga

**Data Scientist · ML Engineer** · machine learning do dado ao deploy · Python e SQL · LLMs e RAG

Trabalho com dados há quase dois anos, com foco em **machine learning de ponta a ponta**: feature engineering
em SQL e Python, modelagem com **validação sem vazamento** e sempre contra um baseline, e entrega como **API com
Docker e CI**, protegida por testes. Numa empresa de tecnologia em seguros, mantenho em produção o **modelo de
churn de segurados** (as ações guiadas por ele reduziram o cancelamento em 15%) e escolho o forecast da DRE por
backtest.

### ML em produção e engenharia de ML

- **[aml-transaction-monitoring](https://github.com/gaab-braga/aml-transaction-monitoring)**: 5 milhões de
  transações (base pública IBM HI-Small, 0,1% de positivos). Features de rede e de janelas de tempo, XGBoost com
  Optuna e validação temporal, calibração e threshold pelo custo de cada erro. API de scoring em FastAPI
  (`/predict`, `/predict/batch`), Docker e CI no GitHub Actions com testes.
- **[credit-risk-pipeline](https://github.com/gaab-braga/credit-risk-pipeline)**: features em SQL com funções de
  janela (`ROW_NUMBER`, `LAG`), `Pipeline` e `ColumnTransformer` sem vazamento e limpeza conferida por gabarito
  numa base sintética. AUC 0,795 no teste (0,809 na CV), contra baseline.

### Ciência de dados e estatística

- **[hr-attrition-analytics](https://github.com/gaab-braga/hr-attrition-analytics)**: logística, random forest e
  gradient boosting com CV estratificada e previsão fora da dobra, travada por teste; odds ratio, qui-quadrado,
  log-rank, Kaplan-Meier e K-Means. AUC 0,816.
- **[turnover-explainable-ml](https://github.com/gaab-braga/turnover-explainable-ml)**: indicadores criados,
  random forest com busca de hiperparâmetros, SHAP e Kaplan-Meier. AUC 0,771.
- **[meta-ads-creative-analytics](https://github.com/gaab-braga/meta-ads-creative-analytics)**: teste t e d de
  Cohen entre grupos de criativos e modelos de ROAS com CV de 5 dobras; dashboard em Dash.

### LLMs, RAG e agentes

- **[chatbot-whatsapp](https://github.com/gaab-braga/chatbot-whatsapp)**: RAG com embeddings e FAISS,
  gpt-4o-mini e passagem para atendente humano. Busca avaliada em 25 perguntas (80% de acerto no top-3) e 39 testes.
- **[marketing-analytics-agent](https://github.com/gaab-braga/marketing-analytics-agent)**: agente com Gemini que
  planeja, executa e revisa análises em pandas a partir de perguntas em português.
  [Demo de 6 min](https://www.youtube.com/watch?v=8IW4VXle3JQ)

**Na empresa** (repositórios privados, sem dados): modelo de churn de segurados em produção (−15% de churn);
forecast da DRE escolhido por backtest (WAPE e MASE contra baseline); pipeline de dados com mais de 600 testes;
agentes de IA avaliados em casos reais (acerto de 83% para 92%).

---

**Stack:** Python (pandas, scikit-learn, XGBoost, LightGBM, Optuna, SHAP) · SQL e PostgreSQL · estatística e
séries temporais · TensorFlow · FastAPI · Docker · GitHub Actions · LLMs, RAG e FAISS · Power BI

**Formação:** Engenharia de Software (IESB, previsão 2027) · Machine Learning Specialization (Stanford e
DeepLearning.AI) · Deep Learning Specialization (DeepLearning.AI)

[Currículo](https://gaab-braga.github.io) · [LinkedIn](https://www.linkedin.com/in/gabrielfebraga) ·
gafebraga@gmail.com · Brasília, DF
