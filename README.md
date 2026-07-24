# Theodor Engøy

I build verifiable security tooling for human-reviewed agentic workflows.

## Evil Sift

Evil Sift is a public, MIT-licensed prototype for evidence-locked security triage. An agent may orchestrate the investigation, while a deterministic layer checks cited evidence IDs and consequential response stays outside automation pending explicit human review.

- **Evidence-integrity core** — deterministic Python/MCP workbench with incident, benign, and hostile-input controls. [Repository](https://github.com/TheodorNEngoy/evil-sift-workbench) · [1:46 demo](https://www.youtube.com/watch?v=5z3JEZb1wKI)
- **Human-review workflow** — UiPath Maestro BPMN handoff that routes findings to an explicit analyst-review task. [Repository](https://github.com/TheodorNEngoy/evil-sift-maestro-security-triage) · [50-second demo](https://youtu.be/Z9wkBvbNvcQ)

**Current boundary:** hackathon-scale prototype using synthetic data; no production deployment, user study, measured usability claim, or autonomous remediation.
