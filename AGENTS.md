# Repository Instructions

These instructions apply to the entire repository.

## Mission

Build and evaluate BLNT V3, an immutable lending protocol derived from Blend
and designed to support real-world assets, while preserving Blend V2 behavior
except for differences explicitly specified for BLNT V3.

This is financial smart-contract software. Prefer explicit invariants,
checked arithmetic, conservative state transitions, bounded execution, and
regression tests over implicit assumptions.

## Sources of truth

Read these before changing contract behavior:

1. `docs/SYSTEM_SPEC.md`
2. `docs/V2_SYSTEM_SPEC.md`
3. `docs/V3_SYSTEM_SPEC.md`
4. Existing contract tests and the implementation being changed

`docs/SYSTEM_SPEC.md` defines how the specifications compose. Unstated V3
behavior inherits the frozen V2 baseline. Do not introduce a behavioral
difference unless `docs/V3_SYSTEM_SPEC.md` classifies and permits it.

If the written V2 specification conflicts with the frozen executable
baseline, preserve the executable behavior and correct the document. Do not
silently create a new V3 policy.

If the written V3 specification conflicts with deployed V3 executable
behavior, preserve the deployed behavior as the V3 baseline and correct the
document. This describes immutable V3 and does not classify every deployed
behavior as safe or desirable. Any intentional behavioral correction must
target a separately identified future protocol version and migration path.

## Repository boundary

- This repository contains the production V3 contract source, compatibility
  crates, test mocks, and contract specifications, including migration-candidate
  entry points and backfill accounting.
- Keep canonical immutable deployment registries in `deployments/`, including
  the source-artifact provenance and constructor bindings needed to verify the
  deployed contracts independently.
- Keep cross-version fixture payloads outside the Git source tree. They MAY be
  published as clearly labeled, versioned non-production release assets when
  their provenance and checksums are pinned. Keep deployment runners, mutable
  operational configuration, and transient network evidence outside this
  repository.
- Test mocks and compatibility crates MUST NOT become privileged production
  dependencies or alternate protocol-control paths.
- Do not describe BLNT V3 as independently audited, production-ready, or an
  official Blend release.
- Treat the deployed BLNT V3 production WASMs as immutable. Do not change
  production contract source, build settings, dependencies, or embedded
  metadata in a way that changes a deployed WASM hash while identifying the
  result as BLNT V3.
- Any contract behavior change MUST target a separately identified future
  protocol version and migration path. Documentation, tests, and off-chain
  tooling MAY evolve only without changing the deployed BLNT V3 artifacts.

## Runtime baseline

- Use Rust 1.91.1, Soroban SDK 27.0.3, Stellar Protocol 27, and
  `wasm32v1-none` for production workspace builds and canonical artifact
  reproduction. The deployed release artifacts were optimized with Stellar CLI
  28.1.0; CI uses that exact CLI for its build-and-test lane.
- Immutable deployed V3 WASMs execute under later Stellar protocols as mainnet
  upgrades. An isolated non-production compatibility or replay package MAY run
  the canonical V3 WASMs under a current or historical mainnet Host protocol,
  provided it does not alter the production workspace, root lockfile, build
  settings, embedded metadata, or canonical WASM hashes. Pin its tool
  dependencies and fixture provenance independently.
- Keep the exact toolchain and dependency versions reproducible through
  `rust-toolchain.toml` and the committed lockfiles.
- When a change could affect a production build, reproduce the optimized WASMs
  and verify their hashes against the recorded deployment before accepting it.
  CI enforces this by running `make verify-deployed-wasm-hashes` immediately
  after the x86-64 Linux build, without compiling the contracts a second time.
- Do not add SDK 22 or SDK 26 build lanes to the V3 workspace.
- Never disable release overflow checks.
- Keep `comet.wasm` equal to the official Comet V1.1
  `v1.1.0_contracts_pkg1.0.0_cli25.1.0` release artifact with SHA-256
  `d735c3395f59510172cf5cf838823a1389b97cfec6bf24e580e9bd77d2b3e687`.

## Contract guardrails

- Use fixed-point integer arithmetic. Do not use floating point.
- Use checked arithmetic or an explicitly specified saturation rule.
- Failed operations must not leave partially updated custody or accounting.
- Authentication must cover the actor whose balance, debt, shares, or
  entitlement changes.
- Verify exact token-balance deltas where the specification requires them.
- Fail closed on missing, stale, invalid, negative, or inconsistent valuation
  and liability data.
- Bound loops, collections, request counts, ledger footprints, and temporary
  storage lifetimes so critical operations remain executable under Soroban
  resource limits.
- A token, share, liability, emission, carry, or queued withdrawal must not be
  double-counted across tiers or accounting scopes.

Preserve these specified V3 boundaries unless the specification is changed
first:

- Each pool immutably configures zero to three positional backstop tiers from
  the canonical BLNT:XLM LP, BLNT:USDC LP, USDC, and XLM assets. Configured
  BLNT-bearing LP assets may each appear at most once, while plain USDC and XLM
  may repeat. Integer take-rate weights are 1 through 100, and tier order is
  the strict loss waterfall before suppliers. A zero-tier pool is explicitly
  unbackstopped and must keep its backstop take rate at zero.
- One tier per auction and at most one active interest auction per pool.
  Interest requires at least 20 USDC; bad debt uses every positively valued
  tier before suppliers.
