# Glossary

[🏠 Home](Home) · [📚 References](References)

| Term | Meaning |
|---|---|
| **ApplicationMaster (AM)** | Per-application YARN process that negotiates containers and drives tasks ([Ch05](Ch05-YARN)) |
| **Beeline** | JDBC command-line client for HiveServer2 ([Ch07](Ch07-Hive-and-Metastore)) |
| **Block** | Unit of HDFS storage; files are split into blocks that are replicated ([Ch04](Ch04-HDFS)) |
| **Combiner** | Local pre-aggregation of map output to cut shuffle volume ([Ch06](Ch06-MapReduce)) |
| **Container** | YARN resource bundle (memory, vcores, …) in which a task runs |
| **DAG** | Directed acyclic graph of stages or operators (Spark, Tez) |
| **DataNode** | HDFS worker that stores block replicas and sends heartbeats |
| **Dominant share / DRF** | Largest fraction of any resource a user holds; basis of Dominant Resource Fairness |
| **Dynamometer / DynoYARN** | LinkedIn tools for scale-testing the NameNode and simulating YARN clusters ([\[89\]](https://engineering.linkedin.com/blog/2018/02/dynamometer--scale-testing-hdfs-on-minimal-hardware-with-maximum "LinkedIn: Dynamometer (2018)")) |
| **Erasure coding (EC)** | Parity-based redundancy, e.g. RS(6,3), using less space than replication |
| **Evidence ladder** | Levels of claim from "service registered" to "high availability tested" ([Ch12](Ch12-Lab-Design-and-Strategy)) |
| **Federation / ViewFs / RBF** | Ways to split an HDFS namespace across NameNodes behind one view |
| **fsck** | HDFS tool that reports files, blocks and replica locations |
| **Heartbeat recheck interval** | `dfs.namenode.heartbeat.recheck-interval`; contributes to DataNode expiry time |
| **HiveServer2 (HS2)** | Hive service that executes SQL submitted via JDBC/Thrift |
| **Lineage** | Record of transformations Spark uses to recompute lost partitions |
| **Metastore** | Catalog of table schemas, partitions and locations |
| **MTTDL** | Mean time to data loss; a durability metric ([Ch17](Ch17-HDFS-Design-Space-and-Research)) |
| **NameNode** | HDFS master holding the namespace and block map |
| **Narrow / wide dependency** | Spark partition dependency without / with a shuffle |
| **NodeManager** | Per-node YARN agent that launches containers |
| **Overlay (Compose)** | Extra Compose file that extends the base stack for one profile |
| **Profile** | Named combination of overlays and assertions (`core`, `hive`, `spark`, `full`, `distributed`, `scale`, `resilience`, `hdfs-ops`, `yarn-advanced`, `spark-yarn`, `trino`) |
| **RDD** | Resilient Distributed Dataset, Spark's original abstraction ([\[66\]](https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/zaharia "Zaharia et al. Resilient Distributed Datasets. NSDI 2012")) |
| **ResourceManager (RM)** | Global YARN scheduler and arbiter |
| **Shuffle** | Redistribution of intermediate data between stages or phases |
| **Small-files problem** | Many tiny files inflating NameNode memory and task counts |
| **Split** | Logical chunk of input processed by one map task |
| **Storage–compute separation** | Running compute independently of where data is stored |
| **Table format** | Open metadata layer (Iceberg, Hudi, Delta) adding snapshots and ACID over files |
| **Tez** | DAG execution engine for Hive and others on YARN |
| **TonY** | LinkedIn's TensorFlow-on-YARN framework ([\[90\]](https://engineering.linkedin.com/blog/2018/09/open-sourcing-tony--native-support-of-tensorflow-on-hadoop "LinkedIn: Open sourcing TonY (2018)")) |
| **ZooKeeper** | Coordination service for leader election and configuration |
