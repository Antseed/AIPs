---
aip: 8
title: Pool Power Cap
description: An optional policy that counts a seller pool's power only up to a set share of the network's total pool power.
author: Shahaf Antwarg (@kotevcode)
discussions-to: https://github.com/Antseed/antseed/pull/2057
status: Draft
type: Standards Track
category: Contracts
created: 2026-12-17
requires: 2
---

## Abstract

Under [AIP-2](./aip-2.md) a seller pool's reward weight is its recognized usage
multiplied by its pool power, and nothing bounds the power one pool can bring.
A single pool with a large stake can take a growing share of every epoch.

This AIP specifies `AntseedPoolPowerCapPolicy`, an optional pool weight policy.
It counts a pool's power only up to the point where the pool would hold
`maxPoolShareBps` of the network's pool power. Power above that earns no extra
weight.

No existing contract changes. The policy is installed through a hook that
AIP-2 already defines.

**This AIP adds a mechanism to the toolbox; it does not schedule a change.**
Acceptance does not deploy or enable anything. See [Activation](#activation).

## Motivation

Reward weight is the product of usage and power, so a pool that leads in both
pulls ahead on both at once. A buyer's reward for the same usage also grows
with the pool's power, which draws more usage to the pool that already has the
most stake. Past a point, more stake in one pool only moves rewards away from
every other pool.

A cap on counted power limits that loop and keeps rewards spread across
sellers. It applies to every pool in the same way and needs no judgement about
any individual seller or buyer.

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be
interpreted as described in RFC 2119.

`AntseedPoolPowerCapPolicy` implements `IAntseedPoolWeightPolicy` and is set as
`AntseedUsageAccounting.poolWeightPolicy`.

### Counted power

For a pool in epoch `e`, with `share = maxPoolShareBps / 10,000`:

```
others        = total pool power(e) − this pool's power(e)
counted power = min(this pool's power(e), others × share / (1 − share))
```

A pool at the ceiling therefore holds exactly `share` of its counted power
plus the power of all the others. A pool below it counts in full.

A pool with no other pool power beside it MUST NOT be capped.

Power is the pool power of AIP-2: stake weighted by the remaining lock.

### Settings

| Setting | Meaning | Bounds |
|---|---|---|
| `maxPoolShareBps` | The largest share of network pool power one pool can count, in basis points. | Above 0 and under 10,000. |

It is set in the constructor and changed through `setMaxPoolShareBps`. A change
applies from the next epoch, so one epoch is never weighted by two shares. A
second change in the same epoch replaces the first. Every change emits an event
with the epoch it applies from. The contract uses two-step ownership.

The policy has no off switch of its own: it is removed by unsetting it in the
accounting contract.

### What does not change

The cap changes only the weight a pool's usage is booked with. Stakers in a
pool still split the pool's rewards by their raw position power, and the staker
budget still follows total active stake.

### Failure behaviour

The policy does not catch errors. If a read it depends on reverts, the policy
reverts, and AIP-2 requires the accounting contract to skip that accrual.

### Activation

This AIP separates acceptance from activation.

- Reaching Final means the design and the reference implementation are agreed.
  It does not deploy or enable the policy.
- The cap SHOULD be set when one pool's share of rewards grows large enough to
  crowd out the rest of the network.
- The share is not part of this AIP. It MUST be announced together with the
  decision to enable, with the reasoning and the expected effect on existing
  pools, before the change is made.
- Unsetting the policy restores AIP-2 behaviour from the next settlement.

## Rationale

### Why a share and not a fixed amount

An earlier draft capped power at that of a fixed stake, `maxPoolStake`, at the
longest lock. That figure goes out of date as total stake grows, and has to be
reset to keep the same effect. A share keeps its meaning at any size of the
network.

### Why the ceiling uses the other pools' power

A ceiling of `share × total power` would not bound a pool. Its own stake is
part of the total, so every ANTS it adds would raise its ceiling. Measured on
the others' power, the ceiling does not move when the pool adds stake, and it
rises when other pools grow.

### Why a cap and not levels

A level schedule (a higher multiplier on power above each stake threshold)
was considered. Below the top level it adds weight to the pools that are
already largest, which works against spreading rewards across sellers.

### Relation to the usage limit

[AIP-7](./aip-7.md) limits the usage a pool is rewarded for to what its
committed stake backs. The two are independent and each can be used without
the other. Used together, the limit bounds what a second pool created to get
around the cap can earn, because that pool's usage counts only up to what its
own stake backs.

## Backwards Compatibility

No existing contract changes. While the policy is not set, behaviour is exactly
that of AIP-2.

With it set, a pool above the ceiling is weighted as if it were at the ceiling.
Other pools keep their weight, so their share of rewards rises.

Settlement, payouts and fees are not affected in any case.

## Test Cases

The reference implementation includes unit tests against a stand-in contract
and scenario tests against the real accounting, seller pools and emissions.
They cover, among others:

- a pool below, at and above its share;
- stake added above the ceiling not raising it, and the ceiling rising with the
  other pools;
- a pool with no others beside it not being capped;
- a change applying from the next epoch, and a second change replacing it;
- the counted share never exceeding the set share, and never falling when the
  pool adds power (fuzz tests);
- bounds, owner-only settings and two-step ownership.

## Reference Implementation

[Antseed/antseed#2057](https://github.com/Antseed/antseed/pull/2057),
`packages/contracts/policies/AntseedPoolPowerCapPolicy.sol` and its tests.

## Security Considerations

- **The cap is per pool and can be split around.** Stake past the ceiling can
  be placed in another pool. That needs another seller with its own usage.
- **Several pools above the share.** Each ceiling is measured on the others'
  raw power, not on their counted power. When more than one pool is above the
  share, each can hold more than `share` of the network's total counted power.
- **Freed rewards go to every other pool.** Budgets are shared by weight, so
  weight a pool loses to the cap raises the value of every other pool's points,
  including pools whose usage is not genuine. Verification, wash-trading
  proofs and the usage limit act on those; this policy does not.
- **Stakers above the ceiling are diluted.** Stake added to a pool already at
  the ceiling adds no weight, so it lowers every staker's reward per ANTS in
  that pool. This is intended: it moves new stake toward other pools.
- **Early withdrawals.** Pool power for an epoch is fixed when it starts,
  except that an early withdrawal removes its power in the running epoch, which
  can lower other pools' ceilings for the rest of it.
- **Effect on existing participants.** A pool above the ceiling earns less once
  the policy is set. This is why activation is conditional.
- **Owner control.** The owner can change the share. It is bounded on-chain and
  every change emits an event.
- **No funds are held.** The policy holds no tokens and cannot move stake,
  deposits or rewards. Its only effect is on the weight credited for future
  settlements.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE).
