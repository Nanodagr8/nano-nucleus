# Integration roadmap

Each process earns its own acceptance receipt; a configured file or listed tool is not proof of runtime enforcement.

| Process | Candidate tools and primary references | Acceptance evidence |
|---|---|---|
| Access and eligibility | [OpenAI deployment safety documentation](https://deploymentsafety.openai.com/gpt-ada), [Voyager interest form](https://openai.com/form/voyager/) | Actual authorized account, model identifier, permitted billing and usage; interest form does not grant access. |
| Sandbox and authorization | [Codex hooks](https://developers.openai.com/codex/hooks.md), [Claude Code hooks](https://code.claude.com/docs/en/hooks) | Host-specific supported enforcement, harmless denial tests, independent verification; never rely on hooks alone. |
| Workload inventory and routing | Versioned fixtures, Python standard library and matched baseline evaluations | De-identified authorized task set, paired outcomes, cost and uncertainty, reproducible replay. |
| Skills and tool provenance | [Agent Skills specification](https://github.com/agentskills/agentskills), [MCP reference servers](https://github.com/modelcontextprotocol/servers) | Immutable revision, license, permission review, integrity evidence and rollback. |
| Safeguards and review | [NIST AI RMF Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) | Harmless denial and escalation fixtures, measured coverage, independent reviewer. |
| Observability and incidents | [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/quick-start/), [OpenTelemetry beginner course](https://github.com/open-telemetry/opentelemetry-for-beginners) | Synthetic incident reconstructed without re-invoking actions, redaction, event reconciliation. |
| Acceptance and rollout | Scoped pilot, bounded budgets, rollback drills | Explicit authorization, reliable rollback, measurable thresholds and stop conditions. |
| Evidence publication | [Sigstore overview](https://docs.sigstore.dev/about/overview/) | Reviewed public artifact, input/output digests, signer identity and clearly stated limitations. Signatures do not certify quality or correctness. |

## Next milestones

1. Complete an independent, offline source and dependency audit.
2. Correct obsolete package recommendations; verify integrity and permissions before any install.
3. Prepare a conservative zero-spend default and synthetic acceptance fixtures.
4. Confirm redistribution rights before publishing implementation source.
5. Verify real deployment eligibility and host-specific controls before a live pilot.

External references are guidance, not certification of this project. No account, service, or proprietary model access is created merely by linking to its documentation.
