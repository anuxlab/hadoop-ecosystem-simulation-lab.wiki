# Ch12 · Industry Adoption: Who Still Runs Hadoop at the Core

[Home](Home) · Prev: [Ch11](Ch11-Simulation-Evidence-and-Reality-Gap) · Next: [Ch13 AI and the future](Ch13-AI-and-the-Future)

## Overview and method

This chapter lists organisations whose **own engineering publications** describe Hadoop components (HDFS, YARN, Hive, MapReduce-ecosystem tooling) as core infrastructure. For each: *use cases*, *benefits as the company states them*, *source and date*, and *caveats*.

**Rules used:** primary sources (company blogs/conference pages) wherever possible; secondary/translated sources are flagged; dates matter because adoption changes quickly; the list is **not exhaustive** and has **selection bias** — companies that publish engineering posts are over-represented. Organisations such as Meta, Yahoo, Alibaba, Tencent, eBay or Walmart were **not verified in this pass** and are deliberately omitted rather than asserted.

## Uber

**Use cases.** Uber says it adopted Hadoop as its storage (HDFS) and compute (YARN) infrastructure and uses it for **batch and streaming analytics such as fraud detection, machine learning and ETA calculation** (2018) **[V]**. By 2025, millions of Spark, Presto and Ray workloads run daily across HDFS and cloud object storage; the observability system covers **400,000+ Spark applications and 2 million Presto queries per day**, and full-scale infrastructure runs **6.7 million YARN containers per day** **[V]**.

**Scale facts.** In 2017 the data stored on HDFS grew **more than 400 %**; Uber scaled the HDFS infrastructure by over 400 % while improving performance **[V]**. A 2024 post states Uber has *one of the largest HDFS deployments in the world, with exabytes of data across tens of clusters* **[V]**.

**Benefits and engineering levers (as stated).** ViewFs to split namespaces, frequent upgrades, NameNode GC tuning, small-file limits, a load-management service, a read-only NameNode replica; separate HDFS for HBase; running an earlier YARN than HDFS to decouple upgrade risk **[V]**. Hadoop Manager automates safe fleet operations; Uber describes containerising Hadoop infrastructure (2021) **[V]**.

**Direction.** A hybrid "CloudLake" architecture expands cloud capacity while **gradually decommissioning on-prem capacity** **[V]** — Hadoop remains in production while the platform evolves.

## LinkedIn

**Use cases.** *"From the early days of LinkedIn, Apache Hadoop was the basis of our analytics infrastructure"* — it is the "canonical big data platform" **[V]**. Hadoop clusters also feed deep-learning training via **TonY** (TensorFlow on YARN); LinkedIn cites hundreds of petabytes of data on Hadoop that can be leveraged for deep learning **[V]**.

**Scale facts (May 2021).** **1 EB** stored across all Hadoop clusters; largest cluster **10,000 nodes with 500 PB** **[V]**. Coverage of LinkedIn's posts in 2021 reported the clusters roughly **double every year** **[V]** and that the YARN layer was scaled beyond 10,000 nodes with the in-house *Robin* service **[V]**.

**Benefits and engineering levers.** HDFS tuning, satellite clusters for small files, an **Observer** NameNode, **Dynamometer** and **DynoYARN** for scale testing **[V]**; a rolling-upgrade framework (2023) with a >99 % success rate **[V]**; **OpenHouse** manages tables persisted on HDFS in **Iceberg** format (2023) **[V]**.

**Caveat.** The same 2021 coverage mentions LinkedIn blog posts on migrating Hadoop assets to Azure **[V]** — consult current LinkedIn engineering posts for the present split.

## ByteDance

**Use cases.** In a 2023 ApacheCon Asia session, a ByteDance storage engineer states HDFS is storage for the traditional Hadoop warehouse, the base for compute engines in a **storage-compute separation** architecture, and the storage base for **machine-learning model training** **[V]**. Separately, ByteDance describes an **exabyte-level data lake on Apache Hudi** for recommendation, covering feature engineering and model training **[V]**.

**Scale facts (secondary source).** Translations of DataFun talks report HDFS serving Hive, HBase, logs, Kafka storage, YARN, Flink, Spark and MapReduce, growing from hundreds of nodes to a multi-ten-thousand-node platform and **10 EB** across **100,000+ nodes** (one article), or **tens of exabytes** (another) **[V — secondary, numbers differ by article/date]**. Treat as indicative, not authoritative.

**Benefits/engineering levers.** Custom NameNode implementation (DanceNN), NNProxy access layer, multi-datacenter federated layout, tiered storage **[V — secondary]**.

## Criteo

