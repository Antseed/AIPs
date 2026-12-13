---
aip: 7
title: Stake-Backed Rewards
description: Two optional policies that tie seller pool rewards to committed stake, a usage limit per pool and a cap on counted pool power.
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
multiplied by its pool power. Nothing ties the two together, and nothing
bounds either one. The usage a pool is rewarded for has no relation to the
stake committed behind it, and a single pool with a large stake can take a
growing share of every epoch.

This AIP specifies two optional policy contracts, each with owner-set
settings:

- `AntseedStakeBackedUsagePolicy`, a points modifier: a pool is rewarded for at
  most `pointsPerAnts × committed stake` points per epoch. Usage above the
  limit still settles and pays the seller; it earns no points.
- `AntseedPoolPowerCapPolicy`, a pool weight policy: pool power counts up to
  `maxPoolStake × 104`, the power of `maxPoolStake` at the longest lock.

Neither changes an existing contract. Each is installed through a hook that
AIP-2 already defines, and each can be used without the other.

**This AIP adds mechanisms to the toolbox; it does not schedule a change.**
Acceptance does not deploy or enable anything. See [Activation](#activation).

## Motivation

AIP-2 rewards usage weighted by pool power. That is simple and has worked for
bootstrapping. As usage and stake grow, three things become worth bounding:

- **Usage and stake should grow together.** Today a pool can be rewarded for
  many times the network's usage per staked ANTS, or for a small fraction of
  it. Keeping rewarded usage in proportion to committed stake gives stake a
  clear role: it is the capacity a pool has to earn usage rewards, and a
  seller that grows has a reason to attract more of it.
- **No single pool should dominate.** Weight is the product of usage and
  power, so a pool that leads in both pulls ahead on both at once. Past a
  point, more stake in one pool only moves rewards away from every other
  pool. A cap on counted power keeps the network spread across sellers.
- **The network needs settings it can tune.** Changing the shape of the
  reward path today means replacing a contract. Policies in the existing
  hooks add a few bounded owner settings that can be tuned or switched off
  without a migration.

Both mechanisms are general and rule-based. They apply to every pool in the
same way and need no judgement about any individual seller or buyer.

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be
interpreted as described in RFC 2119.

1 point is 1 micro-USDC of recognized usage, as in AIP-2. `MAX_STAKE_EPOCHS`
is the longest lock in `AntseedSellerPools`, 104 epochs.

Both contracts use two-step ownership. Settings apply to the next settlement
and every change emits an event.

### Part A: stake-backed usage limit

`AntseedStakeBackedUsagePolicy` implements `IAntseedPointsModifier` and is
registered in `AntseedPointsPolicyRegistry`. On each settlement it receives
the seller and buyer points produced by the modifiers before it and returns
them unchanged, reduced, or zero. It MUST NOT increase points and MUST NOT
change pool weight.

#### Settings

| Setting | Meaning | Bounds |
|---|---|---|
| `enabled` | Turns the policy on or off. | Starts off. |
| `pointsPerAnts` | Points a pool can be rewarded for per whole committed ANTS per epoch. | MUST be positive while enabled. 64 bits. |
| `commitmentEpochs` | How long stake must remain locked to count. | Under `MAX_STAKE_EPOCHS`. |
| `maxCommittedStake` | Most committed stake one pool counts, in ANTS wei. | 0 means no ceiling. 128 bits. |

The four settings share one storage slot and are set together through
`setConfig`.

#### Committed stake

The committed stake of a pool in epoch `e` is:

```
committed stake(pool, e) = min(stake active in e, stake active in e + commitmentEpochs)
```

then lowered to `maxCommittedStake` when that setting is not 0. With
`commitmentEpochs = 0` it is the stake active in `e`.

Stake with a lock shorter than `commitmentEpochs` does not count, and stake
that has not activated yet does not count.

#### Pool limit

```
limit(pool, e) = pointsPerAnts × committed stake(pool, e) / 1 ANTS
```

The limit is compared with the pool's booked points for the epoch
(`agentPoolPointsByEpoch`), which are the points after every modifier. Before
the accounting's first rewarded epoch, usage is booked under that epoch, and
the policy reads it there.

A settlement is rewarded up to the room left under the limit. Buyer and seller
points are reduced by the same ratio, sized on the larger of the two, so
neither exceeds the room. Once a pool reaches its limit, later settlements in
the epoch earn nothing.

#### Installation

The policy MUST be the last modifier in the registry. The limit is measured on
booked points, so it has to see the final figure. A bonus from an earlier
modifier makes a pool reach its limit on less usage; a penalty, on more.

### Part B: pool power cap

`AntseedPoolPowerCapPolicy` implements `IAntseedPoolWeightPolicy` and is set as
`AntseedUsageAccounting.poolWeightPolicy`. It returns:

```
counted power = min(pool power, maxPoolStake × MAX_STAKE_EPOCHS)
```

The strongest a pool can be is `maxPoolStake` of position weight at the
longest lock. A pool below that counts in full.

| Setting | Meaning | Bounds |
|---|---|---|
| `maxPoolStake` | The cap, in ANTS wei of position weight at the longest lock. | Positive, at most 128 bits. |

It is set in the constructor and changed through `setMaxPoolStake`. The policy
has no off switch of its own: it is removed by unsetting it in the accounting
contract.

The cap changes only the weight a pool's usage is booked with. Stakers in a
pool still split the pool's rewards by their raw position power, and the
staker budget still follows total active stake.

### Failure behaviour

Neither policy catches errors. If a read either one depends on reverts, the
policy reverts, and AIP-2 requires the accounting contract to skip that
accrual. A broken dependency therefore costs that settlement its points; it
cannot move rewards between pools.

### Activation

This AIP separates acceptance from activation.

- Reaching Final means the design and the reference implementations are
  agreed. It does not deploy or enable either policy.
- The usage limit SHOULD be enabled when rewarded usage has drifted far from
  committed stake across pools. The power cap SHOULD be set when one pool's
  share of rewards grows large enough to crowd out the rest of the network.
- Parameter values are not part of this AIP. They MUST be announced together
  with the decision to enable, with the reasoning and the expected effect on
  existing pools, before the change is made.
- Either policy can be removed at any time: the usage limit through
  `enabled`, the power cap by unsetting it. Removal restores AIP-2 behaviour
  from the next settlement.

## Rationale

### Why limit usage instead of changing the weight

Reward weight stays `usage × pool power`. An earlier design replaced pool
power with a flat weight for every pool. That removed the reason for a seller
to gather stake beyond what covers its usage, and it paid the most to the
pools with the most usage per staked ANTS. Limiting which usage counts keeps
the incentives of AIP-2 intact and adds the missing link between usage and
stake.

### Why an owner-set rate

An earlier draft derived the points per ANTS from the previous epoch's
network-wide usage per committed ANTS, with a minimum, a ceiling and a
per-epoch change bound to keep that figure from feeding back on itself. It
needed a permissionless checkpoint each epoch and had to probe the other
modifiers to scale the limit. A single owner-set rate gives the same limit
with none of that machinery, no feedback loop and no rounding conversions,
and it is easy to reason about: a pool with `S` committed ANTS can be rewarded
for at most `pointsPerAnts × S` points this epoch.

### Why commitment is required

The limit is meant to reflect long-term commitment to a seller. Counting only
stake that stays locked for `commitmentEpochs` ties rewarded usage to capital
committed for that long, and gives longer locks a concrete role.

### Splitting across pools

Without `maxCommittedStake` the limit is linear in stake, so splitting a stake
across pools gains nothing.

Under AIP-2, splitting one pool's stake and usage into two pools halves their
total weight, because weight is a product. A cap changes that only above the
cap: two pools at the cap weigh the same as one pool with twice the stake, so
stake past the cap is better placed in another pool. Doing that needs another
seller with its own usage, and when the usage limit is enabled that usage
counts only up to what the moved stake backs. The two parts are meant to be
used together for that reason.

### Why a cap and not levels

A level schedule (a higher multiplier on power above each stake threshold)
was considered. It makes splitting costlier below the top level, but the
product of usage and power already does that, and above the top level it is
neutral, as a cap is. Below the top it adds weight to the pools that are
already largest, which works against spreading rewards across sellers.
Applied to recent epochs, levels raised the largest pool's share and the cap
lowered it.

### Alternatives considered

- **A fee on moving or withdrawing stake.** Requires changes to the staking
  contracts. Out of scope for policies that have to be adoptable without a
  migration.
- **Slower growth of rewarded usage from epoch to epoch.** Smooths a sudden
  rise but also holds back a seller with real, fast growth, and it does not
  relate usage to stake.
- **A rule tying a buyer's rewards with one seller to its usage with other
  sellers.** It lowers rewards for buyers who use a single seller, and it
  counts wallets and pools, not owners. A buyer-side rule can be proposed
  separately.
- **Relying on the existing modifiers alone.** Verification and wash-trading
  proofs act on specific sellers once evidence exists. They are
  complementary: these policies are general rules that need no evidence.
- **A price-based limit.** Adds an oracle dependency for no gain over an
  owner-set rate.

## Backwards Compatibility

No existing contract changes. While neither policy is installed and enabled,
behaviour is exactly that of AIP-2.

With the usage limit enabled:

- a pool is rewarded for usage up to what its committed stake backs, until it
  attracts more committed stake;
- a seller with no committed stake earns no points.

With the power cap set:

- a pool above the cap is weighted as if it had the cap;
- other pools keep their weight, so their share of rewards rises.

Settlement, payouts and fees are not affected in any case.

## Test Cases

The reference implementations include unit tests against stand-in contracts
and scenario tests against the real seller pools, seller registry, usage
accounting, points policy registry and emissions. They cover, among others:

- the limit as `pointsPerAnts × committed stake`, the room left, the same
  ratio on both sides, and nothing rewarded at the limit;
- short locks counting for nothing, the smaller of stake now and later, and
  `maxCommittedStake`;
- splitting a stake across pools giving the same total;
- usage booked before the first rewarded epoch;
- verification bonus and penalty from an earlier modifier at the limit;
- the power cap at, below and above the cap, its bounds and owner setter, and
  a pool above the cap keeping its share as the staker budget grows;
- owner-only settings and two-step ownership for both contracts.

## Reference Implementation

- Usage limit: [Antseed/antseed#1983](https://github.com/Antseed/antseed/pull/1983),
  `packages/contracts/policies/AntseedStakeBackedUsagePolicy.sol` and its
  tests.
- Power cap: [Antseed/antseed#2057](https://github.com/Antseed/antseed/pull/2057),
  `packages/contracts/policies/AntseedPoolPowerCapPolicy.sol` and its tests.

## Security Considerations

- **The usage limit bounds rewarded usage, not reward share.** A pool with a
  large committed stake at a long lock still earns in proportion to usage ×
  pool power on the usage its stake backs. The power cap is what bounds a
  pool's weight.
- **Per-pool bounds can be split around.** `maxCommittedStake` and the power
  cap are per pool. Stake past either can be placed in another pool, which
  needs another seller with its own usage. See
  [Splitting across pools](#splitting-across-pools).
- **Stakers above the cap are diluted.** Stake added to a pool already at the
  cap adds no weight, so it lowers every staker's reward per ANTS in that
  pool. This is intended: it moves new stake toward other pools.
- **Effect on existing participants.** A pool with usage far above what its
  stake backs, or with power above the cap, earns less once the policy is
  enabled. This is why activation is conditional.
- **Stake figures are aggregate.** Positions are not matched one by one, and
  stake scheduled to arrive counts toward the stake active later. A restaked
  reward carries its weight bonus into the figure.
- **Mid-epoch changes.** Settings apply from the next settlement, including
  to room for usage already booked in that epoch. Changes SHOULD be made at
  an epoch boundary.
- **Owner control.** The owner can enable, disable and re-parameterise both
  policies. The settings are bounded on-chain, every change emits an event,
  and the Activation section requires values and reasoning to be published
  before a change.
- **No funds are held.** Neither policy holds tokens or can move stake,
  deposits or rewards. Their only effect is on points and weight credited for
  future settlements.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE).
