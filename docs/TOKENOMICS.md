# BLNT Tokenomics

Status: Mainnet descriptive overview

BLNT is the seven-decimal emission and incentive asset used by BLNT V3. This
document summarizes its mainnet issuance, initial allocation, vesting,
conversion, ongoing distribution, and burn paths. It is a non-normative
explanation of deployed behavior; it does not create an allocation, claim,
redemption right, or promise of return.

The deployed contracts, on-chain state, canonical deployment records, and
normative specifications remain authoritative. If this overview conflicts
with them, it must be corrected without changing the immutable V3 contracts.

## 1. Asset and issuance control

The canonical mainnet asset is
[`BLNT:GAP2ACGH3O6TRFAERGM4USJ6XWU3U2BFIK224JPV6NI3CUNEEEGTBTFB`](https://stellar.expert/explorer/public/asset/BLNT-GAP2ACGH3O6TRFAERGM4USJ6XWU3U2BFIK224JPV6NI3CUNEEEGTBTFB).
Its Stellar Asset Contract is
[`CCBNWP5L7ZSXA3DBWCMFAVKFVRW3ZHWO7B5J557W42O64DDZNPJP7VDS`](https://stellar.expert/explorer/public/contract/CCBNWP5L7ZSXA3DBWCMFAVKFVRW3ZHWO7B5J557W42O64DDZNPJP7VDS).

The classic issuer account is permanently locked. The Stellar Asset Contract
administrator is the immutable V3 emitter
[`CDSO6FQSBJ3U3AJHBNNLHHKSMKTTDDN3GLGF3KZTMXBFV7SVB43ZJERT`](https://stellar.expert/explorer/public/contract/CDSO6FQSBJ3U3AJHBNNLHHKSMKTTDDN3GLGF3KZTMXBFV7SVB43ZJERT).
The emitter's one-time initializer was discarded after initialization. It has
no ongoing administrator, protocol treasury, discretionary mint function, or
privileged WASM-replacement path.

BLNT has no fixed maximum supply. New BLNT may enter supply only through the
deployed mechanisms described below:

1. the completed two-million-BLNT liquidity premint;
2. the completed 150-million-BLNT V3 launch drop;
3. ongoing emission at one BLNT per elapsed second; and
4. bounded one-time drops associated with a future qualified protocol
   replacement.

### 1.1 Issuance and allocation overview

The diagram distinguishes new BLNT issuance from allocations of BLNT that has
already been issued. In particular, the supplemental lockup backfill is funded
from the contributor-grant lane and is not an additional issuance source.

```mermaid
flowchart TB
    issuance["BLNT issuance"]

    issuance --> launch["Fixed launch issuance<br/>152,000,000 BLNT"]
    launch --> premint["Liquidity premint<br/>2,000,000 BLNT"]
    premint --> usdc_lp["Canonical BLNT:USDC liquidity<br/>1,000,000 BLNT"]
    premint --> xlm_lp["Canonical BLNT:XLM liquidity<br/>1,000,000 BLNT"]
    launch --> backfill["BLNT Backfill contract<br/>150,000,000 BLNT"]
    backfill --> ownership["Pre-incident ownership backfill<br/>74,000,000 BLNT"]
    backfill --> grants["Contributor grants<br/>25,000,000 BLNT"]
    backfill --> conversion["Legacy BLND conversion reserve<br/>51,000,000 BLNT"]
    grants --> yieldblox["YieldBlox DAO<br/>5,000,000 BLNT"]
    grants --> supplemental["Supplemental lockup backfill<br/>3,744,240.5803143 BLNT<br/>Not additional issuance"]
    grants --> contributors["BLNT Protocol contributors<br/>16,255,759.4196857 BLNT"]

    issuance --> ongoing["Ongoing emitter issuance<br/>1 BLNT per elapsed second"]
    ongoing --> backstop_tranche["70% backstop-depositor tranche"]
    ongoing --> pool_tranche["30% pool supply-and-borrow tranche"]

    issuance --> replacement["Qualified future recipient contract<br/>One-time aggregate ceiling: 50,000,000 BLNT"]
    replacement --> v3_split["V3 migration-candidate implementation"]
    v3_split --> recipient_drop["Recipient-list drop<br/>Up to 40,000,000 BLNT"]
    v3_split --> migration_backfill["Migration backfill<br/>Up to 10,000,000 BLNT"]

    conversion --> unused_conversion["Unused reserve after conversion deadline"]
    unused_conversion --> burns["BLNT burned"]
    protocol_fees["Protocol-fee auction<br/>BLNT bids"] --> burns
```

The [mainnet token record](../deployments/mainnet-v3-token.json) captures the
issuer lock, administrator handoff, premint, and transaction evidence. The
[core deployment record](../deployments/mainnet-v3-core.json) captures the
emitter, initial drop, allocations, and deployed artifacts.

## 2. Launch issuance and 150-million-BLNT backfill allocation

BLNT V3 used two fixed launch issuance operations totaling 152 million BLNT,
separate from ordinary ongoing emissions:

| Issuance | Amount | Purpose |
| --- | ---: | --- |
| Liquidity premint | 2,000,000 BLNT | Seed the BLNT side of the two canonical Comet V1.1 pools |
| Initial emitter drop | 150,000,000 BLNT | Fund the immutable backfill, contributor-grant, and legacy-conversion lanes |

The two-million-BLNT premint funded exactly one million BLNT in canonical
BLNT:USDC and one million BLNT in canonical BLNT:XLM. It was not an additional
backfill or contributor allocation. The pool addresses, initialization
balances, LP supply, locked controller, and deployment transactions are
recorded in
[`deployments/mainnet-v3-comet.json`](../deployments/mainnet-v3-comet.json).

The complete 150-million-BLNT launch allocation was minted once to the
immutable backfill contract
[`CANIE64BDFKLHROLOIY2KTQVBWUZNUKZP75DLXC272QM7TIN5N3M4LVA`](https://stellar.expert/explorer/public/contract/CANIE64BDFKLHROLOIY2KTQVBWUZNUKZP75DLXC272QM7TIN5N3M4LVA).
The term "150-million-BLNT backfill allocation" refers to custody by that
contract, not to 150 million BLNT of claimant backfill. The contract divided
the amount into three non-overlapping lanes, of which 74 million BLNT was the
pre-incident ownership backfill:

| Lane | Amount | Share of launch drop | Rules |
| --- | ---: | ---: | --- |
| Pre-incident ownership backfill | 74,000,000 BLNT | 49.3333% | 434 immutable allocations; linear vesting over 180 days; claims do not expire |
| Contributor grants | 25,000,000 BLNT | 16.6667% | Three immutable allocations; linear vesting over 360 days |
| Legacy BLND conversion reserve | 51,000,000 BLNT | 34.0000% | One BLNT for each legacy BLND transferred and burned; available for 270 days, or approximately nine months |

The three lanes sum exactly to 150 million BLNT. Vesting changes when an
allocation becomes claimable; it does not mint additional BLNT. All 150
million BLNT were already held by the backfill contract after the launch drop.

Across the complete 152-million-BLNT fixed launch issuance, the two-million-
BLNT liquidity premint represents 1.3158%, the 74-million-BLNT ownership
backfill 48.6842%, the 25-million-BLNT contributor grants 16.4474%, and the
51-million-BLNT conversion reserve 33.5526%. These percentages describe only
the fixed launch issuance; ongoing emissions and any future migration drop do
not retain those percentages.

### 2.1 Pre-incident ownership backfill

The 74-million-BLNT backfill was allocated proportionally across 423 accounts
and 11 contracts with positive attributed pre-incident BLND:USDC Comet LP
ownership. Deterministic largest-remainder rounding preserved the exact
74-million-BLNT total. Each claimant may claim cumulative vested BLNT to the
same immutable address, and repeated claims do not increase the allocation.

The economic objective was to give those LP owners approximately one BLNT for
each unit of underlying BLND attributable to their pre-incident LP ownership.
Because each CPAL share represented the same pro-rata claim on pool reserves,
the immutable manifest used each owner's flattened CPAL-equivalent ownership
as its distribution weight. Individual amounts were scaled to the fixed
74-million-BLNT aggregate and then reconciled exactly through deterministic
largest-remainder rounding. This was a token-unit replacement objective, not
a guarantee of equal dollar value, LP market value, or investment return.

The
[pre-incident ownership snapshot](https://github.com/BLNT-Protocol/blnt-v3-migration/blob/main/comet_cpal_flattened_ownership_before_41c898a1.csv)
and the derived
[immutable allocation manifest](https://github.com/BLNT-Protocol/blnt-backfill-contract/blob/main/allocations/comet_cpal_backfill.json)
are public.

### 2.2 Contributor grants

The complete 25-million-BLNT grant lane consists of three immutable
allocations. The committed deployment record publishes their count, aggregate,
and manifest digest. The constructor arguments and on-chain contract state are
public, while the repository does not duplicate the recipient manifest. Of the
25 million BLNT reserved for contributor grants, 5 million BLNT was reserved
for YieldBlox DAO and 3,744,240.5803143 BLNT was reserved for the supplemental
lockup backfill described below. The remaining 16,255,759.4196857 BLNT was
reserved for BLNT Protocol contributors.

### 2.3 Legacy BLND conversion

The 51-million-BLNT conversion reserve gives the broader ecosystem of legacy
BLND holders an optional path to participate in BLNT during the 270-day,
approximately nine-month conversion window. For each authorized unit of
transferable legacy BLND, the contract receives and burns that BLND and sends
the same token-unit amount of pre-funded BLNT back to the holder.

Conversion does not traverse or modify a holder's legacy V1/V2 lending,
backstop, or emission position. It changes the holder and circulating
availability of already-issued BLNT but does not mint new BLNT. After the
conversion period, a permissionless finalization burns the unused BLNT
conversion reserve while preserving outstanding backfill and grant claims.

The public
[BLNT V3 Token and Emitter Transition Specification](https://github.com/BLNT-Protocol/blnt-v3-migration/blob/main/docs/MIGRATION_PROTOCOL_SPEC.md)
documents the allocation derivation, vesting, conversion, and launch process.

## 3. Supplemental lockup backfill

The separately deployed lockup-backfill contract
[`CBNRUFL5KYTT7TQMYKRMHQU5KY4LDQEUVXLI6ECKJU7OJGHC3OLGJFBV`](https://stellar.expert/explorer/public/contract/CBNRUFL5KYTT7TQMYKRMHQU5KY4LDQEUVXLI6ECKJU7OJGHC3OLGJFBV)
records four immutable replacement allocations totaling
3,744,240.5803143 BLNT. They address pre-incident Blend lockup ownership that
was inaccessible from or omitted by the original claimant manifest.

This supplemental amount must not be added to the launch issuance totals. The
contract has no mint authority and does not modify the original 74-million-
BLNT backfill. Its 3,744,240.5803143 BLNT allocation came from BLNT already
issued through the contributor-grant lane, separately from the 5 million BLNT
designated for YieldBlox DAO. It therefore does not represent additional
issuance or a fourth lane of the launch drop. Direct voluntary funding is also
permitted. Its vesting uses the original 360-day contributor-grant epoch rather
than starting a new issuance schedule.

The exact beneficiaries, allocations, contract bindings, artifact provenance,
and deployment transaction are recorded in
[`deployments/mainnet-v3-lockup-backfill.json`](../deployments/mainnet-v3-lockup-backfill.json).
The separate contract's
[system specification](https://github.com/BLNT-Protocol/blnt-lockup-backfill-contract/blob/main/docs/SYSTEM_SPEC.md)
defines its funding and claim behavior.

Supplemental claims do not expire merely because time passes and are
operationally intended to remain open. The immutable owner nevertheless has an
owner-authorized `expire_claims` safety mechanism that permanently closes the
claims and refunds all remaining BLNT custody to that owner. This mechanism
exists to prevent tokens from becoming stranded in the contract and is not
intended for normal operation.

## 4. BLNT utility

BLNT utility comes from specific protocol operations. Holding raw BLNT alone
does not earn borrower interest, emissions, backstop shares, or governance
rights.

| Utility | Asset used or received | How it works |
| --- | --- | --- |
| Canonical liquidity | BLNT | BLNT is paired in the canonical 80:20 BLNT:USDC and BLNT:XLM Comet V1.1 pools. Liquidity providers receive the corresponding LP token. |
| Backstop participation | Canonical BLNT:USDC or BLNT:XLM LP token | A configured pool may accept either LP token as a backstop tier. Depositors receive tier shares, participate in that tier's interest gains, and bear its position in the bad-debt waterfall. |
| Borrower-interest realization | Configured tier token | Pool take-rate credit is sold through type-2 interest auctions. A filler delivers the selected tier token, and the complete bid is donated to that tier without minting new shares. For a BLNT-bearing tier, the bid asset is its LP token rather than raw BLNT. |
| Backstop emissions | BLNT compounded into a canonical LP tier | Active, nonqueued shares in canonical BLNT-bearing tiers may earn the 70% backstop emission tranche. A successful claim joins BLNT into the originating LP and credits additional active shares. |
| Supply and borrow emissions | BLNT | Pool administrators may configure eligible supplier and borrower positions to share the 30% pool emission tranche. Authorized claims pay the accrued BLNT. |
| Protocol-fee auction bidding | BLNT | A type-3 auction filler bids raw BLNT for accrued reserve-asset protocol credit. The exact BLNT bid is burned atomically. |
| Protocol-replacement qualification | Current emitter-designated comparison token | A candidate backstop must satisfy the emitter's strict designated-token balance comparison and queue rules. The initial comparison token is canonical BLNT:XLM LP; each successful replacement installs its candidate-declared comparison token for subsequent qualifications. |

The diagram distinguishes raw BLNT, canonical BLNT-bearing LP tokens, and
backstop shares. Its arrows show permitted utility paths, not guaranteed
eligibility, liquidity, or returns.

```mermaid
flowchart TB
    raw["Raw BLNT"]

    raw --> pair["Pair with USDC or XLM"]
    pair --> lp["Canonical BLNT-bearing LP token"]
    lp --> backstop["Deposit into a configured backstop tier"]
    backstop --> shares["Tier shares"]
    shares --> interest["Potential realized borrower-interest gains"]
    shares --> losses["Bad-debt, queue, LP-composition,<br/>and market-risk exposure"]
    shares --> eligible["Eligible active, nonqueued shares"]
    eligible --> compounded["BLNT emissions compounded into the originating LP<br/>and credited as additional active shares"]

    lp --> designated["Initial comparison token:<br/>canonical BLNT:XLM LP"]
    designated --> replacement["Protocol-replacement qualification<br/>successful replacement installs its declared comparison token"]

    raw --> fee_bid["Type-3 protocol-fee auction bid"]
    fee_bid --> burned["BLNT bid burned"]
    fee_bid --> reserve_lot["Reserve-asset lot received by filler"]

    pool_position["Configured supplier or borrower position"] --> direct_claim["Direct raw-BLNT emission claim"]

    raw --> passive["Held outside an eligible position"]
    passive --> no_rights["No automatic yield, governance,<br/>or treasury right"]
```

### 4.1 Liquidity and backstop participation

The two canonical Comet V1.1 LP tokens are distinct assets from raw BLNT. A
holder may contribute BLNT and the paired asset to obtain LP tokens, and a
pool may configure those LP tokens as first-, second-, or third-loss backstop
tiers. The resulting tier shares represent an accounting claim on that tier,
not on a protocol treasury.

Backstop capital can appreciate through realized borrower-interest take rate
and BLNT emissions, but it is also exposed to bad-debt losses, queue delays,
LP composition changes, and market risk. Interest-auction bids are donated to
the selected tier, so they increase value attributable to existing active and
queued shares rather than granting the filler new backstop shares.

### 4.2 Emission claims

BLNT-bearing backstop tiers and configured pool supply or borrow positions use
different claim paths. Backstop emission claims compound into the originating
canonical LP tier. Pool supply and borrow claims transfer accrued BLNT under
the pool's configured emission program. Raw BLNT held outside an eligible
position receives neither path automatically.

### 4.3 Auction participation and BLNT burning

Raw BLNT is the required bid asset for type-3 protocol-fee auctions. The
filler receives the time-scaled reserve-asset lot and the pool burns the exact
BLNT bid. A type-1 bad-debt filler instead assumes debt positions and receives
the selected tier asset. A type-2 interest-auction filler delivers the
selected tier asset and receives reserve assets. A BLNT-bearing LP may
therefore participate as a tier asset, but raw BLNT is not the universal bid
asset for every auction type.

### 4.4 No governance or passive-yield right

BLNT V3 has no protocol-wide governance, token vote, treasury claim, or
token-holder administrator. Pool-local administrators retain only the bounded
controls defined by the specifications, independently of BLNT balances. No
fixed yield follows from holding BLNT; realized results depend on the specific
liquidity, backstop, lending, borrowing, or auction position and its risks.

## 5. Ongoing emissions

After initialization, the emitter mints one BLNT per elapsed second to the
current protocol backstop when distribution is checkpointed. This corresponds
to a nominal schedule of:

| Period | Gross BLNT emission |
| --- | ---: |
| One day | 86,400 BLNT |
| 365 days | 31,536,000 BLNT |

Checkpoint timing may delay accounting or claims, but it does not change the
one-BLNT-per-second gross rate for elapsed eligible time. Emission allocation
uses exact integer accounting and carries rounding remainders forward.

Each distribution checkpoint divides BLNT into two protocol tranches:

| Tranche | Share | Nominal amount per day | Eligibility |
| --- | ---: | ---: | --- |
| Backstop-depositor tranche | 70% | 60,480 BLNT | Active, nonqueued shares in canonical BLNT:USDC or BLNT:XLM backstop tiers |
| Pool supply-and-borrow tranche | 30% | 25,920 BLNT | Pool-admin-configured eligible supply and borrow positions |

Both tranches are allocated among the maximum-30-pool reward zone according
to each pool's eligible underlying BLNT weight. Plain USDC, plain XLM, queued
backstop shares, and raw token transfers receive no backstop emission weight.
A pool without a canonical BLNT-bearing tier has zero reward-zone weight.

The pool tranche is distributed according to each pool's configured relative
supply and borrow weights. A market, reserve, or user is not guaranteed an
allocation, and a displayed emission APR is not a promised return. Backstop
claims compound earned BLNT into the originating canonical LP tier rather than
paying unrelated tiers.

The exact reward-zone, carry, streaming, index, and claim rules are defined in
[V3 specification section 6](V3_SYSTEM_SPEC.md#6-blnt-emissions--extended)
together with the inherited rules in
[V2 specification section 7](V2_SYSTEM_SPEC.md#7-blnd-emissions).

## 6. Future protocol-replacement drops

The emitter retains the permissionless, economically qualified backstop-
replacement mechanism described by the V3 specification. A candidate qualifies
by holding strictly more of the emitter's current designated token than the
incumbent and declares the next comparison token that would govern a later
replacement. A successful replacement does not change the one-BLNT-per-second
emission rate. Each recipient contract address may use the drop at most once
while selected, with an emitter-enforced aggregate ceiling of 50 million BLNT.

The V3 migration-candidate implementation further partitions that allowance
as:

- at most 40 million BLNT for its immutable recipient list; plus
- at most 10 million BLNT of migration backfill;
- with a combined ceiling of 50 million BLNT for that recipient contract.

The 40/10 partition is a V3 backstop implementation policy, not an additional
emitter invariant. A successor implementation may partition its one-time drop
differently, but the immutable emitter still enforces the 50-million-BLNT
aggregate ceiling.

The queue, strict current-designated-token balance comparison, 31-day waiting
period, finalization window, and candidate revalidation constrain replacement.
No administrator can bypass that process or create an alternate emitter drop
path.

## 7. BLNT burn paths

BLNT V3 includes two protocol-defined BLNT supply-reduction mechanisms:

1. **Protocol-fee auctions.** Each pool reserves 0.2% of positive gross
   borrower interest as protocol credit before applying its pool take rate.
   A permissionless auction sells accrued reserve assets for BLNT and burns
   the exact BLNT bid. The burn rate therefore depends on borrower interest,
   accrued credit, auction creation, bids, and settlement rather than a fixed
   schedule.
2. **Expired conversion reserve.** After the 270-day legacy-conversion period,
   the backfill contract burns any unused portion of the 51-million-BLNT
   reserve. BLNT already transferred through successful conversions is not
   burned by that finalization.

A successful legacy conversion separately burns the received legacy BLND. It
does not burn the BLNT paid to the converter and must not be counted as a BLNT
supply reduction.

The two mechanisms above are the protocol-defined BLNT burn paths. Separately,
a BLNT holder may authorize the Stellar Asset Contract to burn BLNT from that
holder's own balance. Any such voluntary holder burn also reduces total supply,
even though it is not a protocol-fee-auction or conversion-reserve burn.

## 8. Supply accounting

### 8.1 Total supply

For this overview, `total supply` means BLNT that has been issued and has not
been burned. At any ledger, cumulative BLNT minted can be described as:

```text
2,000,000 liquidity premint
+ 150,000,000 initial V3 drop
+ cumulative one-BLNT-per-second emitter distributions
+ any completed future protocol-replacement drops
```

Total BLNT supply at that ledger is:

```text
cumulative BLNT minted
- cumulative BLNT burned through all valid burn paths
```

Cumulative burns therefore include protocol-fee-auction burns, any unused
conversion reserve burned after finalization, voluntary holder-authorized
Stellar Asset Contract burns, and any other ledger operation that permanently
destroys BLNT. A total-supply calculation must derive the complete burn total
from ledger history rather than summing only the two protocol-defined burn
categories.

Moving already-issued BLNT among the backfill contract, supplemental lockup-
backfill contract, wallets, liquidity pools, backstop positions, or other
contracts does not change total supply. In particular, the supplemental
lockup backfill is funded from the original contributor-grant allocation and
must not be added to minted supply a second time. A successful legacy
conversion burns BLND rather than BLNT, so it also does not reduce BLNT total
supply.

### 8.2 Circulating supply

Circulating supply is a classification within total supply, not a separate
mint or an immutable contract field. Under this overview's conservative
convention, BLNT enters circulation after it leaves issuance or distribution
escrow and becomes controlled by a holder or deployed in a holder-accessible
market or protocol position.

The 150-million-BLNT initial drop did not all enter circulation when minted:
backfill and grant amounts enter under this convention as they are claimed,
while conversion-reserve BLNT enters as successful conversions transfer it to
holders. Any unused conversion reserve instead leaves total supply when it is
burned at finalization.

At a specific ledger, circulating supply can be calculated as:

```text
total BLNT supply
- BLNT still held by the original backfill contract for unclaimed backfill,
  contributor-grant, and active conversion-reserve obligations
- BLNT held by the supplemental lockup-backfill contract for unclaimed
  replacement allocations
- minted BLNT still held by protocol contracts pending distribution
- any other specifically identified balance that remains programmatically
  unavailable for circulation
```

Under this convention, vested but unclaimed backfill or grant BLNT remains
noncirculating until it is transferred out of the distribution contract.
Claimed BLNT held in a wallet counts as circulating. BLNT held in canonical
liquidity-pool reserves or compounded into holder backstop positions also
counts as circulating because it has already left issuance escrow and is
economically deployed. Emissions increase total supply when minted; they enter
circulating supply when transferred to or compounded for eligible positions.

For this reason, this document does not publish a static "circulating supply"
number. A current report should identify its ledger, enumerate every excluded
contract balance, and state whether claimable-but-unclaimed emissions are
treated as circulating. Data providers using a different convention should
publish that difference. Current minted, burned, contract-custodied, vested,
claimable, and holder balances must be derived from current on-chain state;
allocation totals must not be added to supply when they merely subdivide BLNT
that was already minted.

## 9. Verification sources

Use these sources to verify the summary independently:

- [BLNT asset deployment record](../deployments/mainnet-v3-token.json)
- [Canonical Comet V1.1 deployment record](../deployments/mainnet-v3-comet.json)
- [Core V3 and initial-allocation deployment record](../deployments/mainnet-v3-core.json)
- [Supplemental lockup-backfill deployment record](../deployments/mainnet-v3-lockup-backfill.json)
- [BLNT V3 specification](V3_SYSTEM_SPEC.md)
- [Inherited V2 specification](V2_SYSTEM_SPEC.md)
- [Token and emitter transition specification](https://github.com/BLNT-Protocol/blnt-v3-migration/blob/main/docs/MIGRATION_PROTOCOL_SPEC.md)

The deployment records pin transaction hashes, contract addresses, source
commits, and artifact hashes. Explorer presentation and indexing are useful
review aids but do not replace the underlying ledger or the reproducible
deployment evidence.
