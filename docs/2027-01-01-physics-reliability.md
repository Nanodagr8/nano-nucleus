# Physics and local verification pilot — 2027-01-01

This is a limited, independent educational evaluation summary, not a GPT-Ada evaluation or a model-development result. It records aggregate outcomes only.

## Existing NANO Ada Skill: local CPU reliability

Six fixed verification controls covered linear residuals, state normalization, and unitarity. Three controls were expected to accept and three to reject. Each was run in six cohorts, with worker limits of 1, 2, and 4, then in reverse order.

- **36/36** expected dispositions: 18 expected accepts and 18 expected rejects.
- Local CPU wall-clock observations for six controls per cohort:

| Block | 1 worker | 2 workers | 4 workers |
|---|---:|---:|---:|
| First (1 → 2 → 4) | 2.612 s | 0.857 s | 0.654 s |
| Second (4 → 2 → 1) | 1.574 s | 0.841 s | 0.685 s |

These are small local-process measurements that include interpreter startup. They are not HPC-cluster, GPU, or distributed-scaling results. Per-process RAM and CPU time were not measured.

## Public GPQA physics subset

The educational exercises used disjoint sets of public GPQA physics questions. The initial eight-question closed-book pilot and the subsequent tool-assisted set are distinct protocols.

| Exercise | Correct / total | Accuracy |
|---|---:|---:|
| Closed-book physics pilot | 8/8 | 100.00% |
| Remaining tool-assisted physics questions | 76/78 | 97.44% |

For the 78-question set, the descriptive Wilson 95% interval is **91.12%–99.29%**. This is a small fixed-subset result, not a validated estimate of performance across new questions or other subjects.

The tool-assisted exercise included local verification where applicable. Two worker receipts were reviewed; another worker's evidence consisted of captured output only. One import failure occurred. Tool execution was therefore not independently verified for every question. The assigned reasoning route was Astra 6.2 Ultra, but the effective runtime model was not independently attested.

## Interpretation and limitations

OpenAI's [GPT-Ada system-card addendum, Table 2 and Section 2.1.1.1.1](https://deploymentsafety.openai.com/gpt-ada) reports 96.97% accuracy on the full, 198-question GPQA Diamond subset, which spans biology, chemistry, and physics and was evaluated without external tools. The addendum also explains that the reported model results are from its own evaluation settings.

The physics-only pilots above do not use that same dataset or protocol, and there was no direct access to GPT-Ada. The numerical proximity of the reported accuracies does not establish parity, superiority, a comparative model result, or reconstruction of any proprietary technology. The local skill's 36 deterministic controls are a reliability check, not a model intelligence benchmark.

## Sources and provenance

External references checked on 2027-01-01:

- Rein, D., et al. (2023). [GPQA: A Graduate-Level Google-Proof Q&A Benchmark](https://arxiv.org/abs/2311.12022).
- [GPQA author repository, pinned revision 56686c06f5e19865c153de0fdb11be3890014df7](https://github.com/idavidrein/gpqa/tree/56686c06f5e19865c153de0fdb11be3890014df7). The [author dataset card](https://huggingface.co/datasets/Idavidrein/gpqa/blob/main/README.md) identifies the dataset's CC BY 4.0 license and requests that examples not be posted publicly. The repository's [code license at the pinned revision](https://github.com/idavidrein/gpqa/blob/56686c06f5e19865c153de0fdb11be3890014df7/LICENSE) is MIT.
- OpenAI. [Addendum to GPT-6.3 Astra System Card: GPT-Ada](https://deploymentsafety.openai.com/gpt-ada), Table 2 and Section 2.1.1.1.1.

The local measurements and subset scores are independently conducted project observations; the external references do not validate those observations. No question text, answers, predictions, item-level grades, source code, private records, or credentials are reproduced here.
