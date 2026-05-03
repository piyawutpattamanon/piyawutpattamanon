## Hi, I'm Piyawut 👋

I build AI products end-to-end — from LLM pipelines and ML models to the
TypeScript apps that put them in front of users. Based in Bangkok.

Currently most interested in: structured-output LLM systems, agentic workflows,
and the data infrastructure that makes them work in production.

### Things I've built

**LLM engineering**
- **[llm-resume-parser](https://github.com/piyawutpattamanon/llm-resume-parser)** — PDF resume → typed JSON via LangChain + FastAPI.
  Parallel async extractor chains, Pydantic-typed outputs, retry + fallback so
  one bad field never sinks the parse. Pluggable LLM backend (Perplexity, local LM Studio).
- **[bigquery-nl-dashboard](https://github.com/piyawutpattamanon/bigquery-nl-dashboard)** — Natural-language dashboard
  builder for BigQuery. Next.js 15 + React 19, SSE-streamed chat → widget plan,
  drag/resize canvas. The chat output *is* the dashboard.

**Machine learning**
- **[hotel-dynamic-pricing-rl-ppo](https://github.com/piyawutpattamanon/hotel-dynamic-pricing-rl-ppo)** — Custom Gym
  environment + PPO agent for hotel revenue management. Affinity-based demand
  modelling, vacancy-aware reward shaping.
- **[store-sales-forecast](https://github.com/piyawutpattamanon/store-sales-forecast)** — Time-series forecasting on
  retail sales. SARIMAX + XGBoost + ensemble, with proper EDA, lagged moving
  averages, and `auto_arima` / `GridSearchCV` tuning.

**Data engineering**
- **[greatexpect](https://github.com/piyawutpattamanon/greatexpect)** — Great Expectations + PySpark + Delta Lake.
  Reusable `SparkDQValidator` for Airflow tasks, JSON-driven suites, ClickHouse
  date-range checks.

### Stack I reach for

`Python` · `TypeScript` · `LangChain` · `FastAPI` · `Next.js` · `PySpark` ·
`PyTorch` · `BigQuery` · `PostgreSQL` · `Delta Lake` · `Airflow` · `GCP`

### 📫 Reach me

Open to AI/ML roles, hackathon teams, and product-shaped problems.
Email: samnarak@gmail.com
