# Ch07 · Hive and the Metastore

[◀ Ch06 · MapReduce](Ch06-MapReduce) · [🏠 Home](Home) · [Ch08 · Spark and Hadoop ▶](Ch08-Spark-and-Hadoop)

---

## Architecture

Apache Hive provides **SQL over data in HDFS or other file systems**; the original design is in [\[64\]](https://doi.org/10.14778/1687553.1687609 "Thusoo et al. Hive: a warehousing solution over a map-reduce framework. VLDB 2009").

```mermaid
flowchart LR
    U[Beeline / JDBC client] --> HS2[HiveServer2<br/>parse · plan · optimise]
    HS2 --> MS[Hive Metastore service]
    MS --> DB[(RDBMS<br/>e.g. PostgreSQL)]
    HS2 --> EX[Execution engine<br/>MapReduce / Tez]
    EX --> Y[YARN]
    EX --> H[(HDFS data files)]
```
*Figure 7.1 — Hive architecture (original).*

- **HiveServer2 (HS2)** accepts SQL via JDBC/Thrift and compiles it to a plan [\[38\]](https://hive.apache.org/docs/latest/admin/adminmanual/ "Hive Administrator's Manual").
- **Metastore** stores schemas, partitions and locations in a relational database and is the de-facto **catalog** shared with Spark and Trino [\[39\]](https://hive.apache.org/docs/latest/admin/adminmanual-metastore-administration/ "Hive Metastore Administration").
- **Managed vs external tables** — Hive owns the data of a managed table; dropping an external table leaves files untouched.
- Clients connect with **Beeline** [\[40\]](https://hive.apache.org/docs/latest/admin/adminmanual-installation/ "Hive Installation and Beeline").

## Execution engines

Hive compiles SQL to a DAG of operators executed by classic **MapReduce** or by **Tez** [\[65\]](https://doi.org/10.1145/2723372.2742790 "Saha et al. Apache Tez. SIGMOD 2015") on YARN. MapReduce as a Hive engine has long been deprecated in favour of Tez in later Hive lines; check the release notes of your version. Uber's 2025 post still lists Hive tables beside Spark and Presto [\[84\]](https://www.uber.com/blog/i-o-observability-for-ubers-massive-petabyte-scale-data-lake/ "Uber: I/O Observability for Uber's Massive Petabyte-Scale Data Lake (2025)").

## Mathematics

### Partition pruning

With $P$ equal partitions and a query touching $p$ of them, the scanned fraction is

$$
f=\frac{p}{P}
$$

A 365-partition table queried for one week reads $7/365\approx1.9\%$.

### Join strategy

A reduce-side (shuffle) join of tables $A$ and $B$ moves roughly $|A|+|B|$ bytes. A map-side (broadcast) join with $|B|\ll|A|$ moves about $n\,|B|$ for $n$ map tasks. Broadcast wins when

$$
n\,|B|<|A|+|B|
$$

## In the lab

`scripts/run-hive-query.sh` [\[2\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/README.md "Repository README") [\[6\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/tree/main/scripts "Test scripts (scripts/)"):

1. waits for a real Beeline `SELECT 1`, not merely an open port;
2. creates an **external table over the MapReduce output directory**;
3. runs the query and compares **all returned word/count pairs** with expected values [\[7\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38378261106 "Actions run 38378261106 (core, Hive, standalone Spark)").

Recorded engineering lessons: the PostgreSQL health check tests that it *accepts SQL*; the custom Hive entrypoint writes XML to temporary files and renames atomically; **automatic DataNucleus schema creation is disabled** because the pinned Metastore image pre-initialises its schema under a different role [\[2\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/README.md "Repository README").

The `trino` profile (implemented, pending; Trino 446) queries HDFS-backed tables through the **same Metastore** and compares rows with expected results [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)") [\[48\]](https://trinodb.github.io/docs.trino.io/446/connector/hive.html "Trino 446: Hive connector").

**Not covered:** Hive 3/4 features, Ranger authorisation, LLAP, concurrency.

## Questions and answers

<details><summary><b>Q1.</b> Why do so many engines use the Hive Metastore?</summary>

It already stores schemas, partitions and locations and became a shared catalog contract, so Spark and Trino read the same tables without copying metadata [\[39\]](https://hive.apache.org/docs/latest/admin/adminmanual-metastore-administration/ "Hive Metastore Administration").
</details>

<details><summary><b>Q2.</b> Why did the lab use an external table?</summary>

Dropping the table must not delete the data produced by the upstream MapReduce job.
</details>

<details><summary><b>Q3.</b> Why is "port 10000 is open" not a readiness check?</summary>

An open port does not prove HS2 can execute SQL; the lab requires a successful Beeline query.
</details>

<details><summary><b>Q4.</b> 730 daily partitions, 30-day filter: what share is scanned?</summary>

$30/730\approx4.1\%$.
</details>

<details><summary><b>Q5.</b> What is the risk of validating on Hive 2.3.2 when production runs Hive 4?</summary>

Behavioural differences (engine defaults, Metastore schema tooling, ACID defaults) mean a green sandbox run is not evidence for the newer version; verify compatibility per version [\[38\]](https://hive.apache.org/docs/latest/admin/adminmanual/ "Hive Administrator's Manual").
</details>

## Further reading

- [\[64\]](https://doi.org/10.14778/1687553.1687609 "Thusoo et al. Hive: a warehousing solution over a map-reduce framework. VLDB 2009") · [\[65\]](https://doi.org/10.1145/2723372.2742790 "Saha et al. Apache Tez. SIGMOD 2015") · [\[38\]](https://hive.apache.org/docs/latest/admin/adminmanual/ "Hive Administrator's Manual") · [\[39\]](https://hive.apache.org/docs/latest/admin/adminmanual-metastore-administration/ "Hive Metastore Administration") · [\[48\]](https://trinodb.github.io/docs.trino.io/446/connector/hive.html "Trino 446: Hive connector")

---
[◀ Ch06 · MapReduce](Ch06-MapReduce) · [🏠 Home](Home) · [Ch08 · Spark and Hadoop ▶](Ch08-Spark-and-Hadoop)
