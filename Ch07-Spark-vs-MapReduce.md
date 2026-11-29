# Ch07 · Spark vs MapReduce

[Home](Home) · Prev: [Ch06](Ch06-Spark-and-Hadoop) · Next: [Ch08 Wider ecosystem](Ch08-Wider-Ecosystem)

## Side-by-side comparison

| Dimension | Hadoop MapReduce | Apache Spark |
|---|---|---|
| **Execution model** | Fixed two-phase map → shuffle → reduce; multi-stage logic = chain of jobs | General DAG of stages; narrow ops pipelined, shuffles at wide dependencies |
| **Intermediate data** | Map output on local disk; job output written to HDFS (replicated) before the next job | Shuffle files on local disk; datasets can be **cached in memory** and spill to disk if needed |
| **Iterative algorithms** | Re-read input from HDFS every iteration | Cache working set once, reuse across iterations |
| **Interactive use** | High job start-up latency | Shells/notebooks; sub-minute ad-hoc queries on cached data |
| **Fault tolerance** | Re-execute failed tasks; output durable in HDFS | Recompute lost partitions from **lineage**; checkpointing available |
| **APIs** | Java `Mapper`/`Reducer` (+ streaming) | Scala, Java, Python, R, SQL, DataFrames (Spark docs list Python, Scala, Java, R examples **[V]**) |
| **Libraries** | External (Hive, Pig, Mahout…) | Built-in SQL, MLlib, streaming, graph (original paper shows RDDs can express MapReduce, SQL, Pregel **[V]**) |
| **Resource manager** | YARN | Standalone, YARN or Kubernetes **[V]** |
| **Operational maturity** | Very mature, simple failure semantics | Mature; more tuning knobs (memory, shuffle partitions) |
| **Typical sweet spot** | Large, simple, one-pass batch; strict disk-based processing | Multi-stage ETL, iterative ML, SQL analytics, interactive |

## Mathematics

### Iterative workload cost

Let one pass cost $T_r$ to read input from HDFS, $T_c$ to compute, and $T_w$ to write results back (with replication). For $I$ iterations:

$$
T_{\text{MR}} = I\,(T_r + T_c + T_w)
$$

With Spark caching the working set once in memory, where in-memory compute per iteration is $T_c'$:

$$
T_{\text{Spark}} = T_r + I\,T_c'
$$

The speed-up and its limit are

