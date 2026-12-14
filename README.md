# Awesome-Cross-Source-Data-Federation

## Top Cross-Source Data Federation Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Distributed Federated SQL Query Engines, Logical Data Warehouses, Data Virtualization, GraphQL Supergraphs & Zero-ETL Cross-Database Joins*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Cross-Source Data Federation**. These tools allow engineers and analysts to query, join, and govern live data across heterogeneous relational databases (PostgreSQL, MySQL, Oracle, SQL Server), NoSQL stores (MongoDB, Elasticsearch, Cassandra), cloud object lakes (S3, Iceberg, Delta), and REST/GraphQL APIs in place—without building brittle ETL pipelines or duplicating data.



**Examples** include MongoDB Atlas Data Federation, Starburst Galaxy, Dremio, Denodo, Trino, Google BigQuery Omni, Snowflake, CData Connect Cloud, Hasura, and GraphQL Mesh (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for distributed federated SQL (`Trino`, `Presto`, `Apache Drill`, `Dremio OSS`), in-process multi-source SQL federation (`DuckDB`, `DataFusion`, `GlareDB`), GraphQL & API data federation (`Hasura`, `GraphQL Mesh`, `WunderGraph Cosmo`, `Apollo Federation`), and PostgreSQL Foreign Data Wrappers (`Postgres FDW`, `Steampipe`) — ideal for data architects, platform engineers, and backend developers building zero-ETL data fabrics.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[Trino](https://github.com)**  

  The industry-standard distributed SQL query engine built from the ground up to federate and join massive datasets across 40+ connectors (Iceberg, Hive, Postgres, MySQL, MongoDB, Kafka, S3) without moving data.



- **[Presto (PrestoDB)](https://github.com)**  

  High-performance open-source distributed SQL query engine originally created at Meta for interactive federated analytics across data lakes, relational stores, and NoSQL backends.



- **[DuckDB](https://github.com)**  

  Fast in-process analytical SQL database capable of zero-ETL cross-source joins directly across local/remote Parquet, Iceberg, PostgreSQL, MySQL, SQLite, and S3 files in a single query.



- **[Dremio OSS (Community Edition)](https://github.com)**  

  Open-source Apache Arrow-powered SQL lakehouse engine enabling federated cross-source queries, semantic virtual datasets, and high-speed columnar execution.



- **[Apache Drill](https://github.com)**  

  Schema-free distributed SQL query engine supporting on-the-fly joins across complex nested JSON, Parquet, MongoDB, HBase, Kafka, and cloud object storage without upfront schema definitions.



- **[Hasura GraphQL Engine](https://github.com)**  

  Instant, high-performance GraphQL API and data federation engine connecting PostgreSQL, SQL Server, BigQuery, Snowflake, and remote REST/GraphQL schemas with row-level permissions.



- **[GraphQL Mesh (The Guild)](https://github.com)**  

  Versatile open-source API and data federation gateway transforming OpenAPI/Swagger, gRPC, SOAP, PostgreSQL, MongoDB, and OData sources into a single unified GraphQL supergraph.



- **[WunderGraph Cosmo](https://github.com)**  

  Full-lifecycle open-source GraphQL Federation and API management platform featuring a high-speed Go router, schema registry, and distributed tracing across microservices and data sources.



- **[Apollo Router & Federation](https://github.com)**  

  High-throughput Rust-based GraphQL Federation gateway unifying distributed domain subgraphs and underlying data sources into a single declarative supergraph.



- **[Apache DataFusion](https://github.com)**  

  Extensible query execution framework written in Rust using Apache Arrow, widely used as the core engine for building custom federated SQL and cross-source query planners.



- **[GlareDB](https://github.com)**  

  Fast, Rust-based SQL database engineered specifically for querying and joining operational databases (Postgres, MySQL, MongoDB) alongside data warehouses (Snowflake, BigQuery) and Parquet files.



- **[Steampipe](https://github.com)**  

  Zero-ETL open-source SQL query engine built on PostgreSQL Foreign Data Wrappers that lets you query 140+ cloud APIs, SaaS tools, GitHub, Kubernetes, and Terraform state using standard SQL.



- **[PostgreSQL Foreign Data Wrappers (FDW Ecosystem)](https://github.com)**  

  Native SQL/MED federation layer inside PostgreSQL (`postgres_fdw`, `mysql_fdw`, `mongo_fdw`, `multicorn`) enabling live cross-database joins and materialized views.



- **[Cube (Cube Core)](https://github.com)**  

  Open-source semantic layer and universal API gateway sitting atop cloud data warehouses and federated SQL engines to deliver governed SQL, REST, and GraphQL metrics.



- **[Apache Calcite](https://github.com)**  

  Dynamic data management and cost-based query optimization framework powering cross-source SQL parsing, federation pushdown, and planning across dozens of data systems.



- **[Teiid (Red Hat / JBoss)](https://github.com)**  

  Mature open-source data virtualization system allowing applications to access data from multiple heterogeneous relational, NoSQL, and flat-file stores through unified JDBC/ODBC/OData views.



- **[MindsDB](https://github.com)**  

  Open-source federated AI query engine connecting hundreds of databases, data warehouses, and SaaS apps into a unified SQL interface with embedded ML/LLM inference.



- **[ChDB](https://github.com)**  

  In-process ClickHouse SQL engine powered by Python/Go/Rust bindings enabling instant federated queries across Parquet, Arrow, S3, MySQL, and PostgreSQL sources.



### Additional Strong Open-Source Options



- **[Apache Arrow & Arrow Flight SQL](https://github.com)** for standardized zero-copy in-memory columnar interchange across federated query engines.

- **[Apache Iceberg](https://github.com)** and **[Apache Polaris](https://github.com)** for vendor-neutral open table federation across multiple compute engines.

- **[OpenMetadata](https://github.com)** and **[DataHub](https://github.com)** for cataloging federated schemas, cross-source column lineage, and data governance.

- **[Apache Superset](https://github.com)** and **[Metabase](https://github.com)** for visualizing cross-source federated queries directly from Trino, DuckDB, and Presto.

- Many community **PostgreSQL FDW + DuckDB (`pg_duckdb`)** extensions accelerating analytical federation inside transactional Postgres instances.



**Frameworks for building custom systems**: Combine **Trino** or **DuckDB** (distributed/in-process SQL federation), **GraphQL Mesh / WunderGraph Cosmo** (unified API supergraph), **Cube** (semantic metrics layer), and **OpenMetadata** (cross-source catalog & lineage) for a sovereign Cross-Source Data Federation stack.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.
