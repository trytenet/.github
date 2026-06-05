<p align="center">
  <a href="https://www.trytenet.com">
    <img src="https://www.trytenet.com/icon.png" alt="Tenet" width="64" height="64" />
  </a>
</p>

<h1 align="center">Tenet</h1>

<p align="center"><strong>Runtime authority for AI agents.</strong><br/>
A hard cost cap, approval gates, and a tamper-evident audit log for every agent action.</p>

---

Agents fail in expensive ways: a retry loop that spends $340 on inference overnight, a "cleanup" tool call that deletes a production repo, an action nobody can reconstruct afterward. Tenet sits between your agent and the services it calls, so every tool call is evaluated against your policies before it runs — allowed, escalated to a human, or blocked — and recorded in a hash-chained log you can verify.

```bash
pip install tenet-python
```

```python
from tenet import TenetClient

client = TenetClient()  # reads TENET_API_KEY

decision = client.execute(
    service="github",
    tool_name="github.repos.delete",
    arguments={"owner": "acme", "repo": "prod-api"},
)
# -> outcome: "ESCALATE" — held for human approval
```

One line wraps any framework: LangGraph, LangChain, CrewAI, raw SDKs, custom Python. Your downstream API keys live with Tenet, not in your agent.

| | |
|---|---|
| **Get started** | [trytenet.com](https://www.trytenet.com) — free tier, no card |
| **Docs** | [trytenet.com/docs](https://www.trytenet.com/docs) |
| **Python SDK** | [tenet-python](https://github.com/trytenet/tenet-python) · [PyPI](https://pypi.org/project/tenet-python/) |
| **Contact** | team@trytenet.com |
