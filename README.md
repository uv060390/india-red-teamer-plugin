# utkarsh-red-teamer — Claude Code plugin marketplace

A single-plugin marketplace hosting **`india-investment-red-teamer`**: a transferable adversarial critic
that assumes every asset-agent investment thesis is flawed and attacks it as an aggressive short-seller /
counter-trend strategist (hidden assumptions, execution risk, macro headwinds, negative sentiment,
regulatory change, downgrades). It is a **stateless** critic for an orchestrated **max-3-round** loop —
runs after an asset agent and before the Risk agent. Free web/news backbone + optional DPAPI-secured
Trendlyne / ET Prime logins. Emits a structured red-team report with a convergence signal.

## Install (recipient)

```text
/plugin marketplace add <github-user>/india-red-teamer-plugin
/plugin install india-investment-red-teamer@utkarsh-red-teamer
```

Then run `/redteam-onboard` once. Paid-platform setup is optional — the agent works on free web/news
sources immediately.

## Repo layout

```
india-red-teamer-plugin/
├── .claude-plugin/
│   └── marketplace.json
└── india-investment-red-teamer/
    ├── .claude-plugin/plugin.json
    ├── agents/india-investment-red-teamer.md
    ├── commands/redteam-onboard.md
    └── scripts/{irt-store-credential.ps1, irt-login.ps1, irt_fetch.py, requirements.txt}
```

See `india-investment-red-teamer/README.md` for the attack doctrine, pipeline position, loop protocol, and security model.
