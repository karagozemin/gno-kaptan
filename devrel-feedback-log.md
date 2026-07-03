# Gno.land Hands-On Builder Trial — DevRel Feedback Log

**Date:** 2026-07-03
**Environment:** macOS (Tahoe), zsh
**Realm tested:** `gno.land/r/kaptan_web3/counter`
**Local network:** gnodev `dev` chain (RPC `127.0.0.1:26657`, gnoweb `127.0.0.1:8888`)

> This is a real, executed hands-on trial (not a review/checklist). Every claim below
> is backed by an actual command and its captured output.

---

## 1. Toolchain install & verification

Installed via the official installer and added the bin dir to PATH:

```bash
curl -fsSL https://raw.githubusercontent.com/gnolang/gno/master/misc/install.sh | sh
export PATH="$PATH:$HOME/.gno/bin"
```

Binaries present in `~/.gno/bin`: `gno`, `gnokey`, `gnodev`, `gnobro`, `gnoweb`.

Versions:

```
gno version:    chain/gnoland1.1
gnokey version: develop
```

✅ **Result:** All five toolchain binaries installed and resolvable on PATH.

---

## 2. Realm source & local unit test

Realm (`counter.gno`) uses the current Gno API with the `realm` receiver type:

```go
package counter

import "strconv"

var counter int

func Increment(_ realm) int {
	counter++
	return counter
}

func Render(_ string) string {
	return strconv.Itoa(counter)
}
```

Module file (`gnomod.toml`):

```toml
module = "gno.land/r/kaptan_web3/counter"
gno = "0.9"
```

Ran the unit tests:

```bash
gno test . -v
```

Output:

```
=== RUN   TestIncrement
--- PASS: TestIncrement (0.00s)
--- GAS:  156374
=== RUN   TestRender
--- PASS: TestRender (0.00s)
--- GAS:  168675
ok      . 	0.49s
```

✅ **Result:** 2/2 tests PASS, with per-test gas measurement reported.

---

## 3. Local chain with gnodev + gnoweb render

Started the local dev node:

```bash
gnodev .
```

Relevant startup log:

```
Node    ┃ I packages paths=[gno.land/r/kaptan_web3/counter]
GnoWeb  ┃ I gnoweb started lisn=http://127.0.0.1:8888
        ┃ I node is ready took=1.98s
```

RPC status confirms the network and block production:

```bash
curl -s http://127.0.0.1:26657/status | jq '.result.node_info.network, .result.sync_info.latest_block_height'
# "dev"
# "2"
```

gnoweb served the realm page at `http://localhost:8888/r/kaptan_web3/counter`
(HTML title `gno.land - /r/kaptan_web3/counter`, gnoconnect RPC meta = `tcp://127.0.0.1:26657`).

✅ **Result:** Local node up, realm auto-loaded, gnoweb rendering the realm.

---

## 4. Key setup (a real friction point — see notes)

gnodev auto-created an unfunded-looking `_default` key **and printed its mnemonic** in the
startup log. To sign transactions from `gnokey`, I imported that same mnemonic so the
address matches gnodev's pre-funded account:

```bash
gnokey add mytest --recover --insecure-password-stdin
# stdin order that actually worked: <mnemonic>\n<passphrase>\n<passphrase-repeat>\n
```

Resulting address matched gnodev's default account exactly:

```
mytest (local) - addr: g1jg8mtutu9khhfwc4nxmuhcpftf0pajdhfvsqf5
```

---

## 5. Transaction → state change (end-to-end)

Read the value **before** any tx:

```bash
gnokey query vm/qeval --data 'gno.land/r/kaptan_web3/counter.Render("")' -remote 127.0.0.1:26657
# data: ("0" string)
```

First `Increment` call:

```bash
gnokey maketx call \
  -pkgpath "gno.land/r/kaptan_web3/counter" -func "Increment" \
  -gas-fee 1000000ugnot -gas-wanted 20000000 -broadcast \
  -chainid dev -remote 127.0.0.1:26657 -insecure-password-stdin mytest
```

