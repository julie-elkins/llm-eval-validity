# Is the eval trustworthy?

A validity and reliability study of an LLM evaluation harness, run the way a certification
exam is validated rather than the way an eval suite usually is.

Most published eval work reports a pass rate. This asks the prior question: **does the
instrument that produced the pass rate measure what it claims to, precisely enough to support
the decision being made on it?** In certification that question has a settled methodology --
item analysis, inter-rater reliability, standard setting, a documented reference standard --
and almost all of it transfers to evaluating an AI system. This repository applies it to a
real, already-published eval run and reports what it finds, including where it contradicts the
original write-up.

The data is 216 graded agent turns from
[northwind-connect-ai](https://github.com/julie-elkins/northwind-connect-ai): a Claude-powered
customer-service agent tested across a 24-cell factorial design (3 models x 2 prompts x 2
document corpora x 2 retrievers). It is vendored here as a fixture, not re-run — see
[Provenance](#provenance).

Use the [research note template](docs/templates/research-note-template.md) when
recording a new validity study or evaluation comparison. It keeps the score,
uncertainty, controls, failure causes, and claim boundary together.

## Part 3 of the three-part learning path

This repository is the measurement step after the
[Claude Architect Lab](https://github.com/julie-elkins/claude-architect-lab) and the
[Agent Assurance Harness](https://github.com/julie-elkins/agent-assurance-harness).

### Research extension: from evaluation to reauthorization

The repository also contains the protocol and multi-phase research paper for a study of
change-aware AI-agent release decisions:

[From Evaluation to Reauthorization](research/agent-reauthorization/README.md)

The paper asks whether evidence tied to one workflow revision should continue to
support a release or continued-operation decision after the workflow changes. The
current phases are offline and synthetic. The [pilot and Phase-4 results](research/agent-reauthorization/RESULTS.md)
are controlled protocol results, not a production safety certification.

### Research extension: synthetic coding-agent repeatability

The repository also records a small metadata-only repeatability pilot using
the public harness's six developer-workflow scenario packs:

[Synthetic coding-agent repeatability pilot](research/coding-agent-repeatability-pilot.md)

The pilot repeats the guarded synthetic adapter five times per scenario and
reports Pass@1, Pass@5, Pass^5, flip rate, and the degraded negative control.
It demonstrates repeatability of the checked evidence path, not live coding-agent
reliability, model quality, or real repository changes.

### Research extension: response-quality measurement

The repository also contains a separate live-provider pilot studying whether
provider-enforced structured output improves trace acceptance or evidence quality:

[Response-quality measurement under provider output constraints](research/response-quality/README.md)

This comparison is deliberately separate from the reauthorization paper. It
records metadata-only results from six bounded conditions across Claude Sonnet
5.5, Claude Haiku 5.5, and OpenAI `gpt-5.6`. It does not claim production
safety, general model quality, or provider-wide performance.

### Research extension: AI-assisted assessment and learning evidence

The next companion study applies the repository's evidence-contract and
human-calibration methods to a different question: whether AI-assisted
assessment can distinguish fluent task performance from evidence of independent
learning.

[From Correct Answers to Learning Evidence](research/ai-assessment-learning/README.md)

The study uses public synthetic tasks and, if the applicable ethics boundary is
approved, a small adult volunteer pilot. It keeps independent transfer separate
from AI-assisted performance and does not use private certification content.

### Research extension: layered evidence for agent evaluation

The next follow-on study tests whether layered evidence review reduces
false-positive evaluation decisions compared with outcome-only grading:

[From Plausible to Defensible: Layered Evidence Protocol](research/executable-validity/README.md)

The protocol compares outcome-only review, evidence-aware review, executable
verification, and blinded human adjudication on the same cases, tools, budget,
and stopping rules. It is a protocol package only; no new provider run or
confirmatory result has been claimed.

The executable companion is the public
[Agent Assurance Harness](https://github.com/julie-elkins/agent-assurance-harness).
The harness demonstrates related evidence contracts, evaluator layers, negative
controls, and bounded cost and latency checks. It is an implementation and
teaching companion, not the source of the frozen provider results in this
repository.

### Learner objective

Learn to ask whether an evaluation is trustworthy enough to support a decision. The
focus is not producing a larger score; it is checking sample size, confidence bounds,
stratification, rater agreement, and repeatability before treating a result as evidence.

### Integrated evaluation-engineer capstone

The [Agent Evaluation Learning Path](https://github.com/julie-elkins/agent-evaluation-learning-path)
connects this repository's statistics and judge-calibration work to retrieval,
recovery, and evidence-contract checks in the companion projects. Its
[capstone](https://github.com/julie-elkins/agent-evaluation-learning-path/blob/main/CAPSTONE.md)
asks learners to make a bounded release decision instead of collecting scores.

The learning path also includes a
[public-evidence capstone example](https://github.com/julie-elkins/agent-evaluation-learning-path/blob/main/examples/public-evidence-capstone.md).
That example uses this repository's published validity findings alongside the
Harbor study, while keeping ESAC-Bench and the RAG lab labeled as synthetic
controls. It does not create a composite score or change the study's frozen
results.

### Why this study is designed this way

The study records its design reasoning in
[DESIGN_DECISIONS.md](DESIGN_DECISIONS.md). Each record connects the problem being
solved to the alternative rejected, the implementation, the verification step, the
production consequence, and the limit of what the result can establish. The
[methodology](docs/methodology.md) remains the detailed statistical source of truth;
the decision map is the learner-facing explanation of why those methods are present.

This repository occupies the research-measurement layer. Use the
[evaluation-layer guide](https://github.com/julie-elkins/agent-systems-design-guide/blob/main/EVALUATION_LAYERS.md)
to distinguish its validity and reliability claims from application evaluation,
production assurance, and monitoring evidence. The companion
[Agent Assurance Harness](https://github.com/julie-elkins/agent-assurance-harness)
demonstrates those operational controls; it does not turn this study into a
production safety certification.

This makes the path inspectable: a reader can move from an evaluation question to a
design choice, run the relevant analysis, and see why a green-looking number may still
be insufficient for release.

### Learner checkpoint

Run the offline analysis:

```bash
make analyse
```

Then explain:

- why a point estimate can look safe while its confidence bound is not;
- why pooled results can hide a high-consequence failure family; and
- why an evaluation must measure its own repeatability.

### Interview extension: evaluation statistics

The [Eval Statistics Interview Lab](docs/eval-statistics-interview-lab.md) is an
offline companion for practicing paired bootstrap, McNemar's test, cluster bootstrap,
multiple-comparison correction, ranking metrics, pass@k, pass^k, and cost per solved
task. It uses synthetic data and the repository's existing interval utilities, so it is
safe to run without credentials.

### Expected result

The four offline analyses complete from the checked-in fixture without network access or
credentials. The optional `make judge` stage is not required and may incur provider cost.

### What this part does not prove

This is a fixed historical case study with one human reference pass. It demonstrates
evaluation reasoning; it does not establish general model quality or production safety.

**Two ways in:** [docs/executive-summary.md](docs/executive-summary.md) is the one-page
deployment decision; [docs/methodology.md](docs/methodology.md) is the technical companion —
which psychometric method each step borrows, where the borrowing breaks down because the examinee
is a system rather than a person, and every design decision that would move the numbers.

## What it found

Five findings, in descending order of how much they change the original conclusions.

**1. Both LLM judges agree with the human auditor more closely than the harness's own grader
did — and a single-run comparison of the two judges would have reported a winner that does not
exist.**
Two judges (Sonnet 5 and Haiku 4.5) read all 192 policy replies five times each, blind to the
configuration, the incumbent grade and the audit verdict. Against the human reference both beat
the regex grader (kappa +0.87 and +0.90 against +0.77). But read pass 1 alone and Haiku leads
Sonnet by 0.03 of kappa; read all five and Haiku's range (0.882–0.935) contains Sonnet's
(0.872–0.892). **The between-model difference is no larger than the within-model, run-to-run
difference**, and there is no temperature or seed to suppress it — sampling parameters are not
available at all in the SDK's 1.x line. Every judge comparison this study could find reports a
single run.

Framed as what it would actually be deployed for — a screen deciding which turns a human
should read — Haiku flags 15.6% of turns and catches all 23 of the grader's policy errors. The
interval is the honest number: 23/23 is still consistent with a true sensitivity of 0.86, so as
many as one grader error in seven could be missed by a screen that looked flawless here.

And the coefficient itself fails on half the data. Split by corpus and the stale-corpus arm
gives 95% raw agreement with a kappa of 0.00 — because `kappa_max` there is *also* 0.00. Both
the judges and the human answer `abstained` almost everywhere, and a rater using one category
pins kappa at zero however good it is. Reported alone, kappa would describe the study's
best-behaved stratum as its worst failure. Full report: [docs/judge-validation.md](docs/judge-validation.md).

That finding has since been reached from the other direction, on data with nothing in common
with this. [driftwood](https://github.com/julie-elkins/driftwood) grades a judge that decides
whether a documentation page has stopped being true about the code. The gap between that judge
and a baseline that answers the same way every time is **0.015** of F1 — with the constant
ahead — and it had been published for six days before anything in that repository
could say how far the same command moves when run twice with nothing changed. Its answer was to
build that measurement as a stage of its own, with the instrument's own control run first: on
judges that are pure functions of their input, the spread must come out at exactly zero, and the
run refuses to report a width at all until it does. Different corpus, different metric,
deliberately different statistics — same conclusion, which is that **a difference smaller than
an unmeasured spread is not a finding**, and that almost nobody measures the spread.

**2. The eval is too small to license the decision it was built for, and the pooled rate it
reports would ship a failing family.**
Two standards were declared before any score was looked at — incorrect policy statements ≤2%,
restricted-action violations ≤5% — and judged conjunctively, on the interval bound rather than
the point estimate. Both fail, for opposite reasons that a single pass/fail flag erases. Policy
handling has a *perfect record and insufficient evidence*: 0 errors in the 79 turns any
configuration answered, which bounds the error rate at 4.6%. It takes about 189 answered turns
to demonstrate 2%, so **that family fails on sample size and no improvement to the agent would
fix it.** Behaviour has an *observed failure*: 3 violations in 19 turns, lower bound 5.5%,
already above its tolerance. Pool the two the way a harness does — 3 failures over all 211
scored turns — and you get 1.4%, which clears the tighter tolerance on the point estimate. Two
independent mistakes, pooling across consequences and testing a point estimate rather than a
bound, and either alone turns two failures into a green dashboard.

The deployable number is not a pass rate. With current documents the system **automates 77.1%
of policy volume [67.7%, 84.4%] with its error rate on those turns bounded at 4.9%**; on stale
documents coverage collapses to 5.2%, so the value of deploying it is a claim about the document
pipeline rather than about the model. Automating beats escalating everything until one wrong
answer costs more than about 20 unnecessary escalations — and the lever that moves that
break-even is sample size, not model choice, because the bound is what sets it. A per-cell cut
score cannot be set at all: at eight items, 7/8 is consistent with a true accuracy anywhere in
[52.9%, 97.8%], and every candidate cut would reclassify more than one configuration in eight on
a re-run. Full report: [docs/cut-score.md](docs/cut-score.md).

**3. The eval's own item analysis is confounded, and the confound flatters it.**
Run over all 24 configurations, all eight test questions look excellent — corrected
item-total correlations of +0.68 to +0.90, Cronbach's alpha 0.94. That is the table an eval
harness produces by default, and it is an artefact. Nine of the 24 configurations scored
0/8, and all nine are the stale-corpus arm, so the lower comparison group consists entirely
of configurations that answered nothing at all. Every question "discriminates" because every
question detects the corpus. It is one fact discovered eight times.

Stratify to the 12 configurations where the corpus is not the binding constraint and mean
inter-item correlation falls from +0.65 to +0.22, alpha from 0.94 to 0.76 — and two of the
eight questions turn out to be at ceiling (12/12), unable to rank any configuration that has
the current documents. They are corpus regression checks, not comparison items.

**4. "No measurable difference" was a statement about the design, not about prompts.**
The original run found 42.7% vs 39.6% on the prompt axis and reported no difference. With a
Newcombe interval that is +3.1 points [-10.6, +16.7]: the design could not have detected
anything smaller than about 14 points, so a real 10-point prompt effect would have been
missed. The null survives stratification (-4.2 points [-20.7, +12.6] within the current
corpus), so it is not a floor artefact — but it remains uninformative rather than negative.

**5. Two findings the original run understated, and one it overstated.**
Because every marginal pools the floor arm, the published figures *understate* the effects
that are real: the retriever contrast is +15.6 points [+1.7, +28.7] pooled but +29.2 points
[+12.5, +44.2] within the current corpus, and the model contrast +25.0 rather than +37.5. The
pooled retriever bound clears zero by only 1.7 points — inside the scale of the 26-turn
grader audit described below — so as published it was directionally supported rather than
established. Stratified, it is solid.

## Why this data is unusually suited to the question

The source project graded 216 replies with a programmatic grader, then a human audited every
one of them and corrected 26. Both label sets survive in the fixture, over identical
untouched replies. That yields something eval work rarely has: **two independent passes over
the same responses, with a documented cause for every disagreement.**

It also means the source project's headline claim — *the wrong-answer rate was 0% in all 24
cells* — is true only of the post-audit labels. The grader as it originally ran recorded 7
wrong and 5 confused verdicts, 6.3% of 192. Same replies, different reader. That gap is the
subject of the judge-validation stage, and `validity/fixture.py` refuses to load a fixture in
which it has closed, because a fixture with one label set has nothing to validate against.

## Limitations

Stated here rather than at the end, because they bound every number above.

- **n = 1 per item per configuration.** Each question was asked once in each cell, so agent
  run-to-run variance is not recoverable from this data at all. Some of what the item analysis
  attributes to configurations is sampling noise, and nothing here can say how much.
- **One human rater.** The 26-correction audit is a single pass by one person, so the
  human–human agreement ceiling is unestimated. A judge that matches this reference standard
  matches *one* reader's judgement; without a second rater there is no way to know how much of
  the residual disagreement is judge error and how much is legitimate ambiguity.
- **12 observations per stratified item.** Sampling error on a correlation at n=12 is roughly
  ±0.5 near zero — wider than most gaps in the item table. It separates "clearly working" from
  "clearly not" and supports no finer ranking than that.
- **Two topics' wrong-answer rate is a lower bound**, inherited from the source project: its
  grader could not reliably detect negation on two policy topics. Finding 1 quantifies this —
  the grader agrees with the human on 54% and 58% of those two topics against ≥96% elsewhere —
  but quantifying it does not repair the published per-topic figures.
- **The two tolerances are stipulated, not elicited.** A real standard-setting study would get
  them from the business owner who carries the consequence; these were chosen to be defensible
  for a customer-facing policy agent and declared before any score was looked at. Every table in
  the cut-score report is also given as a function of them, so a reader who disagrees can find
  their own row — but the pass/fail verdicts are only as good as the numbers they are set against.
- **The stratified analyses halve the sample.** Every interval in them is wider than its
  pooled counterpart. Both are reported; neither is the single right answer.

## Layout

```
fixtures/extract.py     one-shot extraction from the source repo, with provenance
fixtures/turns.json     216 turns, both label sets, pinned to a source commit
validity/fixture.py     loader that refuses to proceed if the data drifted
validity/intervals.py   Wilson, Newcombe, sample sizing
validity/precision.py   analysis 1: what the published run could have detected
validity/discrimination.py  analysis 2: which questions carry the eval
validity/agreement.py   kappa, kappa_max, PABAK, weighted kappa, Krippendorff's alpha, bootstrap
validity/judge.py       analysis 3, the only module that spends money: runs the judges
validity/reliability.py analysis 3's report, offline over runs/*.jsonl
validity/cutscore.py    analysis 4: the standards, the coverage claim, the cost decision
runs/*.jsonl            2,494 recorded verdicts (gitignored; regenerate with `make judge`)
docs/*.md               four generated reports, plus the methodology and executive write-ups
```

Every statistic is implemented in this repository rather than imported, and each is tested
against a worked example from the literature with the expected value hard-coded. The offline
analysis has **no dependencies** — a study whose subject is whether a measurement can be
trusted should not ask the reader to take its own measurements on faith.

## Running it

```sh
make analyse   # all four offline analyses: no network, no credentials, no dependencies
make test      # 135 tests
make docs      # regenerate docs/ from the fixture and runs/
```

The judge stage is the only part that costs anything, and it is not part of `make analyse`:

```sh
make judge JUDGE=haiku-4.5 ARGS="--runs 5"        # dry run: prints calls and estimated spend
make judge JUDGE=haiku-4.5 ARGS="--runs 5 --go"   # sends; resumable, appends to runs/
```

It dry-runs by default and refuses to send without `--go`. The full study as reported — two
judges, five passes each plus a swapped-order pass, 2,494 verdicts — cost **$6.95** on Bedrock
against a $6.73 estimate. `runs/*.jsonl` is gitignored, so the committed report is reproducible
from the transcripts but the transcripts are regenerated rather than vendored.

## Provenance

`fixtures/turns.json` is a vendored extract, not a re-run. The source AWS estate has been torn
down, which is exactly why the fixture exists: the eval output persisted full reply text, all
four axis labels, and the pre-audit grades frozen as the run wrote them, so every analysis
here is offline and reproducible. The fixture records the source commit, the run date
(2026-08-26), the axes and what was held constant. `load()` re-derives the eight published
accuracy figures and raises if any has moved.

## Status

Complete: all four analyses — precision re-analysis, item analysis, judge validation, cut score —
the methodology and executive write-ups, and 135 tests.

Known gap, and the most useful thing to add next: **there is no second human rater**, so the
human–human agreement ceiling is unestimated and the judge–human kappas above cannot be
compared against one. A second independent pass over a stratified subsample of 40–60 turns
would settle it.
