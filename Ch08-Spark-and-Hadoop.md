# Ch08 · Spark and Hadoop

[◀ Ch07 · Hive and the Metastore](Ch07-Hive-and-Metastore) · [🏠 Home](Home) · [Ch09 · Spark vs MapReduce ▶](Ch09-Spark-vs-MapReduce)

---

## Is Spark part of Hadoop?

A common phrasing is "Spark was adopted by the latest Hadoop architectures". The precise picture is different, and it matters for design:

- **Spark is a separate Apache project**, not a Hadoop module; the Hadoop 3.5.0 release notes cover HDFS, YARN, MapReduce and cloud connectors, not Spark [\[25\]](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html "Apache Hadoop 3.5.0 release notes").
- **Spark depends on Hadoop's client libraries** for HDFS and YARN, and its downloads are pre-packaged for popular Hadoop versions [\[41\]](https://spark.apache.org/docs/4.1.1 "Apache Spark 4.1.1 documentation").
- **Spark supports three cluster managers** — Standalone, Hadoop YARN and Kubernetes [\[41\]](https://spark.apache.org/docs/4.1.1 "Apache Spark 4.1.1 documentation") — and has supported YARN since 0.6.0 [\[43\]](https://spark.apache.org/docs/latest/running-on-yarn "Running Spark on YARN (latest)").
- **In practice the combination dominates.** Uber reports over 400,000 Spark applications and 2 million Presto queries per day observed across HDFS and cloud storage, plus 6.7 million YARN containers per day [\[84\]](https://www.uber.com/blog/i-o-observability-for-ubers-massive-petabyte-scale-data-lake/ "Uber: I/O Observability for Uber's Massive Petabyte-Scale Data Lake (2025)").

So Hadoop did not "absorb" Spark: the ecosystem **converged on Spark as the default compute engine over Hadoop storage and scheduling**, while the projects release independently — which creates friction.

> **Java version gap.** Spark's YARN page notes that Hadoop did not support Java 17 as of 3.4.1 while Spark requires at least Java 17 since 4.0.0, so a different JDK must be configured for Spark applications [\[42\]](https://spark.apache.org/docs/4.0.1/running-on-yarn.html "Running Spark on YARN (4.0.1)").

![Spark architecture](images/fig-spark-architecture.png)
*Figure 8.1 — Spark architecture and its Hadoop touch-points (original).*

## Spark architecture

- **Driver** — runs `main()`, builds the DAG, schedules tasks.
- **Executors** — JVM processes that run tasks and cache data.
- **Cluster manager** — allocates executors (Standalone master, YARN RM or Kubernetes).
- **Deploy modes on YARN** — *client* (driver on the submitting machine) or *cluster* (driver in the ApplicationMaster) [\[43\]](https://spark.apache.org/docs/latest/running-on-yarn "Running Spark on YARN (latest)").
- **Spark Connect** — thin-client protocol for running Spark applications remotely [\[41\]](https://spark.apache.org/docs/4.1.1 "Apache Spark 4.1.1 documentation").

## RDDs, DAGs and lineage

The **Resilient Distributed Dataset** is a read-only, partitioned collection built by coarse-grained transformations; lost partitions are recomputed from **lineage** rather than restored from replicas [\[66\]](https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/zaharia "Zaharia et al. Resilient Distributed Datasets. NSDI 2012"). The authors state that in-memory data can improve performance by an order of magnitude for iterative and interactive workloads and that RDDs can express MapReduce, SQL and Pregel-style models [\[66\]](https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/zaharia "Zaharia et al. Resilient Distributed Datasets. NSDI 2012").

```mermaid
flowchart LR
    A[textFile<br/>HadoopRDD] -->|narrow: flatMap| B[words]
    B -->|narrow: map| C[(word,1)]
    C -->|wide: reduceByKey<br/>SHUFFLE| D[counts]
    D --> E[saveAsTextFile]
```
*Figure 8.2 — WordCount DAG; the shuffle splits the job into two stages (original).*

- **Narrow dependency** — each child partition depends on a bounded set of parents; pipelined within a stage.
- **Wide dependency** — requires a shuffle; stage boundary.
- **DataFrames and Spark SQL** add the Catalyst optimizer [\[67\]](https://doi.org/10.1145/2723372.2742797 "Armbrust et al. Spark SQL: Relational Data Processing in Spark. SIGMOD 2015").

## Integration points

| Hadoop piece | How Spark uses it |
|---|---|
| HDFS | Input/output via the Hadoop `FileSystem` API (`hdfs://`) |
| YARN | `--master yarn`; executors run in YARN containers [\[45\]](https://spark.apache.org/docs/3.0.0/running-on-yarn.html "Spark 3.0.0: Running on YARN") |
| Hive Metastore | Shared catalog for tables ([Ch07](Ch07-Hive-and-Metastore)) |
| Kerberos | Security on YARN is documented by Spark [\[42\]](https://spark.apache.org/docs/4.0.1/running-on-yarn.html "Running Spark on YARN (4.0.1)") |
| Cloud connectors | S3A/ABFS/GCS connectors; 3.5.0 adds a GCS `FileSystem` [\[25\]](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html "Apache Hadoop 3.5.0 release notes") |

## In the lab

- Spark first ran as a **standalone master plus workers** (`bde2020/spark-master:3.0.0-hadoop3.2`) [\[2\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/README.md "Repository README") [\[23\]](https://github.com/big-data-europe/docker-spark "Big Data Europe: docker-spark") [\[44\]](https://spark.apache.org/docs/3.0.0/spark-standalone.html "Spark 3.0.0: Standalone Mode"). That validated *Spark ↔ HDFS interoperability* and *result equality with MapReduce* [\[7\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38378261106 "Actions run 38378261106 (core, Hive, standalone Spark)").
- `scripts/run-spark-job.sh` checks the master's REST API for the expected `ALIVE` workers, submits PySpark, checks `_SUCCESS` and compares normalised output with MapReduce.
- Two kinds of evidence are kept: a *scheduling probe* and the **hosts that processed actual WordCount partitions**. The scale profile asserts at least two distinct hosts processed real input [\[3\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/VALIDATION.md "Validation evidence (docs/VALIDATION.md)") [\[10\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38383224133 "Actions run 38383224133 (scale, passed)").
- The **`spark-yarn`** profile (implemented, awaiting live evidence) uses `spark-submit` through YARN and compares HDFS output with a MapReduce baseline [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)") [\[46\]](https://spark.apache.org/docs/3.0.0/submitting-applications.html "Spark 3.0.0: Submitting Applications").

## Questions and answers

<details><summary><b>Q1.</b> Is Spark bundled in Apache Hadoop 3.x?</summary>

No. It is a separate project that uses Hadoop client libraries and can run on YARN; vendor distributions may bundle both, but that is packaging.
</details>

<details><summary><b>Q2.</b> What is the practical consequence of the Java 17 gap?</summary>

For Spark 4.x on YARN with Hadoop ≤ 3.4.1 you must provide a different JDK for Spark applications; plan upgrades of both stacks together [\[42\]](https://spark.apache.org/docs/4.0.1/running-on-yarn.html "Running Spark on YARN (4.0.1)").
</details>

<details><summary><b>Q3.</b> How does Spark recover a lost partition without replication?</summary>

By recomputing it from lineage, starting from stable storage such as HDFS [\[66\]](https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/zaharia "Zaharia et al. Resilient Distributed Datasets. NSDI 2012").
</details>

<details><summary><b>Q4.</b> How many stages in <code>map → filter → reduceByKey</code>?</summary>

Two: `map` and `filter` are pipelined (narrow); `reduceByKey` introduces a shuffle.
</details>

<details><summary><b>Q5.</b> The standalone Spark test passes. Does that show Spark works on YARN?</summary>

No. It shows Spark reads HDFS and matches MapReduce output; Spark-on-YARN is a separate profile awaiting live evidence.
</details>

<details><summary><b>Q6.</b> Why record "hosts that processed actual input" instead of "workers registered"?</summary>

Registration proves membership, not participation; data-path evidence prevents over-claiming parallelism.
</details>

## Further reading

- [\[41\]](https://spark.apache.org/docs/4.1.1 "Apache Spark 4.1.1 documentation") · [\[43\]](https://spark.apache.org/docs/latest/running-on-yarn "Running Spark on YARN (latest)") · [\[66\]](https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/zaharia "Zaharia et al. Resilient Distributed Datasets. NSDI 2012") · [\[67\]](https://doi.org/10.1145/2723372.2742797 "Armbrust et al. Spark SQL: Relational Data Processing in Spark. SIGMOD 2015") · [\[44\]](https://spark.apache.org/docs/3.0.0/spark-standalone.html "Spark 3.0.0: Standalone Mode")

---
[◀ Ch07 · Hive and the Metastore](Ch07-Hive-and-Metastore) · [🏠 Home](Home) · [Ch09 · Spark vs MapReduce ▶](Ch09-Spark-vs-MapReduce)
