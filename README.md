# SecondLine 秒排

**Your exit, settled in seconds.** · English | [简体中文](README.zh-CN.md)

> Reactive Omni Buildathon · Track 1 **Every Second Counts** · Base Sepolia ↔ Reactive Lasna

SecondLine gives DeFi vaults **second-level liquidity capture and automatic queue settlement — without building their own low-latency automation infrastructure**.

| Resource | Link |
|---|---|
| Live dashboard | <https://queuevault-scan.vercel.app> |
| Pitch deck | [`ppt/index.en.html`](ppt/index.en.html) (English; [Chinese](ppt/index.html)) — single HTML file, open in a browser, press F for fullscreen |
| Product & technical design (Chinese) | [`docs/即时结算提款队列-产品与技术方案.md`](docs/即时结算提款队列-产品与技术方案.md) |
| Reproduction guide: contracts / scripts / dashboard (Chinese) | [`queue-vault/README.md`](queue-vault/README.md) |
| Benchmark report (Chinese) | [`queue-vault/bench/results/REPORT.md`](queue-vault/bench/results/REPORT.md) |

![SecondLine live dashboard](ppt/images/10-dashboard.png)

---

## In one sentence

The moment liquidity reappears in a lending pool, SecondLine pulls it back for queued withdrawers and pays them in FIFO order within **~1 second** — ahead of other depositors' bots, with **no server and no hot wallet**.

## The problem

A vault parks most of its funds in a shared lending pool to earn yield. When the pool is near 100% utilization, withdrawals have to wait in a queue.

| Pain point | Why it hurts |
|---|---|
| Liquidity returns, but the vault never hears about it | The borrower repays **the pool**, not the vault. Not a single line of vault code runs, so nothing can settle in the same transaction |
| Liquidity returns, but someone else takes it | Pool liquidity is **first-come, first-served**, and other depositors' bots are racing for it. Miss it by a few seconds and the queue waits for the next repayment — hours or days |
| Running your own bot is costly | Capturing it yourself means operating keeper servers, hot wallets and alerting; downtime or key theft is a real risk |

| Who | What they get |
|---|---|
| Depositors | Paid within seconds of queueing; FIFO order and price are enforced on-chain, and queued funds can't be taken by instant withdrawals that jump the line |
| Vault managers | A reliable exit path means a smaller cash buffer and more capital lent out — with zero ops |
| Integrators | Predictable exit times and open, auditable rules |

## How it works

```
Base Sepolia  MockPool.repay()          ① emit Repaid(availableLiquidity)    repayment lands in the pool; vault code never runs
                    │ Reactive delivers the subscribed event
                    ▼
Lasna         QueueReactive.react()     ② payable = idle cash + min(pool liquidity, position, shortfall) ≥ threshold?
                    │ requestCallbackV_1_0
                    ▼
Base Sepolia  QueueSettler.onSettle()   ③ vault.settleQueue(N): recall the shortfall from the pool → pay out in FIFO order
```

**What Reactive does here**

| # | Job | Details |
|---|---|---|
| 1 | Watches two event sources | The vault's `LiquiditySnapshot` (queue state) + the pool's `Repaid` (liquidity appears) |
| 2 | Mirrors the queue and decides | Computes "how much can be paid right now" on Lasna; skips amounts below the threshold to save callback fees |
| 3 | Calls back in about a second | Cross-chain callback to `QueueSettler` on Base; recall + payout happen in one transaction |
| 4 | Guards its budget | Callback cap, auto-unsubscribe and a 60-second circuit breaker so event spam can't drain lREACT |

> Why Omni specifically? With the legacy ~7-second block time, a round trip takes well over ten seconds and misses the window right after a repayment. Omni's ~1-second blocks are what make it win against most non-MEV competitors for the first time.

## On-chain results (2026-11-28)

All numbers come from real transactions on Base Sepolia ↔ Lasna. The primary metric is **Base block delta × 200 ms** (same chain, 0.2 s resolution).

**End-to-end latency** (repay → Lasna react → Base callback, n = 30, 0 timeouts)

| Metric | Median | P95 | Range |
|---|---|---|---|
| Base block delta | 5 blocks | 8 blocks | 3–8 blocks |
| On-chain end-to-end | **≈ 1.0 s** | 1.6 s | 0.6–1.6 s |

**Liquidity race**: a competitor drains all pool liquidity T seconds after the repayment; we measure how much the vault captured (10 rounds per cell)

| Approach | T = 3s | T = 10s | T = 30s | Vault recall time (median) |
|---|---|---|---|---|
| Reactive Omni (measured) | **100%** | **100%** | **100%** | ≈ 1.1–1.2 s |
| 15-second polling bot (measured) | 0% | 70% | 100% | ≈ 7.1–8.0 s |
| Legacy ~7 s blocks (projected) | 0% | 0% | 100% | — |

> Takeaway: after a repayment, liquidity belongs to whoever arrives first within a ~1–13 second window. Omni settles cross-chain in about one second and won all 30 rounds; whether polling wins depends on luck; legacy 7-second blocks never make it into the window.

First full trace (verify it in the explorers):

