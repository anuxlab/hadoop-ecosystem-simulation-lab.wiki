# Ch19 · AI and the Future

[◀ Ch18 · Research Methodology with the Lab](Ch18-Research-Methodology) · [🏠 Home](Home) · [Glossary ▶](Glossary)

---

> **Reading guide.** Sections tagged **Fact** rest on cited sources. Sections tagged **Hypothesis** are research directions proposed by this wiki, not claims that anyone has demonstrated them on Hadoop. Several cited papers are **arXiv preprints** and may not be peer reviewed.

## AI workloads on Hadoop today

**Fact.**

- **Deep learning on YARN.** LinkedIn open-sourced **TonY** to run distributed TensorFlow natively on Hadoop, motivated by hundreds of petabytes of data already on its clusters and the wish to control cluster resources [\[90\]](https://engineering.linkedin.com/blog/2018/09/open-sourcing-tony--native-support-of-tensorflow-on-hadoop "LinkedIn: Open sourcing TonY (2018)").
- **HDFS as training-data storage.** A 2023 ApacheCon session describes HDFS as the storage base for machine-learning model training at ByteDance [\[92\]](https://apachecon.com/acasia2023/sessions/datastorage-1091.html "ApacheCon Asia 2023: Bytedance 100 billion file HDFS clustering practice"), whose Hudi-based exabyte lake supports feature engineering and model training [\[93\]](https://hudi.apache.org/blog/2021/09/01/building-eb-level-data-lake-using-hudi-at-bytedance "Apache Hudi blog: Building an ExaByte-level Data Lake Using Apache Hudi at ByteDance").
- **Spark as the feature-engineering engine** across HDFS and cloud stores, at hundreds of thousands of applications per day at Uber [\[84\]](https://www.uber.com/blog/i-o-observability-for-ubers-massive-petabyte-scale-data-lake/ "Uber: I/O Observability for Uber's Massive Petabyte-Scale Data Lake (2025)").

## AI for the system

**Fact — configuration-tuning research.** Spark SQL exposes a very large configuration space, motivating automatic tuning [\[78\]](https://arxiv.org/abs/2603.16450 "MFTune: multi-fidelity Spark SQL configuration tuning (arXiv:2603.16450)"). Representative lines of work:

| Direction | Example | Status |
|---|---|---|
| **Retrieval-based "zero-execution" tuning** | Releases a suite of Spark queries with optimal configurations and runtimes for retrieval-augmented tuning [\[75\]](https://arxiv.org/abs/2503.03826 "Zero-Execution Retrieval-Augmented Configuration Tuning of Spark Applications (arXiv:2503.03826)") | Preprint |
| **Multi-fidelity tuning** | Argues generic AutoML proxies do not preserve the ranking Spark SQL tuning needs [\[78\]](https://arxiv.org/abs/2603.16450 "MFTune: multi-fidelity Spark SQL configuration tuning (arXiv:2603.16450)") | Preprint |
| **Reinforcement learning** | Performance-prediction network plus improved Q-learning over the configuration space [\[80\]](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9371413/ "A Novel Reinforcement Learning Approach for Spark Configuration Parameter Optimization. Sensors 2022") | Journal |
| **LLM-based tuning** | Generates configuration scripts from tuning context [\[79\]](https://arxiv.org/abs/2411.03500 "lambda-Tune: LLMs for automated database system tuning (arXiv:2411.03500)"); a survey covers LLMs for tuning, RAG-enriched experience and diagnosis [\[76\]](https://arxiv.org/abs/2505.18458 "A Survey of LLM x DATA (arXiv:2505.18458)") | Preprints |
| **LLM agents for storage tuning** | Executor, extractor, searcher and reflector agents with sandboxed benchmarking [\[77\]](https://arxiv.org/abs/2510.25017 "StorageXTuner (arXiv:2510.25017)") | Preprint |

**Fact — what industry automates without LLMs.** Uber's *Hadoop Manager* gates critical operations on safety checks [\[82\]](https://www.uber.com/blog/hadoop-container-blog/ "Uber: Containerizing Apache Hadoop Infrastructure at Uber (2021)"); its I/O observability pipeline provides heat information for tiering and placement [\[84\]](https://www.uber.com/blog/i-o-observability-for-ubers-massive-petabyte-scale-data-lake/ "Uber: I/O Observability for Uber's Massive Petabyte-Scale Data Lake (2025)"); LinkedIn's rolling-upgrade framework reports above 99 % success [\[87\]](https://engineering.linkedin.com/blog/2023/deployment-of-exabyte-backed-big-data-components "LinkedIn: Deployment of Exabyte-Backed Big Data Components (2023)"). These are natural **guardrails and data sources** for AI-driven operations.

## Research directions

All **Hypothesis**; each notes how the lab could provide ground truth.

1. **Verified LLM-assisted MapReduce → Spark migration.** An LLM proposes a rewrite; a harness asserts normalised output equality against the MapReduce job, as the lab already does for WordCount [\[3\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/VALIDATION.md "Validation evidence (docs/VALIDATION.md)"). *Evaluate:* equivalence rate and failure taxonomy across a job corpus.
2. **Agentic cluster operations with hard guardrails.** Agents plan decommission, balancing or upgrade steps, but execution passes through deterministic safety checks like Hadoop Manager's [\[82\]](https://www.uber.com/blog/hadoop-container-blog/ "Uber: Containerizing Apache Hadoop Infrastructure at Uber (2021)"). *Evaluate:* incidents prevented versus false blocks on replayed traces.
3. **Zero-execution tuning for Spark-on-YARN.** Retrieve similar historical jobs and propose configurations without trial runs [\[75\]](https://arxiv.org/abs/2503.03826 "Zero-Execution Retrieval-Augmented Configuration Tuning of Spark Applications (arXiv:2503.03826)"); extend to YARN container sizing. *Evaluate:* cost versus optimum on a public query suite.
4. **Digital twins of clusters.** Combine replay simulators such as DynoYARN [\[91\]](https://www.hpcwire.com/bigdatawire/2021/09/13/linkedin-open-sources-tech-behind-10000-node-hadoop-cluster/ "HPCwire: LinkedIn Open Sources Tech Behind 10,000-Node Hadoop Cluster (2021)") with learned surrogates to predict queueing and failure impact. *Evaluate:* surrogate error against replay ground truth.
5. **AI-generated fault injection for CI.** Derive resilience scenarios from incident reports, run them in the lab and score the **evidence level reached** ([Ch12](Ch12-Lab-Design-and-Strategy#the-evidence-ladder)). *Evaluate:* coverage of known failure classes and false-pass rate.
6. **Learned placement and tiering.** Policies learned from access heat-maps [\[84\]](https://www.uber.com/blog/i-o-observability-for-ubers-massive-petabyte-scale-data-lake/ "Uber: I/O Observability for Uber's Massive Petabyte-Scale Data Lake (2025)") for replication-versus-EC and hot/cold tiers ([Ch17](Ch17-HDFS-Design-Space-and-Research)). *Evaluate:* storage cost versus latency SLOs.
7. **Learned repair scheduling.** Choose re-replication and reconstruction order to maximise the MTTDL model of [Ch17](Ch17-HDFS-Design-Space-and-Research#mathematics) under bandwidth limits.
8. **Reproducible ML data on table formats.** Snapshot-based training sets on Iceberg or Hudi over HDFS or object stores [\[88\]](https://engineering.linkedin.com/blog/2023/taking-charge-of-tables--introducing-openhouse-for-big-data-mana "LinkedIn: Introducing OpenHouse (2023)") [\[93\]](https://hudi.apache.org/blog/2021/09/01/building-eb-level-data-lake-using-hudi-at-bytedance "Apache Hudi blog: Building an ExaByte-level Data Lake Using Apache Hudi at ByteDance"). *Evaluate:* reproducibility and storage overhead.

### Risks and open problems

- **Nondeterminism and hallucination:** a plausible but wrong configuration can crash a cluster; every AI action needs a verifier.
- **Evaluation validity:** results on benchmark suites may not transfer to production skew and multi-tenancy.
- **Cost of the AI loop** versus savings; zero-execution methods aim to avoid trial runs [\[75\]](https://arxiv.org/abs/2503.03826 "Zero-Execution Retrieval-Augmented Configuration Tuning of Spark Applications (arXiv:2503.03826)").
- **Security and governance:** agents holding cluster credentials are high-risk principals.
- **Simulation honesty:** a single-host lab validates logic and equivalence, not production performance ([Ch14](Ch14-Limitations-and-Reality-Gap)).

## Mathematics

### Configuration tuning as black-box optimisation

For workload $w$ and configuration $\theta\in\Theta$, runtime $T(w,\theta)$ is noisy and expensive:

$$
\theta^{*}=\arg\min_{\theta\in\Theta}\ \mathbb E\bigl[T(w,\theta)\bigr]\quad\text{s.t.}\quad \mathrm{cost}(\theta)\le C,\ \mathrm{mem}(\theta)\le M
$$

Bayesian optimisation fits a surrogate and picks the next trial by Expected Improvement, with $f^{*}$ the best runtime so far:

$$
\mathrm{EI}(\theta)=\mathbb E\bigl[\max(0,\ f^{*}-T(\theta))\bigr]
$$

### Zero-execution (retrieval) tuning

Embed a query or plan $q$ as $\phi(q)$ and aggregate the configurations of its nearest historical neighbours:

$$
\hat\theta(q)=\operatorname{agg}\bigl\{\theta^{*}_j:\ j\in\mathcal N_k(\phi(q))\bigr\},\qquad
\mathcal N_k=\text{top-}k\ \text{by}\ \cos\bigl(\phi(q),\phi(q_j)\bigr)
$$

### Scheduling as a Markov decision process

State $s_t$ = queues and free resources; action $a_t$ = placement or preemption; reward penalises waiting and SLA misses:

$$
\max_{\pi}\ \mathbb E\Bigl[\sum_{t\ge0}\gamma^{t}\,r(s_t,a_t)\Bigr],\qquad r=-\alpha\,\overline W-\beta\,\mathbb 1[\text{SLA miss}]
$$

### Is a tuning loop worth it?

With $n$ trials of cost $c_t$ and savings $\Delta$ per run over $R$ future runs, tune only if

$$
n\,c_t<R\,\Delta
$$

Recurring jobs benefit most; zero-execution methods ($n\approx0$) are attractive.

## Questions and answers

<details><summary><b>Q1.</b> What is concretely documented about AI workloads on Hadoop?</summary>

TonY (TensorFlow on YARN) [\[90\]](https://engineering.linkedin.com/blog/2018/09/open-sourcing-tony--native-support-of-tensorflow-on-hadoop "LinkedIn: Open sourcing TonY (2018)"), HDFS as ML-training storage and a Hudi lake for features at ByteDance [\[92\]](https://apachecon.com/acasia2023/sessions/datastorage-1091.html "ApacheCon Asia 2023: Bytedance 100 billion file HDFS clustering practice") [\[93\]](https://hudi.apache.org/blog/2021/09/01/building-eb-level-data-lake-using-hudi-at-bytedance "Apache Hudi blog: Building an ExaByte-level Data Lake Using Apache Hudi at ByteDance"), and large Spark pipelines at Uber [\[84\]](https://www.uber.com/blog/i-o-observability-for-ubers-massive-petabyte-scale-data-lake/ "Uber: I/O Observability for Uber's Massive Petabyte-Scale Data Lake (2025)").
</details>

<details><summary><b>Q2.</b> Which cited tuning work is peer-reviewed?</summary>

Among those listed, the RL-based Spark tuner appeared in *Sensors* [\[80\]](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9371413/ "A Novel Reinforcement Learning Approach for Spark Configuration Parameter Optimization. Sensors 2022"); the others are arXiv preprints — check publication status before relying on them.
</details>

<details><summary><b>Q3.</b> Why is output-equality testing valuable for AI-assisted migration?</summary>

It gives an objective verifier: identical normalised output on deterministic fixtures catches a class of semantic errors automatically.
</details>

<details><summary><b>Q4.</b> 12 trials at 6 minutes (72 min) save 4 minutes over 30 runs. Worth it?</summary>

$n\,c_t=72$ min against $R\,\Delta=120$ min, so yes in cluster-minutes, before inference costs.
</details>

<details><summary><b>Q5.</b> Could the lab evaluate these AI methods?</summary>

It can evaluate *functional* effects (does a proposed configuration still produce correct output on small data) but not production-scale performance; runners are small [\[14\]](https://docs.github.com/en/actions/reference/runners/github-hosted-runners "GitHub Docs: GitHub-hosted runners reference").
</details>

<details><summary><b>Q6.</b> Safest first step toward AI-assisted operations?</summary>

Read-only recommendations with deterministic guardrails and human approval, gated by existing safety checks [\[82\]](https://www.uber.com/blog/hadoop-container-blog/ "Uber: Containerizing Apache Hadoop Infrastructure at Uber (2021)").
</details>

## Further reading

- [\[90\]](https://engineering.linkedin.com/blog/2018/09/open-sourcing-tony--native-support-of-tensorflow-on-hadoop "LinkedIn: Open sourcing TonY (2018)") · [\[75\]](https://arxiv.org/abs/2503.03826 "Zero-Execution Retrieval-Augmented Configuration Tuning of Spark Applications (arXiv:2503.03826)") · [\[76\]](https://arxiv.org/abs/2505.18458 "A Survey of LLM x DATA (arXiv:2505.18458)") · [\[77\]](https://arxiv.org/abs/2510.25017 "StorageXTuner (arXiv:2510.25017)") · [\[78\]](https://arxiv.org/abs/2603.16450 "MFTune: multi-fidelity Spark SQL configuration tuning (arXiv:2603.16450)") · [\[79\]](https://arxiv.org/abs/2411.03500 "lambda-Tune: LLMs for automated database system tuning (arXiv:2411.03500)") · [\[80\]](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9371413/ "A Novel Reinforcement Learning Approach for Spark Configuration Parameter Optimization. Sensors 2022")

---
[◀ Ch18 · Research Methodology with the Lab](Ch18-Research-Methodology) · [🏠 Home](Home) · [Glossary ▶](Glossary)
