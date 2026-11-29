# Ch10 · Simulation Strategy on GitHub Actions

[Home](Home) · Prev: [Ch09](Ch09-Architecture-Evolution) · Next: [Ch11 Evidence and reality gap](Ch11-Simulation-Evidence-and-Reality-Gap)

## The evidence ladder

The README's central design rule is to *scale the test properties you need to prove, not the number of containers*, and to keep claims at the right level **[V]**:

```mermaid
flowchart TB
    L1["L1 · Service registered<br/>(DataNode / NodeManager / Spark worker visible)"] --> L2["L2 · Job succeeded<br/>(YARN SUCCEEDED + exact output)"]
    L2 --> L3["L3 · Replication verified<br/>(fsck: live replicas on distinct DataNodes)"]
    L3 --> L4["L4 · Multiple workers actually executed work<br/>(counters, executor hosts for real partitions)"]
    L4 --> L5["L5 · Failure tolerated<br/>(DataNode stopped, read + job succeed, recovery)"]
    L5 --> L6["L6 · High availability / security / real topology<br/>(NN HA, Kerberos, racks, partitions) — NOT claimed"]
```
*Figure 10.1 — Evidence ladder derived from the README's guidance (original diagram).*

## Profiles and overlays

All overlays extend the base `docker-compose.yml`; they do not duplicate service definitions **[V]**.

| Profile | Adds | Primary assertions |
|---|---|---|
| `core` | Base: NameNode, DataNode, ResourceManager, NodeManager | HDFS I/O, YARN WordCount, exact counts |
| `hive` | HiveServer2 + PostgreSQL Metastore | Beeline `SELECT 1`; HiveQL results from HDFS |
| `spark` | Standalone Spark master + worker | Worker `ALIVE`; Spark = MapReduce output |
| `full` | Core + Hive + Spark | Sequential MR → Hive → Spark on one stack |
| `distributed` | DataNode 2, NodeManager 2, Spark worker 2 | 2 replicas on distinct DataNodes; Spark on 2 hosts |
| `scale` | 16 KiB blocks (+ min-block-size), many files | Splits > files; counters; all-block replication; Spark input on ≥2 hosts |
| `resilience` | 10 s heartbeat recheck (this profile only) | Stop DN2 → read + job succeed → restart → replicas recover |

```mermaid
flowchart LR
    BASE[docker-compose.yml] --> HIVE[+hive]
    BASE --> SPARK[+spark]
    HIVE --> FULL[full]
    SPARK --> FULL
    SPARK --> DIST[+distributed]
    DIST --> SCALE[+scale]
    DIST --> RES[+resilience]
```
*Figure 10.2 — Overlay composition (original).*

### Automation

- `test-hadoop.yml` (core/Hive/Spark matrix) runs on **PRs, pushes to `main`, and daily**; full-stack, distributed, scale and resilience workflows are **path-filtered** on PR/push and also run **daily** **[V]**.
- Workflows use minimal `contents: read` permissions, bounded timeouts, `pipefail`, `if: always()` diagnostics collection, artifact upload (7 days; 14 days for scale/resilience) and cleanup **[V]**.
- Scheduled runs use UTC, execute from the default branch, and may be delayed under load **[V]**.

## GitHub Actions runner constraints

GitHub's documentation lists the standard hosted Linux runner for **public repositories** as **4 vCPU, 16 GB RAM, 14 GB SSD**, with use "free and unlimited on public repositories"; the private-repo standard Linux runner is **2 vCPU / 8 GB** **[V]**. Each job gets a fresh VM, so jobs do not share a network or daemon.

### Resource budgeting

The README says declared container memory ceilings sum to ≈ **6 GB (full)** and **6.1 GB (distributed)**, and they are *limits not measurements* **[V]**. A simple budget check:

$$
\sum_{i} m_i^{\text{limit}} + M_{\text{host}} \le M_{\text{runner}}
$$

For a 16 GB public runner: $6.1 + M_{\text{host}} \le 16$ → ≈ 9.9 GB headroom for Docker, page cache and the OS. On a 2-vCPU/8 GB private runner the same stack leaves ≈ 1.9 GB — tight; exit code **137** (OOM kill) is the symptom the README warns about **[V]**. The 14 GB disk also constrains image pulls and logs **[D]**.

## What can and cannot be simulated

