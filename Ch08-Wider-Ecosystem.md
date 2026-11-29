# Ch08 · The Wider Hadoop Ecosystem

[Home](Home) · Prev: [Ch07](Ch07-Spark-vs-MapReduce) · Next: [Ch09 Architecture evolution](Ch09-Architecture-Evolution)

## Component map

```mermaid
flowchart TB
    subgraph Ingest
      KAFKA[Kafka] 
      FLINK[Flink / Spark Streaming]
    end
    subgraph Compute
      SPARK[Spark] --- HIVE[Hive / Tez] --- TRINO[Trino / Presto]
    end
    subgraph Meta[Metadata and tables]
      HMS[Hive Metastore] --- ICE[Iceberg] --- HUDI[Hudi] --- DELTA[Delta Lake]
    end
    subgraph Store[Storage]
      HDFS[HDFS] --- OZONE[Ozone] --- OBJ[Object stores via S3A / ABFS / GCS]
    end
    subgraph Coord[Coordination and serving]
      ZK[ZooKeeper] --- HBASE[HBase]
    end
    subgraph Ops[Security and ops]
      KRB[Kerberos] --- RANGER[Ranger] --- ORCH[Oozie / Airflow]
    end
    Ingest --> Compute --> Meta --> Store
    Coord --- Store
```
*Figure 8.1 — Original conceptual map; boundaries between layers are fuzzy in real deployments.*

| Component | What it does | Project / docs |
|---|---|---|
| **HBase** | Wide-column, low-latency random read/write store on HDFS (modelled on Bigtable, OSDI 2006 **[B]**) | <https://hbase.apache.org> |
| **ZooKeeper** | Coordination: leader election, configuration, locks (USENIX ATC 2010 **[B]**) | <https://zookeeper.apache.org> |
| **Kafka** | Distributed log for streaming ingest | <https://kafka.apache.org> |
| **Flink** | Stateful stream/batch processing | <https://flink.apache.org> |
| **Ozone** | Hadoop-compatible object store designed to scale past HDFS's NameNode limits | <https://ozone.apache.org> |
| **Iceberg / Hudi / Delta** | Open **table formats** over files: snapshots, ACID, schema evolution, upserts | <https://iceberg.apache.org> · <https://hudi.apache.org> |
| **Trino / Presto** | Interactive distributed SQL over many sources | <https://trino.io> |
| **Ranger / Kerberos** | Authorisation and strong authentication | <https://ranger.apache.org> |
| **Oozie / Airflow** | Workflow orchestration (Spark docs mention launching with Oozie **[V]**) | <https://airflow.apache.org> |

## Storage and table formats

- **Table formats as the new "Hive tables".** LinkedIn's **OpenHouse** control plane manages tables that are *persisted on HDFS in Iceberg format*, with Spark, Trino and Flink as engines **[V]**. They say Iceberg improves reliability of tables on HDFS compared with the Hive table format **[V]**.
- **Hudi at exabyte scale.** ByteDance describes an exabyte-level lake built on Apache Hudi for recommendation, including feature engineering and model training workloads **[V]**.
- **Mixed engines.** Uber states that **Presto accounts for more than half of access to HDFS** in its 2018 post **[V]** — a reminder that "Hadoop storage" is often queried by non-Hadoop engines.
- **Workload isolation.** Uber separated its HBase onto its own HDFS cluster, away from YARN and Presto traffic, reducing HBase restart times from hours to minutes **[V]**.
- **Lakehouse concept.** *Lakehouse: A New Generation of Open Platforms…* (CIDR 2021) **[B]** frames open file/table formats on cheap storage as a replacement for separate warehouse + lake.
- **Cloud connectors.** Hadoop 3.4.0 upgraded the S3A connector to AWS SDK v2 **[V]**; 3.5.0 adds a GCS `FileSystem` and removes the WASB client **[V]**.

## Security and operations

