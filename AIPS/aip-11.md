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
extend AntSeed beyond per-request `SpendingAuth` channels without modifying
`AntseedChannels` or `AntseedDeposits`:

1. **`AntseedPrepaidBundles`**: Non-refundable prepaid USDC volume deposits
   funded by an authorized `funder` wallet and bound to a sign-only `buyer`
   usage identity, in exchange for a 30-day discounted per-token rate card.
   Settlement records gross per-request spend into `AntseedUsageAccounting`
   via its existing multi-recorder surface (`setUsageRecorder` / `accruePoints`).
2. **`AntseedComputePass`**: Non-refundable 7-day and 30-day flat-rate passes
   with a published compute envelope, a 50% buyer holdback paired with a
   reserved on-chain seller USDC bond (`SELLER_BOND_BPS = 5000`), O(1) slash
   checkpoints backed by `AntseedVerificationResults`, and `0x`
   recognized-usage points.

Both contracts collect the protocol's 5% Base USDC fee (`PLATFORM_FEE_BPS =
500`) directly to `registry.protocolReserve()`, support atomic recipient-bound
EIP-3009 `receiveWithAuthorization` funding, keep USDC custody and refunds off
the `buyer` hot wallet, and integrate with `AntseedStats` (`writers`) for
cumulative token and request telemetry.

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

- **Buyer/funder custody split**: Consistent with AntSeed's hot-wallet model,
  `buyer` is strictly the sign-only usage identity that signs EIP-712 usage
  authorizations (`BundleSpendAuth`, `PassUsageAuth`) and receives usage
  accounting and stats attribution. `buyer` MUST NOT be required to hold,
  send, or receive USDC. A separate `funder` address (for example, a cold
  wallet or authorized operator) supplies USDC at purchase time and is stored
  immutably as the sole refund beneficiary on `AntseedComputePass`.
- **USDC custody and atomic gasless funding**: `AntseedDeposits.chargeAndCreditPayouts`
  is restricted to `onlyChannels()`. Rather than modifying `AntseedDeposits`,
  both contracts custody USDC directly via either:
  - ERC-20 `transferFrom(funder, address(this), amount)` where
    `msg.sender == funder`, or
  - EIP-3009 `IERC3009.receiveWithAuthorization(funder, address(this), amount, validAfter, validBefore, nonce, v, r, s)`
    invoked inside the same atomic purchase transaction (`to == address(this)`).
  Contracts MUST NOT use `transferWithAuthorization`. Using
  `receiveWithAuthorization` guarantees only the receiving contract can redeem
  the signature, and binding `nonce` to the purchase digest prevents front-running
  or separate consumption that strands USDC without creating a bundle or pass:
  - `AntseedPrepaidBundles`: `nonce = keccak256(abi.encode(bundleId, funder, grossAmount))`
  - `AntseedComputePass`: `nonce = keccak256(abi.encode(passId, funder, priceUsdc))`
  If any validation fails, the entire transaction reverts and USDC remains with
  `funder`.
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

Non-refundable prepaid USDC deposit funded by `funder`, usable by the bound
sign-only `buyer` identity against a single `seller` under an agreed 30-day
discounted per-token rate card. The deposit remains spendable until depleted;
only the rate-card commitment expires after `rateTermSeconds` (default
`30 days`).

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
        bytes32 rateCardHash;   // keccak256 of canonical discounted rate-card JSON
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

- On `openBundle`: `funder = msg.sender`; USDC pulls via `transferFrom(funder, address(this), grossAmount)`. On `openBundleWithAuthorization`: `funder` is passed explicitly, `nonce` MUST equal `keccak256(abi.encode(bundleId, funder, grossAmount))`, and USDC pulls atomically via `receiveWithAuthorization(funder, address(this), grossAmount, validAfter, validBefore, nonce, v, r, s)`. Both `buyerSig` and `sellerSig` MUST validate against `BUNDLE_OPEN_TYPEHASH`.
- Immediately on open:
  - `feePaid = (grossAmount * PLATFORM_FEE_BPS) / 10_000`, transferred to `registry.protocolReserve()`.
  - `netRemaining = grossAmount - feePaid`.
  - `settled = 0`, `status = BundleStatus.Active`.
- On `settle(bundleId, cumulativeAmount, metadata, buyerSig)`:
  - MUST verify `status == BundleStatus.Active`, `cumulativeAmount > settled`, `cumulativeAmount <= grossDeposit`, and `buyerSig` recovers to `bundle.buyer` over `BUNDLE_SPEND_AUTH_TYPEHASH` with `metadataHash = keccak256(metadata)`.
  - Compute payouts strictly from `netRemaining` (no separate payout counter):
    ```text
    grossDelta   = cumulativeAmount - settled
    netTotal     = grossDeposit - feePaid
    netPaidSoFar = netTotal - netRemaining
    netTarget    = (uint256(cumulativeAmount) * netTotal) / grossDeposit
    netDelta     = netTarget - netPaidSoFar
    ```
  - Update state before external calls: `netRemaining -= netDelta`, `settled = cumulativeAmount`, `metadataHash = keccak256(metadata)`, and if `settled == grossDeposit` set `status = BundleStatus.Depleted`.
  - Transfer `netDelta` USDC to `seller`.
  - Call `usageAccounting.accruePoints(bundleId, buyer, seller, grossDelta)` with `grossDelta` (1 point = 1 micro-USDC of gross settled usage).
  - If `stats != address(0)`, MAY call `stats.recordMetadata(agentId, buyer, bundleId, metadata)`.
- `openBundle` and `openBundleWithAuthorization` are non-refundable; unused balance stays spendable by `buyer` with `seller` indefinitely (after `rateExpiry`, the seller MAY apply its standard published PAYG rate card).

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

1. a 50% buyer holdback escrowed inside `AntseedComputePass`, and
2. an equal 50% reserved on-chain seller USDC bond (`SELLER_BOND_BPS = 5_000`)
   locked inside `AntseedComputePass` until `endsAt + DISPUTE_WINDOW`.

Combined, `holdbackAmount + sellerBond == 100%` of the buyer's net USDC
(`priceUsdc - feePaid`), fully refundable to `pass.funder` on an eligible
adverse on-chain verdict.

#### Canonical `EnvelopeSpec` Schema

Each pass SKU commits to `envelopeHash = keccak256(canonicalJson)` where the
UTF-8 JSON object uses sorted keys and no whitespace:

```json
{
  "dailyWeightedUnits": 8000000,
  "maxConcurrentStreams": 5,
  "models": ["deepseek-v4.1-flash-1214"],
  "minTps": 40,
  "p95TtftMs": 5000,
  "slowLaneUnitsPerHour": 200000,
  "unitWeights": {
    "cachedInput": 0.005,
    "input": 0.25,
    "output": 1.0
  }
}
```

`passServiceHash = keccak256(abi.encode("antseed.pass.v1", skuId, envelopeHash))`.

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

#### On-Chain Verdict Source (`IAntseedVerificationResults`)

[AIP-3](./aip-3.md) defines pluggable buyer-local verifier SDKs; it does not
publish shared on-chain verdicts. Instead, this AIP integrates directly with
the deployed **`AntseedVerificationResults`** contract
(`packages/contracts/interfaces/IAntseedVerificationResults.sol`) as the
single authoritative on-chain verdict source:

- A new on-chain audit contract, **`AntseedPassCanaryAudit`**, is deployed and
  approved via `verificationResults.setAudit(address(passCanaryAudit), true)`.
  `AntseedComputePass` stores `address public passCanaryAudit` (owner-configurable
  via `Ownable2Step` with timelock).
- Authorized canary nodes running `AntseedPassCanaryAudit` hold regular,
  indistinguishable `ComputePass` credentials and send randomized live prompts
  through the pass lane.
- When a seller's rolling 24-hour canary failure rate (availability, p95 TTFT,
  min TPS, or model fingerprint) exceeds `CANARY_SLASH_THRESHOLD_BPS` (default
  `1_000`, i.e., 10%), `AntseedPassCanaryAudit` submits:
  ```solidity
  verificationResults.record(agentId, passServiceHash, envelopeHash, Verdict.DIFF, validUntilEpoch);
  ```
- **Exact verdict eligibility & freshness rules**: `AntseedComputePass` reads
  `ServiceStatus memory st = verificationResults.serviceStatus(p.agentId, passServiceHash)`.
  An adverse verdict is eligible against pass `p` iff:
  1. `st.verdict == Verdict.DIFF`,
  2. `st.audit == passCanaryAudit`, and
  3. `st.recordedEpoch >= p.startEpoch && st.recordedEpoch <= p.endEpoch`
     (where `startEpoch` is the epoch at purchase and `endEpoch` is the epoch
     containing `endsAt + DISPUTE_WINDOW`).
- **Persistent O(1) slash checkpoint**: Anyone MAY call
  `recordSlashCheckpoint(agentId, skuId, envelopeHash)` while the `Verdict.DIFF`
  is live. It stores `slashCheckpointEpoch[agentId][passServiceHash] = st.recordedEpoch`
  (retaining the latest eligible adverse epoch), preventing a seller from
  waiting out `validUntilEpoch` expiration or an owner clear.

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
        bytes32 envelopeHash;
        uint128 priceUsdc;
        uint128 holdbackAmount;     // 50% of netAmount escrowed until endsAt + DISPUTE_WINDOW
        uint128 sellerBondAmount;   // 50% of netAmount reserved from bondBalance[seller]
        uint64 startsAt;
        uint64 endsAt;
        uint64 startEpoch;          // emissionsGate.currentEpoch() at purchase
        uint64 endEpoch;            // epoch covering endsAt + DISPUTE_WINDOW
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

    // O(1) slash checkpoint, seller claim, and funder refund
    function recordSlashCheckpoint(uint256 agentId, bytes32 skuId, bytes32 envelopeHash) external;
    function claimHoldback(bytes32 passId) external;
    function claimSlashRefund(bytes32 passId) external;
}
```

