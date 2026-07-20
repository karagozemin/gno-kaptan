# GnoLens Product & Developer Experience Review

**Date:** 2026-07-20  
**Target:** [gnolens.ruangnode.com](https://gnolens.ruangnode.com)  
**Perspective:** A Gno developer using the explorer during daily build, debug, and investigation work

## Scope and method

This is a complementary product and developer-experience review, not a general bug hunt. The site was exercised with Playwright at desktop (`1440x1000`) and mobile (`390x844`) viewports.

The review covered:

- Overview, Blocks, Live Activity, Gas & Fees, IBC, Tokens, Failed Calls
- Realm Explorer, realm filtering, realm details, source browsing, and function calls
- GnoSwap activity and GnoSwap Pools
- Transaction, address, validator, block, consensus, network, watchlist, and airdrop pages
- Global search with a block height, realm path, validator name, and an unknown value
- A live read-only realm call: `GetSwapFee()` returned `(15 uint64)`

No wallet transaction or state-changing action was submitted.

## Likes

### 1. Network context is unusually clear

The persistent `Test13` label, indexer status, RPC provenance, and independent-project disclaimer make it difficult to confuse testnet data with mainnet data. The Airdrop page goes further and explicitly explains that its mainnet balance lookup is separate from the rest of the explorer.

### 2. The Realm page is already a credible developer tool

The [router realm](https://gnolens.ruangnode.com/realm/gno.land/r/gnoswap/router) combines activity metrics, `Render()` output, callable function signatures, read/write classification, source files, top callers, recent calls, CSV export, and watchlisting. Calling `GetSwapFee()` directly through the page worked and returned a typed result. This is the strongest differentiator in the product.

### 3. Data limitations are explained instead of hidden

The Tokens page explains its best-effort discovery model. GnoSwap Pools avoids inventing USD TVL for assets without a recognized stablecoin leg. The IBC page clearly distinguishes the experimental Test13 implementation from official interoperability plans. These explanations build trust.

### 4. Domain-specific views are more useful than a generic block explorer

Gas by function, failed realm calls, GnoSwap action categories, pool state, top callers, app labels, and realm success rates answer questions that developers actually have. The product is already moving from "chain browser" toward "Gno observability console."

### 5. Search resolves several entity types directly

The same input successfully resolved a block height, a full realm path, and a validator moniker. Validator search also connected the signing address back to the Consensus view and explained why a validator address may have no normal account history.

### 6. Watchlist privacy is communicated well

The empty state clearly states that watchlist data is browser-local, requires no account, does not sync across devices, and disappears when site data is cleared.

## Suggestions

### P1. Make explorer state shareable and restorable

Filtering the Realm Explorer for `router` reduced the table correctly, but the URL remained `/realm`; reloading cleared the filter. App, sort, status, and pagination state should be represented in query parameters across Realm Explorer, Live Activity, Failed Calls, and GnoSwap.

Example:

```text
/realm?q=router&app=GnoSwap&sort=most_calls&page=1
```

This would let developers bookmark investigations, send exact views to teammates, and return to the same context after opening a detail page.

### P1. Turn global search into a typed result surface

Exact block, realm, and validator inputs work well, but an unknown generic value produced the message `No validator moniker matching ... found`. That response exposes the final fallback rather than the full search model.

Show categorized suggestions while typing:

- Block
- Transaction
- Address
- Validator
- Realm/package
- Token

For no results, say which entity types were checked and provide likely next actions. Partial realm-path and validator suggestions would also make discovery substantially faster.

### P1. Make transaction pages debugging-first

The inspected [transaction](https://gnolens.ruangnode.com/tx/CC5F96F935812DE5DE343E8F2217334E600D676109D5E97FBABE7BA472C19DD2) showed status, block, caller, message count, realm/action names, and gas. For debugging, add:

- decoded arguments and returned values per message
- signer, fee, memo, gas wanted, gas used, and storage changes
- structured events and logs with expandable raw data
- a copyable `gnokey`/RPC reproduction command
- links between approval, swap, withdrawal, and other messages in the same transaction

On the inspected block page, transaction summaries exposed raw `msg:0,success:true...` text. Replacing this with decoded action chips would make block scanning much more useful.

### P1. Improve dense mobile data views

The Realm Explorer table fits inside the viewport without page-level overflow, but at `390px` only the Realm and App columns are initially visible. Calls, callers, success rate, failures, deployment, and activity require horizontal exploration with little visual indication that more columns exist.

Use one of these mobile modes:

- a compact realm card with two or three primary metrics and an expand action
- sticky Realm column plus a horizontal-scroll shadow/affordance
- a column chooser with a saved preference

The same treatment would help the much wider GnoSwap Pools table.

### P2. Add source-navigation tools to realm details

The source viewer correctly loaded multiple files, but it has no line numbers. Add line numbers, syntax highlighting, in-package search, copy/download file, copy package path, and line-addressable URLs. A dependency/import graph and links to imported realms/packages would turn source browsing into a practical code-review workflow.

### P2. Reduce function-list noise and add execution ergonomics

Function introspection is valuable, but large interface signatures can dominate the page. Group functions into `Read`, `Write`, `Admin`, and `Internal/advanced`; collapse complex signatures by default; add function search; and keep only one function form expanded at a time.

For each function form, provide:

- parameter descriptions and examples derived from source comments when available
- saved recent inputs in local storage
- copyable `qeval` or transaction command
- an explicit simulation step before wallet submission
- clearer formatting for arrays, addresses, coins, deadlines, and interface values

### P2. Add real pool discovery and pool detail pages

The Pools page provides 82 live rows, but the page has no pool-specific search, filters, or sort controls. Add pair/token search, fee-tier filters, stablecoin-only mode, incentive status, and sorting by TVL, reserves, callers, hops, age, or activity.

Each pool should have a detail URL containing:

- reserve and spot-price history
- liquidity distribution/range visualization
- swaps, LP actions, fees, and incentives
- creator/deployment transaction
- pool-specific callers and failure rate
- direct links to both token realms

### P2. Add time ranges and comparison controls to analytics

Overview activity and Gas & Fees currently emphasize the last 24 hours by hour. Add `1h`, `24h`, `7d`, `30d`, and custom ranges, plus hover values, previous-period comparison, and CSV/JSON export. For gas, p50/p95/p99 would be more actionable than averages alone because expensive outliers can dominate the mean.

### P2. Make deployment and version provenance first-class

Many Realm Explorer rows displayed `—` for deployment, and the realm detail did not foreground deployer, deployment transaction, code version, or upgrade history. Developers need to answer:

- Who deployed this realm and when?
- Which transaction introduced the current code?
- Has the source changed?
- Which packages does it depend on?
- Is this realm a proxy, and what implementation is active?

A version timeline and source diff would be particularly valuable for proxy-based applications such as GnoSwap.

### P3. Promote app classification into an ecosystem registry

At review time, 185 of 232 realms were labeled `Unknown`. Introduce a lightweight metadata registry or manifest for app name, category, repository, documentation, logo, maintainers, and related realms. Allow verified community submissions while keeping indexer-derived data authoritative.

This would improve discovery without requiring GnoLens to infer product identity from paths.

### P3. Improve data-load failure states

During one mobile Pools load, an upstream HTML response was displayed as the raw parser message `Unexpected token '<', "<!DOCTYPE "... is not valid JSON`. Keep the last successful snapshot when possible and show a product-level state with dataset timestamp, retry action, and a concise explanation. Avoid exposing transport/parser details in the primary UI.

## Potential Improvements

### Saved investigation workspaces

Extend Watchlist into locally saved workspaces containing realms, addresses, transactions, and filtered views. Support labels, notes, groups, export/import, and optional notifications for new calls or failures. Keep the current account-free model as the default.

### Failure analysis

Failed Calls already centralizes failures. Add grouping by realm, function, error class, caller, and release window; show error-frequency trends; and link each error to decoded arguments and nearby successful calls. This would make the page useful for regression detection rather than only incident lookup.

### Cross-page investigation context

Preserve a small investigation trail such as:

```text
Pool -> swap transaction -> router realm -> failed call -> caller
```

Back navigation should restore filters, scroll position, and pagination. A recent-history menu would help developers move between related entities without repeatedly searching.

### Data freshness by dataset

The global indexer status is helpful, but different datasets refresh at different rates. Tokens already exposes a scan age. Apply that model consistently to pools, activity, gas, realm metadata, peers, and consensus so developers know whether they are comparing live, indexed, or periodically scanned data.

## Feature Requests

1. **Developer API console:** documented REST/RPC endpoints, example responses, curl snippets, and a query builder based on the same data powering tables and CSV exports.
2. **Realm/package dependency graph:** imports, reverse dependencies, proxies, implementation packages, and related realms.
3. **Source/version diff:** compare deployments or upgrades file by file, with transaction and block provenance.
4. **Transaction replay kit:** generate `gnokey`, RPC, or test commands from a historical message, with secrets and signatures omitted.
5. **Custom dashboards:** pin gas, failures, call volume, pool state, and validator metrics for selected entities.
6. **Embeddable links/widgets:** stable URLs for filtered tables and small read-only cards for realm status, pool state, or validator uptime.
7. **Local ABI presets:** save named function-call parameter sets for repeated read queries and wallet transactions.
8. **Realm comparison:** compare call volume, unique callers, success rate, gas, source version, and dependencies between two realms or versions.

## Recommended top five

If only five investments are possible, prioritize:

1. Shareable URL state for filters, sort, status, range, and pagination.
2. Decoded transaction/message details with raw events and reproduction commands.
3. Typed search suggestions and entity-aware no-result handling.
4. Mobile-friendly realm and pool data views.
5. Realm deployment/version provenance with source navigation and diffs.

These build directly on GnoLens's strongest existing advantage: it already understands realms and application activity better than a generic block explorer.
