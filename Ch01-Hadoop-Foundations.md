# Ch01 · Hadoop Foundations

[Home](Home) · Prev: [Ch00](Ch00-Project-Overview-and-Naming) · Next: [Ch02 HDFS](Ch02-HDFS)

## Why Hadoop exists

When a dataset no longer fits on one machine (or takes too long to scan on one), you must **partition the data**, **move computation to the data**, and **tolerate machine failure** as a normal event. Google's [GFS](https://research.google/pubs/the-google-file-system/) and [MapReduce](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/) papers described this approach; Apache Hadoop is the open-source implementation of the same ideas (storage = HDFS, compute = MapReduce, later YARN as a general resource manager).

## Design principles

1. **Commodity hardware, expect failures.** Replicate data; re-execute failed tasks.
2. **Move compute to data.** Schedule tasks on nodes that hold the block (data locality) to avoid saturating the network.
3. **Write-once, read-many, large sequential I/O.** HDFS favours throughput over latency.
4. **Simple programming model.** Developers write `map` and `reduce`; the framework handles distribution, retry and shuffle.
5. **Separation of concerns (since Hadoop 2).** Storage (HDFS), resource management (YARN) and application frameworks (MapReduce, Spark, Tez…) are separate layers.

```mermaid
flowchart TB
    subgraph Apps[Applications and engines]
      MR[MapReduce] --- TEZ[Tez] --- SPK[Spark] --- HV[Hive] --- OTH[Others]
    end
    subgraph RM[Resource management]
      YARN[YARN: ResourceManager + NodeManagers]
    end
    subgraph ST[Storage]
      HDFS[HDFS: NameNode + DataNodes]
    end
    Apps --> YARN --> HDFS
```
*Figure 1.1 — Original layered view of the Hadoop stack.*

## Mathematics

### Failures are normal at scale

If a cluster has $N$ machines, each with mean time between failures $\mathrm{MTBF}$ (hours), the expected number of machine failures in a window of $T$ hours is approximately

$$
\mathbb{E}[F] \approx N \cdot \frac{T}{\mathrm{MTBF}}
$$

*Example (illustrative):* $N = 5{,}000$, $\mathrm{MTBF} = 50{,}000$ h → about $0.1$ failures per hour, i.e. roughly **2–3 per day**. Fault tolerance must therefore be built into the software, not the hardware.

### Amdahl's law: why "just add nodes" saturates

With a parallelisable fraction $p$ of the work and $n$ workers:

$$
S(n) = \frac{1}{(1-p) + \dfrac{p}{n}}, \qquad \lim_{n\to\infty} S(n) = \frac{1}{1-p}
$$

If $p = 0.95$, the speed-up is capped at $20\times$ regardless of cluster size. In Hadoop terms the serial part includes job setup, the single NameNode metadata path, and skewed reducers.

### Probability a block is lost (simple model)

If each replica is independently lost with probability $q$ within the re-replication window, a block with replication factor $r$ is lost with

$$
P_{\text{loss}} = q^{\,r}
$$

Independence is **optimistic**: rack or power failures correlate replicas, which is why HDFS places replicas across racks ([Ch02](Ch02-HDFS)).

## History

| Period | Milestone | Source |
|---|---|---|
| 2003–2004 | GFS and MapReduce papers | [Google Research](https://research.google/pubs/the-google-file-system/) **[B]** |
| Mid-2000s | Hadoop emerges as an open-source implementation; early 0.x releases | [Release archive](https://hadoop.apache.org/releases.html) **[V]** |
| 2013 | YARN paper; Hadoop 2 separates resource management from MapReduce | [SoCC 2013](https://dl.acm.org/doi/10.1145/2523616.2523633) **[B]** |
| 2017–2020 | Hadoop 3.x: erasure coding, multiple NameNodes, etc. | [Hadoop docs](https://hadoop.apache.org/docs/r3.2.1/) **[V]** |
| 2026-04-02 | Hadoop **3.5.0** released | [hadoop.apache.org/releases](https://hadoop.apache.org/releases.html) **[V]** |

More in [Ch09](Ch09-Architecture-Evolution).

## In this repository

The base `docker-compose.yml` realises the three layers above: HDFS (NameNode, DataNode), YARN (ResourceManager, NodeManager) and MapReduce jobs, pinned to Hadoop **3.2.1** images. Overlays then add Hive, Spark and extra workers ([Ch10](Ch10-Simulation-Strategy)).

## Questions and answers

<details><summary><b>Q1.</b> Why is "move computation to data" central?</summary>

Network bandwidth between racks is scarcer than local disk bandwidth. Shipping a small task description to the node that already stores the block is cheaper than shipping gigabytes of data to the task.
</details>

<details><summary><b>Q2.</b> With $p=0.9$, what is the maximum speed-up and what is the speed-up on 10 workers?</summary>

Maximum $1/(1-0.9)=10\times$. For $n=10$: $S=1/(0.1+0.9/10)=1/0.19\approx 5.26\times$.
</details>

<details><summary><b>Q3.</b> Why does the loss formula $q^r$ overestimate safety?</summary>

It assumes replica failures are independent. Correlated events (rack switch, power, bad firmware roll-out) fail several replicas together, so real loss probability is higher; rack-aware placement mitigates this.
</details>

<details><summary><b>Q4.</b> What changed architecturally between Hadoop 1 and 2?</summary>

Hadoop 1 coupled resource management to MapReduce (JobTracker/TaskTracker). Hadoop 2 introduced YARN so that non-MapReduce frameworks (Spark, Tez, Flink…) can share the same cluster.
</details>

<details><summary><b>Q5.</b> Is Hadoop "dead"?</summary>

Active releases continue (3.5.0 in April 2026) and large companies still run it ([Ch12](Ch12-Industry-Adoption)), but new designs often use object storage and table formats instead of HDFS ([Ch09](Ch09-Architecture-Evolution)). The honest answer is "mature, still important, no longer the default for greenfield".
</details>

## Sources

- Hadoop releases page **[V]** — <https://hadoop.apache.org/releases.html>
- GFS paper **[B]** — <https://research.google/pubs/the-google-file-system/>
- MapReduce paper **[B]** — <https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/>
- YARN paper **[B]** — <https://dl.acm.org/doi/10.1145/2523616.2523633>
- Amdahl's law: standard result **[B]**; MTBF example is illustrative **[D]**.
