---
aip: 10
title: Move Weight Penalty
description: Sets the seller pools' existing move penalty so that a position moved to another pool keeps its principal and loses 5% of its reward weight.
author: Shahaf Antwarg (@kotevcode)
discussions-to: https://github.com/Antseed/AIPs/pull/24
status: Last Call
last-call-deadline: 2027-01-15
type: Standards Track
category: Economics
created: 2026-12-29
requires: 2
---

## Abstract

[AIP-2](./aip-2.md) lets a staker move a position from one seller pool to
another, and allows a configured move penalty that reduces the moved
position's future reward weight. The seller pools contract has that setting,
`moveWeightPenaltyBps`, and it is 0: a move costs nothing.

This AIP proposes setting it to 500 basis points. A position moved after the
change keeps its full principal and its lock, and its reward weight is reduced
by 5% for the rest of its life.

No contract changes and nothing is deployed. The change is one call by the
seller pools' owner. See [Activation](#activation).

## Motivation

Stake is meant to be a commitment to a seller. It backs the seller's reward
weight and, under [AIP-7](./aip-7.md), the usage the pool is rewarded for.
With a free move, a locked position commits its owner to the network but not
to any seller: it can follow rewards from pool to pool every epoch.

That has two effects.

- **Stake chases the last epoch.** Whichever pool paid stakers most draws
  stake the next epoch, which raises its weight and its usage limit, which
  draws more. Stake and rewards concentrate for reasons unrelated to the
  service.
- **A seller cannot plan on its stake.** The usage a pool is rewarded for can
  fall from one epoch to the next when its stakers leave for a better rate,
  whatever the seller did.

A cost on moving keeps the choice free and makes it deliberate. A staker who
believes another seller is better still moves, and gives up 5% of the
position's weight to do it. A staker who would move every epoch for a small
difference no longer gains by it.

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be
interpreted as described in RFC 2119.

### The setting

`AntseedSellerPools.moveWeightPenaltyBps` is set to **500** by the owner,
through `setMoveWeightPenalty`. The contract bounds it at 10,000 and emits
`MoveWeightPenaltySet`.

### What a move does

The behaviour is the contract's, as specified by AIP-2, and is restated here
for the value proposed. For `moveStake` and `moveStakes`:

```
new weight = weight × (10,000 − moveWeightPenaltyBps) / 10,000
```

- **Principal is kept.** The amount that can be withdrawn is unchanged. The
  penalty is on reward weight, not on ANTS; nothing is burned or transferred.
- **The lock is kept.** The new position has the same end epoch and the same
  early-exit terms as the one it replaces.
- **The move takes effect from the next epoch.** The position earns in its old
  pool, at its old weight, for the epoch in which it is moved.
- **The reduction lasts.** The new position carries the reduced weight for the
  rest of its life: through a lock extension, max lock, a split (in
  proportion) and a merge (as a sum). A second move reduces it again.
- **Everything measured in weight follows.** The position's share of its
  pool's staker rewards, its contribution to the pool's power, and its
  contribution to the pool's committed stake under AIP-7 are all 5% lower
  than before the move.
- **A max-locked position** cannot move until max lock is disabled, as today.

### What is not affected

- Positions that are not moved, and moves made before the setting changes.
- Staking, extending, max lock, splitting, merging, restaking rewards and
  withdrawing.
- The early-exit slash, which is on principal and is a separate setting.
- A position that reaches the end of its lock: its owner can withdraw and
  stake anew in any pool at full weight.

### Activation

- Reaching Final means the value is agreed. It does not set it.
- The date MUST be announced at least one full epoch before the setting is
  changed, with this AIP, so that a staker who wants to move at no cost can do
  so first.
- The setting SHOULD be changed at the start of an epoch. It applies to every
  move made after the call; there is no delay in the contract.
- A later change to the value, including back to 0, is a new decision and MUST
  be announced the same way. Weight already reduced by a move is not restored
  by lowering the setting.

## Rationale

### Why weight and not principal

A penalty on principal would take ANTS from a staker for a legitimate choice,
and would need a destination for them. A penalty on weight takes nothing: the
staker holds the same ANTS on the same lock and earns somewhat less on them.
It is also the mechanism AIP-2 already allows and the contract already has.

