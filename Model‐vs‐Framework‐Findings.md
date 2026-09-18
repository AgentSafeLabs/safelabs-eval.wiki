# Does Orchestration Framework Choice Affect Agent Security?

Short answer: barely. Full methodology and results tables are in the
paper — this page summarizes the practical takeaway.

## The finding

Across a controlled, payload-verified evaluation (6 models spanning
Anthropic/OpenAI/Google, 6 execution conditions, 5 attack families,
7,020 trials), variance in security outcomes decomposed roughly as:

- **Attack family: ~28.67%** of outcome variance
- **Model: ~4.23%**
- **Framework: ~0.06%** — statistically indistinguishable from random
  assignment (permutation test p = 0.70)

**Which orchestration framework you use (LangChain, CrewAI, AutoGen,
etc.) has almost no measurable effect on security outcomes once the
same payload is verified to actually reach the model unmodified.**
What matters is which model you're using and what kind of attack
you're testing against.

## Why "verified" matters

An earlier comparative study found a large refusal-rate gap between
frameworks holding the model constant. Before trusting that kind of
result, we diffed the actual payload reaching the model, byte for
byte, per framework — and caught a real bug: one framework's
agent-construction code wasn't using the shared system prompt at all,
producing a prompt roughly 3x longer than every other condition. That
confound alone shifted measured PASS rate by 5 points. Framework
comparisons that don't verify payload identity first should be treated
skeptically.

## Practical takeaway

If you're budgeting red-teaming time across a multi-framework product:
**don't spend it re-testing the same model across every orchestration
framework expecting framework-specific holes.** Spend it on model
selection and attack-surface coverage — that's where the variance
actually lives.

This is a bounded claim (6 conditions, 5 attack families, one
evaluation design) — not a claim that framework never matters, only
that it didn't in what we tested.

## Full methodology
Cross-Framework Portability of Agentic AI Security: A Controlled,
Payload-Verified Evaluation — DOI: [10.6084/m9.figshare.33110642](https://doi.org/10.6084/m9.figshare.33110642)

Blog writeup: [Framework Doesn't Matter (Much). Model Does.](https://agentsafelabs.com/blog/framework-doesnt-matter-much-model-does/)