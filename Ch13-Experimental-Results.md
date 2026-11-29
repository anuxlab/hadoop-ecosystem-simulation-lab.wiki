# Ch13 · Experimental Results

[◀ Ch12 · Lab Design and Strategy](Ch12-Lab-Design-and-Strategy) · [🏠 Home](Home) · [Ch14 · Limitations and the Reality Gap ▶](Ch14-Limitations-and-Reality-Gap)

---

## Run-by-run evidence

All run identifiers link to the corresponding GitHub Actions run. Evidence reflects the Project Technical Review [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)") and validation notes [\[3\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/VALIDATION.md "Validation evidence (docs/VALIDATION.md)").

| Profile | Run | Evidence observed | Result |
|---|---|---|---|
| Core | [\[7\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38378261106 "Actions run 38378261106 (core, Hive, standalone Spark)") | 1 DataNode + 1 NodeManager; YARN `SUCCEEDED`; exact WordCount output | ✅ |
| Hive | [\[7\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38378261106 "Actions run 38378261106 (core, Hive, standalone Spark)") | Core prerequisite OK; PostgreSQL + Hive healthy; expected word/count pairs | ✅ |
| Standalone Spark | [\[7\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38378261106 "Actions run 38378261106 (core, Hive, standalone Spark)") | 1 live worker; Spark output = MapReduce output | ✅ |
| Full stack | [\[8\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38378261105 "Actions run 38378261105 (full stack)") | MapReduce, Hive and Spark in one Compose stack | ✅ |
| Distributed | [\[9\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38378261082 "Actions run 38378261082 (distributed)") | 2 DataNodes, 2 NodeManagers, 2 Spark workers; replicas on distinct endpoints; Spark probe on 2 hosts | ✅ |
| Scale (first attempt) | [\[11\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38382194755 "Actions run 38382194755 (scale, first attempt)") | `put` rejected: block size 16384 < minimum 1048576 | ❌ → fixed |
| Scale | [\[10\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38383224133 "Actions run 38383224133 (scale, passed)") | 19,200 records; 48 splits; 2 reducers; 48 blocks × 2 live replicas; outputs match | ✅ |
| Resilience (first attempt) | [\[12\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38387453329 "Actions run 38387453329 (resilience, first attempt)") | DataNode 2 stopped but still reported live after a 240 s wait | ❌ → fixed |
| Resilience | [\[13\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38389170047 "Actions run 38389170047 (resilience, corrected and passed)") | Outage, read, job, restart and replica restoration verified | ✅ |

### Topology expansion

| Service | Initial | Distributed |
|---|---|---|
| DataNodes | 1 | 2 |
| NodeManagers | 1 | 2 |
| Spark workers | 1 | 2 |
| HDFS replication target | 1 | 2 |

## Scale experiment

| Measure | Observed |
|---|---|
| Input files / lines per file | 24 / 800 |
| Input records | 19,200 |
| HDFS block size | 16 KiB |
| Blocks enumerated / MapReduce splits | 48 / 48 |
| Reduce tasks | 2 |
| Blocks with two live replicas on distinct DataNodes | 48 / 48 |
| Spark worker hosts that processed input | 2 |

The harness verified that every block had exactly two live replicas on distinct DataNodes, that the job created 48 splits from 24 multi-block files, that the record counter matched 19,200 and that Spark and MapReduce outputs were identical [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").

**Derived arithmetic.** $24\times800=19{,}200$ records; $48/24=2$ splits per file; $48\times2=96$ block replicas verified.

## Resilience experiment

Corrected run [\[13\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38389170047 "Actions run 38389170047 (resilience, corrected and passed)") established, in order:

1. two DataNodes registered and baseline input was readable;
2. DataNode 2 was stopped;
3. the NameNode detected a single live DataNode;
4. previously replicated input stayed readable during the outage;
5. a MapReduce WordCount completed and its output matched the baseline;
6. DataNode 2 restarted and re-registered;
7. the target replica count was restored and verified on two distinct DataNodes.

> **Important qualification.** The harness used `hdfs dfs -setrep -w` to restore the target replication after the node returned. The experiment therefore proves the controlled-availability scenario and the post-restart restoration procedure, but **does not isolate autonomous background re-replication** from harness intervention [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)"). Phase 3 of the roadmap addresses this ([Ch15](Ch15-Roadmap-and-Testing-Model)).

### Why the first attempt failed (derived)

HDFS declares a DataNode dead after $2T_{\text{recheck}}+10T_{\text{heartbeat}}$ ([Ch04](Ch04-HDFS#mathematics)):

| Setting | Computation | Result |
|---|---|---|
| Default | $2(300)+10(3)$ s | 630 s ≈ 10.5 min |
| Resilience overlay | $2(10)+10(3)$ s | 50 s |
| Harness wait (first attempt) | given | 240 s < 630 s → timeout |

## Failures as lessons

Both CI failures were **configuration-semantics** bugs that mirror real operational knowledge:

1. **Minimum block size guard.** HDFS refuses blocks below `dfs.namenode.fs-limits.min-block-size`. Production clusters keep this guard to prevent metadata explosion; the fix lowers it only inside the isolated scale overlay and adds a configuration preflight [\[3\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/VALIDATION.md "Validation evidence (docs/VALIDATION.md)").
2. **Failure-detection latency.** HDFS is deliberately slow to declare a DataNode dead, avoiding replication storms on transient blips. A test that assumes instant detection is wrong; real operators tune this trade-off.

> Diagnostic discipline: *change one cause at a time; do not raise a timeout to compensate for a wrong configuration value* [\[3\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/VALIDATION.md "Validation evidence (docs/VALIDATION.md)").

## Pending profiles — intended assertions

These passed static and regression checks (shell syntax, Python compilation, YAML parsing, Compose profile dependencies, workflow-trigger assertions, a regression suite of 14 passing assertions, ZIP integrity, patch application) — but those are source checks, not runtime proof [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").

| Profile | Intended behaviour | Status |
|---|---|---|
| `hdfs-ops` | Safe-mode write rejection; namespace and space quotas; POSIX permissions; named-user ACLs; snapshot immutability [\[29\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsPermissionsGuide.html "HDFS Permissions Guide (3.2.1)") [\[30\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsSnapshots.html "HDFS Snapshots (3.2.1)") | Pending |
| `yarn-advanced` | Concurrent applications; request at the 512 MiB maximum; rejection of 768 MiB; retry exhaustion [\[34\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-yarn/hadoop-yarn-site/CapacityScheduler.html "YARN Capacity Scheduler (3.2.1)") | Pending |
| `spark-yarn` | Spark through YARN; compare HDFS output with MapReduce [\[45\]](https://spark.apache.org/docs/3.0.0/running-on-yarn.html "Spark 3.0.0: Running on YARN") | Pending |
| `trino` | Query HDFS-backed table via Hive Metastore; compare rows [\[48\]](https://trinodb.github.io/docs.trino.io/446/connector/hive.html "Trino 446: Hive connector") | Pending |

Completion criterion for each: a successful Actions conclusion **and** explicit expected PASS assertions in the logs [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").

## Questions and answers

<details><summary><b>Q1.</b> Why did the first resilience run fail although HDFS behaved correctly?</summary>

The harness waited 240 s but the default expiry is about 630 s, so the outage-time assertions never ran.
</details>

<details><summary><b>Q2.</b> What exactly does the resilience pass prove?</summary>

Controlled availability during a single-DataNode outage and a working restoration procedure — not autonomous re-replication.
</details>

<details><summary><b>Q3.</b> Does a green <code>distributed</code> run show tolerance to machine loss?</summary>

No. Two DataNodes registered and blocks have two replicas on distinct endpoints, but containers share one host.
</details>

<details><summary><b>Q4.</b> How can leakage of 16 KiB blocks into other profiles be detected?</summary>

Assert `hdfs getconf -confKey dfs.blocksize` per profile; the scale harness already preflights both settings [\[3\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/VALIDATION.md "Validation evidence (docs/VALIDATION.md)").
</details>

<details><summary><b>Q5.</b> Why are the four advanced profiles not "results" yet?</summary>

They lack successful live Actions runs and archived diagnostics.
</details>

## Further reading

- [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)") · [\[3\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/VALIDATION.md "Validation evidence (docs/VALIDATION.md)") · [\[10\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38383224133 "Actions run 38383224133 (scale, passed)") · [\[13\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38389170047 "Actions run 38389170047 (resilience, corrected and passed)") · [\[28\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsUserGuide.html "HDFS User Guide (3.2.1)")

---
[◀ Ch12 · Lab Design and Strategy](Ch12-Lab-Design-and-Strategy) · [🏠 Home](Home) · [Ch14 · Limitations and the Reality Gap ▶](Ch14-Limitations-and-Reality-Gap)
