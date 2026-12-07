# BLNT Protocol Whitepaper

## BLNT V3 on Stellar

- **Document status:** Mainnet descriptive overview
- **Protocol version:** BLNT V3
- **Network:** Stellar public network
- **Revision date:** 2026-12-07

BLNT V3 is an immutable lending protocol derived from Blend and designed to
support both open cryptocurrency markets and markets involving real-world
assets. It is independently developed and is not an official Blend release.

This whitepaper is a non-normative explanation of the protocol. It does not
modify contract behavior, create a claim or redemption right, promise a return,
or constitute an independent security audit. The deployed contracts and
on-chain state are authoritative. The composed
[contract specification](SYSTEM_SPEC.md), exact source, and
[deployment records](../deployments/) provide the technical and evidentiary
detail behind this overview. If this document conflicts with those sources, it
must be corrected without changing the immutable BLNT V3 contracts.

## 1. Executive summary

BLNT V3 provides isolated lending markets in which users may supply assets,
post collateral, borrow, use flash loans, repay, liquidate unhealthy positions,
and participate in pool-specific loss protection. Each pool defines its own
reserves, oracle, risk parameters, administrator, optional access controller,
and immutable backstop-tier configuration.

The protocol extends the inherited Blend V2 design with:

- zero to three independently accounted backstop tiers and an explicit loss
  waterfall;
- support for canonical BLNT:XLM LP, BLNT:USDC LP, USDC, and XLM backstop
  assets;
- exact reserve-custody checks and permissionless loss reconciliation;
- explicit handling of reserve authorization and accounting-aware clawback;
- optional pool-local permissions and bounded user-exit mechanisms;
- an immutable 0.2% borrower-interest protocol fee used for permissionless
  BLNT buy-and-burn auctions;
- tier-aware BLNT emissions with conservation-oriented remainder accounting;
  and
- a permissionless, economically qualified path for a future protocol
  backstop to replace the current emissions recipient.

BLNT V3 has no protocol-wide administrator, token vote, upgrade proxy,
treasury, emergency override, or privileged WASM-replacement path. Pool-local
administrators retain bounded configuration and status controls, but they
cannot replace deployed code or redirect user assets. Material contract
changes require a separately identified successor version and migration path.

Immutability removes a class of administrator and upgrade risk, but it also
means a deployed defect cannot be patched in place. The V3-specific changes
have not undergone an independent security audit. Users must evaluate contract,
oracle, reserve-token, issuer, access-controller, liquidity, backstop, and
market risks before using a pool.

## 2. Motivation and design principles

Lending protocols coordinate suppliers seeking asset-denominated yield,
borrowers seeking liquidity, liquidators maintaining solvency, and backstop
depositors accepting tail risk. Markets involving tokenized real-world assets
add issuer permissions, clawback, transfer restrictions, external servicing,
and oracle dependencies that a lending protocol cannot safely ignore.

BLNT V3 is organized around six principles:

1. **Pool isolation.** A pool selects its own reserves and risk parameters;
   accounting and losses remain pool- and reserve-specific except where the
   shared backstop explicitly assigns capital to that pool.
2. **Explicit loss priority.** Immutable tier order discloses which backstop
   capital absorbs bad debt first, before any residual supplier loss.
3. **Observable custody integrity.** Reserve transfers must reconcile to exact
   balance changes, and a recognized custody deficit is attributed
   deterministically rather than hidden in later operations.
4. **Bounded local authority.** Pool administrators can operate their markets
   only through documented controls. No protocol-wide actor can rewrite every
   pool or replace the deployed contracts.
5. **Open verification.** Source pins, WASM hashes, constructor bindings,
   deployment transactions, and mainnet addresses are committed for
   independent review.
6. **Voluntary protocol succession.** A future implementation seeking to
   replace the BLNT emissions recipient must qualify through the emitter's
   public economic process rather than an administrator upgrade key.

These principles do not make every pool equally safe. BLNT V3 deliberately
allows pools with little backstop capital or no backstop tiers. Users must
evaluate each market rather than infer a protocol-wide minimum guarantee.

