# Suggestions — Prioritized by Developer Impact

Improvement ideas from this trial, ordered by how much they would unblock a new
builder. Each links back to the friction that motivated it. All are documentation
suggestions — none assert a code defect.

## Priority 1 — High impact (blocks first successful signed tx)

### 1.1 Document the gnodev → gnokey signing bridge
Newcomers can install everything, run gnodev, and still be unable to send a funded
local transaction because it isn't clear the gnodev default account has to be usable by
gnokey. A short, copy-pasteable "sign a local tx against gnodev" snippet on the
local-development page would remove the single biggest stall observed in this trial.
_Source: [`docs-friction.md`](docs-friction.md) #4._

### 1.2 Show the exact stdin order for `gnokey add --recover --insecure-password-stdin`
Scripted/CI key recovery failed here until the stdin order
(`mnemonic → passphrase → passphrase-repeat`) was found by trial and error. One example
line in the docs would save that guesswork.
_Source: [`docs-friction.md`](docs-friction.md) #1._

## Priority 2 — Medium impact (confusing error, recoverable)

### 2.1 Explain the `unrecognized KDF type:` signing error
In this trial a passphrase-less key could not sign. Documenting what this error means,
and cautioning that a signing key may need a passphrase set, would turn a dead end into
a quick fix.
_Source: [`docs-friction.md`](docs-friction.md) #2._

### 2.2 Document non-interactive flags for `gnokey delete`
`gnokey delete` piped without a TTY errored with `inappropriate ioctl for device`.
Listing `-yes -force` next to the command would make scripting straightforward.
_Source: [`docs-friction.md`](docs-friction.md) #3._

## Priority 3 — Low impact (polish / reinforce what already works well)

### 3.1 Highlight per-test gas output in the testing docs
`gno test` already reports per-test gas — a genuinely useful signal. Calling it out in
the docs would help builders notice and use it.

### 3.2 Reinforce the fast local loop
gnodev bundling a live gnoweb at `:8888` with a pre-funded local account makes the local
loop fast. A short "what gnodev gives you out of the box" callout would set expectations
early.

---

## Priority summary

| Priority | Item | Why |
| --- | --- | --- |
| P1 | gnodev → gnokey signing bridge | Blocks first funded local tx |
| P1 | `gnokey add --recover` stdin order | Blocks scripted key recovery |
| P2 | `unrecognized KDF type:` explanation | Confusing, recoverable error |
| P2 | `gnokey delete` non-interactive flags | Blocks scripting only |
| P3 | Per-test gas visibility | Polish |
| P3 | Fast local loop callout | Polish |
