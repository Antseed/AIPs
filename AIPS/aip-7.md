---
aip: 7
title: Stake-Backed Usage Limit for Rewards
description: An optional policy that caps the points a seller pool earns per epoch at a set rate per ANTS of stake committed to it.
author: Shahaf Antwarg (@kotevcode)
discussions-to: https://github.com/Antseed/antseed/pull/1983
status: Last Call
last-call-deadline: 2026-12-21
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
modifier. A pool earns at most `pointsPerAnts × committed stake` seller points
per epoch, where committed stake is the stake active in the pool now with
more than 10 epochs of lock left. Usage above the cap still settles and pays the
seller; it earns no seller or staker points, and its buyers keep a set share
of their points.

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
| `buyerBpsAboveCap` | Share of buyer points kept above the pool's cap, in basis points, at most 10,000. It starts at 0. |

The contract uses two-step ownership. A change applies to the next settlement
and emits an event.

### Committed stake

`COMMITMENT_EPOCHS` is 10 and `MAX_STAKE_EPOCHS` is the seller pools' longest
lock, 104. Committed stake is meant to be the stake active in the pool in
epoch `e` with more than `COMMITMENT_EPOCHS` epochs of lock left. The pool's
totals do not show it directly, so the policy uses a lower bound read from two
totals for epoch `e` only:

```
P = pool power in e  (sum of stake × epochs of lock left)
S = stake active in e
committed stake(pool, e) = max(0, P − COMMITMENT_EPOCHS × S) / (MAX_STAKE_EPOCHS − COMMITMENT_EPOCHS)
```

Every position has between 1 and `MAX_STAKE_EPOCHS` epochs left, so a position
with `COMMITMENT_EPOCHS` or fewer left adds at most `COMMITMENT_EPOCHS` × its
stake to `P`, and any other at most `MAX_STAKE_EPOCHS` × its stake. The formula
is therefore never above the true figure.

- Stake at max lock counts in full; a shorter lock counts for the epochs it has
  left above the window.
- Stake with `COMMITMENT_EPOCHS` epochs or fewer left counts nothing, and
  lowers the figure.
- Stake that has not activated, and a position moving into the pool, are not
  active in `e` and count nothing.
- It needs no loop over epochs or positions.

### Cap

```
f              = what the modifiers before this one do to 1 seller point of the settlement
cap(pool, e)   = pointsPerAnts × committed stake(pool, e) / 1 ANTS × f
```

`f` is read by calling each modifier registered before this policy, in
registry order, with the settlement's channel, buyer and seller: the first
receives one unit of points on both sides, and each later one the previous
seller output on both sides. Only the seller output is kept. A modifier that
reverts on that probe counts as a factor of one, so it cannot void the
settlement. With no points policy installed, `f` is one and the cap applies.

The earlier modifiers MUST scale points in proportion, as the verification and
wash-trading policies do; one that adds or removes a fixed amount is read as
the factor it applies to one unit. A verification bonus therefore raises the
cap and a penalty lowers it, in the same proportion as the points, so both
still count at the cap; a modifier that zeroes a seller's points zeroes its
cap. If the probe gives zero while the real settlement's seller points reach
the cap nonzero, the probe is ignored.

The cap is compared with the pool's booked seller points for the epoch
(`agentPoolPointsByEpoch`). Committed stake is read for the epoch the usage
settles in. Before the accounting's first rewarded epoch, usage is booked
under that epoch, and the policy reads booked points there.

On each settlement:

```
eligible buyer points = min(buyer points, seller points)
seller points         = min(seller points, cap − booked points)
under cap             = min(eligible buyer points, seller points)
buyer points          = under cap + (eligible buyer points − under cap) × buyerBpsAboveCap / 10,000
```

Once a pool reaches its cap, later settlements in the epoch earn no seller or
staker points, and their buyers earn `buyerBpsAboveCap` of their points. A
buyer never earns on more than the settlement's seller points, so the buyer
points booked with a pool stay within its cap plus that share of the usage
above it.

### Installation

The policy applies only while it is the last modifier in the registry, since
booked points are the points after every modifier. Anywhere else, or when not
registered, it passes points through unchanged, as if off, until it is moved
back to the end. A wrong order leaves usage uncapped for that time; it never
stops points for every settlement.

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
- The values of `pointsPerAnts` and `buyerBpsAboveCap` are not part of this
  AIP. They MUST be announced together with the decision to enable, with the
  reasoning and the expected effect on existing pools, before the change is
  made.
- `buyerBpsAboveCap` SHOULD stay low enough that washing past the cap does not
  pay at the pool whose buyers earn most per dollar: the share times that
  pool's buyer reward per dollar SHOULD stay below the settlement fee.
