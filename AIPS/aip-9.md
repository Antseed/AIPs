---
aip: 9
title: Flat Buyer Reward Weight
description: A second version of the stake-backed usage policy that books a buyer with the same reward weight at every seller pool at or above a set weight.
author: Shahaf Antwarg (@kotevcode)
discussions-to: https://github.com/Antseed/antseed/pull/2279
status: Last Call
last-call-deadline: 2027-01-12
type: Standards Track
category: Contracts
created: 2026-12-29
requires: 2, 7
---

## Abstract

Under [AIP-2](./aip-2.md) a buyer's reward for a settlement is weighted by the
pool power of the seller pool that served it. The same usage earns a buyer
more at a pool with more stake, by the ratio of the two pools' power.

This AIP specifies `AntseedStakeBackedUsagePolicyV2`, a second version of the
policy of [AIP-7](./aip-7.md). It keeps that policy's usage limit unchanged and
adds one setting, `buyerReferenceWeight`. With it set, a buyer is booked with
the same weight at every pool whose weight is at or above the reference.
Seller points, staker rewards, the usage limit and pool weight do not depend
on it. A pool's buyers earn the flat weight on the usage its committed stake
backs, and the share AIP-7 already defines above that.

No existing contract changes. The new policy replaces the first version in the
points policy registry, through the hook AIP-2 defines.

