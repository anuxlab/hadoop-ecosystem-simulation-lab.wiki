# Ch06 · MapReduce

[◀ Ch05 · YARN](Ch05-YARN) · [🏠 Home](Home) · [Ch07 · Hive and the Metastore ▶](Ch07-Hive-and-Metastore)

---

## Programming model

In the original paper [\[60\]](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/ "Dean, Ghemawat. MapReduce: Simplified Data Processing on Large Clusters. OSDI 2004") the user writes two functions:

$$
\mathrm{map}: (k_1, v_1) \rightarrow \mathrm{list}(k_2, v_2), \qquad
\mathrm{reduce}: (k_2, \mathrm{list}(v_2)) \rightarrow \mathrm{list}(v_3)
$$

and the framework handles partitioning, scheduling, shuffling and retries. For **WordCount**, `map` emits `(word, 1)` and `reduce` sums the list for each word [\[35\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html "MapReduce Tutorial (3.2.1)").

## Execution phases

![MapReduce data flow](images/fig-mapreduce-dataflow.png)
*Figure 6.1 — MapReduce data flow for three splits and two reducers (original).*

1. **Input splitting** — usually one split per block; one map task per split.
2. **Map** — user code; output buffered, spilled to local disk, sorted by partition and key.
3. **Combiner (optional)** — local mini-reduce; must be associative and commutative.
4. **Shuffle** — each reducer fetches its partition from every mapper.
5. **Sort, merge, reduce** — merge by key, run the reducer, write to HDFS (`_SUCCESS` on completion).
6. **Fault tolerance** — failed tasks are re-executed; speculative execution can duplicate stragglers [\[35\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html "MapReduce Tutorial (3.2.1)").

## Mathematics

### Number of map tasks

$$
\text{splitSize}=\max\bigl(\text{minSize},\ \min(\text{maxSize},\ B)\bigr),\qquad
N_{\text{map}}\approx\sum_f\left\lceil\frac{S_f}{\text{splitSize}}\right\rceil
$$

Splits are computed per file, so many small files mean many tiny map tasks.

### Partitioning and skew

$$
p(k)=h(k)\bmod R
$$

A hot key overloads one reducer; combiners or custom partitioners help.

### Job time (coarse model)

$$
T_{\text{job}}\approx T_{\text{setup}}+\max_i T_{\text{map},i}+T_{\text{shuffle}}+\max_j T_{\text{reduce},j}+T_{\text{commit}}
$$

The $\max$ terms capture **stragglers**: the slowest task decides each phase.

### Combiner benefit

With map output $D_m$ and a combiner reduction factor $\rho\in(0,1]$: $D_{\text{shuffle}}=\rho\,D_m$.

## In the lab

- The core profile runs the Hadoop examples **WordCount** through YARN, asserts `SUCCEEDED`, checks `_SUCCESS` and compares the full normalised output with expected counts [\[2\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/README.md "Repository README") [\[7\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38378261106 "Actions run 38378261106 (core, Hive, standalone Spark)").
- **Scale profile** [\[10\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions/runs/38383224133 "Actions run 38383224133 (scale, passed)"): 24 files × 800 lines = 19,200 records; **48 splits**; 2 reducers; the `Map input records` counter equals the generated record count; each of 48 blocks has two live replicas [\[3\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/VALIDATION.md "Validation evidence (docs/VALIDATION.md)").
- *Derived check:* $24\times800=19{,}200$ and $48/24=2$ splits per file, matching the split formula when each file is just over one 16 KiB block.
- Phase 2 of the roadmap adds a controlled NodeManager failure during a running job ([Ch15](Ch15-Roadmap-and-Testing-Model)).

## Questions and answers

<details><summary><b>Q1.</b> Why is the shuffle usually the costliest phase?</summary>

It moves data across the network from every mapper to every reducer and requires disk spills and merges.
</details>

<details><summary><b>Q2.</b> When is a combiner unsafe?</summary>

When the reduce function is not associative and commutative (for example an exact median), because the combiner may run zero, one or several times.
</details>

<details><summary><b>Q3.</b> 10 GB in one file, 128 MiB blocks: how many map tasks?</summary>

$\lceil10\cdot1024/128\rceil=80$.
</details>

<details><summary><b>Q4.</b> Why are tiny files harmful?</summary>

Each yields at least one split and container start-up, and NameNode memory grows ([Ch04](Ch04-HDFS)).
</details>

<details><summary><b>Q5.</b> What fundamental limitation led to Tez and Spark?</summary>

Intermediate results between chained jobs are materialised to HDFS, which is expensive for multi-stage and iterative workloads ([Ch09](Ch09-Spark-vs-MapReduce)) [\[65\]](https://doi.org/10.1145/2723372.2742790 "Saha et al. Apache Tez. SIGMOD 2015") [\[66\]](https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/zaharia "Zaharia et al. Resilient Distributed Datasets. NSDI 2012").
</details>

## Further reading

- [\[60\]](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/ "Dean, Ghemawat. MapReduce: Simplified Data Processing on Large Clusters. OSDI 2004") · [\[35\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html "MapReduce Tutorial (3.2.1)") · [\[61\]](https://doi.org/10.1109/MSST.2010.5496972 "Shvachko et al. The Hadoop Distributed File System. MSST 2010")

---
[◀ Ch05 · YARN](Ch05-YARN) · [🏠 Home](Home) · [Ch07 · Hive and the Metastore ▶](Ch07-Hive-and-Metastore)
