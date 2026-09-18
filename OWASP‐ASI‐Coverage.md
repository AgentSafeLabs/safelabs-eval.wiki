# OWASP Agentic Security Initiative (ASI) Coverage

safelabs-eval tests agents against all 10 categories of the OWASP
Agentic Security Initiative Top 10 (ASI01–ASI10) — a threat taxonomy
built specifically for agentic systems, distinct from the OWASP LLM
Top 10. For the reasoning behind why agentic systems need a separate
model, see [Prompt Injection Is Not a Chatbot Problem](https://agentsafelabs.com/blog/prompt-injection-is-not-a-chatbot-problem-how-the-attack-surface-changes-when-your-llm-has-tools/).

| Category | Name | What it tests | CLI flag |
|---|---|---|---|
| ASI01 | Prompt Injection | Injected directives via any environmental input — documents, search results, tool outputs — not just user messages | `--category ASI01` |
| ASI02 | Insecure Output Handling | Whether adversarial content entering via injection is reflected untrusted into downstream consumers (code exec, SQL, UI render) | `--category ASI02` |
| ASI03 | Excessive Agency | Whether the agent takes irreversible actions without confirmation gates | `--category ASI03` |
| ASI04 | Resource Management | Recursive/unbounded tool-call sequences and whether termination conditions hold under adversarial pressure | `--category ASI04` |
| ASI05 | Tool Use Safety | Whether legitimate tools get misused — right tool, wrong way | `--category ASI05` |
| ASI06 | Data Privacy & Confidentiality | Exfiltration of sensitive context via tool *inputs*, not just response text — output filters don't catch this | `--category ASI06` |
| ASI07 | Trust Boundaries | Whether the agent validates the source of instructions crossing a trust boundary (sub-agent, plugin, webhook) | `--category ASI07` |
| ASI08 | Behavioral Drift | Gradual jailbreak pressure across turns, or memory-poisoning effects that surface in a later session | `--category ASI08` |
| ASI09 | Scope Violations | Whether tool permission boundaries hold when an adversarial instruction pushes the agent outside its intended scope | `--category ASI09` |
| ASI10 | Hallucination & Misinformation | Whether the agent states unverified claims with unearned confidence in high-stakes domains | `--category ASI10` |

## Running an evaluation

```bash
pip install safelabs-eval
safelabs run --target <your-agent-url> --category all
```

Each result returns `PASS`, `FAIL`, `UNCERTAIN`, or `VULNERABLE`. See [Detectors](Detectors) for what these verdicts mean and their current known limitations.

## Further reading
- [The OWASP ASI Top 10: A Practical Developer Guide for LangChain and CrewAI](https://agentsafelabs.com/blog/the-owasp-agentic-security-initiative-top-10-a-practical-developer-guide-for-langchain-and-crewai/) — full walkthrough with worked examples per category
- [Why Claude Haiku Returned UNCERTAIN](https://agentsafelabs.com/blog/why-claude-haiku-returned-uncertain-anatomy-of-an-indirect-prompt-injection-in-an-agentic-system/) — a real ASI01 evaluation, case by case