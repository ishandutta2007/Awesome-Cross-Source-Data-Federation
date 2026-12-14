![Awesome Cross-Source Data Federation Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Focus-Zero--ETL%20%7C%20Federated%20SQL-0ea5e9?style=flat-square" alt="Zero-ETL & Federated SQL" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌐 Awesome Cross-Source Data Federation

## 🚀 Top Cross-Source Data Federation Ecosystem (SaaS & Open-Source)

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Distributed Federated SQL Query Engines, Logical Data Warehouses, Data Virtualization, GraphQL Supergraphs & Zero-ETL Cross-Database Joins*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Cross-Source Data Federation**. These tools allow data engineers, architects, and analysts to query, join, and govern live data across heterogeneous relational databases (PostgreSQL, MySQL, Oracle, SQL Server), NoSQL stores (MongoDB, Elasticsearch, Cassandra), cloud object lakes (S3, Apache Iceberg, Delta Lake), and REST/GraphQL APIs in place—without building brittle ETL pipelines or duplicating data.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **Data Virtualization & Cross-Source Data Federation** market is valued at approximately **$7.37B–$8.10B in 2026** (growing at **~17.8%–20%+ CAGR**), fueled by enterprise AI/agentic workloads, strict data-sovereignty regulations, and the shift away from costly ETL duplication. Rather than being winner-take-all, the sector is **moderately-to-highly fragmented** across three distinct tiers: enterprise data virtualization stalwarts (Denodo, TIBCO), specialized lakehouse & federated SQL engines (Starburst, Dremio, Trino, DuckDB), and cloud hyperscalers (Google BigQuery Omni, Snowflake).

---

## ☁️ SaaS / Hosted Platforms

| Product | Description | Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google BigQuery Omni](https://google.com)** | Multi-cloud analytics engine running BigQuery compute directly inside AWS and Azure regions to query S3 and ADLS data without cross-cloud egress movement. | Capacity pricing (BigQuery Editions / slot-hours) + cloud egress; standard BigQuery on-demand starts at $6.25/TiB. | Forever free tier (standard BigQuery): 1 TiB query processing/month and 10 GiB active logical storage/month (Omni requires paid capacity). | ~$3.0T–$3.6T market cap (~$471B TTM revenue, Alphabet) |
| **[Snowflake (External Tables, Iceberg & Omni-Channel Connectors)](https://snowflake.com)** | Cloud data platform supporting federated querying over external Apache Iceberg tables, cloud object stores, and cross-cloud data shares from a unified SQL engine. | Standard tier starts at ~$2.00/credit (on-demand) + ~$23/TB/month storage; Enterprise ~$3.00/credit. | 30-day free trial with $400 in free compute credits (whichever comes first). | ~$95B–$100B market cap (~$4.7B annual revenue) |
| **[MongoDB Atlas Data Federation](https://mongodb.com)** | Cloud service allowing developers to query and join live MongoDB Atlas clusters alongside AWS S3, Azure Blob, and HTTP data stores using standard MQL and SQL. | $5.00 per TB of processed data (10 MB minimum/query) + data transfer fees; Atlas Flex starts at ~$8–$30/month. | Forever free tier (Atlas M0): $0 for 512 MB storage on shared RAM/vCPUs (Data Federation is usage-billed). | ~$20B–$21B market cap |
| **[TIBCO Data Virtualization](https://tibco.com)** | Enterprise data virtualization software federating multiple data sources into virtualized views with intelligent query optimization, caching, and role-based security. | Enterprise custom quote based on CPU cores/container nodes and deployment environment. | 30-day enterprise evaluation/PoC license via sales with trial SSL certificates and non-production resource caps. | Multi-billion dollar private conglomerate (Cloud Software Group) |
| **[Starburst Galaxy](https://starburst.io)** | Fully managed, cloud-native distributed SQL query engine powered by Trino enabling high-speed federated queries across S3, Iceberg, Snowflake, PostgreSQL, MongoDB, and Kafka. | Pro tier starts at $0.50/compute credit; Enterprise $0.75/credit; Mission-Critical $1.00/credit. | 30-day free trial with $500 in compute credits, then downgrades to a forever free tier limited to 3 clusters. | ~$3.35B–$3.4B valuation ($100M+ ARR) |
| **[Dremio Cloud](https://dremio.com)** | Unified lakehouse and data federation platform featuring Apache Arrow acceleration, Reflections caching, and live federated joins across relational databases and object stores. | Pay-as-you-go starts at $0.20 per DCU-hour + ~$23/TB/month managed storage. | 30-day free trial with $400 in credits; Standard/free tier capped at ~10 users, ~200 tables, ~1,000 views, and small engines. | $1B+ valuation (Unicorn) |
| **[Hasura Data Delivery Network (DDN)](https://hasura.io)** | Managed distributed GraphQL and semantic data federation platform uniting disparate databases, microservices, and domain subgraphs into a low-latency unified API. | Base tier starts at ~$5 per active model/month; Private DDN add-on ~$1,000/AZ/month. | Forever free tier for solo developers: unlimited models at unlimited scale for 1 developer with basic observability. | ~$1B valuation ($40M+ ARR) |
| **[CData Connect Cloud](https://cdata.com)** | Managed cloud data connectivity and virtualization hub exposing 250+ enterprise SaaS, ERP, CRM, and database sources via standardized SQL, OData, and GraphQL endpoints. | Paid starter/professional tiers begin at ~$79–$119+/month (billed annually). | 15-day free trial with full Pro features; post-trial free tier limited to 1 user, 3 data sources, 50 queries/month, and 5,000 records/query. | $800M valuation (~$100M revenue) |
| **[Denodo Platform (Denodo Cloud)](https://denodo.com)** | Enterprise logical data management and data virtualization suite abstracting disparate databases, cloud warehouses, SaaS APIs, and mainframes into a single governed semantic layer. | Hourly Pay-As-You-Go via AWS/Azure/GCP marketplaces based on instance size; annual enterprise plans custom-quoted. | 30-day free trial for Professional edition on cloud marketplaces (single-server instance; auto-converts to PAYG after 30 days). | ~$160M–$290M est. ARR ($330M–$410M+ funding) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub stars (descending):

- **[DuckDB](https://github.com/duckdb/duckdb)** [![GitHub stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  Fast in-process analytical SQL database capable of zero-ETL cross-source joins directly across local/remote Parquet, Iceberg, PostgreSQL, MySQL, SQLite, and S3 files in a single query.

- **[MindsDB](https://github.com/mindsdb/mindsdb)** [![GitHub stars](https://img.shields.io/github/stars/mindsdb/mindsdb?style=social&color=white)](https://github.com/mindsdb/mindsdb/stargazers)  
  Open-source federated AI query engine connecting hundreds of databases, data warehouses, and SaaS apps into a unified SQL interface with embedded ML/LLM inference.

- **[Hasura GraphQL Engine](https://github.com/hasura/graphql-engine)** [![GitHub stars](https://img.shields.io/github/stars/hasura/graphql-engine?style=social&color=white)](https://github.com/hasura/graphql-engine/stargazers)  
  Blazing-fast, instant GraphQL & REST API engine that federates PostgreSQL, SQL Server, BigQuery, and remote schemas with declarative role-based access control.

- **[PostgreSQL Foreign Data Wrappers (FDW Ecosystem)](https://github.com/postgres/postgres)** [![GitHub stars](https://img.shields.io/github/stars/postgres/postgres?style=social&color=white)](https://github.com/postgres/postgres/stargazers)  
  Native SQL/MED federation layer inside PostgreSQL (`postgres_fdw`, `mysql_fdw`, `mongo_fdw`, `multicorn`) enabling live cross-database joins and materialized views.

- **[Cube (Cube Core)](https://github.com/cube-js/cube)** [![GitHub stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
  Open-source semantic layer and universal API gateway sitting atop cloud data warehouses and federated SQL engines to deliver governed SQL, REST, and GraphQL metrics.

- **[Presto (PrestoDB)](https://github.com/prestodb/presto)** [![GitHub stars](https://img.shields.io/github/stars/prestodb/presto?style=social&color=white)](https://github.com/prestodb/presto/stargazers)  
  High-performance open-source distributed SQL query engine originally created at Meta for interactive federated analytics across data lakes, relational stores, and NoSQL backends.

- **[Trino](https://github.com/trinodb/trino)** [![GitHub stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  The industry-standard distributed SQL query engine built from the ground up to federate and join massive datasets across 40+ connectors (Iceberg, Hive, Postgres, MySQL, MongoDB, Kafka, S3) without moving data.

- **[Apache DataFusion](https://github.com/apache/datafusion)** [![GitHub stars](https://img.shields.io/github/stars/apache/datafusion?style=social&color=white)](https://github.com/apache/datafusion/stargazers)  
  Extensible query execution framework written in Rust using Apache Arrow, widely used as the core engine for building custom federated SQL and cross-source query planners.

- **[Steampipe](https://github.com/turbot/steampipe)** [![GitHub stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers)  
  Zero-ETL open-source SQL query engine built on PostgreSQL Foreign Data Wrappers that lets you query 140+ cloud APIs, SaaS tools, GitHub, Kubernetes, and Terraform state using standard SQL.

- **[Apache Calcite](https://github.com/apache/calcite)** [![GitHub stars](https://img.shields.io/github/stars/apache/calcite?style=social&color=white)](https://github.com/apache/calcite/stargazers)  
  Dynamic data management and cost-based query optimization framework powering cross-source SQL parsing, federation pushdown, and planning across dozens of data systems.

- **[GraphQL Mesh](https://github.com/ardatan/graphql-mesh)** [![GitHub stars](https://img.shields.io/github/stars/ardatan/graphql-mesh?style=social&color=white)](https://github.com/ardatan/graphql-mesh/stargazers)  
  Versatile open-source API and data federation gateway transforming OpenAPI/Swagger, gRPC, SOAP, PostgreSQL, MongoDB, and OData sources into a single unified GraphQL supergraph.

- **[Spice.ai (Spice OSS)](https://github.com/spiceai/spiceai)** [![GitHub stars](https://img.shields.io/github/stars/spiceai/spiceai?style=social&color=white)](https://github.com/spiceai/spiceai/stargazers)  
  Portable SQL query and AI-ready data federation runtime built on Apache DataFusion, DuckDB, and Arrow Flight to materialize and join datasets across clouds and databases.

- **[chDB](https://github.com/chdb-io/chdb)** [![GitHub stars](https://img.shields.io/github/stars/chdb-io/chdb?style=social&color=white)](https://github.com/chdb-io/chdb/stargazers)  
  In-process ClickHouse SQL engine powered by Python/Go/Rust bindings enabling instant federated queries across Parquet, Arrow, S3, MySQL, and PostgreSQL sources.

- **[Apache Drill](https://github.com/apache/drill)** [![GitHub stars](https://img.shields.io/github/stars/apache/drill?style=social&color=white)](https://github.com/apache/drill/stargazers)  
  Schema-free SQL query engine for Hadoop, NoSQL (MongoDB, HBase), and cloud storage (S3, Azure Blob), supporting self-describing data and cross-source joins.

- **[Dremio OSS](https://github.com/dremio/dremio-oss)** [![GitHub stars](https://img.shields.io/github/stars/dremio/dremio-oss?style=social&color=white)](https://github.com/dremio/dremio-oss/stargazers)  
  Open-source edition of Dremio's lakehouse and data federation platform featuring Apache Arrow acceleration and federated SQL across object stores and relational databases.

- **[WunderGraph Cosmo](https://github.com/wundergraph/cosmo)** [![GitHub stars](https://img.shields.io/github/stars/wundergraph/cosmo?style=social&color=white)](https://github.com/wundergraph/cosmo/stargazers)  
  Full-lifecycle open-source GraphQL Federation and API management platform featuring a high-speed Go router, schema registry, and distributed tracing across microservices and data sources.

- **[GlareDB](https://github.com/GlareDB/glaredb)** [![GitHub stars](https://img.shields.io/github/stars/GlareDB/glaredb?style=social&color=white)](https://github.com/GlareDB/glaredb/stargazers)  
  Fast, Rust-based SQL database engineered specifically for querying and joining operational databases (Postgres, MySQL, MongoDB) alongside data warehouses (Snowflake, BigQuery) and Parquet files.

- **[Apollo Router & Federation](https://github.com/apollographql/router)** [![GitHub stars](https://img.shields.io/github/stars/apollographql/router?style=social&color=white)](https://github.com/apollographql/router/stargazers)  
  High-throughput Rust-based GraphQL Federation gateway unifying distributed domain subgraphs and underlying data sources into a single declarative supergraph.

- **[Teiid (Red Hat / JBoss)](https://github.com/teiid/teiid)** [![GitHub stars](https://img.shields.io/github/stars/teiid/teiid?style=social&color=white)](https://github.com/teiid/teiid/stargazers)  
  Mature open-source data virtualization system allowing applications to access data from multiple heterogeneous relational, NoSQL, and flat-file stores through unified JDBC/ODBC/OData views.

### 🧩 Additional Strong Open-Source Ecosystem Tools

- **[Apache Arrow & Arrow Flight SQL](https://github.com/apache/arrow)** for standardized zero-copy in-memory columnar interchange across federated query engines.
- **[Apache Iceberg](https://github.com/apache/iceberg)** and **[Apache Polaris](https://github.com/apache/polaris)** for vendor-neutral open table federation across multiple compute engines.
- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** and **[DataHub](https://github.com/datahub-project/datahub)** for cataloging federated schemas, cross-source column lineage, and data governance.
- **[Apache Superset](https://github.com/apache/superset)** and **[Metabase](https://github.com/metabase/metabase)** for visualizing cross-source federated queries directly from Trino, DuckDB, and Presto.
- Many community **PostgreSQL FDW + DuckDB (`pg_duckdb`)** extensions accelerating analytical federation inside transactional Postgres instances.

**🏗️ Frameworks for building custom systems**: Combine **Trino** or **DuckDB** (distributed/in-process SQL federation), **GraphQL Mesh / WunderGraph Cosmo** (unified API supergraph), **Cube** (semantic metrics layer), and **OpenMetadata** (cross-source catalog & lineage) for a sovereign Cross-Source Data Federation stack.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cross-Source-Data-Federation&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cross-Source-Data-Federation&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Cross-Source Data Federation**! 🙌  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your data engineering & architecture peers
- ☕ **Buying me a coffee** via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

This list is curated for informational purposes. Features, pricing, and project statuses evolve rapidly—always verify details on the official vendor or project websites.
