# Ch06 · Spark and Hadoop

[Home](Home) · Prev: [Ch05](Ch05-Hive-and-Metastore) · Next: [Ch07 Spark vs MapReduce](Ch07-Spark-vs-MapReduce)

## Is Spark part of Hadoop?

A common phrasing is "Spark was adopted by the latest Hadoop architectures". The precise picture is different, and it matters for design decisions:

- **Spark is a separate Apache project**, not a Hadoop module. The Apache Hadoop 3.5.0 release notes we read ([release notes](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html) **[V]**) cover HDFS, YARN, MapReduce and cloud connectors — Spark is not among them.
- **Spark depends on Hadoop's client libraries** for HDFS and YARN, and its downloads are pre-packaged for popular Hadoop versions (Spark 4.1.1 docs **[V]**).
- **Spark supports three cluster managers**: Standalone, Hadoop YARN and Kubernetes (Spark 4.1.1 docs **[V]**). YARN support has existed since Spark **0.6.0** **[V]**.
- **In practice the combination dominates**: Spark as the engine, HDFS/YARN (or object stores) as substrate. Uber's 2025 post reports **over 400,000 Spark applications and 2 million Presto queries per day** observed across HDFS and cloud storage **[V]**, and the same post describes 6.7 million YARN containers per day **[V]**.

So Hadoop did not "absorb" Spark; the ecosystem **converged on Spark as the default compute engine on top of Hadoop storage/scheduling**, and the two projects release on independent cadences — which creates friction:

> **Java version gap (documented):** Spark's YARN page notes *Apache Hadoop does not support Java 17 as of 3.4.1, while Apache Spark requires at least Java 17 since 4.0.0*, so a different JDK must be configured for Spark applications **[V]** ([Running Spark on YARN](https://spark.apache.org/docs/4.0.1/running-on-yarn.html)).

```mermaid
flowchart TB
    subgraph SPARK[Apache Spark project]
      D[Driver] --> E1[Executor]
      D --> E2[Executor]
    end
    subgraph HADOOP[Apache Hadoop project]
      Y[YARN]
      H[HDFS client libs + HDFS]
    end
    subgraph ALT[Other cluster managers]
      SA[Standalone]
      K8[Kubernetes]
    end
    SPARK -->|one of three| Y
    SPARK --> SA
    SPARK --> K8
    SPARK -->|reads/writes| H
```
*Figure 6.1 — Original diagram of Spark's relationship to Hadoop.*

## Spark architecture

- **Driver** — runs `main()`, builds the logical plan/DAG, schedules tasks.
- **Executors** — JVM processes that run tasks and cache data.
- **Cluster manager** — allocates executors (Standalone master, YARN RM, or K8s).
- **Deploy modes on YARN** — *client* (driver on the submitting machine) or *cluster* (driver inside the YARN ApplicationMaster) **[V]**.
- **Spark Connect** — thin client protocol for running Spark client applications anywhere (mentioned in the Spark 4.1.1 docs **[V]**).

## RDDs, DAGs and lineage

The **Resilient Distributed Dataset** is a read-only, partitioned collection built by coarse-grained transformations; lost partitions are recomputed from **lineage** rather than restored from replicas (Zaharia et al., NSDI 2012 **[V]**). The authors state that keeping data in memory can improve performance by an order of magnitude for iterative and interactive workloads **[V]** and that RDDs can express MapReduce, SQL, Pregel and others **[V]**.

```mermaid
flowchart LR
    A[textFile<br/>HadoopRDD] -->|narrow: flatMap| B[words]
    B -->|narrow: map| C[(word,1)]
    C -->|wide: reduceByKey<br/>SHUFFLE| D[counts]
    D --> E[saveAsTextFile]
```
*Figure 6.2 — WordCount DAG. A shuffle (wide dependency) splits the job into two stages.*

- **Narrow dependency** — each child partition depends on a bounded set of parent partitions; pipelined within a stage.
- **Wide dependency** — requires a shuffle; stage boundary.
- **DataFrames/Spark SQL** add the Catalyst optimizer (Armbrust et al., SIGMOD 2015 **[B]**).

