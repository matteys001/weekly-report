# Fallback execution architecture (design — not yet deployed)

Primary: Claude Code scheduled task (Mondays IST) -> writes report + DB to this repo -> sends email via Gmail connector.

Fallback (provider-neutral), to implement:
1. GitHub Actions workflow `weekly-fallback.yml`, cron `30 2 * * 1` (08:00 IST Monday, i.e. after the primary window).
2. Step 1 checks whether `reports/<today>-*.md` exists on the default branch. If it does, the primary run succeeded and the workflow exits.
3. If it is missing, the workflow records the failure reason in `data/run-log.md` and runs a provider-neutral research script. The script calls any OpenAI-compatible endpoint (OpenRouter, Bedrock, Together, or a self-hosted vLLM), selected by the `LLM_BASE_URL`/`LLM_MODEL` secrets, and a search API (`SEARCH_API_KEY`).
4. It generates the report using the same section template and commits it.
5. It emails both recipients through SMTP or SendGrid (secrets `SMTP_*`). The run counts as delivered only when the provider returns a 2xx response or message ID.
6. Secrets live only in GitHub Actions encrypted secrets and are never echoed to logs.

Detection: there is no Claude licence API, so failure is detected by a missing report (failure-based detection).
