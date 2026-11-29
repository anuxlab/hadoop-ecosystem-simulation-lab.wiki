# Ch14 · Limitations and the Reality Gap

[◀ Ch13 · Experimental Results](Ch13-Experimental-Results) · [🏠 Home](Home) · [Ch15 · Roadmap and Testing Model ▶](Ch15-Roadmap-and-Testing-Model)

---

## Limitations

### Container distribution is not physical distribution

The distributed profile creates separate worker containers, but they share the runner's host, Docker daemon, kernel, storage subsystem and physical network. If the runner fails, all simulated workers fail together. The experiments demonstrate multi-process service communication and selected worker behaviour, **not independent-machine fault tolerance** [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").

### Scale correctness is not a production benchmark

The 19,200-record experiment validates structure — blocks, splits, replicas, reducers and Spark task placement — not terabyte throughput, disk IOPS, network saturation, large shuffles, millions-of-files behaviour or cluster-wide efficiency [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").

### Security

No Kerberos, TLS across all channels, production keytab management, centralised authorisation such as Ranger, hardened exposure or secrets management has been demonstrated. Test credentials must never be reused in production [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").

### Disposable lifecycle

Profiles are designed to be disposable; this validates CI isolation but not long-term persistence, backup and restore, disaster recovery, rolling upgrades or multi-day stability [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").

### Version and image compatibility

The recorded set is Hadoop 3.2.1, Hive 2.3.2, a PostgreSQL Metastore image labelled 2.3.0, Spark 3.0, Trino 446 and Java 8 images, taken from community Big Data Europe images rather than an independently built production set [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)") [\[21\]](https://github.com/big-data-europe/docker-hadoop "Big Data Europe: docker-hadoop").

## What has not been achieved

| Capability | Gap |
|---|---|
| Implemented, not runtime-proven | `hdfs-ops`, `yarn-advanced`, `spark-yarn`, `trino` |
| NodeManager failure during a running job | No experiment yet validates attempt failure, rescheduling and final state |
| NameNode HA | No active/standby topology, shared edits, quorum coordination or failover test |
| ResourceManager HA | No active/standby configuration, shared state recovery or failover validation |
| HBase and ZooKeeper | Not included |
| Kafka / NiFi ingestion | No end-to-end path landing records in HDFS and validating SQL visibility |
| True multi-host deployment | All containers share one runner |
| Production security | No Kerberos, TLS, keytabs, centralised authorisation |
| Long-term operations | No evidence for stability, backup/restore, DR, rolling upgrades |
| Autonomous re-replication | Not isolated from the harness's `setrep` step |

Source: [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").

## Reality scorecard

![Evidence ladder](images/fig-evidence-ladder.png)
*Figure 14.1 — The lab reaches L5 with a caveat; L6 is not claimed (original).*

Scale: **0** not covered · **1** partial, indirect or pending · **2** covered with a significant fidelity gap (single host, older version) · **3** covered at the claimed level with retained evidence.
*Scores are the wiki author's judgement from the cited documents; they are not an official metric.*

| Area | Item | Score | Why |
|---|---|:-:|---|
| **Functional integration** | HDFS + YARN + MapReduce | 3 | Exact-output assertions [\[7\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38378261106 "Actions run 38378261106 (core, Hive, standalone Spark)") |
| | Hive (HS2 + Metastore) | 2 | Real SQL; Hive 2.3.x image |
| | Spark standalone with HDFS | 2 | Not the YARN integration many clusters use |
| | Spark on YARN | 1 | Implemented; pending |
| | Trino over Metastore | 1 | Implemented; pending |
| | MapReduce ↔ Spark equivalence | 3 | Normalised output comparison |
| **Data distribution** | Replication on distinct DataNodes | 3 | `fsck` evidence (one host) [\[10\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38383224133 "Actions run 38383224133 (scale, passed)") |
| | Multi-block / multi-split reads | 3 | 48 splits and blocks |
| | Multi-host Spark data path | 2 | Hosts are containers on one VM |
| **Fault tolerance** | DataNode outage and recovery | 2 | Passed [\[13\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38389170047 "Actions run 38389170047 (resilience, corrected and passed)"); harness-assisted |
| | Autonomous re-replication | 0 | Not isolated |
| | NodeManager failure mid-job | 0 | Roadmap Phase 2 |
| | NameNode / RM HA | 0 | Not implemented |
| | Racks and network partitions | 0 | Not claimed |
| **Operational semantics** | HDFS safe mode, quotas, ACLs, snapshots | 1 | Pending |
| | YARN limits and retries | 1 | Pending |
| **Security** | Kerberos / authorisation | 0 | Excluded |
| **Performance and scale** | Production throughput | 0 | Shared host |
| | Small-scale parallelism | 1 | Bounded workload |
| **Upgrades** | Rolling upgrades, version matrix | 0 | Single pinned set |
| **Test engineering** | Assertions, diagnostics, regression suite | 3 | 14-assertion suite; archived diagnostics |

**Category means (unweighted, derived):** functional 2.0 · distribution 2.7 · fault tolerance 0.4 · operational semantics 1.0 · security 0 · performance and scale 0.5 · upgrades 0 · test engineering 3.

**Reading.** The lab is strong where the claim is *"these components integrate and produce correct results, with data genuinely spread across several workers"*. It is deliberately silent on failure domains, security, performance and upgrades — precisely the problems Uber and LinkedIn describe as hard in production ([Ch16](Ch16-Industry-Adoption)).

## How the simulation connects to reality

| Transfers to real deployments | Does not transfer |
|---|---|
| Configuration correctness; classpath and launch properties | Hardware failure modes and correlated outages |
| Job and SQL logic correctness | Cluster-scale shuffle, skew and GC behaviour |
| Readiness semantics (service up ≠ job works) | NameNode at 10⁸–10⁹ objects [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)") |
| Replication and placement *mechanics* | Real rack topology and network oversubscription |
| Regression guarding of harness logic | Multi-tenant scheduling under contention |

For *scale* fidelity, industry builds dedicated tools — Dynamometer and DynoYARN — rather than relying on small functional labs [\[89\]](https://engineering.linkedin.com/blog/2018/02/dynamometer--scale-testing-hdfs-on-minimal-hardware-with-maximum "LinkedIn: Dynamometer (2018)") [\[91\]](https://www.hpcwire.com/bigdatawire/2021/09/13/linkedin-open-sources-tech-behind-10000-node-hadoop-cluster/ "HPCwire: LinkedIn Open Sources Tech Behind 10,000-Node Hadoop Cluster (2021)").

## Questions and answers

<details><summary><b>Q1.</b> Most valuable next step to increase realism?</summary>

Obtain live evidence for the four pending profiles (especially Spark-on-YARN), then isolate autonomous re-replication ([Ch15](Ch15-Roadmap-and-Testing-Model)).
</details>

<details><summary><b>Q2.</b> Why not reduce the scorecard to one percentage?</summary>

The categories are not commensurable; a security gap is not offset by a perfect WordCount.
</details>

<details><summary><b>Q3.</b> Could the lab detect a NameNode scalability problem?</summary>

Not at production scale; that needs dedicated emulation such as Dynamometer [\[89\]](https://engineering.linkedin.com/blog/2018/02/dynamometer--scale-testing-hdfs-on-minimal-hardware-with-maximum "LinkedIn: Dynamometer (2018)").
</details>

<details><summary><b>Q4.</b> What transfers from a green run to a production upgrade decision?</summary>

Configuration and integration correctness for the tested versions; nothing about performance, failure domains or newer versions.
</details>

<details><summary><b>Q5.</b> Is a single-host failure test useless?</summary>

No: it validates detection, retry and recovery *logic*; it just cannot validate independence or correlated-failure behaviour.
</details>

## Further reading

- [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)") · [\[89\]](https://engineering.linkedin.com/blog/2018/02/dynamometer--scale-testing-hdfs-on-minimal-hardware-with-maximum "LinkedIn: Dynamometer (2018)") · [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)") · [\[85\]](https://engineering.linkedin.com/blog/2021/the-exabyte-club--linkedin-s-journey-of-scaling-the-hadoop-distr "LinkedIn: The exabyte club (2021)")

---
[◀ Ch13 · Experimental Results](Ch13-Experimental-Results) · [🏠 Home](Home) · [Ch15 · Roadmap and Testing Model ▶](Ch15-Roadmap-and-Testing-Model)