- Pool status depends on the inherited queued-withdrawal ratio and admin state,
  not a minimum backstop value. Backstop valuation, take-rate allocation, and
  the loss waterfall use the same authorization-aware transferable values.
  Deauthorized plain USDC has zero value until reauthorized, while its shares,
  queues, and pending interest remain accounted for.
- Every positive borrower-interest accrual reserves an immutable 0.2% of gross
  interest as separate protocol credit before applying the pool take rate.
  Protocol credit is sold for BLNT and the exact bid burned in an independent
  type-3 auction; one type-2 and one type-3 auction may coexist.
- A maximum-30-pool permissionless reward zone that admits only positive BLNT
  weight, removes zero-weight members, uses strict BLNT-weight replacement
  when full, and applies a 70/30 BLNT split.
- Ongoing BLNT weight only for active, nonqueued underlying BLNT held in the
  exact canonical BLNT:USDC or BLNT:XLM Comet V1.1 LPs, regardless of tier position.
- Migration backfill starts with the first pre-replacement `distribute`, not
  with an emitter queue, and remains capped at 10 million BLNT.
- A compatible BLNT:XLM emitter queue must be attested no earlier than its
  final seven days, and local activation must occur within seven days after
  unlock.
- Backstop BLNT claims compound into the originating canonical BLNT-bearing
  tier and credit active shares to the same user and pool.
- Backstop value comes only from current canonical Comet V1.1 reserves. BLNT:USDC
  is the USDC anchor, canonical USDC is one-for-one, and canonical XLM is
  priced by the BLNT reserve ratio between the two Comet V1.1 pools. Backstop valuation
  has no oracle input.
- Every interest-auction bid is donated in full. Protocol-fee auctions are the
  sole BLNT buy-and-burn path; no legacy pending-balance accounting remains.
- A direct lending-reserve custody deficit is reconciled against that
  reserve's unpaid protocol credit, supplier rate, and then unpaid take-rate
  credit without creating backstop debt or touching another reserve. Complete supplier-value
  exhaustion sets the bToken exchange rate exactly to zero. New supply,
  collateral supply, borrowing, and flash loans stop below a 0.1 b_rate and
  resume once accrued interest restores at least that rate. Zero b_supply
  alone is a normal empty-reserve state and permits the first supply while
  b_rate remains at least 0.1; inherited liquidity and health checks continue
  to govern other actions. When both rate and supply are zero, new risk remains
  disabled but existing
  liabilities continue accruing on the ordinary 100%-utilization curve; all
  resulting interest and positive custody surplus are credited to the backstop
  because no supplier denominator remains. Repayment and liquidation remain
  available. Only bad debt left after ordinary collateral liquidation reaches
  the configured waterfall.
- A deauthorized lending reserve is quarantined without being written off:
  nonzero custody transfers fail atomically, allowance-based zero-net internal
  adjustments remain possible, collateral has zero effective health value,
  liabilities and interest continue, internal liquidation positions remain
  transferable, and unauctionable take-rate credit stays pending until
  reauthorization. Authorization revocation alone is not a custody deficit.
- A pool may immutably bind one external access controller. Permissionless
  pools bind none. Positive-permission checks and proof-of-revocation exits
  fail closed on unavailable or malformed controller state, while ordinary
  risk-reducing exits do not call the controller. The factory, pool, and shared
  backstop must use the same pool-local binding.
- No protocol-wide governance, multisig, administrator recovery, emergency
  override, privileged WASM replacement, or alternate upgrade path.

The normative specifications, not this summary, govern edge cases and exact
accounting.

## Contract release retirement

- `v3.0.2` is the final canonical BLNT V3 contract release.
- Keep `.github/workflows/release.yml` absent and flag any workflow or tool that
  can publish V3 contract artifacts or create, update, or delete a
  `v`-prefixed release tag.
- Preserve the existing source and contract-artifact tags, releases, assets,
  and deployment evidence. CI MAY reproduce and verify the deployed artifacts
  but MUST NOT publish them as another V3 release.
- Clearly labeled non-production evidence MAY use GitHub Releases only under a
  non-`v`-prefixed tag with pinned provenance and checksums.

## Development workflow

Before editing:

- Inspect `git status` and preserve unrelated or staged user changes.
- Identify the inherited V2 behavior and the explicit V3 rule affected.
- Find the tests enforcing the current behavior.
- Record unresolved economic or administrative choices instead of guessing.

For contract changes:

1. Add or update a focused regression test.
2. Run the targeted native test during iteration.
3. Run the full native and optimized-WASM checks before handoff.
4. Exercise boundary values, authorization failures, overflow, stale prices,
   queued withdrawals, and resource growth when relevant.

Standard verification:

```bash
cargo fmt --all --check
cargo fmt --manifest-path test-suites/fuzz/Cargo.toml --check
make test
cargo clippy --workspace --all-targets --locked --message-format short
cargo clippy --manifest-path test-suites/fuzz/Cargo.toml \
  --all-targets --locked --message-format short
```

`make test` builds the optimized contracts, enforces the backstop WASM-size
guard, runs the workspace tests, and checks the fuzz workspace.

## Repository hygiene

- Use `apply_patch` for authored file changes.
- Preserve AGPL-3.0 notices and imported-code provenance.
- Keep both workspace lockfiles committed.
- Do not commit `target/`, generated local artifacts, secrets, private keys, or
  environment files.
- Do not commit, push, tag, publish, deploy, or alter external protocol state
  unless the user explicitly requests it.