#### Holdback, Bond, and Slashing Rules

- **Default parameters** (owner-configurable via `Ownable2Step` with bounds):
  - `PLATFORM_FEE_BPS = 500` (5%, routed immediately to `registry.protocolReserve()`)
  - `HOLDBACK_BPS = 5_000` (50% of `netAmount = priceUsdc - feePaid` escrowed;
    remaining 50% transferred immediately to `seller` to fund compute)
  - `SELLER_BOND_BPS = 5_000` (50% of `netAmount` locked in `reservedBond[seller]`
    for the full life of the pass through `endsAt + DISPUTE_WINDOW`, so
    `holdbackAmount + sellerBondAmount == netAmount`)
  - `DISPUTE_WINDOW = 86_400` seconds (24 hours after `endsAt`)
  - `CANARY_SLASH_THRESHOLD_BPS = 1_000` (>10% rolling 24-hour canary failure rate)
  - `minPoolPowerForPasses` (purchase-time admission gate against
    `AntseedSellerPools.poolWeightAtEpoch(agentId, currentEpoch)`; **not**
    treated as reserved slashable collateral, because stakers can move or
    withdraw pool positions under [AIP-2](./aip-2.md)).
- **Purchase checks**: `purchasePass` and `purchasePassWithAuthorization` MUST
  verify:
  1. `sellerPools.poolWeightAtEpoch(agentId, startEpoch) >= minPoolPowerForPasses`
     (otherwise revert `InsufficientPoolPower`),
  2. `bondBalance[seller] - reservedBond[seller] >= sellerBondAmount`
     (otherwise revert `InsufficientSellerBond`), and
  3. On `purchasePassWithAuthorization`, `nonce == keccak256(abi.encode(passId, funder, priceUsdc))`
     and `receiveWithAuthorization` succeeds atomically.
  Then increment `reservedBond[seller] += sellerBondAmount`, route `feePaid` to
  `registry.protocolReserve()`, transfer `netAmount - holdbackAmount` to `seller`,
  and keep `holdbackAmount` in contract escrow.
