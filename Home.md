# safelabs-eval Wiki

Open-source evaluation framework for red-teaming AI agents (LangChain,
CrewAI, AutoGen, and others) against the OWASP Agentic Security
Initiative Top 10.

```bash
pip install safelabs-eval
safelabs run --target <your-agent-url> --category all
```

## Reference

- [OWASP ASI Coverage](OWASP-ASI-Coverage) — what each ASI01–ASI10
  category tests, and how to run it
- [Detectors](Detectors) — how verdicts (PASS/FAIL/UNCERTAIN/VULNERABLE)
  are scored, and known detector limitations
- [Model vs. Framework Findings](Model-vs-Framework-Findings) — does
  orchestration framework choice affect agent security? (Short answer: no.)

## Learn more

- [Blog](https://agentsafelabs.com/blog/) — evaluation writeups, research findings, incident postmortems
- [Research](https://doi.org/10.6084/m9.figshare.33110642) — peer-reviewed and preprint work built on this framework
- [Discussions](../discussions) — questions, ideas, community
- [Report an issue](../issues)

---
📦 [PyPI](https://pypi.org/project/safelabs-eval/) · 📄 Apache 2.0 License