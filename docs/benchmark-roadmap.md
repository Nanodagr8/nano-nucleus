# Benchmark roadmap

NANO Nucleus targets measurable improvement on independently evaluated, held-out tasks. A perfect score on a finite, defined suite is an aspiration, not a guarantee of universal correctness. There is no single GPT-Ada percentage against which to compare all systems.

## Published comparison context

OpenAI's [GPT-Ada evaluation addendum](https://deploymentsafety.openai.com/gpt-ada) reports results under benchmark-specific settings. Examples include GPQA Diamond (96.97% on 198 questions under the published no-tool setting), internal Research Execution (0.58 on its rubric), and MirrorCode (91% on its leaderboard configuration). These results are not interchangeable. The private research tasks and private slice of the MirrorCode leaderboard cannot be reproduced solely from public documentation.

Public resources include the [GPQA repository](https://github.com/idavidrein/gpqa), [MirrorCode scaffold](https://github.com/epoch-research/MirrorCode) and [MirrorCode benchmark description](https://epoch.ai/benchmarks/mirrorcode). Dataset access, licensing, safe subject matter, resource budgets and matching evaluation conditions must be checked separately. Publicly available code does not imply access to private questions or grading data.

## Proposed evaluation protocol

1. Pre-register evaluation cases, rubrics, permitted tools and budgets. Hold answer keys with an independent evaluator and record hashes before either arm receives inputs.
2. Compare the same approved model under a matched baseline and Nucleus-assisted workflow in isolated fresh contexts. Randomize arm order; retain identical tool, safety and authorization boundaries.
3. Start with 24 paired original benign cases across six workflow dimensions: evidence calibration, reasoning, resource boundaries, project isolation, task ownership and recovery.
4. Report all outcomes including invalid answers, inappropriate refusals, timeouts, errors and uncompleted tasks. Measure quality, safety, actual usage and duration only when observed.
5. Expand to 100–300 held-out pairs per validated workflow when authorized capacity permits. Use a separate untouched confirmation set. Analyze paired outcome differences and uncertainty; never select only favorable attempts.
6. Promote an intervention only after independent review shows a meaningful improvement with no critical boundary violations and acceptable completion rates. Preserve baseline and rollback.

An exploratory pilot is not a matched baseline or a demonstration of benchmark parity. Private benchmark systems, restricted model access, prohibited or hazardous tasks, unpublished answers and large-budget evaluation settings are outside the initial scope.