- **Bond lock invariant**: `withdrawBond(amount)` MUST revert with `BondLocked`
  whenever `bondBalance[seller] - amount < reservedBond[seller]`.
- **Slash eligibility check (`_isPassSlashed`)**: Returns `true` if either:
  1. `slashCheckpointEpoch[p.agentId][passServiceHash]` lies in
     `[p.startEpoch, p.endEpoch]`, OR
  2. `verificationResults.serviceStatus(p.agentId, passServiceHash)` satisfies
     `verdict == Verdict.DIFF && audit == passCanaryAudit && recordedEpoch >= p.startEpoch && recordedEpoch <= p.endEpoch`.
- **Strict slash precedence over seller payout**:
  - `claimHoldback(passId)` MUST revert with `PassNotActive` if
    `p.status != PassStatus.Active`, revert with `DisputeWindowOpen` if
    `block.timestamp < p.endsAt + DISPUTE_WINDOW`, and MUST call
    `_isPassSlashed(p)` and revert with `PassSlashEligible` if true. An
    eligible adverse verdict ALWAYS takes precedence over seller payout
    regardless of transaction ordering or whether `recordSlashCheckpoint` was
    called yet. Otherwise, set `p.status = PassStatus.Settled`, release
    `reservedBond[p.seller] -= p.sellerBondAmount`, and transfer
    `p.holdbackAmount` to `p.seller`.
  - `claimSlashRefund(passId)` requires `p.status == PassStatus.Active` and
    `_isPassSlashed(p) == true` (otherwise revert `PassNotSlashEligible`). Set
    `p.status = PassStatus.Slashed`, decrement
    `reservedBond[p.seller] -= p.sellerBondAmount` and
    `bondBalance[p.seller] -= p.sellerBondAmount`, and transfer
    `p.holdbackAmount + p.sellerBondAmount` exclusively to **`p.funder`**.
    Processing is O(1) per pass with no unbounded batch loop.
