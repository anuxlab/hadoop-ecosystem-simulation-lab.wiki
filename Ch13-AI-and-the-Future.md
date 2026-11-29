# Ch13 · AI and the Future of the Hadoop Ecosystem

[Home](Home) · Prev: [Ch12](Ch12-Industry-Adoption) · Next: [Glossary](Glossary)

> **Reading guide.** Sections tagged **Fact** rest on cited sources. Sections tagged **Hypothesis** are research directions proposed by this wiki; they are *not* claims that anyone has demonstrated them on Hadoop. Several cited papers are **arXiv preprints** and may not be peer reviewed.

## AI workloads on Hadoop today

**Fact.**

- **Deep learning on YARN.** LinkedIn open-sourced **TonY** to run distributed TensorFlow natively on Hadoop, motivated by *hundreds of petabytes* of data already on its Hadoop clusters and the wish for complete control over cluster resources **[V]**.
- **HDFS as training-data storage.** In a 2023 ApacheCon session a ByteDance engineer describes HDFS as the storage base for machine-learning model training **[V]**; ByteDance's Hudi-based exabyte lake supports feature engineering and model training for recommendation **[V]**.
- **Spark as the feature-engineering engine** across HDFS and cloud stores (Uber's Spark workloads at hundreds of thousands of applications daily **[V]**).
- **Resource types beyond CPU/RAM.** Hadoop 3 generalised YARN resources so accelerators such as GPUs can be scheduled **[B — see Hadoop docs "Using GPU on YARN"; verify for your version]**.

## AI for the system

**Fact — configuration tuning research.** Spark SQL exposes **200+ configuration knobs** (memory, shuffle partitions…), motivating automatic tuning (MFTune, arXiv 2603.16450 **[V]**). Representative lines of work:

| Direction | Example | Status |
|---|---|---|
| **Retrieval-based "zero-execution" tuning** | *Zero-Execution Retrieval-Augmented Configuration Tuning of Spark Applications* (arXiv 2503.03826) releases a large suite of Spark queries with optimal configs and runtimes **[V]** | Preprint |
| **Multi-fidelity tuning for Spark SQL** | MFTune (arXiv 2603.16450) argues generic AutoML proxies don't keep the ranking consistency Spark SQL needs **[V]** | Preprint |
| **RL-based Spark tuning** | Performance-prediction network + improved Q-learning to search configuration space (*Sensors*, 2022) **[V]** | Peer-reviewed journal |
| **LLM-based DB / system tuning** | λ-Tune generates entire configuration scripts from large tuning context with GPT-4/Claude-class models (arXiv 2411.03500) **[V]**; survey *LLM × Data* (arXiv 2505.18458) covers LLMs for configuration tuning, RAG-enriched tuning experience, diagnosis **[V]** | Preprints |
| **LLM agents for storage tuning** | StorageXTuner (arXiv 2510.25017) uses executor/extractor/searcher/reflector agents with sandboxed benchmarking **[V]** | Preprint |

**Fact — what industry already automates without LLMs.** Uber's *Hadoop Manager* gates critical operations on safety checks (no missing/under-replicated blocks, balanced DataNodes) **[V]**; Uber's I/O observability pipeline provides a storage heat-map to tier and place data across on-prem and cloud **[V]**; LinkedIn's rolling-upgrade framework reports >99 % success **[V]**. These are natural *guardrails and data sources* for AI-driven operations.

## Research directions

All **Hypothesis**. Each lists the connection to this repo and a way to evaluate it.

1. **Verified LLM-assisted MapReduce → Spark migration.** An LLM proposes a Spark rewrite; the repo-style harness **asserts normalised output equality** against the MapReduce job (already done for WordCount **[V]**). *Evaluate:* equivalence rate and failure taxonomy across a corpus of real jobs.
2. **Agentic cluster operations with hard guardrails.** LLM agents plan operations (decommission, balance, upgrade) but execution passes through deterministic safety checks like Hadoop Manager's **[V]**. *Evaluate:* incidents prevented vs false blocks in replayed incident traces.
3. **Zero-execution tuning for Spark-on-YARN.** Retrieve similar historical jobs and propose configs without trial runs **[V]**; extend to YARN container sizing and shuffle settings. *Evaluate:* cost saved vs optimal, on a public query suite.
4. **Digital twins of clusters.** Combine replay simulators (DynoYARN **[V]**) with learned surrogates to predict queueing and failure impact before changes. *Evaluate:* surrogate error vs replay ground truth.
5. **AI-generated fault injection for CI.** Generate resilience scenarios (DataNode loss, slow disk, partial network failure) from incident reports, run them in the sandbox, and score *evidence level reached* ([Ch10](Ch10-Simulation-Strategy#the-evidence-ladder)). *Evaluate:* coverage of known failure classes and false-pass rate.
6. **Learned data placement and tiering.** Use access heat-maps **[V]** with learned policies for erasure-coding vs replication and hot/cold tiers. *Evaluate:* storage cost vs read-latency SLOs.
7. **Reproducible ML data on table formats.** Iceberg/Hudi snapshots over HDFS or object stores for time-travel training sets **[V for the architectures: OpenHouse, ByteDance]**. *Evaluate:* reproducibility and storage overhead.
8. **Natural-language analytics over Hive/Spark catalogs** with permission-aware query generation. *Evaluate:* correctness, cost and leakage against Ranger-style policies.

### Risks and open problems

- **Nondeterminism and hallucination:** a plausible but wrong configuration can crash a cluster; every AI action needs a verifier.
- **Evaluation validity:** tuning results on benchmark suites may not transfer to production skew and multi-tenancy.
- **Cost and latency of the AI loop itself** versus savings; the zero-execution line explicitly aims to avoid trial runs **[V]**.
- **Security and governance:** agents with cluster credentials are high-risk principals.
- **Honest simulation scope:** a single-host sandbox can validate logic and equivalence but not production-scale behaviour ([Ch11](Ch11-Simulation-Evidence-and-Reality-Gap)).

## Mathematics

### Configuration tuning as black-box optimisation

For workload $w$ and configuration vector $\theta \in \Theta$ (memory, parallelism, partitions…), runtime $T(w,\theta)$ is noisy and expensive:

$$
\theta^{*} = \arg\min_{\theta \in \Theta}\ \mathbb{E}\bigl[T(w,\theta)\bigr]
\quad \text{s.t.}\quad \mathrm{cost}(\theta)\le C,\ \ \mathrm{mem}(\theta)\le M
$$

**Bayesian optimisation** fits a surrogate and picks the next trial by an acquisition function such as Expected Improvement, with $f^{*}$ the best runtime so far:

$$
\mathrm{EI}(\theta) = \mathbb{E}\bigl[\max(0,\ f^{*} - T(\theta))\bigr]
$$

### Zero-execution (retrieval) tuning

Embed a query/plan $q$ as $\phi(q)$ and return the configuration of its nearest historical neighbours $\mathcal{N}_k$:

$$
\hat{\theta}(q) = \operatorname{agg}\bigl\{\theta_j^{*} : j \in \mathcal{N}_k(\phi(q))\bigr\},\qquad
\mathcal{N}_k(\phi(q)) = \text{top-}k\ \text{by}\ \cos\bigl(\phi(q), \phi(q_j)\bigr)
$$

### Scheduling as a Markov decision process

State $s_t$ = queue lengths and free resources, action $a_t$ = placement/preemption decision, reward penalising waiting time and SLA violations:

$$
\max_{\pi}\ \mathbb{E}\left[\sum_{t=0}^{\infty} \gamma^{t}\, r(s_t, a_t)\right],\qquad
r = -\alpha\,\overline{W} - \beta\,\mathbb{1}[\text{SLA miss}]
$$

### Cost of a tuning loop

If each trial costs $c_t$ and the loop needs $n$ trials, while the tuned job saves $\Delta$ per run over $R$ future runs, tuning is worthwhile only when

$$
n\,c_t < R\,\Delta
$$

This is why recurring jobs benefit most and why zero-execution methods ($n \approx 0$) are attractive.

## Questions and answers

<details><summary><b>Q1.</b> What is concretely documented about AI workloads on Hadoop?</summary>

LinkedIn's TonY (TensorFlow on YARN), ByteDance's use of HDFS for ML training storage and Hudi lakes for feature engineering, and Spark-based pipelines at Uber — all from company/conference sources **[V]**.
</details>

<details><summary><b>Q2.</b> Which cited tuning work is peer-reviewed?</summary>

Among those listed, the RL-based Spark tuner appeared in *Sensors* **[V]**. The others (MFTune, λ-Tune, StorageXTuner, zero-execution tuning, the LLM×Data survey) are arXiv preprints **[V]**; check publication status before relying on them.
</details>

<details><summary><b>Q3.</b> Why is output-equality testing valuable for AI-assisted code migration?</summary>

It gives an objective verifier: if the generated Spark job's normalised output equals the MapReduce output on deterministic fixtures, a class of semantic errors is caught automatically.
</details>

<details><summary><b>Q4.</b> A tuning loop needs 12 trials at 6 minutes of cluster time each (72 min). The tuned job saves 4 minutes and runs 30 times. Worth it?</summary>

$n\,c_t = 72$ min vs $R\,\Delta = 30\times 4 = 120$ min → yes, in cluster-minutes (before AI inference costs).
</details>

<details><summary><b>Q5.</b> Could a GitHub Actions sandbox train or evaluate these AI methods?</summary>

It can evaluate *functional* effects (does a proposed config still produce correct output on small data) but not production-scale performance; runner resources are small (4 vCPU/16 GB on public repos **[V]**).
</details>

<details><summary><b>Q6.</b> What is the safest first step toward AI-assisted operations?</summary>

Read-only recommendations with deterministic guardrails and human approval, using existing safety checks as the gate (Hadoop Manager-style **[V]**).
</details>

## Sources

- LinkedIn, *Open sourcing TonY* (2018) **[V]** — <https://engineering.linkedin.com/blog/2018/09/open-sourcing-tony--native-support-of-tensorflow-on-hadoop>
- ApacheCon Asia 2023, ByteDance HDFS session **[V]** — <https://apachecon.com/acasia2023/sessions/datastorage-1091.html>
- Apache Hudi blog on ByteDance **[V]** — <https://hudi.apache.org/blog/2021/09/01/building-eb-level-data-lake-using-hudi-at-bytedance>
- *Zero-Execution Retrieval-Augmented Configuration Tuning of Spark Applications*, arXiv:2503.03826 **[V]** — <https://arxiv.org/abs/2503.03826>
- *A Survey of LLM × DATA*, arXiv:2505.18458 **[V]** — <https://arxiv.org/abs/2505.18458>
- *StorageXTuner*, arXiv:2510.25017 **[V]** — <https://arxiv.org/abs/2510.25017>
- *MFTune*, arXiv:2603.16450 **[V]** — <https://arxiv.org/abs/2603.16450>
- *λ-Tune*, arXiv:2411.03500 **[V]** — <https://arxiv.org/abs/2411.03500>
- *A Novel Reinforcement Learning Approach for Spark Configuration Parameter Optimization*, Sensors 2022 **[V]** — <https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9371413/>
- Uber (2021, 2025) and LinkedIn (2018, 2021, 2023) posts **[V]** — see [Ch12 sources](Ch12-Industry-Adoption#sources)
- DynoYARN coverage, HPCwire **[V]** — <https://www.hpcwire.com/bigdatawire/2021/09/13/linkedin-open-sources-tech-behind-10000-node-hadoop-cluster/>
- GitHub Docs, runners **[V]** — <https://docs.github.com/en/actions/reference/runners/github-hosted-runners>
