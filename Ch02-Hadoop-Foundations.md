# Ch02 · Hadoop Foundations

[◀ Ch01 · Introduction, Goals and Objectives](Ch01-Introduction-and-Objectives) · [🏠 Home](Home) · [Ch03 · The Ecosystem Landscape ▶](Ch03-Ecosystem-Landscape)

---

## Why Hadoop exists

When a dataset no longer fits on one machine — or takes too long to scan on one — you must **partition the data**, **move computation to the data** and **treat machine failure as normal**. Google's GFS [\[59\]](https://research.google/pubs/the-google-file-system/ "Ghemawat, Gobioff, Leung. The Google File System. SOSP 2003") and MapReduce [\[60\]](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/ "Dean, Ghemawat. MapReduce: Simplified Data Processing on Large Clusters. OSDI 2004") papers described this approach; Apache Hadoop is the open-source implementation of the same ideas: HDFS for storage, MapReduce for compute and, from Hadoop 2, YARN as a general resource manager [\[62\]](https://dl.acm.org/doi/10.1145/2523616.2523633 "Vavilapalli et al. Apache Hadoop YARN: Yet Another Resource Negotiator. SoCC 2013").

## Design principles

1. **Commodity hardware; expect failure.** Replicate data and re-execute failed tasks.
2. **Move compute to data.** Schedule tasks where the block lives (data locality) to avoid saturating the network.
3. **Write-once, read-many, large sequential I/O.** HDFS optimises throughput, not latency [\[27\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html "HDFS Architecture (3.2.1)").
4. **A simple programming model.** Developers write `map` and `reduce`; the framework handles distribution, retry and shuffle [\[60\]](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/ "Dean, Ghemawat. MapReduce: Simplified Data Processing on Large Clusters. OSDI 2004").
5. **Separation of concerns.** Storage (HDFS), resource management (YARN) and application frameworks (MapReduce, Tez, Spark, …) are independent layers [\[33\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-yarn/hadoop-yarn-site/YARN.html "YARN Architecture (3.2.1)").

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
*Figure 2.1 — Three-layer separation of concerns (original).*

## Mathematics

### Failures are normal at scale

For $N$ machines, each with mean time between failures $\mathrm{MTBF}$ (hours), the expected number of failures in a window of $T$ hours is approximately

$$
\mathbb{E}[F] \approx N \cdot \frac{T}{\mathrm{MTBF}}
$$

*Illustration:* $N=5{,}000$ and $\mathrm{MTBF}=50{,}000$ h give about $0.1$ failures per hour — two to three per day. Fault tolerance therefore has to live in the software.

### Amdahl's law

With parallelisable fraction $p$ and $n$ workers:

$$
S(n) = \frac{1}{(1-p) + \dfrac{p}{n}}, \qquad \lim_{n\to\infty} S(n) = \frac{1}{1-p}
$$

At $p = 0.95$ the speed-up is capped at $20\times$ however large the cluster. In Hadoop the serial part includes job setup, the single-NameNode metadata path and skewed reducers.

### Probability a block is lost (first-order model)

If each replica is independently lost with probability $q$ in the re-replication window, a block with replication factor $r$ is lost with

$$
P_{\text{loss}} = q^{\,r}
$$

Independence is optimistic; correlated rack or power failures break it, which is why HDFS places replicas across racks ([Ch04](Ch04-HDFS)). A time-dependent refinement is in [Ch17](Ch17-HDFS-Design-Space-and-Research#mathematics).

## History

| Date | Milestone | Source |
|---|---|---|
| 2003–2004 | GFS and MapReduce papers | [\[59\]](https://research.google/pubs/the-google-file-system/ "Ghemawat, Gobioff, Leung. The Google File System. SOSP 2003") [\[60\]](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/ "Dean, Ghemawat. MapReduce: Simplified Data Processing on Large Clusters. OSDI 2004") |
| 2010 | HDFS architecture paper | [\[61\]](https://doi.org/10.1109/MSST.2010.5496972 "Shvachko et al. The Hadoop Distributed File System. MSST 2010") |
| 2013 | YARN paper; Hadoop 2 separates resource management from MapReduce | [\[62\]](https://dl.acm.org/doi/10.1145/2523616.2523633 "Vavilapalli et al. Apache Hadoop YARN: Yet Another Resource Negotiator. SoCC 2013") |
| 2026-04-02 | Hadoop **3.5.0** released | [\[24\]](https://hadoop.apache.org/releases.html "Apache Hadoop releases") |

The generation-by-generation story is in [Ch11](Ch11-Architecture-Evolution).

## In the lab

The base `docker-compose.yml` realises the three layers of Figure 2.1 — HDFS, YARN and MapReduce — on the Hadoop 3.2.1 image set [\[21\]](https://github.com/big-data-europe/docker-hadoop "Big Data Europe: docker-hadoop"); overlays add the engines above them ([Ch12](Ch12-Lab-Design-and-Strategy)).

## Questions and answers

<details><summary><b>Q1.</b> Why is "move computation to data" central?</summary>

Network bandwidth between racks is scarcer than local disk bandwidth. Shipping a task description to the node holding the block is cheaper than shipping the block.
</details>

<details><summary><b>Q2.</b> With $p=0.9$, what are the maximum speed-up and the speed-up on 10 workers?</summary>

Maximum $1/(1-0.9)=10\times$. For $n=10$: $S=1/(0.1+0.9/10)=1/0.19\approx5.26\times$.
</details>

<details><summary><b>Q3.</b> Why does $q^r$ overstate safety?</summary>

It assumes independent failures. Correlated events (a rack switch, power or a bad firmware roll-out) fail several replicas at once.
</details>

<details><summary><b>Q4.</b> What changed between Hadoop 1 and 2?</summary>

Resource management moved out of MapReduce into YARN, so other frameworks can share the cluster [\[62\]](https://dl.acm.org/doi/10.1145/2523616.2523633 "Vavilapalli et al. Apache Hadoop YARN: Yet Another Resource Negotiator. SoCC 2013").
</details>

<details><summary><b>Q5.</b> Is Hadoop "dead"?</summary>

Releases continue (3.5.0 in April 2026) [\[24\]](https://hadoop.apache.org/releases.html "Apache Hadoop releases") and very large operators still run it ([Ch16](Ch16-Industry-Adoption)), but greenfield designs often choose object storage and table formats ([Ch11](Ch11-Architecture-Evolution)): mature, important, no longer the automatic default.
</details>

## Further reading

- [\[59\]](https://research.google/pubs/the-google-file-system/ "Ghemawat, Gobioff, Leung. The Google File System. SOSP 2003") · [\[60\]](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/ "Dean, Ghemawat. MapReduce: Simplified Data Processing on Large Clusters. OSDI 2004") · [\[61\]](https://doi.org/10.1109/MSST.2010.5496972 "Shvachko et al. The Hadoop Distributed File System. MSST 2010") · [\[62\]](https://dl.acm.org/doi/10.1145/2523616.2523633 "Vavilapalli et al. Apache Hadoop YARN: Yet Another Resource Negotiator. SoCC 2013") · [\[24\]](https://hadoop.apache.org/releases.html "Apache Hadoop releases")

---
[◀ Ch01 · Introduction, Goals and Objectives](Ch01-Introduction-and-Objectives) · [🏠 Home](Home) · [Ch03 · The Ecosystem Landscape ▶](Ch03-Ecosystem-Landscape)
