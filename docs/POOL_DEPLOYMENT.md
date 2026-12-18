# Deploying and Operating a BLNT V3 Lending Pool

> **Status:** Draft operator guide. This document is non-normative. The
> composed [system specification](SYSTEM_SPEC.md), including the inherited
> [V2 specification](V2_SYSTEM_SPEC.md) and the [V3 changes](V3_SYSTEM_SPEC.md),
> is authoritative if this guide and the contracts differ.

This guide is for technical teams launching or managing an isolated BLNT V3
lending market. It covers the decisions made at construction, reserve and
oracle configuration, pool status, optional backstop tiers, later
configuration changes, and the off-chain services needed to keep a market
operational.

BLNT V3 contracts are immutable. A pool can change the settings explicitly
exposed by its admin interface, but it cannot upgrade its code or replace
construction-time dependencies. Treat deployment as a production release:
review every address and risk parameter, simulate every transaction, and save
an independently verifiable deployment record.

## Deployment lifecycle

A typical launch follows this order:

1. Select and verify every reserve token and its market-risk parameters.
2. Deploy or select a SEP-40 oracle that prices every reserve.
3. Decide whether the pool is permissionless or uses an immutable access
   controller.
4. Decide whether the pool has zero to three immutable backstop tiers.
5. Deploy the pool through the BLNT V3 pool factory. It starts in Setup status
   (`6`).
6. Add and verify reserves while Setup removes the normal seven-day delay.
7. Optionally configure BLNT emissions and fund configured backstop tiers.
8. Activate the pool with `set_status(0)` after operational readiness review.
9. Run oracle monitoring, auction infrastructure, maintenance keepers, and
   incident alerting for the life of the market.

