<div style="position: relative; z-index: 9999; display: inline-block;" align="center">
  <img src="https://flink.apache.org/img/flink-header-logo.svg" alt="Apache Flink" width="300">
</div>

# Awesome Flink <a href="https://awesome.re" target="_blank">![Awesome](https://awesome.re/badge.svg)</a>

> A curated list of awesome <a href="https://flink.apache.org/" target="_blank">Apache Flink</a> frameworks, libraries, connectors, tools, and resources.

Apache Flink is an open-source unified stream and batch data processing framework with powerful state management, event-time semantics, and exactly-once guarantees.

## Contents

- [Packages & Libraries](#packages--libraries)
  - [DSLs & Frameworks](#dsls--frameworks)
  - [Official Connectors](#official-connectors)
  - [Community Connectors](#community-connectors)
  - [Machine Learning](#machine-learning)
  - [Complex Event Processing](#complex-event-processing)
  - [State Backends](#state-backends)
  - [Testing & Quality](#testing--quality)
  - [Monitoring & Observability](#monitoring--observability)
- [Flink SQL](#flink-sql)
  - [Tools & Frameworks](#tools--frameworks)
  - [Connectors & Catalogs](#connectors--catalogs)
  - [Tutorials & Examples](#tutorials--examples)
  - [UDFs & Extensions](#udfs--extensions)
- [Flink 2.x](#flink-2x)
  - [What Changed from 1.x](#what-changed-from-1x)
  - [Flink 2.0](#flink-20)
  - [Flink 2.1](#flink-21)
  - [Flink 2.2](#flink-22)
- [Resources](#resources)
  - [Official Resources](#official-resources)
  - [Books](#books)
  - [Courses & Tutorials](#courses--tutorials)
  - [Papers](#papers)
  - [Blogs](#blogs)
  - [Videos & Talks](#videos--talks)
  - [Community](#community)
  - [Related Projects](#related-projects)
- [Contributing](#contributing)

## Packages & Libraries

### DSLs & Frameworks

- <a href="https://github.com/sandboxws/flink-reactor-dsl" target="_blank">Flink Reactor DSL</a> - Write streaming pipelines as TypeScript components. Compile to Flink SQL + Kubernetes CRDs.
- <a href="https://nightlies.apache.org/flink/flink-statefun-docs-stable/" target="_blank">Stateful Functions (StateFun)</a> - API for building distributed stateful applications on top of Flink.
- <a href="https://nightlies.apache.org/flink/flink-kubernetes-operator-docs-stable/" target="_blank">Flink Kubernetes Operator</a> - Kubernetes operator for managing Flink application deployments and lifecycle.
- <a href="https://www.ververica.com/platform" target="_blank">Ververica Platform</a> - Enterprise platform for developing, deploying, and operating Flink applications.

### Official Connectors

Connectors maintained under the Apache Flink project or Apache umbrella.

- <a href="https://github.com/apache/flink-cdc" target="_blank">Flink CDC</a> - Change Data Capture connectors for Flink, supporting MySQL, PostgreSQL, MongoDB, and more.
- <a href="https://github.com/apache/flink-connector-kafka" target="_blank">Flink Kafka Connector</a> - Apache Kafka source and sink connector.
- <a href="https://github.com/apache/flink-connector-jdbc" target="_blank">Flink JDBC Connector</a> - Connector for reading from and writing to JDBC-compatible databases.
- <a href="https://github.com/apache/flink-connector-elasticsearch" target="_blank">Flink Elasticsearch Connector</a> - Connector for indexing data into Elasticsearch.
- <a href="https://github.com/apache/flink-connector-opensearch" target="_blank">Flink OpenSearch Connector</a> - Connector for indexing data into OpenSearch clusters.
- <a href="https://github.com/apache/flink-connector-aws" target="_blank">Flink AWS Connectors</a> - Connectors for AWS services including Kinesis, DynamoDB, and Firehose.
- <a href="https://github.com/google/flink-connector-gcp" target="_blank">Flink GCP Connectors</a> - Connectors for Google Cloud Platform services, maintained by Google.
- <a href="https://github.com/apache/flink-connector-mongodb" target="_blank">Flink MongoDB Connector</a> - Official source and sink for MongoDB.
- <a href="https://github.com/apache/flink-connector-cassandra" target="_blank">Flink Cassandra Connector</a> - Connector for Apache Cassandra.
- <a href="https://github.com/apache/flink-connector-hbase" target="_blank">Flink HBase Connector</a> - Connector for Apache HBase.
- <a href="https://github.com/apache/flink-connector-rabbitmq" target="_blank">Flink RabbitMQ Connector</a> - Connector for RabbitMQ message broker.
- <a href="https://github.com/apache/flink-connector-pulsar" target="_blank">Flink Pulsar Connector</a> - Connector for Apache Pulsar.
- <a href="https://github.com/apache/paimon" target="_blank">Apache Paimon</a> - Streaming data lake platform with native Flink integration for real-time analytics.
- <a href="https://github.com/apache/iceberg" target="_blank">Apache Iceberg Flink</a> - Apache Iceberg integration for Flink, enabling table format operations on data lakes.

### Community Connectors

Connectors maintained by database vendors or independent developers.

- <a href="https://github.com/ClickHouse/flink-connector-clickhouse" target="_blank">ClickHouse Connector</a> - Flink connector for ClickHouse, maintained by the ClickHouse team.
- <a href="https://github.com/itinycheng/flink-connector-clickhouse" target="_blank">ClickHouse Connector (itinycheng)</a> - Flink SQL connector for ClickHouse with catalog support, read/write for complex types.
- <a href="https://github.com/StarRocks/starrocks-connector-for-apache-flink" target="_blank">StarRocks Connector</a> - Read/write connector for StarRocks with DataStream, Table API, SQL, and Flink CDC 3.0 support.
- <a href="https://github.com/apache/doris-flink-connector" target="_blank">Doris Connector</a> - Flink connector for Apache Doris maintained by the Doris community.
- <a href="https://github.com/jeff-zou/flink-connector-redis" target="_blank">Redis Connector</a> - Async Redis connector built on Lettuce, supporting SQL join/sink with query caching.
- <a href="https://github.com/getindata/flink-http-connector" target="_blank">HTTP Connector</a> - Source and sink for REST APIs with DataStream, Table, and SQL support.
- <a href="https://github.com/deltastreaminc/flink-connector-snowflake" target="_blank">Snowflake Connector</a> - Flink connector for Snowflake, maintained by DeltaStream.
- <a href="https://github.com/synadia-io/flink-connector-nats" target="_blank">NATS Connector</a> - Connector for NATS messaging, maintained by Synadia.
- <a href="https://github.com/oceanbase/flink-connector-oceanbase" target="_blank">OceanBase Connector</a> - Flink connector for OceanBase distributed database.
- <a href="https://github.com/vesoft-inc/nebula-flink-connector" target="_blank">NebulaGraph Connector</a> - Flink connector for NebulaGraph graph database.
- <a href="https://github.com/questdb/flink-questdb-connector" target="_blank">QuestDB Connector</a> - Flink sink for QuestDB time-series database using InfluxDB Line Protocol.
- <a href="https://github.com/tidb-incubator/TiBigData" target="_blank">TiBigData</a> - TiDB connectors for Flink Table API, maintained by the TiDB incubator.

### Machine Learning

- <a href="https://nightlies.apache.org/flink/flink-ml-docs-stable/" target="_blank">Flink ML</a> - Official machine learning library for Flink with algorithms for classification, regression, and clustering.
- <a href="https://github.com/alibaba/Alink" target="_blank">Alink</a> - Alibaba's machine learning platform built on Flink for batch and stream processing.
- <a href="https://github.com/flink-extended/dl-on-flink" target="_blank">dl-on-flink</a> - Deep learning framework integration (TensorFlow, PyTorch) running on Flink.

### Complex Event Processing

- <a href="https://nightlies.apache.org/flink/flink-docs-stable/docs/libs/cep/" target="_blank">Flink CEP</a> - Built-in Complex Event Processing library for detecting patterns in event streams.
- <a href="https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/table/sql/queries/match_recognize/" target="_blank">Flink CEP SQL</a> - SQL-based pattern matching using the `MATCH_RECOGNIZE` clause.

### State Backends

- <a href="https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/state/state_backends/#the-rocksdbstatebackend" target="_blank">RocksDB State Backend</a> - Production-grade state backend for large state using embedded RocksDB.
- <a href="https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/state/state_backends/#the-forststatebackend" target="_blank">ForSt State Backend</a> - Next-generation state backend (Flink on RocksDB over Storage) for disaggregated storage.

### Testing & Quality

- <a href="https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/testing/" target="_blank">flink-testing</a> - Official testing utilities including MiniCluster, test harnesses, and test sources/sinks.

### Monitoring & Observability

- <a href="https://github.com/sandboxws/flink-reactor-console" target="_blank">Flink Reactor Console</a> - FlinkReactor Console — a real-time dashboard and GraphQL server for managing Apache Flink clusters.
- <a href="https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/metrics/" target="_blank">Flink Metrics System</a> - Built-in metrics system with reporters for Prometheus, Graphite, Datadog, and more.
- <a href="https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/debugging/application_profiling/" target="_blank">Flink Web UI</a> - Built-in dashboard for monitoring job status, backpressure, checkpoints, and task managers.

## Flink SQL

### Tools & Frameworks

- <a href="https://github.com/sandboxws/flink-reactor-dsl" target="_blank">Flink Reactor DSL</a> - Write streaming pipelines as TypeScript components. Compile to Flink SQL + Kubernetes CRDs.
- <a href="https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/table/sql-gateway/overview/" target="_blank">Flink SQL Gateway</a> - REST service for submitting Flink SQL statements remotely over a standard API.
- <a href="https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/table/sqlclient/" target="_blank">Flink SQL Client</a> - Interactive CLI for writing and executing Flink SQL queries against running clusters.

### Connectors & Catalogs

- <a href="https://nightlies.apache.org/flink/flink-docs-stable/docs/connectors/table/hive/hive_catalog/" target="_blank">Hive Catalog</a> - Persistent catalog using Hive Metastore for managing Flink SQL metadata.
- <a href="https://paimon.apache.org/docs/master/flink/sql-ddl/" target="_blank">Paimon Catalog</a> - Native catalog integration for Apache Paimon streaming lakehouse tables.
- <a href="https://iceberg.apache.org/docs/latest/flink/#creating-catalogs-and-using-catalogs" target="_blank">Iceberg Catalog</a> - Catalog implementation for managing Apache Iceberg tables in Flink SQL.
- <a href="https://nightlies.apache.org/flink/flink-docs-stable/docs/connectors/table/jdbc/#jdbc-catalog" target="_blank">JDBC Catalog</a> - Catalog for exposing existing relational database tables as Flink SQL tables.

### Tutorials & Examples

- <a href="https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/table/sql/overview/" target="_blank">Official Flink SQL Documentation</a> - Comprehensive SQL reference covering DDL, DML, queries, and built-in functions.
- <a href="https://github.com/ververica/flink-sql-cookbook" target="_blank">Flink SQL Cookbook</a> - Collection of common Flink SQL recipes and patterns from Ververica.
- <a href="https://nightlies.apache.org/flink/flink-docs-stable/docs/try-flink/table_api/" target="_blank">Getting Started with Flink SQL</a> - Official hands-on tutorial for building your first Flink SQL application.
- <a href="https://rmoff.net/2025/04/25/its-time-we-talked-about-time-exploring-watermarks-and-more-in-flink-sql/" target="_blank">Exploring Watermarks in Flink SQL</a> - Deep dive into understanding and configuring watermarks in Flink SQL.
- <a href="https://rmoff.net/2025/05/20/exploring-joins-and-changelogs-in-flink-sql/" target="_blank">Exploring Joins and Changelogs in Flink SQL</a> - Detailed exploration of join types and changelog semantics in Flink SQL.
- <a href="https://rmoff.net/2024/07/18/sending-data-to-apache-iceberg-from-apache-kafka-with-apache-flink/" target="_blank">Sending Data to Apache Iceberg with Flink</a> - Guide for using Flink SQL to write to Apache Iceberg on S3-compatible storage.

### UDFs & Extensions

- <a href="https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/table/functions/udfs/" target="_blank">Flink UDF Documentation</a> - Official guide for implementing scalar, table, and aggregate user-defined functions.
- <a href="https://github.com/knaufk/flink-faker" target="_blank">flink-faker</a> - Table source for generating fake test data using SQL DDL with Datafaker expressions.

## Flink 2.x

Flink 2.0 marked a major milestone — the biggest release in the project's history with 165 contributors, 25 FLIPs, and sweeping architectural changes including disaggregated state management, API modernization, and the removal of legacy APIs. Subsequent 2.x releases have continued the push toward unified real-time data and AI workloads.

### What Changed from 1.x

Flink 2.0 is a **breaking release**. Key removals and changes to be aware of:

- <a href="https://nightlies.apache.org/flink/flink-docs-master/release-notes/flink-2.0/" target="_blank">Flink 2.0 Release Notes</a> - Complete list of breaking changes and migration notes.
- <a href="https://nightlies.apache.org/flink/flink-docs-master/docs/ops/upgrading/" target="_blank">Upgrading Applications and Flink Framework</a> - Official guide for upgrading from 1.x to 2.x.
- <a href="https://cwiki.apache.org/confluence/display/FLINK/FLIP-458:+Long-Term+Support+for+the+Final+Release+of+Apache+Flink+1.x+Line" target="_blank">FLIP-458: Long-Term Support for Final 1.x Release</a> - LTS plan for the final Flink 1.x version to ease migration.
- **Removed APIs**: DataSet API, Scala DataStream/DataSet APIs, SourceFunction/SinkFunction/Sink V1, TableSource/TableSink, FsStateBackend, MemoryStateBackend, and per-job deployment mode — 210+ deprecated classes removed in total.
- **Java version changes**: Java 8 dropped. Java 17 is the new default. Java 11 (minimum) and Java 21 are supported.
- **Configuration overhaul**: Legacy `flink-conf.yaml` replaced by standard YAML `config.yaml` with a migration tool provided.
- **State compatibility**: Recovery from 1.x savepoints may require migration strategies — state compatibility is not guaranteed across the major version boundary.
- **Connector impact**: Connectors depending on SourceFunction/SinkFunction/Sink V1 do not work on 2.x. Official connectors (Kafka, Paimon, JDBC, Elasticsearch) shipped 2.x-compatible versions at launch.

### Flink 2.0

Released March 2025. A ground-up modernization of the Flink runtime and API surface.

- <a href="https://flink.apache.org/2025/03/24/apache-flink-2.0.0-a-new-era-of-real-time-data-processing/" target="_blank">Apache Flink 2.0.0: A New Era of Real-Time Data Processing</a> - Official release announcement.
- <a href="https://flink.apache.org/2024/10/23/preview-release-of-apache-flink-2.0/" target="_blank">Preview Release of Apache Flink 2.0</a> - Early preview release with migration guidance.
- <a href="https://flink.apache.org/2025/11/10/apache-flink-2.0.1-release-announcement/" target="_blank">Apache Flink 2.0.1 Release</a> - Bug fix release with 51 fixes.
- <a href="https://cwiki.apache.org/confluence/display/FLINK/2.0+Release" target="_blank">2.0 Release Planning</a> - FLIP tracker and planning wiki.

**Headline features:**

- **Disaggregated State Management** — Decouples state storage from compute using the new ForSt state backend over distributed file systems. Enables asynchronous, non-blocking state access and fast rescaling for jobs with hundreds of terabytes of state. Nexmark benchmarks show 75-120% throughput versus traditional local state stores.
- **DataStream V2 API** (experimental) — New DataStream replacement with ProcessFunction, partitioning primitives, state, time services, and watermark processing.
- **Materialized Tables** — Unified real-time and historical data management through a single pipeline with schema/query updates without reprocessing. Native Kubernetes/YARN submission and Paimon integration for ACID transactions.
- **Adaptive Batch Execution** — Dynamic broadcast join selection and automatic join skew optimization, achieving 8-16% TPC-DS benchmark improvements.
- **AI/ML in CDC** — Flink CDC 3.3 with dynamic AI model invocation (OpenAI chat/embedding models) and specialized SQL syntax for defining and invoking AI models.
- **SQL enhancements** — `QUALIFY` clause for window function filtering, SQL Gateway in application mode, seven critical SQL operators with async state access.

### Flink 2.1

Released July 2025. Focused on unified real-time data and AI, with major SQL and streaming improvements.

- <a href="https://flink.apache.org/2025/07/31/apache-flink-2.1.0-ushers-in-a-new-era-of-unified-real-time-data--ai-with-comprehensive-upgrades/" target="_blank">Apache Flink 2.1.0: Unified Real-Time Data + AI</a> - Official release announcement.
- <a href="https://flink.apache.org/2025/11/10/apache-flink-2.1.1-release-announcement/" target="_blank">Apache Flink 2.1.1 Release</a> - Bug fix release with 25 fixes.
- <a href="https://nightlies.apache.org/flink/flink-docs-release-2.1/release-notes/flink-2.1/" target="_blank">Flink 2.1 Release Notes</a> - Detailed release notes and migration notes.
- <a href="https://cwiki.apache.org/confluence/display/FLINK/2.1+Release" target="_blank">2.1 Release Planning</a> - FLIP tracker and planning wiki.

**Headline features:**

- **Model DDLs & ML_PREDICT** — Define AI models as catalog objects and invoke them via `ML_PREDICT` for real-time inference in SQL queries, with built-in OpenAI support.
- **Process Table Functions (PTFs)** — Stateful transformations with managed state, event-time, timers, and changelog access — capabilities that previously required DataStream expertise, now accessible from SQL.
- **Variant Type** — Semi-structured data type for deeply nested or evolving schemas, with native Paimon integration.
- **Delta Join** — New streaming join operator requiring significantly less state than regular joins, enabled by default.
- **StreamingMultiJoinOperator** — Zero intermediate state for cascaded joins sharing common keys.
- **SQL Connector for Keyed State** — Query keyed state from checkpoints and savepoints directly via Flink SQL.

### Flink 2.2

Released December 2025. The latest stable release, advancing AI integration and operational maturity.

- <a href="https://flink.apache.org/2025/12/04/apache-flink-2.2.0-advancing-real-time-data--ai-and-empowering-stream-processing-for-the-ai-era/" target="_blank">Apache Flink 2.2.0: Advancing Real-Time Data + AI</a> - Official release announcement.
- <a href="https://nightlies.apache.org/flink/flink-docs-master/release-notes/flink-2.2/" target="_blank">Flink 2.2 Release Notes</a> - Detailed release notes.

**Headline features:**

- **ML_PREDICT in Table API** — Model inference now available programmatically beyond SQL.
- **VECTOR_SEARCH** — Real-time vector similarity search within Flink SQL for AI-powered retrieval.
- **Materialized Table Enhancements** — Optional `FRESHNESS` clause, bucketing via `DISTRIBUTED BY`, `SHOW MATERIALIZED TABLES`, and customizable defaults via `MaterializedTableEnricher`.
- **SinkUpsertMaterializer V2** — Fixes exponential performance degradation in changelog reconciliation.
- **Delta Join Improvements** — Expanded SQL pattern support, CDC source support, and caching to reduce external storage requests.
- **Operational improvements** — Balanced task scheduling across TaskManagers, time-based job history retention, RateLimiter for scan sources, and balanced splits assignment for addressing data skew.

## Resources

### Official Resources

- <a href="https://flink.apache.org/" target="_blank">Apache Flink Website</a> - Official project homepage with documentation and downloads.
- <a href="https://nightlies.apache.org/flink/flink-docs-stable/" target="_blank">Flink Documentation</a> - Comprehensive documentation for the latest stable release.
- <a href="https://github.com/apache/flink" target="_blank">Flink GitHub Repository</a> - Source code and issue tracker.
- <a href="https://flink.apache.org/posts/" target="_blank">Flink Blog</a> - Official blog with release announcements and technical deep dives.
- <a href="https://cwiki.apache.org/confluence/display/FLINK" target="_blank">Flink Wiki</a> - Apache Confluence wiki with FLIPs, design docs, and meeting notes.
- <a href="https://cwiki.apache.org/confluence/display/FLINK/Flink+Improvement+Proposals" target="_blank">Flink Improvement Proposals (FLIPs)</a> - Design documents for major Flink features and changes.

### Books

- <a href="https://www.oreilly.com/library/view/stream-processing-with/9781491974285/" target="_blank">Stream Processing with Apache Flink</a> - Fabian Hueske and Vasiliki Kalavri. Foundational guide to Flink's architecture and programming model.
- <a href="https://www.amazon.com/Learning-Apache-Flink-Tanmay-Deshpande/dp/1786466228" target="_blank">Learning Apache Flink</a> - Tanmay Deshpande. Practical introduction to building streaming applications with Flink.

### Courses & Tutorials

- <a href="https://nightlies.apache.org/flink/flink-docs-stable/docs/learn-flink/overview/" target="_blank">Apache Flink Training</a> - Official self-paced training exercises covering core Flink concepts.
- <a href="https://developer.confluent.io/courses/apache-flink/intro/" target="_blank">Immerok Apache Flink Tutorials</a> - Free Confluent course on Apache Flink fundamentals.

### Papers

- <a href="https://asterios.katsifodimos.com/assets/publications/flink-deb.pdf" target="_blank">Apache Flink: Stream and Batch Processing in a Single Engine</a> - Foundational paper describing Flink's unified architecture.
- <a href="http://www.vldb.org/pvldb/vol10/p1718-carbone.pdf" target="_blank">State Management in Apache Flink</a> - VLDB paper on Flink's approach to consistent stateful stream processing.
- <a href="https://arxiv.org/abs/1506.08603" target="_blank">Lightweight Asynchronous Snapshots for Distributed Dataflows</a> - The paper behind Flink's checkpointing mechanism (based on Chandy-Lamport).

### Blogs

- <a href="https://rmoff.net/categories/apache-flink/" target="_blank">Robin Moffatt (rmoff.net)</a> - In-depth Flink SQL tutorials covering watermarks, joins, changelogs, Iceberg integration, and CDC.
- <a href="https://www.ververica.com/blog" target="_blank">Ververica Blog</a> - Technical blog from the original Flink creators covering architecture, best practices, and ecosystem.
- <a href="https://www.confluent.io/product/flink/" target="_blank">Confluent - Apache Flink</a> - Confluent's Apache Flink product page with resources on managed Flink and streaming architectures.
- <a href="https://flink.apache.org/posts/" target="_blank">Flink Community Blog</a> - Official Apache Flink blog with release notes and community updates.

### Videos & Talks

- <a href="https://www.flink-forward.org/" target="_blank">Flink Forward</a> - Annual conference dedicated to Apache Flink with talks from 2015 to 2025.
- <a href="https://www.youtube.com/@FlinkForward" target="_blank">Flink Forward YouTube</a> - Recorded talks and presentations from Flink Forward conferences.
- <a href="https://www.youtube.com/channel/UCY8_lgiZLZErZPF47a2hXMA" target="_blank">Apache Flink YouTube</a> - Official Apache Flink YouTube channel with tutorials and community talks.

### Community

- <a href="https://flink.apache.org/community/#mailing-lists" target="_blank">Flink Mailing Lists</a> - Developer and user mailing lists for discussion and support.
- <a href="https://apache-flink.slack.com/" target="_blank">Flink Slack</a> - Community Slack workspace for real-time conversations.
- <a href="https://stackoverflow.com/questions/tagged/apache-flink" target="_blank">Stack Overflow</a> - Q&A tagged with `apache-flink`.
- <a href="https://www.meetup.com/topics/apache-flink/" target="_blank">Flink Meetups</a> - Local meetup groups worldwide.

### Related Projects

- <a href="https://kafka.apache.org/" target="_blank">Apache Kafka</a> - Distributed event streaming platform commonly used as a source and sink for Flink.
- <a href="https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html" target="_blank">Apache Spark Structured Streaming</a> - Alternative stream processing framework with micro-batch semantics.
- <a href="https://beam.apache.org/" target="_blank">Apache Beam</a> - Unified model for batch and stream processing that can use Flink as a runner.
- <a href="https://kafka.apache.org/documentation/streams/" target="_blank">Apache Kafka Streams</a> - Lightweight stream processing library built on Kafka.
- <a href="https://materialize.com/" target="_blank">Materialize</a> - Streaming SQL database powered by Timely Dataflow.
- <a href="https://risingwave.com/" target="_blank">RisingWave</a> - Distributed SQL streaming database for real-time analytics.

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) before submitting a pull request.

## License

<a href="https://creativecommons.org/licenses/by-sa/4.0/" target="_blank">![CC BY-SA 4.0](https://licensebuttons.net/l/by-sa/4.0/88x31.png)</a>

This work is licensed under a <a href="https://creativecommons.org/licenses/by-sa/4.0/" target="_blank">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
