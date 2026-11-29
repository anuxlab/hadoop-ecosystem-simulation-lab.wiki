# Glossary

[Home](Home) · [References](References)

| Term | Meaning |
|---|---|
| **AM (ApplicationMaster)** | Per-application YARN process that negotiates containers and runs tasks ([Ch03](Ch03-YARN)) |
| **Beeline** | JDBC command-line client for HiveServer2 ([Ch05](Ch05-Hive-and-Metastore)) |
| **Block** | Unit of HDFS storage; a file is split into blocks, each replicated ([Ch02](Ch02-HDFS)) |
| **Combiner** | Local pre-aggregation of map output to cut shuffle volume ([Ch04](Ch04-MapReduce)) |
| **Container** | YARN resource bundle (memory, vcores, …) in which a task runs |
| **DAG** | Directed acyclic graph of stages/operators (Spark, Tez) |
| **DataNode** | HDFS worker storing block replicas and sending heartbeats |
| **Dominant share / DRF** | Max over resources of a user's usage fraction; basis of Dominant Resource Fairness |
| **Dynamometer / DynoYARN** | LinkedIn tools to scale-test HDFS NameNode and simulate YARN clusters ([Ch10](Ch10-Simulation-Strategy)) |
| **Erasure coding (EC)** | Parity-based redundancy (e.g., RS(6,3)) using less space than replication |
| **Evidence ladder** | Levels of claim from "service registered" to "high availability tested" ([Ch10](Ch10-Simulation-Strategy#the-evidence-ladder)) |
| **Federation / ViewFs / RBF** | Ways to split an HDFS namespace across NameNodes and present one view |
| **fsck** | HDFS tool reporting files, blocks and replica locations |
| **Heartbeat recheck interval** | `dfs.namenode.heartbeat.recheck-interval`; feeds DataNode expiry time |
| **HiveServer2 (HS2)** | Hive service executing SQL submitted via JDBC/Thrift |
| **Lineage** | Record of transformations used by Spark to recompute lost partitions |
| **Metastore** | Catalog of table schemas/partitions/locations (Hive Metastore) |
| **NameNode** | HDFS master holding namespace and block map |
| **Narrow / wide dependency** | Spark partition dependency without / with a shuffle |
| **NodeManager** | Per-node YARN agent launching containers |
| **Overlay (Compose)** | Extra Compose file extending the base stack for one profile |
| **Profile** | A named combination of overlays plus assertions (`core`, `hive`, `spark`, `full`, `distributed`, `scale`, `resilience`) |
| **RDD** | Resilient Distributed Dataset, Spark's original abstraction |
| **ResourceManager** | Global YARN scheduler/arbiter |
| **Shuffle** | Redistribution of intermediate data between stages/phases |
| **Small-files problem** | Many tiny files inflating NameNode memory and task counts |
| **Split** | Logical chunk of input processed by one map task |
| **Storage–compute separation** | Running compute independently of where data is stored (object stores, remote HDFS) |
| **Table format** | Open metadata layer (Iceberg, Hudi, Delta) adding snapshots/ACID over files |
| **Tez** | DAG execution engine for Hive and others on YARN |
| **TonY** | LinkedIn's TensorFlow-on-YARN framework ([Ch13](Ch13-AI-and-the-Future)) |
| **ZooKeeper** | Coordination service used for leader election and configuration |
