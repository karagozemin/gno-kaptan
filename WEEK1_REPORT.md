# Gno.land Builder Trial — Week 1 Report

**Date:** 2026-07-03
**Environment:** macOS (Tahoe), zsh — single machine
**Realm:** `gno.land/r/kaptan_web3/counter`
**Local network:** gnodev `dev` chain (RPC `127.0.0.1:26657`, gnoweb `127.0.0.1:8888`)

This is a summary of one hands-on, end-to-end local builder trial of the Gno
toolchain. Every claim below is backed by a captured command output; the raw
evidence is under [`evidence/week1/`](evidence/week1/).

---

## What was done

1. Installed the Gno toolchain via the official `install.sh` and verified all five
   binaries (`gno`, `gnokey`, `gnodev`, `gnobro`, `gnoweb`) resolve on PATH.
2. Wrote a minimal `counter` realm and its unit tests; **2/2 tests passed**, with
   per-test gas reported by `gno test`.
3. Started a local `dev` chain with `gnodev`; the realm auto-loaded and rendered
   through the bundled gnoweb at `:8888`.
4. Signed and broadcast two `Increment` transactions with `gnokey`.
5. Verified the on-chain state change `0 → 1 → 2` via RPC `qeval` **and** the
   gnoweb-rendered page.

## Results at a glance

| Item | Result |
| --- | --- |
| Toolchain binaries | 5/5 installed and resolvable on PATH |
| `gno` version | `chain/gnoland1.1` |
| `gnokey` version | `develop` |
| Unit tests | 2/2 PASS (`TestIncrement`, `TestRender`) |
| Local chain | gnodev `dev` up, block height reached ≥ 5 |
| Transactions | 2× `Increment` broadcast, both `OK!` |
| State proof | counter `0 → 1 → 2` (RPC `qeval` + gnoweb) |

## Transaction evidence (real hashes)

| Step | Return | Height | TX hash |
| --- | --- | --- | --- |
| `Increment` #1 | `(1 int)` | 3 | `Io7GhLTCQ361gq+AwbY+J3dO6e/Bv9T5UBx3ZA8IoPc=` |
| `Increment` #2 | `(2 int)` | 5 | `9xOxUDle7EuyN1zpK8qKcLNSRBg/QYQzr1kloC2yiog=` |

Full gas/storage accounting is in [`evidence/week1/tx-evidence.md`](evidence/week1/tx-evidence.md).

## Friction encountered (this environment)

These are observations from **this single trial**, not confirmed general defects.
Full detail (observed friction → exact error → workaround → suggestion) is in
[`docs/docs-friction.md`](docs/docs-friction.md).

1. **`gnokey add --recover --insecure-password-stdin` stdin order was non-obvious.**
   In this trial the working order was `mnemonic → passphrase → passphrase-repeat`;
   earlier attempts errored with `invalid bip39 mnemonic` / `EOF`.
2. **A key created without a passphrase failed to sign here** with
   `unrecognized KDF type:`. Setting a passphrase resolved it in this trial.
3. **`gnokey delete` piped non-interactively errored** with
   `inappropriate ioctl for device`; adding `-yes -force` worked.
4. **The gnodev ↔ gnokey key relationship was not obvious.** gnodev prints a default
   account; importing it into gnokey (matching address `g1jg8m…`) was needed to send
   funded local transactions.

## What worked well

- `gno test` reporting per-test gas is a nice, immediate feedback signal.
- gnodev bundling a live gnoweb at `:8888` with a pre-funded local account makes the
  local edit → test → render loop fast once keys are set up.

## Tracker status (Week 1)

Completed a hands-on local builder trial: installed/verified the toolchain, ran the
counter realm unit tests (2/2 pass), launched a local `dev` chain with gnodev,
rendered the realm through local gnoweb, signed and broadcast two `Increment`
transactions with gnokey, and verified the on-chain state change `0 → 1 → 2` via both
RPC `qeval` and the gnoweb page. Captured command outputs, real TX hashes, and four
concrete onboarding friction points with suggested doc fixes.
