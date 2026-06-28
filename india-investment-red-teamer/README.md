# Investment Red-Teamer (Claude Code plugin)

A **transferable** adversarial critic for a multi-agent investment pipeline. It assumes every thesis
an asset agent produces is **flawed** and attacks it as an aggressive **short-seller / counter-trend
strategist** — surfacing hidden assumptions, execution risks, and structural macro headwinds, and
sweeping the web + financial-news aggregators for recent negative sentiment, regulatory change, and
sector downgrades.

It defeats groupthink and confirmation bias by forcing every proposal to survive a real attack before
it advances.

## Pipeline position

```
Asset agent → [ Red-Teamer (attack) ] → Orchestrator (loop) → Risk agent
```

- Runs **after** an asset agent submits a proposal and **before** the Risk agent.
- It is **STATELESS**: a future **orchestrator** runs the max-3-round loop. The orchestrator passes the
  proposal + `round`/`max_rounds` (+ the prior report on round > 1); the agent critiques once and emits a
  **convergence signal** (`verdict`, `unresolved_critical_count`, `proceed_recommendation`).
- Loop stops when `verdict = THESIS_SURVIVES`, or `unresolved_critical_count = 0`, or `round = max_rounds (3)`.
  At round 3 with criticals still standing, the thesis **proceeds to Risk with a warning** — the red-teamer
  attaches a flag, it never vetoes.

## Attack doctrine

Hidden assumptions · execution risk · macro headwinds · negative sentiment/catalysts · regulatory change ·
sector downgrades/broker cuts · valuation & crowding · thesis decay/data quality.

**Honesty guardrails:** every attack is evidence-backed-and-dated (or tagged `hypothesis`), severity-ranked
(no inflated criticals, no Gish-gallop), and the agent honestly returns `THESIS_SURVIVES` when it can't land
a kill — otherwise the loop never converges.

## Sources

- **Free backbone (no login):** WebSearch / WebFetch over news aggregators, regulator/exchange pages
  (SEBI, RBI, NSE/BSE), short-report archives, recent filings. Primary engine.
- **Optional paid:** Trendlyne (downgrades, target-price cuts, estimate revisions, low DVM), ET Prime
  (negative news, management red flags).

## What's inside

| Path | Purpose |
|---|---|
| `agents/india-investment-red-teamer.md` | The red-teamer (attack doctrine, report schema, memory rules). |
| `commands/redteam-onboard.md` | `/redteam-onboard` — first-time setup + pipeline usage notes. |
| `scripts/irt-store-credential.ps1` | **You** run this to store a paid-platform password (DPAPI, interactive). |
| `scripts/irt-login.ps1` | Decrypts in-process, logs in, returns data only. The agent calls this. |
| `scripts/irt_fetch.py` | Playwright login + scrape (Trendlyne / ET Prime). Selectors marked `# VERIFY`. |

## Security model (only relevant if you add paid platforms)

- Passwords are **never** stored in agent memory or pasted into chat — only a non-secret pointer is kept.
- Passwords are encrypted with **Windows DPAPI** (`irt-store-credential.ps1`), scoped to your Windows user +
  machine, under `%USERPROFILE%\.claude\agent-memory\india-investment-red-teamer\secrets\`.
- At login, `irt-login.ps1` decrypts in-process and passes the secret to Python via an **environment variable**
  (not argv), so it never appears in stdout, the process list, or the agent's context. The agent sees only data.

## Use it

- Run `/redteam-onboard` once.
- Then (until the orchestrator exists) invoke it manually: paste an asset agent's structured thesis block and
  say *"Red-team this — round 1 of 3."* It returns a structured red-team report with the convergence signal.

## One-time setup — only if you configure paid platforms (Windows)

```powershell
pip install playwright
python -m playwright install chromium
powershell -File ".\scripts\irt-store-credential.ps1" -Platform trendlyne -Username you@example.com -LoginUrl https://trendlyne.com/login/
```
Then verify the `# VERIFY` login selectors in `scripts/irt_fetch.py` once against the live site.
