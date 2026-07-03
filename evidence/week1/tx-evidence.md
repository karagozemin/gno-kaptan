# Evidence — Transaction & State Proof (Week 1)

Real, captured proof of the on-chain state change `0 → 1 → 2` for the realm
`gno.land/r/kaptan_web3/counter` on a local gnodev `dev` chain
(RPC `127.0.0.1:26657`). All values below are copied verbatim from command output.

## State timeline

| Point in time | How read | Observed value |
| --- | --- | --- |
| Before any tx | RPC `qeval` `Render("")` | `0` |
| After Increment #1 | tx return value | `1` |
| After Increment #2 | tx return value | `2` |
| After both txs | RPC `qeval` `Render("")` | `2` |
| After both txs | gnoweb page body | `2` |

## Transaction #1 — `Increment`

Command:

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

| Field | Value |
| --- | --- |
| Return | `(1 int)` |
| Status | `OK!` |
| Gas wanted | 20000000 |
| Gas used | 238908 |
| Height | 3 |
| Storage delta | 5 bytes |
| Storage fee | 500ugnot |
| Total tx cost | 1000500ugnot |
| TX hash | `Io7GhLTCQ361gq+AwbY+J3dO6e/Bv9T5UBx3ZA8IoPc=` |

## Transaction #2 — `Increment`

Output:

```
(2 int)
OK!
HEIGHT:     5
TX HASH:    9xOxUDle7EuyN1zpK8qKcLNSRBg/QYQzr1kloC2yiog=
```

| Field | Value |
| --- | --- |
| Return | `(2 int)` |
| Status | `OK!` |
| Height | 5 |
| TX hash | `9xOxUDle7EuyN1zpK8qKcLNSRBg/QYQzr1kloC2yiog=` |

## Post-transaction reads

RPC:

```bash
gnokey query vm/qeval --data 'gno.land/r/kaptan_web3/counter.Render("")' -remote 127.0.0.1:26657
# data: ("2" string)
```

gnoweb:

```bash
curl -s http://localhost:8888/r/kaptan_web3/counter   # realm-view body renders: 2
```

## Conclusion

The full loop is verified end-to-end: state moved `0 → 1 → 2`, confirmed by real TX
hashes, gas/storage accounting, RPC `qeval`, and the gnoweb-rendered page. No secret
material is present in this evidence — only public transaction hashes, heights, and a
public account address.
