# Code Trial — Counter Realm Flow

This documents the realm that was actually built and tested, the passing unit tests,
and the local end-to-end flow. The committed source in
[`../gno-counter-test/`](../gno-counter-test/) matches every snippet below.

## Realm source

`gno-counter-test/counter.gno` — uses the current Gno API with the `realm` receiver
type:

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

## Unit tests

`gno-counter-test/counter_test.gno`:

```go
package counter

import "testing"

func TestIncrement(t *testing.T) {
	counter = 0
	val := Increment(cross)
	if val != 1 {
		t.Fatalf("result from Increment(): %d != 1", val)
	}
	if counter != val {
		t.Fatalf("counter (%d) != val (%d)", counter, val)
	}
}

func TestRender(t *testing.T) {
	counter = 1337
	res := Render("")
	if res != "1337" {
		t.Fatalf("render result %q != %q", res, "1337")
	}
}
```

## Module file

`gno-counter-test/gnomod.toml`:

```toml
module = "gno.land/r/kaptan_web3/counter"
gno = "0.9"
```

## Running the unit tests

```bash
gno test . -v
```

Observed output:

```
=== RUN   TestIncrement
--- PASS: TestIncrement (0.00s)
--- GAS:  156374
=== RUN   TestRender
--- PASS: TestRender (0.00s)
--- GAS:  168675
ok      . 	0.49s
```

**Result:** 2/2 tests PASS, with per-test gas measurement reported.

## Local chain with gnodev + gnoweb render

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

RPC status confirmed the network and block production:

```bash
curl -s http://127.0.0.1:26657/status | jq '.result.node_info.network, .result.sync_info.latest_block_height'
# "dev"
# "2"
```

gnoweb served the realm page at `http://localhost:8888/r/kaptan_web3/counter`
(HTML title `gno.land - /r/kaptan_web3/counter`, gnoconnect RPC meta =
`tcp://127.0.0.1:26657`).

**Result:** Local node up, realm auto-loaded, gnoweb rendering the realm.

## End-to-end state change

The two `Increment` transactions and the `0 → 1 → 2` state proof (return values,
heights, gas/storage accounting, real TX hashes, and both RPC + gnoweb reads) are
recorded in [`../evidence/week1/tx-evidence.md`](../evidence/week1/tx-evidence.md).
