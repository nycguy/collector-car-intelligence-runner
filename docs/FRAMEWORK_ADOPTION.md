# Engineering Framework Adoption

Date: 2026-11-28

This public runner adopts the framework's portable recovery subset without adding a runtime dependency. The framework is pinned to `628677e3ce941f87cf5380b0f65a264aedc3f129`.

The runner's security boundary is unchanged: campaign dispatch is manual, limited to `main`, authenticated to Google through OIDC, and restricted to aggregate allowlisted artifacts. No private transaction data, VINs, spreadsheet content, credentials, dependencies, or analytical behavior changed.

The test workflow now runs on pull requests or manual dispatch with concurrency cancellation. Removing branch-push execution prevents a branch update and its pull request from consuming two runs.

Last demonstrated evidence:

- Tests and compile: run `45233627091`, success.
- Manual campaign: run `45233701348`, success.
- Verified code baseline: `f6da5b0cb1397546292dc44fed4e10077e66ff3e`.

Automatic skill activation is not claimed. The reliable cross-environment entry point is `AGENTS.md` plus `PROJECT_STATE.json`.
