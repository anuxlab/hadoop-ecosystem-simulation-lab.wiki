# Ch05 · Hive and the Metastore

[Home](Home) · Prev: [Ch04](Ch04-MapReduce) · Next: [Ch06 Spark and Hadoop](Ch06-Spark-and-Hadoop)

## Architecture

Apache Hive provides **SQL over data in HDFS (or other file systems)**. The original design is described in *Hive — A Warehousing Solution Over a Map-Reduce Framework* (VLDB 2009) **[B]**.

```mermaid
flowchart LR
    U[Beeline / JDBC client] --> HS2[HiveServer2<br/>parse · plan · optimise]
    HS2 --> MS[Hive Metastore service]
    MS --> DB[(RDBMS<br/>e.g. PostgreSQL)]
    HS2 --> EX[Execution engine<br/>MapReduce / Tez]
    EX --> Y[YARN]
    EX --> H[(HDFS data files)]
```
*Figure 5.1 — Original diagram.*

- **HiveServer2 (HS2)** — accepts SQL via JDBC/Thrift; compiles to a plan.
- **Metastore** — stores table schemas, partitions and locations in a relational database; it is also the **de-facto catalog** used by Spark, Trino/Presto and others.
- **Tables** — *managed* (Hive owns data) vs *external* (data lives elsewhere; dropping the table keeps files).
- **Docs:** [Administrator's Manual](https://hive.apache.org/docs/latest/admin/adminmanual/), [Metastore administration](https://hive.apache.org/docs/latest/admin/adminmanual-metastore-administration/) **[B]** (the repo notes that its image is Hive **2.3.x**, so check version-specific behaviour).

## Execution engines

Hive compiles SQL to a DAG of operators executed by an engine: classic **MapReduce**, or **Tez** (a DAG engine described at SIGMOD 2015 **[B]**) on YARN. MapReduce as a Hive engine has long been deprecated in favour of Tez in later Hive lines **[B — confirm for your version]**. Uber's 2025 post still lists Hive tables among its data stack, alongside Spark and Presto **[V]**.

## Mathematics

### Partition pruning

With a table partitioned by date into $P$ equal partitions and a query touching $p$ of them, the fraction of data scanned is

$$
f = \frac{p}{P}
$$

A 365-partition table queried for one week reads $7/365 \approx 1.9\%$ of the data.

### Join cost intuition

A shuffle (reduce-side) join of tables with sizes $|A|$ and $|B|$ moves roughly $|A|+|B|$ bytes across the network; a **map-side (broadcast) join** with $|B|\ll|A|$ moves about $n\,|B|$ where $n$ is the number of map tasks. Broadcast wins when

$$
n\,|B| < |A| + |B|
$$

## In this repository

`scripts/run-hive-query.sh` ([README](https://github.com/anuxlab/hadoop-gha-sandbox#hive) **[V]**):

1. Waits for a real Beeline `SELECT 1` (not just an open port).
2. Creates an **external table over the MapReduce output directory** in HDFS.
3. Runs the query and compares **all returned word/count pairs** with expected values.

Engineering lessons recorded in the README: PostgreSQL's health check tests that it *accepts SQL*; the custom Hive entrypoint writes XML to temp files and renames atomically; **automatic DataNucleus schema creation is disabled** because the pinned metastore image pre-initialises schema under a different role.

**Not covered:** Hive 3/4 features (ACID by default, newer Metastore changes), Ranger/Sentry authorisation, LLAP, concurrency.

## Questions and answers

<details><summary><b>Q1.</b> Why do so many engines use the Hive Metastore?</summary>

It already stores schemas, partitions and locations in a relational DB and became a shared catalog contract, so Spark, Trino and others can read the same tables without copying metadata.
</details>

<details><summary><b>Q2.</b> Managed vs external table — which did the repo use and why?</summary>

External, over the MapReduce output directory. Dropping the table must not delete the data produced by the upstream job.
</details>

<details><summary><b>Q3.</b> Why isn't "port 10000 is open" a valid readiness check?</summary>

A TCP-open port doesn't prove HS2 can execute SQL; the repo requires a successful Beeline `SELECT 1` and then a real query.
</details>

<details><summary><b>Q4.</b> A table has 730 daily partitions; a query filters 30 days. What share is scanned?</summary>

$30/730 \approx 4.1\%$.
</details>

<details><summary><b>Q5.</b> What risk comes from running Hive 2.3.2 in the sandbox while production runs Hive 4?</summary>

Behavioural differences (execution engine defaults, metastore schema/tool changes, ACID defaults) mean a green sandbox run is **not** evidence for the newer version; the README tells you to verify per-version compatibility.
</details>

## Sources

- Thusoo et al., *Hive — A Warehousing Solution Over a Map-Reduce Framework*, VLDB 2009 **[B]** — <https://doi.org/10.14778/1687553.1687609>
- Saha et al., *Apache Tez*, SIGMOD 2015 **[B]** — <https://doi.org/10.1145/2723372.2742790>
- Hive Administrator's Manual **[B]** — <https://hive.apache.org/docs/latest/admin/adminmanual/>
- Hive Metastore administration **[B]** — <https://hive.apache.org/docs/latest/admin/adminmanual-metastore-administration/>
- Uber, *I/O Observability for Uber's Massive Petabyte-Scale Data Lake* (2025) **[V]** — <https://www.uber.com/blog/i-o-observability-for-ubers-massive-petabyte-scale-data-lake/>
- Repository README **[V]**.
