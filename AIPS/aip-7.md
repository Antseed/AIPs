---
aip: 7
title: Stake-Backed Usage Limit for Rewards
description: An optional policy that caps the points a seller pool earns per epoch at a set rate per ANTS of stake committed to it.
author: Shahaf Antwarg (@kotevcode)
discussions-to: https://github.com/Antseed/antseed/pull/1983
status: Draft
type: Standards Track
category: Contracts
created: 2026-12-07
requires: 2
---

## Abstract

Under [AIP-2](./aip-2.md) a seller pool's reward weight is its recognized usage
multiplied by its pool power. Nothing ties the two together: the usage a pool
is rewarded for has no relation to the stake committed behind it.

This AIP specifies `AntseedStakeBackedUsagePolicy`, an optional points
modifier. A pool earns at most `pointsPerAnts × committed stake` points per
epoch, where committed stake is the stake that stays in the pool for the next
10 epochs. Usage above the cap still settles and pays the seller; it earns no
points.

No existing contract changes. The policy is installed through a hook that
AIP-2 already defines.

**This AIP adds a mechanism to the toolbox; it does not schedule a change.**
Acceptance does not deploy or enable anything. See [Activation](#activation).

## Motivation

AIP-2 rewards usage weighted by pool power. That is simple and has worked for
bootstrapping. As usage grows, rewarded usage should grow with the stake
committed behind it. A cap per staked ANTS gives stake a clear role: it is the
capacity a pool has to earn usage rewards, and a seller that grows has a reason
to attract more of it.

The rule is general. It applies to every pool in the same way and needs no
judgement about any individual seller or buyer.

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be
interpreted as described in RFC 2119.

1 point is 1 micro-USDC of recognized usage, as in AIP-2.

`AntseedStakeBackedUsagePolicy` implements `IAntseedPointsModifier` and is
registered in `AntseedPointsPolicyRegistry`. On each settlement it receives
the seller and buyer points produced by the modifiers before it and returns
them unchanged, reduced, or zero. It MUST NOT increase points and MUST NOT
change pool weight.

### Setting

| Setting | Meaning |
|---|---|
| `pointsPerAnts` | Points a pool can earn per whole committed ANTS per epoch. 0 turns the policy off, and it starts at 0. |

The contract uses two-step ownership. A change applies to the next settlement
and emits an event.

### Committed stake

`COMMITMENT_EPOCHS` is 10. The committed stake of a pool in epoch `e` is the
lowest stake the pool has active in any epoch of the window:

```
committed stake(pool, e) = min over k in [0, COMMITMENT_EPOCHS] of stake active(pool, e + k)
```

Stake that ends within the window does not count, stake that has not activated
does not count, and a short burst of stake cannot fill a dip anywhere in the
window.

### Cap

```
cap(pool, e) = pointsPerAnts × committed stake(pool, e) / 1 ANTS
```

The cap is compared with the pool's booked seller points for the epoch
(`agentPoolPointsByEpoch`). Before the accounting's first rewarded epoch,
usage is booked under that epoch, and the policy reads it there.

On each settlement:

```
seller points = min(seller points, cap − booked points)
buyer points  = min(buyer points, seller points)
```

Once a pool reaches its cap, later settlements in the epoch earn nothing.
Buyer points never exceed the seller points of the same settlement, so the
buyer points booked with a pool stay within its cap too.

### Installation

The policy MUST be the last modifier in the registry: booked points are the
points after every modifier, and a modifier after the cap could raise them past
it. While enabled, the policy checks its place on every settlement and reverts
if it is not last. AIP-2 requires the accounting contract to skip the accrual
of a reverting policy, so a misordered registry books no points rather than
points past the cap.

### Failure behaviour

The policy does not catch errors. If a read it depends on reverts, the policy
reverts and the settlement earns no points. A broken dependency therefore costs
that settlement its points; it cannot move rewards between pools.

### Activation

This AIP separates acceptance from activation.

- Reaching Final means the design and the reference implementation are
  agreed. It does not deploy or enable the policy.
- The policy SHOULD be enabled when rewarded usage has drifted far from
  committed stake across pools.
- The value of `pointsPerAnts` is not part of this AIP. It MUST be announced
  together with the decision to enable, with the reasoning and the expected
  effect on existing pools, before the change is made.
- The policy can be turned off at any time by setting `pointsPerAnts` to 0.
  That restores AIP-2 behaviour from the next settlement.

## Rationale

### Why cap usage instead of changing the weight

Reward weight stays `usage × pool power`. Capping which usage counts keeps the
incentives of AIP-2 intact and adds the missing link between usage and stake.

### Why a window and not a snapshot

A cap on the stake active now could be met with stake locked for one epoch.
Requiring the stake to stay for the next 10 epochs makes the cap follow stake
committed to the seller. Taking the lowest figure over every epoch of the
window, not the smaller of two snapshots, stops stake active at one end of the
window from backing the other. Looking forward rather than back lets a new
seller with long-locked stake earn from the first epoch its stake is active.

### Why moves cannot double count

Moving stake takes effect from the next epoch. The moved position drops out of
the source pool's window at once and counts in the destination's only once it
is active there, so in no epoch does it back two pools.

### Why a set rate

A rate derived from the network's own figures needs bounds against feedback
and a way to see past the other modifiers. A set rate needs neither, and the
owner can adjust it as usage and stake change, under the conditions in
[Activation](#activation).

### Splitting across pools

The cap is linear in stake, so splitting a stake across pools gains nothing.

### Alternatives considered

- **A rate that follows the network.** Removes the upkeep of a set rate but
  adds bounds, a feedback loop and more to review. Can be proposed later.
- **A fee on moving or withdrawing stake.** Requires changes to the staking
  contracts. Out of scope for policies that have to be adoptable without a
  migration.
- **Relying on the existing modifiers alone.** Verification and wash-trading
  proofs act on specific sellers once evidence exists. They are
  complementary: this policy is a general rule that needs no evidence.
- **A cap on how much power one pool counts.** A separate mechanism with a
  different aim. It is proposed on its own in [AIP-8](./aip-8.md), and neither
  depends on the other.

## Backwards Compatibility

No existing contract changes. While the policy is not installed and turned
on, behaviour is exactly that of AIP-2.

With it on:

- a pool earns points for usage up to what its committed stake backs;
- a seller with no stake committed for the window earns no points.

Settlement, payouts and fees are not affected in any case.

## Test Cases

The reference implementation includes unit tests against stand-in contracts
and scenario tests against the real seller pools, seller registry, usage
accounting, points policy registry and verification policy. They cover:

- the cap as `pointsPerAnts × committed stake`, the room left, and nothing
  rewarded at the cap;
- stake ending inside the window, a short burst on top of committed stake, a
  dip inside the window, and stake that has not activated;
- a moved position counting in one pool at most;
- buyer points never above seller points, also over many settlements;
- the revert when the policy is not the last modifier;
- splitting a stake across pools giving the same total;
- usage booked before the first rewarded epoch;
- a verification bonus and penalty from an earlier modifier at the cap;
- owner-only settings and two-step ownership.

## Reference Implementation

[Antseed/antseed#1983](https://github.com/Antseed/antseed/pull/1983),
`packages/contracts/policies/AntseedStakeBackedUsagePolicy.sol` and its tests.

## Security Considerations

- **The cap bounds rewarded usage, not reward share.** A pool with a large
  committed stake still earns in proportion to usage × pool power on the
  usage its stake backs.
- **Scheduled stake can leave early.** Stake counted for later epochs of the
  window can still be withdrawn early, at the seller pools' early-exit slash.
- **Stake figures are pool totals.** Positions are not matched one by one,
  and a restaked reward carries its weight bonus into the figure.
- **Other pools' reward per point.** Budgets are shared by weight, so points a
  pool loses to the cap raise the value of every other pool's points.
- **Effect on existing participants.** A pool with usage far above what its
  stake backs earns less once the policy is enabled. This is why activation is
  conditional.
- **Mid-epoch changes.** A new rate applies from the next settlement, including
  to room for usage already booked in that epoch. Changes SHOULD be made at an
  epoch boundary.
- **Owner control.** The owner can enable, disable and change the rate. Every
  change emits an event, and the Activation section requires the value and
  reasoning to be published before a change.
- **No funds are held.** The policy holds no tokens and cannot move stake,
  deposits or rewards. Its only effect is on points credited for future
  settlements.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE).