- **Kerberos** is the standard Hadoop authentication mechanism; Spark's YARN docs devote a section to it **[V]**. The sandbox does **not** test it (README **[V]**).
- **Operations at scale** are a product in themselves: Uber built *Hadoop Manager* with safety checks (no missing/under-replicated blocks, balanced DataNodes) before critical operations **[V]**; LinkedIn built a rolling-upgrade framework with a >99 % success rate **[V]**; Uber's **HDFS balancer** post discusses balancing DataNodes across tens of clusters **[V]**.

## In this repository

README guidance for extending the framework: add a Compose **overlay** (e.g., `docker-compose.ozone.yml`), define readiness beyond health checks, write a deterministic harness, add a profile, add parser regression tests, collect diagnostics, and **document the evidence level honestly** **[V]**. See backlog in [Ch10](Ch10-Simulation-Strategy#next-experiments).

## Questions and answers

<details><summary><b>Q1.</b> What problem do table formats like Iceberg solve that plain Hive tables don't?</summary>

Atomic commits, snapshots/time travel, schema and partition evolution and safer concurrent writes on top of immutable files. LinkedIn cites reliability improvements on HDFS **[V]**.
</details>

<details><summary><b>Q2.</b> Why would Uber isolate HBase on a separate HDFS cluster?</summary>

HBase's latency-sensitive workload suffered when sharing a cluster with YARN and Presto; isolation made HBase more stable and cut restart time from hours to minutes **[V]**.
</details>

<details><summary><b>Q3.</b> Is Ozone a drop-in replacement for HDFS?</summary>

Not automatically. It is Hadoop-compatible and aims to scale beyond NameNode limits, but migration needs validation of engines, throughput and operations — exactly what an overlay-based test profile could help prove.
</details>

<details><summary><b>Q4.</b> Which ecosystem pieces does the repo cover today?</summary>

HDFS, YARN, MapReduce, Hive (HS2 + Metastore on PostgreSQL), and standalone Spark. Not HBase, ZooKeeper-based HA, Kafka, Flink, Ozone, table formats or security.
</details>

<details><summary><b>Q5.</b> Why does the table-format layer matter for AI workloads?</summary>

Training and feature pipelines need consistent snapshots, upserts and incremental reads; ByteDance describes lake use for feature engineering and model training **[V]**.
</details>

## Sources

- Uber HDFS scaling (2018) **[V]** — <https://www.uber.com/blog/scaling-hdfs/>
- Uber, *Containerizing Apache Hadoop Infrastructure* (2021) **[V]** — <https://www.uber.com/blog/hadoop-container-blog/>
- Uber, *Balancing HDFS DataNodes in the Uber DataLake* (2024) **[V]** — <https://www.uber.com/blog/balancing-hdfs-datanodes-in-the-uber-datalake/>
- LinkedIn, *Introducing OpenHouse* (2023) **[V]** — <https://engineering.linkedin.com/blog/2023/taking-charge-of-tables--introducing-openhouse-for-big-data-mana>
- LinkedIn, *Deployment of Exabyte-Backed Big Data Components* (2023) **[V]** — <https://engineering.linkedin.com/blog/2023/deployment-of-exabyte-backed-big-data-components>
- Apache Hudi, *Building an ExaByte-level Data Lake Using Apache Hudi at ByteDance* **[V]** — <https://hudi.apache.org/blog/2021/09/01/building-eb-level-data-lake-using-hudi-at-bytedance>
- Armbrust et al., *Lakehouse*, CIDR 2021 **[B]** — <https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf>
- Chang et al., *Bigtable*, OSDI 2006 **[B]** — <https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/>
- Hunt et al., *ZooKeeper*, USENIX ATC 2010 **[B]** — <https://www.usenix.org/conference/usenix-atc-10/zookeeper-wait-free-coordination-internet-scale-systems>
- Hadoop 3.4.0 / 3.5.0 release notes **[V]**.