The current canonical mainnet factory, shared backstop, token, and Comet
addresses are listed in the [repository README](../README.md#canonical-mainnet-addresses)
and recorded in [the core deployment evidence](../deployments/mainnet-v3-core.json).
Do not copy an address from an unverified third-party interface.

## 1. Construction-time pool configuration

Deploy a pool by calling `deploy` on the pool factory:

```text
deploy(
    admin,
    name,
    salt,
    oracle,
    backstop_take_rate,
    max_positions,
    min_collateral,
    backstop_config,
    access_controller,
) -> pool address
```

The factory deploys the canonical pool WASM, binds it to the shared V3
backstop and BLNT token, registers its tier configuration, and returns the
pool address. The `admin` must authorize the call.

| Argument | Meaning and constraints | Can change later? |
| --- | --- | --- |
| `admin` | Address authorized to manage pool configuration. Use an operationally secure signer or multisig. | Yes, through `propose_admin` and `accept_admin`. |
| `name` | Human-readable pool name. | No. |
| `salt` | Caller-supplied 32-byte deployment salt. The factory derives the contract salt from this value and the admin address. | No; it is only a deployment input. |
| `oracle` | SEP-40 oracle used to value all reserve assets. | **No.** |
| `backstop_take_rate` | Share of eligible borrower interest remaining after the protocol-interest fee that is allocated to the configured backstop, scaled to 7 decimals. Must be in `[0, 1)`. For example, `2000000` is 20%. | Yes, through `update_pool`, except an unbackstopped pool must remain at zero. |
| `max_positions` | Maximum health-factor-relevant collateral and liability positions a user may hold. Non-collateral supply does not count. Must be from 2 through 60. | Yes, through `update_pool`. |
| `min_collateral` | Minimum collateral value required to open a liability position. It is denominated in the oracle base asset using the oracle's decimals and must be non-negative. | Yes, through `update_pool`. |
| `backstop_config` | Ordered list of zero to three tier definitions. Order defines the loss waterfall. | **No.** |
| `access_controller` | Optional contract implementing `permissions(pool, user) -> u32`. Omit it for a permissionless market. | **No.** |

`backstop_take_rate`, collateral and liability factors, utilization values,
and rate parameters use 7-decimal fixed point. Token amounts such as supply
caps use the reserve token's own decimals. `min_collateral` uses the oracle's
price decimals, which need not be 7.

### Example factory invocation

The following example is illustrative. Replace every placeholder, pin the
expected pool address from simulation, and use the deployment controls
appropriate for the admin account.

```bash
SOURCE=pool-admin
ADMIN=G...
FACTORY=CAKLFWAHB2RIYRBSPUL6EH43AIQ5ILBEM7HTMWYSJRL7PHZQ676KMCV5
ORACLE=C...
SALT=0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef

stellar contract invoke \
  --source-account "$SOURCE" \
  --network mainnet \
  --send no \
  --id "$FACTORY" -- deploy \
  --admin "$ADMIN" \
  --name "Example" \
  --salt "$SALT" \
  --oracle "$ORACLE" \
  --backstop_take_rate 2000000 \
  --max_positions 6 \
  --min_collateral 50000000 \
  --backstop_config '[{"asset":"BlntXlm","take_rate_weight":4},{"asset":"BlntUsdc","take_rate_weight":3}]' \
  --access_controller null
```

With a seven-decimal, USDC-based oracle, `50000000` is a 5 USDC minimum
collateral value. It would mean something different with another base or
decimal count.

First run the call with `--send no`. Confirm the returned address and complete
authorization tree, then submit the same invocation without `--send no`.
Record the source commit, factory, admin, salt, oracle, parameters, result,
transaction hash, ledger, and timestamp.

After submission, verify the registration and pool state:

```bash
stellar contract invoke --source-account "$SOURCE" --network mainnet \
  --send no --id "$FACTORY" -- is_pool --pool_address "$POOL"

stellar contract invoke --source-account "$SOURCE" --network mainnet \
  --send no --id "$FACTORY" -- backstop_config --pool_address "$POOL"

stellar contract invoke --source-account "$SOURCE" --network mainnet \
  --send no --id "$POOL" -- get_config

stellar contract invoke --source-account "$SOURCE" --network mainnet \
  --send no --id "$POOL" -- get_admin
```

The initial pool status must be Setup (`6`).

### Permissioned pools

An optional access controller makes user permissions pool- and user-specific.
BLNT V3 defines three bits:

| Bit | Permission |
| --- | --- |
| `0` | Reserve supply |
| `1` | Reserve borrow |
| `2` | Backstop deposit |

The controller's administration, credential model, upgradeability, and
availability are outside the BLNT ABI and become additional trusted
dependencies. A controller failure fails closed for permission checks; it is
not treated as a revoked permission. Disclose the controller implementation
and its control model to users. See [V3 System Specification §4.7](V3_SYSTEM_SPEC.md#47-permissioned-pools--added)
for the complete action matrix and forced-exit behavior.

## 2. Backstop tiers and activation

### Tier configuration is optional

`backstop_config` contains zero to three ordered entries. Entry 0 is
`FirstLoss`, entry 1 is `SecondLoss`, and entry 2 is `ThirdLoss`. Omitted
trailing tiers do not exist.

Each entry contains:

```json
{"asset":"BlntXlm | BlntUsdc | Usdc | Xlm","take_rate_weight":1}
```

The allowed weight range is 1 through 100. Weights determine relative
take-rate allocation; they do not change waterfall order. The canonical
BLNT:XLM and BLNT:USDC LP assets may each appear at most once. Plain USDC and
plain XLM may be used in more than one tier.

Only canonical BLNT:XLM and BLNT:USDC LP tiers can contribute BLNT-emission
weight. The shared backstop values all four supported tier assets from the
canonical Comet V1.1 pools. It does **not** use the pool oracle to value
backstop tiers.

An empty list creates an immutable unbackstopped pool:

- `backstop_take_rate` must be zero and cannot later become positive;
- there are no backstop shares or tier-funded interest and bad-debt auctions;
- the pool has no backstop BLNT-emission weight; and
- terminal bad debt passes directly to the inherited supplier-default path.

A non-empty tier list may be unfunded or partially funded. That configuration
is still considered a backstopped pool, but only deposited, usable capital can
absorb losses.

### There is no minimum backstop value for V3 activation

BLNT V3 does **not** require a minimum USDC value in the backstop to activate
a pool or keep borrowing enabled. The old V2 activation formula does not apply.
A zero-tier pool, an unfunded pool, or a partially funded pool can be set to an
active status when its queued-withdrawal ratio permits it.

This should not be confused with three separate controls:

- `min_collateral` is a per-borrower pool setting, not a backstop requirement.
- Reward-zone eligibility requires positive eligible underlying BLNT in a
  canonical BLNT LP tier.
- Interest and protocol-fee auction lots have an inclusive 20 USDC minimum.
  This minimum does not activate the pool and is not a general minimum for
  bad-debt auctions.

Operators may impose and disclose a stronger launch policy—for example, not
activating until backstop capital reaches a stress-tested target—but the V3
contracts do not enforce that policy. Suppliers must evaluate the configured
tiers, current funding, queued withdrawals, liquidity, and market risk for
themselves.

### Funding configured tiers

Depositors fund a tier through the shared backstop. The deposited token must
match that tier's immutable asset:

```text
backstop.deposit(tier, depositor, pool, amount)
```

For Stellar CLI deployments, inspect the backstop contract spec exposed by
the selected network and encode `tier` as `FirstLoss`, `SecondLoss`, or
`ThirdLoss`. Then verify the result through:

```bash
stellar contract invoke --source-account "$SOURCE" --network mainnet \
  --send no --id "$BACKSTOP" -- pool_data --pool "$POOL"
```

Backstop capital is not permanently locked. A depositor can queue shares and,
after the inherited 17-day delay, withdraw matured shares. Queued shares stop
contributing active value and BLNT-emission weight, remain exposed to loss
until withdrawn, and contribute to the pool's value-weighted queued-for-
withdrawal ratio (`q4w_pct`).

## 3. Pool oracle

The pool binds one immutable [SEP-40](../compat/sep-40-oracle/src/lib.rs)
oracle. SEP-40 exposes:

```text
base() -> Asset
assets() -> Vec<Asset>
decimals() -> u32
resolution() -> u32
lastprice(Asset::Stellar(reserve)) -> Option<PriceData>
```

The pool's pricing path directly reads `decimals()` and
`lastprice(Asset::Stellar(reserve))`; operators use the other methods to
inspect and validate the feed.

For every reserve operation that needs a price, `lastprice` must return a
strictly positive value whose timestamp is no more than 24 hours old. A
missing, stale, zero, or negative price causes the transaction to fail. The
pool does not provide a fallback oracle.

Before deploying the pool:

- verify the oracle base and decimal count;
- verify that every proposed reserve appears under its exact contract address;
- read a current positive price for every reserve;
- document upstream feeds, aggregation, freshness, deviation checks, and
  administrative or upgrade controls;
- test outage, stale-price, depeg, and manipulated-market scenarios; and
- define monitoring and incident procedures before enabling borrowing.

An oracle can permit new assets after pool construction if its own design
allows it, but the pool's oracle address cannot change. Adding a reserve later
therefore requires the existing oracle to support it safely.

Example checks:

```bash
stellar contract invoke --source-account "$SOURCE" --network mainnet \
  --send no --id "$ORACLE" -- base

stellar contract invoke --source-account "$SOURCE" --network mainnet \
  --send no --id "$ORACLE" -- decimals

stellar contract invoke --source-account "$SOURCE" --network mainnet \
  --send no --id "$ORACLE" -- assets

stellar contract invoke --source-account "$SOURCE" --network mainnet \
  --send no --id "$ORACLE" -- lastprice \
  --asset '{"Stellar":"C...RESERVE..."}'
```

### Mainnet reference oracles

The existing pools provide two deployed references. Both contracts publish
[`github:blend-capital/oracle-aggregator`](https://github.com/blend-capital/oracle-aggregator)
in their on-chain source attribution.

| Pool | Oracle contract |
| --- | --- |
| Fixed Pool V3 | [`CCVTVW2CVA7JLH4ROQGP3CU4T3EXVCK66AZGSM4MUQPXAI4QHCZPOATS`](https://stellar.expert/explorer/public/contract/CCVTVW2CVA7JLH4ROQGP3CU4T3EXVCK66AZGSM4MUQPXAI4QHCZPOATS) |
| YieldBlent | [`CDN7JD6SP32RZHB3DHK4S4AWCCQF6GYIUO455UCR4RGRZILZDRD24N36`](https://stellar.expert/explorer/public/contract/CDN7JD6SP32RZHB3DHK4S4AWCCQF6GYIUO455UCR4RGRZILZDRD24N36) |

Both references use this price path:

```text
Reflector feed -> oracle-aggregator -> BLNT pool
```

The pools do not call Reflector directly. Their `oracle-aggregator` contract
maps each reserve contract address to an upstream Reflector asset, normalizes
the 14-decimal Reflector value to the pool's 7-decimal price format, applies
configured freshness and price-deviation checks, and exposes the result
through SEP-40 `lastprice`.

#### Fixed Pool V3 binding

- Pool oracle: [`CCVTVW2CVA7JLH4ROQGP3CU4T3EXVCK66AZGSM4MUQPXAI4QHCZPOATS`](https://stellar.expert/explorer/public/contract/CCVTVW2CVA7JLH4ROQGP3CU4T3EXVCK66AZGSM4MUQPXAI4QHCZPOATS).
- Upstream oracle: Reflector's
  [exchange feed](https://stellar.expert/explorer/public/contract/CAFJZQWSED6YAWZU3GWRTOCNPPCGBN32L7QV43XX5LZLFTK6JLN34DLN).
- Base: SEP-40 `Other("USD")`.
- Numeric binding: 14-decimal, 300-second Reflector rounds are returned as
  7-decimal prices; the maximum source age is 900 seconds.

| Supported asset | Maximum deviation between consecutive source rounds |
| --- | ---: |
| XLM | 60% |
| USDC | 20% |
| EURC | 20% |

#### YieldBlent binding

- Pool oracle: [`CDN7JD6SP32RZHB3DHK4S4AWCCQF6GYIUO455UCR4RGRZILZDRD24N36`](https://stellar.expert/explorer/public/contract/CDN7JD6SP32RZHB3DHK4S4AWCCQF6GYIUO455UCR4RGRZILZDRD24N36).
- Upstream oracle: Reflector's
  [Stellar DEX feed](https://stellar.expert/explorer/public/contract/CALI2BYU2JE6WVRUFYTS6MSBNEHGJ35P4AVCZYF3B6QOE3QKOB2PLE6M).
- Base: SEP-40 `Stellar(USDC)`, using the canonical
  [USDC contract](https://stellar.expert/explorer/public/contract/CCW67TSZV3SSS2HXMBQ5JFGCKJNXKZM7UQUWUZPUTHXSTZLEO7SJMI75).
  The aggregator returns `1.0` for USDC by construction because prices are
  denominated in USDC; this is not an independent check of the USDC/USD peg.
- Numeric binding: 14-decimal, 300-second Reflector rounds are returned as
  7-decimal prices; the maximum source age is 900 seconds.

| Supported asset | Maximum deviation between consecutive source rounds |
| --- | ---: |
| XLM | Disabled (`max_dev = 0`) |
| USDC | Not applicable (base asset) |
| EURC | 10% |
| AQUA | 10% |
| USDGLO | 2% |
| USTRY | 2% |
| CETES | 3% |
| PYUSD | 2% |
| USDT0 | 2% |
| SolvBTC | 10% |

If an upstream price is missing, stale, or rejected by a deviation check, the
aggregator returns no valid price and pool operations requiring that price
fail; there is no fallback feed. Although the pool itself accepts a price up
to 24 hours old, the aggregator's stricter 900-second rule is the effective
limit for these two deployments. The aggregator and its bound Reflector feed
are trusted dependencies of their pool and should be monitored independently.

During operation, monitor oracle coverage, price freshness, positive values,
upstream divergence, and the health of the oracle's feeds and administrative
dependencies. Price publication or refresh is oracle-specific and is not
performed by the standalone pool keeper described below.

Inspect each contract's current on-chain configuration and prices before
using it as a reference.

## 4. Reserve assets and configuration

BLNT V3 supports up to 30 reserves. A reserve is the exact token contract
address, not only a symbol or classic asset code. Before listing one, review:

- token decimals and SEP-41 behavior;
- issuer authorization, clawback, freeze, upgrade, and admin controls;
- transfer behavior, rebasing, and any external dependencies;
- oracle-market and liquidation-market depth;
- concentration, depeg, maturity, redemption, and counterparty risks; and
- whether supply caps and available liquidity bound credible losses under
  stressed prices.

Generic or upgradeable SEP-41 tokens are trusted pool dependencies. Exact
balance checks catch observable transfer discrepancies but cannot make a
malicious token report truthful balances or prevent its code from changing.

### `ReserveConfig`

| Field | Purpose |
| --- | --- |
| `index` | Reserve position in the pool's reserve list. A new reserve receives the next immutable index. Operators should submit and verify the expected value. |
| `decimals` | Underlying and bToken decimal count, at most 18. Verify it directly against the token; the operator must supply it correctly. It cannot change later. |
| `c_factor` | Collateral-value multiplier, scaled to 7 decimals. Zero prevents the reserve from contributing collateral value. |
| `l_factor` | Liability-value divisor, scaled to 7 decimals. Zero makes the reserve non-borrowable. Once nonzero, it cannot be changed to zero. |
| `util` | Target utilization used by the interest-rate model. Must be at most 90% and below `max_util`. |
| `max_util` | Maximum allowed utilization, above `util` and at most 100%. |
| `r_base` | Base interest-rate curve input. Must be at least 0.01% and below 100%. |
| `r_one`, `r_two`, `r_three` | Ordered interest-rate curve inputs, where `r_one <= r_two <= r_three`. |
| `reactivity` | Interest-rate modifier reactivity, at most `1000` in 7-decimal scaling. |
| `supply_cap` | Maximum supplied underlying amount in the token's smallest units. Set a risk-derived value rather than copying another market. |
| `enabled` | If false, new supply, collateral supply, borrow, and flash-loan actions are disabled. Risk-reducing exits and repayment remain available. |

Collateral and liability factors must each be at most `10000000` (100%). A
position's health uses factor-adjusted collateral and liability values; both
factors therefore affect effective loan-to-value limits.

The complete interest-rate behavior is inherited from V2. See
[V2 System Specification §5](V2_SYSTEM_SPEC.md#5-lending-accounting) before
selecting the curve.

### Add reserves during Setup

Adding or changing a reserve is a two-step operation:

1. The admin calls `queue_set_reserve(asset, metadata)`.
2. Any caller calls `set_reserve(asset)` after the queue unlocks.

While the pool remains in Setup (`6`), the unlock time is immediate. After
the pool leaves Setup, every queued addition or change has a seven-day delay.
The admin may cancel a queued change before execution.

```bash
RESERVE=C...
CONFIG='{"index":0,"decimals":7,"c_factor":7500000,"l_factor":7500000,"util":5000000,"max_util":7000000,"r_base":100000,"r_one":400000,"r_two":3000000,"r_three":50000000,"reactivity":20,"supply_cap":"10000000000000000","enabled":true}'

stellar contract invoke --source-account "$SOURCE" --network mainnet \
  --send no --id "$POOL" -- queue_set_reserve \
  --asset "$RESERVE" --metadata "$CONFIG"

# Submit queue_set_reserve, then simulate and submit set_reserve.
stellar contract invoke --source-account "$SOURCE" --network mainnet \
  --send no --id "$POOL" -- set_reserve --asset "$RESERVE"
```

The example values resemble an existing XLM configuration only to demonstrate
encoding. They are not a recommendation.

Add reserves in the intended index order. Before each submitted pair, verify
the token decimals and current oracle price. Afterward, read back both the list
and the complete reserve state:

```bash
stellar contract invoke --source-account "$SOURCE" --network mainnet \
  --send no --id "$POOL" -- get_reserve_list

stellar contract invoke --source-account "$SOURCE" --network mainnet \
  --send no --id "$POOL" -- get_reserve --asset "$RESERVE"
```

Reserve addresses cannot be removed or re-indexed. Updating an existing
reserve preserves its index and decimals. Changing `r_base`, `r_one`,
`r_two`, `r_three`, or `util` resets the reserve's interest-rate modifier.

## 5. Pool status and activation

Every pool begins in Setup. Pool status controls whether users may add new
risk:

| Status | Name | Supply / collateral supply | Borrow / flash loan | How reached |
| ---: | --- | --- | --- | --- |
| `0` | Admin Active | Allowed | Allowed | Admin `set_status(0)` |
| `1` | Active | Allowed | Allowed | Permissionless `update_status` |
| `2` | Admin On-Ice | Allowed | Disabled | Admin `set_status(2)` |
| `3` | On-Ice | Allowed | Disabled | Admin or `update_status` |
| `4` | Admin Frozen | Disabled | Disabled | Admin `set_status(4)` |
| `5` | Frozen | Disabled | Disabled | Permissionless `update_status` |
| `6` | Setup | Disabled | Disabled | Initial state only |

Repayment, withdrawal, liquidation, auction fills, and other risk-reducing or
accounting paths are not disabled merely because new supply or borrowing is
disabled.

The admin may set only statuses `0`, `2`, `3`, or `4`. Transitions to active
or on-ice status are limited by `q4w_pct`, the value-weighted share of
configured-tier backstop capital queued for withdrawal:

- Admin Active requires `q4w_pct < 50%`.
- Admin On-Ice or On-Ice requires `q4w_pct < 75%`.
- Admin Frozen is always available.

Any caller may invoke `update_status`, except while the pool is in Setup or
Admin Frozen. It applies these transitions:

- Admin Active becomes On-Ice at 50% or more.
- Admin On-Ice becomes Frozen at 75% or more.
- Statuses Active, On-Ice, and Frozen become Frozen at 60% or more, On-Ice at
  30% or more, and Active below 30%.

An unbackstopped or unfunded pool has a zero queued-withdrawal ratio, so that
ratio alone does not prevent activation.

Finish reserve setup and the full readiness checklist before leaving Setup.
Activation is then:

```bash
stellar contract invoke --source-account "$SOURCE" --network mainnet \
  --send no --id "$POOL" -- set_status --pool_status 0
```

Review the simulation and submit without `--send no`. Once the status changes,
future reserve additions and edits use the seven-day queue.

## 6. Configuration changes after launch

| Change | Entry point | Timing / constraint |
| --- | --- | --- |
| Admin | `propose_admin`, then `accept_admin` | Two-step transfer; the proposed admin must accept. |
| Backstop take rate, max positions, minimum collateral | `update_pool` | Immediate admin change. A zero-tier pool cannot enable a positive take rate. |
| Add or modify reserve | `queue_set_reserve`, then `set_reserve` | The admin queues or cancels the change. Outside Setup there is a seven-day delay; after unlock, any caller may apply only the exact queued configuration. |
| Cancel queued reserve change | `cancel_set_reserve` | Admin only, before execution. |
| Reserve enabled state, factors, caps, or rates | Same reserve queue | Subject to validation and immutable index/decimal rules. |
| Pool status | `set_status` or `update_status` | Admin or permissionless Q4W rules described above. |
| Reserve-emission weights | `set_emissions_config` | Admin replaces the complete allocation. Applied by a later emissions gulp. |

The following cannot change: pool code, name, oracle address, shared backstop
binding, BLNT token binding, backstop tier list and order, and optional access
controller address. A requirement to change one of these means deploying a
new pool and planning a user migration.

For production changes, publish the proposed old and new values, simulate the
exact transaction, retain the queued transaction hash, monitor the unlock,
and independently verify the executed state. Freezing or placing a pool
on-ice is immediate and can be used while a delayed reserve-risk change is
pending.

## 7. Optional BLNT emissions

Pool emissions are independent of pool activation. A pool can operate without
BLNT emissions.

To receive ongoing emissions, a pool needs:

1. at least one configured canonical BLNT:XLM or BLNT:USDC tier;
2. positive active underlying BLNT in an eligible tier;
3. membership in the shared backstop reward zone; and
4. a non-empty pool emissions allocation containing at least one enabled
   reserve target.

The admin configures relative weights with `set_emissions_config`. A target is
identified by reserve index and type: `0` is a liability/dToken target and `1`
is a supply/bToken target. Shares must be positive and are relative weights;
they do not have to sum to `10000000`.

```json
[
  {"res_index":1,"res_type":0,"share":3000000},
  {"res_index":0,"res_type":1,"share":2000000}
]
```

`set_emissions_config` replaces the entire prior map. Ensure every referenced
reserve index already exists.

Reward-zone membership is permissionless but eligibility-gated. The zone has
at most 30 pools; a full zone requires a new entrant to replace a named member
with strictly lower eligible BLNT weight. Once ongoing distribution has
started, reward-zone changes also require a recent `backstop.distribute()`
checkpoint.

Emissions move in two maintenance stages:

1. `backstop.distribute()` checkpoints protocol BLNT across reward-zone
   weights.
2. `pool.gulp_emissions()` invokes the pool-authenticated backstop gulp and
   starts or refreshes the pool's seven-day reserve-emission streams.

A nonzero pool-specific backstop gulp is rate-limited to one per 24 hours. A
keeper can run more often and treat the expected too-soon/no-work outcomes as
idempotent skips.

## 8. Auctioneer service

Soroban contracts do not create or fill auctions by themselves. Continuous
auction coverage is therefore a pool-safety requirement, not merely a yield
optimization. Auction entry points are permissionless, so anyone can operate
an auctioneer and independent auctioneers can provide redundancy, but that
does not transfer operational responsibility away from the pool admin. Before
activation and throughout the life of the market, the pool admin must ensure
that at least one properly configured and funded auctioneer is actively
monitoring the pool and can create and fill every supported auction type. The
admin does not need to operate that auctioneer, but must not assume an
unaffiliated participant will provide timely coverage.

Timely auction handling matters because:

- user liquidations transfer unhealthy liabilities and collateral to a healthy
  filler before further interest accrual or adverse price movement can deepen
  the shortfall; a completed full liquidation also hands any residual debt to
  the backstop waterfall;
- bad-debt auction creation and filling advance losses through the configured
  backstop tiers before supplier default. Unresolved backstop liabilities
  block backstop withdrawals, and supplier default cannot proceed while a
  configured tier still has usable value;
- interest auctions convert accrued take-rate credit into tier-token donations,
  replenishing the backstop capital available to absorb future losses; and
- protocol-fee auctions realize the protocol's BLNT buy-and-burn path. Delaying
  them postpones fee realization and burning, although it does not directly
  make a borrower position safer.

A running process alone does not provide this coverage. Its filler must remain
healthy and have the supported assets, collateral, trustlines, fee balance,
and transaction capacity required to fill auctions. Profit thresholds can
also leave a safety-critical auction unfilled; decide explicitly whether the
bot's safety-driven `forceFill` policy should override its ordinary profit
target, and monitor any resulting filler exposure.

The BLNT V3 [auctioneer bot](https://github.com/BLNT-Protocol/auctioneer-bot)
monitors user-liquidation, bad-debt, interest, and protocol-fee auctions. Its
[example configuration](https://github.com/BLNT-Protocol/auctioneer-bot/blob/main/example.config.json)
currently demonstrates the Fixed and YieldBlent pools.

For a new pool, add a `pools` entry containing:

- the new pool address;
- a primary collateral asset and minimum retained amount for the bot;
- the minimum health factor and profit policy;
- whether safety-driven force filling is enabled; and
- every asset the bot may accept in `supportedBid` and `supportedLot`,
  including the configured tier tokens needed for interest and bad-debt
  auctions.

The worker and filler accounts should be separate because auction creation and
bidding can happen concurrently. Protect both secrets, fund fees, establish
required classic trustlines, and maintain enough inventory and collateral for
the configured strategies. The bot does not automatically unwind every
position it acquires; an operator must manage resulting assets and
liabilities.

The preferred deployment is a supervised container with persistent data:

```bash
docker run --restart always -d \
  -v /path/on/host:/app/data \
  ghcr.io/blnt-protocol/auctioneer-bot:VERSION
```

The mounted directory must contain `config.json`; it also receives the SQLite
database and logs. Replace `VERSION` with a reviewed image version. The bot is
RPC-intensive, so provision a reliable Soroban RPC endpoint and monitor ledger
lag, submission failures, balances, open auctions, and unhandled assets.

When configured, the optional atomic auction-filler helper can acquire
canonical tier bids from USDC and fill in one transaction. Without it, legacy
multi-transaction interest fills have more execution risk, and protocol-fee
auctions are ignored. Review the auctioneer README for the required helper
bindings and inventory behavior.

The bot's `minInterestValue` should not be below the contract's inclusive
20-USDC interest-auction minimum. A zero-tier pool has no tier-funded interest
or bad-debt auctions, but user liquidation, supplier-default handling, and
protocol-fee maintenance still need operational coverage.

## 9. Pool keeper

The standalone keeper performs three default maintenance operations and one
optional operation:

| Operation | Keeper behavior |
| --- | --- |
| Custody loss | For every configured pool and reserve, simulate `reconcile_loss(asset)` and submit only when it returns a positive custody deficit. |
| Pool status | For every configured pool, read the current status, skip Setup and Admin Frozen, simulate `update_status()`, and submit only when it produces a transition. |
| Custody surplus (optional) | When `gulp_reserve_surplus` is `true`, simulate `gulp(asset)` for every configured pool and reserve and submit only when it returns a positive custody surplus. The resulting amount is added to that reserve's backstop credit. This maintenance is disabled when the setting is absent or `false`. |
| Emissions | When a configured pool is marked as a reward-zone member, call `backstop.distribute()` once per pass and `pool.gulp_emissions()` for each marked pool. Expected timing and no-work errors are skipped. |

Keeper entry points are permissionless, but the pool admin remains responsible
for ensuring that required keeper coverage is continuously available. The
admin may operate the keeper or arrange for an independent operator, and the
keeper does not need the admin key. Permissionless access should be used to
provide redundancy, not as a reason to assume that someone else will run it.

Treat continuous keeper coverage as required for any pool that:

- uses a BLNT-bearing backstop asset (a canonical BLNT:XLM or BLNT:USDC tier).
  Once the pool enters the reward zone, keeper calls checkpoint protocol
  distribution and start or refresh its seven-day reserve-emission streams.
  Without those calls, allocated emissions are not moved through the complete
  distribution pipeline on schedule; or
- supports a clawbackable reserve asset. A reserve issuer can claw tokens back
  directly from pool custody, bypassing BLNT position accounting. The keeper
  detects the resulting custody deficit and submits `reconcile_loss(asset)` so
  the reserve applies the defined loss order. Until reconciliation succeeds,
  reserve mutations that could let a position escape or absorb the deficit
  remain blocked. Timely reconciliation realizes the loss in pool accounting,
  unblocks affected mutations, and exposes any resulting unhealthy collateral
  positions to the ordinary liquidation path.

Continuous keeper coverage is also recommended for other active pools so that
permissionless status maintenance is not dependent on incidental third-party
activity.

The standalone [BLNT V3 keeper](https://github.com/BLNT-Protocol/blnt-v3-keeper)
provides the executable keeper and its default mainnet registry. A configured
non-reward-zone pool receives custody-loss reconciliation and status
maintenance, but no emissions gulp. It also receives custody-surplus
maintenance only when that operation is explicitly enabled.

The mainnet registry is not a pool-discovery service. It explicitly lists the
Fixed and YieldBlent pools, shared emitter and backstop, and an RPC endpoint.
The registry omits `gulp_reserve_surplus`, so reserve-surplus maintenance uses
its default-disabled behavior. Set the property to `true` only when the keeper
should perform reserve gulps.

To service another pool, copy or update the registry and add:

```json
{
  "name": "Example",
  "address": "C...",
  "reward_zone_member": false
}
```

Set `reward_zone_member` to `true` only after the pool actually belongs to the
reward zone. The registry also supplies the network passphrase, RPC endpoint,
emitter, and backstop used by the keeper.

The script accepts either an existing Stellar CLI identity through
`BLNT_KEEPER_SOURCE_ACCOUNT` or an account file through
`BLNT_KEEPER_ACCOUNT_CONFIG`. The account-file format defines
`STELLAR_PUBLIC_KEY` and `STELLAR_SECRET_KEY`; the keeper validates the pair,
imports it into a temporary Stellar CLI configuration, and removes that
configuration on normal or trapped exit. `BLNT_V3_KEEPER_ACCOUNT_CONFIG` and
`BLEND_V3_KEEPER_ACCOUNT_CONFIG` remain compatibility aliases. The account
pays transaction fees for permissionless maintenance calls and does not need
the pool admin key. The optional `BLNT_KEEPER_EXPECTED_SOURCE_PUBLIC_KEY`
value makes the script reject a different public key before importing or using
the identity.

From a checkout of the keeper repository, preview a complete pass without
mutation, submit one pass, or run continuously:

```bash
BLNT_KEEPER_SOURCE_ACCOUNT=pool-keeper \
  ./scripts/v3-pool-keeper.sh plan

BLNT_KEEPER_SOURCE_ACCOUNT=pool-keeper \
  ./scripts/v3-pool-keeper.sh once

BLNT_KEEPER_SOURCE_ACCOUNT=pool-keeper \
  ./scripts/v3-pool-keeper.sh run
```

Alternatively, use the two-field account file directly:

```bash
BLNT_KEEPER_ACCOUNT_CONFIG="$HOME/mainnet.conf" \
  ./scripts/v3-pool-keeper.sh run
```

Use `BLNT_KEEPER_REGISTRY` to select a non-default registry.

## 10. Pre-activation checklist

Do not activate solely because deployment transactions succeeded. At minimum,
verify and record:

- [ ] The pool address is registered by the intended canonical factory.
- [ ] Admin, name, salt, oracle, tiers, access controller, and construction
      values match the reviewed manifest.
- [ ] The pool reports Setup status (`6`) before configuration.
- [ ] Every reserve token address, decimals, index, enabled state, factor,
      interest curve, supply cap, and oracle price matches the manifest.
- [ ] The oracle base, decimals, source design, current prices, and freshness
      are understood and monitored.
- [ ] Token issuer, clawback, authorization, upgrade, redemption, and
      counterparty risks are disclosed.
- [ ] Backstop tiers and current funding are disclosed, including the fact
      that V3 enforces no minimum activation value.
- [ ] Any operator-defined backstop funding target has been met, or the choice
      to launch without it has been explicitly approved.
- [ ] Permissioned-pool controller behavior and user offboarding paths have
      been tested, if applicable.
- [ ] The pool admin has arranged continuous auction coverage, including
      healthy and funded worker and filler accounts, supported assets,
      trustlines, collateral, RPC, persistence, alerts, and operational
      redundancy.
- [ ] The pool admin has arranged continuous keeper coverage when the pool
      uses a BLNT-bearing backstop asset or supports a clawbackable reserve.
      Applicable emissions, custody-loss reconciliation, custody-surplus gulp,
      and status-update paths have passed simulation and failure-recovery
      tests.
- [ ] Emergency admin transactions for On-Ice (`2`) and Admin Frozen (`4`)
      have been rehearsed without exposing admin credentials.
- [ ] The submitted `set_status(0)` simulation contains only the expected
      authorization and state changes.
- [ ] Deployment evidence and a public risk/configuration description are
      ready for publication.

## References

- [Composed BLNT V3 System Specification](SYSTEM_SPEC.md)
- [V2 System Specification](V2_SYSTEM_SPEC.md)
- [V3 System Specification](V3_SYSTEM_SPEC.md)
- [V2/V3 public API comparison](V2_V3_PUBLIC_API.md)
- [Fixed Pool V3 deployment record](../deployments/mainnet-v3-fixed-pool.json)
- [YieldBlent deployment record](../deployments/mainnet-v3-yieldblent-pool.json)
- [Auctioneer bot](https://github.com/BLNT-Protocol/auctioneer-bot)
- [BLNT V3 keeper repository](https://github.com/BLNT-Protocol/blnt-v3-keeper)
- [V3 pool keeper script](https://github.com/BLNT-Protocol/blnt-v3-keeper/blob/main/scripts/v3-pool-keeper.sh)
- [Mainnet keeper registry](https://github.com/BLNT-Protocol/blnt-v3-keeper/blob/main/deployments/mainnet-v3-keeper.json)
