# Ch18 · Research Methodology with the Lab

[◀ Ch17 · HDFS Design Space and Research](Ch17-HDFS-Design-Space-and-Research) · [🏠 Home](Home) · [Ch19 · AI and the Future ▶](Ch19-AI-and-the-Future)

---

## Principles

A CI lab is most valuable for research when experiments are **hypothesis-driven, controlled and graded**.

1. **State a falsifiable hypothesis** before building the test (for example "with a 10 s recheck interval, a stopped DataNode is declared dead within 60 s").
2. **Control variables** — pin image tags and Java versions [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)") [\[21\]](https://github.com/big-data-europe/docker-hadoop "Big Data Europe: docker-hadoop"); vary one factor at a time; keep Compose overlays minimal.
3. **Measure, don't merely observe** — capture timings, counters and `fsck` output as machine-readable artifacts [\[17\]](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts "GitHub Docs: Workflow artifacts").
4. **Grade the evidence** using the ladder ([Ch12](Ch12-Lab-Design-and-Strategy#the-evidence-ladder)) and declare harness assistance explicitly, as the resilience result does ([Ch13](Ch13-Experimental-Results)).
5. **Separate mechanism from scale** — a small lab can establish *mechanisms* (detection, retry, placement logic), not production performance ([Ch14](Ch14-Limitations-and-Reality-Gap)).

## Experiment card template

| Field | Content |
|---|---|
| **Question / hypothesis** | What exactly is being tested? |
| **Profile and overlay** | Which Compose files; what is changed vs baseline |
| **Independent variables** | Settings varied (e.g. recheck interval) |
| **Dependent measures** | Times, counters, replica counts, exit states |
| **Assertions** | Explicit PASS/FAIL conditions |
| **Evidence level** | Highest ladder rung the design can reach |
| **Threats to validity** | Shared host, noisy neighbours, version specificity |
| **Artifacts** | Logs, `fsck`, `compose ps`, parsed metrics |

## Candidate experiments

| ID | Experiment | Hypothesis | Measures | Roadmap link |
|---|---|---|---|---|
| **E1** | **Native re-replication** (no `setrep`) | After DataNode return or replacement, the NameNode restores the target replication without client intervention within $T_{\text{restore}}$ | Time to full replication; `fsck` under-replicated count | Phase 3 |
| **E2** | **Detection-time sweep** | $T_{\text{expire}}=2T_{\text{recheck}}+10T_{\text{hb}}$ predicts measured declaration time | Declaration time vs setting | Phase 3 |
| **E3** | **Erasure coding on a small cluster** | RS(3,2) works with five DataNodes; a lost cell is reconstructed | Storage overhead; reconstruction success; read during loss [\[37\]](https://hadoop.apache.org/docs/r3.4.0/hadoop-project-dist/hadoop-hdfs/HDFSErasureCoding.html "HDFS Erasure Coding (3.4.0)") | Phase 3 |
| **E4** | **Fake rack topology** | Placement honours rack labels (second replica on a different rack) | `fsck -racks` placement assertions [\[27\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html "HDFS Architecture (3.2.1)") | Phase 8 (partial) |
| **E5** | **NodeManager failure mid-job** | The ApplicationMaster retries the lost attempts and the job completes or fails as configured | Attempt counts; final state [\[33\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-yarn/hadoop-yarn-site/YARN.html "YARN Architecture (3.2.1)") | Phase 2 |
| **E6** | **Namespace pressure** | NameNode heap and RPC latency grow with object count as the rule of thumb predicts ([Ch04](Ch04-HDFS#mathematics)) | Heap, RPC queue time vs number of files | Dynamometer-style [\[89\]](https://engineering.linkedin.com/blog/2018/02/dynamometer--scale-testing-hdfs-on-minimal-hardware-with-maximum "LinkedIn: Dynamometer (2018)") |
| **E7** | **HA failover** | Clients continue after the active NameNode is killed | Failover time; client errors | Phase 6 |

**Model for E1/E2 (derived).** Time to restore replication after a node loss:

$$
T_{\text{restore}}\approx T_{\text{expire}}+T_{\text{schedule}}+\frac{B_{\text{lost}}}{R_{\text{repl}}}
$$

with $B_{\text{lost}}$ the bytes on the lost node and $R_{\text{repl}}$ the effective re-replication throughput. In a single-host lab $R_{\text{repl}}$ is limited by shared disk and CPU, so *compare relative effects* rather than absolute times.

## Statistics on shared runners

GitHub-hosted runners are shared VMs, so timings are noisy [\[14\]](https://docs.github.com/en/actions/reference/runners/github-hosted-runners "GitHub Docs: GitHub-hosted runners reference"). Use repeated runs ($n\ge5$ where affordable) and report intervals:

$$
\bar x\ \pm\ t_{n-1,\,1-\alpha/2}\,\frac{s}{\sqrt n}
$$

To estimate a mean within a margin $E$ with sample standard deviation $s$, you need approximately

$$
n\;\ge\;\left(\frac{t\,s}{E}\right)^{2}
$$

For heavily skewed timings, report medians with bootstrap intervals. Treat **pass/fail** assertions separately from timing results — they need no statistics but must be deterministic.

## Threats to validity

| Threat | Example | Mitigation |
|---|---|---|
| **Internal** | Harness intervention masks native behaviour (`setrep`) | State it; add a no-intervention variant (E1) |
| **Construct** | "Live replica" measured differently by different tools | Use one authoritative command (`fsck`) and quote output |
| **External** | Hadoop 3.2.1 results applied to 3.5.0 | Version-matrix runs [\[25\]](https://hadoop.apache.org/docs/r3.5.0/hadoop-project-dist/hadoop-common/release/3.5.0/RELEASENOTES.3.5.0.html "Apache Hadoop 3.5.0 release notes") |
| **Environmental** | Noisy neighbours on shared VMs | Repeated runs; relative comparisons |
| **Scale** | Small data hides skew and GC effects | Pair with emulation such as Dynamometer [\[89\]](https://engineering.linkedin.com/blog/2018/02/dynamometer--scale-testing-hdfs-on-minimal-hardware-with-maximum "LinkedIn: Dynamometer (2018)") |

## Reproducibility checklist

- Pin image tags (preferably digests) and record the full version set per run [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)").
- Keep overlays minimal and explicit; never inherit test-only settings into other profiles [\[3\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/VALIDATION.md "Validation evidence (docs/VALIDATION.md)").
- Archive diagnostics and parsed results per run [\[17\]](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts "GitHub Docs: Workflow artifacts"); note UTC scheduling and default-branch execution [\[16\]](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows "GitHub Docs: Events that trigger workflows").
- Seed synthetic data deterministically (the scale profile uses fixed file and line counts) [\[3\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/VALIDATION.md "Validation evidence (docs/VALIDATION.md)").
- Link every claim to a run ID.

## Questions and answers

<details><summary><b>Q1.</b> Why add a no-intervention variant of the resilience test?</summary>

Because the existing result used `setrep`; only a variant without it can attribute restoration to the NameNode ([Ch13](Ch13-Experimental-Results)).
</details>

<details><summary><b>Q2.</b> How many runs for a ±2 s margin if $s=5$ s and $t\approx2.8$?</summary>

$n\ge(2.8\times5/2)^2=49$ — more than most CI budgets, which suggests relaxing the margin or reducing variance.
</details>

<details><summary><b>Q3.</b> Why compare relative effects rather than absolute times on shared runners?</summary>

Absolute throughput depends on noisy shared resources; ratios under the same conditions are more stable.
</details>

<details><summary><b>Q4.</b> What can E3 (EC on five DataNodes) show and not show?</summary>

It can show mechanism and storage overhead; it cannot show rack-level fault tolerance or realistic reconstruction traffic.
</details>

<details><summary><b>Q5.</b> How should negative results be handled?</summary>

Record them with run IDs and diagnostics — the lab's two diagnosed failures became its most informative findings ([Ch13](Ch13-Experimental-Results)).
</details>

## Further reading

- [\[4\]](https://github.com/anuxlab/hadoop-ecosystem-simulation-lab/blob/main/docs/PROJECT_TECHNICAL_REVIEW.pdf "Project Technical Review, 29 November 2026 (docs/PROJECT_TECHNICAL_REVIEW.pdf)") · [\[37\]](https://hadoop.apache.org/docs/r3.4.0/hadoop-project-dist/hadoop-hdfs/HDFSErasureCoding.html "HDFS Erasure Coding (3.4.0)") · [\[27\]](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html "HDFS Architecture (3.2.1)") · [\[89\]](https://engineering.linkedin.com/blog/2018/02/dynamometer--scale-testing-hdfs-on-minimal-hardware-with-maximum "LinkedIn: Dynamometer (2018)") · [\[14\]](https://docs.github.com/en/actions/reference/runners/github-hosted-runners "GitHub Docs: GitHub-hosted runners reference")

---
[◀ Ch17 · HDFS Design Space and Research](Ch17-HDFS-Design-Space-and-Research) · [🏠 Home](Home) · [Ch19 · AI and the Future ▶](Ch19-AI-and-the-Future)
