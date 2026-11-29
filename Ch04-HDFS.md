# Ch04 · HDFS

[◀ Ch03 · The Ecosystem Landscape](Ch03-Ecosystem-Landscape) · [🏠 Home](Home) · [Ch05 · YARN ▶](Ch05-YARN)

---

## Architecture

HDFS stores files as large **blocks** replicated across **DataNodes**; a single active **NameNode** holds the namespace and the block map in memory [\[27\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html "HDFS Architecture (3.2.1)") [\[61\]](https://doi.org/10.1109/MSST.2010.5496972 "Shvachko et al. The Hadoop Distributed File System. MSST 2010").

![HDFS architecture](images/fig-hdfs-architecture.png)
*Figure 4.1 — HDFS architecture (original). The official figure is on the HDFS Architecture page [\[27\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html "HDFS Architecture (3.2.1)").*

| Element | Responsibility |
|---|---|
| **NameNode** | File → block list; block → DataNode locations (rebuilt from block reports); persists `fsimage` and an edit log |
| **DataNode** | Stores block replicas on local disks; sends **heartbeats** and **block reports** |
| **Replication** | Per-file factor $r$ (default 3). For $r=3$ the default policy places one replica on the writer's node and two on a different rack [\[27\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html "HDFS Architecture (3.2.1)") |
| **High availability** | A standby NameNode with shared edits; LinkedIn additionally describes an **Observer** NameNode for read scaling [\[85\]](https://engineering.linkedin.com/blog/2021/the-exabyte-club--linkedin-s-journey-of-scaling-the-hadoop-distr "LinkedIn: The exabyte club (2021)") |
| **Safe mode** | Start-up state until enough blocks have been reported [\[28\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsUserGuide.html "HDFS User Guide (3.2.1)") |

## Read and write paths

```mermaid
sequenceDiagram
    participant C as Client
    participant N as NameNode
    participant D1 as DataNode A
    participant D2 as DataNode B
    C->>N: create(file)
    N-->>C: block 1 → pipeline [A, B]
    C->>D1: stream packets
    D1->>D2: forward packets
    D2-->>D1: ack
    D1-->>C: ack
    C->>N: complete(file)
```
*Figure 4.2 — Write pipeline (original).* Reads ask the NameNode for block locations and then read **directly from the closest DataNode**.

## Federation and scale

- **Single-NameNode limits.** Uber reports NameNode RPC queue times above 500 ms in late 2016 and a namespace guarded by one read-write lock [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)"). Its mitigations included **ViewFs**, NameNode GC tuning, limits on small files, a load-management service and a read-only NameNode replica [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)").
- **Router-based federation (RBF).** Hadoop 3.4.0 lists RBF enhancements [\[26\]](https://hadoop.apache.org/docs/r3.4.0/ "Apache Hadoop 3.4.0 documentation"); 3.5.0 adds a `LEADER_FOLLOWER` mount-table mode [\[25\]](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html "Apache Hadoop 3.5.0 release notes").
- **Scale at LinkedIn.** More than 1 EB across clusters; the largest cluster has 10,000 nodes and 500 PB, with satellite clusters for small files [\[85\]](https://engineering.linkedin.com/blog/2021/the-exabyte-club--linkedin-s-journey-of-scaling-the-hadoop-distr "LinkedIn: The exabyte club (2021)").
- **Small files.** LinkedIn defines a file as small when it is below the block size (512 MB on its clusters) [\[85\]](https://engineering.linkedin.com/blog/2021/the-exabyte-club--linkedin-s-journey-of-scaling-the-hadoop-distr "LinkedIn: The exabyte club (2021)"); Uber limits them to protect NameNode memory [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)").
- **Alternative metadata designs** (HopsFS, Tectonic) are discussed in [Ch17](Ch17-HDFS-Design-Space-and-Research).

## Erasure coding

Erasure coding (EC) replaces 3× replication with parity: a 3×-replicated file with six blocks consumes 18 blocks of disk, whereas RS(6,3) consumes 9 [\[37\]](https://hadoop.apache.org/docs/r3.4.0/hadoop-project-dist/hadoop-hdfs/HDFSErasureCoding.html "HDFS Erasure Coding (3.4.0)").

- **Policies.** Built-in policies include `RS-3-2-1024k`, `RS-6-3-1024k`, `RS-10-4-1024k`, `RS-LEGACY-6-3-1024k`, `XOR-2-1-1024k` and `REPLICATION`; built-ins other than the system default are disabled until enabled, and the default is `RS-6-3-1024k` [\[37\]](https://hadoop.apache.org/docs/r3.4.0/hadoop-project-dist/hadoop-hdfs/HDFSErasureCoding.html "HDFS Erasure Coding (3.4.0)").
- **Constraints.** The cluster needs at least as many DataNodes as the stripe width (nine for RS(6,3)); rack fault tolerance needs enough racks [\[37\]](https://hadoop.apache.org/docs/r3.4.0/hadoop-project-dist/hadoop-hdfs/HDFSErasureCoding.html "HDFS Erasure Coding (3.4.0)").
- **Behaviour.** A policy applies to files created afterwards; EC files have replication factor 1 and add CPU and network cost for encoding and reconstruction [\[37\]](https://hadoop.apache.org/docs/r3.4.0/hadoop-project-dist/hadoop-hdfs/HDFSErasureCoding.html "HDFS Erasure Coding (3.4.0)").

## Mathematics

### Blocks and raw storage

For a file of $S$ bytes, block size $B$ and replication $r$:

$$
N_b = \left\lceil \frac{S}{B} \right\rceil,\qquad S_{\text{raw}} = r\cdot S,\qquad \text{overhead} = (r-1)\cdot 100\%
$$

### NameNode memory (rule of thumb)

If each namespace object costs about $c\approx150$ bytes of heap — a widely quoted rule of thumb to be **measured on your version**:

$$
M_{\text{NN}} \approx c\,(N_{\text{files}} + N_{\text{dirs}} + N_{\text{blocks}})
$$

Small files inflate $N_{\text{files}}$ and $N_{\text{blocks}}$ without adding data.

### Erasure-coding overhead

For $\mathrm{RS}(k,m)$ with $k$ data and $m$ parity cells:

$$
\text{overhead}_{\text{EC}}=\frac{m}{k},\qquad \text{tolerates any } m \text{ lost cells}
$$

| Scheme | Overhead | Failures tolerated |
|---|---|---|
| 3× replication | 200 % | 2 replicas |
| RS(6,3) | 50 % | 3 cells |

### DataNode expiry time (derived)

The NameNode declares a DataNode dead after

$$
T_{\text{expire}} = 2\,T_{\text{recheck}} + 10\,T_{\text{heartbeat}}
$$

With the default $T_{\text{recheck}}=300$ s (the lab's validation notes quote 300000 ms [\[3\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/VALIDATION.md "Validation evidence (docs/VALIDATION.md)")) and $T_{\text{heartbeat}}=3$ s: $T_{\text{expire}}=630$ s ≈ 10.5 min, longer than the 240 s wait of the first resilience attempt. With the lab's resilience overlay, $T_{\text{recheck}}=10$ s gives $50$ s. *(Formula from Hadoop's `DatanodeManager`; verify for your version.)*

## In the lab

- `hdfs dfs -setrep -w` and `hdfs fsck -files -blocks -locations` verify **live replicas on distinct DataNodes** [\[2\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/README.md "Repository README") [\[31\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HDFSCommands.html "HDFS Commands Guide (3.2.1)").
- The `scale` profile sets block size **and** `dfs.namenode.fs-limits.min-block-size` to 16 KiB. Setting only `dfs.blocksize` fails with *block size is less than configured minimum* (16384 < 1048576) [\[3\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/VALIDATION.md "Validation evidence (docs/VALIDATION.md)") [\[11\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38382194755 "Actions run 38382194755 (scale, first attempt)"). Never copy this into production.
- `resilience` stops DataNode 2, reads data with one DataNode, runs a job, restarts the node and checks replicas [\[13\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38389170047 "Actions run 38389170047 (resilience, corrected and passed)").
- `hdfs-ops` (implemented, pending) targets safe-mode write rejection, namespace and space quotas, POSIX permissions, named-user ACLs and snapshot immutability [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)") [\[29\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsPermissionsGuide.html "HDFS Permissions Guide (3.2.1)") [\[30\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsSnapshots.html "HDFS Snapshots (3.2.1)").
- **Not covered:** NameNode HA, federation, real rack awareness, erasure coding ([Ch14](Ch14-Limitations-and-Reality-Gap)).

## Questions and answers

<details><summary><b>Q1.</b> A 1 GiB file, block size 128 MiB, replication 3: blocks and raw storage?</summary>

$N_b=\lceil1024/128\rceil=8$ blocks (24 replicas); $S_{\text{raw}}=3$ GiB.
</details>

<details><summary><b>Q2.</b> Why must the NameNode keep metadata in RAM?</summary>

Every client operation needs fast namespace lookups; the trade-off is that namespace size is bounded by heap, which is why small files and federation matter.
</details>

<details><summary><b>Q3.</b> Benefit and cost of RS(6,3) vs 3× replication?</summary>

50 % rather than 200 % overhead while tolerating three lost cells; the cost is extra CPU and network for encode/decode and reconstruction [\[37\]](https://hadoop.apache.org/docs/r3.4.0/hadoop-project-dist/hadoop-hdfs/HDFSErasureCoding.html "HDFS Erasure Coding (3.4.0)").
</details>

<details><summary><b>Q4.</b> The scale test produced 48 blocks from 24 files. What does that imply?</summary>

About two blocks per file (derived: $48/24=2$), i.e. each file is slightly larger than one 16 KiB block [\[3\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/VALIDATION.md "Validation evidence (docs/VALIDATION.md)").
</details>

<details><summary><b>Q5.</b> Why is a same-host two-DataNode test not a failure-domain test?</summary>

Both containers share a kernel, disk and NIC; real outages usually take out a machine or rack [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").
</details>

<details><summary><b>Q6.</b> How did Uber relieve NameNode pressure without client changes?</summary>

By splitting HDFS into several physical namespaces behind ViewFs, tuning GC and limiting small files [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)").
</details>

## Further reading

- [\[27\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html "HDFS Architecture (3.2.1)") · [\[28\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsUserGuide.html "HDFS User Guide (3.2.1)") · [\[61\]](https://doi.org/10.1109/MSST.2010.5496972 "Shvachko et al. The Hadoop Distributed File System. MSST 2010") · [\[37\]](https://hadoop.apache.org/docs/r3.4.0/hadoop-project-dist/hadoop-hdfs/HDFSErasureCoding.html "HDFS Erasure Coding (3.4.0)") · [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)") · [\[85\]](https://engineering.linkedin.com/blog/2021/the-exabyte-club--linkedin-s-journey-of-scaling-the-hadoop-distr "LinkedIn: The exabyte club (2021)") · [\[32\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsUserGuide.html#Scalability "HDFS User Guide: Scalability (3.2.1)")

---
[◀ Ch03 · The Ecosystem Landscape](Ch03-Ecosystem-Landscape) · [🏠 Home](Home) · [Ch05 · YARN ▶](Ch05-YARN)