## 3. Protocol architecture

BLNT V3 separates responsibilities across a small set of contract roles:

| Component | Responsibility | Important boundary |
| --- | --- | --- |
| Pool factory | Deploys and registers pools with immutable pool WASM, tier configuration, and optional controller binding | Registration does not endorse a pool's assets, parameters, or operator |
| Lending pool | Accounts for reserves, positions, interest, health, liquidations, auctions, emissions, and pool status | Each pool has a bounded local administrator and trusts its configured oracle and reserves |
| Shared backstop | Holds pool-attributed tier capital, withdrawal queues, interest donations, loss draws, and depositor emissions | A pool may configure zero to three tiers; capital is isolated by pool and tier |
| BLNT emitter | Mints one BLNT per elapsed second to the current backstop and governs the public replacement process | It has no ongoing administrator and cannot change the emission rate |
| BLNT Stellar Asset Contract | Represents canonical BLNT | Its administrator is the emitter; the classic issuer account is locked |
| Canonical Comet V1.1 pools | Provide BLNT:USDC and BLNT:XLM LP tokens used by eligible backstop tiers | Their locked controllers prevent controller-only freezing or replacement |
| Backfill contracts | Account for immutable launch allocations, conversion reserves, and supplemental replacement claims | They cannot mint BLNT or change the core protocol contracts |
| Oracle and reserve contracts | Provide prices and token custody behavior to a particular pool | They are external dependencies with asset-specific trust and failure modes |

The factory and shared backstop give pools a common deployment and risk
accounting framework, but pools remain economically distinct. A reserve used
in one pool does not make every other pool responsible for its issuer,
liquidity, oracle, or losses.

## 4. Lending markets

### 4.1 Supply, collateral, and borrowing

Suppliers deposit reserve assets and receive internal bToken accounting claims.
Users may designate eligible supplied value as collateral and borrow other
configured reserves, creating dToken liabilities. Each reserve defines its
collateral factor, liability factor, utilization targets, interest curve,
supply cap, decimal scale, and enabled state.

Interest accrues through a utilization-responsive curve. Borrower debt grows
through the debt rate, while most interest increases the supplier exchange
rate. All position-changing requests are atomic: a failed transfer, health
check, limit, authorization, or custody reconciliation rolls back the complete
operation.

Oracle prices determine collateral value, liability value, health, liquidation
sizing, and several auction calculations. Oracle availability and correctness
are therefore critical pool-specific dependencies. Asset prices shown by an
interface do not replace the exact oracle values used by the contracts.

### 4.2 Zero-fee flash loans

Each lending pool exposes a developer-facing `flash_loan` entry point. An
authorized position owner specifies one configured reserve, an amount, a
receiver contract, and accompanying pool requests. The pool first records the
borrow liability, transfers the requested asset to the receiver, and calls
`exec_op(from, asset, amount, 0)`. The zero passed to the receiver is the
protocol flash-loan fee: BLNT V3 does not charge one. Stellar network resource
and transaction fees still apply, as may fees charged by contracts used during
the operation.

The receiver may execute custom contract logic before the accompanying requests
settle through the allowance path. A conventional flash loan repays the
liability during that same atomic transaction. The protocol also permits some
or all of it to remain as an ordinary liability, but only when the final
position is sufficiently collateralized and healthy; ordinary borrower
interest then applies. If a callback, transfer, authorization, permission,
utilization, status, health, or custody check fails, the entire operation rolls
back.

