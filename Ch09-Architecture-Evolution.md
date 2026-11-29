# Ch09 · Architecture Evolution

[Home](Home) · Prev: [Ch08](Ch08-Wider-Ecosystem) · Next: [Ch10 Simulation strategy](Ch10-Simulation-Strategy)

## Hadoop 1 to 3.5

```mermaid
flowchart LR
    H1["Hadoop 1<br/>HDFS + MapReduce<br/>JobTracker/TaskTracker"] --> H2["Hadoop 2<br/>YARN separates RM from MR<br/>NameNode HA"]
    H2 --> H3["Hadoop 3.x<br/>Erasure coding · RBF · cloud connectors<br/>Capacity Scheduler improvements"]
    H3 --> H35["Hadoop 3.5.0 (2026-04-02)<br/>GCS FileSystem · Capacity Scheduler UI<br/>WASB client removed"]
    H35 --> FUT["Trend: object stores + table formats + Kubernetes<br/>HDFS retained where locality/economics fit"]
```
*Figure 9.1 — Original timeline diagram.*

| Generation | Key architectural ideas | Evidence |
|---|---|---|
| **1.x** | Co-located HDFS + MapReduce; one JobTracker | Release archive lists 1.x line **[V]**; design from MapReduce paper **[B]** |
| **2.x** | **YARN**: generic resource manager; multiple frameworks; HDFS HA/federation | YARN paper **[B]** |
| **3.0–3.3** | Erasure coding, multiple standby NameNodes, containerised/YARN improvements | Hadoop 3 docs **[B]** |
| **3.4.0** | S3A moved to **AWS SDK v2**; HDFS RBF and EC improvements; many CVE-driven dependency upgrades | Release overview **[V]** |
| **3.5.0 (2026)** | **GCS** `FileSystem` (`gs://`); modern **Capacity Scheduler** UI; RBF `LEADER_FOLLOWER` mount mode; WASB client removed; protobuf 2.5.0 no longer exported | Release notes **[V]** |

Interop caveat: a Hadoop 2.10.1/2.10.2 client connecting to certain Hadoop 3 clusters (those with HDFS-13541) can cause DataNodes to disconnect later client connections; the notes describe a two-step rolling-upgrade workaround **[V]**. Lesson: **rolling-upgrade paths need explicit testing** — a gap a CI sandbox can narrow.

### The "Spark adoption" view of architecture

Spark runs on YARN (since 0.6.0) and reads HDFS, so the *typical* modern Hadoop-based platform is "HDFS + YARN + Hive Metastore + Spark/Presto/Trino + Kafka/Flink" ([Ch06](Ch06-Spark-and-Hadoop), [Ch08](Ch08-Wider-Ecosystem)). MapReduce remains in the distribution but is rarely the engine of choice for new work.

## Storage-compute separation

Classical Hadoop colocates storage and compute for **data locality**. Cloud-era designs separate them: compute scales independently and reads from object stores (S3A/ABFS/GCS connectors keep evolving in Hadoop 3.4–3.5 **[V]**).

- **Hybrid migration in practice.** Uber describes a *hybrid cloud architecture* ("CloudLake") where it is expanding cloud compute/storage while **gradually decommissioning on-prem capacity**, and needs I/O observability across HDFS, GCS, S3 and OCI to tier and place data **[V]**.
- **Vendor perspective on decoupling.** A MinIO/Dremio migration write-up says decoupled storage needed faster drives/networks to match performance, and that query planning no longer had to consider HDFS locality **[V]** — note this is a **vendor** source.
- **Economics still matter.** Criteo's conference talks (2016–2018) argued bare-metal Hadoop was several times cheaper than cloud for their always-on batch workload **[V]**; the numbers are **dated** and company-specific.

## Mathematics

### Locality bound

If a task reads $D$ bytes, local disk bandwidth is $B_d$ and network bandwidth per node is $B_n$:

$$
T_{\text{local}} = \frac{D}{B_d},\qquad T_{\text{remote}} = \frac{D}{\min(B_d,\,B_n)}
$$

Disaggregation is attractive when $B_n \ge B_d$ (fast networks, 25–100 Gb/s) because the penalty $T_{\text{remote}}/T_{\text{local}}$ approaches 1.

### Utilisation and cost

If a cluster is sized for peak load $P$ but average utilisation is $u$, the *effective* unit cost is

$$
c_{\text{eff}} = \frac{c_{\text{unit}}}{u}
$$

Elastic cloud compute lowers $c_{\text{eff}}$ for spiky workloads; steady 24/7 batch (Criteo's argument) keeps $u$ high on owned hardware, narrowing the gap.

## In this repository

The sandbox deliberately pins an **older** compatibility set (Hadoop 3.2.1 / Hive 2.3.2 / Spark 3.0.0) **[V]** — *not* the latest architecture. Consequently it does not exercise 3.4/3.5 features (GCS, S3A v2, RBF modes, new Capacity Scheduler UI). A "version matrix" job is recommended by the README for testing compatible combinations separately **[V]**.

## Questions and answers

<details><summary><b>Q1.</b> What are the headline changes in Hadoop 3.5.0?</summary>

A GCS-backed `FileSystem`, a modern UI for the Capacity Scheduler, an RBF `LEADER_FOLLOWER` mount-table mode, removal of the WASB client, and security-driven dependency changes **[V]**.
</details>

<details><summary><b>Q2.</b> Why might a company keep HDFS while adding cloud storage?</summary>

Existing petabytes, locality-friendly batch, cost, and migration risk. Uber is moving gradually, not abruptly **[V]**.
</details>

<details><summary><b>Q3.</b> Compute $T_{\text{remote}}/T_{\text{local}}$ for $B_d=1.2$ GB/s and $B_n=3$ GB/s.</summary>

$\min=1.2$ GB/s, so the ratio is $1$ — no penalty from the network.
</details>

<details><summary><b>Q4.</b> Why is "just upgrade to Hadoop 3.5" non-trivial?</summary>

Compatibility constraints (client protocol issues, dependency removals such as protobuf export and WASB, Java support differences with Spark 4.x) require staged validation **[V]**.
</details>

<details><summary><b>Q5.</b> Is Hadoop 3.2.1 in the sandbox representative of 2026 production?</summary>

Only partially. It represents the core behaviours of HDFS/YARN/MR but not newer features; treat results as **version-specific evidence**.
</details>

## Sources

- Hadoop 3.4.0 overview **[V]** — <https://hadoop.apache.org/docs/r3.4.0/>
- Hadoop 3.5.0 release notes **[V]** — <https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html>
- Hadoop releases page **[V]** — <https://hadoop.apache.org/releases.html>
- Uber, *I/O Observability* (2025) **[V]** — <https://www.uber.com/blog/i-o-observability-for-ubers-massive-petabyte-scale-data-lake/>
- MinIO, *Migrating from Hadoop to a Cloud-Ready Architecture* (vendor) **[V]** — <https://blog.min.io/migrating-from-hadoop-to-a-cloud-ready-architecture-for-data-analytics>
- Pook (Criteo), O'Reilly Strata EU 2018 abstract **[V]** — <https://conferences.oreilly.com/strata/strata-eu-2018/public/schedule/detail/64647.html>
