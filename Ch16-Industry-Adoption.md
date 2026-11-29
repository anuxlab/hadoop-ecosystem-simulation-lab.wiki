# Ch16 · Industry Adoption

[◀ Ch15 · Roadmap and Testing Model](Ch15-Roadmap-and-Testing-Model) · [🏠 Home](Home) · [Ch17 · HDFS Design Space and Research ▶](Ch17-HDFS-Design-Space-and-Research)

---

## Method

This chapter lists organisations whose **own engineering publications** describe Hadoop components (HDFS, YARN, Hive and surrounding tooling) as core infrastructure. For each: *use cases*, *benefits as the company states them*, *source and date* and *caveats*.

**Rules.** Primary sources (company blogs, conference pages) wherever possible; secondary or translated sources are flagged; dates matter; the list is **not exhaustive** and has selection bias — companies that publish engineering posts are over-represented. Other large operators were not verified in this pass and are deliberately omitted rather than asserted.

## Uber

**Use cases.** Uber adopted Hadoop for storage (HDFS) and compute (YARN) and uses it for batch and streaming analytics such as fraud detection, machine learning and ETA calculation (2018) [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)"). By 2025, millions of Spark, Presto and Ray workloads run daily across HDFS and cloud object storage; the observability system covers over 400,000 Spark applications and 2 million Presto queries per day, and the infrastructure runs 6.7 million YARN containers per day [\[84\]](https://www.uber.com/blog/i-o-observability-for-ubers-massive-petabyte-scale-data-lake/ "Uber: I/O Observability for Uber's Massive Petabyte-Scale Data Lake (2025)").

**Scale.** In 2017 data on HDFS grew more than 400 %, and Uber scaled the infrastructure accordingly while improving performance [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)"). A 2024 post describes one of the largest HDFS deployments in the world, with exabytes of data across tens of clusters [\[83\]](https://www.uber.com/blog/balancing-hdfs-datanodes-in-the-uber-datalake/ "Uber: Balancing HDFS DataNodes in the Uber DataLake (2024)").

**Benefits and levers (as stated).** ViewFs to split namespaces, frequent upgrades, NameNode GC tuning, small-file limits, a load-management service, a read-only NameNode replica, a separate HDFS for HBase and an earlier YARN than HDFS [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)"); *Hadoop Manager* automates safe fleet operations and Hadoop infrastructure was containerised [\[82\]](https://www.uber.com/blog/hadoop-container-blog/ "Uber: Containerizing Apache Hadoop Infrastructure at Uber (2021)").