Flash-loan availability is pool- and reserve-specific. The reserve must allow
borrowing and have sufficient transferable liquidity, and the transaction must
satisfy its final utilization limit and every other pool check. In a pool with
an access controller, the position owner also needs reserve-borrow permission.
V3 applies the same bounded request count, exact token-balance reconciliation,
checked arithmetic, and reserve-safety rules to flash-loan submissions that it
applies to other position-changing operations. The
[flash-loan developer guide](FLASH_LOANS.md) provides the receiver ABI, a
working Rust receiver pattern, and integration requirements. The
[inherited lending specification](V2_SYSTEM_SPEC.md#v2-lending-001-request-model)
and [V3 safety extensions](V3_SYSTEM_SPEC.md) define the normative behavior.

### 4.3 Utilization and rate response

Utilization is calculated independently for each reserve. It compares current
borrower debt, including accrued interest, with the underlying value represented
by all supplier shares:

```text
utilization = min(100%, total borrower liabilities / total supplier claims)
```

The contract derives total borrower liabilities by multiplying aggregate
dTokens by the current debt exchange rate and rounding up. It derives total
supplier claims by multiplying aggregate bTokens by the current supplier
exchange rate and rounding down. The final seven-decimal ratio is also rounded
up; zero liabilities produce zero utilization. Utilization is therefore not the
ratio of debt to the pool contract's wallet balance. As utilization approaches
100%, the reserve has progressively less unborrowed liquidity available for
supplier withdrawals.

Each reserve has its own base rate, target utilization, rate increments,
maximum allowed utilization, and reactive rate modifier. The borrow rate uses
three piecewise utilization segments: through the target, between the target
and 95%, and above 95%. The configured increments determine the slope of each
segment and are not required to make every successive segment steeper. Time
spent above the target raises the modifier; time spent at positive utilization
below the target lowers it, within fixed bounds. At zero utilization, the
modifier remains frozen while the reserve update timestamp advances. Supplier
rates increase with the borrower rate and utilization but receive only the
interest remaining after the protocol fee and configured backstop take rate.

![Illustrative supplier and borrower APY curves as utilization rises](assets/whitepaper-usdc-utilization-apy.svg)

The graph illustrates the initial USDC rate parameters shared by the Fixed and
YieldBlent deployment records: 80% target utilization, 3% base rate, 4% first
slope, 12% second slope, a 1.0 rate modifier, a 20% backstop take rate, and the
immutable 0.2% protocol fee. It uses the client convention of daily compounding
for estimated borrower APY and weekly compounding for estimated supplier APY.
The curves exclude BLNT emissions, assume the inputs remain constant for a
year, and are illustrative rather than promised returns. Other reserves and
later valid configurations can produce different curves.

![Illustrative supplier and borrower APY curves from 95% to 100% utilization](assets/whitepaper-usdc-stress-apy.svg)

The stress-region graph uses a logarithmic APY axis because the configured
third slope makes the projected rates rise by orders of magnitude. Under the
same static assumptions, estimated borrower APY rises from approximately 20.9%
at 95% utilization to 17,202.7% at 100%, while estimated supplier APY rises
from approximately 15.5% to 5,288.6%. A borrow is rejected if its final
utilization would exceed the reserve's configured maximum. The Fixed pool's
initial USDC maximum is 90%, and YieldBlent's is 95%. A borrow ending exactly
at the applicable maximum passes this boundary check, subject to all other
checks. The Fixed pool therefore cannot enter the illustrated stress region
through a new borrow, while YieldBlent may accept one ending exactly at 95%
but not above it.

Supplier withdrawals use a separate liquidity boundary: they may raise
utilization above the borrowing maximum provided final utilization remains
below 100% and all other checks pass. Continued liability accrual or a
reduction in supplier claims can also raise utilization; supplier deposits and
borrower repayments reduce it. The extreme annualized projections are a
deterrent signal and are unlikely to remain constant for a full year.

### 4.4 Liquidation and bad debt

An unhealthy position may enter a permissionless user-liquidation auction.
The auction transfers a time-scaled combination of liabilities and collateral
to a filler under the inherited price curve. If liabilities remain after
collateral can no longer support ordinary liquidation, the pool may create a
bad-debt auction using its configured backstop waterfall.

If bad debt cannot be transferred to a filler and every usable configured tier
is exhausted, the remaining loss is applied to suppliers of the affected
reserve. Backstop capital reduces supplier exposure; it does not guarantee
that suppliers cannot lose principal.

### 4.5 Pool status and administration

Pool status restricts risk-increasing operations when queued backstop
withdrawals become large relative to transferable active backstop value.
Pool-local administrators may use only the statuses and configuration actions
defined by the contract, including delayed reserve changes outside initial
setup. Administrator authority does not include protocol-wide governance,
arbitrary custody, or contract replacement.

Unlike Blend V2, BLNT V3 has no mandatory minimum backstop-value threshold for
activation. A zero-tier pool is valid and sends terminal bad debt directly to
suppliers. Interfaces and users should disclose and inspect a pool's actual
tier funding rather than relying only on its status label.

## 5. Tiered backstop and loss allocation

Each pool permanently selects an ordered list of zero to three backstop tiers.
The allowed assets are canonical BLNT:XLM LP, canonical BLNT:USDC LP, USDC,
and XLM. The two BLNT-bearing LP assets may each appear at most once; plain
USDC or XLM may be repeated. Tier order determines loss priority, while a
separate immutable weight determines how the pool's backstop take-rate credit
is allocated among tiers.

Backstop deposits receive shares in one pool and tier. A share represents a
proportional accounting claim on that tier's token balance. Depositors may
queue shares for withdrawal under the inherited 17-day delay. Queued shares
remain exposed to tier gains and losses but do not earn BLNT depositor
emissions. A large queued proportion can place the pool on-ice or frozen and
restrict new risk.

Bad debt uses the configured tiers strictly in order:

```text
FirstLoss tier
-> SecondLoss tier
-> ThirdLoss tier
-> affected reserve suppliers
```

A new auction selects the first configured tier with positive transferable
assets and value. A later tier cannot be selected until every earlier tier has
no usable value. Loss selection and settlement are permissionless and
constrained by current transferable value, token authorization, and auction
rules. Repeating the same plain asset across tiers changes priority but does
not diversify its issuer or contract risk.

## 6. Interest, auctions, and BLNT buy-and-burn

Every positive borrower-interest accrual first reserves an immutable 0.2% as
protocol credit. With positive supplier shares, the pool then applies its
configured backstop take rate to the remaining interest, and suppliers receive
the residual. These are accounting allocations rather than immediate direct
payments.

Borrower interest uses a separate accounting base from the 70/30 BLNT emission
split described in Section 8.3:

```mermaid
flowchart TB
    gross_interest["Gross borrower interest"]
    gross_interest --> protocol_credit["0.2% protocol credit"]
    protocol_credit --> type_3["Type-3 auction"]
    type_3 --> burn["BLNT bid burned"]
    gross_interest --> remaining_interest["Interest remaining after protocol fee"]
    remaining_interest --> backstop_credit["Configured backstop take rate"]
    backstop_credit --> type_2["Type-2 auction"]
    type_2 --> donation["Tier-token bid donated"]
    remaining_interest --> supplier_interest["Supplier residual"]
```

The take rate is configured per pool. The diagram shows allocation paths, not
relative investment returns; realized results also depend on position size,
utilization, tier funding, auction settlement, losses, and BLNT market value.

BLNT V3 uses four auction categories:

| Type | Purpose | Economic exchange |
| ---: | --- | --- |
| 0 | User liquidation | A filler assumes a time-scaled liability lot and receives collateral |
| 1 | Bad debt | A filler assumes bad debt and receives assets drawn from the selected backstop tier |
| 2 | Backstop interest | A filler delivers the selected tier token and receives accrued reserve-asset take-rate credit; the realized tier-token bid is donated in full without minting shares |
| 3 | Protocol fee | A filler delivers raw BLNT and receives accrued reserve-asset protocol credit; the BLNT bid is burned atomically |

Type-3 auctions are the protocol's BLNT buy-and-burn mechanism. Their reserve
lot comes from the 0.2% protocol credit, and their base BLNT bid uses the
current reserve-implied price from the canonical 80:20 BLNT:USDC pool. Auction
fills, borrower activity, market pricing, and timing determine the realized
burn; there is no fixed burn schedule or guaranteed relationship between
emissions and burns.

Type-2 auctions instead realize the pool's backstop take rate. They appreciate
existing active and queued shares in the selected tier but do not burn BLNT or
grant new shares to the filler. For BLNT-bearing tiers, the required bid is the
corresponding canonical LP token rather than raw BLNT.

## 7. Real-world assets and permissioned pools

BLNT V3 accepts generic SEP-41 reserve contracts. This permits pools to include
tokenized real-world assets, but the protocol cannot remove their external
legal, issuer, custody, servicing, liquidity, or redemption risks.

A pool may bind one optional immutable access controller at deployment. The
controller can gate supply, borrowing, and backstop deposits for that pool.
Repayment, reserve and collateral withdrawal, claims, queueing, and matured
backstop withdrawal remain risk-reducing exits that do not require a new
positive permission. When a permission is affirmatively absent, bounded
forced-exit operations can return assets only to the affected user or create a
contract-defined borrower exit auction.

For clawbackable Stellar Asset Contract reserves, V3 includes an
accounting-aware clawback path. It requires the current reserve administrator,
removes the matching user supply accounting, verifies the exact custody change,
and cannot redirect value to an arbitrary caller. Reserve deauthorization is
handled as a reserve-local quarantine: liabilities remain valued and accrue
interest, while transfer-dependent operations fail until authorization is
restored.

Exact balance checks detect observable transfer discrepancies, including many
fee-on-transfer or rebasing behaviors. They cannot protect against a malicious
token that reports false balances consistently. Reserve code, upgrade
authority, issuer controls, oracle, and mutable dependencies remain part of
each pool's trust boundary.

## 8. BLNT utility and token economics

BLNT coordinates emissions, canonical liquidity, backstop incentives,
protocol-fee auctions, and future protocol replacement. Holding raw BLNT alone
does not create governance rights, a treasury claim, passive yield, or a fixed
return.

### 8.1 Utility

BLNT and its canonical LP tokens have distinct roles:

- raw BLNT supplies canonical BLNT:USDC and BLNT:XLM liquidity;
- canonical LP tokens may serve as pool backstop tiers;
- active shares in canonical BLNT-bearing tiers may earn compounded BLNT
  emissions;
- configured supply and borrow positions may earn directly claimable BLNT;
- type-3 auction fillers bid raw BLNT that is burned; and
- canonical BLNT:XLM LP is the initial designated asset used by the emitter's
  future-backstop qualification process.

### 8.2 Launch allocation

BLNT V3 used two fixed launch issuance operations totaling 152 million BLNT:

| Issuance | Amount | Purpose |
| --- | ---: | --- |
| Canonical liquidity premint | 2,000,000 BLNT | One million BLNT in each canonical Comet V1.1 pool |
| Initial emitter drop | 150,000,000 BLNT | Immutable ownership backfill, contributor grants, and legacy conversion reserve |

The 150-million-BLNT drop was divided into 74 million BLNT of pre-incident
ownership backfill, 25 million BLNT of contributor grants, and a 51-million-
BLNT legacy BLND conversion reserve. The separately deployed supplemental
lockup backfill reuses already-issued contributor-grant BLNT and does not add
to total supply.

The launch timestamp fixes the following UTC milestones:

| Milestone | Date and time (UTC) | Effect |
| --- | --- | --- |
| Ownership backfill fully vested | April 23, 2027 at 19:30:03 | The 180-day ownership allocations are fully vested; unclaimed allocations remain claimable |
| Legacy BLND conversion deadline | July 22, 2027 at 19:30:03 | New swaps fail at or after this timestamp; permissionless finalization can then burn the unused BLNT conversion reserve |
| Contributor grants and supplemental lockup backfill fully vested | October 20, 2027 at 19:30:03 | The 360-day allocations are fully vested. Original contributor grants remain claimable; supplemental claims are operationally intended to remain open, subject to the emergency custody-recovery mechanism described in the tokenomics overview |

### 8.3 Ongoing emissions

The emitter mints one BLNT per elapsed second when distribution is
checkpointed, corresponding to 86,400 BLNT per day or 31,536,000 BLNT per
365-day year. Each checkpoint divides emissions into:

- **70% for active backstop shares** in canonical BLNT-bearing tiers; and
- **30% for pool-configured supply and borrow positions.**

The emission split is independent of the borrower-interest allocations in
Section 6:

```mermaid
flowchart TB
    emission["1 BLNT per elapsed second"]
    emission --> backstop_emissions["70% backstop tranche"]
    backstop_emissions --> eligible_shares["Active, nonqueued eligible shares"]
    eligible_shares --> compounded_lp["Single-sided BLNT LP compounding"]
    emission --> pool_emissions["30% pool tranche"]
    pool_emissions --> pool_positions["Configured supply and borrow positions"]
    pool_positions --> direct_claims["Direct BLNT claims"]
```

Backstop claims perform a single-sided BLNT deposit into the originating
canonical Comet pool and credit the resulting LP shares to the same tier and
owner positions. Pool-position claims transfer accrued BLNT directly. Plain
USDC, plain XLM, queued shares, and raw BLNT holdings receive no backstop
emission weight.

The emission rate is fixed in token units, not as a percentage of supply.
Percentage inflation falls as supply grows, but the deployed emitter's absolute
issuance continues at one BLNT per second. A future backstop replacement cannot
change that rate. Burns can reduce outstanding supply, while claims and
conversions can move previously issued BLNT from escrow into circulation.

### 8.4 Supply and protocol succession

BLNT has no fixed maximum supply. Total supply equals cumulative issuance minus
all valid BLNT burns. Circulating supply additionally depends on an explicit
classification of unclaimed backfill, grants, conversion reserves,
supplemental claims, pending protocol distributions, and holder-accessible
positions.

The emitter retains a permissionless future-backstop replacement process. A
candidate must hold strictly more of the emitter's current designated token
than the incumbent and must declare the next comparison token that would apply
after a successful replacement. It must remain queued for 31 days and be
revalidated during a seven-day execution window. A successful future recipient
contract address may use at most one bounded drop with an aggregate ceiling of
50 million BLNT. The V3 migration-candidate implementation partitions that
allowance into at most 40 million BLNT for its immutable recipient list and at
most 10 million BLNT of migration backfill; the emitter itself does not require
that 40/10 partition from a successor implementation. No administrator can
bypass the replacement or aggregate-drop constraints. Replacing the emitter's
backstop recipient does not upgrade existing pools or automatically migrate
user positions; successor contracts and voluntary user movement remain
separate.

The complete issuance, allocation, utility, vesting, conversion, burn, and
supply-accounting rules are summarized in the
[BLNT tokenomics overview](TOKENOMICS.md).

## 9. Control, immutability, and incident response

The deployed pool, backstop, factory, and emitter cannot be patched in place.
Their source and dependency pins are frozen to the exact mainnet WASMs, and CI
verifies the rebuilt hashes of those four core workspace artifacts against the
deployment records. Supporting contracts and external dependencies have their
own deployment provenance, verification records, and authority models.

Immutability does not mean that every parameter is fixed. Pool-local
administrators retain the bounded operations exposed by the pool ABI, such as
two-step administrator transfer, permitted pool-parameter updates, delayed
reserve configuration, status selection, and supply/borrow emission weights.
Reserve issuers and optional access controllers retain their own external
authority. None of these roles is a protocol-wide BLNT governor.

If a critical issue is found, maintained interfaces and indexers can warn users
or stop constructing affected transactions, and a pool administrator may use
an existing bounded status where appropriate. Those actions cannot globally
pause permissionless on-chain calls. A durable contract correction requires a
separate successor deployment and voluntary migration, using the normal
emitter path only if that path remains trustworthy. The
[immutable deployment security response plan](IMMUTABLE_SECURITY_RESPONSE.md)
defines the complete coordination process.

## 10. Security model and material risks

BLNT V3 includes defenses for custody discrepancies, reserve deauthorization,
direct reserve loss, arithmetic overflow, rounding leakage, initialization
front-running, and future-migration token substitution. Those controls reduce
specific failure modes; they do not eliminate financial or technical risk.

| Risk | Why it matters |
| --- | --- |
| Immutable contract risk | A defect in deployed V3 code cannot be patched in place |
| Audit maturity | V3-specific changes have not undergone an independent security audit; inherited V2 reviews do not certify the V3 delta |
| Backstop insufficiency | Tiers may be lightly funded or absent, and residual bad debt can reduce supplier claims |
| Oracle risk | Incorrect, stale, or unavailable prices can block operations or produce incorrect health and auction outcomes |
| Reserve-token and issuer risk | Upgradeable, clawbackable, deauthorizable, rebasing, fee-charging, or dishonest assets can impair custody and exits |
| Access-controller risk | A permissioned pool depends on external controller correctness and availability for gated operations |
| Liquidity and auction risk | Withdrawals, liquidations, bad-debt transfers, and interest realization depend on available assets and willing fillers |
| Canonical Comet composition and pricing risk | Current Comet reserves determine tier valuation and the underlying-BLNT weights used to divide backstop emissions first among reward-zone pools and then among each pool's eligible BLNT-bearing tiers. Within a tier, users share the resulting emission stream in proportion to their active shares. Separately, the reserve-implied BLNT price, rather than a TWAP, anchors protocol-fee auctions. |
| Administrative configuration risk | Pool-local parameters, reserve choices, and emission weights can be poor without violating the protocol |
| BLNT economic risk | Fixed token issuance, vesting, conversions, market sales, liquidity depth, and future migration drops can dilute or pressure price |
| Runtime and storage risk | Stellar, Soroban, RPC, ledger limits, and contract-state expiration remain external operational dependencies |

Backfill claims may trigger Soroban storage rent when the contract's persistent
entries fall below their 90-day renewal threshold. The entries were initially
funded for 120 days and are extended to 180 days when renewed, so without
proactive maintenance the first claimant after roughly each subsequent 90-day
interval may bear the renewal cost. BLNT Protocol intends to monitor and
proactively extend these entries so that this recurring cost is not unexpectedly
imposed on a claimant. This is an operational mitigation rather than an on-chain
guarantee, and storage pricing may change.

Backstop positions may lose part or all of their tier value. Suppliers may lose
value after backstop exhaustion or reserve-custody loss. Borrowers may be
liquidated. Token values, interest rates, reward rates, and liquidity can change
rapidly. No displayed APR or historical result is a promised return.

The [V2/V3 safety and security comparison](V2_V3_SECURITY_COMPARISON.md)
provides a detailed account of improvements, inherited assumptions, expanded
attack surface, and audit limitations.

## 11. Canonical mainnet deployment

The following addresses identify the core BLNT V3 mainnet deployment. Pool-
specific reserves and their issuers remain separate dependencies recorded in
each pool's deployment registry.

| Component | Mainnet address | Evidence |
| --- | --- | --- |
| BLNT asset | `BLNT:GAP2ACGH3O6TRFAERGM4USJ6XWU3U2BFIK224JPV6NI3CUNEEEGTBTFB` | [Asset record](../deployments/mainnet-v3-token.json) |
| BLNT Stellar Asset Contract | `CCBNWP5L7ZSXA3DBWCMFAVKFVRW3ZHWO7B5J557W42O64DDZNPJP7VDS` | [Asset record](../deployments/mainnet-v3-token.json) |
| Emitter | `CDSO6FQSBJ3U3AJHBNNLHHKSMKTTDDN3GLGF3KZTMXBFV7SVB43ZJERT` | [Core record](../deployments/mainnet-v3-core.json) |
| Backfill contract | `CANIE64BDFKLHROLOIY2KTQVBWUZNUKZP75DLXC272QM7TIN5N3M4LVA` | [Core record](../deployments/mainnet-v3-core.json) |
| Supplemental lockup backfill | `CBNRUFL5KYTT7TQMYKRMHQU5KY4LDQEUVXLI6ECKJU7OJGHC3OLGJFBV` | [Supplemental record](../deployments/mainnet-v3-lockup-backfill.json) |
| Pool factory | `CAKLFWAHB2RIYRBSPUL6EH43AIQ5ILBEM7HTMWYSJRL7PHZQ676KMCV5` | [Core record](../deployments/mainnet-v3-core.json) |
| Shared backstop | `CAHCUKBPTW5DR5RNXOHCTJD5U76A6EEZXYZAQFRQEEQRXQ3CRUZ6Z3MO` | [Core record](../deployments/mainnet-v3-core.json) |
| BLNT:USDC Comet V1.1 LP | `CDQMIKIHKA5UY3FQJ2UDTLNX3GOPD3GPNZWSPTOBVOHEUMQJQXOPC7Y3` | [Canonical LP record](../deployments/mainnet-v3-comet.json) |
| BLNT:XLM Comet V1.1 LP | `CA5HX3D47PQZWC2E7VWXCKH4534P2NOJEOIXAWU47MI4QV2FQUYY3FLC` | [Canonical LP record](../deployments/mainnet-v3-comet.json) |
| Fixed Pool V3 | `CACSQWCMKG45TUHCQ3LXHOB7YEEJH4W376ZHQPXH2IZ3TE4NJHFZMCY7` | [Pool record](../deployments/mainnet-v3-fixed-pool.json) |
| YieldBlent Pool | `CAUTPSQDAJEUV5XEU3EXFVYRGDJLEJGVTFJCFZCSPTDCREAMZ573VF4D` | [Pool record](../deployments/mainnet-v3-yieldblent-pool.json) |

Deployment records include transaction hashes, timestamps, source commits,
artifact hashes, constructor bindings, and verification evidence. Explorer
pages and third-party interfaces are useful discovery tools but do not replace
the ledger or reproducible deployment records.

## 12. Documentation and independent verification

Review BLNT V3 through the following hierarchy:

1. [Contract specification index](SYSTEM_SPEC.md), which defines authority and
   inheritance between the V2 baseline and V3 changes.
2. [Frozen V2 behavioral specification](V2_SYSTEM_SPEC.md), which documents
   inherited behavior.
3. [V3 delta specification](V3_SYSTEM_SPEC.md), which defines additions,
   replacements, extensions, safety fixes, and approved exceptions.
4. [BLNT tokenomics overview](TOKENOMICS.md), which documents utility,
   allocations, emissions, burns, and supply accounting.
5. [Public API comparison](V2_V3_PUBLIC_API.md), which describes caller-visible
   interfaces and data shapes.
6. [V2/V3 security comparison](V2_V3_SECURITY_COMPARISON.md), which evaluates
   the V3 design against its inherited baseline without claiming an audit.
7. [Immutable security response plan](IMMUTABLE_SECURITY_RESPONSE.md), which
   defines response constraints for contracts that cannot be patched in place.
8. [Mainnet deployment records](../deployments/), which bind the documentation
   and source to specific public-network artifacts.

Independent verification should reproduce source and dependency pins, build
the optimized WASMs in the documented environment, compare their SHA-256
hashes with the committed mainnet manifest, inspect constructor arguments and
live contract state, and review every pool's reserve, oracle, issuer,
administrator, tier, funding, and optional controller configuration.

## 13. Conclusion

BLNT V3 combines isolated lending markets, configurable tiered loss protection,
RWA-aware controls, immutable deployments, and transparent BLNT incentives on
Stellar. It improves accounting integrity and failure containment relative to
its frozen Blend V2 baseline in specified areas while accepting greater
implementation complexity and more pool-specific configuration responsibility.

The protocol is designed to make authority, losses, incentives, and deployment
evidence explicit. It does not remove market risk, guarantee liquidity, insure
supplier or backstop capital, or promise that emissions will offset losses.
Users and integrators should treat the normative specifications, exact deployed
contracts, and current ledger state as the basis for every decision.
