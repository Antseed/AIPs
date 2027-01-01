---
aip: 11
title: Prepaid Volume Bundles and Flat-Rate Compute Passes
description: Defines AntseedPrepaidBundles and AntseedComputePass as standalone payment protocols plugging into AntseedUsageAccounting, AntseedStats, and AIP-3 verification.
author: Augustas (@Augustas11)
discussions-to: https://github.com/Antseed/antseed/discussions/2348
status: Draft
type: Standards Track
category: Contracts
created: 2027-01-01
requires: 2, 3
---

## Abstract

This AIP specifies two optional, standalone payment protocol contracts that
extend AntSeed beyond per-request `SpendingAuth` channels without modifying
`AntseedChannels` or `AntseedDeposits`:

1. **`AntseedPrepaidBundles`**: Non-refundable prepaid USDC volume deposits
   locked to a seller in exchange for a 30-day discounted per-token rate card.
   Settlement records gross per-request spend into `AntseedUsageAccounting`
   via its existing multi-recorder surface (`setUsageRecorder` / `accruePoints`).
2. **`AntseedComputePass`**: Non-refundable 7-day and 30-day flat-rate passes
   with a published compute envelope, 50% optimistic holdback, stake-backed
   [AIP-3](./aip-3.md) canary slashing, and `0x` recognized-usage points.

Both contracts collect the protocol's 5% Base USDC fee (`PLATFORM_FEE_BPS =
500`) directly to `registry.protocolReserve()`, support EIP-3009 gasless
funding, and integrate cleanly with `AntseedStats` (`writers`) for cumulative
token and request telemetry.

## Motivation

`AntseedChannels` settles inference per token via EIP-712 `SpendingAuth`
messages. That works well for pay-as-you-go API traffic, but it does not model
prepaid volume discounts or flat-rate coding-agent subscriptions ($20 to
$200/month). Buyers looking for predictable monthly spend leave AntSeed for
direct SaaS plans.

Two simpler alternatives fail on an open P2P network:

- **Spend-capped PAYG channels** (charge per token up to $X, then $0): On a
  multi-seller router, light users split spend across sellers while heavy
  users pin a single seller to hit the cap. That destroys the light-user
  breakage that funds flat-rate plans, and once a buyer reaches $X the seller
  earns $0 marginal revenue against positive compute cost, creating a strong
  incentive to throttle or downgrade responses.
- **Linear-vesting refundable escrows** (lock $X for 30 days, pro-rata buyer
  cancel): A buyer can saturate concurrency for 48 hours, cancel on day 3 to
  reclaim ~93% of the deposit, and rotate fresh Base wallets. On-chain
  contracts also cannot adjudicate off-chain inference SLA without a trusted
  oracle, and linear vesting enables zero-traffic ANTS emission farming if
  passes accrue usage points.

`AntseedUsageAccounting` (`packages/contracts/emissions/AntseedUsageAccounting.sol`)
is already designed to accept multiple payment protocols through
`usageRecorders` and single-call `accruePoints(bytes32,address,address,uint256)`.
This AIP builds directly on that architecture.

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in RFC 2119.

### Integration with Existing Protocol Contracts

Both contracts resolve protocol addresses from `IAntseedRegistry` and MUST NOT
require changes to `AntseedChannels`, `AntseedDeposits`, `AntseedUsageAccounting`,
or `AntseedStats`.

- **USDC custody**: `AntseedDeposits.chargeAndCreditPayouts` is restricted to
  `onlyChannels()`. Rather than modifying `AntseedDeposits`, both
  `AntseedPrepaidBundles` and `AntseedComputePass` MUST custody USDC directly
  via ERC-20 `transferFrom` and optional EIP-3009 `transferWithAuthorization`.
- **Protocol fee**: Both contracts enforce `PLATFORM_FEE_BPS = 500` (5%) and
  transfer fees directly to `registry.protocolReserve()`.
- **`AntseedUsageAccounting` (multi-protocol hook)**:
  - `AntseedPrepaidBundles` MUST be authorized via
    `usageAccounting.setUsageRecorder(address(prepaidBundles), true)`. It MUST
    call `accruePoints(bundleId, buyer, seller, grossDelta)` only inside
    `settle()` when signed per-request usage advances `settled`, never inside
    `openBundle()`. It automatically inherits `AntseedPointsPolicyRegistry`,
    [AIP-4](./aip-4.md) wash-trading enforcement, [AIP-7](./aip-7.md)
    stake-backed usage caps, and verification multipliers.
  - `AntseedComputePass` MUST NOT be authorized in
    `AntseedUsageAccounting.usageRecorders` and MUST NOT call
    `accruePoints(...)`. Passes earn `0x` buyer and seller ANTS emissions.
- **`AntseedStats`**: Either contract MAY be authorized via
  `stats.setWriter(recorder, true)` and call
  `recordMetadata(agentId, buyer, id, metadata)` with monotonic cumulative
  `(inputTokens, outputTokens, requestCount)` tuples.
- **Domain-separated IDs**: To prevent `channelId` collisions across
  `AntseedUsageAccounting` and `AntseedStats` namespaces, IDs MUST include a
  fixed domain tag:
  - `BUNDLE_DOMAIN = keccak256("AntseedPrepaidBundle")`
  - `PASS_DOMAIN = keccak256("AntseedComputePass")`

### Contract 1: `AntseedPrepaidBundles`

Non-refundable prepaid USDC deposit locked to a single `(buyer, seller)` pair
with an agreed 30-day discounted per-token rate card. The deposit remains
spendable until depleted; only the rate-card commitment expires after
`rateTermSeconds` (default `30 days`).

#### EIP-712 Domain and Types

```solidity
// Domain: name = "AntseedPrepaidBundles", version = "1",
//         chainId = block.chainid, verifyingContract = address(this)

