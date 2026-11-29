# 🐘 Hadoop Ecosystem Lab — A Learning Hub

A self-contained guide to the **Hadoop ecosystem** (HDFS, YARN, MapReduce, Hive, Spark and friends), to how this repository **simulates it in CI on GitHub Actions**, and to how far that simulation reflects **real production infrastructure**. Every chapter combines concepts, rendered mathematics, diagrams, repo-specific evidence, cited sources and **questions with answers** at the end.

> Use the **sidebar** to jump to any chapter, or straight to its *Q&A*.

> **Repository:** [anuxlab/hadoop-gha-sandbox](https://github.com/anuxlab/hadoop-gha-sandbox) · **License:** MIT

## Start here

| If you are… | Read |
|---|---|
| New to Hadoop | [Ch01 Foundations](Ch01-Hadoop-Foundations) → [Ch02 HDFS](Ch02-HDFS) → [Ch03 YARN](Ch03-YARN) → [Ch04 MapReduce](Ch04-MapReduce) |
| Wondering "is Spark part of Hadoop now?" | [Ch06 Spark and Hadoop](Ch06-Spark-and-Hadoop), then [Ch07 Spark vs MapReduce](Ch07-Spark-vs-MapReduce) |
| Here for the CI simulation | [Ch10 Simulation Strategy](Ch10-Simulation-Strategy) → [Ch11 Evidence and Reality Gap](Ch11-Simulation-Evidence-and-Reality-Gap) |
| Wanting real-world adoption evidence | [Ch12 Industry Adoption](Ch12-Industry-Adoption) |
| Interested in research directions | [Ch13 AI and the Future](Ch13-AI-and-the-Future) |
| Checking sources | [References](References) and the [Citation Verification Log](Citation-Verification-Log) |

## Curriculum

### Part 1 · Project
| Chapter | Topic |
|---|---|
| [Ch00](Ch00-Project-Overview-and-Naming) | What the repo is, what it is not, and a better repository name |

### Part 2 · Core Hadoop
| Chapter | Topic |
|---|---|
| [Ch01](Ch01-Hadoop-Foundations) | Why Hadoop exists, design principles, history |
| [Ch02](Ch02-HDFS) | HDFS: NameNode, DataNodes, blocks, replication, erasure coding, federation |
| [Ch03](Ch03-YARN) | YARN: ResourceManager, NodeManager, schedulers, fairness |
| [Ch04](Ch04-MapReduce) | MapReduce: model, shuffle, cost model |

### Part 3 · Engines on top of Hadoop
| Chapter | Topic |
|---|---|
| [Ch05](Ch05-Hive-and-Metastore) | Hive, HiveServer2, the Metastore |
| [Ch06](Ch06-Spark-and-Hadoop) | How Spark relates to Hadoop (and what "adoption" really means) |
| [Ch07](Ch07-Spark-vs-MapReduce) | Detailed Spark vs MapReduce comparison |
| [Ch08](Ch08-Wider-Ecosystem) | HBase, ZooKeeper, Kafka, Flink, Ozone, Iceberg/Hudi, Trino, security |
| [Ch09](Ch09-Architecture-Evolution) | Hadoop 1 → 2 → 3 → 3.5, and the shift to storage–compute separation |

### Part 4 · Simulation on GitHub Actions
| Chapter | Topic |
|---|---|
| [Ch10](Ch10-Simulation-Strategy) | Profiles, overlays, workflows, evidence ladder, what can and cannot be simulated |
| [Ch11](Ch11-Simulation-Evidence-and-Reality-Gap) | CI run evidence, derived numbers, reality scorecard |

### Part 5 · Reality and the future
| Chapter | Topic |
|---|---|
| [Ch12](Ch12-Industry-Adoption) | Companies still running Hadoop at the core: use cases, benefits, sources |
| [Ch13](Ch13-AI-and-the-Future) | AI × Hadoop: research directions, with clearly separated facts and speculation |

### Reference
[Glossary](Glossary) · [References](References) · [Citation Verification Log](Citation-Verification-Log)

## How every chapter is organised

1. **Overview** — what you will learn.
2. **Concepts** — architecture and technicalities, with official-documentation pointers.
3. **Mathematics** — rendered LaTeX models you can compute by hand.
4. **In this repository** — how the concept appears in our Compose profiles and CI runs.
5. **Questions and answers** — collapsible answers; try before you peek.
6. **Sources** — links used in that chapter.

## Conventions

- **Math** uses GitHub LaTeX: inline `$x^2$`, display `$$ … $$`.
- **Diagrams** are original Mermaid diagrams (rendered natively by GitHub). For the official Apache figures we **link to the documentation page** that hosts them instead of copying the images — see each chapter's *Sources*.
- **Evidence tags** used in [References](References):
  - **[V]** — page was opened and read while preparing this wiki.
  - **[B]** — standard bibliographic reference (paper/venue/DOI) cited from knowledge; confirm the link before publishing.
  - **[D]** — *derived* by us (arithmetic or reasoning from a cited fact); labelled as such in the text.
- **Claims about CI** come only from the repository README and `docs/VALIDATION.md` as of the revision this wiki was built from. Re-check the latest Actions runs before quoting them.

🏠 [Home](Home) · 📚 [References](References) · 📖 [Glossary](Glossary)
