![AgentFacts](https://raw.githubusercontent.com/agentfacts/.github/main/github-cover.png)

### Trust and verify AI agents

As AI agents become autonomous actors in the world, we need a way to know who they are, what they can do, and who stands behind them. Without verifiable identity, agents operate in a trust vacuum — unable to prove their provenance, capabilities, or compliance.

AgentFacts is the open identity layer for AI agents. We create signed, tamper-evident profiles that capture everything about an agent: its identity, base model, tools, policy constraints, and publisher. These profiles are cryptographically signed with Ed25519 and anchored in transparency logs, so anyone can verify an agent's claims without trusting a central authority.

Our protocol works with any framework — LangChain, CrewAI, LlamaIndex, AutoGen, and more. Policy constraints like GDPR and HIPAA compliance are bound directly to agent manifests. Runtimes can verify signatures before execution, making trust the default.

We believe agent identity should be open, portable, and verifiable by anyone. That's why everything we build is open source.

---

#### Repositories

[📜 agentfacts-spec](https://github.com/agentfacts/agentfacts-spec) — Canonical specification for identity cards and verification

[🐍 agentfacts-py](https://github.com/agentfacts/agentfacts-py) — Python SDK for signing and verifying agents

---

[Website](https://agentfacts.ai) • [Documentation](https://agentfacts.ai/docs) • [Twitter](https://x.com/agentfactsai)
