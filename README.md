# GNO-KAPTAN

Evidence-backed developer-relations (DevRel) trial of the
[gno.land](https://gno.land) builder onboarding flow.

## Purpose

This repository documents a **single, real, executed** local builder trial of
the Gno toolchain. It is not a review or a checklist. Every result recorded here
comes from an actual command run on one machine, with the command output captured
as evidence (unit tests, a live local chain, real transactions with hashes, and a
verified on-chain state change).

The goal is to give the Gno.land team concrete, reproducible onboarding feedback:
what worked, exactly where friction occurred, and what a newcomer had to do to get
unblocked.

## Tested environment

| Item | Value (as observed in this trial) |
| --- | --- |
| OS | macOS (Tahoe) |
| Shell | zsh |
| Install method | official `install.sh` |
| `gno` version | `chain/gnoland1.1` |
| `gnokey` version | `develop` |
| Realm | `gno.land/r/kaptan_web3/counter` |
| Local network | gnodev `dev` chain, RPC `127.0.0.1:26657`, gnoweb `127.0.0.1:8888` |

## Scope

**In scope (this trial covers):**

- Installing and verifying the Gno toolchain (`gno`, `gnokey`, `gnodev`, `gnobro`, `gnoweb`).
- Building and unit-testing a minimal `counter` realm (2/2 tests passing).
- Running a local `dev` chain with gnodev and rendering the realm through gnoweb.
- Signing and broadcasting two `Increment` transactions with gnokey.
- Verifying the on-chain state change `0 → 1 → 2` via RPC `qeval` and the gnoweb page.

**Out of scope:**

- Testnet/mainnet deployment, tokenomics, or network roadmap.
- Cross-platform testing (only the environment above was exercised).
- Performance benchmarking beyond the gas/storage figures reported by the tools.

Observations tied to this one environment are labelled as such throughout, and are
**not** presented as universal behavior of the toolchain.

## Repository structure

```
GNO-KAPTAN/
├── README.md                 # You are here
├── WEEK1_REPORT.md           # Concise Week 1 summary for the Gno.land team
├── gno-counter-test/         # The realm actually built & tested
│   ├── counter.gno
│   ├── counter_test.gno
│   └── gnomod.toml
├── docs/
│   ├── technical-setup.md    # Verified toolchain install & environment
│   ├── code-trial.md         # Realm code, unit tests, and the on-chain flow
│   ├── docs-friction.md      # Friction: observed / error / workaround / suggestion
│   └── suggestions.md        # Doc improvement ideas prioritized by impact
└── evidence/
    └── week1/
        ├── terminal-log.md   # Raw command outputs
        ├── tx-evidence.md    # Transaction hashes & state proof
        └── references.md     # Official docs cross-checked
```

## How to reproduce

```bash
curl -fsSL https://raw.githubusercontent.com/gnolang/gno/master/misc/install.sh | sh
export PATH="$PATH:$HOME/.gno/bin"

cd gno-counter-test
gno test . -v          # run unit tests
gnodev .               # start local chain + gnoweb on :8888
```

## Links

- [`WEEK1_REPORT.md`](WEEK1_REPORT.md) — the shareable Week 1 summary.
- [`docs/technical-setup.md`](docs/technical-setup.md) — verified toolchain findings.
- [`docs/code-trial.md`](docs/code-trial.md) — the realm and the end-to-end flow.
- [`docs/docs-friction.md`](docs/docs-friction.md) — friction points and workarounds.
- [`docs/suggestions.md`](docs/suggestions.md) — prioritized documentation suggestions.
- [`evidence/week1/`](evidence/week1/) — raw terminal output, TX evidence, references.
