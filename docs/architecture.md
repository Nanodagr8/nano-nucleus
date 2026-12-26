# NANO Nucleus architecture

An independent evaluation and workflow layer, designed to remain distinct from the underlying model and its safety, authorization and usage controls.

## Components

- **Subject adapter:** supported tools and workflow boundaries, with explicit model/effort attestation when the host exposes it.
- **Evaluator:** independent rubric ownership, deterministic validators, blinded grading and paired comparisons.
- **Evidence:** versioned manifests and aggregate reports, explicit unverified fields, distinct public and private views.
- **Resource admission:** deny unapproved spending before invoking any provider, bounded concurrency and retries, graceful checkpoint on interruption.
- **Research interface:** public source references and aggregate reports only; optional contributor consent and moderation before collecting any information.

## Cloud deployment design (not deployed)

The intended AWS architecture uses [Step Functions Standard](https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html) for workflow orchestration, trusted Lambda functions for manifest validation and scoring, and separate private, encrypted and versioned S3 stores for evaluator-held inputs and results. Isolate execution of untrusted programs from any cloud credentials. Apply [least-privilege IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html), idempotency, resource admission, audit records and bounded run limits.

Prototype offline first; no cloud deployment or provider call is implied by this plan. [AWS credits](https://aws.amazon.com/awscredits/) only cover eligible charges. [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) helps monitor usage but does not guarantee a hard zero-cost limit. Verify credit coverage and expiry, permissions, pricing and independent pre-invocation spending controls before creating resources.

Public aggregate exports must omit answer keys, prompts, private projects, identifiers, credentials and raw traces. Every displayed result must distinguish verified observations from goals and unavailable evidence.
