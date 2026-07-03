# Evidence — Terminal Log (Week 1)

Raw command outputs captured during the trial on macOS (Tahoe), zsh, single machine.
No secrets are included; the only account identifier shown is a public address.

---

## Install & PATH

```bash
curl -fsSL https://raw.githubusercontent.com/gnolang/gno/master/misc/install.sh | sh
export PATH="$PATH:$HOME/.gno/bin"
```

Binaries present in `~/.gno/bin`:

```
gno  gnokey  gnodev  gnobro  gnoweb
```

Versions:

```
gno version:    chain/gnoland1.1
gnokey version: develop
```

---

## Unit tests

```bash
gno test . -v
```

```
=== RUN   TestIncrement
--- PASS: TestIncrement (0.00s)
--- GAS:  156374
=== RUN   TestRender
--- PASS: TestRender (0.00s)
--- GAS:  168675
ok      . 	0.49s
```

---

## gnodev startup

```bash
gnodev .
```

```
Node    ┃ I packages paths=[gno.land/r/kaptan_web3/counter]
GnoWeb  ┃ I gnoweb started lisn=http://127.0.0.1:8888
        ┃ I node is ready took=1.98s
```

---

## RPC status

```bash
curl -s http://127.0.0.1:26657/status | jq '.result.node_info.network, .result.sync_info.latest_block_height'
```

```
"dev"
"2"
```

---

## Read counter before any tx

```bash
gnokey query vm/qeval --data 'gno.land/r/kaptan_web3/counter.Render("")' -remote 127.0.0.1:26657
```

```
data: ("0" string)
```

---

## Increment #1

```bash
gnokey maketx call \
  -pkgpath "gno.land/r/kaptan_web3/counter" -func "Increment" \
  -gas-fee 1000000ugnot -gas-wanted 20000000 -broadcast \
  -chainid dev -remote 127.0.0.1:26657 -insecure-password-stdin mytest
```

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

---

## Increment #2

```
(2 int)
OK!
HEIGHT:     5
TX HASH:    9xOxUDle7EuyN1zpK8qKcLNSRBg/QYQzr1kloC2yiog=
```

---

## Read counter after txs

```bash
gnokey query vm/qeval --data 'gno.land/r/kaptan_web3/counter.Render("")' -remote 127.0.0.1:26657
```

```
data: ("2" string)
```

gnoweb render:

```bash
curl -s http://localhost:8888/r/kaptan_web3/counter   # realm-view body renders: 2
```

---

## Key setup note (no secret material)

The gnodev default account was imported into gnokey so the signing address matched the
pre-funded local account. The resulting public address was:

```
mytest (local) - addr: g1jg8mtutu9khhfwc4nxmuhcpftf0pajdhfvsqf5
```

> Only the public address is recorded here. No mnemonic, passphrase, or private key is
> stored in this repository.
