# Ch00 · Project Overview and Naming

[Home](Home) · Next: [Ch01 Foundations](Ch01-Hadoop-Foundations)

## What this repository is

According to its [README](https://github.com/anuxlab/hadoop-gha-sandbox), the project is *"a small, reusable integration-test framework for validating HDFS, YARN/MapReduce, Hive, and standalone Spark architectures in Docker Compose and CI/CD pipelines"*. It runs **real service processes and real jobs**, then validates them with **explicit assertions and retained diagnostics**.

```mermaid
flowchart LR
    A[Compose overlays<br/>core · hive · spark · distributed · scale · resilience] --> B[scripts/run-profile.sh]
    B --> C[Assertion harness<br/>HDFS · YARN · Hive · Spark]
    C --> D[Diagnostics artifacts<br/>logs · fsck · compose-ps]
    E[GitHub Actions workflows<br/>PR · push · daily cron] --> B
```
*Figure 0.1 — Original diagram of the repository's test flow (derived from the README).*

Seven profiles exist: `core`, `hive`, `spark`, `full`, `distributed`, `scale`, `resilience` (see [Ch10](Ch10-Simulation-Strategy)).

## What it is not

The README is explicit, and this wiki keeps the same discipline:

- Not a production Hadoop distribution.
- All containers of a profile share **one Docker host, kernel, disk subsystem and network**.
- It does **not** test independent machine failures, high availability, Kerberos, rack-aware placement across real racks, or production-scale throughput.
- Separate GitHub Actions matrix jobs each get their own runner and Docker daemon, so they **do not form a cross-runner Hadoop cluster**.

> **Clarification worth stating early.** The simulation is *"a multi-container cluster on one runner"*, not *"a cluster spread across several runners"*. The name and docs should not suggest otherwise.

## Exploration timeline

From [`docs/VALIDATION.md`](https://github.com/anuxlab/hadoop-gha-sandbox/blob/main/docs/VALIDATION.md):

| Step | What was explored | Outcome |
|---|---|---|
| 1 | Core HDFS + YARN + MapReduce WordCount | Passed (run `38378261106`) |
| 2 | Hive over PostgreSQL metastore | Passed (same run) |
| 3 | Standalone Spark vs MapReduce output equality | Passed (same run) |
| 4 | Full stack, then distributed (2 DataNodes/NodeManagers/Spark workers) | Passed (`38378261105`, `38378261082`) |
| 5 | Scale profile: many blocks/splits | First attempt failed on NameNode minimum block size (`38382194755`); fixed and passed (`38383224133`) |
| 6 | Resilience: stop a DataNode, read, run job, recover | First attempt failed on heartbeat timing (`38387453329`); fix isolated to a resilience-only overlay, awaiting a live pass at the time of the README |

Details and lessons: [Ch11](Ch11-Simulation-Evidence-and-Reality-Gap).

## A better repository name

### Why rename at all?

| Observation | Consequence |
|---|---|
| `gha` ties the name to one CI vendor, but the README documents [porting to GitLab CI / Jenkins](https://github.com/anuxlab/hadoop-gha-sandbox#porting-the-tests-to-another-cicd-system). | The asset is portable; the name is not. |
| `sandbox` is vague. | The repo is really a *test framework / lab* with assertions and evidence. |
| It validates **layers of claims** (registered → succeeded → replicated → multi-host → resilient). | A name with "ci" and "lab" or "testbed" conveys this better than "sandbox". |

### Candidates

| Name | Pros | Cons |
|---|---|---|
| **`hadoop-ecosystem-ci-lab`** ⭐ | Says what it covers (ecosystem), where it runs (CI), and its nature (lab) | Slightly long |
| `hadoop-compose-testbed` | Precise about the technique (Docker Compose) and purpose (testbed) | Less obvious CI angle |
| `bigdata-ci-lab` | Room to add Ozone, Iceberg, Trino, Kafka without renaming | Less discoverable for "Hadoop" searches |
| `hadoop-in-a-runner` | Memorable, hints at the single-runner constraint | Cute rather than descriptive |
| `miniyarn-lab` | Short | Under-sells HDFS/Hive/Spark |

**Recommendation:** `hadoop-ecosystem-ci-lab`, with the repo description *"Docker Compose integration-test lab for HDFS, YARN, MapReduce, Hive and Spark — runs real jobs in CI with explicit evidence levels."*

### How to rename safely

1. Repository → *Settings* → *General* → *Repository name*. GitHub redirects the old URL for web and git operations.
2. Update README links, badges and any docs that hard-code `hadoop-gha-sandbox`.
3. Update local remotes: `git remote set-url origin https://github.com/anuxlab/<new-name>.git`.
4. The wiki remote follows the repo name: `<new-name>.wiki.git`.
5. Keep the old name in the README's first paragraph for a release or two for searchability.

## Questions and answers

<details><summary><b>Q1.</b> Does the repo prove that Hadoop works across several GitHub runners?</summary>

No. Each Actions job has its own runner and Docker daemon, and the README states matrix jobs do not form a cross-runner Hadoop cluster. All multi-worker profiles run as several containers on **one** runner.
</details>

<details><summary><b>Q2.</b> Why is the version set "deliberately older"?</summary>

The images (`bde2020/*` Hadoop 3.2.1, Hive 2.3.2, Spark 3.0.0) are a mutually compatible community set. The README warns to verify Java/Hadoop/Hive/Spark/Python compatibility together before bumping any tag.
</details>

<details><summary><b>Q3.</b> What are the "levels of evidence" the README asks authors to distinguish?</summary>

"Service registered", "job succeeded", "replication verified", "multiple workers actually executed tasks", and "high availability tested". They are different claims; the repo only claims the first four in specific profiles and explicitly does **not** claim HA.
</details>

<details><summary><b>Q4.</b> Is renaming the repo risky for existing links?</summary>

GitHub redirects the old repository URL, but redirects can break if a new repo is later created under the old name. Update hard-coded links anyway.
</details>

<details><summary><b>Q5.</b> Why does the README say credentials are "test-only"?</summary>

They come from the community images' defaults. Production data or reused credentials must never enter this sandbox.
</details>

## Sources

- Repository README — <https://github.com/anuxlab/hadoop-gha-sandbox> **[V]**
- `docs/VALIDATION.md` — <https://github.com/anuxlab/hadoop-gha-sandbox/blob/main/docs/VALIDATION.md> **[V]**
