---
aip: 11
title: Prepaid Volume Bundles and Flat-Rate Compute Passes
description: Defines AntseedPrepaidBundles and AntseedComputePass as standalone payment protocols plugging into AntseedUsageAccounting, AntseedStats, and AntseedVerificationResults.
author: Augustas (@Augustas11)
discussions-to: https://github.com/Antseed/antseed/discussions/2348
status: Draft
type: Standards Track
category: Contracts
created: 2027-01-01
requires: 2
---

## Abstract

This AIP specifies two optional, standalone payment protocol contracts that
extend Antseed beyond per-request `SpendingAuth` channels without modifying
`AntseedChannels` or `AntseedDeposits`:

1. **`AntseedPrepaidBundles`**: Non-refundable prepaid USDC volume deposits
   funded by an authorized `funder` wallet and bound to a sign-only `buyer`
   usage identity, in exchange for a 30-day discounted per-token rate card.
   Settlement records gross per-request spend into `AntseedUsageAccounting`
   via its existing multi-recorder surface (`setUsageRecorder` / `accruePoints`),
   with reward accrual gated off (`bundleRewardsEnabled = false`) until a
   companion [AIP-4](./aip-4.md) amendment covers bundle funding and
   `BundleSettled` volume.
2. **`AntseedComputePass`**: Non-refundable 7-day and 30-day flat-rate passes
   with a canonical ABI-encoded compute envelope, a buyer holdback paired with
   an exact-complement reserved on-chain seller USDC bond
   (`holdbackAmount + sellerBondAmount == netAmount`), immutable
   timestamp-indexed adverse verdict history backed by
   `AntseedVerificationResults` (disabled at launch via
   `passCanaryAudit == address(0)` until verifiable canary evidence rules are
   deployed), and `0x` recognized-usage points.

Both contracts collect the protocol's 5% Base USDC fee (`PLATFORM_FEE_BPS =
500`) directly to `registry.protocolReserve()`, support atomic recipient-bound
EIP-3009 `receiveWithAuthorization` funding committed to the full purchase
terms, keep USDC custody and refunds off the `buyer` hot wallet, and integrate
with `AntseedStats` (`writers`) for cumulative token and request telemetry.

## Motivation

`AntseedChannels` settles inference per token via EIP-712 `SpendingAuth`
messages. That works well for pay-as-you-go API traffic, but it does not model
prepaid volume discounts or flat-rate coding-agent subscriptions ($20 to
$200/month). Buyers looking for predictable monthly spend leave Antseed for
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

- **Buyer/funder custody split**: Consistent with Antseed's hot-wallet model,
  `buyer` is strictly the sign-only usage identity that signs EIP-712 usage
  authorizations (`BundleSpendAuth`, `PassUsageAuth`) and receives usage
  accounting and stats attribution. `buyer` MUST NOT be required to hold,
  send, or receive USDC. A separate `funder` address (for example, a cold
  wallet or authorized operator) supplies USDC at purchase time and is stored
  immutably as the sole refund beneficiary on `AntseedComputePass`.

### Shared USDC Funding Rules

`AntseedDeposits.chargeAndCreditPayouts` is restricted to `onlyChannels()`.
Rather than modifying `AntseedDeposits`, both contracts custody USDC directly
via either:

- **Direct funding**: ERC-20 `transferFrom(funder, address(this), amount)` where
  `funder = msg.sender`, or
- **Gasless funding**: EIP-3009
  `IERC3009.receiveWithAuthorization(funder, address(this), amount, validAfter, validBefore, nonce, v, r, s)`
  invoked inside the same atomic purchase transaction (`to == address(this)`).

Contracts MUST NOT use `transferWithAuthorization`. Using
`receiveWithAuthorization` guarantees only the receiving contract can redeem
the authorization. To commit the funder's consent to the **full purchase
terms** (including rate card or envelope and term length), `nonce` MUST equal
the contract's EIP-712 purchase digest:

- `AntseedPrepaidBundles`:
  `nonce = _hashTypedDataV4(keccak256(abi.encode(BUNDLE_OPEN_TYPEHASH, bundleId, funder, buyer, seller, grossAmount, rateCardHash, rateExpiry, deadline)))`
- `AntseedComputePass`:
  `nonce = _hashTypedDataV4(keccak256(abi.encode(PASS_PURCHASE_TYPEHASH, passId, skuId, funder, buyer, seller, priceUsdc, envelopeHash, termSeconds, deadline)))`

Any mismatch reverts with `InvalidAuthNonce`. If any check fails, the entire
transaction reverts and USDC remains with `funder`.

### Protocol Hooks and Rewards Eligibility

- **Protocol fee**: Both contracts enforce `PLATFORM_FEE_BPS = 500` (5%) and
  transfer fees directly to `registry.protocolReserve()`.
- **`AntseedUsageAccounting` (multi-protocol hook) and AIP-4 gate**:
  - `AntseedPrepaidBundles` MAY record accounting metrics via
    `usageAccounting.setUsageRecorder(address(prepaidBundles), true)`, calling
    `accruePoints(bundleId, buyer, seller, grossDelta)` only inside `settle()`
    when signed per-request usage advances `settled`, never inside
    `openBundle()`. However, because bundle funding lives outside
    `AntseedDeposits` and settlements emit `BundleSettled` (not
    `ChannelSettled`), existing [AIP-4](./aip-4.md) wash-trading rules and
    channel-based volume denominators do **not** yet cover bundle settlements.
    Therefore, `AntseedPrepaidBundles` MUST launch with
    `bundleRewardsEnabled = false` (earning `0` reward points in
    `AntseedRewards`) and MUST NOT call `accruePoints(...)` until a companion
    AIP-4 amendment authenticates bundle funding attribution and adds
    `BundleSettled` to AIP-4's organic volume denominator alongside
    `ChannelSettled`. Once enabled after that amendment, bundles inherit
    `AntseedPointsPolicyRegistry`, [AIP-7](./aip-7.md) stake-backed usage caps,
    and verification multipliers.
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

Non-refundable prepaid USDC deposit funded by `funder`, usable by the bound
sign-only `buyer` identity against a single `seller` under an agreed 30-day
discounted per-token rate card. The deposit remains spendable until depleted;
only the rate-card commitment expires after `rateTermSeconds` (default
`30 days`).

#### Canonical `RateCardEntry` Encoding

To eliminate JSON canonicalization and floating-point ambiguity, a bundle's
rate card commits to an ABI-encoded array of integer micro-USD rates:

```solidity
struct RateCardEntry {
    string service;                  // lowercase canonical service slug
    uint64 inputMicroUsdPer1M;       // uncached input price per 1M tokens
    uint64 cachedInputMicroUsdPer1M; // cached input price per 1M tokens
    uint64 outputMicroUsdPer1M;      // output price per 1M tokens
}
```

Implementations MUST sort entries in strictly ascending bytewise UTF-8
lexicographical order by `service` with no duplicate `service` values.
`rateCardHash = keccak256(abi.encode(entries))`.

#### EIP-712 Domain and Types

```solidity
// Domain: name = "AntseedPrepaidBundles", version = "1",
//         chainId = block.chainid, verifyingContract = address(this)

