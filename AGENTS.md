<!-- last-reviewed: 2026-12-16 -->
# Agent guide: preston-bernstein

This repo is a public GitHub profile README. It has no source code.

## Commands

- The gates: `bash scripts/gates.sh run core shell gha writing layout logging agent-safety supply-chain`. CI runs the same list. The first run downloads the bundle pinned in `.gates-pin`.
- Set up once per clone: `git config core.hooksPath .githooks`. Never commit with `--no-verify`.

## Rules

- `README.md` is the public profile. Change its text only when Preston asks.
- Put no hostname, IP address, vault path or key in this repo. It is public.
- Pin every `uses:` to a full commit SHA with the version in a trailing comment. Set `persist-credentials: false` on every checkout.
- Never edit a limit or a gate to make a run pass. Fix the code or the docs.
- Do not add a LICENSE file or turn on the repo-governance gate. Preston has not chosen a public license yet.
