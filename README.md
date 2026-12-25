![Awesome In-Database AI SQL Functions](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🧠 Awesome-In-Database-AI-SQL-Functions

## 🚀 Top In-Database AI SQL Functions Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on SQL-Native LLM Inference (`ai_query`), In-Database Embeddings & Vector Search, Automated RAG Pipelines & Predictive ML Inside SQL Engines*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **In-Database AI SQL Functions**. These systems bring large language models, text/image embeddings, sentiment/classification pipelines, semantic search, and classical ML inference directly inside the database engine—allowing engineers and analysts to invoke AI models, generate vector embeddings, and run automated RAG workflows using standard `SELECT` queries, UDFs, and triggers without moving data across external ETL pipelines.



**Examples** include Databricks AI Functions, Snowflake Cortex, Google BigQuery ML, MotherDuck, MindsDB Cloud, Redpanda (AI Transforms), Confluent (Flink AI), Neon, Supabase AI, and PostgresML (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for PostgreSQL AI & vector extensions (`PostgresML`, `pgai`, `pgvector`, `pgvectorscale`, `pg_vectorizer`), SQL-native AI & federated ML engines (`MindsDB`, `Superduper`, `EvaDB`, `DuckDB AI/VSS`, `ClickHouse AI UDFs`), and in-database text-to-SQL / semantic SQL toolkits (`Vanna`, `Wren AI`) — ideal for data engineers, database architects, AI platform builders, and open-source contributors.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global in-database AI and AI-native analytics market is estimated at **$15B–$25B+** in 2026 and growing rapidly as enterprises move LLM inference and vector search directly into existing data warehouses and operational databases. The sector is **moderately concentrated** at the top—dominated by hyperscalers and cloud data platforms (Google BigQuery, Databricks, Snowflake)—while remaining **highly fragmented** across specialized open-source extensions, serverless Postgres providers, and streaming AI engines.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google BigQuery ML (BQML)](https://google.com)** | Cloud data warehouse SQL extensions (`ML.GENERATE_TEXT`, `ML.GENERATE_EMBEDDING`, `ML.PREDICT`) invoking Vertex AI Gemini models and training ML models directly in SQL. | **$6.25 / TiB** scanned (on-demand US regions) | **Free forever:** 1 TiB/month query processing + 10 GB/month active storage | **~$3.5T–$3.6T** market cap (~$402.8B annual revenue, Alphabet) |
| **[Databricks AI Functions (`ai_query`, `ai_summarize`, `ai_extract`)](https://databricks.com)** | Built-in SQL functions running batch and real-time LLM inference, classification, translation, and entity extraction directly on Lakehouse tables via Unity Catalog endpoints. | **$0.15 / DBU** (Jobs Compute) / **$0.22 / DBU** (SQL) + cloud VM/storage | **14-day free trial** with ~$400 in DBU credits (cloud infra billed separately) | **$236B** valuation ($8B+ annual revenue run-rate) |
| **[Snowflake Cortex AI SQL](https://snowflake.com)** | Serverless SQL functions (`COMPLETE`, `EMBED_TEXT`, `SENTIMENT`, `TRANSLATE`, `EXTRACT_ANSWER`) executing managed frontier LLMs and embedding models securely inside Snowflake. | **$2.00 / credit** (Standard Edition, AWS US East) + ~$23/TB/mo storage | **30-day free trial** with **$400** in free usage credits | **~$104B–$105B** market cap (~$4.68B annual revenue) |
| **[Confluent Cloud (Apache Flink AI Model Inference)](https://confluent.io)** | Cloud streaming platform enabling real-time `ML_PREDICT` SQL calls against OpenAI, Bedrock, and Vertex AI directly inside continuous Flink SQL streams. | **$0/mo** Basic (scales to zero); **$385+/mo** Standard (via eCKUs) | **30-day free trial** with **$400** in free credits | **~$11B** market cap (pre-IBM acquisition; ~$1.16B annual revenue) |
| **[Supabase AI (`pgvector` & Automatic Embeddings)](https://supabase.com)** | Open-source Firebase alternative offering managed Postgres vector search, Edge Function embedding triggers, and hybrid semantic/keyword SQL search. | **$25 / month** (Pro Plan, includes $10 compute credit, 8 GB DB, 100K MAUs) | **Free forever:** 2 active projects, 500 MB DB, 50K MAUs, 1 GB storage, 5 GB egress, 500K Edge Function invocations/mo (pauses after 1 week inactivity) | **$10.5B** valuation ($1.19B total funding) |
| **[Redpanda (Data Transforms & AI Pipelines)](https://redpanda.com)** | Kafka-compatible streaming data platform executing Wasm and AI enrichment functions directly on streaming topics with Iceberg lakehouse integration. | **Pay-as-you-go Serverless** (no base cluster fee); Dedicated / BYOC for production | **30-day free trial** with **$100** in cloud credits (no card required); Community Edition free up to 50 CPU cores | **$1B** valuation ($266M total funding; ~$10M–$30M est. ARR) |
| **[Neon (Serverless Postgres + `pgvector` / `pgai`)](https://neon.tech)** | Serverless PostgreSQL platform providing instant branching, HNSW vector indexing, and automated embedding workflows for AI-native applications. | **~$0.106 / CU-hour** compute + **$0.35 / GB-month** storage (Launch plan) | **Free forever:** 100 projects, 100 CU-hours/project, 1 GB storage/project, 10 branches/project (scales to zero after 5 min) | **~$1B** (acquired by Databricks for ~$1B; $130M–$140M+ prior funding) |
| **[MotherDuck (`prompt()` & DuckDB AI)](https://motherduck.com)** | Serverless cloud DuckDB platform offering native SQL `prompt()` functions, embedding generation, and hybrid local/cloud AI analytics over Parquet and relational tables. | **$250 / month** (Business Plan) + **$0.60/hr** (Pulse compute) & **$0.04/GB-mo** storage | **Free forever (Lite):** 3 internal users, 2 service accounts, 10 GB storage, 10 hours/month Pulse compute | **$400M** valuation ($100M–$133M total funding; ~$10M–$13M est. ARR) |
| **[MindsDB Cloud](https://mindsdb.com)** | Managed AI data federation platform unifying 200+ databases and SaaS apps into virtual SQL tables (`CREATE MODEL`, `CREATE KNOWLEDGE_BASE`) for real-time LLM and ML queries. | **$7.50 / month** (Plus Plan; Pro starts at **$25 / month**) | **Free forever:** Limited to MindsHub Agents chat UI only (API & custom model executions require paid tier/credits) | **~$160M** valuation ($53.7M total funding) |
| **[PostgresML Cloud](https://postgresml.org)** | Managed GPU-accelerated PostgreSQL cloud executing Hugging Face LLMs, embeddings, and XGBoost/LightGBM models directly inside SQL queries with zero network hop. | **Usage-based** serverless/dedicated GPU & CPU compute (beyond free tier) | **Free forever** Serverless tier with GPU access for prototyping + **$100** signup trial credits | **$4.7M** seed funding (Hyperparam Inc.; valuation undisclosed) |



## 🛠️ Open-Source GitHub Projects

Sorted by GitHub_Stars (descending):

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  MIT-licensed in-process analytical SQL database supporting vector similarity search (`vss`), `prompt()` AI extensions, and local/cloud LLM & embedding workflows over Parquet and relational tables.

- **[MindsDB (`mindsdb/mindsdb`)](https://github.com/mindsdb/mindsdb)** [![GitHub_Stars](https://img.shields.io/github/stars/mindsdb/mindsdb?style=social&color=white)](https://github.com/mindsdb/mindsdb/stargazers)  
  ELv2 / open-source AI layer for databases allowing developers to connect OpenAI, Ollama, Hugging Face, and LangChain models as virtual SQL tables and automated AI agents.

- **[pgvector (`pgvector/pgvector`)](https://github.com/pgvector/pgvector)** [![GitHub_Stars](https://img.shields.io/github/stars/pgvector/pgvector?style=social&color=white)](https://github.com/pgvector/pgvector/stargazers)  
  PostgreSQL-licensed open-source vector similarity search extension adding `vector`, `halfvec`, and `sparsevec` types with HNSW and IVFFlat indexes for SQL nearest-neighbor queries.

- **[Vanna (`vanna-ai/vanna`)](https://github.com/vanna-ai/vanna)** [![GitHub_Stars](https://img.shields.io/github/stars/vanna-ai/vanna?style=social&color=white)](https://github.com/vanna-ai/vanna/stargazers)  
  MIT-licensed RAG-based Text-to-SQL framework that trains on your schema/documentation and generates accurate SQL queries across Snowflake, BigQuery, Postgres, and DuckDB.

- **[Wren AI (`Canner/WrenAI`)](https://github.com/Canner/WrenAI)** [![GitHub_Stars](https://img.shields.io/github/stars/Canner/WrenAI?style=social&color=white)](https://github.com/Canner/WrenAI/stargazers)  
  AGPL-3.0 open-source GenBI and semantic SQL agent that connects to databases and data warehouses to turn natural language into governed SQL, charts, and insights.

- **[PostgresML (`postgresml/postgresml`)](https://github.com/postgresml/postgresml)** [![GitHub_Stars](https://img.shields.io/github/stars/postgresml/postgresml?style=social&color=white)](https://github.com/postgresml/postgresml/stargazers)  
  MIT-licensed PostgreSQL extension embedding Hugging Face transformers, LLMs, text-to-SQL, embeddings (`pgml.embed`), and tabular ML (`pgml.train`) directly inside Postgres C/Rust memory space.

- **[Timescale pgai (`timescale/pgai`)](https://github.com/timescale/pgai)** [![GitHub_Stars](https://img.shields.io/github/stars/timescale/pgai?style=social&color=white)](https://github.com/timescale/pgai/stargazers)  
  PostgreSQL-licensed extension bringing AI workflows into Postgres with SQL functions (`ai.ollama_generate`, `ai.openai_chat_complete`, `ai.vectorizer`) to auto-sync table changes into vector embeddings.

- **[Superduper (`superduper-io/superduper`)](https://github.com/superduper-io/superduper)** [![GitHub_Stars](https://img.shields.io/github/stars/superduper-io/superduper?style=social&color=white)](https://github.com/superduper-io/superduper/stargazers)  
  Apache-2.0 open-source Python framework integrating AI models, vector search, and incremental inference pipelines directly on top of PostgreSQL, MongoDB, Snowflake, and DuckDB.

- **[pgvectorscale (`timescale/pgvectorscale`)](https://github.com/timescale/pgvectorscale)** [![GitHub_Stars](https://img.shields.io/github/stars/timescale/pgvectorscale?style=social&color=white)](https://github.com/timescale/pgvectorscale/stargazers)  
  PostgreSQL-licensed Rust extension built on `pgvector` introducing StreamingDiskANN indexing and Statistical Binary Quantization (SBQ) for high-scale, low-latency SQL vector search.

- **[EvaDB (`georgia-tech-db/evadb`)](https://github.com/georgia-tech-db/evadb)** [![GitHub_Stars](https://img.shields.io/github/stars/georgia-tech-db/evadb?style=social&color=white)](https://github.com/georgia-tech-db/evadb/stargazers)  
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

- **[PostgreSQL Python/HTTP UDFs (`pramsey/pgsql-http`)](https://github.com/pramsey/pgsql-http)** for calling any OpenAI-compatible or local vLLM/Ollama REST inference endpoint directly inside native Postgres SQL queries.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-In-Database-AI-SQL-Functions&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-In-Database-AI-SQL-Functions&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome-In-Database-AI-SQL-Functions**! 🙏  
If you found this list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new projects or updates
- 📢 **Sharing** it with your team and community
- ☕ **Buying me a coffee** via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)