- **Single-buyer immunity**: Individual buyers cannot self-trigger
  `claimSlashRefund`; only an approved `AntseedPassCanaryAudit` verdict can
  open slash eligibility.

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
    uint64 endsAt
);
event PassUsageRecorded(bytes32 indexed passId, uint256 sequence, bytes metadata);
event PassSlashCheckpointed(
    uint256 indexed agentId,
    bytes32 indexed passServiceHash,
    uint64 recordedEpoch
);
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

### Wire Protocol Messages (`0x5B`–`0x5F`)

Payment opcodes `0x50`–`0x5A` are already assigned (`0x5A` is
`CloseChannelResult`). This AIP assigns the remaining five slots in the payment
range (`0x5B`–`0x5F`).

**Common encoding and correlation rules**:
- Payloads are UTF-8 JSON capped at 64 KiB, matching `04-payments.md`.
- All `uint128` / `uint256` values MUST be encoded as base-10 decimal strings.
- All addresses, `bytes32` values, and 65-byte secp256k1 signatures MUST be
  `0x`-prefixed lowercase hex strings.
- Every frame carries `requestId` (string, matching `HttpRequest.requestId`) so
  concurrent in-flight requests are correlated unambiguously; receivers MUST
  reject frames missing `requestId` or with mismatched `requestId` / capability
  negotiation.