repay [`0x8705…f00b`](https://sepolia.basescan.org/tx/0x87056af304ec2c103c1897cb6efed08d0427b215dc69e3ccfa7e22acbaddf00b) → react [`0x9111…9b54`](https://lasna.reactscan.net/tx/0x91113ef37e4326e4c160f99cb5712d856dc846019a04fd0eedfe3b777b1d9b54) → callback & payout [`0xc3bb…9d51`](https://sepolia.basescan.org/tx/0xc3bb14d1ca79e22395ab1844cd65a4f0117afab03c2f0d311755d53657419d51)

## Contracts & deployments

| Contract | Chain | Role | Address |
|---|---|---|---|
| `QueueVault` | Base Sepolia | ERC4626 + FIFO queue; price locked and shares burned on request; `settleQueue` is permissionless | [`0x25cE…dF39`](https://sepolia.basescan.org/address/0x25cE0b414e4a1d749232E9e4a844cf84A4c6dF39) |
| `MockPool` | Base Sepolia | Minimal Aave: multiple lenders, linear interest, **first-come-first-served liquidity** | [`0xE8d6…39e7`](https://sepolia.basescan.org/address/0xE8d67702EA8674b573c845a7B70B99c4762239e7) |
| `MockUSDC` | Base Sepolia | 6-decimal test token | [`0xB75C…5dd7`](https://sepolia.basescan.org/address/0xB75Ce76da0A6649C45D1474880Aea5eb8eD45dd7) |
| `QueueSettler` | Base Sepolia | Callback target, guarded by `onlyServiceProvider` + `onlyCallbackSender` | [`0x2E18…6941`](https://sepolia.basescan.org/address/0x2E183a028179c8Ea4DC881478DCb326D244d6941) |
| `QueueReactive` | Lasna | Subscriptions, queue mirror, threshold logic, budget & circuit breaker | [`0x25cE…dF39`](https://lasna.reactscan.net/address/0x25cE0b414e4a1d749232E9e4a844cf84A4c6dF39) |

> `QueueVault` and `QueueReactive` share an address only because the deployer had the same nonce on both chains; they are two different contracts on two different chains.

## Key design choices

| Choice | Why |
|---|---|
| Lock the price and burn shares at request time | The liability is fixed, so Reactive can compute the exact shortfall; price per share never drops for those who stay |
| Virtual shares (offset = 6) + seed deposit; every rounding favors the vault | Blocks inflation attacks and deposit/redeem rounding arbitrage |
| head/tail FIFO with partial head fills; recall the whole shortfall once, then pay in batches | Fair, with bounded gas (1 recall + 10 payouts ≈ 360k gas) |
| `instantCash` excludes queued liabilities | Recalled cash can't be grabbed by instant withdrawals that jump the queue |
| Permissionless `settleQueue` | Reactive is the fast lane; if it ever stops, anyone can settle manually |
| `try/catch` on pool recalls; failed transfers become claimable | Settlement never reverts, so the queue can't get stuck |

## Tests

```bash
cd queue-vault && forge install && forge test   # 42 tests, ~10 seconds
```

| Suite | Coverage |
|---|---|
| Unit (26) | Interest accrual, first-come-first-served, rounding, inflation attack, queue-jump protection, partial fills, idempotency |
| Integration (15) | Feeds real emitted events into `react()`: full pipeline, budget exhaustion, circuit breaker, auth, worst-case gas |
| Invariants I1–I12 | 11 actions randomly interleaved, 256 runs × 100 steps: solvency, FIFO, no overpayment, PPS never drops, settle never reverts |

## Quick start

```bash
git clone --recursive https://github.com/debugzhao/secondline.git
cd secondline/queue-vault
cp .env.example .env      # test-wallet private key only; .env is gitignored
bash bin/deploy.sh        # deploy to Base Sepolia + Lasna
bash bin/loop.sh          # queue → repay → Reactive recalls → prints the 3 txs and latency
bash bin/status.sh        # queue, pool and Reactive budget at a glance
```

No testnet funds? `bash bin/devnet.sh` spins up anvil plus a simulated relay in one command. Experiment scripts, dashboard deployment, env vars and troubleshooting are in [`queue-vault/README.md`](queue-vault/README.md).

## Repository layout

| Path | Contents |
|---|---|
| [`queue-vault/`](queue-vault/) | Main project: `src/` contracts, `test/` tests, `bin/` deploy & ops scripts, `bench/` experiments (TypeScript + viem) |
| [`queue-vault/web/`](queue-vault/web/) | Live dashboard (Vite + React + viem), git submodule → [debugzhao/queuevault-scan](https://github.com/debugzhao/queuevault-scan) |
| [`ppt/`](ppt/) | Pitch deck (single HTML file) |
| [`docs/`](docs/) | Product & technical design, Reactive cheatsheet |
| [`starter/`](starter/) | Minimal "event → react() → callback" template from the ETHPanda × Reactive Builder Camp |

## Limitations

- `MockPool` is a testnet stand-in that keeps only the "first-come-first-served liquidity" property — no liquidations or bad debt. The roadmap is to plug in real Aave / Morpho markets.
- The competitor delay T in the race experiment is set by us; it proves a relative time window, not real-market win rates.
- Same-block MEV searchers are faster than any cross-chain automation and are out of scope; we have not yet benchmarked against a self-hosted WebSocket bot.
- An attacker can spend cheap Base gas to spam events and burn lREACT (asymmetric cost); thresholds, callback budgets and the circuit breaker mitigate this.
- The "legacy ~7 s blocks" row is a projection (measured latency + 2 × 6 s), not a measurement.

## License

[MIT](LICENSE) for the contracts, scripts, tests, benchmarks and docs in this repository.

Two things are not covered by it:

- The pitch deck under [`ppt/`](ppt/) is built on the [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) template, which is AGPL-3.0, so the deck stays under AGPL-3.0.
- Git submodules (`forge-std`, `reactive-lib-omni`, `openzeppelin-contracts`, `queuevault-scan`) keep their own licenses.

## Acknowledgements

[Reactive Network](https://reactive.network) · [ETHPanda Reactive Builder Camp](https://web3career.build/zh/programs/reactive-builder-camp) · [Reactive Omni Buildathon (DoraHacks)](https://dorahacks.io/hackathon/reactive-omni-buildathon/detail)

> Written with AI assistance, reviewed by a human and verified on-chain. Testnets and test wallets only.