**Use cases.** Ad-tech batch analytics. Conference materials (O'Reilly Strata EU, 2018) describe a **2,000-node production cluster running 300,000+ jobs/day** plus a **1,200-node backup cluster** in the company's own data centres **[V]**; a 2016 Apache Big Data talk describes **39 PB raw storage, 13,404 CPUs, 105 TB RAM, 40 TB imported per day, 100,000+ jobs/day** **[V]**.

**Benefits as claimed.** Control of network/hardware and cost: the abstract states running in the cloud would be **many times more expensive**; slides from the same speaker say bare metal fits batch workloads with no need for elasticity **[V]**.

**Caveat — dated.** These are **2016–2018** materials; Criteo's current architecture should be checked before citing it as present-day.

## Summary table

| Organisation | Core use cases | Stated benefits / outcomes | Source (date) | Reliability note |
|---|---|---|---|---|
| **Uber** | Batch + streaming analytics, fraud, ML, ETA; Spark/Presto/Ray over HDFS | Scaled HDFS >400 % with better performance; isolation and safe upgrades; hybrid migration path | Uber Eng. blog (2018, 2021, 2024, 2025) | Primary, recent |
| **LinkedIn** | Canonical analytics platform; DL training via TonY; Iceberg tables on HDFS | 1 EB, 10k-node cluster; high-success rolling upgrades; open-sourced scale-testing tools | LinkedIn Eng. blog (2018–2023); trade press (2021) | Primary; partly cloud-migrating |
| **ByteDance** | Hadoop warehouse, storage–compute separation, ML training storage, Hudi EB lake | Exabyte scale; custom NameNode & federation | ApacheCon Asia 2023; Hudi blog; DataFun translations | Mixed primary/secondary |
| **Criteo** | Ad-tech batch analytics on bare metal | Cost/control vs cloud (their claim) | Strata EU 2018; Apache Big Data 2016 | Primary but dated |

## What the pattern tells us

1. **Hadoop's strongest remaining niche** is *very large, steady, batch-heavy estates* where migration cost is high and data gravity is real.
2. These companies **rewrote the edges, not the core**: Spark/Presto instead of MapReduce, Iceberg/Hudi instead of raw Hive tables, federation and custom NameNodes to defeat the single-NameNode limit.
3. **Hybrid drift:** at least Uber (and, per press, LinkedIn) are extending to cloud while Hadoop remains in production.
4. **Operational engineering dominates** — upgrades, balancing, small files, observability — the exact areas where a small CI sandbox cannot substitute for production experience ([Ch11](Ch11-Simulation-Evidence-and-Reality-Gap)).

## Questions and answers

<details><summary><b>Q1.</b> Does this chapter prove Hadoop is growing?</summary>

No. It shows that very large operators still run it; it says nothing about market-wide growth or share.
</details>

<details><summary><b>Q2.</b> Why is Uber's use of Spark and Presto consistent with "still using Hadoop"?</summary>

Those engines run over HDFS/YARN (and increasingly cloud storage). Hadoop persists as the substrate even when MapReduce isn't the engine **[V]**.
</details>

<details><summary><b>Q3.</b> What is DanceNN?</summary>

ByteDance's in-house NameNode implementation described in translated DataFun talks (secondary source) **[V]**; details should be verified against ByteDance/ApacheCon primary material.
</details>

<details><summary><b>Q4.</b> Why is Criteo's cloud-cost claim not a general rule?</summary>

It reflects one company's always-on batch workload, hardware contracts and date (2016–2018). Elastic or spiky workloads may favour cloud.
</details>

<details><summary><b>Q5.</b> How should you cite these companies in your own docs?</summary>

Quote the primary post and its date, say "as stated by the company", and re-check for newer posts before publishing.
</details>

## Sources

- Uber, *Scaling Uber's Apache Hadoop Distributed File System for Growth* (2018) **[V]** — <https://www.uber.com/blog/scaling-hdfs/>
- Uber, *Containerizing Apache Hadoop Infrastructure at Uber* (2021) **[V]** — <https://www.uber.com/blog/hadoop-container-blog/>
- Uber, *Balancing HDFS DataNodes in the Uber DataLake* (2024) **[V]** — <https://www.uber.com/blog/balancing-hdfs-datanodes-in-the-uber-datalake/>
- Uber, *I/O Observability for Uber's Massive Petabyte-Scale Data Lake* (2025) **[V]** — <https://www.uber.com/blog/i-o-observability-for-ubers-massive-petabyte-scale-data-lake/>
- LinkedIn, *The exabyte club* (2021) **[V]** — <https://engineering.linkedin.com/blog/2021/the-exabyte-club--linkedin-s-journey-of-scaling-the-hadoop-distr>
- LinkedIn, *Scaling LinkedIn's Hadoop YARN cluster beyond 10,000 nodes* (2021) **[V]** — <https://engineering.linkedin.com/blog/2021/scaling-linkedin-s-hadoop-yarn-cluster-beyond-10-000-nodes>
- LinkedIn, *Deployment of Exabyte-Backed Big Data Components* (2023) **[V]** — <https://engineering.linkedin.com/blog/2023/deployment-of-exabyte-backed-big-data-components>
- LinkedIn, *Introducing OpenHouse* (2023) **[V]** — <https://engineering.linkedin.com/blog/2023/taking-charge-of-tables--introducing-openhouse-for-big-data-mana>
- LinkedIn, *Open sourcing TonY* (2018) **[V]** — <https://engineering.linkedin.com/blog/2018/09/open-sourcing-tony--native-support-of-tensorflow-on-hadoop>
- HPCwire, *LinkedIn Open Sources Tech Behind 10,000-Node Hadoop Cluster* (2021) **[V]** — <https://www.hpcwire.com/bigdatawire/2021/09/13/linkedin-open-sources-tech-behind-10000-node-hadoop-cluster/>
- ApacheCon Asia 2023, *Bytedance 100 billion file HDFS clustering practice* **[V]** — <https://apachecon.com/acasia2023/sessions/datastorage-1091.html>
- Apache Hudi blog, *ExaByte-level Data Lake at ByteDance* **[V]** — <https://hudi.apache.org/blog/2021/09/01/building-eb-level-data-lake-using-hudi-at-bytedance>
- BestHub/DataFun translations of ByteDance HDFS talks (secondary) **[V]** — <https://besthub.dev/articles/bytedance-s-hdfs-architecture-and-evolution-design-challenges-and-optimizations-2fca6683452e>
- Pook (Criteo), Strata EU 2018 abstract **[V]** — <https://conferences.oreilly.com/strata/strata-eu-2018/public/schedule/detail/64647.html>
- Pook (Criteo), Apache Big Data Seville 2016 **[V]** — <https://plusone.apache.org/2017/01/12/apache-big-data-seville-2016-create-a-hadoop-cluster-and-migrate-39pb-data-plus-150000-jobsday-stuart-pook/>