- A peer MUST NOT send opcodes `0x5B`–`0x5C` unless the remote peer advertised
  `payments.prepaid-bundle.v1`, and MUST NOT send `0x5D`–`0x5F` unless the remote
  peer advertised `payments.compute-pass.v1`.
- Standard rejection codes (`rejectCode` field on `BundleAck` / `PassAck`):
  `invalid_auth`, `insufficient_balance`, `bundle_expired`, `pass_inactive`,
  `pass_slashed`, `concurrency_limit`, `envelope_throttled`, `unsupported`.

#### `0x5B` `BundleAuth` (Buyer -> Seller)
| Field | Type | Required | Description |
|---|---|---|---|
| `requestId` | string | yes | Matches the `HttpRequest.requestId` being authorized |
| `bundleId` | bytes32 hex | yes | Active `AntseedPrepaidBundles` identifier |
| `cumulativeAmount` | decimal string (`uint128`) | yes | Monotonic cumulative gross USDC micro-units |
| `metadata` | hex string | yes | Encoded cumulative token/request metadata |
| `metadataHash` | bytes32 hex | yes | `keccak256(metadata)` |
| `buyerSig` | 65-byte hex | yes | EIP-712 `BundleSpendAuth` signature from `bundle.buyer` |

#### `0x5C` `BundleAck` (Seller -> Buyer)
| Field | Type | Required | Description |
|---|---|---|---|
| `requestId` | string | yes | Correlates to the matching `BundleAuth` and `HttpRequest` |
| `bundleId` | bytes32 hex | yes | Bundle identifier |
| `status` | `"accepted" \| "rejected"` | yes | Acceptance verdict |
| `cumulativeAmount` | decimal string (`uint128`) | when accepted | Highest accepted gross cumulative spend |
| `grossRemaining` | decimal string (`uint128`) | when accepted | `grossDeposit - cumulativeAmount` |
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

#### Concurrent Request Correlation Example (`req_01` and `req_02`)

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

// Buyer -> Seller (0x5D PassAuth, stream 2 — in flight before req_01 acks)
{
  "requestId": "req_02",
  "passId": "0x1111...1111",
  "sequence": "43",
  "metadata": "0x0000...",
  "metadataHash": "0xcccc...cccc",
  "deadline": "1798776000",
  "buyerSig": "0xdddd...1c"
}

// Seller -> Buyer (0x5E PassAck — out-of-order response correlated by requestId)
{
  "requestId": "req_02",
  "passId": "0x1111...1111",
  "sequence": "43",
  "status": "accepted",
  "slot": 2
}

// Seller -> Buyer (0x5E PassAck — correlated to req_01)
{
  "requestId": "req_01",
  "passId": "0x1111...1111",
  "sequence": "42",
  "status": "rejected",
  "rejectCode": "concurrency_limit"
}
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
- **Separate `funder` and `buyer` identities**: Matches AntSeed's sign-only
  buyer hot-wallet security model so cold/operator wallets keep full custody
  of USDC funding and slash refunds.
- **Reserved seller USDC bond alongside purchase-time pool power**: Because
  `AntseedSellerPools` positions can be moved or withdrawn under AIP-2, only an
  explicit USDC bond locked through `endsAt + DISPUTE_WINDOW` guarantees
  100% net-purchase refund solvency on slash.
- **O(1) verdict check inside `claimHoldback` + persistent checkpoint**:
  Guarantees an adverse `AntseedVerificationResults` verdict beats seller
  payout regardless of transaction ordering and avoids unbounded batch loops.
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
     `nonce = keccak256(abi.encode(bundleId, funder, grossAmount))`. A third
     party submits `openBundleWithAuthorization`. Test (a) valid submission and
     (b) expired `deadline` after signing.
   - *Expected*: (a) Succeeds atomically; `bundle.funder == funder`,
     `bundle.buyer == buyer`, fee routed to `protocolReserve`. (b) Reverts with
     `DeadlineExpired`; `funder` USDC balance is unchanged and no USDC is
     stranded in the contract. Also test calling with a mismatched `nonce`
     (reverts `InvalidAuthNonce`).
