# cca-actor-confusion-repro

A disposable test repository for a security reproduction filed with Anthropic
through HackerOne (report #3892526), by `duxe_1`.

It exists to demonstrate one thing: on a `pull_request` / `ready_for_review`
event, `anthropics/claude-code-action` evaluates its write-permission gate
against the account that triggered the event, while the request it executes
comes from the pull request's author — a different account.

The workflow in `.github/workflows/` is Anthropic's own published example
(`examples/pr-review-comprehensive.yml`), unchanged.

`ANTHROPIC_API_KEY` is a placeholder. Runs fail at the model step by design: the
evidence is written to the log before any model call, so no model runs and no API
credit is consumed.

Nothing here targets any third party. No real credential is present.
