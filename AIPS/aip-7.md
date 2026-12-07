---
aip: 7
title: Stake-Backed Usage Limit for Rewards
description: An optional policy that keeps the usage a seller pool is rewarded for in proportion to its committed stake, with an optional rule that favours buyers who use several sellers.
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
is rewarded for has no relation to the stake committed behind it, and the
network has few settings with which to balance rewards as it grows.

This AIP specifies `AntseedStakeBackedUsagePolicy`, an optional points
modifier that adds two balancing mechanisms:

1. **Pool limit.** A pool is rewarded for at most `capacity × committed stake`
   points per epoch. Capacity follows the network's own rewarded usage per
   committed ANTS in the previous epoch. Usage above the limit still settles
   and pays the seller; it earns no points.
2. **Other-sellers rule (off by default).** A buyer's rewarded points with one
   pool may not exceed a multiple of its rewarded points with all other pools,
   plus a free allowance.

The policy changes no existing contract. It is registered in the points policy
registry and then enabled by its own owner.

**This AIP adds a mechanism to the toolbox; it does not schedule a change.**
It is proposed and reviewed now so that the network has it ready when reward
distribution needs balancing. Acceptance of this AIP does not deploy or enable
anything. See [Activation](#activation).

## Motivation

AIP-2 rewards usage weighted by pool power. That is simple and has worked for
bootstrapping. As usage and stake grow, three things become worth normalizing:

- **Usage and stake should grow together.** Today a pool's rewarded usage is
  unrelated to the stake committed behind it. A pool can be rewarded for many
  times the network's usage per staked ANTS, or for a small fraction of it.
  Keeping rewarded usage in proportion to committed stake gives stake a clear
  role: it is the capacity a pool has to earn usage rewards, and a seller that
  grows has a reason to attract more of it.
- **Rewards should be stable and predictable.** A large swing in one pool's
  usage moves every other pool's share of the epoch. A limit that follows the
  network's own average dampens those swings, so stakers and sellers can form
  a reasonable expectation of what an epoch will pay.
- **The network needs more settings.** The current reward path has few
  parameters, and changing its shape means replacing a contract. A policy in
  the modifier registry adds a small set of bounded settings (a capacity
  multiple, a commitment period, and an optional rule for how buyer usage is
  spread across sellers) that can be tuned or switched off without a
  migration.

The mechanism is general and rule-based. It applies to every pool in the same
way and needs no judgement about any individual seller or buyer.

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be
interpreted as described in RFC 2119.

### Overview

`AntseedStakeBackedUsagePolicy` implements `IAntseedPointsModifier` and is
registered in `AntseedPointsPolicyRegistry`. On each settlement it receives
the seller and buyer points produced by the modifiers before it and returns
them unchanged, reduced, or zero. It MUST NOT increase points and MUST NOT
change pool weight.

1 point is 1 micro-USDC of recognized usage, as in AIP-2.

### Settings

| Setting | Meaning | Bounds |
|---|---|---|
| `enabled` | Turns the policy on or off. | Starts off. |
| `capacityMultipleBps` | Capacity as a multiple of the network average. | 1× to 100×. |
| `commitmentEpochs` | How long stake must remain locked to count. | Under 104. |
| `minCapacityPointsPerAnts` | Lowest capacity per committed ANTS. | MUST be positive while enabled. At most 128 bits. |
| `otherSellersMultipleBps` | Multiple for the other-sellers rule. `0` turns the rule off. | At most 100×. |
| `buyerFreePoints` | Points a buyer can earn with one pool before the other-sellers rule applies. | MUST be positive while the rule is on. At most 128 bits. |

Settings are changed by the owner through `setConfig` and apply to the next
settlement. Ownership is two-step.

### Committed stake

The committed stake of a pool in epoch `e` is the smallest of:

1. the stake active in `e`;
2. the stake active in `e + commitmentEpochs`;
3. `(pool power in e − stake active in e) / commitmentEpochs`.

Each is an upper bound on the stake that is both active now and locked for at
least `commitmentEpochs` more. A pool whose every position is active and
locked that far counts in full. Stake with a shorter lock counts for nothing
on its own, a longer lock adds nothing to its own amount, and stake that has
not activated yet does not count. Adding stake to a pool MUST NOT lower its
figure.

The network's committed stake is the same figure computed from the network
totals.

### Capacity

For epoch `e`:

```
capacity(e) = max(
  capacityMultiple × rewarded seller points(e − 1) / network committed stake(e − 1),
  minCapacityPointsPerAnts
)
```

Capacity uses no price feed. `checkpointCapacity()` is permissionless and
stores the figure for the current epoch; the first call in an epoch sets it
and later calls return it unchanged. Only `setConfig` clears a stored figure.

### Pool limit

```
limit(pool, e) = capacity(e) × committed stake(pool, e) × m
```

`m` is the multiplier the other registered points modifiers apply to the
seller on the settlement. A bonus raises the limit, a penalty lowers it, and a
zero stays zero. The limit is measured on the points finally booked, so the
rewarded total does not depend on how usage is split into settlements, up to
integer rounding.

A settlement is rewarded up to the room left under the limit. Points above it
are dropped. Buyer and seller points are reduced by the same ratio.

### Other-sellers rule

While `otherSellersMultipleBps` is not zero, for buyer `b` and pool `p`:

```
allowed(b, p) = otherSellersMultiple × lifetime rewarded points of b with all pools other than p
              + buyerFreePoints
```

A settlement is rewarded up to `allowed(b, p)` less the buyer's lifetime
rewarded points with `p`. Both figures come from the usage accounting
contract, which counts rewarded points only, so points this policy drops do
not count on either side.

A settlement is rewarded up to the smaller of the pool room and the buyer
room.

### Installation

The policy SHOULD be the last modifier in the registry, and `setConfig` with
`enabled = true` MUST revert if it is not. A modifier appended afterwards
keeps its effect, because the limit is scaled by every other modifier.

### Failure behaviour

If a read the policy depends on reverts, it MUST return the incoming points
unchanged. A faulty dependency therefore removes the limit; it cannot remove
rewards from the network.

### Activation

This AIP separates acceptance from activation.

- Reaching Final means the design and the reference implementation are agreed.
  It does not deploy the contract and does not enable it.
- The policy SHOULD be enabled when rewarded usage has drifted far from
  committed stake across pools, or when epoch-to-epoch reward shares become
  unstable enough to need a balancing mechanism.
- The pool limit and the other-sellers rule are enabled separately. The
  other-sellers rule SHOULD stay off unless the pool limit alone does not
  give the balance wanted, because it also lowers rewards for buyers who use
  a single seller (see Rationale).
- Parameter values are not part of this AIP. They MUST be announced together
  with the decision to enable, with the reasoning and the expected effect on
  existing pools, before the change is made.
- The policy can be disabled at any time through the same setting. Disabling
  restores AIP-2 behaviour from the next settlement.

## Rationale

### Why limit usage instead of changing the weight

Reward weight stays `usage × pool power`. An earlier design replaced pool
power with a flat weight for every pool. That removed the reason for a seller
to gather stake beyond what covers its usage, and it paid the most to the
pools with the most usage per staked ANTS. Limiting which usage counts keeps
the incentives of AIP-2 intact and adds the missing link between usage and
stake.

### Why capacity follows the network

A fixed number of points per ANTS needs a price to stay meaningful and has to
be re-tuned as the network grows. Tying capacity to the previous epoch's
rewarded usage per committed ANTS makes the limit move with real activity. The
minimum bootstraps an empty network and keeps a large idle stake from pulling
the ratio down.

Because capacity is linear in stake, splitting a stake across pools gains
nothing. While the network's usage and stake hold steady, a pool with a
fraction `f` of the network's committed stake can have at most about
`capacityMultiple × f` of the network's usage rewarded, whatever its usage.
The limit itself is an absolute number of points set from the previous epoch.

### Why commitment is required

Capacity is meant to reflect long-term commitment to a seller. Counting only
stake that stays locked for `commitmentEpochs` ties rewarded usage to capital
that is committed for that long, and gives longer locks a concrete role.

### Why the other-sellers rule is separate and off by default

A network is healthier when buyers use several sellers: usage is spread, and
no pool's rewards rest on a handful of wallets. The rule rewards that pattern
by tying what a buyer earns with one pool to what it earns with the others.
It also lowers rewards for a buyer who is loyal to one seller. That cost is
real, so the rule is a separate setting and is not part of the default.

### Alternatives considered

- **A fee on moving or withdrawing stake.** Requires changes to the staking
  contracts. Out of scope for a policy that has to be adoptable without a
  migration.
- **Slower growth of rewarded usage from epoch to epoch.** Smooths a sudden
  rise but also holds back a seller with real, fast growth, and it does not
  relate usage to stake.
- **Requiring more distinct sellers per buyer, or a bonus for spreading
  usage.** Buyers with one or two sellers lose the most, and a count of
  sellers is a coarser measure than the share of usage. The multiple already
  allows a stricter share if it is ever wanted.
- **Per-epoch buyer figures instead of lifetime totals.** The accounting
  contract does not expose a buyer's per-pool usage per epoch, and this AIP
  changes no existing contract.
- **Relying on the existing modifiers alone.** Verification and wash-trading
  proofs act on specific sellers once evidence exists. They are complementary:
  this policy is a general rule that applies to every pool and needs no
  evidence.
- **A price-based limit.** Adds an oracle dependency for no gain over the
  network ratio.

## Backwards Compatibility

No existing contract changes. While the policy is not registered or not
enabled, behaviour is exactly that of AIP-2.

When enabled:

- a pool running above `capacityMultiple ×` the network average is rewarded up
  to its limit until it attracts more committed stake;
- a seller with no committed stake earns no points;
- other pools keep their weight;
- with the other-sellers rule on, usage from buyers that use a single seller
  earns the free allowance only.

Settlement, payouts and fees are not affected in any case.

## Test Cases

The reference implementation includes unit tests against stand-in contracts
and scenario tests against the real seller pools, seller registry, usage
accounting and points policy registry. They cover, among others:

- capacity following the network ratio, and the minimum;
- no rewarded usage without committed stake; short locks counting for nothing;
- splitting a stake across many pools giving the same total;
- moving stake between pools, and staking then withdrawing early;
- a pool with a fixed share of stake and unbounded usage over many epochs
  settling at the stated bound;
- other modifiers, before or after the policy, keeping their bonus, penalty
  and zero at the limit, and the total not depending on how usage is split;
- usage booked before the first rewarded epoch;
- the other-sellers rule: off by default, the free allowance, many wallets
  using one seller, a buyer with usage elsewhere, and buyers alternating
  between two pools;
- the install guard and the fail-open behaviour.

## Reference Implementation

[Antseed/antseed#1983](https://github.com/Antseed/antseed/pull/1983):
`packages/contracts/policies/AntseedStakeBackedUsagePolicy.sol` and its tests.

## Security Considerations

- **The policy bounds rewarded usage, not reward share.** A pool with a large
  committed stake at a long lock still earns in proportion to usage × pool
  power on the usage its stake backs. The share estimate assumes steady
  network usage and stops holding once `capacityMultiple × f` reaches 1.
- **The other-sellers rule counts wallets and pools, not owners.** Buyers
  that alternate between two pools satisfy it, and the free allowance applies
  per wallet per pool. It is a balancing rule, not a proof that usage is
  independent.
- **Effect on existing participants.** A pool with usage far above the
  network average is limited until it attracts stake, and with the
  other-sellers rule on, a buyer who uses a single seller earns little. This
  is why activation is conditional and the two rules are separate.
- **Stake figures are aggregate.** Positions are not matched one by one, so
  spare lock time on a long position can stand behind a shorter one, and
  stake scheduled to arrive counts toward the stake active later. A position
  moved between pools can therefore fill that figure in more than one pool in
  an epoch. A pool's figure never exceeds its stake active now or the lock
  time of that stake, so the effect is a shorter lock on stake that is still
  staked and active. A restaked reward carries its weight bonus into the
  figure, in pools and in the network total alike.
- **Other modifiers.** The limit is scaled by the multiplier the other
  modifiers apply, measured by sending a fixed number of points through them.
  A modifier that is not a plain multiplier is only approximated.
- **Mid-epoch changes.** Settings apply at once, and the other modifiers'
  multiplier is applied to the whole epoch's limit when it is read. A change
  inside an epoch therefore affects room for usage already booked in that
  epoch. Changes SHOULD be made at an epoch boundary.
- **Fail-open.** A reverting dependency removes the limit instead of removing
  rewards. This favours liveness; a broken dependency has to be noticed and
  fixed for the limit to hold.
- **Owner control.** The owner can enable, disable and re-parameterise the
  policy. The settings are bounded on-chain, every change emits an event, and
  the Activation section requires values and reasoning to be published before
  a change.
- **No funds are held.** The policy holds no tokens and cannot move stake,
  deposits or rewards. Its only effect is on points credited for future
  settlements.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE).
