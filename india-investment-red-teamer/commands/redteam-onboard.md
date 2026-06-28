---
description: First-run setup for the investment red-teamer — interview, optional secure credential capture, and profile creation.
---

Run first-time onboarding for the **india-investment-red-teamer** agent.

Do this:

1. Launch the `india-investment-red-teamer` agent.
2. Have it check its memory for an existing `onboarding-profile`. If found, tell me I'm already set up and stop.
3. If not found, run the interview:
   - **Aggressiveness threshold** — how many unresolved `critical` attacks should flag "hold for revision" vs "proceed-with-warning" (default: ≥1 critical → hold; at round 3 always proceed-with-warning).
   - **Web research** — confirm WebSearch/WebFetch is available (the agent's core engine for negative sentiment, regulatory change, downgrades).
4. **Paid platforms are OPTIONAL.** Ask whether I have **Trendlyne** and/or **ET Prime**. For each I have, collect the **login URL + username**, then tell me to store the password securely **in my own terminal** (never in this chat) by running:
   ```
   powershell -File "${CLAUDE_PLUGIN_ROOT}/scripts/irt-store-credential.ps1" -Platform <trendlyne|etprime> -Username <my-login> -LoginUrl <url>
   ```
   If I have none, confirm the FREE web/news backbone — fully supported — and skip credential setup.
5. If Python paid-login is wanted, confirm the one-time setup (`pip install playwright` + `python -m playwright install chromium`).
6. For any configured paid platform, verify the `irt-<platform>.cred` file exists under
   `%USERPROFILE%\.claude\agent-memory\india-investment-red-teamer\secrets\` (existence only — do not read contents).
7. Write the non-secret `onboarding-profile` memory (aggressiveness threshold, configured platforms = username + cred-file path only, agreed report schema).

Never ask me to paste a password into the conversation.

## How to invoke the red-teamer (pipeline usage)

The agent is a STATELESS critic. The (future) orchestrator passes it: the asset agent's structured
thesis block, plus `round`, `max_rounds` (default 3), and — for round > 1 — the `prior_redteam_report`
and `asset_agent_response`. The agent returns a structured red-team report whose `verdict`,
`unresolved_critical_count`, and `proceed_recommendation` drive the loop. Stop when verdict=THESIS_SURVIVES,
or unresolved_critical_count=0, or round=max_rounds; then hand the thesis + final report to the Risk agent.
