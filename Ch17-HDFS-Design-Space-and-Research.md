# Ch17 · HDFS Design Space and Research

[◀ Ch16 · Industry Adoption](Ch16-Industry-Adoption) · [🏠 Home](Home) · [Ch18 · Research Methodology with the Lab ▶](Ch18-Research-Methodology)

---

## Why study HDFS design

HDFS made a set of design choices — a single in-memory metadata service, replicated large blocks, throughput over latency — that fitted the hardware and workloads of its era [\[61\]](https://doi.org/10.1109/MSST.2010.5496972 "Shvachko et al. The Hadoop Distributed File System. MSST 2010") [\[27\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html "HDFS Architecture (3.2.1)"). Industry experience since then ([Ch16](Ch16-Industry-Adoption)) shows where those choices strain, and research systems have explored alternatives. This chapter maps the **design space** so new work can be positioned precisely.

![HDFS design space](images/fig-hdfs-design-space.png)
*Figure 17.1 — Five axes of the HDFS design space (original synthesis of the sources cited in this chapter).*

## Alternative metadata architectures

| Design | Metadata approach | Reported properties | Source |
|---|---|---|---|
| **HDFS (single active NameNode + HA)** | Namespace and block map in one NameNode's heap; standby with shared edits | Simple, strongly consistent; bounded by one heap and a namespace lock | [\[27\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html "HDFS Architecture (3.2.1)") [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)") |
| **HDFS federation / ViewFs / RBF** | Several independent namespaces behind one view | Scales namespaces horizontally; adds operational and rename complexity | [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)") [\[25\]](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html "Apache Hadoop 3.5.0 release notes") |
| **HopsFS** | Fully normalised metadata in an external NewSQL database; stateless NameNodes | Reports 37× more metadata than HDFS and, on a Spotify workload trace, 16× the throughput (figures differ between paper versions) | [\[71\]](https://www.usenix.org/conference/fast17/technical-sessions/presentation/niazi "Niazi et al. HopsFS: Scaling Hierarchical File System Metadata Using NewSQL Databases. FAST 2017") [\[72\]](https://arxiv.org/abs/1606.01588 "HopsFS (arXiv:1606.01588)") |
| **Tectonic (Facebook)** | Metadata disaggregated into independently scalable layers, hash-partitioned into a key-value store | Exabyte-scale multitenant clusters; consolidated warehouse storage that had been spread across many HDFS instances | [\[73\]](https://www.usenix.org/conference/fast21/presentation/pan "Pan et al. Facebook's Tectonic Filesystem: Efficiency from Exascale. FAST 2021") [\[74\]](https://engineering.fb.com/2021/06/21/data-infrastructure/tectonic-file-system/ "Meta Engineering: Tectonic file system") |
| **Ozone** | Hadoop-compatible object store | Designed to scale beyond NameNode limits | [\[53\]](https://ozone.apache.org "Apache Ozone") |

Design lessons shared by these sources: **separate metadata scaling from data scaling**, **isolate tenants and workloads**, and **make operations (upgrades, balancing, observability) first-class** [\[73\]](https://www.usenix.org/conference/fast21/presentation/pan "Pan et al. Facebook's Tectonic Filesystem: Efficiency from Exascale. FAST 2021") [\[83\]](https://www.uber.com/blog/balancing-hdfs-datanodes-in-the-uber-datalake/ "Uber: Balancing HDFS DataNodes in the Uber DataLake (2024)") [\[87\]](https://engineering.linkedin.com/blog/2023/deployment-of-exabyte-backed-big-data-components "LinkedIn: Deployment of Exabyte-Backed Big Data Components (2023)").

## Data-plane choices

- **Replication vs erasure coding.** RS(6,3) has 50 % overhead against 200 % for 3× replication but needs at least nine DataNodes, enough racks for rack fault tolerance and extra CPU and network for reconstruction [\[37\]](https://hadoop.apache.org/docs/r3.4.0/hadoop-project-dist/hadoop-hdfs/HDFSErasureCoding.html "HDFS Erasure Coding (3.4.0)"). The rack requirement is $\lceil (k+m)/m \rceil$ racks for the minimum case, per the documentation's formula.
- **Tiering and storage policies.** Uber's I/O observability work uses access heat to place data across on-premises and cloud tiers [\[84\]](https://www.uber.com/blog/i-o-observability-for-ubers-massive-petabyte-scale-data-lake/ "Uber: I/O Observability for Uber's Massive Petabyte-Scale Data Lake (2025)").
- **Small files.** Both LinkedIn and Uber treat small files as a first-order NameNode-memory problem [\[85\]](https://engineering.linkedin.com/blog/2021/the-exabyte-club--linkedin-s-journey-of-scaling-the-hadoop-distr "LinkedIn: The exabyte club (2021)") [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)").

## Mathematics

### Durability: mean time to data loss

For one block with $r$ replicas, per-replica failure rate $\lambda=1/\mathrm{MTBF}$ and repair rate $\mu=1/T_{\text{repair}}$, a birth–death model with independent failures gives, for $\mu\gg\lambda$,

$$
\mathrm{MTTDL}\;\approx\;\frac{\mu^{\,r-1}}{r!\,\lambda^{\,r}}
$$

*Derivation check ($r=2$):* solving the three-state chain gives $\frac{3\lambda+\mu}{2\lambda^{2}}\approx\frac{\mu}{2\lambda^{2}}$, matching the formula.

**Implication (derived).** MTTDL grows as $\mu^{r-1}$, i.e. as $T_{\text{repair}}^{-(r-1)}$. For $r=3$, repairing in 1 h instead of 10 h improves durability by $10^{2}=100\times$. Re-replication speed, failure-detection delay and repair throttling therefore matter as much as the replica count — which is why the lab's heartbeat experiments ([Ch13](Ch13-Experimental-Results)) are research-relevant. Correlated failures (racks, power, bad releases) invalidate the independence assumption.

### Metadata-service queueing

Model the NameNode as a single server with arrival rate $\lambda$ and service rate $\mu$ (illustrative M/M/1):

$$
\rho=\frac{\lambda}{\mu},\qquad W=\frac{1}{\mu-\lambda}
$$

At $\mu=100{,}000$ ops/s: $\lambda=90{,}000$ gives $W=0.1$ ms, whereas $\lambda=99{,}000$ gives $W=1$ ms — a $10\times$ rise for a 10 % load increase. Latency explodes as $\rho\to1$, which is consistent with the very long RPC queue times Uber reports for an overloaded NameNode [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)"). Real NameNodes violate M/M/1 assumptions (a global lock, mixed operation costs), so use the model for intuition, not prediction.

### Erasure-coded repair cost

Reconstructing one lost cell of $\mathrm{RS}(k,m)$ requires reading $k$ cells, whereas replication copies one: repair traffic is $k\times$ larger per lost unit, a central trade-off of EC.

## Open research problems

Each is an opportunity where this lab's evidence ladder could provide ground truth ([Ch18](Ch18-Research-Methodology)):

1. **Metadata scalability without losing atomicity** — quantify the cost of external-DB or KV-backed namespaces against HDFS's single lock [\[71\]](https://www.usenix.org/conference/fast17/technical-sessions/presentation/niazi "Niazi et al. HopsFS: Scaling Hierarchical File System Metadata Using NewSQL Databases. FAST 2017") [\[73\]](https://www.usenix.org/conference/fast21/presentation/pan "Pan et al. Facebook's Tectonic Filesystem: Efficiency from Exascale. FAST 2021").
2. **Small-file handling** — compaction, packing and namespace-aware layouts [\[85\]](https://engineering.linkedin.com/blog/2021/the-exabyte-club--linkedin-s-journey-of-scaling-the-hadoop-distr "LinkedIn: The exabyte club (2021)").
3. **Repair scheduling** — choose re-replication and EC-reconstruction priorities to maximise MTTDL under bandwidth limits (the MTTDL model above).
4. **Rack- and failure-domain-aware EC** — placement when racks are fewer than the stripe width [\[37\]](https://hadoop.apache.org/docs/r3.4.0/hadoop-project-dist/hadoop-hdfs/HDFSErasureCoding.html "HDFS Erasure Coding (3.4.0)").
5. **Learned tiering and placement** — from heat-maps to policies [\[84\]](https://www.uber.com/blog/i-o-observability-for-ubers-massive-petabyte-scale-data-lake/ "Uber: I/O Observability for Uber's Massive Petabyte-Scale Data Lake (2025)") ([Ch19](Ch19-AI-and-the-Future)).
6. **Multi-tenant isolation** — traffic groups and QoS at the file-system layer [\[73\]](https://www.usenix.org/conference/fast21/presentation/pan "Pan et al. Facebook's Tectonic Filesystem: Efficiency from Exascale. FAST 2021").
7. **Upgrade safety** — formal and empirical validation of rolling-upgrade paths [\[87\]](https://engineering.linkedin.com/blog/2023/deployment-of-exabyte-backed-big-data-components "LinkedIn: Deployment of Exabyte-Backed Big Data Components (2023)") [\[25\]](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html "Apache Hadoop 3.5.0 release notes").
8. **Faithful simulation** — what can small, cheap testbeds say about large clusters? Compare Dynamometer's approach [\[89\]](https://engineering.linkedin.com/blog/2018/02/dynamometer--scale-testing-hdfs-on-minimal-hardware-with-maximum "LinkedIn: Dynamometer (2018)") with CI labs ([Ch14](Ch14-Limitations-and-Reality-Gap)).

## Questions and answers

<details><summary><b>Q1.</b> Why does the NameNode limit HDFS scalability?</summary>

Namespace and block map live in one process's memory and are guarded by a global lock, so both capacity and throughput are bounded by one machine [\[71\]](https://www.usenix.org/conference/fast17/technical-sessions/presentation/niazi "Niazi et al. HopsFS: Scaling Hierarchical File System Metadata Using NewSQL Databases. FAST 2017") [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)").
</details>

<details><summary><b>Q2.</b> What does MTTDL tell us about replica count vs repair speed?</summary>

It scales as $\mu^{r-1}$: for $r=3$, ten times faster repair gives $100\times$ durability, so repair speed can matter more than adding a replica.
</details>

<details><summary><b>Q3.</b> Compute $W$ for $\mu=50{,}000$ and $\lambda=45{,}000$ ops/s.</summary>

$W=1/(50{,}000-45{,}000)=0.2$ ms.
</details>

<details><summary><b>Q4.</b> What does Tectonic change relative to HDFS?</summary>

Metadata is split into independently scalable layers over a key-value store, clusters span a data centre, and tenants are consolidated onto shared multitenant instances [\[74\]](https://engineering.fb.com/2021/06/21/data-infrastructure/tectonic-file-system/ "Meta Engineering: Tectonic file system").
</details>

<details><summary><b>Q5.</b> Which of these questions can the lab address today?</summary>

Mechanism-level ones — failure detection and re-replication timing, EC behaviour on a small cluster — once Phase 3 of the roadmap is done; not production-scale metadata throughput.
</details>

## Further reading

- [\[71\]](https://www.usenix.org/conference/fast17/technical-sessions/presentation/niazi "Niazi et al. HopsFS: Scaling Hierarchical File System Metadata Using NewSQL Databases. FAST 2017") · [\[73\]](https://www.usenix.org/conference/fast21/presentation/pan "Pan et al. Facebook's Tectonic Filesystem: Efficiency from Exascale. FAST 2021") · [\[61\]](https://doi.org/10.1109/MSST.2010.5496972 "Shvachko et al. The Hadoop Distributed File System. MSST 2010") · [\[37\]](https://hadoop.apache.org/docs/r3.4.0/hadoop-project-dist/hadoop-hdfs/HDFSErasureCoding.html "HDFS Erasure Coding (3.4.0)") · [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)") · [\[85\]](https://engineering.linkedin.com/blog/2021/the-exabyte-club--linkedin-s-journey-of-scaling-the-hadoop-distr "LinkedIn: The exabyte club (2021)")

---
[◀ Ch16 · Industry Adoption](Ch16-Industry-Adoption) · [🏠 Home](Home) · [Ch18 · Research Methodology with the Lab ▶](Ch18-Research-Methodology)
