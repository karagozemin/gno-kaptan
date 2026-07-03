# Documentation Friction — Week 1

Each item below is structured the same way:

- **Observed friction** — what slowed onboarding.
- **Exact error encountered** — the literal message seen in this trial.
- **Workaround used in this trial** — what got things moving on this machine.
- **Suggested documentation improvement** — a concrete doc change.

> Scope note: these are observations from a **single environment** (macOS Tahoe, zsh).
> They describe what happened in this trial. They are not confirmed as universal
> toolchain behavior, and the wording is deliberately trial-specific.

---

## 1. `gnokey add --recover` stdin order was non-obvious

- **Observed friction:** When recovering a key non-interactively with
  `gnokey add <name> --recover --insecure-password-stdin`, the order in which the
  mnemonic and passphrase must be piped to stdin was not obvious from the flags alone.
- **Exact error encountered:** `invalid bip39 mnemonic` and, on another attempt, `EOF`.
- **Workaround used in this trial:** Piping the values in the order
  `mnemonic → passphrase → passphrase-repeat` succeeded on this machine.
- **Suggested documentation improvement:** Add a one-line example next to the
  `--recover --insecure-password-stdin` flags showing the expected stdin sequence for
  scripted/CI use.

## 2. A passphrase-less key did not sign in this trial

- **Observed friction:** A key that was created without setting a passphrase could not
  later sign a broadcast transaction in this environment.
- **Exact error encountered:** `unrecognized KDF type:`
- **Workaround used in this trial:** Re-creating the key with a passphrase set allowed
  signing to proceed here.
- **Suggested documentation improvement:** Note in the gnokey docs that, in at least
  some configurations, a key intended for signing should have a passphrase set, and
  document what the `unrecognized KDF type:` error indicates. (This trial cannot
  confirm whether the behavior is universal — the doc note can be phrased as a caution.)

## 3. `gnokey delete` piped non-interactively errored

- **Observed friction:** Running `gnokey delete` in a piped/non-interactive context hit
  the interactive confirmation prompt and failed.
- **Exact error encountered:** `inappropriate ioctl for device`
- **Workaround used in this trial:** Adding `-yes -force` made the delete run
  non-interactively.
- **Suggested documentation improvement:** Document the non-interactive flags
  (`-yes -force`) alongside the `gnokey delete` command for scripting.

## 4. The gnodev ↔ gnokey key relationship was not spelled out

- **Observed friction:** gnodev prints a default account at startup, but the connection
  to gnokey (that you can import that account so gnokey signs with the pre-funded local
  address) was not obvious to a newcomer.
- **Exact error encountered:** No single error message — this surfaced as transactions
  failing to be signed by a funded account until the gnodev default account (address
  `g1jg8m…`) was available in gnokey.
- **Workaround used in this trial:** Imported the gnodev default account into gnokey so
  the signing address matched the pre-funded local account.
- **Suggested documentation improvement:** Add a short "sign a local tx against gnodev"
  snippet to the local-development page that shows how the gnodev default account maps to
  a gnokey key, so newcomers know what to import and why.

---

## What worked well (no friction)

- `gno test` reporting per-test gas gave immediate, useful feedback.
- gnodev bundling a live gnoweb at `:8888` with a pre-funded local account made the
  local edit → test → render loop fast once keys were set up.