| Capability | In a single-runner Compose lab? | Notes |
|---|---|---|
| HDFS read/write, replication to N DataNodes | ✅ Yes | Proven by `fsck` locations **[V]** |
| YARN containers, MapReduce splits/counters | ✅ Yes | **[V]** |
| Hive SQL via HS2 + Metastore | ✅ Yes (Hive 2.3.x image) | **[V]** |
| Spark standalone reading HDFS | ✅ Yes | **[V]** |
| Spark **on YARN** | ✅ Feasible, not yet in repo | Suggested profile |
| DataNode crash and recovery | ✅ Yes (container stop/start) | Resilience profile; live pass pending in README **[V]** |
| NameNode HA (JournalNodes/ZooKeeper failover) | ⚠️ Feasible functionally | More containers; failover logic testable, real-failure semantics not |
| Rack awareness | ⚠️ Partially | A topology script can *label* containers with fake racks; no real rack network |
| Kerberos | ⚠️ Feasible | Add a KDC container; complexity and time cost |
| Network partitions / latency | ⚠️ Possible with traffic-control tooling | Proposal; shared host kernel |
| Independent machine / disk failures | ❌ No | Shared kernel/disk **[V]** |
| Production-scale throughput, skew, GC behaviour | ❌ No | README states no throughput claims **[V]** |
| A cluster **across** GH-hosted runners | ❌ No | Isolated VMs per job **[V]**; self-hosted runners/VMs would be required |

### Industrial precedent

LinkedIn built **Dynamometer**, which *"accurately fakes thousands of DNs on a small fraction of the hardware"* focused on the NameNode **[V]**, and **DynoYARN**, which spins up simulated YARN clusters of arbitrary size and replays workloads **[V]**. Those tools target *specific* components with high fidelity — the same strategy this repo follows with explicit scope limits.

## Next experiments

| Priority | Experiment | Evidence level gained |
|---|---|---|
| 1 | Confirm the **resilience** profile passes live and record its run ID | L5 |
| 2 | `spark-on-yarn` profile (`--master yarn`, client and cluster modes) | Realistic integration |
| 3 | Version matrix: Hadoop 3.4.x/3.5.0 with compatible Spark/Hive (check Java 17 gap **[V]**) | Upgrade-path evidence |
| 4 | NameNode HA with automatic failover (JournalNodes + ZooKeeper) | Toward L6 |
| 5 | Ozone or S3-compatible store overlay | Disaggregation experiments (Ch09) |
| 6 | Iceberg tables on HDFS with Spark/Trino | Lakehouse path (Ch08) |
| 7 | Fake rack topology + placement assertions via `fsck -racks` | Placement logic |
| 8 | Fault injection (latency/loss) on a single DataNode link | Resilience under degradation |

## Questions and answers

<details><summary><b>Q1.</b> Why not run one Hadoop cluster across several GitHub-hosted runners?</summary>

Each job runs on its own fresh VM with its own Docker daemon; matrix jobs don't form a shared network **[V]**. You would need self-hosted runners or a tunnel/overlay network — and then you're testing your networking, not Hadoop.
</details>

<details><summary><b>Q2.</b> What does a 16 GB runner allow for the distributed profile?</summary>

Declared limits total ≈ 6.1 GB, leaving ≈ 9.9 GB for the host. Measure real usage before adding services.
</details>

<details><summary><b>Q3.</b> Why path-filter heavy workflows?</summary>

To avoid starting multi-GB Docker stacks for documentation-only changes **[V]**.
</details>

<details><summary><b>Q4.</b> Which ladder level does the scale profile reach?</summary>

L4: multi-block/multi-split inputs, all blocks replicated on distinct DataNodes, and actual Spark input processed on ≥ 2 hosts **[V]**.
</details>

<details><summary><b>Q5.</b> Why isolate test-only tuning (16 KiB min block, 10 s heartbeat recheck) in overlays?</summary>

So regular profiles don't inherit unrealistic settings; both are explicitly unsafe for production **[V]**.
</details>

<details><summary><b>Q6.</b> What would you need to claim "HA tested"?</summary>

Two NameNodes with a shared edit log (e.g., JournalNodes), a failover controller and coordination service, and assertions that clients continue after an active NameNode is killed — then still caveat the shared-host limits.
</details>

## Sources

- Repository README **[V]** — <https://github.com/anuxlab/hadoop-gha-sandbox>
- `docs/VALIDATION.md` **[V]** — <https://github.com/anuxlab/hadoop-gha-sandbox/blob/main/docs/VALIDATION.md>
- GitHub Docs, *GitHub-hosted runners* **[V]** — <https://docs.github.com/en/actions/reference/runners/github-hosted-runners>
- LinkedIn, *Dynamometer* **[V]** — <https://engineering.linkedin.com/blog/2018/02/dynamometer--scale-testing-hdfs-on-minimal-hardware-with-maximum>
- HPCwire on DynoYARN **[V]** — <https://www.hpcwire.com/bigdatawire/2021/09/13/linkedin-open-sources-tech-behind-10000-node-hadoop-cluster/>
- Spark, *Running on YARN* (Java gap) **[V]** — <https://spark.apache.org/docs/4.0.1/running-on-yarn.html>
