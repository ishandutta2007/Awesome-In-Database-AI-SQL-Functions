# Awesome-In-Database-AI-SQL-Functions

# Top In-Database AI SQL Functions Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on SQL-Native LLM Inference (`ai_query`), In-Database Embeddings & Vector Search, Automated RAG Pipelines & Predictive ML Inside SQL Engines*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **In-Database AI SQL Functions**. These systems bring large language models, text/image embeddings, sentiment/classification pipelines, semantic search, and classical ML inference directly inside the database engine—allowing engineers and analysts to invoke AI models, generate vector embeddings, and run automated RAG workflows using standard `SELECT` queries, UDFs, and triggers without moving data across external ETL pipelines.

**Examples** include Databricks AI Functions, Snowflake Cortex, Google BigQuery ML, MotherDuck, MindsDB Cloud, Redpanda (AI Transforms), Confluent (Flink AI), Neon, Supabase AI, and PostgresML (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for PostgreSQL AI & vector extensions (`PostgresML`, `pgai`, `pgvector`, `pgvectorscale`, `pg_vectorizer`), SQL-native AI & federated ML engines (`MindsDB`, `Superduper`, `EvaDB`, `DuckDB AI/VSS`, `ClickHouse AI UDFs`), and in-database text-to-SQL / semantic SQL toolkits (`Vanna`, `Wren AI`) — ideal for data engineers, database architects, AI platform builders, and open-source contributors.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks AI Functions (`ai_query`, `ai_summarize`, `ai_extract`)](https://databricks.com)**  
  Built-in SQL functions running batch and real-time LLM inference, classification, translation, and entity extraction directly on Lakehouse tables via Unity Catalog endpoints.

- **[Snowflake Cortex AI SQL](https://snowflake.com)**  
  Serverless SQL functions (`COMPLETE`, `EMBED_TEXT`, `SENTIMENT`, `TRANSLATE`, `EXTRACT_ANSWER`) executing managed frontier LLMs and embedding models securely inside Snowflake.

- **[Google BigQuery ML (BQML)](https://google.com)**  
  Cloud data warehouse SQL extensions (`ML.GENERATE_TEXT`, `ML.GENERATE_EMBEDDING`, `ML.PREDICT`) invoking Vertex AI Gemini models and training ML models directly in SQL.

- **[MotherDuck (`prompt()` & DuckDB AI)](https://motherduck.com)**  
  Serverless cloud DuckDB platform offering native SQL `prompt()` functions, embedding generation, and hybrid local/cloud AI analytics over Parquet and relational tables.

- **[MindsDB Cloud](https://mindsdb.com)**  
  Managed AI data federation platform unifying 200+ databases and SaaS apps into virtual SQL tables (`CREATE MODEL`, `CREATE KNOWLEDGE_BASE`) for real-time LLM and ML queries.

- **[Redpanda (Data Transforms & AI Pipelines)](https://redpanda.com)**  
  Kafka-compatible streaming data platform executing Wasm and AI enrichment functions directly on streaming topics with Iceberg lakehouse integration.

- **[Confluent Cloud (Apache Flink AI Model Inference)](https://confluent.io)**  
  Cloud streaming platform enabling real-time `ML_PREDICT` SQL calls against OpenAI, Bedrock, and Vertex AI directly inside continuous Flink SQL streams.

- **[Neon (Serverless Postgres + `pgvector` / `pgai`)](https://neon.tech)**  
  Serverless PostgreSQL platform providing instant branching, HNSW vector indexing, and automated embedding workflows for AI-native applications.

- **[Supabase AI (`pgvector` & Automatic Embeddings)](https://supabase.com)**  
  Open-source Firebase alternative offering managed Postgres vector search, Edge Function embedding triggers, and hybrid semantic/keyword SQL search.

- **[PostgresML Cloud](https://postgresml.org)**  
  Managed GPU-accelerated PostgreSQL cloud executing Hugging Face LLMs, embeddings, and XGBoost/LightGBM models directly inside SQL queries with zero network hop.

## Open-Source GitHub Projects

- **[PostgresML (`postgresml/postgresml`)](https://github.com)**  
  MIT-licensed PostgreSQL extension embedding Hugging Face transformers, LLMs, text-to-SQL, embeddings (`pgml.embed`), and tabular ML (`pgml.train`) directly inside Postgres C/Rust memory space.

- **[Timescale pgai (`timescale/pgai`)](https://github.com)**  
  PostgreSQL-licensed extension bringing AI workflows into Postgres with SQL functions (`ai.ollama_generate`, `ai.openai_chat_complete`, `ai.vectorizer`) to auto-sync table changes into vector embeddings.

- **[pgvector (`pgvector/pgvector`)](https://github.com)**  
  PostgreSQL-licensed open-source vector similarity search extension adding `vector`, `halfvec`, and `sparsevec` types with HNSW and IVFFlat indexes for SQL nearest-neighbor queries.

- **[pgvectorscale (`timescale/pgvectorscale`)](https://github.com)**  
  PostgreSQL-licensed Rust extension built on `pgvector` introducing StreamingDiskANN indexing and Statistical Binary Quantization (SBQ) for high-scale, low-latency SQL vector search.

- **[MindsDB (`mindsdb/mindsdb`)](https://github.com)**  
  ELv2 / open-source AI layer for databases allowing developers to connect OpenAI, Ollama, Hugging Face, and LangChain models as virtual SQL tables and automated AI agents.

- **[Superduper (`superduper-io/superduper`)](https://github.com)**  
  Apache-2.0 open-source Python framework integrating AI models, vector search, and incremental inference pipelines directly on top of PostgreSQL, MongoDB, Snowflake, and DuckDB.

- **[EvaDB (`georgia-tech-db/evadb`)](https://github.com)**  
  Apache-2.0 open-source AI-relational database system enabling SQL queries over unstructured videos, PDFs, images, and text using user-defined deep learning and LLM functions.

- **[DuckDB VSS & Prompt Extensions (`duckdb/duckdb-vss`)](https://github.com)**  
  MIT-licensed DuckDB vector similarity search extension (HNSW) paired with community HTTP/Ollama UDFs for running local in-process RAG and embedding SQL over Parquet files.

- **[ClickHouse AI & Executable UDFs (`ClickHouse/ClickHouse`)](https://github.com)**  
  Apache-2.0 columnar OLAP database supporting SQL vector similarity functions (`cosineDistance`), HNSW indexes, and executable Python/HTTP UDFs for high-throughput batch LLM enrichment.

- **[Apache Doris & StarRocks Vector/AI Functions (`apache/doris`)](https://github.com)**  
  Apache-2.0 real-time MPP analytical databases supporting SQL vector distance scoring, inverted full-text search, and remote LLM/ML inference UDFs over lakehouse tables.

- **[Vanna (`vanna-ai/vanna`)](https://github.com)**  
  MIT-licensed open-source RAG-based Text-to-SQL Python framework training on database DDL schemas and documentation to translate natural language into accurate SQL queries.

- **[Wren AI (`Canner/WrenAI`)](https://github.com)**  
  AGPL-3.0 open-source GenBI semantic engine and Text-to-SQL agent connecting natural-language business questions directly to PostgreSQL, DuckDB, ClickHouse, BigQuery, and MySQL.

- **[Lantern (`lanterndata/lantern`)](https://github.com)**  
  Apache-2.0 PostgreSQL vector database extension offering HNSW indexing, external index creation, and SQL embedding generation functions for semantic search.

- **[pg_embedding (`neondatabase/pg_embedding`)](https://github.com)**  
  MIT-licensed open-source extension by Neon implementing Hierarchical Navigable Small World (HNSW) graph search in PostgreSQL for fast SQL vector retrieval.

- **[SQLite-vec (`asg017/sqlite-vec`)](https://github.com)**  
  MIT / Apache-2.0 ultra-lightweight, dependency-free C extension bringing fast vector search and hybrid SQL queries directly into embedded SQLite databases and edge apps.

- **[LanceDB (`lancedb/lancedb`)](https://github.com)**  
  Apache-2.0 open-source multimodal lakehouse and vector database supporting zero-copy Apache Arrow, DuckDB/DataFusion SQL integration, and automatic embedding functions.

- **[Apache Flink ML & Table API (`apache/flink-ml`)](https://github.com)**  
  Apache-2.0 streaming machine learning library enabling real-time feature engineering and online model inference directly inside continuous Flink SQL queries.

### Additional Strong Open-Source Options

- **[ParadeDB (`paradedb/paradedb`)](https://github.com)** for an AGPL-3.0 PostgreSQL distribution combining `pgvector` semantic search with Tantivy BM25 full-text search for hybrid RAG SQL queries.
- **[Chroma (`chroma-core/chroma`)](https://github.com)** and **[Qdrant (`qdrant/qdrant`)](https://github.com)** for Apache-2.0 vector search engines often paired with PostgreSQL/DuckDB foreign data wrappers (FDWs) for SQL-driven RAG.
- **[Ollama (`ollama/ollama`)](https://github.com)** for running local open-weight LLMs and embedding models (`nomic-embed-text`, `bge-m3`, `Llama`, `Qwen`) invoked directly by `pgai`, MindsDB, and DuckDB SQL UDFs.
- **[DB-GPT (`eosphoros-ai/DB-GPT`)](https://github.com)** for an Apache-2.0 open-source AI-native data app framework providing Text-to-SQL, AWEL data workflows, and multi-database RAG.
- **[PostgreSQL Python/HTTP UDFs (`pramsey/pgsql-http`)](https://github.com)** for calling any OpenAI-compatible or local vLLM/Ollama REST inference endpoint directly inside native Postgres SQL queries.
