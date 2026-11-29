# 🐘 Hadoop Ecosystem Lab — A Knowledge Base for Hadoop, HDFS and Distributed Data Platforms

This wiki is a structured guide to the **Hadoop ecosystem** — HDFS, YARN, MapReduce, Hive, Spark and the systems around them — together with the **simulation lab** that exercises these components in CI on GitHub Actions, and a **research companion** for anyone studying or extending HDFS-style architectures.

Every chapter combines concepts, rendered mathematics, diagrams, evidence from the lab, **clickable inline citations** to primary sources, and **questions with answers** at the end.

> **Repository:** [anuxlab/hadoop-ecosystem-simulation-lab](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/) · use the **sidebar** to jump to any chapter or section.

![Hadoop ecosystem layered view](images/fig-stack-layers.png)
*Figure — Layered view of the Hadoop ecosystem (original). The full component map is in [Ch03](Ch03-Ecosystem-Landscape).*

## Choose your path

| If you want to… | Read |
|---|---|
| Understand what this project set out to do | [Ch01 Introduction, Goals and Objectives](Ch01-Introduction-and-Objectives) |
| Learn Hadoop from the ground up | Ch02 → [Ch03](Ch03-Ecosystem-Landscape) → [Ch04 HDFS](Ch04-HDFS) → [Ch05 YARN](Ch05-YARN) → [Ch06 MapReduce](Ch06-MapReduce) |
| Settle "is Spark part of Hadoop?" | [Ch08](Ch08-Spark-and-Hadoop) and [Ch09](Ch09-Spark-vs-MapReduce) |
| See how the CI simulation works and what it proved | [Ch12](Ch12-Lab-Design-and-Strategy) → [Ch13](Ch13-Experimental-Results) → [Ch14](Ch14-Limitations-and-Reality-Gap) |
| Know what is planned next | [Ch15 Roadmap](Ch15-Roadmap-and-Testing-Model) |
| See who runs Hadoop at scale today | [Ch16 Industry Adoption](Ch16-Industry-Adoption) |
| Do research on HDFS architecture | [Ch17](Ch17-HDFS-Design-Space-and-Research) → [Ch18](Ch18-Research-Methodology) → [Ch19](Ch19-AI-and-the-Future) |

## Curriculum

### Part I · Introduction
| Chapter | What it covers |
|---|---|
| [Ch01](Ch01-Introduction-and-Objectives) | Motivation, research questions, objectives, approach, outcomes at a glance |

### Part II · Core Hadoop
| Chapter | What it covers |
|---|---|
| [Ch02](Ch02-Hadoop-Foundations) | Why Hadoop exists; design principles; foundational mathematics |
| [Ch03](Ch03-Ecosystem-Landscape) | The ecosystem map and a taxonomy of components |
| [Ch04](Ch04-HDFS) | NameNode, DataNodes, blocks, replication, erasure coding, federation |
| [Ch05](Ch05-YARN) | ResourceManager, NodeManagers, schedulers, fairness |
| [Ch06](Ch06-MapReduce) | Programming model, shuffle, cost model |

### Part III · Engines and the Wider Ecosystem
| Chapter | What it covers |
|---|---|
| [Ch07](Ch07-Hive-and-Metastore) | Hive, HiveServer2, the Metastore |
| [Ch08](Ch08-Spark-and-Hadoop) | How Spark relates to Hadoop |
| [Ch09](Ch09-Spark-vs-MapReduce) | Detailed comparison with benchmark evidence |
| [Ch10](Ch10-Beyond-the-Core) | Table formats, object stores, HBase, security, operations |
| [Ch11](Ch11-Architecture-Evolution) | Hadoop 1 → 3.5 and the move to storage–compute separation |

### Part IV · The Simulation Lab
| Chapter | What it covers |
|---|---|
| [Ch12](Ch12-Lab-Design-and-Strategy) | Architecture, profiles, evidence ladder, what can and cannot be simulated |
| [Ch13](Ch13-Experimental-Results) | Run-by-run results and diagnosed failures |
| [Ch14](Ch14-Limitations-and-Reality-Gap) | Limitations and a reality scorecard |
| [Ch15](Ch15-Roadmap-and-Testing-Model) | Eight-phase roadmap and a three-level testing model |

### Part V · Reality, Research and the Future
| Chapter | What it covers |
|---|---|
| [Ch16](Ch16-Industry-Adoption) | Companies running Hadoop at the core: use cases, benefits, sources |
| [Ch17](Ch17-HDFS-Design-Space-and-Research) | Design space, durability and queueing models, open problems |
| [Ch18](Ch18-Research-Methodology) | How to run rigorous experiments with the lab |
| [Ch19](Ch19-AI-and-the-Future) | AI × Hadoop: facts, preprints and clearly labelled hypotheses |

## Conventions

- **Citations** appear as numbered links, for example [\[27\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html "HDFS Architecture (3.2.1)"); each opens the source directly and all are listed in [References](References).
- **Mathematics** uses GitHub LaTeX: inline `$x^2$` and display `$$ … $$`.
- **Figures** are original unless a credit is given; Mermaid diagrams are rendered natively by GitHub.
- **Lab claims** reflect the [Project Technical Review](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf) dated 29 November 2026 and the repository documentation; they describe recorded runs, not the live repository state — check the [Actions tab](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/actions).
- **Derived numbers** are marked *derived* and show their arithmetic.
