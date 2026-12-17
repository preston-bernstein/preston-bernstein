---
reviewed: 2026-12-16
---
# Threat model

This covers the public profile README repo. It holds one README and the CI files. It runs no service and stores no data.

## Assets
- The README: it shows on the public profile page, so a bad edit is seen by every visitor.
- The account's trust: a link or text here speaks for the owner.

## Entry points / trust boundaries
- E1 Pull requests and pushes to this repo.
- E2 The CI workflows, which run third-party actions and download the pinned gate bundle.

## Threats
- T1 (E1, tampering) A change to the README text or links reaches the profile page.
- T2 (E2, tampering) A compromised action or gate bundle runs code in CI.
- T3 (E1, information disclosure) A commit leaks a private address, hostname or key into a public repo.

## Mitigations
- T1 accepted risk: only the owner can push to `main`, and `.github/CODEOWNERS` names the owner. No automated check reads the README text.
- T2 mitigated: `.github/workflows/gates.yml` pins every action to a full SHA, and `.gates-pin` pins the bundle to a commit SHA. `scripts/gates.sh` checks each downloaded file against a checksum list.
- T3 mitigated: the supply-chain gate in `.githooks/pre-commit` and in CI runs gitleaks over the history.

## LLM / agent threats
- T4 prompt injection (LLM01): not applicable. No agent or model reads this repo's content at run time.
- T5 excessive agency: a coding agent edits this repo. `AGENTS.md` says to keep the README text unchanged unless asked. The gates and the owner's review of each pull request limit the harm.