Output:

```
(1 int)
OK!
GAS WANTED: 20000000
GAS USED:   238908
HEIGHT:     3
STORAGE DELTA:  5 bytes
STORAGE FEE:    500ugnot
TOTAL TX COST:  1000500ugnot
TX HASH:    Io7GhLTCQ361gq+AwbY+J3dO6e/Bv9T5UBx3ZA8IoPc=
```

Second `Increment` call:

```
(2 int)
OK!
HEIGHT:     5
TX HASH:    9xOxUDle7EuyN1zpK8qKcLNSRBg/QYQzr1kloC2yiog=
```

Read the value **after** the txs (both via RPC and via gnoweb HTML):

```bash
gnokey query vm/qeval --data 'gno.land/r/kaptan_web3/counter.Render("")' -remote 127.0.0.1:26657
# data: ("2" string)

curl -s http://localhost:8888/r/kaptan_web3/counter   # realm-view body renders: 2
```

✅ **Result:** Full loop verified — state moved `0 → 1 → 2`, confirmed by real TX hashes,
gas/storage accounting, RPC `qeval`, AND the gnoweb-rendered page. This is genuinely
end-to-end tested, not prepared.

---

## Evidence / References (docs cross-checked)

- Official Installation docs — confirms `gno`, `gnokey`, `gnodev`, `gnobro`, `gnoweb`
  binaries and the install.sh flow. (docs.gno.land/builders/install)
- Official Quick Start — local counter realm flow → `gnodev .` → staging deploy.
  (docs.gno.land/builders/quickstart)
- Local development with gnodev — local node, gnoweb render, pre-funded local account.
  (docs.gno.land/builders/local-dev-with-gnodev)
- Gno networks — Betanet (current), Staging, Test11 + RPC references.
  (docs.gno.land/resources/gnoland-networks)

---

## DevRel friction notes & onboarding suggestions

1. **`gnokey add` stdin prompt order is non-obvious.** With `--recover --insecure-password-stdin`
   the actual input order is `mnemonic → passphrase → passphrase-repeat`. My first attempts
   failed with `invalid bip39 mnemonic` / `EOF` because I guessed the wrong order. A one-line
   doc example showing the exact stdin sequence for scripted/CI use would save time.

2. **Passwordless keys break signing.** A key added without a passphrase later failed to sign
   with `unrecognized KDF type:`. Not obvious that an empty passphrase leaves the key in a state
   that can't sign a broadcast tx. Docs could warn: for tx signing always set a passphrase.

3. **`gnokey delete` needs `-yes -force` for non-interactive use.** The interactive confirm
   prompt errors with `inappropriate ioctl for device` when piped. Worth documenting the
   non-interactive flags next to the delete command.

4. **gnodev prints a default key + mnemonic but the gnokey/gnodev keybase link isn't spelled out.**
   Newcomers may not realize they must import gnodev's printed mnemonic into gnokey (matching
   address `g1jg8m…`) to send funded local txs. A short "sign a local tx" snippet in the gnodev
   page would close this gap.

5. **Positive:** `gno test` reporting per-test gas, and gnodev bundling a live gnoweb at :8888
   with a pre-funded local account, make the local loop genuinely fast once keys are sorted.

---

## Status upgrade for the tracker (Week 1)

> Completed a hands-on local builder trial: installed/verified the Gno toolchain, ran the
> counter realm unit tests (2/2 pass), launched a local `dev` chain with gnodev, rendered the
> realm through local gnoweb, signed and broadcast two `Increment` transactions with gnokey,
> and verified the on-chain state change `0 → 1 → 2` via both RPC `qeval` and the gnoweb page.
> Captured command outputs, real TX hashes, and documented five concrete onboarding friction
> points with suggested doc fixes.
