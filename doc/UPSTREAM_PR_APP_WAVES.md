# Upstream PR: LedgerHQ/app-waves

This document helps you open a **pull request** against **[LedgerHQ/app-waves](https://github.com/LedgerHQ/app-waves)** (Waves device app in Ledger’s org).

## Relation to PR #17

- **[PR #17 — “Version 2.0.1”](https://github.com/LedgerHQ/app-waves/pull/17)** targets the **legacy** codebase (`vba2000`, older protocol / devices). It is **not** the same tree as this repository (modern SDK, spec 2.4, firmware 2.1.0).
- Do **not** try to “update” PR #17 by pushing this repo into that branch unless Ledger explicitly asks. The normal path is a **new PR** into `develop` (or the branch Ledger specifies today) with a clear **supersedes / replaces** note.

## What you do locally (once `git` is initialized and remote is set)

1. Create a **fork** of `LedgerHQ/app-waves` under your org (or use an existing fork).
2. Add remotes, push **this** project’s `master` (or release branch) to a branch on the fork, e.g. `modern-sdk-2.1.0`.
3. Open **New pull request**: base = `LedgerHQ/app-waves` → `develop` (confirm default branch on the upstream repo), compare = your fork’s branch.
4. Paste the **title** and **description** below (adjust links and issue numbers after you have a public URL).

## Suggested PR title (English)

```
WAVES Ledger app: Modern SDK, APDU spec 2.4, firmware 2.1.0
```

## Suggested PR description (copy-paste)

```markdown
### Summary

This PR proposes the **modern WAVES Ledger application** (ledger-secure-sdk, NBGL), replacing the legacy app line described in older community PRs.

- **Firmware version:** 2.1.0 (`Makefile` / `GET_VERSION`)
- **APDU protocol:** specification **revision 2.4** — see `APP_SPECIFICATION.md` (`SIGN_TX_STREAM`, `GET_PUBLIC_KEY` with chain id, `GET_APP_CONFIGURATION`, …)
- **Devices:** Nano X, Nano S+, Stax, Flex, Apex P (`ledger_app.toml`)
- **Signing:** streaming **SecureHash** = `Keccak256(Blake2b256(tx bytes))`, Ed25519 (SLIP-0010), blind-sign review on device

### Relation to previous work

- Legacy app and older PRs (e.g. community **2.0.1** line) used a **different** APDU layout and stack. This PR is a **full replacement** of the on-device implementation, not a small bump on the old tree.
- If Ledger prefers to **close** outdated open PRs in favor of this work, please link them here (e.g. #17).

### Documentation

- Protocol: `APP_SPECIFICATION.md`
- Tests: `doc/RUN_TESTS.md`, Ragger under `tests/standalone/`
- Security / audit handoff: `doc/EXTERNAL_AUDIT.md`, `doc/SECURITY_REVIEW_NOTES.md`, `doc/AUDIT_MODULE_MAP.md`
- Ledger checklist: `doc/LEDGER_SUBMISSION.md`, `doc/LEDGER_GUIDELINES_COMPLIANCE.md`

### Testing

- CI (fork): `guidelines_enforcer`, `build_and_functional_tests`, `unit_tests`, etc.
- Local / Docker: `ledger-app-dev-tools`, `make`, `pytest tests/standalone/ --device <nanosp|…>` per `doc/RUN_TESTS.md`

### Checklist

- [ ] Icons and metadata meet [Ledger design requirements](https://developers.ledger.com/docs/embedded-app/design-requirements/)
- [ ] `CHANGELOG.md` updated for this release
- [ ] Green CI on the submitted commit
```

## After opening the PR

- Watch for **Ledger reviewer** comments (often `@tdejoigny-ledger` or current maintainers on that repo).
- Be ready to attach **release tag** (e.g. `v2.1.0`) and binaries if their process requires it.

## Repository URL placeholder

Replace with your public fork URL once pushed:

`https://github.com/<your-org>/app-waves` or `https://github.com/<your-org>/LedgerWaves`

## Fork and replace-tree workflow (step-by-step)

See [FORK_AND_PR.md](FORK_AND_PR.md): fork `LedgerHQ/app-waves`, branch from `develop`, replace files with this repo, push, open PR to `develop`.