bytes32 constant BUNDLE_DOMAIN = keccak256("AntseedPrepaidBundle");

bytes32 constant BUNDLE_OPEN_TYPEHASH = keccak256(
    "BundleOpen(bytes32 bundleId,address funder,address buyer,address seller,uint128 grossAmount,bytes32 rateCardHash,uint64 rateExpiry,uint256 deadline)"
);

bytes32 constant BUNDLE_SPEND_AUTH_TYPEHASH = keccak256(
    "BundleSpendAuth(bytes32 bundleId,uint128 cumulativeAmount,bytes32 metadataHash)"
);
```

`bundleId = keccak256(abi.encode(BUNDLE_DOMAIN, funder, buyer, seller, salt))`.

#### State and Core Interface

```solidity
interface IAntseedPrepaidBundles {
    enum BundleStatus { None, Active, Depleted }

    struct Bundle {
        address funder;         // supplies USDC; never receives refunds (non-refundable)
        address buyer;          // sign-only hot wallet for BundleSpendAuth & accounting
        address seller;
        uint128 grossDeposit;   // total USDC deposited by funder (6 decimals)
        uint128 feePaid;        // 5% protocol fee paid at open
        uint128 netRemaining;   // initialized to grossDeposit - feePaid, decremented on settle
        uint128 settled;        // cumulative gross spend settled (<= grossDeposit)
        bytes32 rateCardHash;   // keccak256(abi.encode(RateCardEntry[]))
        bytes32 metadataHash;
        uint64 rateExpiry;
        uint64 openedAt;
        BundleStatus status;
    }

