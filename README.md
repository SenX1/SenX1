# Hi, I'm Arseniy

I'm a third-year AI Engineering student at ITMO University in St. Petersburg, focused on classical machine learning, tabular data, time-series forecasting and ML engineering.

I build reproducible ML pipelines, from data preparation and validation to experiment tracking, model serving and monitoring. I also work on retrieval evaluation for RAG systems. I'm looking for paid remote junior ML Engineer / Data Scientist roles.

## Selected projects

### [FX Predictor AI — USD/EUR Forecasting Service](https://github.com/Vladimir-119/fx-predictor-ai)

Joint project with Vladimir Volkov: an end-to-end forecasting service using official ECB reference rates, FastAPI, CatBoost, PostgreSQL, MLflow, RustFS, RabbitMQ/FastStream and Docker Compose.

- Compared six model configurations across three expanding-window CV folds. Regularized CatBoost reduced MAE versus the last-rate baseline by **0.84% on CV and 2.01% on a 63-observation holdout** (0.00193443 vs 0.00197407 EUR per USD). The holdout was inspected during research; confirmation on new data is still needed.
- Shared feature computation between training and inference, automated rate updates and data freshness checks, and versioned data and models in MLflow with explicit candidate-to-champion promotion.
- Implemented background inference with bounded queues, retries, task status retrieval and idempotent PostgreSQL storage.
- Added OpenTelemetry tracing, Grafana queue dashboards and alerts, automated tests and GitHub Actions CI. In two load tests, all 100 tasks per run completed; with queue controls enabled, Ready stayed at or below 20 and Unacked at or below one. This demonstrates backlog control, not faster model inference.

### [GraphRAG Research Workbench — Multi-hop Retrieval Evaluation](https://github.com/SenX1/graph-rag)

Joint MLOps research project with Vladimir Volkov comparing six retrieval strategies on MultiHopRAG. The stack includes FastAPI, Sentence Transformers, Qdrant Local, spaCy, NetworkX and a React/TypeScript research interface.

- Indexed **609 articles, 16,487 chunks, 20,050 entities and 33,546 edges** without LLM calls during indexing. Compared dense retrieval, BM25, reciprocal rank fusion (RRF), graph retrieval, hybrid graph retrieval and adaptive hybrid retrieval.
- On 120 test questions (106 with gold evidence), adaptive retrieval achieved **72.64% Recall@5 vs 51.10% for dense retrieval**. BM25 remained faster and recovered more complete evidence, highlighting the limitations of graph expansion.
- On a separate 24-question generation evaluation, adaptive retrieval used **23.46% fewer tokens** than dense RAG at the same Exact Match (37.5%). Dense + BM25 achieved higher Exact Match (45.83%). The small sample limits conclusions.
- Evaluated 72 configurations on development data, checked a revised adaptive strategy on separate test questions, and studied top-k trade-offs. Built an interactive interface for graph exploration, citations, retrieval metrics and cost–quality comparisons.

### [Wind Power Generation Forecasting](https://github.com/SenX1/Train_Twins-wind-prediction)

Built an ensemble of 11 CatBoost models with Ridge stacking for a 90.09 MW wind farm. Features captured air density, wind shear, lagged observations and rolling statistics; validation used TimeSeriesSplit with a temporal gap.

- Q1 2026 leaderboard: **7.987% normalized MAE**.
- Separate forecasting period: **2nd on the private leaderboard**, approximately 2.7 MW MAE.

### National Technological Olympiad 2024 — Geospatial Data Analysis

1st place, team CGM. Worked with Sentinel-2 imagery, QGIS, coordinate system reconstruction, FABDEM terrain features and NDVI time series for crop analysis and yield forecasting.

## Tools

- **Machine learning:** Python, CatBoost, scikit-learn, Ridge, Optuna, SHAP, feature engineering, model validation, probability calibration.
- **Data:** pandas, NumPy, Polars, SQL, PostgreSQL.
- **ML engineering:** MLflow, FastAPI, Pydantic, Docker Compose, RustFS (S3), RabbitMQ, FastStream, OpenTelemetry, Grafana, Git, GitHub Actions, pytest, Ruff, uv.
- **Retrieval and NLP:** Sentence Transformers, Qdrant, BM25, RRF, spaCy, NetworkX, RAG evaluation.
- **Geospatial:** GeoPandas, QGIS, Rasterio, CRS.

## Contact

[Telegram](https://t.me/quitepeaky) · [LinkedIn](https://www.linkedin.com/in/senx) · [Email](mailto:arseniyjvagin@gmail.com)
