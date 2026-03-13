<div style="position: relative; z-index: 9999; display: inline-block;" align="right">
  <img src="https://flink.apache.org/img/flink-header-logo.svg" alt="Apache Flink" width="300">
</div>

# Awesome Flink [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome [Apache Flink](https://flink.apache.org/) frameworks, libraries, connectors, tools, and resources.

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

- [Flink Reactor DSL](https://github.com/sandboxws/flink-reactor-dsl) - Write streaming pipelines as TypeScript components. Compile to Flink SQL + Kubernetes CRDs.
- [Stateful Functions (StateFun)](https://nightlies.apache.org/flink/flink-statefun-docs-stable/) - API for building distributed stateful applications on top of Flink.
- [Flink Kubernetes Operator](https://nightlies.apache.org/flink/flink-kubernetes-operator-docs-stable/) - Kubernetes operator for managing Flink application deployments and lifecycle.
- [Ververica Platform](https://www.ververica.com/platform) - Enterprise platform for developing, deploying, and operating Flink applications.

### Official Connectors

Connectors maintained under the Apache Flink project or Apache umbrella.

- [Flink CDC](https://github.com/apache/flink-cdc) - Change Data Capture connectors for Flink, supporting MySQL, PostgreSQL, MongoDB, and more.
- [Flink Kafka Connector](https://nightlies.apache.org/flink/flink-docs-stable/docs/connectors/datastream/kafka/) - Apache Kafka source and sink connector.
- [Flink JDBC Connector](https://nightlies.apache.org/flink/flink-docs-stable/docs/connectors/table/jdbc/) - Connector for reading from and writing to JDBC-compatible databases.
- [Flink Elasticsearch Connector](https://nightlies.apache.org/flink/flink-docs-stable/docs/connectors/datastream/elasticsearch/) - Connector for indexing data into Elasticsearch.
- [Flink OpenSearch Connector](https://nightlies.apache.org/flink/flink-docs-stable/docs/connectors/table/opensearch/) - Connector for indexing data into OpenSearch clusters.
- [Flink AWS Connectors](https://github.com/apache/flink-connector-aws) - Connectors for AWS services including Kinesis, DynamoDB, and Firehose.
- [Flink GCP Connectors](https://github.com/google/flink-connector-gcp) - Connectors for Google Cloud Platform services, maintained by Google.
- [Flink MongoDB Connector](https://github.com/apache/flink-connector-mongodb) - Official source and sink for MongoDB.
- [Flink Cassandra Connector](https://github.com/apache/flink-connector-cassandra) - Connector for Apache Cassandra.
- [Flink HBase Connector](https://github.com/apache/flink-connector-hbase) - Connector for Apache HBase.
- [Flink RabbitMQ Connector](https://github.com/apache/flink-connector-rabbitmq) - Connector for RabbitMQ message broker.
- [Flink Pulsar Connector](https://github.com/apache/flink-connector-pulsar) - Connector for Apache Pulsar.
- [Apache Paimon](https://paimon.apache.org/) - Streaming data lake platform with native Flink integration for real-time analytics.
- [Apache Iceberg Flink](https://iceberg.apache.org/docs/latest/flink/) - Apache Iceberg integration for Flink, enabling table format operations on data lakes.

### Community Connectors

Connectors maintained by database vendors or independent developers.

- [ClickHouse Connector](https://github.com/ClickHouse/flink-connector-clickhouse) - Flink connector for ClickHouse, maintained by the ClickHouse team.
- [ClickHouse Connector (itinycheng)](https://github.com/itinycheng/flink-connector-clickhouse) - Flink SQL connector for ClickHouse with catalog support, read/write for complex types.
- [StarRocks Connector](https://github.com/StarRocks/starrocks-connector-for-apache-flink) - Read/write connector for StarRocks with DataStream, Table API, SQL, and Flink CDC 3.0 support.
- [Doris Connector](https://github.com/apache/doris-flink-connector) - Flink connector for Apache Doris maintained by the Doris community.
- [Redis Connector](https://github.com/jeff-zou/flink-connector-redis) - Async Redis connector built on Lettuce, supporting SQL join/sink with query caching.
- [HTTP Connector](https://github.com/getindata/flink-http-connector) - Source and sink for REST APIs with DataStream, Table, and SQL support.
- [Snowflake Connector](https://github.com/deltastreaminc/flink-connector-snowflake) - Flink connector for Snowflake, maintained by DeltaStream.
- [NATS Connector](https://github.com/synadia-io/flink-connector-nats) - Connector for NATS messaging, maintained by Synadia.
- [OceanBase Connector](https://github.com/oceanbase/flink-connector-oceanbase) - Flink connector for OceanBase distributed database.
- [NebulaGraph Connector](https://github.com/vesoft-inc/nebula-flink-connector) - Flink connector for NebulaGraph graph database.
- [QuestDB Connector](https://github.com/questdb/flink-questdb-connector) - Flink sink for QuestDB time-series database using InfluxDB Line Protocol.
- [TiBigData](https://github.com/tidb-incubator/TiBigData) - TiDB connectors for Flink Table API, maintained by the TiDB incubator.

### Machine Learning

- [Flink ML](https://nightlies.apache.org/flink/flink-ml-docs-stable/) - Official machine learning library for Flink with algorithms for classification, regression, and clustering.
- [Alink](https://github.com/alibaba/Alink) - Alibaba's machine learning platform built on Flink for batch and stream processing.
- [dl-on-flink](https://github.com/flink-extended/dl-on-flink) - Deep learning framework integration (TensorFlow, PyTorch) running on Flink.

### Complex Event Processing

- [Flink CEP](https://nightlies.apache.org/flink/flink-docs-stable/docs/libs/cep/) - Built-in Complex Event Processing library for detecting patterns in event streams.
- [Flink CEP SQL](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/table/sql/queries/match_recognize/) - SQL-based pattern matching using the `MATCH_RECOGNIZE` clause.

### State Backends

- [RocksDB State Backend](https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/state/state_backends/#the-rocksdbstatebackend) - Production-grade state backend for large state using embedded RocksDB.
- [ForSt State Backend](https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/state/state_backends/#the-forststatebackend) - Next-generation state backend (Flink on RocksDB over Storage) for disaggregated storage.

### Testing & Quality

- [Flink Spector](https://github.com/ottogroup/flink-spector) - Framework for unit testing Flink programs with a fluent assertion API.
- [flink-testing](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/testing/) - Official testing utilities including MiniCluster, test harnesses, and test sources/sinks.

### Monitoring & Observability

- [Flink Reactor Console](https://github.com/sandboxws/flink-reactor-console) - FlinkReactor Console — a real-time dashboard and GraphQL server for managing Apache Flink clusters.
- [Flink Metrics System](https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/metrics/) - Built-in metrics system with reporters for Prometheus, Graphite, Datadog, and more.
- [Flink Web UI](https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/debugging/application_profiling/) - Built-in dashboard for monitoring job status, backpressure, checkpoints, and task managers.
- [Apache Flink Grafana Dashboard](https://grafana.com/grafana/dashboards/19812-apache-flink-dashboard/) - Community Grafana dashboard for Flink metrics visualization.

## Flink SQL

### Tools & Frameworks

- [Flink Reactor DSL](https://github.com/sandboxws/flink-reactor-dsl) - Write streaming pipelines as TypeScript components. Compile to Flink SQL + Kubernetes CRDs.
- [Flink SQL Gateway](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/table/sql-gateway/overview/) - REST service for submitting Flink SQL statements remotely over a standard API.
- [Flink SQL Client](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/table/sqlclient/) - Interactive CLI for writing and executing Flink SQL queries against running clusters.

### Connectors & Catalogs

- [Hive Catalog](https://nightlies.apache.org/flink/flink-docs-stable/docs/connectors/table/hive/hive_catalog/) - Persistent catalog using Hive Metastore for managing Flink SQL metadata.
- [Paimon Catalog](https://paimon.apache.org/docs/master/flink/sql-ddl/) - Native catalog integration for Apache Paimon streaming lakehouse tables.
- [Iceberg Catalog](https://iceberg.apache.org/docs/latest/flink/#creating-catalogs-and-using-catalogs) - Catalog implementation for managing Apache Iceberg tables in Flink SQL.
- [JDBC Catalog](https://nightlies.apache.org/flink/flink-docs-stable/docs/connectors/table/jdbc/#jdbc-catalog) - Catalog for exposing existing relational database tables as Flink SQL tables.

### Tutorials & Examples

- [Official Flink SQL Documentation](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/table/sql/overview/) - Comprehensive SQL reference covering DDL, DML, queries, and built-in functions.
- [Flink SQL Cookbook](https://github.com/ververica/flink-sql-cookbook) - Collection of common Flink SQL recipes and patterns from Ververica.
- [Getting Started with Flink SQL](https://nightlies.apache.org/flink/flink-docs-stable/docs/try-flink/table_api/) - Official hands-on tutorial for building your first Flink SQL application.
- [Watermarks in Flink SQL](https://rmoff.net/2024/11/19/flink-sql-watermarks/) - Deep dive into understanding and configuring watermarks in Flink SQL.
- [Joins and Changelogs in Flink SQL](https://rmoff.net/2024/12/03/flink-sql-joins-and-changelogs/) - Detailed exploration of join types and changelog semantics in Flink SQL.
- [Writing to Apache Iceberg on S3](https://rmoff.net/2025/01/07/flink-sql-writing-to-apache-iceberg-on-s3/) - Step-by-step guide for using Flink SQL with Iceberg and S3 storage.
- [Using Flink SQL with Confluent Cloud](https://rmoff.net/2024/09/18/getting-started-with-flink-sql-on-confluent-cloud/) - Getting started guide for running Flink SQL on Confluent's managed platform.

### UDFs & Extensions

- [Flink UDF Documentation](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/table/functions/udfs/) - Official guide for implementing scalar, table, and aggregate user-defined functions.
- [flink-faker](https://github.com/knaufk/flink-faker) - Table source for generating fake test data using SQL DDL with Datafaker expressions.

## Flink 2.x

Flink 2.0 marked a major milestone — the biggest release in the project's history with 165 contributors, 25 FLIPs, and sweeping architectural changes including disaggregated state management, API modernization, and the removal of legacy APIs. Subsequent 2.x releases have continued the push toward unified real-time data and AI workloads.

### What Changed from 1.x

Flink 2.0 is a **breaking release**. Key removals and changes to be aware of:

- [Flink 2.0 Release Notes](https://nightlies.apache.org/flink/flink-docs-master/release-notes/flink-2.0/) - Complete list of breaking changes and migration notes.
- [Upgrading Applications and Flink Framework](https://nightlies.apache.org/flink/flink-docs-master/docs/ops/upgrading/) - Official guide for upgrading from 1.x to 2.x.
- [FLIP-458: Long-Term Support for Final 1.x Release](https://cwiki.apache.org/confluence/display/FLINK/FLIP-458:+Long-Term+Support+for+the+Final+Release+of+Apache+Flink+1.x+Line) - LTS plan for the final Flink 1.x version to ease migration.
- **Removed APIs**: DataSet API, Scala DataStream/DataSet APIs, SourceFunction/SinkFunction/Sink V1, TableSource/TableSink, FsStateBackend, MemoryStateBackend, and per-job deployment mode — 210+ deprecated classes removed in total.
- **Java version changes**: Java 8 dropped. Java 17 is the new default. Java 11 (minimum) and Java 21 are supported.
- **Configuration overhaul**: Legacy `flink-conf.yaml` replaced by standard YAML `config.yaml` with a migration tool provided.
- **State compatibility**: Recovery from 1.x savepoints may require migration strategies — state compatibility is not guaranteed across the major version boundary.
- **Connector impact**: Connectors depending on SourceFunction/SinkFunction/Sink V1 do not work on 2.x. Official connectors (Kafka, Paimon, JDBC, Elasticsearch) shipped 2.x-compatible versions at launch.

### Flink 2.0

Released March 2025. A ground-up modernization of the Flink runtime and API surface.

- [Apache Flink 2.0.0: A New Era of Real-Time Data Processing](https://flink.apache.org/2025/03/24/apache-flink-2.0.0-a-new-era-of-real-time-data-processing/) - Official release announcement.
- [Preview Release of Apache Flink 2.0](https://flink.apache.org/2024/10/23/preview-release-of-apache-flink-2.0/) - Early preview release with migration guidance.
- [Apache Flink 2.0.1 Release](https://flink.apache.org/2025/11/10/apache-flink-2.0.1-release-announcement/) - Bug fix release with 51 fixes.
- [2.0 Release Planning](https://cwiki.apache.org/confluence/display/FLINK/2.0+Release) - FLIP tracker and planning wiki.

**Headline features:**

- **Disaggregated State Management** — Decouples state storage from compute using the new ForSt state backend over distributed file systems. Enables asynchronous, non-blocking state access and fast rescaling for jobs with hundreds of terabytes of state. Nexmark benchmarks show 75-120% throughput versus traditional local state stores.
- **DataStream V2 API** (experimental) — New DataStream replacement with ProcessFunction, partitioning primitives, state, time services, and watermark processing.
- **Materialized Tables** — Unified real-time and historical data management through a single pipeline with schema/query updates without reprocessing. Native Kubernetes/YARN submission and Paimon integration for ACID transactions.
- **Adaptive Batch Execution** — Dynamic broadcast join selection and automatic join skew optimization, achieving 8-16% TPC-DS benchmark improvements.
- **AI/ML in CDC** — Flink CDC 3.3 with dynamic AI model invocation (OpenAI chat/embedding models) and specialized SQL syntax for defining and invoking AI models.
- **SQL enhancements** — `QUALIFY` clause for window function filtering, SQL Gateway in application mode, seven critical SQL operators with async state access.

### Flink 2.1

Released July 2025. Focused on unified real-time data and AI, with major SQL and streaming improvements.

- [Apache Flink 2.1.0: Unified Real-Time Data + AI](https://flink.apache.org/2025/07/31/apache-flink-2.1.0-ushers-in-a-new-era-of-unified-real-time-data--ai-with-comprehensive-upgrades/) - Official release announcement.
- [Apache Flink 2.1.1 Release](https://flink.apache.org/2025/11/10/apache-flink-2.1.1-release-announcement/) - Bug fix release with 25 fixes.
- [Flink 2.1 Release Notes](https://nightlies.apache.org/flink/flink-docs-release-2.1/release-notes/flink-2.1/) - Detailed release notes and migration notes.
- [2.1 Release Planning](https://cwiki.apache.org/confluence/display/FLINK/2.1+Release) - FLIP tracker and planning wiki.

**Headline features:**

- **Model DDLs & ML_PREDICT** — Define AI models as catalog objects and invoke them via `ML_PREDICT` for real-time inference in SQL queries, with built-in OpenAI support.
- **Process Table Functions (PTFs)** — Stateful transformations with managed state, event-time, timers, and changelog access — capabilities that previously required DataStream expertise, now accessible from SQL.
- **Variant Type** — Semi-structured data type for deeply nested or evolving schemas, with native Paimon integration.
- **Delta Join** — New streaming join operator requiring significantly less state than regular joins, enabled by default.
- **StreamingMultiJoinOperator** — Zero intermediate state for cascaded joins sharing common keys.
- **SQL Connector for Keyed State** — Query keyed state from checkpoints and savepoints directly via Flink SQL.

### Flink 2.2

Released December 2025. The latest stable release, advancing AI integration and operational maturity.

- [Apache Flink 2.2.0: Advancing Real-Time Data + AI](https://flink.apache.org/2025/12/04/apache-flink-2.2.0-advancing-real-time-data--ai-and-empowering-stream-processing-for-the-ai-era/) - Official release announcement.
- [Flink 2.2 Release Notes](https://nightlies.apache.org/flink/flink-docs-master/release-notes/flink-2.2/) - Detailed release notes.

**Headline features:**

- **ML_PREDICT in Table API** — Model inference now available programmatically beyond SQL.
- **VECTOR_SEARCH** — Real-time vector similarity search within Flink SQL for AI-powered retrieval.
- **Materialized Table Enhancements** — Optional `FRESHNESS` clause, bucketing via `DISTRIBUTED BY`, `SHOW MATERIALIZED TABLES`, and customizable defaults via `MaterializedTableEnricher`.
- **SinkUpsertMaterializer V2** — Fixes exponential performance degradation in changelog reconciliation.
- **Delta Join Improvements** — Expanded SQL pattern support, CDC source support, and caching to reduce external storage requests.
- **Operational improvements** — Balanced task scheduling across TaskManagers, time-based job history retention, RateLimiter for scan sources, and balanced splits assignment for addressing data skew.

## Resources

### Official Resources

- [Apache Flink Website](https://flink.apache.org/) - Official project homepage with documentation and downloads.
- [Flink Documentation](https://nightlies.apache.org/flink/flink-docs-stable/) - Comprehensive documentation for the latest stable release.
- [Flink GitHub Repository](https://github.com/apache/flink) - Source code and issue tracker.
- [Flink Blog](https://flink.apache.org/posts/) - Official blog with release announcements and technical deep dives.
- [Flink Wiki](https://cwiki.apache.org/confluence/display/FLINK) - Apache Confluence wiki with FLIPs, design docs, and meeting notes.
- [Flink Improvement Proposals (FLIPs)](https://cwiki.apache.org/confluence/display/FLINK/Flink+Improvement+Proposals) - Design documents for major Flink features and changes.

### Books

- [Stream Processing with Apache Flink](https://www.oreilly.com/library/view/stream-processing-with/9781491974285/) - Fabian Hueske and Vasiliki Kalavri. Foundational guide to Flink's architecture and programming model.
- [Learning Apache Flink](https://www.packtpub.com/product/learning-apache-flink/9781786466228) - Tanmay Deshpande. Practical introduction to building streaming applications with Flink.

### Courses & Tutorials

- [Apache Flink Training](https://nightlies.apache.org/flink/flink-docs-stable/docs/learn-flink/overview/) - Official self-paced training exercises covering core Flink concepts.
- [Immerok Apache Flink Tutorials](https://developer.confluent.io/courses/apache-flink/intro/) - Free Confluent course on Apache Flink fundamentals.

### Papers

- [Apache Flink: Stream and Batch Processing in a Single Engine](https://asterios.katsifodimos.com/assets/publications/flink-deb.pdf) - Foundational paper describing Flink's unified architecture.
- [State Management in Apache Flink](http://www.vldb.org/pvldb/vol10/p1718-carbone.pdf) - VLDB paper on Flink's approach to consistent stateful stream processing.
- [Lightweight Asynchronous Snapshots for Distributed Dataflows](https://arxiv.org/abs/1506.08603) - The paper behind Flink's checkpointing mechanism (based on Chandy-Lamport).

### Blogs

- [Robin Moffatt (rmoff.net)](https://rmoff.net/) - In-depth Flink SQL tutorials covering watermarks, joins, changelogs, Iceberg integration, and Confluent Cloud.
- [Ververica Blog](https://www.ververica.com/blog) - Technical blog from the original Flink creators covering architecture, best practices, and ecosystem.
- [Confluent Blog - Flink](https://www.confluent.io/blog/tag/flink/) - Articles on Kafka-Flink integration, managed Flink, and streaming architectures.
- [Flink Community Blog](https://flink.apache.org/posts/) - Official Apache Flink blog with release notes and community updates.

### Videos & Talks

- [Flink Forward](https://www.flink-forward.org/) - Annual conference dedicated to Apache Flink with talks from 2015 to 2025.
- [Flink Forward YouTube](https://www.youtube.com/c/FlinkForward) - Recorded talks and presentations from Flink Forward conferences.
- [Apache Flink YouTube](https://www.youtube.com/channel/UCY8_lgiZLZErZPF47a2hXMA) - Official Apache Flink YouTube channel with tutorials and community talks.

### Community

- [Flink Mailing Lists](https://flink.apache.org/community/#mailing-lists) - Developer and user mailing lists for discussion and support.
- [Flink Slack](https://apache-flink.slack.com/) - Community Slack workspace for real-time conversations.
- [Stack Overflow](https://stackoverflow.com/questions/tagged/apache-flink) - Q&A tagged with `apache-flink`.
- [Flink Meetups](https://www.meetup.com/topics/apache-flink/) - Local meetup groups worldwide.

### Related Projects

- [Apache Kafka](https://kafka.apache.org/) - Distributed event streaming platform commonly used as a source and sink for Flink.
- [Apache Spark Structured Streaming](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html) - Alternative stream processing framework with micro-batch semantics.
- [Apache Beam](https://beam.apache.org/) - Unified model for batch and stream processing that can use Flink as a runner.
- [Apache Kafka Streams](https://kafka.apache.org/documentation/streams/) - Lightweight stream processing library built on Kafka.
- [Materialize](https://materialize.com/) - Streaming SQL database powered by Timely Dataflow.
- [RisingWave](https://risingwave.com/) - Distributed SQL streaming database for real-time analytics.

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) before submitting a pull request.

## License

[![CC BY-SA 4.0](https://licensebuttons.net/l/by-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-sa/4.0/)

This work is licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/).
