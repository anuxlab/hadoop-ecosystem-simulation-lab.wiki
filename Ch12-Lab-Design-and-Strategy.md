# Ch12 · Lab Design and Strategy

[◀ Ch11 · Architecture Evolution](Ch11-Architecture-Evolution) · [🏠 Home](Home) · [Ch13 · Experimental Results ▶](Ch13-Experimental-Results)

---

## Design principle: scale the claim, not the containers

The central rule is to *scale the test properties you need to prove, not the number of containers*, and to keep every claim at the right level [\[2\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/README.md "Repository README").

### The evidence ladder

![Evidence ladder](images/fig-evidence-ladder.png)
*Figure 12.1 — The evidence ladder (original).*

| Level | Claim | Typical assertion |
|---|---|---|
| **L1** | Service registered | DataNode, NodeManager or Spark worker visible |
| **L2** | Job succeeded | YARN final state `SUCCEEDED` and exact output match |
| **L3** | Replication verified | `fsck`: live replicas on distinct DataNodes |
| **L4** | Workers did the work | Counters; executor hosts for real partitions |
| **L5** | Failure tolerated | DataNode stopped; read and job succeed; replicas restored (harness-assisted) |
| **L6** | HA, security, real topology | **Not claimed** |

## Architecture

![Lab architecture](images/fig-lab-architecture.png)
*Figure 12.2 — A runner hosts Docker Compose profiles; the harness runs readiness → workload → assertions → diagnostics → cleanup (original).*

Service responsibilities [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)"): **HDFS** (NameNode metadata, DataNode blocks and replication), **YARN** (ResourceManager, NodeManagers), **MapReduce** (batch jobs via YARN), **Hive** (SQL and metadata around HDFS data), **Spark** (standalone first; Spark-on-YARN as a separate profile) and **Trino** (SQL interoperability profile).

## Profiles and overlays

All overlays extend the base `docker-compose.yml` instead of duplicating services [\[2\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/README.md "Repository README") [\[20\]](https://docs.docker.com/compose/how-tos/environment-variables/envvars-precedence/ "Docker Docs: Environment variable precedence").

| Profile | Adds | Primary assertions | Status |
|---|---|---|---|
| `core` | NameNode, DataNode, ResourceManager, NodeManager | HDFS I/O; YARN WordCount; exact counts | Demonstrated [\[7\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38378261106 "Actions run 38378261106 (core, Hive, standalone Spark)") |
| `hive` | HiveServer2 + PostgreSQL Metastore | Beeline `SELECT 1`; HiveQL results | Demonstrated [\[7\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38378261106 "Actions run 38378261106 (core, Hive, standalone Spark)") |
| `spark` | Standalone master and worker | Worker `ALIVE`; Spark = MapReduce output | Demonstrated [\[7\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38378261106 "Actions run 38378261106 (core, Hive, standalone Spark)") |
| `full` | Core + Hive + Spark | Sequential MR → Hive → Spark | Demonstrated [\[8\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38378261105 "Actions run 38378261105 (full stack)") |
| `distributed` | DataNode 2, NodeManager 2, Spark worker 2 | 2 replicas on distinct DataNodes; Spark on 2 hosts | Demonstrated [\[9\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38378261082 "Actions run 38378261082 (distributed)") |
| `scale` | 16 KiB blocks, many files | Splits > files; counters; all-block replication | Demonstrated [\[10\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38383224133 "Actions run 38383224133 (scale, passed)") |
| `resilience` | 10 s heartbeat recheck (this profile only) | Stop DN2 → read + job → restart → replicas restored | Demonstrated [\[13\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38389170047 "Actions run 38389170047 (resilience, corrected and passed)") |
| `hdfs-ops` | HDFS operational tests | Safe mode, quotas, permissions, ACLs, snapshots | Pending |
| `yarn-advanced` | YARN limits and retries | Concurrency; 512 MiB ok; 768 MiB rejected; retry exhaustion | Pending |
| `spark-yarn` | Spark through YARN | Output equals MapReduce baseline | Pending |
| `trino` | Trino 446 via Hive Metastore | Query HDFS-backed table; compare rows | Pending |

```mermaid
flowchart LR
    BASE[docker-compose.yml] --> HIVE[+hive]
    BASE --> SPARK[+spark]
    HIVE --> FULL[full]
    SPARK --> FULL
    SPARK --> DIST[+distributed]
    DIST --> SCALE[+scale]
    DIST --> RES[+resilience]
    DIST --> OPS[+hdfs-ops / yarn-advanced]
    HIVE --> TRINO[+trino]
    SPARK --> SY[+spark-yarn]
```
*Figure 12.3 — Overlay composition (original; indicative).*

### Automation

- Nine workflows — core, full stack, distributed, scale, resilience, HDFS operations, advanced YARN, Spark-on-YARN and Trino — with automatic pull-request and push testing, daily scheduled runs and optional manual dispatch [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)") [\[16\]](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows "GitHub Docs: Events that trigger workflows").
- Workflows use minimal permissions, bounded timeouts, `pipefail`, `if: always()` diagnostics, artifact upload and cleanup [\[2\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/README.md "Repository README") [\[15\]](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax "GitHub Docs: Workflow syntax") [\[17\]](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts "GitHub Docs: Workflow artifacts").
- Scheduled runs use UTC and execute from the default branch; they may be delayed under load [\[16\]](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows "GitHub Docs: Events that trigger workflows").
- The pinned documentation for troubleshooting runs is [\[18\]](https://docs.github.com/en/actions/how-tos/troubleshoot-workflows "GitHub Docs: Troubleshooting workflows").

## GitHub Actions runner constraints

The standard hosted Linux runner for **public** repositories is documented as **4 vCPU, 16 GB RAM and 14 GB SSD** (private repositories: 2 vCPU, 8 GB); each job gets a fresh VM [\[14\]](https://docs.github.com/en/actions/reference/runners/github-hosted-runners "GitHub Docs: GitHub-hosted runners reference"). Matrix jobs therefore do not share a network or Docker daemon.

**Resource budget.** The README reports declared container memory ceilings summing to about 6 GB (full) and 6.1 GB (distributed) — limits, not measurements [\[2\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/README.md "Repository README"):

$$
\sum_i m_i^{\text{limit}}+M_{\text{host}}\le M_{\text{runner}}
$$

On a 16 GB runner that leaves about 9.9 GB for the host; on an 8 GB private runner only about 1.9 GB, and exit code **137** (out-of-memory kill) becomes the symptom to expect. The 14 GB disk also bounds image pulls and logs (derived).

## What can and cannot be simulated

| Capability | In a single-runner Compose lab? | Notes |
|---|---|---|
| HDFS read/write; replication to N DataNodes | ✅ | Proven with `fsck` [\[9\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38378261082 "Actions run 38378261082 (distributed)") |
| YARN containers; MapReduce splits and counters | ✅ | [\[10\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38383224133 "Actions run 38383224133 (scale, passed)") |
| Hive SQL via HS2 + Metastore | ✅ | Hive 2.3.x image |
| Spark standalone reading HDFS | ✅ | [\[7\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38378261106 "Actions run 38378261106 (core, Hive, standalone Spark)") |
| Spark on YARN | ✅ Feasible | Implemented; pending |
| DataNode crash and recovery | ✅ | [\[13\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38389170047 "Actions run 38389170047 (resilience, corrected and passed)") (harness-assisted) |
| HDFS safe mode, quotas, ACLs, snapshots | ✅ Feasible | Implemented; pending |
| NodeManager failure mid-job | ✅ Feasible | Roadmap Phase 2 |
| NameNode / ResourceManager HA | ⚠️ Functional only | More services; real-failure semantics not reproduced |
| Rack awareness | ⚠️ Partial | A topology script can label containers; no real rack network |
| Kerberos | ⚠️ Feasible | Add a KDC; complexity and time cost |
| Network partitions / latency | ⚠️ Possible | Shared host kernel |
| Independent machine or disk failures | ❌ | Shared failure domain |
| Production throughput, skew, GC | ❌ | No performance claims |
| A cluster across GitHub-hosted runners | ❌ | Isolated VMs per job; self-hosted runners or VMs needed |

### Industrial precedent

LinkedIn built **Dynamometer**, which "accurately fakes thousands of DNs on a small fraction of the hardware" for NameNode scale testing [\[89\]](https://engineering.linkedin.com/blog/2018/02/dynamometer--scale-testing-hdfs-on-minimal-hardware-with-maximum "LinkedIn: Dynamometer (2018)"), and **DynoYARN** for simulated YARN clusters and workload replay [\[91\]](https://www.hpcwire.com/bigdatawire/2021/09/13/linkedin-open-sources-tech-behind-10000-node-hadoop-cluster/ "HPCwire: LinkedIn Open Sources Tech Behind 10,000-Node Hadoop Cluster (2021)"). These tools target specific components with high fidelity — the same strategy the lab follows with explicit scope limits.

## Questions and answers

<details><summary><b>Q1.</b> Why not run one Hadoop cluster across several GitHub-hosted runners?</summary>

Each job runs on its own fresh VM with its own Docker daemon [\[14\]](https://docs.github.com/en/actions/reference/runners/github-hosted-runners "GitHub Docs: GitHub-hosted runners reference"); you would need self-hosted runners or an overlay network, and then you would be testing the network rather than Hadoop.
</details>

<details><summary><b>Q2.</b> What does a 16 GB runner allow for the distributed profile?</summary>

Declared limits total about 6.1 GB, leaving about 9.9 GB for the host; measure real usage before adding services.
</details>

<details><summary><b>Q3.</b> Why path-filter heavy workflows?</summary>

To avoid starting multi-gigabyte Docker stacks for documentation-only changes [\[2\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/README.md "Repository README").
</details>

<details><summary><b>Q4.</b> Which ladder level does the scale profile reach?</summary>

L4: multi-block inputs, all blocks replicated on distinct DataNodes and Spark input processed on at least two hosts [\[3\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/VALIDATION.md "Validation evidence (docs/VALIDATION.md)").
</details>

<details><summary><b>Q5.</b> Why isolate test-only tuning in overlays?</summary>

So regular profiles do not inherit unrealistic settings; the 16 KiB minimum block size and the 10 s heartbeat recheck are unsafe for production [\[3\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/VALIDATION.md "Validation evidence (docs/VALIDATION.md)").
</details>

<details><summary><b>Q6.</b> What would "HA tested" require?</summary>

Two NameNodes with shared edits, a failover controller and coordination service, and assertions that clients continue after the active NameNode is killed ([Ch15](Ch15-Roadmap-and-Testing-Model), Phase 6).
</details>

## Further reading

- [\[2\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/README.md "Repository README") · [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)") · [\[14\]](https://docs.github.com/en/actions/reference/runners/github-hosted-runners "GitHub Docs: GitHub-hosted runners reference") · [\[19\]](https://docs.docker.com/compose/how-tos/startup-order "Docker Docs: Compose startup order and healthchecks") · [\[89\]](https://engineering.linkedin.com/blog/2018/02/dynamometer--scale-testing-hdfs-on-minimal-hardware-with-maximum "LinkedIn: Dynamometer (2018)")

---
[◀ Ch11 · Architecture Evolution](Ch11-Architecture-Evolution) · [🏠 Home](Home) · [Ch13 · Experimental Results ▶](Ch13-Experimental-Results)