$$
\frac{T_{\text{MR}}}{T_{\text{Spark}}} = \frac{I\,(T_r + T_c + T_w)}{T_r + I\,T_c'}
\ \xrightarrow{\,I\to\infty\,}\ \frac{T_r + T_c + T_w}{T_c'}
$$

*Example (illustrative [D]):* $T_r=60$, $T_c=30$, $T_w=30$, $T_c'=20$ s, $I=10$ → $T_{\text{MR}}=1200$ s, $T_{\text{Spark}}=60+200=260$ s → **4.6×**. When $T_r$ and $T_w$ are small relative to compute (CPU-bound), the benefit shrinks.

### PageRank as the canonical iterative job

$$
\mathbf{r}^{(t+1)} = \frac{1-d}{N}\,\mathbf{1} + d\,M\,\mathbf{r}^{(t)}
$$

with damping $d$ (commonly 0.85) and column-stochastic link matrix $M$. Every iteration is a join + aggregate over the same link graph — exactly the "reuse a working set" pattern RDD caching targets (the RDD paper motivates iterative algorithms and interactive mining **[V]**).

### Lineage recovery vs replication

Recovering a lost partition by lineage costs the recomputation of its ancestors; replication costs $(r-1)\times$ extra writes up front. Lineage wins when failures are rare relative to the cost of replicating every intermediate result; very long lineages are shortened by **checkpointing**.

## Benchmark evidence

**Daytona GraySort (sort 100 TB).** Databricks reported **23 minutes on 206 EC2 machines** for Spark versus the previous record of **72 minutes on 2,100 machines** by Hadoop MapReduce, and the Spark project site announced Spark's win (tied with UCSD's Themis team) **[V]**:

| | Hadoop MR record | Spark |
|---|---|---|
| Data | 102.5 TB | 100 TB |
| Time | 72 min | 23 min |
| Nodes | 2,100 | 206 |
| Cores | 50,400 | 6,592 |
| Rate per node | 0.67 GB/min | 20.7 GB/min |

How to read it responsibly:

1. **Vendor-authored** (Databricks), though ratified by the benchmark committee; Hadoop's record dates to 2013, Spark's to 2014; environments differ (dedicated cluster vs EC2) **[V]**.
2. The sort was done **on disk**, not from the in-memory cache — Databricks explicitly addresses the "Spark is in-memory only" misconception **[V]**. Gains came from engineering (sort-based shuffle, Netty transport, external shuffle service), not only from RAM.
3. Sorting is shuffle-dominated; SQL-style queries shuffle far less data **[V]**. Don't generalise one number to all workloads.

## When MapReduce still fits

- Very large, simple, one-pass jobs with stable code written years ago and no business case to rewrite.
- Clusters or tools where only MR is available or approved.
- Environments valuing very simple failure semantics over latency.

In many organisations the practical migration path is "keep HDFS/YARN/Hive Metastore, replace MR jobs by Spark or Tez jobs" — see the industry examples in [Ch12](Ch12-Industry-Adoption) (Uber lists Spark and Presto as the high-volume engines **[V]**).

## In this repository

Both engines read the **same HDFS input** in the `spark`, `full`, `distributed` and `scale` profiles, and the harness asserts **normalised output equality** (`/test/…` MapReduce output vs Spark output) **[V]**. That is a *correctness* equivalence check. The sandbox shares one host's CPU, disk and network, so **it makes no performance claim** — do not infer speed ratios from CI timings.

## Questions and answers

<details><summary><b>Q1.</b> Spark is "100× faster" — true?</summary>

The figure comes from specific in-memory iterative benchmarks. On disk-heavy, shuffle-dominated work the GraySort result shows about 3× faster using 10× fewer machines **[V]**. Always ask: which workload, which hardware, in-memory or on disk?
</details>

<details><summary><b>Q2.</b> With $I=1$, what does the speed-up formula give?</summary>

$\frac{T_r+T_c+T_w}{T_r+T_c'}$ — close to 1 if $T_c'\approx T_c$ and $T_w$ is small. One pass gains little from caching.
</details>

<details><summary><b>Q3.</b> What does lineage give up compared with replication?</summary>

Recovery time (recomputation) in exchange for lower steady-state write cost; very deep lineages need checkpoints.
</details>

<details><summary><b>Q4.</b> Why did Spark beat MapReduce on a disk-based sort?</summary>

Engineering: sort-based shuffle, a faster network transport, an external shuffle service, better memory layout; plus fewer, larger tasks **[V]**.
</details>

<details><summary><b>Q5.</b> The repo shows Spark and MapReduce outputs match. What can't we conclude?</summary>

Anything about speed, scalability or resource efficiency — all containers share one runner.
</details>

<details><summary><b>Q6.</b> Does moving from MR to Spark require leaving Hadoop?</summary>

No. Spark commonly keeps HDFS (and YARN) in place ([Ch06](Ch06-Spark-and-Hadoop)).
</details>

## Sources

- Zaharia et al., RDDs, NSDI 2012 **[V]** — <https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/zaharia>
- Databricks, *Spark Officially Sets a New Record in Large-Scale Sorting* (2014) **[V]** — <https://www.databricks.com/blog/2014/11/05/spark-officially-sets-a-new-record-in-large-scale-sorting.html>
- Databricks, *Spark the Fastest Open Source Engine for Sorting a Petabyte* (2014) **[V]** — <https://www.databricks.com/blog/2014/10/10/spark-petabyte-sort.html>
- Apache Spark news, *Spark wins Daytona Gray Sort 100TB Benchmark* **[V]** — <https://spark.apache.org/news/spark-wins-daytona-gray-sort-100tb-benchmark>
- Spark 4.1.1 docs **[V]** — <https://spark.apache.org/docs/4.1.1>
- Uber (2025) **[V]** — <https://www.uber.com/blog/i-o-observability-for-ubers-massive-petabyte-scale-data-lake/>
