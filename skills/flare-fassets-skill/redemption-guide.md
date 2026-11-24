# FAssets Redemption Guide

Complete guide for redeeming FAssets (e.g. FXRP) on the Flare network. Redemption is the process of burning FAssets on Flare in exchange for their equivalent value on the original chain (e.g. XRP on XRPL).

**Source:** [Redeem FXRP](https://dev.flare.network/fassets/developer-guides/fassets-redeem-amount) (the lot-based `fassets-redeem` guide was removed; `redeem(lots)` still exists on-chain but new integrations should use `redeemAmount` / `redeemWithTag`)

## Prerequisites

- Flare Hardhat Starter Kit or any Node.js project with ethers
- Flare periphery packages for ABI and type safety:
  - Solidity contracts: [@flarenetwork/flare-periphery-contracts](https://www.npmjs.com/package/@flarenetwork/flare-periphery-contracts)
  - Artifacts: [@flarenetwork/flare-periphery-contract-artifacts](https://www.npmjs.com/package/@flarenetwork/flare-periphery-contract-artifacts)
  - Wagmi types: [@flarenetwork/flare-wagmi-periphery-package](https://www.npmjs.com/package/@flarenetwork/flare-wagmi-periphery-package)
- FXRP tokens in the redeemer's wallet
- An XRP Ledger address to receive the underlying XRP

## Redemption Flow Overview

```
1. Approve FXRP  →  2. Call redeem()  →  3. Agent pays XRP  →  4. Redemption completes
   (ERC-20 approve)     (burn FAssets)     (on XRPL)             (or default if agent fails)
```

## Step 1: Calculate Redemption Amount

Redemption is denominated in **lots**. Query the AssetManager for the current lot size:

```
AssetManager.getSettings() → { lotSizeAMG, assetDecimals }
amountToRedeem = lotSizeAMG × numberOfLots
amountInXRP = amountToRedeem / 10^assetDecimals
```

## Step 2: Approve FXRP Transfer

Before redeeming, approve the AssetManager (or your redemption contract) to spend your FXRP tokens:

```
FXRP.approve(assetManagerAddress, amountToRedeem)
```

**Security note:** In production, use precise approval amounts rather than unlimited approvals.

## Step 3: Execute Redemption

Call `redeem()` on the AssetManager with your lot count and XRP Ledger address:

```
AssetManager.redeem(lots, redeemerUnderlyingAddressString, executorAddress)
```

- `lots` — number of lots to redeem
- `redeemerUnderlyingAddressString` — your XRP Ledger address (e.g. `"rSHYuiEvsYsKR8uUHhBTuGP5zjRcGt4nm"`)
- `executorAddress` — pass `address(0)` if not using an executor

### Events Emitted

**`RedemptionRequested`** — the primary event containing:
- `agentVault` — the agent handling the redemption
- `requestId` — unique redemption request ID
- `paymentAddress` — agent's underlying chain address
- `valueUBA` — redeemed amount **after** the system fee
- `feeUBA` — agent fee (`underlyingFeeUBA`); the agent pays `valueUBA − feeUBA`

**`SystemRedemptionFeePaid(agentVault, requestId, feeUBA)`** — emitted when the system fee is minted as FAssets to `systemRedemptionFeeReceiver`. See [Redemption fees](https://dev.flare.network/fassets/redemption#fees): redeemer receives `x · (1 − systemRedemptionFeeBIPS/10000) · (1 − redemptionFeeBIPS/10000)`; both fees are skipped on a core-vault transfer.
- `firstUnderlyingBlock` / `lastUnderlyingBlock` — payment window blocks
- `lastUnderlyingTimestamp` — payment deadline
- `paymentReference` — reference for tracking

**`RedemptionTicketCreated`** / **`RedemptionTicketUpdated`** — track:
- `agentVault` — agent vault address
- `redemptionTicketId` — ticket ID
- `ticketValueUBA` — ticket value in underlying currency

### Checking Redemption Status

Query the redemption request info using the request ID from the event:

```
AssetManager.redemptionRequestInfo(requestId) → RedemptionRequestInfo
```

**Skill script:** [scripts/redeem-fassets.ts](scripts/redeem-fassets.ts)

## Step 4: Agent Pays on Underlying Chain

After the redemption request, the assigned agent must send the underlying XRP to the redeemer's address within the payment window.

### Payment Deadlines

Two operational parameters govern the agent's payment window:
- `underlyingBlocksForPayment` — number of blocks allowed
- `underlyingSecondsForPayment` — minimum time permitted

The agent must pay **before both** the last block **and** the last timestamp.

## Handling Redemption Defaults

If the agent fails to pay within the timeframe, the redeemer can trigger a default:

1. **Obtain proof of non-payment** — use the Flare Data Connector to prove the agent did not send the XRP payment within the deadline
2. **Call `redemptionPaymentDefault()`** — submit the non-payment proof to the AssetManager
3. **Receive collateral** — the redeemer receives the agent's collateral plus a premium as compensation

**Guide:** [Redemption Defaults](https://dev.flare.network/fassets/developer-guides/fassets-redemption-default)

### When the Agent's Payment Is Blocked or Invalid (Agent Keeps Collateral + Underlying)

If the agent's payment attempt fails for a reason attributable to the **redeemer**, the agent can request a proof from the Flare Data Connector and present it to the FAssets system to fulfill its obligation without paying — the agent keeps both the collateral and the underlying:
- **Proof of invalid address** — the redeemer's underlying address has a syntax/checksum error.
- **Proof of blocked payment** — the address is valid but the underlying chain still rejects the payment. The common XRP case: the redeemer enabled `asfRequireDest` on their XRPL account but submitted a plain `redeem`/`redeemAmount` request instead of [`redeemWithTag`](#redeem-with-tag) — incoming payments then require a destination tag that a plain redemption never carries, so the XRPL rejects the agent's payment. **Redeemers who have `asfRequireDest` set must use `redeemWithTag`.**

The agent must still attempt the payment before requesting either proof.

## Redemption Queue

Every mint (including agent self-mint) appends a redemption ticket to one global FIFO shared by all agents; a redemption takes tickets from the front. One request consumes at most `maxRedeemedTickets` tickets (from `getSettings()`) — beyond that it is partly filled and emits `RedemptionAmountIncomplete`.

`redemptionQueue(_firstRedemptionTicketId, _pageSize)` returns `(_queue, _nextRedemptionTicketId)`: pass `0` to start at the head, follow `_nextRedemptionTicketId` until it is `0`. Each `RedemptionTicketInfo` has `redemptionTicketId`, `agentVault`, `ticketValueUBA`. One lot in UBA = `lotSizeAMG * assetMintingGranularityUBA`. `agentRedemptionQueue` returns the same shape for one vault. Pin all reads to one block for a consistent snapshot. The docs' runnable example is [`flare-viem-starter` `src/fassets/redemption-queue.ts`](https://github.com/flare-foundation/flare-viem-starter/blob/main/src/fassets/redemption-queue.ts) (`pnpm run script src/fassets/redemption-queue.ts`).

**Skill script:** [scripts/get-redemption-queue.ts](scripts/get-redemption-queue.ts)

**Guide:** [Redemption Queue](https://dev.flare.network/fassets/developer-guides/fassets-redemption-queue)

## Alternative Redemption Methods

### Redeem by Amount (Arbitrary Amounts, Not Whole Lots)

`redeemAmount` lets redeemers specify an arbitrary amount in UBA rather than redeeming whole lots. This is useful when the redeemer's FXRP balance is not an exact multiple of the lot size.

**Contract call:**
```
AssetManager.redeemAmount(amountUBA, redeemerUnderlyingAddressString, executorAddress)
```

**Validation:**
- Amount must be at least `minimumRedeemAmountUBA()` (read from the AssetManager).
- Simulate the call before submitting to validate parameters.

**Events:**
- `RedemptionRequested` — one per agent fulfilling the request (multiple agents may fulfill a single request).
- `RedemptionAmountIncomplete` — emitted when ticket demand is high and only part of the requested amount could be allocated.

**Developer guide (TypeScript/viem):** [Redeem FXRP — Any amount](https://dev.flare.network/fassets/developer-guides/fassets-redeem-amount) — end-to-end example from `flare-viem-starter`: resolve `AssetManagerFXRP` via the contract registry, validate against `minimumRedeemAmountUBA()`, simulate, submit, parse `RedemptionRequested` from receipt logs. Dependencies: `viem`, `@flarenetwork/flare-wagmi-periphery-package`.

**Skill script (ethers):** [scripts/redeem-fassets-amount.ts](scripts/redeem-fassets-amount.ts) — validates against `minimumRedeemAmountUBA`, approves FXRP, calls `redeemAmount(amountUBA, underlyingAddress, executor)`. Dry-run by default.

### Redeem with Tag (XRP, Exchange Addresses)

`redeemWithTag` enables redeemers to specify an **XRP destination tag** on redemption payments. This is essential for redeeming directly to exchange addresses that require destination tags.

**Requirements:**
- XRP only — gated by the `redeemWithTagSupported` flag on AssetManager settings.
- Destination tag must fit in a 32-bit integer.
- Like `redeemAmount`, this method supports redeeming any amount (not limited to whole lots).

**Contract call:**
```
AssetManager.redeemWithTag(amountUBA, redeemerUnderlyingAddressString, executorAddress, destinationTag)
```

Note: the amount is in UBA (not whole lots), and the destination tag is the **last** argument.

**Payment confirmation:**
Use `confirmXRPRedemptionPayment` (a dedicated FDC proof type that supports destination tags) to confirm the agent's payment.

**Default handling:**
If the agent fails to pay, invoke `xrpRedemptionPaymentDefault` to trigger the standard default process (collateral + premium to redeemer).

**Events:**
- `RedemptionWithTagRequested` — emitted when the redemption request is accepted; carries the destination tag the agent must include in the XRPL payment.
- `RedemptionAmountIncomplete` — emitted when the requested amount cannot be fully allocated.

**Guides:**
- Concept: [FAssets Redemption — Redeem with Tag](https://dev.flare.network/fassets/redemption#redeem-with-tag)
- Developer guide (TypeScript/viem): [Redeem FXRP — XRPL destination tag](https://dev.flare.network/fassets/developer-guides/fassets-redeem-amount#xrpl-destination-tag) — end-to-end example from `flare-viem-starter`: resolve `AssetManagerFXRP`, validate against `minimumRedeemAmountUBA()`, simulate, submit, decode `RedemptionWithTagRequested`. Dependencies: `viem`, `@flarenetwork/flare-wagmi-periphery-package`.
- **Skill script (ethers):** [scripts/redeem-fassets-with-tag.ts](scripts/redeem-fassets-with-tag.ts) — validates against `minimumRedeemAmountUBA`, approves FXRP, calls `redeemWithTag(amountUBA, underlyingAddress, executor, destinationTag)`. Dry-run by default.

### Swap and Redeem

Swap another token (e.g. WC2FLR) for FXRP on a DEX and redeem in a single transaction using the `SwapAndRedeem` contract pattern.

**Guide:** [Swap and Redeem](https://dev.flare.network/fassets/developer-guides/fassets-swap-redeem)

### Auto-Redeem via LayerZero

Bridge FXRP from another chain (e.g. Hyperliquid EVM) back to Flare and automatically redeem to native XRP using a LayerZero Composer contract.

**Guide:** [FXRP Auto-Redeem](https://dev.flare.network/fxrp/oft/fxrp-autoredeem)

## Environment Variables

| Variable | Required For | Description |
|----------|-------------|-------------|
| `FLARE_RPC_URL` | All steps | Flare RPC endpoint (defaults to Coston2) |
| `PRIVATE_KEY` | All steps | Wallet private key for signing transactions |

## Additional Resources

- [FAssets Redemption Concept](https://dev.flare.network/fassets/redemption) — detailed redemption flow and mechanics
- [FAssets Operational Parameters](https://dev.flare.network/fassets/operational-parameters) — payment deadlines, block times, etc.
- [FDC Overview](https://dev.flare.network/fdc/overview) — Flare Data Connector for payment/non-payment verification
- [FXRP Overview](https://dev.flare.network/fxrp/overview) — FXRP architecture and usage
