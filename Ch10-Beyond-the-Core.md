# Ch10 · Beyond the Core

[◀ Ch09 · Spark vs MapReduce](Ch09-Spark-vs-MapReduce) · [🏠 Home](Home) · [Ch11 · Architecture Evolution ▶](Ch11-Architecture-Evolution)

---

## Component map

Beyond HDFS, YARN and the engines, production platforms rely on table formats, object stores, low-latency stores, coordination, security and operations tooling.

| Component | What it does | Reference |
|---|---|---|
| **HBase** | Wide-column, low-latency random read/write store on HDFS, modelled on Bigtable | [\[49\]](https://hbase.apache.org/docs/single-page/ "Apache HBase reference guide") [\[68\]](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/ "Chang et al. Bigtable. OSDI 2006") |
| **ZooKeeper** | Coordination: leader election, configuration, locks | [\[69\]](https://www.usenix.org/conference/usenix-atc-10/zookeeper-wait-free-coordination-internet-scale-systems "Hunt et al. ZooKeeper: Wait-free Coordination for Internet-scale Systems. USENIX ATC 2010") |
| **Kafka** | Distributed log for streaming ingest | [\[51\]](https://kafka.apache.org "Apache Kafka") |
| **Flink** | Stateful stream and batch processing | [\[52\]](https://flink.apache.org "Apache Flink") |
| **Ozone** | Hadoop-compatible object store designed to scale past NameNode limits | [\[53\]](https://ozone.apache.org "Apache Ozone") |
| **Iceberg / Hudi / Delta** | Open table formats: snapshots, ACID, schema evolution, upserts | [\[54\]](https://iceberg.apache.org "Apache Iceberg") [\[55\]](https://hudi.apache.org "Apache Hudi") |
| **Trino / Presto** | Interactive distributed SQL over many sources | [\[56\]](https://trino.io "Trino") |
| **Ranger / Kerberos** | Authorisation and strong authentication | [\[57\]](https://ranger.apache.org "Apache Ranger") |
| **Airflow / Oozie** | Workflow orchestration | [\[58\]](https://airflow.apache.org "Apache Airflow") |

## Storage and table formats

- **Table formats as the new "Hive tables".** LinkedIn's **OpenHouse** control plane manages tables persisted on HDFS in Iceberg format, with Spark, Trino and Flink as engines, and reports reliability gains over the Hive table format [\[88\]](https://engineering.linkedin.com/blog/2023/taking-charge-of-tables--introducing-openhouse-for-big-data-mana "LinkedIn: Introducing OpenHouse (2023)").
- **Hudi at exabyte scale.** ByteDance describes an exabyte-level lake on Apache Hudi for recommendation, including feature engineering and model training [\[93\]](https://hudi.apache.org/blog/2021/09/01/building-eb-level-data-lake-using-hudi-at-bytedance "Apache Hudi blog: Building an ExaByte-level Data Lake Using Apache Hudi at ByteDance").
- **Mixed engines.** Uber states that Presto accounts for more than half of access to HDFS (2018) [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)"): "Hadoop storage" is often queried by non-Hadoop engines.
- **Workload isolation.** Uber moved HBase to its own HDFS cluster away from YARN and Presto traffic, cutting HBase restart times from hours to minutes [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)").
- **Lakehouse.** The CIDR 2021 paper frames open file and table formats on cheap storage as a replacement for separate warehouse and lake [\[70\]](https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf "Armbrust et al. Lakehouse. CIDR 2021").
- **Cloud connectors.** Hadoop 3.4.0 moved S3A to AWS SDK v2 [\[26\]](https://hadoop.apache.org/docs/r3.4.0/ "Apache Hadoop 3.4.0 documentation"); 3.5.0 adds a GCS `FileSystem` and removes the WASB client [\[25\]](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html "Apache Hadoop 3.5.0 release notes").

## Security and operations

- **Kerberos** is the standard Hadoop authentication mechanism; Spark's YARN page has a dedicated section on it [\[42\]](https://spark.apache.org/docs/4.0.1/running-on-yarn.html "Running Spark on YARN (4.0.1)"). The lab does not test it yet [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").
- **Operations at scale** are a product in themselves: Uber's *Hadoop Manager* gates critical operations on safety checks such as no missing or under-replicated blocks [\[82\]](https://www.uber.com/blog/hadoop-container-blog/ "Uber: Containerizing Apache Hadoop Infrastructure at Uber (2021)"); its HDFS balancer work addresses uneven DataNode utilisation across tens of clusters [\[83\]](https://www.uber.com/blog/balancing-hdfs-datanodes-in-the-uber-datalake/ "Uber: Balancing HDFS DataNodes in the Uber DataLake (2024)"); LinkedIn built a rolling-upgrade framework with a success rate above 99 % [\[87\]](https://engineering.linkedin.com/blog/2023/deployment-of-exabyte-backed-big-data-components "LinkedIn: Deployment of Exabyte-Backed Big Data Components (2023)").
- **Compatibility discipline.** HBase publishes a Hadoop support matrix; the lab's baseline (Hadoop 3.2.1) must not be paired with an arbitrary newer HBase [\[50\]](https://hbase.apache.org/docs/configuration/basic-prerequisites/ "Apache HBase basic prerequisites (Hadoop compatibility)") [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").

## In the lab

The README's extension recipe: add a Compose overlay, define readiness beyond health checks, write a deterministic harness, add a profile, add parser regression tests, collect diagnostics and document the evidence level honestly [\[2\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/README.md "Repository README") [\[19\]](https://docs.docker.com/compose/how-tos/startup-order "Docker Docs: Compose startup order and healthchecks"). HBase/ZooKeeper, Kafka/NiFi ingestion and Kerberos are roadmap phases ([Ch15](Ch15-Roadmap-and-Testing-Model)).

## Questions and answers

<details><summary><b>Q1.</b> What do table formats add that plain Hive tables lack?</summary>

Atomic commits, snapshots and time travel, schema and partition evolution and safer concurrent writes over immutable files [\[88\]](https://engineering.linkedin.com/blog/2023/taking-charge-of-tables--introducing-openhouse-for-big-data-mana "LinkedIn: Introducing OpenHouse (2023)").
</details>

<details><summary><b>Q2.</b> Why isolate HBase on a separate HDFS cluster?</summary>

Its latency-sensitive workload suffered when sharing with YARN and Presto traffic; isolation improved stability [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)").
</details>

<details><summary><b>Q3.</b> Is Ozone a drop-in HDFS replacement?</summary>

Not automatically: it is Hadoop-compatible but migration needs validation of engines, throughput and operations — which an overlay-based lab profile can help de-risk.
</details>

<details><summary><b>Q4.</b> Which ecosystem pieces does the lab cover today?</summary>

HDFS, YARN, MapReduce, Hive and standalone Spark are proven; Spark-on-YARN and Trino are implemented and pending; HBase, ZooKeeper-based HA, Kafka, Ozone, table formats and security are future work.
</details>

<details><summary><b>Q5.</b> Why do table formats matter for AI workloads?</summary>

Training and feature pipelines need consistent snapshots and incremental reads [\[93\]](https://hudi.apache.org/blog/2021/09/01/building-eb-level-data-lake-using-hudi-at-bytedance "Apache Hudi blog: Building an ExaByte-level Data Lake Using Apache Hudi at ByteDance").
</details>

## Further reading

- [\[88\]](https://engineering.linkedin.com/blog/2023/taking-charge-of-tables--introducing-openhouse-for-big-data-mana "LinkedIn: Introducing OpenHouse (2023)") · [\[93\]](https://hudi.apache.org/blog/2021/09/01/building-eb-level-data-lake-using-hudi-at-bytedance "Apache Hudi blog: Building an ExaByte-level Data Lake Using Apache Hudi at ByteDance") · [\[70\]](https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf "Armbrust et al. Lakehouse. CIDR 2021") · [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)") · [\[82\]](https://www.uber.com/blog/hadoop-container-blog/ "Uber: Containerizing Apache Hadoop Infrastructure at Uber (2021)") · [\[83\]](https://www.uber.com/blog/balancing-hdfs-datanodes-in-the-uber-datalake/ "Uber: Balancing HDFS DataNodes in the Uber DataLake (2024)") · [\[87\]](https://engineering.linkedin.com/blog/2023/deployment-of-exabyte-backed-big-data-components "LinkedIn: Deployment of Exabyte-Backed Big Data Components (2023)")

---
[◀ Ch09 · Spark vs MapReduce](Ch09-Spark-vs-MapReduce) · [🏠 Home](Home) · [Ch11 · Architecture Evolution ▶](Ch11-Architecture-Evolution)