bytes32 constant BUNDLE_DOMAIN = keccak256("AntseedPrepaidBundle");

bytes32 constant BUNDLE_OPEN_TYPEHASH = keccak256(
    "BundleOpen(bytes32 bundleId,address buyer,address seller,uint128 grossAmount,bytes32 rateCardHash,uint256 rateExpiry,uint256 deadline)"
);

bytes32 constant BUNDLE_SPEND_AUTH_TYPEHASH = keccak256(
    "BundleSpendAuth(bytes32 bundleId,uint128 cumulativeAmount,bytes32 metadataHash)"
);
```

`bundleId = keccak256(abi.encode(BUNDLE_DOMAIN, buyer, seller, salt))`.

#### State and Core Interface

```solidity
interface IAntseedPrepaidBundles {
    enum BundleStatus { None, Active, Depleted }

    struct Bundle {
        address buyer;
        address seller;
        uint128 grossDeposit;   // total USDC deposited by buyer (6 decimals)
        uint128 feePaid;        // 5% protocol fee paid at open
        uint128 netRemaining;   // grossDeposit - feePaid, decremented on settle
        uint128 settled;        // cumulative gross spend settled (<= grossDeposit)
        bytes32 rateCardHash;   // keccak256 of canonical discounted rate-card JSON
        bytes32 metadataHash;
        uint64 rateExpiry;
        uint64 openedAt;
        BundleStatus status;
    }

    function openBundle(
        address buyer,
        address seller,
        bytes32 salt,
        uint128 grossAmount,
        bytes32 rateCardHash,
        uint64 rateExpiry,
        uint256 deadline,
        bytes calldata buyerSig,
        bytes calldata sellerSig
    ) external returns (bytes32 bundleId);

    function openBundleWithAuthorization(
        address buyer,
        address seller,
        bytes32 salt,
        uint128 grossAmount,
        bytes32 rateCardHash,
        uint64 rateExpiry,
        uint256 deadline,
        bytes calldata buyerSig,
        bytes calldata sellerSig,
        uint256 validAfter,
        uint256 validBefore,
        bytes32 nonce,
        bytes calldata eip3009Sig
    ) external returns (bytes32 bundleId);

