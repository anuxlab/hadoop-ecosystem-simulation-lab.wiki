# Ch15 · Roadmap and Testing Model

[◀ Ch14 · Limitations and the Reality Gap](Ch14-Limitations-and-Reality-Gap) · [🏠 Home](Home) · [Ch16 · Industry Adoption ▶](Ch16-Industry-Adoption)

---

## Layered testing model

Three layers allow fast feedback without requiring the heaviest topology for every small change [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").

![Layered testing model](images/fig-testing-layers.png)
*Figure 15.1 — Layers and status (original).*

| Layer | Purpose | Representative profiles |
|---|---|---|
| **Level 1 — CI smoke and integration** | Fast, bounded PR/push validation | Core, Hive, standalone Spark, full stack |
| **Level 2 — Distributed behaviour** | Worker topology, replica placement, scale, controlled failures | distributed, scale, resilience, hdfs-ops, yarn-advanced, spark-yarn, trino |
| **Level 3 — Production readiness** | HA, security, multi-host networking, larger workloads | HBase, ingestion, NameNode HA, ResourceManager HA, Kerberos, multi-VM performance |

Levels 1 and 2 can generally stay on GitHub-hosted runners if resource use and time are bounded; Level 3 may need dedicated infrastructure. This separation also supports path filters and scheduled extended runs [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)") [\[16\]](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows "GitHub Docs: Events that trigger workflows").

## Roadmap

The recommended order is to **complete the already-added profiles before adding services**, keeping each failure attributable and pull-request workloads bounded [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").

| Phase | Focus | Completion criterion |
|---|---|---|
| **1** — Validate the four advanced profiles *(immediate)* | Live evidence for `hdfs-ops`, `yarn-advanced`, `spark-yarn`, `trino` | Every workflow has a successful conclusion and logs contain the expected PASS assertions |
| **2** — NodeManager failure and YARN recovery | Stop a NodeManager during an active job; assert detection, attempt failure and retry, rescheduling, final outcome, re-registration | Demonstrate recovery **or** an explicitly expected failure — not merely that a container stopped |
| **3** — Deeper HDFS recovery | Writes during outage, repeated stop/start, missing or corrupt blocks, under-replicated checks, **recovery without `setrep`** | Native NameNode re-replication isolated from harness assistance |
| **4** — HBase and ZooKeeper | Separate profile: ZooKeeper readiness, Master/RegionServer registration, table create/delete, Put/Get/Scan, restart, HDFS-backed storage | Compatibility verified before choosing an image [\[50\]](https://hbase.apache.org/docs/configuration/basic-prerequisites/ "Apache HBase basic prerequisites (Hadoop compatibility)") |
| **5** — Data ingestion | Kafka or NiFi: bounded synthetic data → HDFS → validated counts → Hive and Trino queries | End-to-end ingestion-to-SQL test |
| **6** — NameNode and ResourceManager HA | Active/standby, JournalNodes, ZooKeeper, ZKFC, client behaviour on failover | Stop the active service; standby assumes responsibility and state remains available |
| **7** — Security and compatibility | Kerberos, service authentication, secured channels; gradual dependency upgrades | Compatibility matrix validated at each step |
| **8** — Multi-host and performance | Separate VMs for DataNodes/NodeManagers; Teragen, Terasort, Teravalidate; dedicated runners or short-lived cloud VMs | Cross-host networking, independent failures, rack-aware placement |

```mermaid
flowchart LR
    P1["1 · Validate advanced profiles"] --> P2["2 · NodeManager failure"]
    P2 --> P3["3 · Native HDFS recovery"]
    P3 --> P4["4 · HBase + ZooKeeper"]
    P4 --> P5["5 · Ingestion"]
    P5 --> P6["6 · NN / RM HA"]
    P6 --> P7["7 · Security"]
    P7 --> P8["8 · Multi-host + performance"]
```
*Figure 15.2 — Recommended order of work (original).*

## Long-term success criteria

A mature framework should trigger the relevant tests automatically when a configuration, profile or harness changes, and every run should leave machine-readable or clearly parsed evidence for [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)"):

- service initialisation and readiness;
- distributed storage state, block locations and replication;
- job submission, scheduling, counters, retries and final state;
- exact output correctness across processing engines;
- worker-failure detection and recovery;
- metadata and SQL interoperability;
- resource budgets and execution time;
- diagnostic artifacts sufficient to explain failures.

The goal is a **reproducible distributed-data-platform testing framework**, not merely a Docker-based Hadoop demonstration.

## Questions and answers

<details><summary><b>Q1.</b> Why finish the pending profiles before adding HBase or Kafka?</summary>

New services multiply failure sources; unvalidated profiles would make failures unattributable.
</details>

<details><summary><b>Q2.</b> What makes Phase 3 scientifically valuable?</summary>

It separates the NameNode's native re-replication from harness-assisted restoration, turning a procedural check into a statement about HDFS behaviour ([Ch18](Ch18-Research-Methodology)).
</details>

<details><summary><b>Q3.</b> Which phases likely need infrastructure beyond GitHub-hosted runners?</summary>

Phase 8 certainly (multi-host, performance); parts of 6 and 7 depending on resource use.
</details>

<details><summary><b>Q4.</b> Why pin HBase to a compatible release?</summary>

HBase documents which Hadoop versions it supports; pairing the 3.2.1 baseline with an arbitrary newer HBase risks false failures [\[50\]](https://hbase.apache.org/docs/configuration/basic-prerequisites/ "Apache HBase basic prerequisites (Hadoop compatibility)").
</details>

<details><summary><b>Q5.</b> How does a "completion criterion" differ from "container is running"?</summary>

It requires explicit pass/fail assertions on behaviour and state, with archived evidence.
</details>

## Further reading

- [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)") · [\[50\]](https://hbase.apache.org/docs/configuration/basic-prerequisites/ "Apache HBase basic prerequisites (Hadoop compatibility)") · [\[16\]](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows "GitHub Docs: Events that trigger workflows") · [\[19\]](https://docs.docker.com/compose/how-tos/startup-order "Docker Docs: Compose startup order and healthchecks")

---
[◀ Ch14 · Limitations and the Reality Gap](Ch14-Limitations-and-Reality-Gap) · [🏠 Home](Home) · [Ch16 · Industry Adoption ▶](Ch16-Industry-Adoption)
