# Ch11 · Simulation Evidence and the Reality Gap

[Home](Home) · Prev: [Ch10](Ch10-Simulation-Strategy) · Next: [Ch12 Industry adoption](Ch12-Industry-Adoption)

## CI evidence

From [`docs/VALIDATION.md`](https://github.com/anuxlab/hadoop-gha-sandbox/blob/main/docs/VALIDATION.md) **[V]** (state at the time this wiki was written — re-check the Actions tab):

| Profile | Run ID | Evidence observed | Result |
|---|---|---|---|
| Core | `38378261106` | 1 DataNode + 1 NodeManager; 1 live replica; YARN `SUCCEEDED`; exact WordCount output | ✅ |
| Hive | `38378261106` | Core prerequisite OK; PostgreSQL + Hive healthy; all expected pairs returned | ✅ |
| Standalone Spark | `38378261106` | 1 live worker; Spark output = MapReduce output | ✅ |
| Full stack | `38378261105` | MR + Hive + Spark on one stack | ✅ |
| Distributed | `38378261082` | 2 DN + 2 NM; `fsck`: 2 replicas on distinct endpoints; Spark probe on 2 hosts | ✅ |
| Scale | `38383224133` | 24 × 800 = 19,200 records; 48 splits; 2 reducers; 48 blocks × 2 live replicas; Spark input on 2 hosts; outputs match | ✅ |
| Scale (first attempt) | `38382194755` | `put` rejected: block size 16384 < minimum 1048576 | ❌ → fixed |
| Resilience (first attempt) | `38387453329` | DN2 stopped but still reported live for the 240 s wait | ❌ → fix in overlay; **live pass pending in README** |

> ✏️ **Maintainer to-do:** after the next green resilience run, add its run ID here and in `docs/VALIDATION.md`.

## Derived numbers

All **[D]** — arithmetic from the cited run data:

| Quantity | Computation | Value |
|---|---|---|
| Input records | $24 \times 800$ | 19,200 |
| Splits per file | $48 / 24$ | 2 |
| Block replicas checked | $48 \times 2$ | 96 |
| Default DataNode expiry | $2(300)+10(3)$ s | 630 s ≈ 10.5 min |
| Resilience-overlay expiry | $2(10)+10(3)$ s | 50 s |
| Harness wait (initial) | given | 240 s < 630 s ⇒ timeout |

The last three rows reproduce, from the heartbeat formula in [Ch02](Ch02-HDFS#mathematics), why the first resilience attempt *had to* time out and why the overlay fixes it.

## Failures as lessons

Both CI failures were **configuration-semantics** bugs that mirror real operational knowledge:

1. **Minimum block size guard.** HDFS refuses blocks smaller than `dfs.namenode.fs-limits.min-block-size` (1 MiB default in 3.2.1). Real clusters keep this guard to prevent metadata explosion; the fix lowers it *only* in the isolated scale overlay and adds a `hdfs getconf -confKey` preflight **[V]**.
2. **Failure detection latency.** HDFS is deliberately slow to declare a DataNode dead (≈10.5 min by default) to avoid replication storms on transient blips. A test that assumes immediate detection is wrong; real operators tune this trade-off **[D]**.

> Diagnostic discipline the repo encodes: *change one cause at a time; don't raise timeouts to compensate for a wrong config value* **[V]**.

## Reality scorecard

Scale: **0** not covered · **1** partial / indirect / pending · **2** covered, but with a significant fidelity gap (e.g., single host, older version) · **3** covered at the level claimed, with retained evidence.
*These scores are the wiki author's judgement from the README and VALIDATION.md; they are not an official metric.*

| Area | Item | Score | Why |
|---|---|:-:|---|
| **Functional integration** | HDFS + YARN + MapReduce | 3 | Exact-output assertions, real YARN jobs |
| | Hive (HS2 + PG Metastore) | 2 | Real SQL, but Hive 2.3.x image |
| | Spark with HDFS | 2 | Standalone master, **not Spark-on-YARN** |
| | MR ↔ Spark equivalence | 3 | Normalised output comparison |
| **Data distribution** | Replication on distinct DataNodes | 3 | `fsck` evidence (still one host) |
| | Multi-block / multi-split reads | 3 | 48 splits/blocks verified |
| | Multi-host Spark data path | 2 | Hosts = containers on one VM |
| **Fault tolerance** | DataNode loss + recovery | 1 | Implemented; live pass pending in README |
| | NameNode HA / failover | 0 | Not claimed |
| | Rack-aware placement | 0 | Not claimed |
| | Network partitions | 0 | Not claimed |
| **Security** | Kerberos / authorisation | 0 | Explicitly excluded |
| **Performance & scale** | Production throughput | 0 | Shared host; no claims |
| | Parallelism at small scale | 1 | Bounded (≤ 128 files, ≤ 128,000 records) |
| **Operations** | Rolling upgrades / version matrix | 0 | Single pinned image set |
| **Test engineering** | Assertions, diagnostics, parser regressions | 3 | Strong evidence discipline |

**Category means** (unweighted): functional 2.5 · distribution 2.7 · fault tolerance 0.25 · security 0 · performance/scale 0.5 · operations 0 · test engineering 3.

**Reading:** the lab is strong where the claim is *"these components integrate and produce correct results, with data genuinely spread across multiple workers"*, and deliberately silent about *failure domains, security, performance and upgrades* — which are precisely what Uber and LinkedIn describe as their hard problems (NameNode throughput, upgrade risk, rolling deployment) **[V]**.

## How the simulation connects to reality

| Transfers to real deployments | Does not transfer |
|---|---|
| Config correctness and classpath/launch properties | Hardware failure modes, correlated outages |
| Job and SQL logic correctness | Cluster-scale shuffle/skew/GC behaviour |
| Readiness semantics (service up ≠ job works) | NameNode at 10⁸–10⁹ objects (Uber/LinkedIn scale **[V]**) |
| Replication and block-placement *mechanics* | Real rack topology and network oversubscription |
| Regression guarding of parser/harness logic | Multi-tenant scheduling under contention |

For *scale* fidelity, industry builds dedicated tools (Dynamometer, DynoYARN **[V]**) rather than relying on small functional labs.

## Questions and answers

<details><summary><b>Q1.</b> Why did the first resilience run fail even though HDFS behaved correctly?</summary>

The harness waited 240 s but Hadoop's default expiry is ≈ 630 s; the "outage-time" assertions never ran **[V][D]**.
</details>

<details><summary><b>Q2.</b> What is the single most valuable next step to increase realism?</summary>

Add a **Spark-on-YARN** profile and obtain a live green resilience run; both close gaps between "what's tested" and "what many clusters run".
</details>

<details><summary><b>Q3.</b> Why don't we convert the scorecard into one percentage?</summary>

The categories aren't commensurable (a security gap isn't offset by perfect WordCount); a single number would hide the pattern.
</details>

<details><summary><b>Q4.</b> Does a green `distributed` run show HDFS tolerates machine loss?</summary>

No. It shows two DataNodes registered and blocks have two live replicas on distinct endpoints; it doesn't kill machines **[V]**.
</details>

<details><summary><b>Q5.</b> How would you test that 16 KiB blocks aren't leaking into other profiles?</summary>

Assert via `hdfs getconf -confKey dfs.blocksize` in each profile (the scale harness already preflights both values) **[V]**.
</details>

## Sources

- `docs/VALIDATION.md` **[V]** — <https://github.com/anuxlab/hadoop-gha-sandbox/blob/main/docs/VALIDATION.md>
- Repository README **[V]** — <https://github.com/anuxlab/hadoop-gha-sandbox>
- Uber (2018) **[V]** — <https://www.uber.com/blog/scaling-hdfs/>
- LinkedIn (2021, 2018) **[V]** — <https://engineering.linkedin.com/blog/2021/the-exabyte-club--linkedin-s-journey-of-scaling-the-hadoop-distr>
