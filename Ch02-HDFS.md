# Ch02 · HDFS — Hadoop Distributed File System

[Home](Home) · Prev: [Ch01](Ch01-Hadoop-Foundations) · Next: [Ch03 YARN](Ch03-YARN)

## Architecture

HDFS stores files as large **blocks** replicated across **DataNodes**; a single active **NameNode** holds the namespace and the block map in memory ([HDFS Architecture](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html) **[B]**).

```mermaid
flowchart LR
    C[Client] -- metadata ops --> NN[NameNode<br/>namespace + block map]
    C -- block data --> DN1[DataNode 1]
    C -- block data --> DN2[DataNode 2]
    DN1 -- heartbeat + block report --> NN
    DN2 -- heartbeat + block report --> NN
    DN1 <-- replication pipeline --> DN2
```
*Figure 2.1 — Original diagram. The official figure is on the [HDFS Architecture page](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html).*

Key elements:

- **NameNode** — file → block list; block → DataNode locations (rebuilt from block reports); persists `fsimage` + edit log.
- **DataNode** — stores block replicas on local disks; sends **heartbeats** and **block reports**.
- **Replication** — per-file replication factor $r$ (default 3). Default placement for $r=3$: first replica on the writer's node, second on a different rack, third on another node of that second rack **[B]**.
- **High availability** — standby NameNode with shared edits (e.g., JournalNodes) **[B]**; LinkedIn also describes adding an **Observer** NameNode for read scaling **[V]**.
- **Safemode** — NameNode start-up state until enough blocks are reported.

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
*Figure 2.2 — Write pipeline (original).* Reads ask the NameNode for block locations and then read **directly from the closest DataNode**.

## Federation and scale

- **Single-NameNode limits.** Uber reports NameNode RPC queue times exceeding 500 ms in late 2016 and a single `ReadWriteLock` on the namespace limiting throughput **[V]**; its fixes included **ViewFs**, NameNode GC tuning, limiting small files, a load-management service and a read-only NameNode replica **[V]**.
- **Router-based federation (RBF).** Hadoop 3.4.0 release notes list RBF enhancements and rename across namespaces via DistCp **[V]**; Hadoop 3.5.0 adds a `LEADER_FOLLOWER` mount-table mode **[V]**.
- **Scale at LinkedIn.** More than 1 EB across clusters; largest cluster 10,000 nodes holding 500 PB; satellite clusters for many small files **[V]**.
- **Small files.** LinkedIn defines a file as "small" if it is below the block size (512 MB on their clusters) **[V]**.

## Erasure coding

Hadoop 3 added **erasure coding (EC)** as an alternative to 3× replication; 3.4.0 notes include EC fixes **[V]**. The common default policy is Reed–Solomon `RS-6-3-1024k` (6 data + 3 parity cells) **[B]**.

## Mathematics

### Blocks and raw storage

For a file of $S$ bytes, block size $B$ and replication $r$:

$$
N_b = \left\lceil \frac{S}{B} \right\rceil,\qquad S_{\text{raw}} = r\cdot S,\qquad \text{replication overhead} = (r-1)\cdot 100\%
$$

### NameNode memory (rule of thumb)

If each namespace object (file, directory, block) costs about $c \approx 150$ bytes of heap (a widely quoted rule of thumb — **measure on your version**):

$$
M_{\text{NN}} \approx c\,(N_{\text{files}} + N_{\text{dirs}} + N_{\text{blocks}})
$$

Many small files inflate $N_{\text{files}}$ and $N_{\text{blocks}}$ without adding much data — the "small-files problem" described by LinkedIn and Uber **[V]**.

### Erasure coding overhead

For $\mathrm{RS}(k,m)$ with $k$ data and $m$ parity cells:

$$
\text{overhead}_{\text{EC}} = \frac{m}{k}, \qquad \text{tolerates any } m \text{ lost cells}
$$

| Scheme | Overhead | Failures tolerated |
|---|---|---|
| 3× replication | 200 % | 2 replicas |
| RS(6,3) | 50 % | 3 cells |

### DataNode expiry time (derived **[D]**)

The NameNode marks a DataNode dead after

