# Citation Verification Log

[Home](Home) · [References](References)

This page records **how each kind of claim in the wiki was checked**, so readers and maintainers know what to re-verify.

## Legend

| Tag | Meaning |
|---|---|
| **[V]** | The page was opened/read (or its search-result excerpt was read) while preparing the wiki |
| **[B]** | Standard bibliographic reference given from general knowledge; venue/DOI/URL should be confirmed |
| **[D]** | Derived by arithmetic or reasoning from cited facts; shown with its computation |

## What was and was not read

| Source group | Status | Notes |
|---|---|---|
| Repository README | [V] full text | Basis for every CI/profile claim |
| `docs/VALIDATION.md` | [V] full text | Basis for run IDs and failure diagnoses |
| Other repo files (`docs/SCALING_AND_COMPONENTS.md`, `CONTRIBUTING.md`, workflows, `scripts/*`, Compose files) | **Not read** | Only the README's descriptions of them are used. Review chapters 10–11 against the real files |
| The ChatGPT shared conversation | **Not readable** | The link returned only its title ("Review Hadoop Simulation Strategy"); no conversation content was used |
| Hadoop 3.4.0 / 3.5.0 release notes and releases page | [V] excerpts | 3.5.0 date (2026-04-02) and listed features come from these excerpts |
| Spark 4.1.1 / 4.0.1 docs | [V] excerpts | Cluster managers, YARN since 0.6.0, Java 17 note |
| Uber, LinkedIn, ByteDance, Criteo sources | [V] excerpts | See Ch12; ByteDance numbers come from translated secondary articles; Criteo materials are 2016–2018 |
| Databricks GraySort posts and Spark news | [V] excerpts | Vendor-authored; ratified by benchmark committee per Spark news |
| GitHub runner specs | [V] excerpts | Standard Linux public-repo runner: 4 vCPU / 16 GB / 14 GB; private: 2 vCPU / 8 GB |
| arXiv papers (Ch13) | [V] abstracts/excerpts only | Preprints; full texts not reviewed |
| Classic papers (GFS, MapReduce, HDFS, YARN, Hive, Tez, Spark SQL, DRF, Bigtable, ZooKeeper, Lakehouse) | [B] except RDD paper [V] | Confirm DOIs/URLs |
| Apache 3.2.1 doc pages linked by the repo README | [B] | Linked from README; not individually opened |

## Claims worth re-checking before publication

| Claim | Where | Basis | Action |
|---|---|---|---|
| Default replica placement for $r=3$ | Ch02 | [B] | Check HDFS Architecture page |
| NameNode ≈150 bytes/object rule of thumb | Ch02 | Folk rule, flagged | Measure on your version |
| `RS-6-3-1024k` default EC policy | Ch02 | [B] | Check Hadoop EC docs |
| Dead-node interval formula $2T_{\text{recheck}}+10T_{\text{hb}}$ | Ch02, Ch11 | [D] from Hadoop source knowledge | Verify in `DatanodeManager` for your version |
| MapReduce engine deprecated in later Hive lines | Ch05 | [B] | Check Hive release notes for your version |
| YARN GPU support docs | Ch13 | [B] | Check "Using GPU on YARN" for your version |
| ByteDance 10 EB / 100,000+ nodes / "tens of EB" | Ch12 | Secondary, inconsistent | Prefer primary ByteDance/ApacheCon material |
| Criteo cluster sizes and cloud-cost claims | Ch09, Ch12 | Dated primary talks | Check for current Criteo posts |
| Resilience profile status | Ch00, Ch10, Ch11 | README at time of reading said live pass pending | Update after the next Actions run |

## Maintenance checklist

1. Re-open each [V] link and confirm it still says what the wiki states.
2. Convert [B] items to [V] after confirming the DOI/URL.
3. Update dates and run IDs in Ch11 after each significant CI change.
4. Add new companies only with a primary source and a date.
