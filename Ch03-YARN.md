# Ch03 · YARN — Yet Another Resource Negotiator

[Home](Home) · Prev: [Ch02](Ch02-HDFS) · Next: [Ch04 MapReduce](Ch04-MapReduce)

## Architecture

YARN separates **cluster resource management** from **application logic**. Its components ([YARN Architecture](https://hadoop.apache.org/docs/r3.2.1/hadoop-yarn/hadoop-yarn-site/YARN.html) **[B]**; [SoCC'13 paper](https://dl.acm.org/doi/10.1145/2523616.2523633) **[B]**):

| Component | Role |
|---|---|
| **ResourceManager (RM)** | Global arbiter; runs the scheduler and tracks nodes/applications |
| **NodeManager (NM)** | Per-node agent; launches and monitors **containers**, reports resources |
| **ApplicationMaster (AM)** | Per-application process that negotiates containers and drives tasks |
| **Container** | Bundle of resources (memory, vcores, optionally GPUs/other types) |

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
*Figure 3.1 — Original application life-cycle diagram.*

Any framework can implement an AM — MapReduce, Tez, Spark-on-YARN, Flink and others. Spark has supported YARN since version 0.6.0 **[V]** ([Spark docs](https://spark.apache.org/docs/latest/running-on-yarn)).

## Schedulers

- **Capacity Scheduler** — hierarchical queues with guaranteed capacities; elasticity up to a maximum.
- **Fair Scheduler** — shares resources so running applications get roughly equal share over time.
- **Hadoop 3.5.0** adds a modern UI to monitor the Capacity Scheduler and dynamically edit its configuration **[V]**.

Operating at scale: LinkedIn describes a service called **Robin** that scales its YARN clusters beyond 10,000 nodes, and **DynoYARN** to simulate YARN clusters and replay workloads **[V]**; Uber runs an **earlier YARN version than HDFS** to avoid blocking critical HDFS upgrades on slower YARN validation **[V]**.

## Mathematics

### Container normalisation

If a task asks for memory $m$ and the scheduler's minimum allocation is $m_{\min}$, the grant is rounded up:

$$
m' = \left\lceil \frac{m}{m_{\min}} \right\rceil m_{\min}
$$

*Example:* $m=1500$ MB, $m_{\min}=1024$ MB → $m'=2048$ MB. Over-request wastes capacity; under-request causes container kills.

### Capacity queues

For sibling queues with guaranteed capacities $c_q$:

$$
\sum_q c_q = 100\%,\qquad c_q \le \text{used}_q \le c_q^{\max}
$$

### Dominant Resource Fairness (DRF)

With resource capacities $C_r$ and user $i$'s usage $u_{i,r}$, the **dominant share** is

$$
s_i = \max_r \frac{u_{i,r}}{C_r}
$$

DRF repeatedly allocates to the user with the smallest dominant share, generalising max-min fairness to multiple resource types (Ghodsi et al., NSDI 2011 **[B]**).

## In this repository

- `scripts/run-wordcount.sh` first checks `mapreduce.framework.name=yarn`, that the application ends in `SUCCEEDED`, and waits for the expected number of **running NodeManagers** ([README](https://github.com/anuxlab/hadoop-gha-sandbox#core-hdfsyarnmapreduce) **[V]**).
- A real bug class it guards: *`MRAppMaster` class-not-found* → inspect `mapred-site.xml`, `HADOOP_MAPRED_HOME`, and the MR AM JAR path in both client and NodeManager images (README troubleshooting **[V]**).
- Distributed profile: two NodeManagers on one host. **Not covered:** scheduler fairness/preemption behaviour, ResourceManager HA, node labels, GPU scheduling.

## Questions and answers

<details><summary><b>Q1.</b> What problem did YARN solve compared with Hadoop 1?</summary>

It decoupled resource management from MapReduce, removing the JobTracker bottleneck and letting multiple frameworks share one cluster.
</details>

<details><summary><b>Q2.</b> Is the ApplicationMaster a daemon?</summary>

No. It is a per-application process launched in a container; it exits when the application finishes.
</details>

<details><summary><b>Q3.</b> Normalise a 3300 MB request with $m_{\min}=1024$ MB.</summary>

$\lceil 3300/1024\rceil = 4$ → $4096$ MB.
</details>

<details><summary><b>Q4.</b> DRF: cluster has 9 CPU and 18 GB. User A tasks need ⟨1 CPU, 4 GB⟩, user B ⟨3 CPU, 1 GB⟩. What are the dominant resources?</summary>

A: CPU share $1/9\approx0.111$, memory share $4/18\approx0.222$ → memory dominant. B: CPU $3/9=0.333$, memory $1/18\approx0.056$ → CPU dominant. DRF equalises dominant shares.
</details>

<details><summary><b>Q5.</b> Why can a passing "NodeManager registered" check still hide failures?</summary>

Registration shows the node is alive, not that jobs run: classpath or `HADOOP_MAPRED_HOME` problems only appear at job launch. The repo therefore asserts final application state and output.
</details>

## Sources

- YARN Architecture **[B]** — <https://hadoop.apache.org/docs/r3.2.1/hadoop-yarn/hadoop-yarn-site/YARN.html>
- Vavilapalli et al., *Apache Hadoop YARN*, SoCC 2013 **[B]** — <https://dl.acm.org/doi/10.1145/2523616.2523633>
- Ghodsi et al., *Dominant Resource Fairness*, NSDI 2011 **[B]** — <https://www.usenix.org/conference/nsdi11/dominant-resource-fairness-fair-allocation-multiple-resource-types>
- Spark, *Running Spark on YARN* **[V]** — <https://spark.apache.org/docs/latest/running-on-yarn>
- Hadoop 3.5.0 release notes **[V]** — <https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html>
- LinkedIn, *Scaling LinkedIn's Hadoop YARN cluster beyond 10,000 nodes* **[V]** — <https://engineering.linkedin.com/blog/2021/scaling-linkedin-s-hadoop-yarn-cluster-beyond-10-000-nodes>
- Uber HDFS scaling post **[V]** — <https://www.uber.com/blog/scaling-hdfs/>
