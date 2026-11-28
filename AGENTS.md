# AGENTS.md

## Scope

These instructions apply to the entire public runner.

## Recovery

Read `PROJECT_STATE.json`, the exact branch HEAD, recent workflow runs, and open pull requests before changing code. Inspect any commits after the recorded verified code SHA.

## Public disclosure boundary

- Never commit private transaction rows, VINs, credentials, research extracts, or Google Sheets contents.
- Campaign inputs are ephemeral. Only aggregate files explicitly named in the workflow may become artifacts.
- Keep the campaign manual, restricted to `main`, OIDC-authenticated, and protected by its existing data-quality gates.
- Do not claim validated returns or purchase recommendations when acceptance remains blocked.
- Do not add paid services or recurring costs.

## Verification

Run `python -m unittest discover -s tests -v` and `python -m compileall -q campaign` for code changes. Use pull-request or manual tests; avoid duplicate branch-push executions. Do not run the campaign merely to validate documentation or recovery metadata.
