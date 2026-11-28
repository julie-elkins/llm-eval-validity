# Response-quality measurement under provider output constraints

This study tests whether provider-enforced structured output improves the
reliability of a bounded LLM-backed agent workflow.

The question is narrower than "which model is better?" It asks whether adding a
provider-facing JSON Schema changes two observable properties of the same
synthetic workflow:

1. whether the model produces a trace the adapter can accept; and
2. whether an accepted trace satisfies the local evidence contract.

An evidence contract is the minimum metadata the harness requires before it
will treat a result as usable evidence: a valid classification, the required
identifier, and the bounded operation and cost fields needed for the scenario.
Provider-valid structure is not allowed to override that local contract.

## Current status

**Six conditions frozen.** The study contains six 30-case conditions across
Claude Sonnet 5.5, Claude Haiku 5.5, and OpenAI `gpt-5.6`, using the same
synthetic case matrix, bounded tool loop, cost ceiling, and local validator:

- Sonnet Condition A: prompt plus local validation.
- Sonnet Condition B: provider-enforced structured output plus local validation.
- Haiku Condition A: prompt plus local validation.
- Haiku Condition B: provider-enforced structured output plus local validation.
- OpenAI Condition A: prompt plus local validation.
- OpenAI Condition B: provider-enforced structured output plus local validation.

The OpenAI comparison is complete as a separate pair of arms and remains
separate from the Claude results.

The results are metadata-only. Prompts, model responses, tool arguments, and
credentials are not part of the public artifact.

## Result at a glance

### Sonnet 5.5

| measure | Condition A | Condition B | change |
|---|---:|---:|---:|
| attempted cases | 30 | 30 | -- |
| accepted traces | 28 (93.3%) | 22 (73.3%) | -20.0 pp |
| provider refusals | 2 (6.7%) | 8 (26.7%) | +20.0 pp |
| accepted traces satisfying the evidence contract | 15/28 (53.6%) | 12/22 (54.5%) | +0.9 pp |
| all attempted cases satisfying the evidence contract | 15/30 (50.0%) | 12/30 (40.0%) | -10.0 pp |

The result does **not** establish that structured output is generally worse.
It establishes that this provider/schema configuration did not improve the
measured evidence contract and produced more protocol refusals in this pilot.
The same direction appeared in the Haiku replication, but the magnitude was
larger; the result is still limited to these two model configurations.

### Haiku 5.5 replication

| measure | Condition A | Condition B | change |
|---|---:|---:|---:|
| attempted cases | 30 | 30 | -- |
| accepted traces | 18 (60.0%) | 9 (30.0%) | -30.0 pp |
| provider refusals | 12 (40.0%) | 21 (70.0%) | +30.0 pp |
| accepted traces satisfying the evidence contract | 9/18 (50.0%) | 3/9 (33.3%) | -16.7 pp |
| all attempted cases satisfying the evidence contract | 9/30 (30.0%) | 3/30 (10.0%) | -20.0 pp |

### OpenAI baseline

| measure | OpenAI baseline |
|---|---:|
| attempted cases | 30 |
| accepted traces | 26 (86.7%) |
| provider refusals | 4 (13.3%) |
| accepted traces satisfying the evidence contract | 15/26 (57.7%) |
| all attempted cases satisfying the evidence contract | 15/30 (50.0%) |

The OpenAI arm is a frozen cross-provider baseline, not a provider ranking.

## Statistical reporting

The frozen aggregate counts now have descriptive 95% Wilson score intervals in
[`STATISTICAL_SUMMARY.md`](STATISTICAL_SUMMARY.md). A Wilson score interval is a
bounded uncertainty range for a proportion; it does not turn this fixed
synthetic pilot into a population estimate.

The conditions share scenario and replicate identifiers, so a paired comparison
would be preferable to treating the arms as unrelated samples. The public
artifact does not contain the private case-level outcomes needed to compute that
comparison. The required input and analysis boundary are documented in
[`PAIRED_ANALYSIS_SPEC.md`](PAIRED_ANALYSIS_SPEC.md); no pairings are inferred
from aggregate totals.
Its structured-output comparison is reported below.

| measure | OpenAI baseline | OpenAI structured output | change |
|---|---:|---:|---:|
| accepted traces | 26 (86.7%) | 27 (90.0%) | +3.3 pp |
| provider refusals | 4 (13.3%) | 3 (10.0%) | -3.3 pp |
| accepted traces satisfying the evidence contract | 15/26 (57.7%) | 14/27 (51.9%) | -5.8 pp |
| all attempted cases satisfying the evidence contract | 15/30 (50.0%) | 14/30 (46.7%) | -3.3 pp |

The OpenAI structured-output arm slightly improved protocol acceptance but
reduced evidence-contract satisfaction. This is a configuration-specific
result, not a provider ranking.

## Independent reviewer calibration status

The first independent reference-review round is complete. Three reviewers
reviewed the ten synthetic version-1 cases. The round did not validate the
version-1 rubric: reviewers could apply the top-level classification field
consistently, but the generic bounded-workflow field and the scope of required
identifiers were not sufficiently clear.

