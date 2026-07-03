# Git Diff Summary — Week 1 Cleanup

Summary of what this cleanup commit changes.

## Removed

- `devrel-feedback-log.md` — a single unstructured scratch log. Its real content
  (test results, TX hashes, errors) was preserved and reorganized into the structured
  files below. Nothing factual was dropped.

## Added — top level

- `README.md` — purpose, tested environment, exact scope, links to report + evidence.
- `WEEK1_REPORT.md` — concise, shareable summary for the Gno.land team.
- `GIT_DIFF_SUMMARY.md` — this file.

## Added — `docs/`

- `docs/technical-setup.md` — verified install/toolchain findings only.
- `docs/code-trial.md` — counter realm flow and the 2/2 passing unit tests.
- `docs/docs-friction.md` — friction split into observed / exact error / workaround /
  suggested doc fix, each scoped as a single-machine observation.
- `docs/suggestions.md` — doc fixes prioritized by developer impact.

## Added — `evidence/week1/`

- `evidence/week1/terminal-log.md` — raw command outputs.
- `evidence/week1/tx-evidence.md` — the real `0 → 1 → 2` state proof: heights,
  gas/storage accounting, and both TX hashes.
- `evidence/week1/references.md` — clickable official source links.

## Unchanged

- `gno-counter-test/counter.gno`, `counter_test.gno`, `gnomod.toml` — the tested source
  was left intact; the docs were verified to match it verbatim.

## Editorial changes (no facts weakened)

- Strong universal claims (e.g. "must import", "passwordless keys break signing") were
  rewritten as **trial-specific observations** on macOS Tahoe / zsh, since the evidence
  is from one machine and does not prove general toolchain behavior.
- Real test results and exact TX hashes were preserved verbatim as evidence.
- No successful claims were re-run or invented.

## Secret scan

- Repository scanned for mnemonics, private keys, passphrases, API keys, and tokens.
- Result: no secret material committed. Only public data (transaction hashes, block
  heights, and a public account address) appears in the evidence.