**This AIP adds a mechanism to the toolbox; it does not schedule a change.**
Acceptance does not deploy or enable anything. See [Activation](#activation).

## Motivation

Pool power is the right weight for a seller and its stakers: it is their stake
and their lock. A buyer has neither. Weighting the buyer by the pool's power
pays the buyer for a property of the seller, and it has two effects.

- A buyer who cares about rewards picks the pool with the most stake, whatever
  the service. Usage follows stake, and a seller with a better service and less
  stake cannot bring buyers on equal terms.
- Stake and usage feed each other in one pool. [AIP-8](./aip-8.md) limits the
  power a pool counts, but below that ceiling the buyer reward still differs
  between pools by the full ratio of their power.

With a flat weight a buyer earns the same wherever it buys, and chooses a
seller on service and price. Stake keeps its role on the seller side: it sets
the seller's and stakers' share, and through the usage limit it sets how much
usage a pool's buyers are rewarded for.

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be
interpreted as described in RFC 2119.

1 point is 1 micro-USDC of recognized usage, as in AIP-2.

`AntseedStakeBackedUsagePolicyV2` implements `IAntseedPointsModifier` and is
registered in `AntseedPointsPolicyRegistry` in place of
`AntseedStakeBackedUsagePolicy`. The two MUST NOT be registered together.

### The usage limit

Committed stake, the cap, the factor read from earlier modifiers, the
settlement rule, installation as the last modifier and failure behaviour are
those of AIP-7 and are not restated here. With no reference set, the policy
MUST return, for every settlement, the seller and buyer points the first
version returns with the same settings.

### Buyer points

AIP-7 gives, for a settlement, the seller points and the buyer points after
the cap. Call the buyer points `B`. For a settlement in epoch `e`:

```
R = buyerReferenceWeight in e
w = the weight the accounting books this settlement with

buyer points = B                    when R is 0 or w is at or below R
buyer points = floor(B × R / w)     when w is above R
```

The accounting multiplies buyer points by `w`, so above the reference the
buyer is booked with `B × R` less a remainder smaller than `w`. The buyer
weight per point is then the same at every pool above the reference, up to
that rounding. A pool at or below the reference books its buyers with its own
weight, as in AIP-2.

- The cap MUST be applied first, to the points as they arrive, and the result
  scaled after. A settlement that crosses the cap is split at the cap: the
  part under it keeps the flat weight in full and the part above keeps
  `buyerBpsAboveCap` of it.
- The policy MUST return the same seller points with and without a reference,
  and MUST NOT return more buyer points with a reference than without.
- `w` is the pool's power for the epoch the usage is booked under, after the
  accounting's pool weight policy if one is set. The policy MUST read it the
  way the accounting does, so that with AIP-8 enabled `w` is the counted
  power.
- If the pool weight policy cannot be read from the policy's own address, the
  pool's raw power is used in its place, so the settlement keeps its seller
  points.
- Modifiers registered before the policy act first, on both sides. A
  verification bonus or penalty, or a wash-trading proof, therefore still
  raises, lowers or removes the buyer points of that seller's buyers. The flat
  weight removes the effect of stake on a buyer's reward, not the effect of
  what is known about the seller.
- While the policy is off (`pointsPerAnts` is 0) or is not the last modifier,
  it passes points through unchanged and the reference has no effect. Setting
  `pointsPerAnts` to 0 therefore also turns the flat buyer weight off, from
  the next settlement and inside an epoch. The flat weight is not meant to run
  without the usage limit.

### Settings

| Setting | Meaning |
|---|---|
| `pointsPerAnts` | As in AIP-7. At most 64 bits. |
| `buyerBpsAboveCap` | As in AIP-7. |
| `commitmentEpochs` | The window of AIP-7's committed stake, 10 when deployed. At most 16 bits. |
| `buyerReferenceWeight` | The pool weight above which buyers are booked alike. It is given in the units of pool power, ANTS wei × epochs of lock left, and MUST be a multiple of 10^18 (a whole number of ANTS × epochs) no greater than (2^48 − 1) × 10^18; other values are rejected. 0 books buyers with each pool's own weight, and it starts at 0. |

The first three apply to the next settlement, as in AIP-7.
`buyerReferenceWeight` applies from the next epoch, so an epoch's buyers are
weighted by one reference. A second change in the same epoch replaces the
first. Every change emits an event with the epoch it applies from, and
`buyerReferenceWeight(epoch)` returns the reference for a given epoch, the
next one included, so a scheduled change can be read before it applies. The
contract uses two-step ownership.

Usage settled before the accounting's first rewarded epoch is all booked under
that one epoch; settlements made under different references can share it.

### Rounding

Buyer points are whole numbers and no remainder is carried between
settlements. Above the reference, a settlement's booked buyer weight falls
short of `B × R` by less than `w`, and its buyer points are zero when
`B × R` is below `w`. Seller points are not rounded by the reference.

### Activation

This AIP separates acceptance from activation.

- Reaching Final means the design and the reference implementation are agreed.
  It does not deploy the policy, replace the first version or set a reference.
- Replacing the first version SHOULD be done in one batch that removes it and
  registers the second version last, with the same `pointsPerAnts`,
  `buyerBpsAboveCap` and `commitmentEpochs`. The pool's cap and the points
  booked against it are then unchanged by the replacement.
- The value of `buyerReferenceWeight` is not part of this AIP. It MUST be
  announced together with the decision to set it, with the reasoning and the
  expected effect on the buyers of existing pools, before the change is made.
- `buyerReferenceWeight` SHOULD be low enough that the pools buyers use are at
  or above it, and high enough that rounding stays small against the
  settlements of the pool with the most weight. The announcement MUST give
  the ratio of the largest pool's weight to the reference, next to the sizes
  of recent settlements at that pool (the smallest tenth and the median), so
  the buyer credit lost to rounding can be judged.
- AIP-7 advises keeping `buyerBpsAboveCap` low enough that washing past a cap
  does not pay. With a reference set, that test applies at every pool above
  it, at the flat buyer reward per dollar. It MUST be worked out again and
  published with the announcement.
- Anything that presents buyer points as usage SHOULD be changed before a
  reference is set. See [Backwards Compatibility](#backwards-compatibility).
- Setting `buyerReferenceWeight` to 0 restores AIP-7 behaviour from the next
  epoch.

## Rationale

### Why scale buyer points and not the weight

The accounting applies one pool weight to both sides of a settlement, and that
weight is what sellers and stakers are paid on. A pool weight policy cannot
tell the sides apart. A points modifier can: it lowers the buyer points by the
factor that the accounting's multiplication then restores to the reference.
Nothing in the accounting or the reward contracts changes.

### Why inside the usage limit and not a separate modifier

A separate modifier registered before the usage limit was built and measured
first. It has two costs.

- The usage limit compares a settlement's buyer points with the room left
  under the pool's cap. Buyer points that an earlier modifier has already
  scaled down fit in that room even when the settlement is far larger than it,
  so the settlement that crosses a cap would keep full buyer credit past it.
  Working the cap out first and scaling after removes this, and that order is
  only possible inside the policy that holds the cap.
- The usage limit calls every earlier modifier a second time to read its
  seller factor, so a separate modifier runs twice per settlement. In the
  reference implementation's measurements it adds about 15% to the gas of
  booking a settlement; the second version with a reference set adds under
  0.5%, and with none it costs slightly less than the first version.

AIP-7 is Final and its policy is not changed. The second version is a new
contract that implements AIP-7's rules and this AIP's.

### Why scale down to a reference and not up to the largest pool

Booking every buyer with the weight of the largest pool would need buyer
points to rise, by a factor that depends on another pool and moves through the
epoch. Points modifiers do not increase points. Scaling down to a set
reference keeps that rule, and the result is the same: reward shares depend on
the ratio between buyers' weights, not on their size.

### Why a reference weight and not fully flat

A reference of zero weight is not possible: the factor has to leave a whole
number of points per settlement. A low reference gives the same result for
every pool buyers use. Pools below it keep the weight they have today, so a
pool with almost no stake does not earn its buyers the full reward.

### Why the usage limit comes first

A flat buyer reward with no limit would pay the same for usage at a pool with
little stake as at one with much. AIP-7 ties the usage a pool's buyers are
rewarded for to the stake committed to it. The buyer reward a pool can carry
in an epoch is then in proportion to its committed stake, at every pool alike,
and splitting stake across pools gains nothing.

### Alternatives considered

- **A narrower band.** Capping the ratio between the best and worst pool
  instead of removing it. It keeps part of the pull toward the pool with the
  most stake.
- **A cap on one pool's share of all rewarded usage.** It bounds concentration
  directly, but it makes a pool's limit depend on the others' during the epoch.
  It can be proposed on its own.
- **A separate buyer weight in the accounting.** The direct design, and the
  right one if the accounting is replaced: buyer points would stay equal to
  usage. It needs a new accounting contract and a migration; this AIP needs
  neither.

## Backwards Compatibility

No existing contract changes. The first version of the policy stays deployed
and is replaced in the registry, not modified. With no reference set,
behaviour is exactly that of AIP-7.

AIP-2 states that buyer rewards are weighted by the pool power of the seller
pool that served the buyer. The accounting still books them that way. With a
reference set, the buyer points it books at a pool above the reference are
lowered by the same factor, so the pool's power no longer changes the buyer's
reward. This is the intended change, and it applies only while a reference is
set.

With a reference set:

- **Buyer points are no longer usage.** A buyer's points at a pool above the
  reference are lower than its usage in micro-USDC. Usage is the raw points of
  each accrual event; rewards are paid on weighted buyer points.
- **Buyer rewards move.** A buyer's share of the buyer budget moves from
  buyers of the pools with the most power to buyers of the others.
- **Epoch volume can fall.** A reward controller that sizes an epoch's budgets
  from the larger of total buyer and total seller points sees a lower buyer
  total. Where buyer points were the larger total, the budgets fall. The buyer
  total can still be the larger one when buyers keep points far above a cap;
  the reference puts no bound on it.
- **Settings are narrower** than the first version's, as listed under
  [Settings](#settings).

Seller-operator and staker reward shares, settlement, payouts and fees are not
affected in any case.

## Test Cases

The reference implementation includes unit tests against stand-in contracts
and scenario tests against the real emissions gate, seller pools, usage
accounting, usage rewards and points policy registry. They cover:

- every test of the first version, run unchanged against the second;
- for any stake, lock, booked usage, points, buyer share, window and earlier
  factor: the same seller points, buyer points, cap and committed stake as the
  first version with no reference, and exactly the first version's buyer
  points times `R / w` with one (fuzz tests);
- the same pending and minted buyer reward for the same usage at two pools
  whose power differs a hundredfold;
- a pool below, at and just above the reference;
- seller points, pool weights and seller rewards unchanged by the reference;
- usage above a cap keeping the share of the flat weight, and a settlement
  that crosses a cap being split at it;
- the weight read through a pool weight policy, with the arguments the
  accounting uses, and for the booking epoch before the first rewarded epoch;
- rounding: booked weight never above the exact figure and short of it by less
  than one pool weight (fuzz test), and the largest weights and points;
- a change applying from the next epoch, a second change replacing it, and a
  cleared reference;
- the epoch budgets with and without a reference, where seller points and
  where buyer points are the larger total;
- replacing a registered first version that has usage booked against a cap;
- bounds, owner-only settings and two-step ownership.

## Reference Implementation

[Antseed/antseed#2279](https://github.com/Antseed/antseed/pull/2279),
`packages/contracts/policies/AntseedStakeBackedUsagePolicyV2.sol` and its tests.

## Security Considerations

- **Buyer rewards at small pools rise.** A seller washing with its own buyers
  earns the buyer side at the same rate as any other pool, where today a pool
  with little power earns little. The usage limit bounds it: the flat weight
  is paid in full only on usage the pool's committed stake backs, and stake
  committed for that purpose is locked. Verification and wash-trading proofs
  act on specific sellers.
- **The reward no longer moves usage between pools.** A buyer has no reward
  reason to leave a pool with much usage, or to join one. How usage spreads
  across sellers is then set by service, price and each pool's usage limit.
- **The share above the cap.** AIP-7 advises keeping `buyerBpsAboveCap` low
  enough that washing past a cap does not pay at the pool whose buyers earn
  most per dollar. With a reference set, every pool above it is that pool.
- **Rounding.** A settlement's buyer credit only ever rounds down. A seller
  that settles in very small amounts lowers its own buyers' rewards and gains
  nothing.
- **The pool weight is read twice.** The accounting and the policy each ask
  the pool weight policy. That policy must return the same weight to both for
  the same pool, epoch and power, as AIP-8's does.
- **A replaced contract.** The second version takes over the usage limit of a
  live policy. The reference implementation runs the first version's whole
  test suite against it and compares the two on random inputs.
- **Per-account cap.** AIP-2 caps one buyer at a share of the buyer budget.
  That cap is per address and is not changed here.
- **Effect on existing participants.** Buyers of the pools with the most power
  earn less once a reference is set, and buyers elsewhere earn more. This is
  why activation is conditional and the value is announced first.
- **Owner control.** The owner can set and change the reference. A change
  applies from the next epoch and emits an event.
- **No funds are held.** The policy holds no tokens and cannot move stake,
  deposits or rewards. Its only effect is on points credited for future
  settlements.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE).
