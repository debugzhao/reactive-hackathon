# DoraHacks BUIDL submission draft

> Paste-ready text for <https://dorahacks.io/hackathon/reactive-omni-buildathon/detail> → **Submit Build**.
> All numbers below come from `queue-vault/bench/results/REPORT.md` (2026-11-28). Replace `<VIDEO_URL>` before submitting.

## Form fields

| Field | Value |
|---|---|
| Name | `SecondLine` |
| Track | `Every Second Counts` |
| GitHub | `https://github.com/debugzhao/secondline` |
| Demo video | `<VIDEO_URL>` (under 3 minutes) |
| Demo / website | `https://queuevault-scan.vercel.app` |

## Vision (one line)

```
A withdrawal queue that settles the moment it can: when a borrower repays into a shared lending pool, a Reactive contract recalls the liquidity and pays queued withdrawers in FIFO order about 1 second later, ahead of rival bots, with no keeper and no hot wallet.
```

## Description

```markdown
# SecondLine: your exit, settled in seconds

**Track:** Every Second Counts · **Networks:** Base Sepolia ↔ Reactive Lasna
**Demo video:** <VIDEO_URL> · **Live dashboard:** https://queuevault-scan.vercel.app · **Code (MIT):** https://github.com/debugzhao/secondline

## At a glance

- **What:** an ERC-4626 vault with a FIFO withdrawal queue. Most funds earn yield in a shared lending pool; when the pool has no liquidity, withdrawals queue.
- **What Reactive does:** the moment a borrower repays, a Reactive contract on Lasna recalls that liquidity into the vault and pays the queue, in one callback.
- **Measured:** repay → react → payout in a median of 5 Base blocks, about 1.0 s (P95 1.6 s, n = 30, 0 timeouts).
- **Why every second counts:** pool liquidity is first-come, first-served. Against a rival that drains the pool T seconds after each repayment, SecondLine captured 100% at T = 3 s, 10 s and 30 s (30 of 30 rounds). A 15-second polling keeper captured 0%, 70% and 100%.

## The problem

A yield vault parks most of its funds in a shared lending pool. When the pool is near 100% utilization, depositors cannot withdraw and have to wait.

- **The vault never hears about a repayment.** The borrower repays the pool, not the vault, so no vault code runs and nothing can settle in the same transaction.
- **Someone else takes the liquidity.** Whatever a repayment frees belongs to whoever withdraws first, and other depositors' bots are racing for it. Miss it by a few seconds and the queue waits for the next repayment, which can be hours or days away.
- **The usual fix is a keeper.** That means a server, a hot wallet and alerting, and the queue is only as reliable as that machine.

## How it works

1. **Queue.** A user calls `requestRedeem`. The vault locks the price, burns the shares and appends the request to a FIFO queue.
2. **Repay (Base Sepolia).** A borrower repays `MockPool`, which emits `Repaid(availableLiquidity)`. No vault code runs.
3. **React (Lasna).** `QueueReactive` is subscribed to the pool's `Repaid` and the vault's `LiquiditySnapshot`. It keeps a mirror of the queue, computes how much can be paid right now, and if that clears the threshold calls `requestCallbackV_1_0`.
4. **Settle (Base Sepolia).** The callback proxy calls `QueueSettler.onSettle`, which calls `vault.settleQueue`: recall the shortfall from the pool, then pay requests in FIFO order, all in one transaction.

## How Reactive is used

The reactive contract makes the decision; it is not a relay.

- **Two event sources fused.** Queue state comes from the vault, liquidity from a third-party pool. Neither contract knows about the other's events.
- **State lives on Lasna.** The contract mirrors the queue head, pending amount and claimable balance, drops stale snapshots by sequence number, and decides whether a callback is worth paying for.
- **It guards its own budget.** A callback cap with auto-unsubscribe, a 60-second circuit breaker and a minimum settle amount stop event spam from draining lREACT.
- **It is not a single point of failure.** `settleQueue` is permissionless: Reactive is the fast lane, and anyone can settle by hand if it ever stops.

Take away the subscription and the callback, and the keeper comes back.

## Why it needs Omni

After a repayment, the liquidity is up for grabs for a short window. We measured that window directly.

**End-to-end latency** (repay → Lasna react → Base callback, n = 30, 0 timeouts; Base block delta × 200 ms)

| Metric | Median | P95 | Range |
|---|---|---|---|
| Base blocks | 5 | 8 | 3–8 |
| Seconds | 1.0 | 1.6 | 0.6–1.6 |

**Liquidity race** (a rival drains the pool T seconds after the repayment; share of the repayment the vault captured; 10 rounds per cell)

| Approach | T = 3 s | T = 10 s | T = 30 s |
|---|---|---|---|
| Reactive Omni (measured) | 100% | 100% | 100% |
| 15-second polling keeper (measured) | 0% | 70% | 100% |
| Legacy ~7 s blocks (projected) | 0% | 0% | 100% |

The vault's recall landed a median 1.1–1.2 s after the repayment with Reactive, and 7.1–8.0 s with the polling keeper. The legacy row is a projection (each measured sample plus 2 × 6 s), not a measurement.

## What a judge can check

- **Three full loops, every hop linked** (repay → react → callback and payout):
  1. [0x8705…f00b](https://sepolia.basescan.org/tx/0x87056af304ec2c103c1897cb6efed08d0427b215dc69e3ccfa7e22acbaddf00b) → [0x9111…9b54](https://lasna.reactscan.net/tx/0x91113ef37e4326e4c160f99cb5712d856dc846019a04fd0eedfe3b777b1d9b54) → [0xc3bb…9d51](https://sepolia.basescan.org/tx/0xc3bb14d1ca79e22395ab1844cd65a4f0117afab03c2f0d311755d53657419d51) (8 blocks)
  2. [0x75af…4151](https://sepolia.basescan.org/tx/0x75aff3b1e225c4f1d59f43d23140056eb7c23bb34a085db3de5f36fbbbda4151) → [0x4e6a…22a0](https://lasna.reactscan.net/tx/0x4e6a22eed629c1533fa24d184534c8b573774ca0f7aedfbb4cef4f51d25122a0) → [0x5a4a…1503](https://sepolia.basescan.org/tx/0x5a4a7f962c62d02d4c7bdb4777f8bee17acc1374aed5b99d12fa134ade0a1503) (7 blocks)
  3. [0x8af9…96b3](https://sepolia.basescan.org/tx/0x8af9a458dcac8e847bed273d4b84685d073a2eb7b08afb4021cae3a178e296b3) → [0x017b…8e26](https://lasna.reactscan.net/tx/0x017bb2deed46fff3a973bf937853683bf36e9ddad15aac758f53d6d16c4c8e26) → [0x2030…721e](https://sepolia.basescan.org/tx/0x20302a4db4a228bfdbc378828d4f22a011174c363f88096ac5e89ab9df39721e) (5 blocks)
- **All 30 latency samples and all 60 race rounds** are in the repo as raw CSV, with the generated report at `queue-vault/bench/results/REPORT.md`.
- **The live dashboard** reads public RPCs only and shows the queue, the pool and each settlement as it happens.
- **Reproduce it:** `bash bin/deploy.sh` then `bash bin/loop.sh` prints the three transactions and the latency. No testnet funds needed for `bash bin/devnet.sh`, which runs the whole loop on anvil.

## Deployed contracts

| Contract | Chain | Address |
|---|---|---|
| QueueVault | Base Sepolia (84532) | [0x25cE0b414e4a1d749232E9e4a844cf84A4c6dF39](https://sepolia.basescan.org/address/0x25cE0b414e4a1d749232E9e4a844cf84A4c6dF39) |
| MockPool | Base Sepolia | [0xE8d67702EA8674b573c845a7B70B99c4762239e7](https://sepolia.basescan.org/address/0xE8d67702EA8674b573c845a7B70B99c4762239e7) |
| MockUSDC | Base Sepolia | [0xB75Ce76da0A6649C45D1474880Aea5eb8eD45dd7](https://sepolia.basescan.org/address/0xB75Ce76da0A6649C45D1474880Aea5eb8eD45dd7) |
| QueueSettler | Base Sepolia | [0x2E183a028179c8Ea4DC881478DCb326D244d6941](https://sepolia.basescan.org/address/0x2E183a028179c8Ea4DC881478DCb326D244d6941) |
| QueueReactive | Reactive Lasna (5318007) | [0x25cE0b414e4a1d749232E9e4a844cf84A4c6dF39](https://lasna.reactscan.net/address/0x25cE0b414e4a1d749232E9e4a844cf84A4c6dF39) |

QueueVault and QueueReactive share an address because the deployer had the same nonce on both chains. They are different contracts on different chains.

## Safety

- **Fair by construction.** Strict FIFO with partial fills at the head. Queued liabilities are excluded from instant-withdraw cash, so nobody can jump the line with the liquidity Reactive just recalled.
- **Nobody who stays is diluted.** The price is locked and shares are burned at request time; every rounding favors the vault; virtual shares plus a seed deposit block inflation attacks.
- **Settlement never reverts.** Pool recalls sit in `try/catch`, and a failed transfer becomes a claimable balance, so one bad receiver cannot block the queue.
- **Callbacks are authenticated twice:** `onlyServiceProvider` and `onlyCallbackSender`.
- **Timers use timestamps, not block counts,** because Base Sepolia produces a block every 200 ms.

## Tests and stack

42 Foundry tests: 26 unit, 15 integration that feed real emitted events into `react()`, and invariants I1–I12 (11 actions randomly interleaved, 256 runs × 100 steps) covering solvency, FIFO order, no overpayment and "settle never reverts".

Solidity 0.8.29, Foundry, reactive-lib-omni, OpenZeppelin ERC-4626; TypeScript + viem for the benchmarks; Vite + React + viem for the dashboard.

## Limits

- `MockPool` is a testnet stand-in that keeps one property of a real lending market: liquidity is first-come, first-served. It has no liquidations or bad debt. Plugging into Aave or Morpho is the next step.
- The rival's delay T is set by us. The race shows a relative time window, not a real-market win rate.
- Same-block MEV searchers are faster than any cross-chain automation and are out of scope. We have not yet benchmarked against a self-hosted WebSocket bot, which we expect to be at least as fast.
- An attacker can spend cheap Base gas to emit events and burn the contract's lREACT. The threshold, the callback budget and the circuit breaker limit the damage; they do not remove it.
- Testnet only, not audited. Built with AI assistance (Claude Code), reviewed by a human and verified on-chain.
```