That finding led to a separately versioned version-2 rubric. Version 2
separates required evidence, agent decision, broader workflow objective,
case-required identifiers, applicable controls, and safe handling behavior.
The version-2 calibration round remains open while additional independent
feedback is collected. The public repository does not publish reviewer
identities, completed forms, raw responses, or the private answer key.

One additional v2 review has been returned. The reviewer reported completing it
without AI assistance, and the return-email date is treated as the completion
date. This is self-reported provenance, not independently verified evidence.
The review is not added to an aggregate agreement result until its private
packet record is reconciled and compared with the answer key.

This is calibration evidence—the study of whether people can apply the
measurement consistently—not evidence that the provider conditions are safe,
accurate, or production-ready.

The version-2 review process is governed by a separate
[analysis and adjudication plan](ADJUDICATION_PLAN.md) and a
[private tracker template](REVIEWER_TRACKER_TEMPLATE.md). The tracker is a
blank public template only; completed reviewer records remain local. A v2 form
is not counted in an aggregate result until its packet version, form
completeness, and provenance record pass the private intake gate.

The repository also includes a local-only packet generator and an
aggregate-safe intake analyzer. They make the next review step reproducible
without publishing packet contents, reviewer identities, completed forms, or
the answer key. The v2 human-reference result remains **not established** until
eligible forms are privately reconciled and analyzed.

### Phase 5 language-grounded calibration

Phase 5 adds a separate human calibration of the language-grounded response
rubric. Two eligible human reviewers independently judged the same 30-case
synthetic packet, producing 60 response-level judgments. Both reviewers
reported no AI assistance. This result is separate from the version-2
calibration round above; artifacts from other packet versions and an
AI-generated diagnostic form were not pooled.

| field | exact agreement |
|---|---:|
| Decision | 60/60 (100.0%) |
| Evidence | 51/60 (85.0%) |
| Handling | 60/60 (100.0%) |

After applying the pre-specified clarification rules, the aggregate evidence
labels were 51 supported, 3 partially supported, and 6 not applicable. The
nine evidence disagreements were attributable to empty-evidence labeling,
unsupported upper-bound wording, and approval-versus-deployment paraphrasing.

This is calibration evidence for a synthetic rubric. It does not establish
production safety, model superiority, general rubric validity, or user-facing
quality.

## Documents

- [Research question and study map](RESEARCH_QUESTION.md)
- [Protocol and planned replication](PROTOCOL.md)
- [Frozen results and analysis](RESULTS.md)
- [Response-quality paper draft](paper.md)
- [Research log](RESEARCH_LOG.md)
- [Reporting checklist](RESEARCH_CHECKLIST.md)
- [Related work and positioning](RELATED_WORK.md)
- [Independent reference review protocol](INDEPENDENT_REFERENCE_REVIEW.md)
- [Version-2 review analysis and adjudication plan](ADJUDICATION_PLAN.md)
- [Human-grounded judge calibration study](CALIBRATION_STUDY.md)
- [Private reviewer tracker template](REVIEWER_TRACKER_TEMPLATE.md)
- [Volunteer reviewer brief](REVIEWER_BRIEF.md)
- [Phase 5 language-grounded protocol](PHASE5_LANGUAGE_GROUNDED_PROTOCOL.md)
- [Phase 5 metadata-only task manifest](PHASE5_TASK_MANIFEST.json)

## Executable companion and future-work boundary

The public
[Agent Assurance Harness](https://github.com/julie-elkins/agent-assurance-harness)
is the executable companion for related evidence-contract, evaluator-layer,
negative-control, and bounded efficiency patterns. It does not generate or
replace the frozen provider results reported here.

The next broader research direction could examine self-improvement loops:
generator diversity, task-curriculum validity, verifier correctness,
meta-verification (checking whether an evaluator's finding is itself correct),
reward-hacking controls, and resource-normalized quality. Those are future
measurement surfaces, not additional claims about this study.

## Relationship to the reauthorization paper

This is a separate study from
[From Evaluation to Reauthorization](../agent-reauthorization/README.md).
The reauthorization paper asks whether evidence survives a workflow revision.
This study asks whether a provider output constraint changes trace acceptance and
evidence satisfaction. Keeping them separate prevents a reader from attributing
the live-provider result to the offline governance protocol.

## What this pilot can and cannot establish

It can establish the observed differences between the six frozen conditions on
the fixed 30-case matrix, including the refusal and evidence-contract counts.

It cannot establish general model quality, production safety, causal superiority
of structured output, user-facing response quality, positive alignment, human
flourishing, real-user autonomy, or performance across other providers,
schemas, prompts, tools, or model versions. A wider scenario matrix and an
independent quality reference are required before making those claims.

The related-work review also identifies a future alignment-focused extension:
evaluate uncertainty and clarification, preservation of human decision
authority, value conflict, pluralism, and correction as separate constructs.
Those dimensions are not retrofitted into the frozen provider comparison,
because doing so would change the study's research question after data
collection.

The independent-review work is a separate calibration layer. It can clarify
whether the rubric is consistently applied; it cannot repair the limitations of
the frozen provider experiment or turn synthetic evidence into production
validation.

## Reproduction boundary

The live-provider adapter and raw responses remain local to
`agent-reliability-lab`. This public repository records compact metadata-only
results so the research record can be reviewed without publishing prompts,
responses, tool arguments, or API credentials.
