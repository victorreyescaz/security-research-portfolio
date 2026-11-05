# HC-SRC-005 - The No-Commission Staking Benefit Was Never Applied To Commission Payments

| | |
|---|---|
| **Severity** | Medium |
| **Status** | Resolved, closed |
| **Class** | Rule exposed by one module and never consumed by the module it governs |
| **Contracts** | `CommissionSystem`, `StakingContract` |
| **Reported** | 2026-08-12 |
| **Resolved** | 2026-10-20 |

## Summary

Staking 100,000 `$HACK` for a year buys a benefit, no commission on platform
transactions. `StakingContract` implements the whole lifecycle of that benefit,
activation, deactivation and loss when the backing stake is withdrawn, and
exposes the result:

```solidity
function hasNoCommission(address user_) external view returns (bool) {
    if (!noCommissionActive[user_]) return false;

    uint256 idx = noCommissionStakeIndex[user_];
    if (idx >= userStakes[user_].length) return false;

    Stake storage s = userStakes[user_][idx];
    return s.active && s.amount >= NO_COMMISSION_THRESHOLD && s.duration >= ONE_YEAR;
}
```

`CommissionSystem`, the contract that charges the commission, never asked. It
held no reference to `StakingContract`, and `collectCommission()` computed and
transferred the fee unconditionally:

```solidity
uint256 commissionAmount = (grossAmount_ * commissionBps) / BPS_DENOMINATOR;
netAmount = grossAmount_ - commissionAmount;

totalCommissionsCollected += commissionAmount;

// Comisión -> tesorería
bool successFee = hackToken.transferFrom(payer_, treasury, commissionAmount);
```

## Evidence

- `StakingContract.hasNoCommission()` returned the benefit's state, and nothing in the codebase called it.
- `CommissionSystem` imported no staking interface and stored no staking address.
- `collectCommission()` had a single path, which charged `commissionBps` to every payer.

## Proof of concept

`testCommissionIsChargedDespiteNoCommissionBenefit()` in
[`code/test/exploits/HC-SRC-005.t.sol`](../code/test/exploits/HC-SRC-005.t.sol).
A user stakes 100,000 `$HACK` for a year, waits it out and activates the
benefit. `hasNoCommission(user)` returns `true`. The same user then pays 1,000
`$HACK` through `CommissionSystem`. Against the vulnerable code, the treasury
received 50 `$HACK`, the full 5%.

```text
[PASS] testCommissionIsChargedDespiteNoCommissionBenefit() (gas: 7740375)
```

Run against `c7803c0`, the last commit before the fix.

## Impact

A user who met every condition of the benefit, and locked 100,000 `$HACK` for a
year to do it, paid the same commission as everyone else. The staking side
reported the benefit as active, so a frontend reading it would have told the
user they were exempt while every payment charged them.

Rated Medium because the loss is bounded and nobody can trigger it against
someone else. It is a tokenomics promise that the contracts did not keep, on a
mechanism users pay for in locked capital. At the time of the review no
contract in the codebase called `collectCommission()` yet, so the overcharge
would have started with the first integration rather than being live.

## Root cause

The benefit was split across two modules and only one of them was written.
`StakingContract` decided who was exempt, `CommissionSystem` decided what to
charge, and the connection between them was left to a future integration that
nothing in the code required. Each contract was correct on its own terms, and
their tests passed, because neither had a test that crossed the boundary.

## Recommendation

Give `CommissionSystem` a reference to the staking contract, check
`hasNoCommission(payer_)` in `collectCommission()`, and record the waiver in an
event.

The original recommendation also said to set the commission to zero and
transfer the full amount to the payee. The remediation found that step to be
wrong, as explained below.

## Resolution

`CommissionSystem` now checks the benefit on the payer, as recommended, but the
waiver was applied differently from the recommendation's last step.

The commission is part of the gross amount the payer transfers. On a 1,000
`$HACK` payment at 5%, the payer pays 1,000, the treasury receives 50 and the
payee 950. Setting the commission to zero and sending the full 1,000 to the
payee would leave the payer paying exactly what they paid before, and hand the
50 to the payee. The benefit would land on the wrong party. The client
confirmed that the exemption belongs to whoever pays.

With the fix, an exempt payer transfers only the net amount, the payee receives
the same 950 it would receive without the exemption, and the treasury receives
nothing:

```solidity
(bool exempt, bool checked) = _checkExemption(payer_);
if (!checked) emit ExemptionCheckFailed(evidenceId_, payer_);

if (exempt) {
    // El pagador con exención no paga la comisión. El beneficiario
    // recibe el mismo neto que sin exención.
    bool successWaived = hackToken.transferFrom(payer_, payee_, netAmount);
    if (!successWaived) revert TransferFailed();

    emit CommissionCollected(evidenceId_, payer_, grossAmount_, 0, reason_);
    emit CommissionWaived(evidenceId_, payer_, commissionAmount);
    return netAmount;
}
```

The staking contract is a required constructor argument, with an admin-only
`setStakingContract()`. It was not made optional, because an unset source would
stop applying the exemption without any error. `previewCommissionFor(payer,
gross)` returns what a given payer would pay and what the payee would receive,
since the existing `previewCommission(gross)` does not know who pays.