    function settle(
        bytes32 bundleId,
        uint128 cumulativeAmount,
        bytes calldata metadata,
        bytes calldata buyerSig
    ) external;
}
```

#### Settlement Math and Invariants

- On `openBundle`, the contract transfers `grossAmount` USDC from `buyer`,
  immediately routes `feePaid = (grossAmount * PLATFORM_FEE_BPS) / 10_000` to
  `registry.protocolReserve()`, and records `netBalance = grossAmount - feePaid`.
- On `settle`, the buyer's `BundleSpendAuth` signature authorizes a monotonic
  `cumulativeAmount <= grossDeposit`. Given `grossDelta = cumulativeAmount - settled`:
  - The proportional net payout is computed without double-charging the fee:
    `netTarget = (uint256(cumulativeAmount) * (grossDeposit - feePaid)) / grossDeposit`
    and `netDelta = netTarget - netPaidSoFar` (so rounding dust never traps funds
    when `cumulativeAmount == grossDeposit`).
  - `netRemaining -= netDelta`, `settled = cumulativeAmount`, and `netDelta`
    USDC transfers to `seller`.
  - `usageAccounting.accruePoints(bundleId, buyer, seller, grossDelta)` MUST be
    called with `grossDelta` (matching `AntseedChannels` semantics where 1 point
    equals 1 micro-USDC of gross settled usage).
  - If `stats != address(0)`, `stats.recordMetadata(agentId, buyer, bundleId, metadata)`
    MAY be called.
- `openBundle` MUST NOT refund `grossDeposit` to the buyer; unused balance
  stays spendable with `seller` indefinitely (after `rateExpiry`, the seller
  MAY apply its standard published PAYG rate card).

#### Events

```solidity
event BundleOpened(
    bytes32 indexed bundleId,
    address indexed buyer,
    address indexed seller,
    uint128 grossAmount,
    uint128 feePaid,
    bytes32 rateCardHash,
    uint64 rateExpiry
);
event BundleSettled(
    bytes32 indexed bundleId,
    address indexed buyer,
    address indexed seller,
    uint128 cumulativeAmount,
    uint128 grossDelta,
    uint128 netDelta,
    bytes metadata
);
```

### Contract 2: `AntseedComputePass`

Non-refundable fixed-term pass (recommended terms: `7 days` trial and `30 days`
standard) granting access under a signed compute envelope. Sellers post a 50%
holdback backed by `AntseedSellerPools` stake and anonymous [AIP-3](./aip-3.md)
canary auditing.

#### Canonical `EnvelopeSpec` Schema

Each pass SKU commits to `envelopeHash = keccak256(canonicalJson)` where the
UTF-8 JSON object uses sorted keys and no whitespace:

```json
{
  "dailyWeightedUnits": 8000000,
  "maxConcurrentStreams": 5,
  "models": ["deepseek-v4.1-flash-1214"],
  "p95TtftMs": 5000,
  "minTps": 40,
  "slowLaneUnitsPerHour": 200000,
  "unitWeights": {
    "cachedInput": 0.005,
    "input": 0.25,
    "output": 1.0
  }
}
```

#### EIP-712 Domain and Types

```solidity
// Domain: name = "AntseedComputePass", version = "1",
//         chainId = block.chainid, verifyingContract = address(this)

bytes32 constant PASS_DOMAIN = keccak256("AntseedComputePass");

bytes32 constant PASS_PURCHASE_TYPEHASH = keccak256(
    "PassPurchase(bytes32 passId,bytes32 skuId,address buyer,address seller,uint128 priceUsdc,bytes32 envelopeHash,uint64 termSeconds,uint256 deadline)"
);

bytes32 constant PASS_USAGE_AUTH_TYPEHASH = keccak256(
    "PassUsageAuth(bytes32 passId,uint256 sequence,bytes32 metadataHash,uint256 deadline)"
);
```

`passId = keccak256(abi.encode(PASS_DOMAIN, buyer, seller, salt))`.

#### Holdback, Bond, and AIP-3 Canary Slashing

- **Default parameters** (owner-configurable via `Ownable2Step` with bounds):
  - `PLATFORM_FEE_BPS = 500` (5%, routed immediately to `registry.protocolReserve()`)
  - `HOLDBACK_BPS = 5_000` (50% of the seller's 95% share held in contract escrow
    until `endsAt`; the other 50% transfers to `seller` immediately to fund compute)
  - `MIN_BOND_MULTIPLIER = 10` (seller's active `AntseedSellerPools` stake backing
    must satisfy `poolPower >= MIN_BOND_MULTIPLIER * activeHoldbackUsdc` scaled to
    the configured unit basis before accepting a new `purchasePass`)
  - `CANARY_SLASH_THRESHOLD_BPS = 1_000` (>10% rolling 24-hour canary failure rate)
- **AIP-3 integration (`AntseedPassCanaryAudit`)**:
  - An approved audit registered in `AntseedVerificationResults` holds regular,
    indistinguishable `ComputePass` credentials purchased on active pass sellers
    and sends randomized live prompts through the pass lane.
  - On each check window, the audit records verdicts in
    `AntseedVerificationResults` keyed by `(agentId, skuId)` (`Verdict.SAME` when
    availability, latency, throughput, and model fingerprint match `EnvelopeSpec`;
    `Verdict.DIFF` when rolling 24-hour failure rate exceeds
    `CANARY_SLASH_THRESHOLD_BPS`).
  - Anyone MAY call `slashActivePasses(address seller, bytes32 skuId)` when
    `AntseedVerificationResults` reports an unexpired `Verdict.DIFF` for
    `(agentId, skuId)`. The contract marks affected active passes `Slashed` and
    allocates each pass's escrowed `holdbackAmount` to a pull-based buyer refund
    (`claimSlashRefund(bytes32 passId)`), preventing any single buyer from
    unilaterally triggering a refund.

#### Core Interface

```solidity
interface IAntseedComputePass {
    enum PassStatus { None, Active, Settled, Slashed }

