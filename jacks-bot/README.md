# jacks-bot

An autonomous job-hunting agent that runs entirely on **GitHub Actions** — no server, no
database. It:

1. **Finds** remote, US-eligible jobs that match a plain-English profile (`bot/config.yml`).
2. **Messages you on Telegram** with a card for each good match and **Approve / Reject** buttons.
3. On **Approve**, tailors a resume + cover letter and submits the application.

State lives in a single JSON file (`data/state.json`) that the workflows read and commit —
that's the whole "database."

## Layout

```
bot/          workflow code (job sources, filters, matcher, tailor, apply, Telegram, store)
data/         state.json — jobs seen, applications sent, last Telegram update id
applications/ generated application artifacts
resumes/      generated / tailored resumes
tests/        test suite
.github/workflows/  GitHub Actions workflows (added in a later task)
```

## Secrets

**No secrets ever live in this repo.** All credentials are stored in GitHub under
**Settings → Secrets and variables → Actions** and injected as environment variables when the
workflows run. See `.env.example` for the full list of variable names (Telegram, Anthropic,
Adzuna, SMTP). For local testing only, copy `.env.example` to `.env` and fill it in — `.env`
is git-ignored and must never be committed.
