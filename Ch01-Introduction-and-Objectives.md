# Ch01 · Introduction, Goals and Objectives

[🏠 Home](Home) · [Ch02 · Hadoop Foundations ▶](Ch02-Hadoop-Foundations)

---

## Motivation

Distributed data platforms fail in ways that unit tests never reveal: a classpath problem that appears only when YARN launches a container, a failure-detection timeout longer than a test's patience, a safety limit that rejects an "obviously valid" configuration. Teams usually discover such issues on shared staging clusters, which are expensive, slow to reset and hard to reproduce.

This project asks a more modest but more testable question: **how much of the Hadoop ecosystem's integration and failure behaviour can be exercised inside disposable CI environments — and how honestly can we describe the gap between that simulation and a real cluster?**

The aim is broader than "start Hadoop in Docker". The framework is intended to test real service interactions, distributed storage and computation, worker behaviour, data correctness and recovery through repeatable pipelines [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").

![Simulation lab architecture](images/fig-lab-architecture.png)
*Figure 1.1 — The lab at a glance: Compose profiles on a GitHub-hosted runner, driven by an assertion harness (original; solid = demonstrated, dashed = implemented and awaiting live evidence).*

## Research questions

| # | Question | Answered in |
|---|---|---|
| **RQ1** | Can real HDFS, YARN, MapReduce, Hive and Spark services be provisioned, exercised and destroyed automatically inside GitHub-hosted runners within CI time and memory limits? | [Ch12](Ch12-Lab-Design-and-Strategy), [Ch13](Ch13-Experimental-Results) |
| **RQ2** | Which distributed behaviours — replica placement, multi-worker execution, failure detection and recovery — can be demonstrated with several containers on one host? | [Ch13](Ch13-Experimental-Results) |
| **RQ3** | How should evidence be graded so that claims never exceed what was actually tested? | [Ch12](Ch12-Lab-Design-and-Strategy) |
| **RQ4** | Which behaviours inherently require real multi-host or production infrastructure? | [Ch14](Ch14-Limitations-and-Reality-Gap) |
| **RQ5** | Can the lab serve as a foundation for research on HDFS-style architectures? | [Ch17](Ch17-HDFS-Design-Space-and-Research), [Ch18](Ch18-Research-Methodology) |

## Goals and objectives

**Primary objective.** Make GitHub Actions behave like a small, disposable data-platform integration-test environment: start a representative Hadoop ecosystem, execute real data-processing work, validate both system state and output correctness, capture diagnostics and clean up reliably [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").

**Specific objectives**

1. **Simulate a real Hadoop ecosystem** — run actual HDFS, YARN, MapReduce, Hive and Spark services together, not mocks.
2. **Test cross-engine interoperability** — process deterministic input with different engines, compare results, and let SQL engines consume HDFS-backed data through shared metadata.
3. **Simulate multiple workers** — two DataNodes, two NodeManagers and two Spark workers, to test registration, replica placement and task execution.
4. **Test operational behaviour** — safe mode, quotas, permissions, ACLs, snapshots, resource limits, application retries, worker interruption and recovery.
5. **Automate the lifecycle** — provision, wait for readiness, assert, collect diagnostics, upload artifacts, clean up.
6. **Stay extensible** — independent Compose overlays, scripts and workflows so failures remain attributable and heavy stacks are selected separately.

**Non-goals.** The lab does not replace a production cluster or a performance laboratory. It is a repeatable CI test bed for integration and selected distributed-system behaviours [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").

## Approach in brief

- **Containerised topology.** A base Docker Compose stack (NameNode, DataNode, ResourceManager, NodeManager) is extended by **overlays** for Hive, Spark, extra workers, scale and resilience experiments. The community Big Data Europe images [\[21\]](https://github.com/big-data-europe/docker-hadoop "Big Data Europe: docker-hadoop") [\[22\]](https://github.com/big-data-europe/docker-hive "Big Data Europe: docker-hive") [\[23\]](https://github.com/big-data-europe/docker-spark "Big Data Europe: docker-spark") provide the Hadoop 3.2.1 / Hive 2.3.2 / Spark 3.0 compatibility set.
- **Assertion harness.** Every run follows *readiness checks → workload execution → state and data assertions → diagnostics → cleanup*.
- **Workflows.** Nine GitHub Actions workflows trigger on pull requests and pushes with daily scheduled runs [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)") [\[5\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/tree/main/.github/workflows "GitHub Actions workflows").
- **Graded evidence.** Claims are classified on an *evidence ladder* from "service registered" to "high availability tested" ([Ch12](Ch12-Lab-Design-and-Strategy#the-evidence-ladder)).

## Outcomes at a glance

| Demonstrated by runtime diagnostics | Implemented, live evidence pending |
|---|---|
| Core HDFS, YARN, MapReduce [\[7\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38378261106 "Actions run 38378261106 (core, Hive, standalone Spark)") | HDFS operations: safe mode, quotas, permissions, ACLs, snapshots |
| Hive and standalone Spark [\[7\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38378261106 "Actions run 38378261106 (core, Hive, standalone Spark)") | Advanced YARN: concurrency, memory limits, retry exhaustion |
| Full-stack integration [\[8\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38378261105 "Actions run 38378261105 (full stack)") | Spark on YARN |
| Distributed topology (2 DataNodes, 2 NodeManagers, 2 Spark workers) [\[9\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38378261082 "Actions run 38378261082 (distributed)") | Trino over Hive Metastore and HDFS |
| Scale experiment: 19,200 records, 48 blocks and splits [\[10\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38383224133 "Actions run 38383224133 (scale, passed)") | |
| DataNode outage and recovery [\[13\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38389170047 "Actions run 38389170047 (resilience, corrected and passed)") | |

**Key limitation.** Several containers on one runner are **not** a multi-host cluster: they share a failure domain, kernel, disk and network. NameNode/ResourceManager high availability, Kerberos, independent machine failures and production-scale throughput are not demonstrated [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)"). Details in [Ch14](Ch14-Limitations-and-Reality-Gap).

## How to read this wiki

The wiki is deliberately **not limited to this simulation**. Parts II and III are a self-contained Hadoop reference; Part V is a research companion for HDFS architecture work. Part IV connects theory to experiment: each concept chapter has an *In the lab* section that points to the concrete profile and evidence.

![Layered testing model](images/fig-testing-layers.png)
*Figure 1.2 — Layered testing model and status (original). Discussed in [Ch15](Ch15-Roadmap-and-Testing-Model).*

## Questions and answers

<details><summary><b>Q1.</b> Why simulate in CI rather than use a shared test cluster?</summary>

Disposable environments give a known starting state on every run, evidence archived per run and automatic triggering on every change. A shared cluster is closer to production but harder to reset, reproduce and audit.
</details>

<details><summary><b>Q2.</b> Why does the project care so much about "levels of evidence"?</summary>

"The DataNode container started" and "a job survived a DataNode failure" are very different claims. Grading evidence prevents over-claiming, which is the commonest failure of infrastructure experiments.
</details>

<details><summary><b>Q3.</b> Does the lab show that Hadoop works across several GitHub runners?</summary>

No. Each Actions job has its own runner and Docker daemon; multi-worker profiles are several containers on **one** runner [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").
</details>

<details><summary><b>Q4.</b> Can the pending profiles be counted as completed experiments?</summary>

Not yet. They passed static and regression checks (shell syntax, Python compilation, YAML parsing, Compose dependency checks, workflow-trigger assertions, a 14-assertion regression suite) but need successful live runs and diagnostics [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").
</details>

<details><summary><b>Q5.</b> Who is this wiki for?</summary>

Engineers learning Hadoop, practitioners building CI for data platforms, and researchers working on HDFS-style storage and scheduling.
</details>

## Further reading

- Project Technical Review [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)") · Repository [\[1\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/ "Repository: hadoop-ecosystem-simulation-lab") · Validation notes [\[3\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/VALIDATION.md "Validation evidence (docs/VALIDATION.md)") · Hadoop cluster setup [\[36\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-common/ClusterSetup.html "Hadoop Cluster Setup (3.2.1)")

---
[🏠 Home](Home) · [Ch02 · Hadoop Foundations ▶](Ch02-Hadoop-Foundations)