The one-to-one sessions of mechanism 12 were listed in the contract's
documentation as a future caller. The client confirmed they carry no commission
and their payment happens off-chain, so the reference was removed.

### What the client's review added

**A failing exemption check no longer blocks payments.** Calling the staking
contract puts an external call on the payment path, so a source that reverts
or burns its gas would have stopped every commission payment. The check is now
a capped `staticcall`, and its answer only counts if it is exactly one word
holding 0 or 1:

```solidity
function _checkExemption(address payer_) internal view returns (bool exempt, bool checked) {
    (bool success, bytes memory data) = address(stakingContract).staticcall{ gas: EXEMPTION_CHECK_GAS }(
        abi.encodeCall(IStakingContract.hasNoCommission, (payer_))
    );

    if (!success || data.length != 32) return (false, false);

    uint256 result = abi.decode(data, (uint256));
    if (result > 1) return (false, false);
    return (result == 1, true);
}
```

Any other outcome charges the normal commission and emits
`ExemptionCheckFailed`. The check fails closed: a broken source neither stops
payments nor exempts anyone. A try/catch was not used because it does not catch
a call to an address without code, or return data that fails to decode.

A guard on the gas left after the call was considered and dropped. Under the
63/64 rule, a caller who starves the check so that it fails leaves too little
gas to finish the payment, and the transaction reverts anyway. A mutation that
removed the guard survived every test, and two fuzz tests over the
transaction's gas now hold the property in its place.

**The staking source must be a contract.** The setter already rejected the
zero address. It now rejects any address without code, in the constructor too,
because an EOA would never answer and would leave every payer without the
exemption.

**One record per payment.** A waived payment emits `CommissionCollected` with a
commission of zero and `CommissionWaived` alongside it. The documentation now
states which one an indexer counts: `CommissionCollected`, one per evidence id,
with `CommissionWaived` as a complement rather than a second transaction.

The review also asked for the remaining rules to be written down. The NatSpec
states that the exemption is checked on `payer_` and not on `msg.sender`, and
what the benefit requires: a matured one-year stake of at least 100,000
`$HACK`, activated explicitly. Since the stake must mature before activation,
staking, paying without commission and withdrawing in a single transaction is
not possible.

**Fixed in**: `7c72fd3`, `298dfc9`, `66e42bb`, `eca7be6`, `9636189`.

## Verification

### The proof of concept

The fix added the staking contract to the constructor, so the original exploit
no longer compiles. It was adapted to the new constructor and now asserts the
safe behaviour: with the benefit active, the treasury receives nothing and the
payee the usual 950. The original form and its passing transcript are recorded
in the test file itself.

It joins HC-SRC-001 and HC-SRC-003 as an exploit that had to change shape
rather than one that still fails today, which is a weaker form of evidence and
is stated as such.

### 24 regression tests, three of them fuzz runs

`CommissionSystemHCSRC005Test.t.sol` covers the fix itself: an eligible payer
pays no commission while the payee receives the same net amount, an ineligible
payer pays the configured rate, the commission returns when the benefit is
deactivated or its backing stake is withdrawn, the waiver is recorded, the
preview reflects it, and the staking source is admin-only and never the zero
address.

The review's additions have their own:

| Area | What the tests hold in place |
|---|---|
| A failing source | one that reverts, burns all its gas, returns no data or returns a value that is not a bool charges the normal commission and emits `ExemptionCheckFailed`, in the payment and in the preview |
| Low gas | two fuzz runs over the gas given to the call: with too little it may revert, but a payment or preview that completes never charges an exempt payer the commission |
| The source | the constructor and the setter reject an EOA |
| Who is exempt | the caller's exemption does not exempt the payer, and the payer's applies whoever the caller is |
| Timing | staking and paying in the same block charges the commission, and the stake cannot be withdrawn |
| Events | a waived payment emits exactly one `CommissionCollected` |
| Amounts | a fuzz run over gross amounts up to 5,000 `$HACK` and every rate the contract accepts: the payee's net is identical on both paths, rounding included, and the payer and the treasury move by exactly the expected amounts |
| One-to-one sessions | a full `MentorshipSessions` flow moves no balances and emits no commission or token events |

`testFuzz_HCSRC005_NetIsIdenticalOnBothPaths` carries the finding's central
claim, that the benefit changes what the payer pays and nothing else. Mutation
checks confirm the tests reach what they guard: reverting to a direct call to
`hasNoCommission()`, checking `msg.sender` instead of the payer, or sending the
gross amount on the exempt path each makes them fail.

## Residual risk

A profile blocked under HC-SRC-002 cannot activate the benefit, but one that
already had it active keeps it while blocked. Whether a sanction should also
remove the exemption is a product decision, not part of this fix.

Replacing the staking source grants or removes exemptions at once. That is the
same power the admin already holds over the treasury and the commission rate,
and it relies on the admin being the deployment multisig. Moving the admin
setters behind a two-step admin transfer and a timelock was proposed to the
client for every contract at once, before mainnet, rather than for this setter
alone.
