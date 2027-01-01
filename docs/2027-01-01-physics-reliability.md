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

## Matched MMLU-Pro physics pilot

A separate educational pilot used the same fixed 24-question sample in both conditions, drawn from the 1,299 physics test rows of MMLU-Pro at the pinned dataset revision cited below.

| Condition | Correct / total | Accuracy |
|---|---:|---:|
| Closed-book baseline | 23/24 | 95.83% |
| NANO Ada-assisted | 22/24 | 91.67% |

The matched aggregate outcomes were 22 correct in both conditions, 1 wrong in both, 1 correct only in the baseline, and 0 correct only in the assisted condition. The descriptive two-sided exact McNemar test gives **p = 1.0** (one discordant pair). This is not evidence of an improvement or of equivalence. One changed response was reported to involve equivalent answer options; the original published key was preserved for scoring.

The assisted condition reported 14/14 self-derived calculation checks, and the native execution receipt's hash was verified. Those checks do not establish the correctness of every answer. The assigned route was Astra 6.2 Ultra, but the effective model was not independently attested and model token use was not observed. The conditions used different workers on the same small public sample, so the comparison cannot isolate a causal impact of NANO Ada. There is no directly comparable standalone GPT-Ada result for this protocol, and no claim of technology reconstruction.

## Matched SciBench numerical physics pilot

A further educational pilot used the same fixed 16 publicly released textbook cases in both conditions: 8 classical mechanics and 8 thermodynamics. Numerical answers were scored with the 5% relative-error tolerance described in [SciBench (Wang, et al., 2024), Section 4.1](https://openreview.net/pdf/f01ff34c47fce2b00692fa8e05514f1f676bc4ee.pdf#page=5).

| Condition | Correct / total | Accuracy |
|---|---:|---:|
| Closed-book baseline | 13/16 | 81.25% |
| NANO Ada-assisted | 14/16 | 87.50% |

The matched aggregate outcomes were 13 correct in both conditions, 2 wrong in both, 0 correct only in the baseline, and 1 correct only in the assisted condition. The sole discordant result was a baseline abstention; the assisted response was conditional on a physical assumption. The descriptive two-sided exact McNemar test gives **p = 1.0**. Neither a causal improvement nor equivalence is established.

Five groups of actual Ada calculation checks were reported, and the native receipt's hash was verified. These checks do not prove every answer. The assigned route was Astra 6.2 Ultra; effective runtime model identity was not independently attested. Different specialists answered the same small fixed sample. Model tokens and model CPU compute were not measured. This is neither a full SciBench evaluation nor a comparable GPT-Ada result, and does not establish a gain caused by the skill or recreation of any proprietary technology.

## Interpretation and limitations

OpenAI's [GPT-Ada system-card addendum, Table 2 and Section 2.1.1.1.1](https://deploymentsafety.openai.com/gpt-ada) reports 96.97% accuracy on the full, 198-question GPQA Diamond subset, which spans biology, chemistry, and physics and was evaluated without external tools. The addendum also explains that the reported model results are from its own evaluation settings.

The physics-only pilots above do not use that same dataset or protocol, and there was no direct access to GPT-Ada. The numerical proximity of the reported accuracies does not establish parity, superiority, a comparative model result, or reconstruction of any proprietary technology. The local skill's 36 runs of six deterministic controls are a reliability check, not a model intelligence benchmark.

## Sources and provenance

External references checked on 2027-01-01:

- Rein, D., et al. (2023). [GPQA: A Graduate-Level Google-Proof Q&A Benchmark](https://arxiv.org/abs/2311.12022).
- [GPQA author repository, pinned revision 56686c06f5e19865c153de0fdb11be3890014df7](https://github.com/idavidrein/gpqa/tree/56686c06f5e19865c153de0fdb11be3890014df7). The [author dataset card](https://huggingface.co/datasets/Idavidrein/gpqa/blob/main/README.md) identifies the dataset's CC BY 4.0 license and requests that examples not be posted publicly. The repository's [code license at the pinned revision](https://github.com/idavidrein/gpqa/blob/56686c06f5e19865c153de0fdb11be3890014df7/LICENSE) is MIT.
- OpenAI. [Addendum to GPT-6.3 Astra System Card: GPT-Ada](https://deploymentsafety.openai.com/gpt-ada), Table 2 and Section 2.1.1.1.1.

- Wang, Y., et al. (2024). [MMLU-Pro: A More Robust and Challenging Multi-Task Language Understanding Benchmark](https://arxiv.org/abs/2406.01574). The project used the [TIGER-Lab MMLU-Pro dataset, pinned revision b189ec765aa7ed75c8acfea42df31fdae71f97be](https://huggingface.co/datasets/TIGER-Lab/MMLU-Pro/tree/b189ec765aa7ed75c8acfea42df31fdae71f97be); the [authors' dataset card](https://huggingface.co/datasets/TIGER-Lab/MMLU-Pro/blob/main/README.md) lists 1,299 physics questions. The pinned revision is project-recorded provenance; the public dataset card and publication were consulted for this update.

- Wang, X., et al. (2024). [SciBench: Evaluating College-Level Scientific Problem-Solving Abilities of Large Language Models](https://proceedings.mlr.press/v235/wang24z.html), PMLR 235, 50622–50649; [paper, Section 4.1](https://openreview.net/pdf/f01ff34c47fce2b00692fa8e05514f1f676bc4ee.pdf#page=5) specifies the 5% numerical relative-error tolerance. The [author repository's original textbook dataset, pinned revision e14e0ca3d3db0f02928a18d435b9c3d15656a7c5](https://github.com/mandyyyyii/scibench/tree/e14e0ca3d3db0f02928a18d435b9c3d15656a7c5/dataset/original) is project-recorded provenance; the publication was consulted for this update.

The local measurements and subset scores are independently conducted project observations; the external references do not validate those observations. No question text, answers, predictions, item-level grades, source code, private records, or credentials are reproduced here.
