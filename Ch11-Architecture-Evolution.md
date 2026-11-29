# Ch11 · Architecture Evolution

[◀ Ch10 · Beyond the Core](Ch10-Beyond-the-Core) · [🏠 Home](Home) · [Ch12 · Lab Design and Strategy ▶](Ch12-Lab-Design-and-Strategy)

---

## Hadoop 1 to 3.5

![Evolution timeline](images/fig-evolution-timeline.png)
*Figure 11.1 — Dated, cited milestones from GFS to the lakehouse era (original).*

```mermaid
flowchart LR
    H1["Hadoop 1<br/>HDFS + MapReduce<br/>JobTracker / TaskTracker"] --> H2["Hadoop 2<br/>YARN separates RM from MR<br/>NameNode HA"]
    H2 --> H3["Hadoop 3.x<br/>Erasure coding · RBF · cloud connectors"]
    H3 --> H35["Hadoop 3.5.0 (2026-04-02)<br/>GCS FileSystem · Capacity Scheduler UI<br/>WASB client removed"]
    H35 --> FUT["Trend: object stores + table formats + Kubernetes<br/>HDFS retained where locality and economics fit"]
```
*Figure 11.2 — Generations (original).*

| Generation | Key ideas | Source |
|---|---|---|
| **1.x** | Co-located HDFS and MapReduce; single JobTracker | [\[24\]](https://hadoop.apache.org/releases.html "Apache Hadoop releases") [\[60\]](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/ "Dean, Ghemawat. MapReduce: Simplified Data Processing on Large Clusters. OSDI 2004") |
| **2.x** | **YARN**; multiple frameworks; HDFS HA and federation | [\[62\]](https://dl.acm.org/doi/10.1145/2523616.2523633 "Vavilapalli et al. Apache Hadoop YARN: Yet Another Resource Negotiator. SoCC 2013") |
| **3.0–3.3** | Erasure coding; multiple standby NameNodes | [\[37\]](https://hadoop.apache.org/docs/r3.4.0/hadoop-project-dist/hadoop-hdfs/HDFSErasureCoding.html "HDFS Erasure Coding (3.4.0)") |
| **3.4.0** | S3A on **AWS SDK v2**; RBF and EC improvements; dependency upgrades | [\[26\]](https://hadoop.apache.org/docs/r3.4.0/ "Apache Hadoop 3.4.0 documentation") |
| **3.5.0 (2026)** | **GCS** `FileSystem`; modern Capacity Scheduler UI; RBF `LEADER_FOLLOWER` mount mode; WASB client removed | [\[25\]](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html "Apache Hadoop 3.5.0 release notes") |

**Upgrade caveat.** The 3.5.0 notes describe an interoperability issue for certain Hadoop 2.10.x clients connecting to Hadoop 3 clusters (HDFS-13541) with a two-step rolling-upgrade workaround [\[25\]](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html "Apache Hadoop 3.5.0 release notes"). Lesson: rolling-upgrade paths need explicit testing, a gap a CI lab can narrow.

### The Spark view of the architecture

Spark runs on YARN and reads HDFS, so the typical modern platform is *HDFS + YARN + Hive Metastore + Spark/Presto/Trino + Kafka/Flink* ([Ch08](Ch08-Spark-and-Hadoop), [Ch10](Ch10-Beyond-the-Core)); MapReduce remains in the distribution but is rarely the engine for new work.

## Storage-compute separation

Classical Hadoop co-locates storage and compute for **data locality**. Cloud-era designs separate them: compute scales independently and reads from object stores through Hadoop connectors [\[26\]](https://hadoop.apache.org/docs/r3.4.0/ "Apache Hadoop 3.4.0 documentation") [\[25\]](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html "Apache Hadoop 3.5.0 release notes").

- **Hybrid migration in practice.** Uber describes a hybrid cloud architecture ("CloudLake") expanding cloud compute and storage while gradually decommissioning on-premises capacity, and needs I/O observability across HDFS, GCS, S3 and OCI to place data [\[84\]](https://www.uber.com/blog/i-o-observability-for-ubers-massive-petabyte-scale-data-lake/ "Uber: I/O Observability for Uber's Massive Petabyte-Scale Data Lake (2025)").
- **Beyond HDFS at the largest scale.** Facebook's Tectonic consolidated a data warehouse that "was spread across many HDFS instances" into exabyte-scale multitenant instances [\[73\]](https://www.usenix.org/conference/fast21/presentation/pan "Pan et al. Facebook's Tectonic Filesystem: Efficiency from Exascale. FAST 2021"); see [Ch17](Ch17-HDFS-Design-Space-and-Research).
- **Vendor view.** A MinIO write-up says decoupled storage needs fast drives and networks, and that planners no longer consider HDFS locality [\[97\]](https://blog.min.io/migrating-from-hadoop-to-a-cloud-ready-architecture-for-data-analytics "MinIO: Migrating from Hadoop to a Cloud-Ready Architecture (vendor)") (vendor source).
- **Economics still matter.** Criteo's 2016–2018 talks argued bare-metal Hadoop was much cheaper than cloud for always-on batch work [\[95\]](https://conferences.oreilly.com/strata/strata-eu-2018/public/schedule/detail/64647.html "Pook (Criteo): Strata Data Conference Europe 2018 session"); the numbers are dated and company-specific.

## Mathematics

### Locality bound

For a task reading $D$ bytes with local disk bandwidth $B_d$ and network bandwidth $B_n$:

$$
T_{\text{local}}=\frac{D}{B_d},\qquad T_{\text{remote}}=\frac{D}{\min(B_d,B_n)}
$$

Disaggregation is attractive when $B_n\ge B_d$, because the penalty $T_{\text{remote}}/T_{\text{local}}$ approaches 1.

### Utilisation and unit cost

If capacity is sized for peak load and average utilisation is $u$, the effective unit cost is

$$
c_{\text{eff}}=\frac{c_{\text{unit}}}{u}
$$

Elastic compute lowers $c_{\text{eff}}$ for spiky workloads; steady 24/7 batch keeps $u$ high on owned hardware, narrowing the gap.

## In the lab

The lab deliberately pins an **older** compatibility set — Hadoop 3.2.1, Hive 2.3.2, Spark 3.0, Trino 446, Java 8 images [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)") — so it does not exercise 3.4/3.5 features. A version-matrix job is recommended for staged upgrades ([Ch15](Ch15-Roadmap-and-Testing-Model)).

## Questions and answers

<details><summary><b>Q1.</b> Headline changes in Hadoop 3.5.0?</summary>

A GCS-backed `FileSystem`, a new Capacity Scheduler UI, an RBF `LEADER_FOLLOWER` mount mode, removal of the WASB client and security-driven dependency changes [\[25\]](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html "Apache Hadoop 3.5.0 release notes").
</details>

<details><summary><b>Q2.</b> Why keep HDFS while adding cloud storage?</summary>

Existing petabytes, locality-friendly batch, cost and migration risk; Uber moves gradually [\[84\]](https://www.uber.com/blog/i-o-observability-for-ubers-massive-petabyte-scale-data-lake/ "Uber: I/O Observability for Uber's Massive Petabyte-Scale Data Lake (2025)").
</details>

<details><summary><b>Q3.</b> Compute $T_{\text{remote}}/T_{\text{local}}$ for $B_d=1.2$ and $B_n=3$ GB/s.</summary>

$\min=1.2$ GB/s, so the ratio is $1$ — no network penalty.
</details>

<details><summary><b>Q4.</b> Why is "just upgrade to 3.5" non-trivial?</summary>

Client-protocol caveats, dependency removals and Java-support differences with Spark 4.x require staged validation [\[25\]](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html "Apache Hadoop 3.5.0 release notes") [\[42\]](https://spark.apache.org/docs/4.0.1/running-on-yarn.html "Running Spark on YARN (4.0.1)").
</details>

<details><summary><b>Q5.</b> Is the lab's Hadoop 3.2.1 representative of 2026 production?</summary>

Only for core behaviours; treat results as version-specific evidence.
</details>

## Further reading

- [\[25\]](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html "Apache Hadoop 3.5.0 release notes") · [\[26\]](https://hadoop.apache.org/docs/r3.4.0/ "Apache Hadoop 3.4.0 documentation") · [\[84\]](https://www.uber.com/blog/i-o-observability-for-ubers-massive-petabyte-scale-data-lake/ "Uber: I/O Observability for Uber's Massive Petabyte-Scale Data Lake (2025)") · [\[73\]](https://www.usenix.org/conference/fast21/presentation/pan "Pan et al. Facebook's Tectonic Filesystem: Efficiency from Exascale. FAST 2021") · [\[70\]](https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf "Armbrust et al. Lakehouse. CIDR 2021")

---
[◀ Ch10 · Beyond the Core](Ch10-Beyond-the-Core) · [🏠 Home](Home) · [Ch12 · Lab Design and Strategy ▶](Ch12-Lab-Design-and-Strategy)
