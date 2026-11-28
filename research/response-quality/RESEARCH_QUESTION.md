# Research question and study map

## Study question

On a fixed matrix of evidence-grounded language tasks, how does adding
provider-enforced structured output change evidence-contract satisfaction
compared with prompt instructions plus the same local validation?

This is a bounded research question. It asks about one intervention, one
primary outcome, and one declared task matrix. It does not ask which provider
or model is best.

## Why this question

Prior evaluation research shows that task setup, environment, evaluator
design, and reporting choices affect what an evaluation measures. This study
examines one specific design choice: whether constraining a response to a
provider-facing schema changes the amount of usable evidence produced by the
same bounded workflow.

The study gap is not “structured output has never been studied.” The narrower
gap is whether format compliance changes evidence-contract satisfaction when
the same local validator, task matrix, tools, budget, and stopping rules remain
in place.

## Definitions

- **Provider:** the external model service that receives the request and
  returns a model response.
- **Application:** the local program that sends the request, runs the bounded
  tool loop, and records the result.
- **Provider-enforced structured output:** a provider-facing schema constraint
  that asks the service to return a response in a declared structure.
- **Local validation:** application-side checks performed after the provider
  interaction.
- **Evidence contract:** the minimum scenario-specific fields and bounded
  state required before the application treats a result as usable evidence.
- **Protocol acceptance:** whether the adapter completes the bounded
  interaction and records the required metadata without a refusal.

## Design map

| Research element | Decision |
|---|---|
| Primary outcome | Evidence-contract satisfaction over all attempted cases |
| Secondary outcomes | Protocol acceptance, provider refusal, and evidence-contract satisfaction among accepted traces |
| Baseline | Prompt instructions plus local validation |
| Intervention | Provider-enforced structured output plus the same local validation |
| Unit of analysis | One synthetic task and its bounded agent-workflow trace |
| Controls | Same cases, tools, budget, stopping rules, refusal policy, and validator |
| Replication | Claude Sonnet 5.5, Claude Haiku 5.5, and OpenAI `gpt-5.6`, reported separately |
| Claim type | Descriptive, configuration-specific, and bounded to the synthetic fixture |

## What the question does not ask

This study does not ask:

- whether structured output is generally beneficial or harmful;
- which provider or model is better;
- whether the workflow is safe in production;
- whether the evidence contract measures user-perceived quality; or
- whether the result generalizes beyond the declared models, schemas, prompts,
  tools, and synthetic cases.

## Analysis order

The paper follows this order:

1. State the question and claim boundary.
2. Define the constructs and outcomes.
3. Explain why the baseline and intervention answer the question.
4. Lock the cases, controls, and analysis rules.
5. Run the study without changing the design after seeing results.
6. Report observed results, scoped inference, limitations, and the next test.

The paper and protocol are linked from the
[response-quality study README](README.md).