$$
T_{\text{expire}} = 2\,T_{\text{recheck}} + 10\,T_{\text{heartbeat}}
$$

With the default $T_{\text{recheck}} = 300\,\text{s}$ (`dfs.namenode.heartbeat.recheck-interval` = 300000 ms, per [VALIDATION.md](https://github.com/anuxlab/hadoop-gha-sandbox/blob/main/docs/VALIDATION.md) **[V]**) and $T_{\text{heartbeat}} = 3\,\text{s}$: $T_{\text{expire}} = 630$ s ≈ 10.5 min — longer than the harness's 240 s wait, which explains the first resilience failure. With the repo's fix $T_{\text{recheck}}=10$ s: $T_{\text{expire}} = 50$ s. *(Formula from Hadoop's `DatanodeManager`; verify against your version.)*

## In this repository

- `hdfs dfs -setrep -w` and `hdfs fsck -files -blocks -locations` verify **live replicas on distinct DataNodes** ([README](https://github.com/anuxlab/hadoop-gha-sandbox#core-hdfsyarnmapreduce) **[V]**).
- The `scale` profile sets block size **and** `dfs.namenode.fs-limits.min-block-size` to 16 KiB so small synthetic files create many blocks. Setting only `dfs.blocksize` fails: *"Specified block size is less than configured minimum value … 16384 < 1048576"* **[V]**. This must never be copied into production.
- `resilience` stops DataNode 2, reads data with one live DataNode, runs a job, restarts it and checks replica recovery.
- **Not covered:** NameNode HA, federation, real rack awareness, erasure coding ([Ch11](Ch11-Simulation-Evidence-and-Reality-Gap)).

## Questions and answers

<details><summary><b>Q1.</b> A 1 GiB file, block size 128 MiB, replication 3. How many blocks and how much raw storage?</summary>

$N_b=\lceil 1024/128\rceil = 8$ blocks (24 replicas). $S_{\text{raw}} = 3\times 1\text{ GiB}=3$ GiB.
</details>

<details><summary><b>Q2.</b> Why must the NameNode keep metadata in RAM?</summary>

Every client operation needs fast namespace lookups; in-memory structures keep RPC latency low. The trade-off is that namespace size is bounded by heap, which is why small files and federation matter.
</details>

<details><summary><b>Q3.</b> What is the benefit of RS(6,3) vs 3× replication, and the cost?</summary>

Benefit: 50 % overhead instead of 200 %, while tolerating 3 lost cells. Cost: more CPU and network on reconstruction and no node-local reads for striped data in the usual layout **[B]**.
</details>

<details><summary><b>Q4.</b> Our 24 files × 800 lines scale test produced 48 splits and blocks. What does that imply per file?</summary>

About 2 blocks per file ($48/24$), consistent with each file being slightly larger than one 16 KiB block **[D]**.
</details>

<details><summary><b>Q5.</b> Why is a same-host two-DataNode test not a failure-domain test?</summary>

Both DataNode containers share a kernel, disk and NIC. A real outage often takes out a machine or rack; the README states this limitation explicitly **[V]**.
</details>

<details><summary><b>Q6.</b> How did Uber relieve NameNode pressure without client-side changes?</summary>

By splitting HDFS into several physical namespaces behind **ViewFs**, which presents one virtual namespace; they also tuned GC and limited small files **[V]**.
</details>

## Sources

- HDFS Architecture **[B]** — <https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html>
- HDFS Commands (fsck) **[B]** — <https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HDFSCommands.html>
- Shvachko et al., *The Hadoop Distributed File System*, MSST 2010 **[B]** — <https://doi.org/10.1109/MSST.2010.5496972>
- Uber, *Scaling Uber's Apache Hadoop Distributed File System for Growth* (2018) **[V]** — <https://www.uber.com/blog/scaling-hdfs/>
- LinkedIn, *The exabyte club* (2021) **[V]** — <https://engineering.linkedin.com/blog/2021/the-exabyte-club--linkedin-s-journey-of-scaling-the-hadoop-distr>
- Hadoop 3.4.0 / 3.5.0 release notes **[V]** — <https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html>
