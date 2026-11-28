# Gabriel Braga

**Data Scientist · Machine Learning e IA Generativa · Risco de Crédito · Python, SQL e Power BI**

Desenvolvo soluções de **automação, análise de dados e IA** que aumentam a eficiência e a qualidade
das entregas. Hoje, em FP&A, transformo processos manuais em Excel em **pipelines automatizados e
testados** que alimentam **dashboards em Power BI** e apoiam a **tomada de decisão** da gestão.
Uso **agentes de IA** e **LLMs** no dia a dia de desenvolvimento e já construí agentes com IA
generativa para análise de dados de negócio.

Gosto de **identificar oportunidades, propor a solução e conduzir a entrega** de ponta a ponta,
com autonomia e documentação que outra pessoa consegue continuar.

---

### Risco de crédito e prevenção à fraude

- **[credit-risk-pipeline](https://github.com/gaab-braga/credit-risk-pipeline)**: modelo de
  **risco de crédito** para associados de uma **cooperativa** (inadimplência de 90+ dias em 6 meses).
  **Feature engineering em SQL** (`JOIN`, `ROW_NUMBER`, `LAG`), limpeza com pandas e
  pipeline do scikit-learn sem vazamento. No teste: **AUC 0,795, Gini 0,591, KS 0,442**. Base
  sintética com problemas de qualidade plantados e um gabarito para provar a limpeza.
- **[aml-transaction-monitoring](https://github.com/gaab-braga/aml-transaction-monitoring)**:
  monitoramento de lavagem de dinheiro em **5 milhões de transações** (base pública IBM, 0,1% de
  positivos). Features de rede e de janelas de tempo, XGBoost com Optuna e **validação temporal**,
  calibração e threshold pelo custo de cada erro. Produto analítico com **API em FastAPI, Docker e CI**.

### IA generativa e agentes de IA

- **[marketing-analytics-agent](https://github.com/gaab-braga/marketing-analytics-agent)**:
  **agente de IA** em Google ADK com **Gemini** (Vertex AI) que responde perguntas de negócio sobre
  uma base de campanhas, chamando funções Python para calcular e gerar gráficos. Interface em
  Chainlit. [Demo de 6 min](https://www.youtube.com/watch?v=8IW4VXle3JQ)
- **[chatbot-whatsapp](https://github.com/gaab-braga/chatbot-whatsapp)**: atendimento com **LLM e
  RAG** (busca na base de conhecimento antes de responder) e passagem para uma pessoa quando a IA
  não sabe a resposta, com avaliação da busca.
- **[azure-ai-expert-roadmap](https://github.com/gaab-braga/azure-ai-expert-roadmap)**: trilha
  prática de **MLOps e GenAIOps** no Azure: ciclo de vida, CI/CD e **sustentação de soluções de IA**.

### Automação, dados e dashboards

- **[dre-etl-pipeline](https://github.com/gaab-braga/dre-etl-pipeline)**: **estruturação de dados**
  da DRE do Excel para PostgreSQL em camadas (raw, stg, dw), checagens de qualidade e API em FastAPI.
- **[hr-attrition-analytics](https://github.com/gaab-braga/hr-attrition-analytics)**: indicadores de
  turnover, modelos validados e **dashboard** interativo em Dash.

**Na empresa** (repositórios privados, sem dados): mantenho em produção o **modelo preditivo de churn**
dos segurados, cujas ações reduziram o cancelamento em **15%**; automatizei a DRE gerencial com um pipeline em
Python que reconcilia com a planilha oficial célula a célula e publica no **Power BI** com
drill-through, protegido por mais de 600 testes automatizados; automatizei os arquivos de carga dos
rateios num sistema de planejamento financeiro, com um simulador que confere o resultado ao centavo;
e criei uma automação em VBA para o fluxo de pagamentos, com checagem de duplicidade e normalização
de dados cadastrais.

---

**Stack:** SQL · Python (pandas, scikit-learn, XGBoost) · Power BI (DAX) · PostgreSQL · FastAPI ·
Docker · GitHub Actions · LLMs (Gemini, OpenAI, Claude) · agentes de IA · Power Automate · Excel e VBA

**Como trabalho:** prova antes de entrega. Toda automação tem teste que falha quando o resultado
diverge da fonte oficial, e toda decisão fica documentada para a área.

[LinkedIn](https://www.linkedin.com/in/gabrielfebraga) · gafebraga@gmail.com · Brasília, DF