## Integration points

| Hadoop piece | How Spark uses it |
|---|---|
| HDFS | Input/output via Hadoop `FileSystem` API (`hdfs://`) |
| YARN | `--master yarn`; executors run in YARN containers; History Server for logs **[V]** |
| Hive Metastore | Shared catalog for tables (Ch05) |
| Kerberos | Security on YARN described in Spark docs **[V]** |
| S3A/ABFS/GCS connectors | Hadoop's cloud connectors (Hadoop 3.5.0 adds a GCS `FileSystem` **[V]**) |

## In this repository

- Spark runs as a **standalone master + worker(s)** (`bde2020/spark-master:3.0.0-hadoop3.2`, Python 3.7.7), **not on YARN** ([README](https://github.com/anuxlab/hadoop-gha-sandbox#compatibility-and-versions) **[V]**). This is an honest and important limit: the repo validates *Spark ↔ HDFS interoperability* and *result equality with MapReduce*, not the *Spark-on-YARN* integration used in many production clusters.
- `scripts/run-spark-job.sh` checks the master's REST API for the expected number of `ALIVE` workers, submits PySpark, checks HDFS `_SUCCESS` and compares normalised output with MapReduce.
- It records **two kinds of evidence**: a *scheduling probe* (`/test/spark-worker-hosts`) and the **hosts that processed actual WordCount partitions** (`/test/spark-wordcount-worker-hosts`). The scale profile asserts at least two distinct hosts processed real input **[V]**.
- **Suggested next profile:** `spark-on-yarn` (same Compose base, `spark-submit --master yarn`) — see [Ch10](Ch10-Simulation-Strategy#next-experiments).

## Questions and answers

<details><summary><b>Q1.</b> Is Spark bundled in Apache Hadoop 3.x?</summary>

No. Spark is a separate Apache project that uses Hadoop client libraries and can run on YARN. Vendor distributions may bundle both, but that is packaging, not the Apache Hadoop project.
</details>

<details><summary><b>Q2.</b> What is the practical consequence of the Java 17 gap?</summary>

For Spark 4.x on a YARN cluster running Hadoop ≤ 3.4.1, you must provide a different JDK for Spark applications; plan upgrades of both stacks together.
</details>

<details><summary><b>Q3.</b> How does Spark recover from a lost partition without replication?</summary>

It recomputes the partition from its lineage of transformations, starting from stable storage (e.g., HDFS).
</details>

<details><summary><b>Q4.</b> In `rdd.map(f).filter(g).reduceByKey(h)`, how many stages?</summary>

Two: `map` and `filter` are narrow (pipelined); `reduceByKey` introduces a shuffle boundary.
</details>

<details><summary><b>Q5.</b> The repo's Spark test passes. Does that show Spark works on YARN in your cluster?</summary>

No — the repo uses Spark Standalone. It shows Spark can read HDFS data and produce results identical to MapReduce, in that image set.
</details>

<details><summary><b>Q6.</b> Why record "hosts that processed actual input" rather than "workers registered"?</summary>

Registration proves membership, not participation. Data-path evidence prevents over-claiming parallelism (the README calls this out explicitly).
</details>

## Sources

- Spark 4.1.1 docs overview **[V]** — <https://spark.apache.org/docs/4.1.1>
- Running Spark on YARN (4.0.1) **[V]** — <https://spark.apache.org/docs/4.0.1/running-on-yarn.html>
- Zaharia et al., RDDs, NSDI 2012 **[V]** — <https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/zaharia>
- Armbrust et al., *Spark SQL*, SIGMOD 2015 **[B]** — <https://doi.org/10.1145/2723372.2742797>
- Uber, *I/O Observability…* (2025) **[V]** — <https://www.uber.com/blog/i-o-observability-for-ubers-massive-petabyte-scale-data-lake/>
- Hadoop 3.5.0 release notes **[V]** — <https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html>
- Repository README **[V]**.
