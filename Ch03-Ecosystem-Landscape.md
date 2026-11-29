# Ch03 · The Ecosystem Landscape

[◀ Ch02 · Hadoop Foundations](Ch02-Hadoop-Foundations) · [🏠 Home](Home) · [Ch04 · HDFS ▶](Ch04-HDFS)

---

## The component map

The ecosystem is best understood as **layers plus side-systems**: HDFS and YARN at the bottom, execution engines above them, query and scripting layers above those, and coordination, ingestion, workflow and governance services around the edge.

![Hadoop ecosystem layered view](images/fig-stack-layers.png)
*Figure 3.1 — Layered view of the ecosystem (original).*

The widely circulated "logo map" below shows how many projects orbit the core. It is useful as an inventory, but note it is a **2016 snapshot**: several of its projects have since been retired, merged or superseded.

![Hadoop ecosystem logo map](images/hadoop-ecosystem-map.png)
*Figure 3.2 — Hadoop ecosystem map, © 2016 Jonghee Jeon ([\[100\]](http://1004jonghee.tistory.com "Hadoop ecosystem map, (c) 2016 Jonghee Jeon (supplied by the project maintainers)")); reproduced with credit as supplied by the project maintainers. Rights remain with the author.*

## Taxonomy by function

| Function | Representative projects | Role |
|---|---|---|
| **Storage** | HDFS [\[27\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html "HDFS Architecture (3.2.1)"), Ozone [\[53\]](https://ozone.apache.org "Apache Ozone") | Distributed file/object storage |
| **Resource management** | YARN [\[33\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-yarn/hadoop-yarn-site/YARN.html "YARN Architecture (3.2.1)") (alternatives: Kubernetes, Mesos) | Allocate CPU/memory/GPUs to applications |
| **Batch engines** | MapReduce [\[35\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html "MapReduce Tutorial (3.2.1)"), Tez [\[65\]](https://doi.org/10.1145/2723372.2742790 "Saha et al. Apache Tez. SIGMOD 2015"), Spark [\[66\]](https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/zaharia "Zaharia et al. Resilient Distributed Datasets. NSDI 2012") | Execute distributed jobs |
| **Streaming** | Flink [\[52\]](https://flink.apache.org "Apache Flink"), Kafka [\[51\]](https://kafka.apache.org "Apache Kafka"), Spark streaming | Continuous ingestion and processing |
| **SQL and query** | Hive [\[64\]](https://doi.org/10.14778/1687553.1687609 "Thusoo et al. Hive: a warehousing solution over a map-reduce framework. VLDB 2009"), Trino [\[56\]](https://trino.io "Trino"), Impala, Drill | SQL over files and tables |
| **NoSQL / serving** | HBase [\[68\]](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/ "Chang et al. Bigtable. OSDI 2006") | Low-latency random access |
| **Metadata and tables** | Hive Metastore [\[39\]](https://hive.apache.org/docs/latest/admin/adminmanual-metastore-administration/ "Hive Metastore Administration"), Iceberg [\[54\]](https://iceberg.apache.org "Apache Iceberg"), Hudi [\[55\]](https://hudi.apache.org "Apache Hudi") | Schemas, snapshots, ACID |
| **Coordination** | ZooKeeper [\[69\]](https://www.usenix.org/conference/usenix-atc-10/zookeeper-wait-free-coordination-internet-scale-systems "Hunt et al. ZooKeeper: Wait-free Coordination for Internet-scale Systems. USENIX ATC 2010") | Leader election, locks, configuration |
| **Workflow** | Oozie, Airflow [\[58\]](https://airflow.apache.org "Apache Airflow") | Schedule and orchestrate jobs |
| **Security and governance** | Kerberos, Ranger [\[57\]](https://ranger.apache.org "Apache Ranger") | Authentication, authorisation, audit |
| **Operations** | Ambari and vendor managers | Provision, monitor, upgrade |

## Core vs ecosystem — what "Hadoop" means

- **Apache Hadoop** the project is **HDFS, YARN, MapReduce and Hadoop Common** (plus cloud connectors), released together [\[24\]](https://hadoop.apache.org/releases.html "Apache Hadoop releases").
- **The Hadoop ecosystem** is the broader set of independent Apache and non-Apache projects that run on or beside it. They have their own release cadences and compatibility matrices — for instance HBase documents which Hadoop versions it supports [\[50\]](https://hbase.apache.org/docs/configuration/basic-prerequisites/ "Apache HBase basic prerequisites (Hadoop compatibility)").
- **Distributions** historically bundled compatible sets; the Hadoop site notes third parties distribute products that include Hadoop [\[24\]](https://hadoop.apache.org/releases.html "Apache Hadoop releases").

## In the lab

The lab covers HDFS, YARN, MapReduce, Hive (with a PostgreSQL-backed Metastore) and Spark; Trino and Spark-on-YARN are implemented and awaiting live evidence; HBase, ZooKeeper, Kafka/NiFi, HA and Kerberos are on the roadmap ([Ch15](Ch15-Roadmap-and-Testing-Model)) [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").

## Questions and answers

<details><summary><b>Q1.</b> Is Spark part of Apache Hadoop?</summary>

No — it is a separate Apache project that runs on YARN and uses Hadoop client libraries ([Ch08](Ch08-Spark-and-Hadoop)).
</details>

<details><summary><b>Q2.</b> Why must component versions be chosen together?</summary>

Each project releases independently; for example HBase publishes a Hadoop compatibility matrix [\[50\]](https://hbase.apache.org/docs/configuration/basic-prerequisites/ "Apache HBase basic prerequisites (Hadoop compatibility)"), and the lab warns against pairing its Hadoop 3.2.1 baseline with an arbitrary newer HBase [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").
</details>

<details><summary><b>Q3.</b> Which layer would you replace first when moving to the cloud?</summary>

Usually storage (HDFS → object store via Hadoop connectors) and the resource manager (YARN → Kubernetes), while keeping the metadata layer — see [Ch11](Ch11-Architecture-Evolution).
</details>

<details><summary><b>Q4.</b> Why is the 2016 map still useful?</summary>

It names the functional roles (ingestion, coordination, workflow, SQL, NoSQL) that persist, even where specific products changed.
</details>

<details><summary><b>Q5.</b> What is the difference between a table format and the Metastore?</summary>

The Metastore is a catalog of table definitions and locations; a table format (Iceberg, Hudi) adds snapshot, commit and schema-evolution semantics over the files themselves ([Ch10](Ch10-Beyond-the-Core)).
</details>

## Further reading

- [\[24\]](https://hadoop.apache.org/releases.html "Apache Hadoop releases") · [\[36\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-common/ClusterSetup.html "Hadoop Cluster Setup (3.2.1)") · [\[49\]](https://hbase.apache.org/docs/single-page/ "Apache HBase reference guide") · [\[38\]](https://hive.apache.org/docs/latest/admin/adminmanual/ "Hive Administrator's Manual")

---
[◀ Ch02 · Hadoop Foundations](Ch02-Hadoop-Foundations) · [🏠 Home](Home) · [Ch04 · HDFS ▶](Ch04-HDFS)