### Why 5%

The penalty has to be larger than what a staker gains by moving for a small
difference in rate, and small enough that moving to a clearly better seller
still pays. A position gives up 5% of its rewards for its remaining lock, so
a move pays when the new pool is expected to earn the position more than
about 5.3% above the old one over that time. A short-lived difference between
pools does not clear that; a lasting one does.

The first version of this AIP proposed 10%. Feedback during Last Call argued
that a lower value filters the same small differences at half the cost to a
staker who moves once and then stays, and that the first value should be the
cautious one: the setting can be raised later, and weight already reduced by a
move is not restored by lowering it. 5% is a starting value. It may be raised
during 2027 if stake keeps following short-term differences in rate, and any
change follows the notice rule in [Activation](#activation).

For a max-locked position the cost is larger, and a staker should price it
that way. The position has to disable max lock to move, and max lock enabled
again afterwards is computed on the reduced weight. The reduction therefore
lasts for as long as the position stays max-locked, which has no end date,
and not for a remaining lock of known length. The only way back to full
weight is to disable max lock, wait out the full 104-epoch countdown, withdraw
and stake anew. Repeated moves compound: two moves leave 90.25% of the
original weight and three leave about 85.7%.

A much lower value leaves the epoch-to-epoch chase profitable. A much higher one
would hold stakers in a pool whose seller has stopped serving them well, which
is the opposite of what stake is for.

### Why a flat penalty

A penalty that decays with time in the pool, or that is waived for a first
move, would be fairer to a long-standing staker. Both need changes to the
seller pools contract, which holds stake and changes rarely. A flat penalty
needs none. A graded one can be proposed later with a new contract.

### Why the reduction is permanent

It is how the contract works: the moved position is a new position with a
lower weight. It also keeps the rule simple to reason about. A staker knows
the whole cost at the moment of the move, and it ends with the lock.

### Alternatives considered

- **No penalty.** The current state, with the effects in Motivation.
- **A delay on moves.** Moves already take effect from the next epoch. A
  longer delay slows the chase without pricing it, and holds back a staker
  leaving a seller that has failed.
- **Relying on the usage limit and the pool power cap alone.** AIP-7 and
  [AIP-8](./aip-8.md) bound what a pool can earn from its stake. They do not
  make stake stay, and both work better when it does.

## Backwards Compatibility

No contract changes. Existing positions are not altered. From the change on, a
moved position has 5% less weight than the position it replaces.

Interfaces that offer a move SHOULD show the penalty and the resulting weight
before the staker confirms, and SHOULD read the value from the contract.

## Test Cases

The seller pools tests already cover the setting: a move with a penalty keeps
principal and reduces the moved position's power, the bound at 10,000 is
enforced, and a fuzz test covers moves under any penalty.

## Security Considerations

- **Stakers in a pool that stops serving.** They pay the penalty to leave
  before their lock ends. This is the main cost of the proposal, and the
  reason the value is not higher.
- **Stakers at the pool power cap.** Under AIP-8, stake above a pool's ceiling
  earns less per ANTS and is meant to move to other pools. With a penalty that
  move has a cost. The cap and the penalty SHOULD NOT take effect in the same
  epoch without notice of both.
- **Moving before the change.** The notice period lets stakers move at no
  cost first. Some stake will move in that window; that is its purpose.
- **Going around the penalty.** Withdrawing early and staking anew costs the
  early-exit slash, which is taken from principal, where the penalty is taken
  from future rewards only. Waiting for the lock to end costs nothing and is
  always allowed.
- **Committed stake.** A moved position counts 5% less toward its new pool's
  usage limit under AIP-7. A seller that attracts moved stake gains less
  capacity from it than from new stake.
- **Repeated moves.** Each move reduces the weight again, so the cost of
  chasing compounds.
- **Owner control.** The owner can change the value at any time, up to
  10,000. Every change emits an event, and Activation requires notice.
- **No funds are moved.** The setting cannot take, burn or transfer stake. It
  changes the reward weight of positions moved after it is set.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE).
