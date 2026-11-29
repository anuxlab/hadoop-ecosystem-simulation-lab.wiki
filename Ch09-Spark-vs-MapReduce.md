# Ch09 · Spark vs MapReduce

[◀ Ch08 · Spark and Hadoop](Ch08-Spark-and-Hadoop) · [🏠 Home](Home) · [Ch10 · Beyond the Core ▶](Ch10-Beyond-the-Core)

---

## Side-by-side comparison

![Iterative processing](images/fig-spark-vs-mapreduce.png)
*Figure 9.1 — Where intermediate data lives decides the cost of each additional pass (original).*

| Dimension | Hadoop MapReduce | Apache Spark |
|---|---|---|
| **Execution model** | Fixed map → shuffle → reduce; multi-stage logic is a chain of jobs [\[35\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html "MapReduce Tutorial (3.2.1)") | General DAG of stages; narrow operations pipelined [\[66\]](https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/zaharia "Zaharia et al. Resilient Distributed Datasets. NSDI 2012") |
| **Intermediate data** | Map output on local disk; job output written to HDFS before the next job | Shuffle files on local disk; datasets can be **cached in memory** |
| **Iterative algorithms** | Re-read input every iteration | Cache the working set once |
| **Interactive use** | High job start-up latency | Shells, notebooks, cached queries |
| **Fault tolerance** | Re-execute failed tasks; output durable in HDFS | Recompute lost partitions from **lineage**; checkpointing available [\[66\]](https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/zaharia "Zaharia et al. Resilient Distributed Datasets. NSDI 2012") |
| **APIs** | Java `Mapper`/`Reducer` (+ streaming) | Scala, Java, Python, R, SQL, DataFrames [\[41\]](https://spark.apache.org/docs/4.1.1 "Apache Spark 4.1.1 documentation") |
| **Libraries** | External (Hive, Pig, Mahout…) | Built-in SQL, MLlib, streaming, graph; RDDs can express MapReduce, SQL, Pregel [\[66\]](https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/zaharia "Zaharia et al. Resilient Distributed Datasets. NSDI 2012") |
| **Resource manager** | YARN | Standalone, YARN or Kubernetes [\[41\]](https://spark.apache.org/docs/4.1.1 "Apache Spark 4.1.1 documentation") |
| **Typical sweet spot** | Large, simple, one-pass batch | Multi-stage ETL, iterative ML, SQL analytics, interactive |

## Mathematics

### Iterative workload cost

Let one pass cost $T_r$ to read from HDFS, $T_c$ to compute and $T_w$ to write back with replication. For $I$ iterations:

$$
T_{\text{MR}}=I\,(T_r+T_c+T_w)
$$

With Spark caching the working set once and in-memory compute $T_c'$:

$$
T_{\text{Spark}}=T_r+I\,T_c'
$$

$$
\frac{T_{\text{MR}}}{T_{\text{Spark}}}=\frac{I\,(T_r+T_c+T_w)}{T_r+I\,T_c'}\ \xrightarrow{\,I\to\infty\,}\ \frac{T_r+T_c+T_w}{T_c'}
$$

*Illustration (derived):* $T_r=60$, $T_c=30$, $T_w=30$, $T_c'=20$ s and $I=10$ give $1200$ s versus $60+200=260$ s, about **4.6×**. If a job is CPU-bound ($T_r,T_w$ small) the benefit shrinks.

### PageRank as the canonical iterative job

$$
\mathbf r^{(t+1)}=\frac{1-d}{N}\mathbf 1+d\,M\,\mathbf r^{(t)}
$$

Each iteration joins and aggregates over the same link graph — the "reuse a working set" pattern that RDD caching targets [\[66\]](https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/zaharia "Zaharia et al. Resilient Distributed Datasets. NSDI 2012").

### Lineage recovery vs replication

Lineage costs recomputation of ancestors on failure; replication costs $(r-1)\times$ extra writes up front. Lineage wins when failures are rare relative to the cost of replicating every intermediate; long lineages are shortened by **checkpointing**.

## Benchmark evidence

**Daytona GraySort (100 TB).** Databricks reported **23 minutes on 206 machines** for Spark against the previous Hadoop MapReduce record of **72 minutes on 2,100 machines** [\[98\]](https://www.databricks.com/blog/2014/11/05/spark-officially-sets-a-new-record-in-large-scale-sorting.html "Databricks: Spark Officially Sets a New Record in Large-Scale Sorting (2014)"); the Spark project announced the win [\[47\]](https://spark.apache.org/news/spark-wins-daytona-gray-sort-100tb-benchmark "Spark wins Daytona Gray Sort 100TB Benchmark").

| | Hadoop MR record | Spark |
|---|---|---|
| Data | 102.5 TB | 100 TB |
| Time | 72 min | 23 min |
| Nodes | 2,100 | 206 |
| Cores | 50,400 | 6,592 |
| Rate per node | 0.67 GB/min | 20.7 GB/min |

How to read it responsibly:

1. The result is **vendor-authored** (ratified by the benchmark committee); the Hadoop record dates from 2013 and Spark's from 2014, on different hardware [\[98\]](https://www.databricks.com/blog/2014/11/05/spark-officially-sets-a-new-record-in-large-scale-sorting.html "Databricks: Spark Officially Sets a New Record in Large-Scale Sorting (2014)").
2. The sort ran **on disk**, not from the in-memory cache; the gains came largely from engineering (sort-based shuffle, Netty transport, external shuffle service) [\[99\]](https://www.databricks.com/blog/2014/10/10/spark-petabyte-sort.html "Databricks: Spark the Fastest Open Source Engine for Sorting a Petabyte (2014)").
3. Sorting is shuffle-dominated; do not generalise a single number to all workloads.

## When MapReduce still fits

- Very large, simple, one-pass jobs whose code is stable and not worth rewriting.
- Environments where only MapReduce is available or approved.
- Cases that value simple failure semantics over latency.

The usual migration path keeps HDFS, YARN and the Hive Metastore and replaces MapReduce jobs by Spark or Tez jobs ([Ch16](Ch16-Industry-Adoption)).

## In the lab

Both engines read the **same HDFS input** in the `spark`, `full`, `distributed` and `scale` profiles, and the harness asserts **normalised output equality** [\[3\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/VALIDATION.md "Validation evidence (docs/VALIDATION.md)"). This is a *correctness* equivalence check; because all containers share one host's CPU, disk and network, **the lab makes no performance claim** — do not infer speed ratios from CI timings [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").

## Questions and answers

<details><summary><b>Q1.</b> Is Spark "100× faster"?</summary>

That figure comes from specific in-memory iterative benchmarks. On the disk-heavy GraySort, Spark was about 3× faster using roughly 10× fewer machines [\[98\]](https://www.databricks.com/blog/2014/11/05/spark-officially-sets-a-new-record-in-large-scale-sorting.html "Databricks: Spark Officially Sets a New Record in Large-Scale Sorting (2014)"). Always ask which workload, which hardware, in-memory or on disk.
</details>

<details><summary><b>Q2.</b> With $I=1$, what does the speed-up formula give?</summary>

$\frac{T_r+T_c+T_w}{T_r+T_c'}$, close to 1 when $T_c'\approx T_c$ and $T_w$ is small: one pass gains little from caching.
</details>

<details><summary><b>Q3.</b> What does lineage give up compared with replication?</summary>

Recovery time (recomputation) in exchange for lower steady-state write cost.
</details>

<details><summary><b>Q4.</b> Why did Spark win a disk-based sort?</summary>

Engineering improvements in shuffle, networking and memory layout [\[99\]](https://www.databricks.com/blog/2014/10/10/spark-petabyte-sort.html "Databricks: Spark the Fastest Open Source Engine for Sorting a Petabyte (2014)").
</details>

<details><summary><b>Q5.</b> The lab shows Spark and MapReduce outputs match. What can't we conclude?</summary>

Anything about speed, scalability or efficiency.
</details>

<details><summary><b>Q6.</b> Does moving from MapReduce to Spark require leaving Hadoop?</summary>

No; Spark commonly keeps HDFS and YARN ([Ch08](Ch08-Spark-and-Hadoop)).
</details>

## Further reading

- [\[66\]](https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/zaharia "Zaharia et al. Resilient Distributed Datasets. NSDI 2012") · [\[98\]](https://www.databricks.com/blog/2014/11/05/spark-officially-sets-a-new-record-in-large-scale-sorting.html "Databricks: Spark Officially Sets a New Record in Large-Scale Sorting (2014)") · [\[99\]](https://www.databricks.com/blog/2014/10/10/spark-petabyte-sort.html "Databricks: Spark the Fastest Open Source Engine for Sorting a Petabyte (2014)") · [\[47\]](https://spark.apache.org/news/spark-wins-daytona-gray-sort-100tb-benchmark "Spark wins Daytona Gray Sort 100TB Benchmark") · [\[65\]](https://doi.org/10.1145/2723372.2742790 "Saha et al. Apache Tez. SIGMOD 2015")

---
[◀ Ch08 · Spark and Hadoop](Ch08-Spark-and-Hadoop) · [🏠 Home](Home) · [Ch10 · Beyond the Core ▶](Ch10-Beyond-the-Core)
