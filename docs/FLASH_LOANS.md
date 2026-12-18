# BLNT V3 Flash-Loan Developer Guide

## Status and authority

This guide explains how to integrate with the deployed BLNT V3 `flash_loan`
entry point. It is non-normative and does not change contract behavior. The
composed [contract specification](SYSTEM_SPEC.md), deployed pool contracts,
and exact source remain authoritative. This is a contract-level integration.

## Execution model

A pool flash loan has three inputs:

- `from`: the authorized owner of the position temporarily receiving the
  liability;
- `flash_loan`: one receiver contract, reserve asset, and positive amount; and
- `requests`: the pool requests processed after the receiver callback.

The pool records the borrow liability, transfers the reserve asset to the
receiver, and calls:

```text
exec_op(from, asset, amount, 0)
```

The final argument is the protocol flash-loan fee, which is zero. The callback
may execute custom contract logic before returning enough of the borrowed
asset to `from` for the pool's allowance-based settlement. A conventional
flash loan includes a `Repay` request that clears the new liability in the same
atomic transaction. If any callback, transfer, authorization, permission,
utilization, health, or custody check fails, the complete transaction rolls
back.

The callback may leave some or all of the liability outstanding only when the
final position is sufficiently collateralized and healthy. Any remaining
liability is ordinary pool debt and accrues borrower interest. The flash-loan
liability is not separately identified from pre-existing debt in the same
reserve.

## Receiver ABI

The receiver must expose this function:

```rust
fn exec_op(env: Env, caller: Address, token: Address, amount: i128, fee: i128);
```

`caller` is the pool call's `from` position owner, not the pool contract
address. The owner must authorize both the top-level `flash_loan` call and the
nested callback. `token` is the borrowed reserve contract, `amount` uses that
token's base units, and the deployed BLNT V3 pools pass `fee = 0`.

## Minimal Rust receiver

The following receiver is intentionally simple: it restricts use to one owner,
checks the callback inputs, leaves a location for custom atomic logic, and then
returns the borrowed principal to the owner. The owner must separately approve
the pool to pull the bounded repayment amount.

`Cargo.toml`:

```toml
[package]
name = "blnt-flash-loan-receiver"
version = "0.1.0"
edition = "2021"
publish = false

[lib]
crate-type = ["cdylib", "rlib"]

[dependencies]
soroban-sdk = "=27.0.3"
```

`src/lib.rs`:

```rust
#![no_std]

use soroban_sdk::{contract, contractimpl, token, Address, Env, Symbol};

fn owner_key(env: &Env) -> Symbol {
    Symbol::new(env, "OWNER")
}

#[contract]
pub struct FlashLoanReceiver;

#[contractimpl]
impl FlashLoanReceiver {
    pub fn __constructor(env: Env, owner: Address) {
        env.storage().instance().set(&owner_key(&env), &owner);
    }

    pub fn exec_op(env: Env, caller: Address, token: Address, amount: i128, fee: i128) {
        let owner: Address = env
            .storage()
            .instance()
            .get(&owner_key(&env))
            .expect("receiver owner is not configured");

        assert!(caller == owner, "unexpected position owner");
        caller.require_auth();
        assert!(amount > 0, "amount must be positive");
        assert!(fee == 0, "unexpected protocol fee");

        // Execute custom atomic logic here. At the end of the callback the
        // receiver must hold enough of `token` to fund the intended repayment.

        token::TokenClient::new(&env, &token).transfer(
            &env.current_contract_address(),
            &caller,
            &amount,
        );
    }
}
```

The repository's [tested receiver](../mocks/moderc3156/src/lib.rs) uses the
same callback and return-to-`caller` pattern. A production receiver should keep
its authorization scope narrow, validate every external input, avoid retaining
unnecessary balances, and treat every contract invoked by its custom logic as
a dependency.

## Constructing the pool call

The pool ABI accepts one `FlashLoan` value and up to 60 accompanying requests.
Using the generated Rust pool client, the repayment portion is constructed as
follows:

```rust
use pool::{FlashLoan, PoolClient, Request, RequestType};
use soroban_sdk::{vec, Address, Env};

fn execute_flash_loan(
    env: &Env,
    pool: &Address,
    from: &Address,
    receiver: &Address,
    asset: &Address,
    amount: i128,
    repay_bound: i128,
) {
    let flash_loan = FlashLoan {
        contract: receiver.clone(),
        asset: asset.clone(),
        amount,
    };
    let requests = vec![
        env,
        Request {
            request_type: RequestType::Repay as u32,
            address: asset.clone(),
            amount: repay_bound,
        },
    ];

    PoolClient::new(env, pool).flash_loan(from, &flash_loan, &requests);
}
```

Before submitting this call, `from` must:

1. hold any repayment buffer not returned by the receiver;
2. approve the pool contract to transfer up to `repay_bound` of `asset`; and
3. authorize the simulated transaction, including the receiver callback.

`repay_bound` must be a finite positive amount. Do not use `i128::MAX` as a
repay-all sentinel. Estimate the live underlying debt, include a finite buffer
for accrual and dToken rounding, and refresh or simulate the transaction close
to submission. A repayment bound can differ from the exact amount ultimately
collected because liabilities use rounded dToken accounting; this rounding is
not a configured flash-loan fee.

The complete transaction should be simulated before signing. Simulation
reveals the required authorization tree, resource fee, current reserve state,
and whether the repayment allowance and balance are sufficient.

## Pool and reserve requirements

A successful flash loan requires all of the following:

- The asset is a configured reserve in the selected pool and borrowing is
  enabled for that reserve.
- The pool holds enough transferable reserve liquidity for the requested
  amount.
- Interim utilization remains below 100%, and the final transaction satisfies
  the configured maximum-utilization check.
- The pool and reserve statuses allow new borrowing, including the V3 minimum
  operational bToken exchange-rate guard.
- `from` authorizes the invocation and, for an access-controlled pool, has
  reserve-borrow permission.
- The receiver completes without a prohibited re-entrant pool call and returns
  enough value to support the accompanying requests.
- Exact reserve-token balance changes match the pool's expected custody deltas.
- The final position is healthy if any liability remains.

Available liquidity and reserve configuration are live pool state, not static
properties of this guide. Integrations should query and simulate against the
chosen pool immediately before submission.

## Fees and risks

BLNT V3 passes a zero protocol fee to the receiver. Stellar transaction and
resource fees still apply. The receiver's custom operations may also incur
swap fees, slippage, oracle risk, issuer restrictions, or fees imposed by
other contracts. A failed atomic transaction does not retain its intended
state changes but still consumes network resources.

Receiver code can lose funds or create debt if it mishandles authorization,
repayment bounds, token decimals, external calls, or residual balances. Build,
test, simulate, and independently review receiver contracts before using them
with mainnet liquidity.

## References

- [Inherited flash-loan behavior](V2_SYSTEM_SPEC.md#v2-lending-001-request-model)
- [V3 pool safety extensions](V3_SYSTEM_SPEC.md)
- [Pool entry point](../pool/src/contract.rs)
- [Pool flash-loan implementation](../pool/src/pool/submit.rs)
- [Flash-loan integration tests](../test-suites/tests/test_flashloan.rs)
- [Fixed Pool deployment](../deployments/mainnet-v3-fixed-pool.json)
- [YieldBlent Pool deployment](../deployments/mainnet-v3-yieldblent-pool.json)