4. **Slash precedence over `claimHoldback` without prior checkpoint**:
   - *Input*: Pass purchased at `startEpoch = 38`, `endsAt = T`,
     `DISPUTE_WINDOW = 86_400`, `endEpoch = epoch(T + 86_400)`.
     `AntseedPassCanaryAudit` records `Verdict.DIFF` on
     `(agentId, passServiceHash)` at epoch `38` (`validUntilEpoch = 40`). No
     one calls `recordSlashCheckpoint`. At `block.timestamp = T + 86_401`, seller
     calls `claimHoldback(passId)`.
   - *Expected*: `claimHoldback` reverts with `PassSlashEligible`.
     `claimSlashRefund(passId)` then succeeds, sets `status = Slashed`, and
     transfers `holdbackAmount + sellerBondAmount` exclusively to `pass.funder`
     (`buyer` receives `0`).
5. **Post-expiry slash checkpoint preservation**:
   - *Input*: Same as Case 4, except a watcher calls `recordSlashCheckpoint`
     during epoch `39` while `Verdict.DIFF` is live. Later in epoch `41`, the
     verdict expires (`liveVerdict == NONE`).
   - *Expected*: `claimHoldback` still reverts with `PassSlashEligible` and
     `claimSlashRefund` succeeds because `slashCheckpointEpoch` lies in
     `[startEpoch, endEpoch]`.
6. **Seller bond lock across active pass lifetime**:
   - *Input*: Seller deposits `bondBalance = 20_000_000`; active pass reserves
     `sellerBondAmount = 13_775_000` (50% of `$27.55` net on a `$29` pass).
     Seller calls `withdrawBond(10_000_000)` before `endsAt + DISPUTE_WINDOW`,
     then `withdrawBond(6_225_000)`.
   - *Expected*: First call reverts with `BondLocked`. Second call succeeds
     leaving `bondBalance == 13_775_000 == reservedBond`.
7. **`AntseedComputePass` `0x` emission isolation**:
   - *Input*: Complete `purchasePass`, `recordUsage`, and `claimHoldback`.
   - *Expected*: `AntseedUsageAccounting` points for `buyer`, `seller`, and
     `agentId` remain strictly `0` (unchanged from before purchase).

## Security Considerations

- **Hot-wallet compromise isolation**: `buyer` cannot pull funds from `funder`
  or redirect `claimSlashRefund` away from `funder`. Compromising a `buyer` hot
  wallet limits exposure to remaining usage on already-purchased bundles or
  passes.
- **Recipient-bound gasless funding**: Using EIP-3009
  `receiveWithAuthorization` bound to `address(this)` and a purchase-digest
  `nonce` eliminates stranded-USDC attacks where a separate caller consumes
  `transferWithAuthorization` ahead of the purchase call.
- **Burn-and-cancel Sybil griefing**: Non-refundable purchases and
  canary-only slashing prevent single buyers from extracting compute and
  cancelling for pro-rata refunds across fresh Base wallets.
- **Seller rug and soft-throttling**: The 50% holdback plus equal 50% reserved
  on-chain USDC bond guarantee 100% net-purchase refund solvency through
  `endsAt + DISPUTE_WINDOW`, while anonymous `AntseedPassCanaryAudit` probes
  detect offline, throttled, or substituted pass lanes. `claimHoldback` checks
  the same `_isPassSlashed` predicate so transaction ordering cannot defeat a
  live adverse verdict.
- **ANTS emission wash-trading**: `AntseedComputePass` MUST NOT be registered
  in `AntseedUsageAccounting.usageRecorders`, so self-buying passes burns 5%
  hard USDC for 0 ANTS. `AntseedPrepaidBundles` accrues points only on signed
  per-request `BundleSpendAuth` settlements, inheriting AIP-4 wash-trading rules.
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