**Direction.** A hybrid "CloudLake" architecture expands cloud capacity while gradually decommissioning on-premises capacity [\[84\]](https://www.uber.com/blog/i-o-observability-for-ubers-massive-petabyte-scale-data-lake/ "Uber: I/O Observability for Uber's Massive Petabyte-Scale Data Lake (2025)") — Hadoop stays in production while the platform evolves.

## LinkedIn

**Use cases.** Hadoop has been the basis of LinkedIn's analytics infrastructure from the early days and is its canonical big-data platform [\[85\]](https://engineering.linkedin.com/blog/2021/the-exabyte-club--linkedin-s-journey-of-scaling-the-hadoop-distr "LinkedIn: The exabyte club (2021)"). Hadoop clusters also feed deep-learning training through **TonY**, motivated by hundreds of petabytes of data already on Hadoop [\[90\]](https://engineering.linkedin.com/blog/2018/09/open-sourcing-tony--native-support-of-tensorflow-on-hadoop "LinkedIn: Open sourcing TonY (2018)").

**Scale (2021).** One exabyte across all Hadoop clusters; largest cluster 10,000 nodes and 500 PB [\[85\]](https://engineering.linkedin.com/blog/2021/the-exabyte-club--linkedin-s-journey-of-scaling-the-hadoop-distr "LinkedIn: The exabyte club (2021)"); trade press reported clusters roughly doubling each year and the YARN layer scaled beyond 10,000 nodes with the in-house *Robin* service [\[91\]](https://www.hpcwire.com/bigdatawire/2021/09/13/linkedin-open-sources-tech-behind-10000-node-hadoop-cluster/ "HPCwire: LinkedIn Open Sources Tech Behind 10,000-Node Hadoop Cluster (2021)") [\[86\]](https://engineering.linkedin.com/blog/2021/scaling-linkedin-s-hadoop-yarn-cluster-beyond-10-000-nodes "LinkedIn: Scaling LinkedIn's Hadoop YARN cluster beyond 10,000 nodes (2021)").

**Benefits and levers.** HDFS tuning, satellite clusters for small files, an Observer NameNode, Dynamometer and DynoYARN for scale testing [\[85\]](https://engineering.linkedin.com/blog/2021/the-exabyte-club--linkedin-s-journey-of-scaling-the-hadoop-distr "LinkedIn: The exabyte club (2021)") [\[89\]](https://engineering.linkedin.com/blog/2018/02/dynamometer--scale-testing-hdfs-on-minimal-hardware-with-maximum "LinkedIn: Dynamometer (2018)"); a rolling-upgrade framework (2023) with a success rate above 99 % [\[87\]](https://engineering.linkedin.com/blog/2023/deployment-of-exabyte-backed-big-data-components "LinkedIn: Deployment of Exabyte-Backed Big Data Components (2023)"); **OpenHouse** manages tables persisted on HDFS in Iceberg format [\[88\]](https://engineering.linkedin.com/blog/2023/taking-charge-of-tables--introducing-openhouse-for-big-data-mana "LinkedIn: Introducing OpenHouse (2023)").

**Caveat.** The same 2021 coverage mentions LinkedIn posts about migrating Hadoop assets to Azure [\[91\]](https://www.hpcwire.com/bigdatawire/2021/09/13/linkedin-open-sources-tech-behind-10000-node-hadoop-cluster/ "HPCwire: LinkedIn Open Sources Tech Behind 10,000-Node Hadoop Cluster (2021)") — consult current LinkedIn engineering posts for the present split.

## ByteDance

**Use cases.** In a 2023 ApacheCon Asia session a ByteDance storage engineer describes HDFS as storage for the traditional Hadoop warehouse, the base for compute engines in a storage–compute-separated architecture and the storage base for machine-learning model training [\[92\]](https://apachecon.com/acasia2023/sessions/datastorage-1091.html "ApacheCon Asia 2023: Bytedance 100 billion file HDFS clustering practice"). Separately, ByteDance describes an exabyte-level data lake on Apache Hudi for recommendation, including feature engineering and model training [\[93\]](https://hudi.apache.org/blog/2021/09/01/building-eb-level-data-lake-using-hudi-at-bytedance "Apache Hudi blog: Building an ExaByte-level Data Lake Using Apache Hudi at ByteDance").

**Scale (secondary source).** Translations of talks report HDFS serving Hive, HBase, logs, Kafka storage, YARN, Flink, Spark and MapReduce, with figures such as 10 EB across 100,000+ nodes in one article and "tens of exabytes" in another [\[94\]](https://besthub.dev/articles/bytedance-s-hdfs-architecture-and-evolution-design-challenges-and-optimizations-2fca6683452e "BestHub: ByteDance HDFS architecture and evolution (translated talk, secondary)"). Treat these as indicative: the numbers differ by article and date.

## Criteo

**Use cases.** Ad-tech batch analytics. A Strata Europe 2018 session describes a 2,000-node production cluster running 300,000+ jobs per day plus a 1,200-node backup cluster in the company's own data centres [\[95\]](https://conferences.oreilly.com/strata/strata-eu-2018/public/schedule/detail/64647.html "Pook (Criteo): Strata Data Conference Europe 2018 session"); a 2016 talk describes 39 PB raw storage and 100,000+ jobs per day [\[96\]](https://plusone.apache.org/2017/01/12/apache-big-data-seville-2016-create-a-hadoop-cluster-and-migrate-39pb-data-plus-150000-jobsday-stuart-pook/ "Pook (Criteo): Apache Big Data Seville 2016").

**Benefits as claimed.** Control of hardware and network and, in the speaker's argument, a large cost advantage over cloud for steady batch workloads [\[95\]](https://conferences.oreilly.com/strata/strata-eu-2018/public/schedule/detail/64647.html "Pook (Criteo): Strata Data Conference Europe 2018 session").

**Caveat — dated.** These are 2016–2018 materials; check Criteo's current architecture before citing it as present-day.

## Summary table

| Organisation | Core use cases | Stated benefits / outcomes | Sources | Reliability note |
|---|---|---|---|---|
| **Uber** | Analytics, fraud, ML, ETA; Spark/Presto/Ray over HDFS | Scaled HDFS >400 % with better performance; isolation and safe upgrades; hybrid path | [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)") [\[82\]](https://www.uber.com/blog/hadoop-container-blog/ "Uber: Containerizing Apache Hadoop Infrastructure at Uber (2021)") [\[83\]](https://www.uber.com/blog/balancing-hdfs-datanodes-in-the-uber-datalake/ "Uber: Balancing HDFS DataNodes in the Uber DataLake (2024)") [\[84\]](https://www.uber.com/blog/i-o-observability-for-ubers-massive-petabyte-scale-data-lake/ "Uber: I/O Observability for Uber's Massive Petabyte-Scale Data Lake (2025)") | Primary, recent |
| **LinkedIn** | Analytics platform; DL via TonY; Iceberg on HDFS | 1 EB; 10k-node cluster; reliable rolling upgrades; open-sourced scale tools | [\[85\]](https://engineering.linkedin.com/blog/2021/the-exabyte-club--linkedin-s-journey-of-scaling-the-hadoop-distr "LinkedIn: The exabyte club (2021)") [\[86\]](https://engineering.linkedin.com/blog/2021/scaling-linkedin-s-hadoop-yarn-cluster-beyond-10-000-nodes "LinkedIn: Scaling LinkedIn's Hadoop YARN cluster beyond 10,000 nodes (2021)") [\[87\]](https://engineering.linkedin.com/blog/2023/deployment-of-exabyte-backed-big-data-components "LinkedIn: Deployment of Exabyte-Backed Big Data Components (2023)") [\[88\]](https://engineering.linkedin.com/blog/2023/taking-charge-of-tables--introducing-openhouse-for-big-data-mana "LinkedIn: Introducing OpenHouse (2023)") | Primary; partly migrating |
| **ByteDance** | Hadoop warehouse; storage–compute separation; ML storage; Hudi lake | Exabyte scale; custom NameNode and federation | [\[92\]](https://apachecon.com/acasia2023/sessions/datastorage-1091.html "ApacheCon Asia 2023: Bytedance 100 billion file HDFS clustering practice") [\[93\]](https://hudi.apache.org/blog/2021/09/01/building-eb-level-data-lake-using-hudi-at-bytedance "Apache Hudi blog: Building an ExaByte-level Data Lake Using Apache Hudi at ByteDance") [\[94\]](https://besthub.dev/articles/bytedance-s-hdfs-architecture-and-evolution-design-challenges-and-optimizations-2fca6683452e "BestHub: ByteDance HDFS architecture and evolution (translated talk, secondary)") | Mixed primary / secondary |
| **Criteo** | Ad-tech batch on bare metal | Cost and control vs cloud (their claim) | [\[95\]](https://conferences.oreilly.com/strata/strata-eu-2018/public/schedule/detail/64647.html "Pook (Criteo): Strata Data Conference Europe 2018 session") [\[96\]](https://plusone.apache.org/2017/01/12/apache-big-data-seville-2016-create-a-hadoop-cluster-and-migrate-39pb-data-plus-150000-jobsday-stuart-pook/ "Pook (Criteo): Apache Big Data Seville 2016") | Primary but dated |

## What the pattern tells us

1. **Hadoop's strongest remaining niche** is very large, steady, batch-heavy estates where migration cost is high and data gravity is real.
2. These companies **rewrote the edges, not the core**: Spark and Presto instead of MapReduce, Iceberg or Hudi instead of raw Hive tables, federation and custom NameNodes to defeat the single-NameNode limit.
3. **Hybrid drift** is visible: Uber, and per press LinkedIn, extend to cloud while Hadoop stays in production.
4. **Operations dominate**: upgrades, balancing, small files, observability — the areas where a small CI lab cannot substitute for production experience ([Ch14](Ch14-Limitations-and-Reality-Gap)).

## Questions and answers

<details><summary><b>Q1.</b> Does this chapter prove Hadoop is growing?</summary>

No. It shows very large operators still run it; it says nothing about market-wide growth.
</details>

<details><summary><b>Q2.</b> Why is Uber's use of Spark and Presto consistent with "still using Hadoop"?</summary>

Those engines run over HDFS and YARN (and increasingly cloud storage); Hadoop persists as the substrate even when MapReduce is not the engine [\[84\]](https://www.uber.com/blog/i-o-observability-for-ubers-massive-petabyte-scale-data-lake/ "Uber: I/O Observability for Uber's Massive Petabyte-Scale Data Lake (2025)").
</details>

<details><summary><b>Q3.</b> Why is Criteo's cloud-cost claim not a general rule?</summary>

It reflects one company's always-on batch workload, hardware contracts and period (2016–2018); elastic workloads may favour cloud.
</details>

<details><summary><b>Q4.</b> How should these companies be cited in your own documents?</summary>

Cite the primary post and date, say "as stated by the company" and re-check for newer posts before publishing.
</details>

<details><summary><b>Q5.</b> What do these sources imply for research?</summary>

The hard, publishable problems sit in metadata scalability, small files, upgrades and observability ([Ch17](Ch17-HDFS-Design-Space-and-Research)).
</details>

## Further reading

- [\[81\]](https://www.uber.com/blog/scaling-hdfs/ "Uber: Scaling Uber's Apache Hadoop Distributed File System for Growth (2018)") · [\[85\]](https://engineering.linkedin.com/blog/2021/the-exabyte-club--linkedin-s-journey-of-scaling-the-hadoop-distr "LinkedIn: The exabyte club (2021)") · [\[92\]](https://apachecon.com/acasia2023/sessions/datastorage-1091.html "ApacheCon Asia 2023: Bytedance 100 billion file HDFS clustering practice") · [\[95\]](https://conferences.oreilly.com/strata/strata-eu-2018/public/schedule/detail/64647.html "Pook (Criteo): Strata Data Conference Europe 2018 session") · [\[91\]](https://www.hpcwire.com/bigdatawire/2021/09/13/linkedin-open-sources-tech-behind-10000-node-hadoop-cluster/ "HPCwire: LinkedIn Open Sources Tech Behind 10,000-Node Hadoop Cluster (2021)")

---
[◀ Ch15 · Roadmap and Testing Model](Ch15-Roadmap-and-Testing-Model) · [🏠 Home](Home) · [Ch17 · HDFS Design Space and Research ▶](Ch17-HDFS-Design-Space-and-Research)