    struct Pass {
        address buyer;
        address seller;
        bytes32 skuId;
        bytes32 envelopeHash;
        uint128 priceUsdc;
        uint128 holdbackAmount;
        uint64 startsAt;
        uint64 endsAt;
        uint256 latestSequence;
        bytes32 metadataHash;
        PassStatus status;
    }

    function purchasePass(
        bytes32 skuId,
        address buyer,
        address seller,
        bytes32 salt,
        uint128 priceUsdc,
        bytes32 envelopeHash,
        uint64 termSeconds,
        uint256 deadline,
        bytes calldata buyerSig,
        bytes calldata sellerSig
    ) external returns (bytes32 passId);

    function purchasePassWithAuthorization(
        bytes32 skuId,
        address buyer,
        address seller,
        bytes32 salt,
        uint128 priceUsdc,
        bytes32 envelopeHash,
        uint64 termSeconds,
        uint256 deadline,
        bytes calldata buyerSig,
        bytes calldata sellerSig,
        uint256 validAfter,
        uint256 validBefore,
        bytes32 nonce,
        bytes calldata eip3009Sig
    ) external returns (bytes32 passId);

    function recordUsage(
        bytes32 passId,
        uint256 sequence,
        bytes calldata metadata,
        uint256 deadline,
        bytes calldata buyerSig
    ) external;