- Since committed stake counts shorter locks for less than their stake,
  `pointsPerAnts` SHOULD be set with the pools' lock lengths in view.
- The policy can be turned off at any time by setting `pointsPerAnts` to 0.
  That restores AIP-2 behaviour from the next settlement.

## Rationale

### Why cap usage instead of changing the weight

Reward weight stays `usage × pool power`. Capping which usage counts keeps the
incentives of AIP-2 intact and adds the missing link between usage and stake.

### Why stake active now with lock left, and not a window

A cap on the stake active now could be met with stake locked for one epoch.
Counting only stake with more than 10 epochs of lock left makes the cap follow
stake committed to the seller.

An earlier draft took the lowest pool total over every epoch of a 10-epoch
window. Pool totals do not say which positions make them up, so stake expiring
in a pool could fill the current epoch while a position moving in filled the
rest: the moved position backed its old pool's cap and the new one's in the
same epoch. Counting only stake active now closes this, since a position is
active in one pool per epoch. The lower bound from power and active stake does
it from one epoch's totals, which the accounting has just read, so it costs
far less than reading every epoch of a window.

Looking forward rather than back lets a new seller with long-locked stake earn
from the first epoch its stake is active.

### Why moves cannot double count

Moving stake takes effect from the next epoch. In the current epoch the moved
position is active only in the source pool, so it counts there and nowhere
else; from the next epoch it counts only in the destination.

### Why buyers keep a share above the cap

A hard stop leaves real buyers of a pool at its cap with nothing, and a share
of zero makes no difference to a seller washing past its cap. A small share
keeps something for buyers while a seller washing with its own buyers pays the
settlement fee on all of the usage and earns the share on the buyer side only.
Seller and staker points above the cap stay zero.

### Why a set rate

A rate derived from the network's own figures needs bounds against feedback
and a way to see past the other modifiers. A set rate needs neither, and the
owner can adjust it as usage and stake change, under the conditions in
[Activation](#activation).

### Splitting across pools

The rate is the same per committed ANTS in every pool, so splitting stake
with the same locks across pools gains nothing.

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

- a pool earns seller and staker points for usage up to what its committed
  stake backs, and its buyers earn the set share above it;
- a seller with no stake committed for more than the window earns no points.

Settlement, payouts and fees are not affected in any case.

## Test Cases

The reference implementation includes unit tests against stand-in contracts
and scenario tests against the real seller pools, seller registry, usage
accounting, points policy registry and verification policy. They cover:

- the cap as `pointsPerAnts × committed stake`, the room left, and nothing
  rewarded at the cap but the buyer share;
- full credit at max lock, less for shorter locks, none with the window or
  less left, a short burst lowering the figure, and stake that has not
  activated;
- a moved position counting in one pool at most, including a move into a pool
  whose own stake expires that epoch;
- buyer points never above seller points up to the cap, and the buyer share
  above it;
- the earlier modifiers' factor scaling, chaining and zeroing the cap, and the
  cap stepping aside while it is not last;
- stake read for the settlement epoch before the first rewarded epoch;
- splitting a stake across pools giving the same total;
- usage booked before the first rewarded epoch;
- a verification bonus and penalty scaling the cap;
- owner-only settings and two-step ownership.

## Reference Implementation

[Antseed/antseed#1983](https://github.com/Antseed/antseed/pull/1983),
`packages/contracts/policies/AntseedStakeBackedUsagePolicy.sol` and its tests.

## Security Considerations

- **The cap bounds rewarded usage, not reward share.** A pool with a large
  committed stake still earns in proportion to usage × pool power on the
  usage its stake backs.
- **Order of modifiers.** Appending a modifier puts it after the cap, which
  turns the cap off until it is re-registered last. Registry changes SHOULD
  re-register the cap last in the same batch.
- **Earlier modifiers' factor.** If it changes for a seller within an epoch,
  the cap follows it for the rest of the epoch.
- **Committed stake can leave early.** Stake counted as committed can still be
  withdrawn early, at the seller pools' early-exit slash.
- **Stake figures are pool totals.** Positions are not matched one by one, so
  committed stake is a lower bound, and a restaked reward carries its weight
  bonus into the figure.
- **Mixed locks.** Committed stake is pool-wide, so a pool holding both short
  and long locks counts less than the same positions in separate pools.
  Splitting stake with the same locks gains nothing.
- **Short stake lowers a pool's figure.** Anyone can stake in a pool. Stake
  with `COMMITMENT_EPOCHS` epochs or fewer left lowers the pool's committed
  stake by at most 10/94 of itself while it is there.
- **Washing past the cap.** A seller washing past its cap pays the settlement
  fee and earns only the buyer share. It pays only if the share times the
  pool's buyer reward per dollar is above the fee, which bounds the share the
  owner should set.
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