    error InvalidAddress();
    error InvalidAmount();
    error InvalidSignature();
    error InvalidAuthNonce();
    error BundleExists();
    error BundleNotActive();
    error DeadlineExpired();
    error NotAuthorized();
    error NonMonotonicAmount();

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
        address funder,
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

- Both bundle entrypoints MUST follow the [shared USDC funding rules](#shared-usdc-funding-rules). Both `buyerSig` and `sellerSig` MUST validate against `BUNDLE_OPEN_TYPEHASH`.
- Immediately on open:
  - `feePaid = (grossAmount * PLATFORM_FEE_BPS) / 10_000`, transferred to
    `registry.protocolReserve()`.
  - `netRemaining = grossAmount - feePaid`.
  - `settled = 0`, `status = BundleStatus.Active`.
- On `settle(bundleId, cumulativeAmount, metadata, buyerSig)`:
  - MUST verify `status == BundleStatus.Active`, `cumulativeAmount > settled`,
    `cumulativeAmount <= grossDeposit`, and `buyerSig` recovers to
    `bundle.buyer` over `BUNDLE_SPEND_AUTH_TYPEHASH` with
    `metadataHash = keccak256(metadata)`.
  - Compute payouts strictly from `netRemaining` (no separate payout counter):
    ```text
    grossDelta   = cumulativeAmount - settled
    netTotal     = grossDeposit - feePaid
    netPaidSoFar = netTotal - netRemaining
    netTarget    = (uint256(cumulativeAmount) * netTotal) / grossDeposit
    netDelta     = netTarget - netPaidSoFar
    ```
  - Update state before external calls: `netRemaining -= netDelta`,
    `settled = cumulativeAmount`, `metadataHash = keccak256(metadata)`, and if
    `settled == grossDeposit` set `status = BundleStatus.Depleted`.
  - Transfer `netDelta` USDC to `seller`.
  - If `bundleRewardsEnabled` is `true` (default `false`; enabled only after a
    companion [AIP-4](./aip-4.md) amendment covers bundle funding and
    `BundleSettled` volume), call
    `usageAccounting.accruePoints(bundleId, buyer, seller, grossDelta)` with
    `grossDelta` (1 point = 1 micro-USDC of gross settled usage).
  - If `stats != address(0)`, MAY call
    `stats.recordMetadata(agentId, buyer, bundleId, metadata)`.
- `openBundle` and `openBundleWithAuthorization` are non-refundable; unused
  balance stays spendable by `buyer` with `seller` indefinitely (after
  `rateExpiry`, the seller MAY apply its standard published PAYG rate card).

#### Events

```solidity
event BundleOpened(
    bytes32 indexed bundleId,
    address indexed funder,
    address indexed buyer,
    address seller,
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
standard) funded by `funder` and bound to a sign-only `buyer` usage identity
under a signed compute envelope. Every active pass is backed by:

1. a buyer holdback (`holdbackAmount = (netAmount * HOLDBACK_BPS) / 10_000`,
   default `HOLDBACK_BPS = 5_000`) escrowed inside `AntseedComputePass`, and
2. an exact-complement reserved on-chain seller USDC bond
   (`sellerBondAmount = netAmount - holdbackAmount`) locked inside
   `AntseedComputePass` until `disputeDeadline`.

Combined, `holdbackAmount + sellerBondAmount == 100%` of the buyer's net USDC
(`priceUsdc - feePaid`), fully refundable to `pass.funder` on an eligible
adverse on-chain verdict.

#### Canonical `EnvelopeSpec` Encoding

To eliminate JSON canonicalization and floating-point ambiguity, each pass SKU
commits to an ABI-encoded Solidity struct using integer basis points (out of
`10_000`):

```solidity
struct EnvelopeSpec {
    string[] models;             // lowercase canonical slugs, strictly sorted & deduplicated
    uint32 maxConcurrentStreams;
    uint64 dailyWeightedUnits;
    uint64 slowLaneUnitsPerHour;
    uint32 p95TtftMs;
    uint32 minTps;
    uint32 inputWeightBps;       // e.g. 2500 = 0.25x
    uint32 cachedInputWeightBps; // e.g. 50   = 0.005x
    uint32 outputWeightBps;      // e.g. 10000 = 1.0x
}
```

Implementations MUST validate that `models` is non-empty, lowercase UTF-8,
strictly ascending bytewise lexicographically with no duplicates, and that
`envelopeHash = keccak256(abi.encode(spec))`. For example, a DeepSeek V4.1
Flash pass uses `models = ["deepseek-v4.1-flash-1214"]`,
`maxConcurrentStreams = 5`, `dailyWeightedUnits = 8_000_000`,
`slowLaneUnitsPerHour = 200_000`, `p95TtftMs = 5_000`, `minTps = 40`,
`inputWeightBps = 2_500`, `cachedInputWeightBps = 50`, and
`outputWeightBps = 10_000`.

`derivePassServiceHash(skuId, envelopeHash) := keccak256(abi.encode("antseed.pass.v1", skuId, envelopeHash))`.

#### EIP-712 Domain and Types

```solidity
// Domain: name = "AntseedComputePass", version = "1",
//         chainId = block.chainid, verifyingContract = address(this)

bytes32 constant PASS_DOMAIN = keccak256("AntseedComputePass");

bytes32 constant PASS_PURCHASE_TYPEHASH = keccak256(
    "PassPurchase(bytes32 passId,bytes32 skuId,address funder,address buyer,address seller,uint128 priceUsdc,bytes32 envelopeHash,uint64 termSeconds,uint256 deadline)"
);

bytes32 constant PASS_USAGE_AUTH_TYPEHASH = keccak256(
    "PassUsageAuth(bytes32 passId,uint256 sequence,bytes32 metadataHash,uint256 deadline)"
);
```

`passId = keccak256(abi.encode(PASS_DOMAIN, funder, buyer, seller, salt))`.

#### On-Chain Verdict Source (`IAntseedVerificationResults` + `AntseedPassCanaryAudit`)

[AIP-3](./aip-3.md) defines pluggable buyer-local verifier SDKs; it does not
publish shared on-chain verdicts, and AIP-3 buyer-local verdicts MUST NOT be
used as a shared slashing input. This AIP defines the interface to the
deployed **`AntseedVerificationResults`** contract
(`packages/contracts/interfaces/IAntseedVerificationResults.sol`) via a
companion on-chain audit contract, **`AntseedPassCanaryAudit`**, approved by
`verificationResults.setAudit(address(passCanaryAudit), true)`.

**Safe launch gate (slashing disabled until audit evidence is live)**:
`AntseedComputePass` MUST launch with `passCanaryAudit == address(0)`
(escrow-only, automatic bond slashing disabled) until a companion Pass Canary
Audit specification is deployed and audited. Before `recordPassDiff` can append
a slash-triggering `Verdict.DIFF` timestamp, `AntseedPassCanaryAudit` MUST
enforce the following minimum verifiable evidence rules:

- **Governance-approved auditor quorum**: At least `Q` distinct auditors from a
  governance-controlled registry (separate from AIP-3 buyer-local verifiers)
  MUST submit EIP-712 signed `CanaryObservation` attestations:
  ```solidity
  struct CanaryObservation {
      uint256 agentId;
      bytes32 passServiceHash; // derivePassServiceHash(skuId, envelopeHash)
      uint64 windowStart;
      uint64 windowEnd;
      uint16 sampleCount;
      uint16 failedCount;
      bytes32 transcriptRoot;  // non-zero Merkle root of signed seller responses & request metadata
      uint256 nonce;
  }
  ```
- **Deterministic sampling and threshold**: Each observation window MUST have
  `sampleCount >= MIN_CANARY_SAMPLES`, all quorum attestations MUST agree on
  `(agentId, passServiceHash, windowStart, windowEnd)`, the attested failure
  rate MUST satisfy `(uint256(failedCount) * 10_000) / sampleCount > CANARY_SLASH_THRESHOLD_BPS`
  (default `1_000`, i.e., 10%), and `transcriptRoot` MUST be non-zero so a
  single misreporting service cannot slash active passes.

```solidity
interface IAntseedPassCanaryAudit {
    /// @notice Returns true iff an adverse Verdict.DIFF for (agentId, passServiceHash)
    ///         recorded at index i >= cursorStart has timestamp t <= maxTsInclusive.
    function hasDiffAfterCursor(
        uint256 agentId,
        bytes32 passServiceHash,
        uint256 cursorStart,
        uint64 maxTsInclusive
    ) external view returns (bool);

    function diffCount(uint256 agentId, bytes32 passServiceHash) external view returns (uint256);
    function diffTimestampAt(uint256 agentId, bytes32 passServiceHash, uint256 index) external view returns (uint64);
}
```

- **Immutable timestamped verdict history**: Whenever
  `AntseedPassCanaryAudit` accepts a quorum-verified failure report, it MUST
  atomically:
  1. call `verificationResults.record(agentId, passServiceHash, envelopeHash, Verdict.DIFF, validUntilEpoch)`, and
  2. append `uint64(block.timestamp)` to an append-only, monotonically sorted
     array `_diffTimestamps[agentId][passServiceHash]`.
- Because `_diffTimestamps` is append-only, later adverse verdicts or expired
  `validUntilEpoch` windows NEVER erase earlier verdict records.
- **Same-block purchase cursor (`diffCursorStart`)**: At purchase time,
  `AntseedComputePass` snapshots:
  ```text
  p.diffCursorStart = (passCanaryAudit == address(0))
      ? 0
      : passCanaryAudit.diffCount(agentId, derivePassServiceHash(skuId, envelopeHash))
  ```
  `hasDiffAfterCursor(agentId, passServiceHash, cursorStart, maxTsInclusive)`
  checks whether `cursorStart < _diffTimestamps.length` and
  `_diffTimestamps[cursorStart] <= maxTsInclusive` (O(1) since the array is
  monotonically sorted). Any verdict recorded *before* the purchase transaction
  — even earlier in the **exact same block** with the same `block.timestamp` —
  sits at an index `< cursorStart` and can NEVER slash pass `p`.
- **Canonical slash predicate (`isPassSlashed`)**: Defined once here and
  referenced by both seller payout and funder refund logic:
  ```text
  isPassSlashed(p) := passCanaryAudit != address(0) &&
      passCanaryAudit.hasDiffAfterCursor(
          p.agentId,
          derivePassServiceHash(p.skuId, p.envelopeHash),
          p.diffCursorStart,
          p.disputeDeadline
      )
  ```
  `disputeDeadline` is `endsAt + DISPUTE_WINDOW` stored immutably at
  purchase and is inclusive for verdicts (`t <= p.disputeDeadline`). Verdicts
  recorded before the purchase transaction (`index < p.diffCursorStart`) or
  after `p.disputeDeadline` (`t > p.disputeDeadline`) MUST NOT slash pass `p`,
  even within the same 7-day epoch.

#### Core Interface

```solidity
interface IAntseedComputePass {
    enum PassStatus { None, Active, Settled, Slashed }

    struct Pass {
        address funder;             // supplies USDC; sole beneficiary of claimSlashRefund
        address buyer;              // sign-only hot wallet for PassUsageAuth & stats
        address seller;
        uint256 agentId;            // seller ERC-8004 agentId at purchase
        bytes32 skuId;
        bytes32 envelopeHash;       // keccak256(abi.encode(EnvelopeSpec))
        uint128 priceUsdc;
        uint128 holdbackAmount;     // floor(netAmount * HOLDBACK_BPS / 10_000) escrowed until disputeDeadline
        uint128 sellerBondAmount;   // netAmount - holdbackAmount reserved from bondBalance[seller]
        uint64 startsAt;            // exact block.timestamp at purchase
        uint64 endsAt;              // startsAt + termSeconds
        uint64 disputeDeadline;     // immutable endsAt + DISPUTE_WINDOW
        uint256 diffCursorStart;    // passCanaryAudit.diffCount snapshot at purchase
        uint256 latestSequence;
        bytes32 metadataHash;
        PassStatus status;
    }

    error InvalidAddress();
    error InvalidAmount();
    error InvalidSignature();
    error InvalidAuthNonce();
    error PassExists();
    error PassNotActive();
    error DeadlineExpired();
    error NotAuthorized();
    error InsufficientPoolPower();
    error InsufficientSellerBond();
    error BondLocked();
    error DisputeWindowOpen();
    error PassSlashEligible();
    error PassNotSlashEligible();
    error NonMonotonicSequence();

    // Seller collateral management
    function depositBond(uint128 amount) external;
    function withdrawBond(uint128 amount) external;
    function bondBalance(address seller) external view returns (uint128);
    function reservedBond(address seller) external view returns (uint128);

    // Pass lifecycle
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
        address funder,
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

    // Seller payout and funder refund (both evaluate isPassSlashed)
    function claimHoldback(bytes32 passId) external;
    function claimSlashRefund(bytes32 passId) external;
}
```

#### Holdback, Bond, and Slashing Rules

- **Default parameters and exact USDC base-unit math** (owner-configurable via
  `Ownable2Step` with bounds):
  - `PLATFORM_FEE_BPS = 500` (5%, routed immediately to `registry.protocolReserve()`)
  - `HOLDBACK_BPS = 5_000` (default 50% of `netAmount`)
  - `DISPUTE_WINDOW = 86_400` seconds (24 hours after `endsAt`)
  - `CANARY_SLASH_THRESHOLD_BPS = 1_000` (>10% canary failure rate over a quorum-attested window)
  - `MIN_CANARY_SAMPLES` (minimum sample count per quorum window)
  - `minPoolPowerForPasses` (purchase-time admission gate against
    `AntseedSellerPools.poolWeightAtEpoch(agentId, currentEpoch)`; **not**
    treated as reserved slashable collateral, because stakers can move or
    withdraw pool positions under [AIP-2](./aip-2.md)).
  - **Exact integer division (6-decimal USDC base units)**:
    ```text
    feePaid          = (priceUsdc * PLATFORM_FEE_BPS) / 10_000
    netAmount        = priceUsdc - feePaid
    holdbackAmount   = (netAmount * HOLDBACK_BPS) / 10_000
    upfrontAmount    = netAmount - holdbackAmount
    sellerBondAmount = netAmount - holdbackAmount
    ```
    Deriving `sellerBondAmount` as the exact complement of `holdbackAmount`
    guarantees `holdbackAmount + sellerBondAmount == netAmount` and
    `upfrontAmount == sellerBondAmount` for every odd or even `netAmount`, even
    if `HOLDBACK_BPS` is configured to a value other than `5_000`. Both
    `holdbackAmount` and `sellerBondAmount` are stored immutably on `Pass` at
    purchase.
- **Purchase checks**: Both pass entrypoints MUST follow the
  [shared USDC funding rules](#shared-usdc-funding-rules), validate `buyerSig`
  and `sellerSig` against `PASS_PURCHASE_TYPEHASH`, and additionally verify:
  1. `sellerPools.poolWeightAtEpoch(agentId, currentEpoch) >= minPoolPowerForPasses`
     (otherwise revert `InsufficientPoolPower`), and
  2. `bondBalance[seller] - reservedBond[seller] >= sellerBondAmount`
     (otherwise revert `InsufficientSellerBond`).
  Then store `startsAt = uint64(block.timestamp)`, `endsAt = startsAt + termSeconds`,
  `disputeDeadline = endsAt + DISPUTE_WINDOW`,
  `diffCursorStart = (passCanaryAudit == address(0)) ? 0 : passCanaryAudit.diffCount(agentId, derivePassServiceHash(skuId, envelopeHash))`,
  immutable `holdbackAmount`, and `sellerBondAmount`; increment
  `reservedBond[seller] += sellerBondAmount`, route `feePaid` to
  `registry.protocolReserve()`, transfer `upfrontAmount` to `seller`, and keep
  `holdbackAmount` in contract escrow.
- **Bond lock invariant**: `withdrawBond(amount)` MUST revert with `BondLocked`
  whenever `bondBalance[seller] - amount < reservedBond[seller]`.
- **Strict slash precedence over seller payout**:
  - `claimHoldback(passId)` MUST revert with `PassNotActive` if
    `p.status != PassStatus.Active`, revert with `DisputeWindowOpen` if
    `block.timestamp <= p.disputeDeadline` (strict `>`: the inclusive verdict
    window MUST be fully closed before seller payout to prevent same-block
    front-running), and revert with `PassSlashEligible` if `isPassSlashed(p)`
    (as defined in On-Chain Verdict Source) returns `true`. An eligible adverse
    verdict ALWAYS takes precedence over seller payout regardless of
    transaction ordering or subsequent verdicts. Otherwise, set
    `p.status = PassStatus.Settled`, release
    `reservedBond[p.seller] -= p.sellerBondAmount`, and transfer
    `p.holdbackAmount` to `p.seller`.
  - `claimSlashRefund(passId)` requires `p.status == PassStatus.Active` and
    `isPassSlashed(p) == true` (otherwise revert `PassNotSlashEligible`). Set
    `p.status = PassStatus.Slashed`, decrement
    `reservedBond[p.seller] -= p.sellerBondAmount` and
    `bondBalance[p.seller] -= p.sellerBondAmount`, and transfer
    `p.holdbackAmount + p.sellerBondAmount` (exact `netAmount`) exclusively to
    **`p.funder`**. Processing is O(1) per pass with no batch loops or
    overwritable slots.
- **Single-buyer immunity**: Individual buyers cannot self-trigger
  `claimSlashRefund`; only a quorum-verified `AntseedPassCanaryAudit`
  `Verdict.DIFF` timestamp at `index >= p.diffCursorStart` with
  `t <= p.disputeDeadline` opens slash eligibility.

#### Events

```solidity
event SellerBondDeposited(address indexed seller, uint128 amount, uint128 newBalance);
event SellerBondWithdrawn(address indexed seller, uint128 amount, uint128 newBalance);
event PassPurchased(
    bytes32 indexed passId,
    bytes32 indexed skuId,
    address indexed funder,
    address buyer,
    address seller,
    uint128 priceUsdc,
    uint128 upfrontToSeller,
    uint128 holdbackAmount,
    uint128 sellerBondAmount,
    uint128 feePaid,
    bytes32 envelopeHash,
    uint64 startsAt,
    uint64 endsAt,
    uint64 disputeDeadline
);
event PassUsageRecorded(bytes32 indexed passId, uint256 sequence, bytes metadata);
event PassHoldbackClaimed(bytes32 indexed passId, address indexed seller, uint128 amount);
event PassSlashRefundClaimed(bytes32 indexed passId, address indexed funder, uint128 amount);
```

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

### Wire Protocol Messages (`0x5B`-`0x5F`)

Payment opcodes `0x50`-`0x5A` are already assigned (`0x5A` is
`CloseChannelResult`). This AIP assigns the remaining five slots in the payment
range (`0x5B`-`0x5F`).

**Common encoding and correlation rules**:
- Payloads are UTF-8 JSON capped at 64 KiB, matching `04-payments.md`.
- All `uint128` / `uint256` values MUST be encoded as base-10 decimal strings.
- All addresses, `bytes32` values, and 65-byte secp256k1 signatures MUST be
  `0x`-prefixed lowercase hex strings.
- Every `0x5B`, `0x5C`, `0x5D`, and `0x5E` frame MUST carry a non-empty
  `requestId` (string, matching an in-flight `HttpRequest.requestId`) so
  concurrent in-flight requests are correlated unambiguously; receivers MUST
  reject frames with missing or mismatched `requestId` or unnegotiated
  capabilities.
- **Exception for unsolicited `0x5F` (`PassEnvelopeStatus`)**: A proactive
  `PassEnvelopeStatus` push MAY carry `requestId: ""`. When `requestId` is
  empty, the receiver MUST validate that `payments.compute-pass.v1` was
  negotiated and that `passId` matches an active pass owned by the connected
  buyer/peer, rejecting updates for unknown or inactive `passId` values.
- A peer MUST NOT send opcodes `0x5B`-`0x5C` unless the remote peer advertised
  `payments.prepaid-bundle.v1`, and MUST NOT send `0x5D`-`0x5F` unless the remote
  peer advertised `payments.compute-pass.v1`.
- Standard rejection codes (`rejectCode` field on `BundleAck` / `PassAck`):
  `invalid_auth`, `insufficient_balance`, `pending_auth`, `bundle_expired`,
  `pass_inactive`, `pass_slashed`, `concurrency_limit`, `envelope_throttled`,
  `unsupported`.

#### Bundle reservation and settlement (`0x5B` `BundleAuth` & `0x5C` `BundleAck`)

Actual output tokens are unknown at admission, so metering has two stages:
reserve the estimated maximum cost (`admit`), then settle the delivered usage
(`bill` and `finalize`). The names in parentheses are the wire `phase` values.

Sellers MUST track three distinct per-bundle liabilities (all in 6-decimal USDC
micro-units):

- `lastSignedCumulative`: highest valid buyer-signed `cumulativeAmount` accepted
  in `finalize` (starts at `0`, always `>= bundle.settled`).
- `billedUnsignedMicro`: sum of `actualCost` amounts emitted in `bill` frames
  that are not yet covered by a valid `finalize` signature.
- `inflightReservedMicro`: sum of `estimatedMaxCost` reservations held for
  `admit`ted requests that have not yet emitted `bill`.

1. **Admit (`phase: "admit"`)**: Buyer sends `BundleAuth` with
   `estimatedMaxCost` alongside `HttpRequest`. Seller verifies bundle active
   status, `billedUnsignedMicro <= maxUnsignedDebt`, and full backing across
   all three liabilities:
   ```text
   lastSignedCumulative + billedUnsignedMicro + inflightReservedMicro + estimatedMaxCost <= bundle.grossDeposit
   ```
   If valid, seller atomically sets `inflightReservedMicro += estimatedMaxCost`,
   stores the reservation keyed by `requestId`, and replies
   `BundleAck(phase: "admit", status: "accepted", reservedAmount)`.
2. **Bill (`phase: "bill"`)**: After `HttpResponse` / `HttpResponseEnd` (or
   mid-stream cancellation), seller computes `actualCost` from actual delivered
   `(inputTokens, cachedInputTokens, outputTokens)` using the bundle rate card
   when `timestamp <= bundle.rateExpiry` (else published PAYG), atomically
   moves the liability from reservation to unsigned debt
   (`inflightReservedMicro -= reservedForReq; billedUnsignedMicro += actualCost`),
   and sends `BundleAck(phase: "bill", requestId, actualCost, inputTokens, cachedInputTokens, outputTokens, requiredCumulative)`.
   - On seller `5xx` with `0` output tokens delivered, seller MUST send
     `actualCost: "0"` and atomically execute `inflightReservedMicro -= reservedForReq`
     with no buyer signature required.
   - On buyer mid-stream disconnect, seller bills only prompt tokens plus output
     tokens transmitted before disconnect.
3. **Finalize (`phase: "finalize"`)**: Buyer verifies `actualCost` against its
   local token count and rate card, computes the next monotonic cumulative
   amount (`lastSignedCumulative + actualCost`) serialized strictly in
   finalization order across concurrent streams, signs `BundleSpendAuth`, and
   sends `BundleAuth(phase: "finalize", requestId, bundleId, cumulativeAmount, metadata, metadataHash, buyerSig)`.
   Seller verifies the signature (`delta = cumulativeAmount - lastSignedCumulative`),
   atomically sets `lastSignedCumulative = cumulativeAmount` and
   `billedUnsignedMicro -= delta`, and replies
   `BundleAck(phase: "finalize", status: "accepted", cumulativeAmount, grossRemaining)`.
   If `billedUnsignedMicro` exceeds `maxUnsignedDebt`, seller rejects new
   `phase: "admit"` requests with `rejectCode: "pending_auth"` until the buyer
   catches up with `phase: "finalize"`.

#### `0x5B` `BundleAuth` (Buyer -> Seller)
| Field | Type | Required | Description |
|---|---|---|---|
| `phase` | `"admit" \| "finalize"` | yes | Lifecycle stage |
| `requestId` | string | yes | Matches the `HttpRequest.requestId` |
| `bundleId` | bytes32 hex | yes | Active `AntseedPrepaidBundles` identifier |
| `estimatedMaxCost` | decimal string (`uint128`) | on `"admit"` | Upper-bound cost reserved for this request |
| `cumulativeAmount` | decimal string (`uint128`) | on `"finalize"` | Monotonic cumulative gross USDC micro-units |
| `metadata` | hex string | on `"finalize"` | Encoded cumulative token/request metadata |
| `metadataHash` | bytes32 hex | on `"finalize"` | `keccak256(metadata)` |
| `buyerSig` | 65-byte hex | on `"finalize"` | EIP-712 `BundleSpendAuth` signature from `bundle.buyer` |

#### `0x5C` `BundleAck` (Seller -> Buyer)
| Field | Type | Required | Description |
|---|---|---|---|
| `phase` | `"admit" \| "bill" \| "finalize"` | yes | Lifecycle stage |
| `requestId` | string | yes | Correlates to the matching `BundleAuth` and `HttpRequest` |
| `bundleId` | bytes32 hex | yes | Bundle identifier |
| `status` | `"accepted" \| "rejected"` | on `"admit"`, `"finalize"` | Acceptance verdict |
| `reservedAmount` | decimal string (`uint128`) | on `"admit"` accepted | Amount locked for this request |
| `actualCost` | decimal string (`uint128`) | on `"bill"` | Actual delivered gross cost (may be `"0"`) |
| `inputTokens` | decimal string (`uint256`) | on `"bill"` | Uncached input tokens billed |
| `cachedInputTokens` | decimal string (`uint256`) | on `"bill"` | Cached input tokens billed |
| `outputTokens` | decimal string (`uint256`) | on `"bill"` | Output tokens delivered and billed |
| `requiredCumulative` | decimal string (`uint128`) | on `"bill"` | Seller's expected cumulative after this request |
| `cumulativeAmount` | decimal string (`uint128`) | on `"finalize"` accepted | Highest accepted gross cumulative spend |
| `grossRemaining` | decimal string (`uint128`) | on `"finalize"` accepted | `grossDeposit - cumulativeAmount` |
| `rejectCode` | string | when rejected | One of the standard rejection codes |

#### `0x5D` `PassAuth` (Buyer -> Seller)
| Field | Type | Required | Description |
|---|---|---|---|
| `requestId` | string | yes | Matches the `HttpRequest.requestId` entering the pass lane |
| `passId` | bytes32 hex | yes | Active `AntseedComputePass` identifier |
| `sequence` | decimal string (`uint256`) | yes | Strictly monotonic usage receipt sequence |
| `metadata` | hex string | yes | Encoded cumulative token/request metadata |
| `metadataHash` | bytes32 hex | yes | `keccak256(metadata)` |
| `deadline` | decimal string (`uint256`) | yes | Unix timestamp expiry for the signature |
| `buyerSig` | 65-byte hex | yes | EIP-712 `PassUsageAuth` signature from `pass.buyer` |

#### `0x5E` `PassAck` (Seller -> Buyer)
| Field | Type | Required | Description |
|---|---|---|---|
| `requestId` | string | yes | Correlates to the exact concurrent `PassAuth` and `HttpRequest` |
| `passId` | bytes32 hex | yes | Pass identifier |
| `sequence` | decimal string (`uint256`) | yes | Sequence echoed from the correlated `PassAuth` |
| `status` | `"accepted" \| "rejected"` | yes | Acceptance verdict |
| `slot` | integer (`>= 1`) | when accepted | Assigned concurrency slot (`<= maxConcurrentStreams`) |
| `rejectCode` | string | when rejected | One of the standard rejection codes |

#### `0x5F` `PassEnvelopeStatus` (Seller -> Buyer)
| Field | Type | Required | Description |
|---|---|---|---|
| `requestId` | string | yes | Request correlation ID (or `""` for proactive updates) |
| `passId` | bytes32 hex | yes | Pass identifier |
| `weightedUnits24h` | decimal string (`uint256`) | yes | Rolling 24h weighted units consumed |
| `dailyWeightedUnits` | decimal string (`uint256`) | yes | SKU daily full-speed budget |
| `inSlowLane` | boolean | yes | `true` when throttled to `slowLaneUnitsPerHour` |
| `activeSlots` | integer | yes | Currently occupied concurrency slots |
| `retryAfterMs` | integer | yes | Suggested backoff in ms (`0` if ready) |

#### Concurrent Request Correlation Examples

Concurrent bundle flow (`req_b1` finishes below its reservation while `req_b2` is still streaming):

```json
// Buyer -> Seller (0x5B BundleAuth, admit req_b1 with 500000 ceiling)
{ "phase": "admit", "requestId": "req_b1", "bundleId": "0x2222...2222", "estimatedMaxCost": "500000" }

// Buyer -> Seller (0x5B BundleAuth, admit req_b2 concurrently)
{ "phase": "admit", "requestId": "req_b2", "bundleId": "0x2222...2222", "estimatedMaxCost": "300000" }

// Seller -> Buyer (0x5C BundleAck, req_b1 finishes with 120000 actual cost)
{
  "phase": "bill", "requestId": "req_b1", "bundleId": "0x2222...2222",
  "actualCost": "120000", "inputTokens": "10000", "cachedInputTokens": "8000",
  "outputTokens": "250", "requiredCumulative": "120000"
}

// Buyer -> Seller (0x5B BundleAuth, finalize exactly 120000; req_b2 remains in flight)
{
  "phase": "finalize", "requestId": "req_b1", "bundleId": "0x2222...2222",
  "cumulativeAmount": "120000", "metadata": "0x0000...",
  "metadataHash": "0xeeee...eeee", "buyerSig": "0xffff...1b"
}
```

Concurrent pass flow (`req_01` and `req_02` in flight simultaneously):

```json
// Buyer -> Seller (0x5D PassAuth, stream 1)
{
  "requestId": "req_01",
  "passId": "0x1111...1111",
  "sequence": "42",
  "metadata": "0x0000...",
  "metadataHash": "0xaaaa...aaaa",
  "deadline": "1798776000",
  "buyerSig": "0xbbbb...1b"
}

// Buyer -> Seller (0x5D PassAuth, stream 2, in flight before req_01 acks)
{
  "requestId": "req_02",
  "passId": "0x1111...1111",
  "sequence": "43",
  "metadata": "0x0000...",
  "metadataHash": "0xcccc...cccc",
  "deadline": "1798776000",
  "buyerSig": "0xdddd...1c"
}

// Seller -> Buyer (0x5E PassAck, out-of-order response correlated by requestId)
{ "requestId": "req_02", "passId": "0x1111...1111", "sequence": "43", "status": "accepted", "slot": 2 }

// Seller -> Buyer (0x5E PassAck, correlated to req_01)
{ "requestId": "req_01", "passId": "0x1111...1111", "sequence": "42", "status": "rejected", "rejectCode": "concurrency_limit" }
```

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
- **Separate `funder` and `buyer` identities**: Matches Antseed's sign-only
  buyer hot-wallet security model so cold/operator wallets keep full custody
  of USDC funding and slash refunds.
- **Full-terms EIP-3009 nonce**: Binding `nonce` to the EIP-712 purchase digest
  guarantees a gasless funder authorization cannot be redirected to altered
  rate cards, envelopes, or term lengths even if `buyer` and `seller` collude.
- **Append-only timestamped verdict history over epoch checkpoints**: Exact
  `uint64` timestamps avoid 7-day epoch boundary false positives/negatives, and
  an append-only array prevents later adverse verdicts from overwriting older
  passes' refund eligibility.
- **Canonical ABI structs over sorted JSON**: Integer basis-point structs hashed
  with `abi.encode` guarantee identical digests across Solidity, TypeScript,
  Python, and Go implementations without float or whitespace edge cases.
- **Two-phase bundle metering**: Separating `admit` reservation from post-stream
  `bill` / `finalize` ensures buyers pay only for delivered output tokens while
  protecting sellers against unbounded concurrent unsigned debt.
- **Reserved seller USDC bond alongside purchase-time pool power**: Because
  `AntseedSellerPools` positions can be moved or withdrawn under AIP-2, only an
  explicit USDC bond locked through `disputeDeadline` guarantees 100%
  net-purchase refund solvency on slash.
- **`0x` ANTS emissions on `ComputePass`**: Creates a clear split between
  PAYG (earns ANTS rewards) and flat-rate passes (trades ANTS emissions for
  predictable cash pricing), eliminating zero-traffic wash-trading.

## Backwards Compatibility

Strictly additive. Existing `AntseedChannels` (v7), `AntseedDeposits`,
`AntseedUsageAccounting`, `AntseedStats`, and `AntseedVerificationResults`
contracts require zero redeployment. Peers with `METADATA_VERSION < 22` ignore
the new capabilities and continue routing solely over `SpendingAuth` channels.

## Test Cases

1. **Bundle split vs one-shot settlement (zero dust at depletion)**:
   - *Setup*: `grossDeposit = 19_000_000` ($19), `PLATFORM_FEE_BPS = 500`
     (`feePaid = 950_000`, `netRemaining = 18_050_000`).
   - *Input A (split)*: `settle` at `cumulativeAmount = 3_333_333`, then
     `7_777_777`, then `19_000_000`.
   - *Input B (one-shot)*: `settle` directly at `cumulativeAmount = 19_000_000`.
   - *Expected*: In both cases, sum of `netDelta` equals exactly `18_050_000`,
     final `netRemaining == 0`, `status == BundleStatus.Depleted`, and sum of
     `grossDelta` passed to `usageAccounting.accruePoints` equals `19_000_000`.
2. **Duplicate and non-monotonic `BundleSpendAuth` rejection**:
   - *Input*: After settling `cumulativeAmount = 5_000_000`, replay `settle`
     with `cumulativeAmount = 5_000_000` and then `4_999_999`.
   - *Expected*: Both revert with `NonMonotonicAmount`; `netRemaining` and
     `usageAccounting` totals remain unchanged.
3. **Gasless EIP-3009 `receiveWithAuthorization` with separate `funder` and `buyer`**:
   - *Input*: Hot wallet `buyer` holds `0` USDC; cold wallet `funder` signs
     `receiveWithAuthorization` with `to = address(bundles)` and
     `nonce = bundleOpenDigest`. Test (a) valid submission, (b) expired
     `deadline`, and (c) **term-substitution negative test** where `buyer` and
     `seller` keep `bundleId` and `grossAmount` identical but change
     `rateExpiry` (or `termSeconds` / `envelopeHash` on a pass) while reusing
     `funder`'s original `eip3009Sig`.
   - *Expected*: (a) Succeeds atomically with `bundle.funder == funder`,
     `bundle.buyer == buyer`. (b) Reverts `DeadlineExpired` with zero stranded
     USDC. (c) Reverts `InvalidAuthNonce` with zero USDC moved.
4. **Two-phase bundle streaming under-usage settlement**:
   - *Input*: Buyer sends `BundleAuth(phase: "admit", requestId: "req_b1", estimatedMaxCost: "500000")`.
     Stream completes early with actual cost `120_000`. Seller sends
     `BundleAck(phase: "bill", actualCost: "120000", requiredCumulative: "120000")`.
     Buyer finalizes `cumulativeAmount: "120000"` and seller calls `settle`.
   - *Expected*: Contract settles exactly `120_000` (not `500_000`), reservation
     is released, and remaining `grossDeposit - 120_000` stays available.
5. **Exact timestamp and same-block slash boundaries**:
   - *Setup*: Pass purchased in block `B` at `startsAt = T0`, `endsAt = T0 + 7 days`,
     `disputeDeadline = endsAt + 86_400`, with `diffCursorStart = C0`.
   - *Input A (same-block pre-purchase)*: `Verdict.DIFF` recorded earlier in
     block `B` at timestamp `T0` (index `C0 - 1`).
   - *Input B (post-deadline)*: `Verdict.DIFF` recorded at `disputeDeadline + 1`
     (same epoch as `disputeDeadline`).
   - *Input C (same-block deadline race)*: `Verdict.DIFF` recorded at exact
     `block.timestamp == disputeDeadline` (index `C0`).
   - *Expected*: (A) and (B) return `false` from `hasDiffAfterCursor`;
     `claimSlashRefund` reverts `PassNotSlashEligible`. (C) At
     `block.timestamp == disputeDeadline`, `claimHoldback` reverts
     `DisputeWindowOpen` regardless of transaction order inside that block,
     `hasDiffAfterCursor` returns `true`, and `claimSlashRefund` succeeds.
     When no qualifying verdict exists, `claimHoldback` succeeds only at
     `block.timestamp > disputeDeadline`.
6. **Later adverse verdict preserves earlier pass refund eligibility**:
   - *Input*: Pass `p1` has `diffCursorStart = C0` and `disputeDeadline = T1`.
     `AntseedPassCanaryAudit` records `Verdict.DIFF` at index `C0` with
     timestamp `T_a <= T1`. Before `p1` is claimed, a second `Verdict.DIFF` is
     recorded at `T_b > T1` (and `validUntilEpoch` for the earlier verdict
     passes).
   - *Expected*: `passCanaryAudit.hasDiffAfterCursor(agentId, derivePassServiceHash(p1.skuId, p1.envelopeHash), C0, T1)`
     still returns `true` (because `T_a` remains at index `C0`).
     `claimHoldback(p1)` reverts `PassSlashEligible`, and `claimSlashRefund(p1)`
     transfers `holdbackAmount + sellerBondAmount` exclusively to `p1.funder`
     (`buyer` receives `0`).
7. **Bundle billed-unsigned debt stays reserved against admission**:
   - *Setup*: `grossDeposit = 1_000_000` (1.00 USDC), `lastSignedCumulative = 0`,
     `maxUnsignedDebt = 800_000` (0.80 USDC).
   - *Input*: Request 1 is admitted for `600_000` and finishes with
     `BundleAck(phase: "bill", actualCost: "600000")` (still unsigned, so
     `inflightReservedMicro = 0`, `billedUnsignedMicro = 600_000 <= maxUnsignedDebt`).
     Before `finalize`, buyer sends Request 2 `BundleAuth(phase: "admit", estimatedMaxCost: "600000")`.
   - *Expected*: Admission check evaluates
     `0 + 600_000 + 0 + 600_000 = 1_200_000 > 1_000_000` and rejects Request 2
     with `rejectCode: "insufficient_balance"`.
8. **Odd base-unit pass holdback and bond complement**:
   - *Setup*: `netAmount = 1_000_001` (with `HOLDBACK_BPS = 5_000`).
   - *Expected*: Contract stores `holdbackAmount = 500_000`,
     `upfrontAmount = 500_001`, and `sellerBondAmount = 500_001`. On an
     eligible slash, `claimSlashRefund` transfers exact `1_000_001`
     (`holdbackAmount + sellerBondAmount == netAmount`) to `funder`.
9. **Seller bond lock across active pass lifetime**:
   - *Input*: Seller deposits `bondBalance = 20_000_000`; active pass reserves
     `sellerBondAmount = 13_775_000` (50% of `$27.55` net on a `$29` pass).
     Seller calls `withdrawBond(10_000_000)` before `disputeDeadline`, then
     `withdrawBond(6_225_000)`.
   - *Expected*: First call reverts `BondLocked`. Second call succeeds leaving
     `bondBalance == 13_775_000 == reservedBond`.
10. **`AntseedComputePass` `0x` emission isolation**:
    - *Input*: Complete `purchasePass`, `recordUsage`, and `claimHoldback`.
    - *Expected*: `AntseedUsageAccounting` points for `buyer`, `seller`, and
      `agentId` remain strictly `0`.
11. **`AntseedPrepaidBundles` reward gate off at launch**:
    - *Input*: With default `bundleRewardsEnabled = false`, open and settle a
      bundle.
    - *Expected*: `BundleSettled` emits normally and `seller` receives `netDelta`,
      while `AntseedUsageAccounting` records `0` reward points until a companion
      AIP-4 amendment enables bundle rewards.

## Security Considerations

- **Hot-wallet compromise isolation**: `buyer` cannot pull funds from `funder`
  or redirect `claimSlashRefund` away from `funder`. Compromising a `buyer` hot
  wallet limits exposure to remaining usage on already-purchased bundles or
  passes.
- **Recipient- and terms-bound gasless funding**: Using EIP-3009
  `receiveWithAuthorization` bound to `address(this)` and the full EIP-712
  purchase digest as `nonce` eliminates both stranded-USDC attacks and
  buyer/seller term-substitution attacks against a funder's signature.
- **Burn-and-cancel Sybil griefing**: Non-refundable purchases and
  canary-only slashing prevent single buyers from extracting compute and
  cancelling for pro-rata refunds across fresh Base wallets.
- **Seller rug and soft-throttling**: The buyer holdback plus exact-complement
  reserved on-chain seller USDC bond (`holdbackAmount + sellerBondAmount == netAmount`)
  guarantee 100% net-purchase refund solvency through `disputeDeadline`.
  Automatic slashing stays disabled (`passCanaryAudit == address(0)`) until a
  quorum-verified `AntseedPassCanaryAudit` contract is deployed; once enabled,
  append-only timestamped `Verdict.DIFF` history paired with `diffCursorStart`
  guarantees adverse verdicts remain provable strictly for entries recorded at
  `index >= p.diffCursorStart` with `t <= p.disputeDeadline` (even after later
  verdicts or epoch expiry).
- **ANTS emission wash-trading**: `AntseedComputePass` MUST NOT be registered
  in `AntseedUsageAccounting.usageRecorders`, so self-buying passes burns 5%
  hard USDC for 0 ANTS. `AntseedPrepaidBundles` MUST launch with
  `bundleRewardsEnabled = false` (earning 0 reward points) until a companion
  [AIP-4](./aip-4.md) amendment authenticates bundle funding attribution and
  extends the organic volume denominator to include `BundleSettled`.
- **Proxy-reseller arbitrage**: `maxConcurrentStreams`, rolling 24-hour
  `dailyWeightedUnits`, and `slowLaneUnitsPerHour` bound worst-case compute
  extraction per pass.
- **Cross-contract ID collision**: Domain tags (`BUNDLE_DOMAIN`, `PASS_DOMAIN`)
  inside `bundleId` and `passId`, and `"antseed.pass.v1"` inside
  `passServiceHash`, prevent collisions across `AntseedChannels`,
  `AntseedUsageAccounting`, `AntseedStats`, and `AntseedVerificationResults`.
- **Reentrancy, rounding, and replay**: All token-moving entrypoints MUST use
  `ReentrancyGuard` and checks-effects-interactions. `netRemaining`-derived
  delta math in `AntseedPrepaidBundles.settle` prevents dust lockup. EIP-712
  domain separation and `salt` uniqueness prevent cross-chain and
  cross-contract signature replay.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE).
