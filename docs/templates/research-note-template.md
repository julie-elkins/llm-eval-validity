# Research Note Template

Use this template for evaluation studies and validity checks. It keeps the
measurement question separate from the score, so a result cannot be treated as
trustworthy merely because it is numerically clear.

Keep private prompts, credentials, personal data, proprietary traces, and
unpublished certification or evaluation content out of this public repository.
Use bounded metadata or an approved private reference instead.

## Question

What are we trying to learn, and what decision could the evaluation support?

## Hypothesis

What do we expect to observe, and why?

## Baseline

What comparison condition gives us a meaningful reference point?

Examples: the current evaluator, a simpler evaluator, outcome-only grading,
human adjudication, or a deliberately degraded negative control.

## Method

Record the task or case set, model and agent versions, evaluator, sample size,
attempt budget, environment, procedure, analysis rule, and stopping rule.

Separate the outcome being measured from the evidence needed to trust that
outcome. Record the denominator, exclusions, missingness rule, and uncertainty
calculation.

## Controls

Use controls that can expose false passes, false fails, evaluator bias,
environment effects, or benchmark familiarity. Consider positive and negative
controls, held-out cases, common-agent comparisons, independent review, and
evidence-completeness checks.

## Result

What happened?

Report the score with its denominator, sample size, uncertainty, and relevant
attempt, cost, or latency budget. Keep task success, evaluator agreement,
evidence completeness, and infrastructure status separate.

## Failure Cases

What failed, behaved unexpectedly, or remained ambiguous?

Identify whether the problem came from the task, model, agent, evaluator,
harness, environment, infrastructure, data, or human review. State whether the
failure was recoverable and whether it changed the final decision.

## What This Result Does Not Establish

What claims would be unsupported?

For example, a score on one public case set may not establish general
capability, causal improvement, production reliability, safety, or
generalization to unseen cases.

## Next Experiment

What is the smallest follow-up test that addresses the most important
uncertainty?

## Review checklist

- [ ] The measurement question is tied to a decision.
- [ ] The baseline and denominator are explicit.
- [ ] Controls test the most important false-pass and false-fail risks.
- [ ] Task, evaluator, infrastructure, and evidence failures are separated.
- [ ] Uncertainty and exclusions are visible.
- [ ] The claim boundary is written before the result is reused.
