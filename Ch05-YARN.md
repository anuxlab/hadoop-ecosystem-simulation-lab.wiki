# Ch05 · YARN

[◀ Ch04 · HDFS](Ch04-HDFS) · [🏠 Home](Home) · [Ch06 · MapReduce ▶](Ch06-MapReduce)

---

## Architecture

YARN separates **cluster resource management** from **application logic** [\[33\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-yarn/hadoop-yarn-site/YARN.html "YARN Architecture (3.2.1)") [\[62\]](https://dl.acm.org/doi/10.1145/2523616.2523633 "Vavilapalli et al. Apache Hadoop YARN: Yet Another Resource Negotiator. SoCC 2013").

![YARN architecture](images/fig-yarn-architecture.png)
*Figure 5.1 — YARN architecture and application life-cycle (original).*

| Component | Role |
|---|---|
| **ResourceManager (RM)** | Global arbiter; runs the scheduler and tracks nodes and applications |
| **NodeManager (NM)** | Per-node agent that launches and monitors containers and reports resources |
| **ApplicationMaster (AM)** | Per-application process that negotiates containers and drives tasks |
| **Container** | Bundle of resources (memory, vcores, optionally other resource types) |

```mermaid
sequenceDiagram
    participant Cl as Client
    participant RM as ResourceManager
    participant NM as NodeManager
    participant AM as ApplicationMaster
    Cl->>RM: submit application
    RM->>NM: launch AM container
    NM->>AM: start
    AM->>RM: request containers
    RM-->>AM: container grants
    AM->>NM: launch task containers
    AM->>RM: finish / unregister
```
*Figure 5.2 — Application life-cycle (original).*

Any framework can implement an AM — MapReduce, Tez, Spark-on-YARN, Flink. Spark has supported YARN since version 0.6.0 [\[43\]](https://spark.apache.org/docs/latest/running-on-yarn "Running Spark on YARN (latest)").

## Schedulers

- **Capacity Scheduler** — hierarchical queues with guaranteed capacities and elasticity [\[34\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-yarn/hadoop-yarn-site/CapacityScheduler.html "YARN Capacity Scheduler (3.2.1)").
- **Fair Scheduler** — shares resources so running applications receive roughly equal share over time.
- **Hadoop 3.5.0** adds a modern UI to monitor the Capacity Scheduler and edit its configuration dynamically [\[25\]](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html "Apache Hadoop 3.5.0 release notes").

**At scale.** LinkedIn describes **Robin**, a service for scaling YARN beyond 10,000 nodes, and **DynoYARN** for simulating YARN clusters [\[86\]](https://engineering.linkedin.com/blog/2021/scaling-linkedin-s-hadoop-yarn-cluster-beyond-10-000-nodes "LinkedIn: Scaling LinkedIn's Hadoop YARN cluster beyond 10,000 nodes (2021)") [\[91\]](https://www.hpcwire.com/bigdatawire/2021/09/13/linkedin-open-sources-tech-behind-10000-node-hadoop-cluster/ "HPCwire: LinkedIn Open Sources Tech Behind 10,000-Node Hadoop Cluster (2021)"). Uber runs an **earlier YARN version than HDFS** so critical HDFS upgrades are not blocked by slower YARN validation [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)").

## Mathematics

### Container normalisation

If a task requests memory $m$ and the minimum allocation is $m_{\min}$, the grant is rounded up:

$$
m' = \left\lceil \frac{m}{m_{\min}} \right\rceil m_{\min}
$$

*Example:* $m=1500$ MB with $m_{\min}=1024$ MB gives $m'=2048$ MB.

### Capacity queues

For sibling queues with guaranteed capacities $c_q$:

$$
\sum_q c_q = 100\%,\qquad c_q \le \text{used}_q \le c_q^{\max}
$$

### Dominant Resource Fairness

With capacities $C_r$ and usage $u_{i,r}$ of user $i$, the **dominant share** is

$$
s_i = \max_r \frac{u_{i,r}}{C_r}
$$

DRF repeatedly allocates to the user with the smallest dominant share, generalising max-min fairness to several resource types [\[63\]](https://www.usenix.org/conference/nsdi11/dominant-resource-fairness-fair-allocation-multiple-resource-types "Ghodsi et al. Dominant Resource Fairness. NSDI 2011").

## In the lab

- `scripts/run-wordcount.sh` checks `mapreduce.framework.name=yarn`, a final state of `SUCCEEDED` and the expected number of **running NodeManagers** [\[2\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/README.md "Repository README") [\[6\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/tree/main/scripts "Test scripts (scripts/)").
- A bug class it guards against: *`MRAppMaster` class not found* — inspect `mapred-site.xml`, `HADOOP_MAPRED_HOME` and the MR AM JAR path in client and NodeManager images [\[2\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/README.md "Repository README").
- `yarn-advanced` (implemented, pending) covers concurrent applications, a request at the configured **512 MiB** task-memory maximum, rejection of an over-limit **768 MiB** request, and retry exhaustion for a deliberately failing mapper [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").
- `spark-yarn` (implemented, pending) submits Spark through YARN instead of the standalone scheduler [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)") [\[45\]](https://spark.apache.org/docs/3.0.0/running-on-yarn.html "Spark 3.0.0: Running on YARN").
- **Not covered:** scheduler fairness and preemption, ResourceManager HA, NodeManager failure mid-job (Phase 2 of the roadmap, [Ch15](Ch15-Roadmap-and-Testing-Model)).

## Questions and answers

<details><summary><b>Q1.</b> What problem did YARN solve?</summary>

It decoupled resource management from MapReduce, removing the JobTracker bottleneck and letting several frameworks share one cluster [\[62\]](https://dl.acm.org/doi/10.1145/2523616.2523633 "Vavilapalli et al. Apache Hadoop YARN: Yet Another Resource Negotiator. SoCC 2013").
</details>

<details><summary><b>Q2.</b> Is the ApplicationMaster a daemon?</summary>

No. It is a per-application process in a container and exits when the application finishes.
</details>

<details><summary><b>Q3.</b> Normalise a 3300 MB request with $m_{\min}=1024$ MB.</summary>

$\lceil3300/1024\rceil=4$, so $4096$ MB.
</details>

<details><summary><b>Q4.</b> DRF: cluster 9 CPU / 18 GB; A needs ⟨1 CPU, 4 GB⟩, B needs ⟨3 CPU, 1 GB⟩. Dominant resources?</summary>

A: CPU $1/9\approx0.111$, memory $4/18\approx0.222$ → memory. B: CPU $3/9=0.333$, memory $1/18\approx0.056$ → CPU. DRF equalises dominant shares [\[63\]](https://www.usenix.org/conference/nsdi11/dominant-resource-fairness-fair-allocation-multiple-resource-types "Ghodsi et al. Dominant Resource Fairness. NSDI 2011").
</details>

<details><summary><b>Q5.</b> Why can "NodeManager registered" hide failures?</summary>

Registration shows liveness, not that jobs run: classpath problems appear only at launch. The lab therefore asserts final application state and output.
</details>

## Further reading

- [\[33\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-yarn/hadoop-yarn-site/YARN.html "YARN Architecture (3.2.1)") · [\[34\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-yarn/hadoop-yarn-site/CapacityScheduler.html "YARN Capacity Scheduler (3.2.1)") · [\[62\]](https://dl.acm.org/doi/10.1145/2523616.2523633 "Vavilapalli et al. Apache Hadoop YARN: Yet Another Resource Negotiator. SoCC 2013") · [\[63\]](https://www.usenix.org/conference/nsdi11/dominant-resource-fairness-fair-allocation-multiple-resource-types "Ghodsi et al. Dominant Resource Fairness. NSDI 2011") · [\[86\]](https://engineering.linkedin.com/blog/2021/scaling-linkedin-s-hadoop-yarn-cluster-beyond-10-000-nodes "LinkedIn: Scaling LinkedIn's Hadoop YARN cluster beyond 10,000 nodes (2021)")

---
[◀ Ch04 · HDFS](Ch04-HDFS) · [🏠 Home](Home) · [Ch06 · MapReduce ▶](Ch06-MapReduce)
