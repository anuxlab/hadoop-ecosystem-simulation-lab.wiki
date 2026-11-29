# Ch04 · MapReduce

[Home](Home) · Prev: [Ch03](Ch03-YARN) · Next: [Ch05 Hive](Ch05-Hive-and-Metastore)

## Programming model

From the original [MapReduce paper](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/) **[B]**: the user writes two functions,

$$
\mathrm{map}: (k_1, v_1) \rightarrow \mathrm{list}(k_2, v_2), \qquad
\mathrm{reduce}: (k_2, \mathrm{list}(v_2)) \rightarrow \mathrm{list}(v_3)
$$

and the framework handles partitioning, scheduling, shuffling and retries. **WordCount**: `map` emits `(word, 1)` for each word; `reduce` sums the list of 1s per word.

## Execution phases

```mermaid
flowchart LR
    IN[(HDFS input<br/>splits)] --> M1[Map task 1]
    IN --> M2[Map task 2]
    M1 --> C1[Combine + sort + spill]
    M2 --> C2[Combine + sort + spill]
    C1 -- shuffle --> R1[Reduce task 1]
    C2 -- shuffle --> R1
    C1 -- shuffle --> R2[Reduce task 2]
    C2 -- shuffle --> R2
    R1 --> OUT[(HDFS output<br/>part-r-00000)]
    R2 --> OUT2[(part-r-00001)]
```
*Figure 4.1 — Original diagram of a 2-map / 2-reduce job.*

1. **Input splitting** — `FileInputFormat` creates splits (usually one per block); one map task per split.
2. **Map** — executes user code, output buffered in memory then spilled to local disk, sorted by partition and key.
3. **Combiner (optional)** — local mini-reduce to cut shuffle volume; must be associative/commutative.
4. **Shuffle** — reducers fetch their partition from every mapper.
5. **Sort/merge and reduce** — merge-sort by key, run reducer, write output to HDFS (`_SUCCESS` marker on completion).
6. **Fault tolerance** — failed tasks are re-executed; speculative execution can duplicate slow tasks.

Official guide: [MapReduce Tutorial](https://hadoop.apache.org/docs/r3.2.1/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html) **[B]**.

## Mathematics

### Number of map tasks

$$
\text{splitSize} = \max\bigl(\text{minSize},\ \min(\text{maxSize},\ B)\bigr),\qquad
N_{\text{map}} \approx \sum_{f}\left\lceil \frac{S_f}{\text{splitSize}} \right\rceil
$$

Splits are computed **per file**, so many small files ⇒ many tiny map tasks (startup overhead dominates).

### Partitioning

With $R$ reducers the default partitioner sends key $k$ to reducer

$$
p(k) = h(k) \bmod R
$$

Skewed keys (e.g., a hot word) overload one reducer; combiners or custom partitioners help.

### Job time (coarse model)

$$
T_{\text{job}} \approx T_{\text{setup}} + \max_i T_{\text{map},i} + T_{\text{shuffle}} + \max_j T_{\text{reduce},j} + T_{\text{commit}}
$$

The $\max$ terms capture **stragglers**: the slowest task decides each phase.

### Combiner benefit

If the map output has $D_m$ bytes and a combiner reduces it by factor $\rho \in (0,1]$:

$$
D_{\text{shuffle}} = \rho\, D_m
$$

## In this repository

- Core profile runs the Hadoop examples **WordCount** JAR **through YARN**, asserts `Final-State: SUCCEEDED`, checks `_SUCCESS`, and compares the *entire normalised output* with expected counts ([README](https://github.com/anuxlab/hadoop-gha-sandbox#core-hdfsyarnmapreduce) **[V]**).
- **Scale profile** (run `38383224133`) **[V]**: 24 files × 800 lines = 19,200 records ⇒ **48 splits**, 2 reducers, `Map input records` counter equals the generated record count; every one of 48 blocks had two live replicas.

Derived check **[D]**: $24\times 800 = 19{,}200$; $48/24 = 2$ splits per file, matching the split formula when each file is just above one 16 KiB block.

## Questions and answers

<details><summary><b>Q1.</b> Why is the shuffle usually the most expensive phase?</summary>

It moves data across the network from every mapper to every reducer and requires disk spills and merges, so it combines network, disk and sort cost.
</details>

<details><summary><b>Q2.</b> When is a combiner unsafe?</summary>

When the reduce function is not associative and commutative (e.g., computing an exact median), because the combiner may run zero, one or several times.
</details>

<details><summary><b>Q3.</b> 10 GB of data in a single file, 128 MiB blocks and default split sizing. How many map tasks?</summary>

$\lceil 10\cdot1024/128\rceil = 80$.
</details>

<details><summary><b>Q4.</b> Why are many tiny files harmful to MapReduce?</summary>

Each small file yields at least one split/map task; container start-up and JVM overhead dominate, and NameNode memory grows ([Ch02](Ch02-HDFS)).
</details>

<details><summary><b>Q5.</b> What does the scale test's counter assertion (`Map input records`) verify?</summary>

That MapReduce actually read all generated records — a data-path correctness check, not a speed benchmark.
</details>

<details><summary><b>Q6.</b> What fundamental limitation led to Spark and Tez?</summary>

Intermediate results between chained MR jobs are materialised to HDFS, causing heavy I/O for multi-stage and iterative workloads ([Ch07](Ch07-Spark-vs-MapReduce)).
</details>

## Sources

- Dean & Ghemawat, *MapReduce: Simplified Data Processing on Large Clusters*, OSDI 2004 **[B]** — <https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/>
- Hadoop MapReduce Tutorial **[B]** — <https://hadoop.apache.org/docs/r3.2.1/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html>
- Repository README and VALIDATION.md **[V]**.