    function claimHoldback(bytes32 passId) external;
    function slashActivePasses(address seller, bytes32 skuId) external;
    function claimSlashRefund(bytes32 passId) external;
}
```

#### Events

```solidity
event PassPurchased(
    bytes32 indexed passId,
    bytes32 indexed skuId,
    address indexed buyer,
    address seller,
    uint128 priceUsdc,
    uint128 upfrontToSeller,
    uint128 holdbackAmount,
    uint128 feePaid,
    bytes32 envelopeHash,
    uint64 endsAt
);
event PassUsageRecorded(bytes32 indexed passId, uint256 sequence, bytes metadata);
event PassHoldbackClaimed(bytes32 indexed passId, address indexed seller, uint128 amount);
event PassSlashed(bytes32 indexed passId, bytes32 indexed skuId, address indexed seller, uint128 refundAmount);
event PassSlashRefundClaimed(bytes32 indexed passId, address indexed buyer, uint128 amount);
```

`claimHoldback` MUST revert until `block.timestamp >= endsAt` and MUST revert if
`status != PassStatus.Active`. `slashActivePasses` MUST process bounded batches
or checkpoint per-SKU slash epochs so gas cost remains bounded regardless of
active pass count.

### Discovery Metadata (`METADATA_VERSION = 22`)

Bump `METADATA_VERSION` from `21` to `22` (`PREPAID_BUNDLES_METADATA_VERSION = 22`,
`COMPUTE_PASS_METADATA_VERSION = 22`) with two optional capabilities on
`PeerMetadata.capabilities`:

- `payments.prepaid-bundle.v1`
- `payments.compute-pass.v1`

Add optional fields on `ProviderAnnouncement`:

- `prepaidBundles`: list of `{ skuId, grossUsdc, rateTermSeconds, rateCard, rateCardHash, bundleContract }`
- `computePasses`: list of `{ skuId, priceUsdc, termSeconds, envelope, envelopeHash, passContract }`

Peers requesting `x-antseed-metadata-version < 22` MUST continue receiving the
existing format without these fields.

### Wire Protocol Messages (`0x5B`–`0x5F`)

Payment opcodes `0x50`–`0x5A` are already assigned (`0x5A` is
`CloseChannelResult`). This AIP assigns the remaining five slots in the payment
range (`0x5B`–`0x5F`), encoded as UTF-8 JSON capped at 64 KiB:

| Opcode | Name | Direction | Purpose |
|---|---|---|---|
| `0x5B` | `BundleAuth` | Buyer -> Seller | EIP-712 `BundleSpendAuth` (+ opening `bundleId` on first use) |
| `0x5C` | `BundleAck` | Seller -> Buyer | Confirms bundle acceptance and remaining `netRemaining` balance |
| `0x5D` | `PassAuth` | Buyer -> Seller | EIP-712 `PassUsageAuth` referencing an active on-chain `passId` |
| `0x5E` | `PassAck` | Seller -> Buyer | Confirms pass acceptance and current concurrency slot |
| `0x5F` | `PassEnvelopeStatus` | Seller -> Buyer | Current 24h weighted units used, slow-lane state, and retry-after |

**Router behavior**: A buyer's local router detects an active
`AntseedComputePass` (or `AntseedPrepaidBundles` balance) for
`(buyer, model)` and auto-pins matching requests to that seller's pass or
bundle lane, falling back to PAYG sellers only on 5xx, timeout, or explicit
`PassEnvelopeStatus` slow-lane rejection when the buyer opts into overflow.

## Rationale

- **Standalone contracts over modifying `AntseedChannels` / `AntseedDeposits`**:
  `AntseedUsageAccounting` already accepts multiple recorders via
  `setUsageRecorder`. Keeping `AntseedChannels` and `AntseedDeposits` frozen
  eliminates migration risk and lets sellers adopt bundles or passes opt-in.
- **Non-refundable deposits + 7-day trial passes over linear vesting**:
  Preserves light-user breakage and removes 48-hour burn-and-cancel Sybil
  drains without needing a per-request SLA oracle.
- **`0x` ANTS emissions on `ComputePass`**: Creates a clear split between
  PAYG (earns ANTS rewards) and flat-rate passes (trades ANTS emissions for
  predictable cash pricing), eliminating zero-traffic wash-trading.
- **AIP-3 canary slashing over bilateral disputes**: Reuses the existing
  `AntseedVerificationResults` verdict contract. Because canaries hold
  indistinguishable passes, sellers cannot selectively throttle real buyers.

## Backwards Compatibility

Strictly additive. Existing `AntseedChannels` (v7), `AntseedDeposits`,
`AntseedUsageAccounting`, `AntseedStats`, and `AntseedVerificationResults`
contracts require zero redeployment. Peers with `METADATA_VERSION < 22` ignore
the new capabilities and continue routing solely over `SpendingAuth` channels.

## Security Considerations

- **Burn-and-cancel Sybil griefing**: Non-refundable purchases and
  canary-only slashing prevent single buyers from extracting compute and
  cancelling for pro-rata refunds across fresh Base wallets.
- **Seller rug and soft-throttling**: The 50% optimistic holdback, `10x`
  seller-pool bond requirement, and anonymous AIP-3 canary probes penalize
  sellers that go offline, degrade TTFT/TPS, or swap models on the pass lane.
  A bounded `maxPassHoldback` cap per SKU limits exposure before canary detection.
- **ANTS emission wash-trading**: `AntseedComputePass` MUST NOT be registered
  in `AntseedUsageAccounting.usageRecorders`, so self-buying passes burns 5%
  hard USDC for 0 ANTS. `AntseedPrepaidBundles` accrues points only on signed
  per-request `BundleSpendAuth` settlements, inheriting AIP-4 wash-trading rules.
- **Proxy-reseller arbitrage**: `maxConcurrentStreams`, rolling 24-hour
  `dailyWeightedUnits`, and `slowLaneUnitsPerHour` bound worst-case compute
  extraction per pass.
- **Cross-contract ID collision**: Domain tags (`BUNDLE_DOMAIN`, `PASS_DOMAIN`)
  inside `bundleId` and `passId` prevent collisions with `AntseedChannels` IDs
  in `AntseedUsageAccounting` and `AntseedStats`.
- **Reentrancy, rounding, and replay**: All token-moving entrypoints MUST use
  `ReentrancyGuard` and checks-effects-interactions. `netTarget` delta math in
  `AntseedPrepaidBundles.settle` prevents dust lockup. EIP-712 domain separation
  and `salt` uniqueness prevent cross-chain and cross-contract signature replay.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE).
