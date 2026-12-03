# 秒排 SecondLine

**排队提款，秒级到账。** · [English](README.md) | 简体中文

> Reactive Omni Buildathon · 赛道 1 **Every Second Counts** · Base Sepolia ↔ Reactive Lasna

秒排（秒级排队提款）让 DeFi 金库**无需自建低延迟自动化基础设施**，即可获得秒级流动性捕获和自动兑付能力。

| 资源 | 链接 |
|---|---|
| 实时看板 | <https://queuevault-scan.vercel.app> |
| 路演 PPT | [`ppt/index.html`](ppt/index.html)（单文件，浏览器打开，F 全屏） |
| 产品与技术方案 | [`docs/即时结算提款队列-产品与技术方案.md`](docs/即时结算提款队列-产品与技术方案.md) |
| 复现指南（合约 / 脚本 / 看板） | [`queue-vault/README.md`](queue-vault/README.md) |
| 实验报告 | [`queue-vault/bench/results/REPORT.md`](queue-vault/bench/results/REPORT.md) |

![SecondLine 实时看板](ppt/images/10-dashboard.png)

---

## 一句话

借贷池里的流动性一出现，就在约 **1 秒**内替排队用户抢回来、按 FIFO 兑付，抢在其他存款人的机器人前面，而且**不跑服务器、不托管私钥**。

## 解决什么问题

金库把大部分资金存进共享借贷池生息。池子利用率接近 100% 时，用户提款只能排队。

| 痛点 | 说明 |
|---|---|
| 钱回来了，金库不知道 | 借款人把钱还进的是**池子**，金库的代码一行都不会执行，没法在同一笔交易里结算 |
| 钱回来了，也轮不到你 | 池里的流动性**先到先得**，其他存款人的机器人也在抢。晚几秒，排队用户就要等下一次还款：几小时到几天 |
| 自建机器人代价高 | 想抢就得自己运维 keeper 服务器、热钱包和告警，宕机或被盗都是风险 |

| 角色 | 得到什么 |
|---|---|
| 存款人 | 排队后秒级到账，FIFO 顺序和价格写在合约里，排队资金不会被插队的即时提款拿走 |
| 金库管理人 | 退出路径可靠，现金缓冲可以留得更少，借出比例更高；零运维 |
| 集成方 | 退出时间可预期，规则开源可审计 |

## 工作原理

```
Base Sepolia  MockPool.repay()          ① emit Repaid(availableLiquidity)    还款进池子，金库代码不执行
                    │ Reactive 按订阅投递事件
                    ▼
Lasna         QueueReactive.react()     ② 可兑付现金 = 闲置现金 + min(池流动性, 持仓, 缺口) ≥ 门槛？
                    │ requestCallbackV_1_0
                    ▼
Base Sepolia  QueueSettler.onSettle()   ③ vault.settleQueue(N)：从池里取回缺口 → FIFO 兑付
```

**Reactive 在本项目里做的四件事**

| # | 职责 | 说明 |
|---|---|---|
| 1 | 监听两个事件源 | 金库的 `LiquiditySnapshot`（队列状态）+ 池子的 `Repaid`（流动性出现） |
| 2 | 维护队列镜像并判断 | 在 Lasna 上算出“这次能兑付多少”，低于门槛不触发，省回调费 |
| 3 | 秒级回调 | 跨链回调 Base 上的 `QueueSettler`，取回 + 兑付在同一笔交易里完成 |
| 4 | 管理预算 | 回调次数上限、自动退订、60 秒熔断，防止被刷事件耗尽 lREACT |

> 为什么必须是 Omni？旧版约 7 秒出块，一来一回要十几秒，进不了还款后那几秒的窗口。Omni 约 1 秒出块，才第一次能赢过大多数非 MEV 级别的对手。

## 链上实测（2026-11-28）

全部数据来自 Base Sepolia ↔ Lasna 上的真实交易。主指标用 **Base 区块差 × 200ms**（同一条链，精度 0.2 秒）。

**端到端延迟**（还款 → Lasna react → Base 回调，n = 30，超时 0）

| 指标 | 中位数 | P95 | 范围 |
|---|---|---|---|
| Base 区块差 | 5 块 | 8 块 | 3–8 块 |
| 链上端到端 | **≈ 1.0 秒** | 1.6 秒 | 0.6–1.6 秒 |

**抢流动性实验**：对手在还款后 T 秒取走池中全部流动性，看金库抢到多少（每格 10 轮）

| 方案 | T = 3s | T = 10s | T = 30s | 金库取回耗时（中位数） |
|---|---|---|---|---|
| Reactive Omni（实测） | **100%** | **100%** | **100%** | ≈ 1.1–1.2 秒 |
| 轮询 15 秒（实测） | 0% | 70% | 100% | ≈ 7.1–8.0 秒 |
| 旧版约 7 秒出块（推算） | 0% | 0% | 100% | — |

> 结论：还款后的流动性在约 1–13 秒的窗口里属于先到者。Omni 约 1 秒完成跨链结算，30 轮全胜；轮询能不能赢全看运气；旧版 7 秒出块进不了这个窗口。

第一条完整链路（点开可在浏览器里核对）：

还款 [`0x8705…f00b`](https://sepolia.basescan.org/tx/0x87056af304ec2c103c1897cb6efed08d0427b215dc69e3ccfa7e22acbaddf00b) → react [`0x9111…9b54`](https://lasna.reactscan.net/tx/0x91113ef37e4326e4c160f99cb5712d856dc846019a04fd0eedfe3b777b1d9b54) → 回调兑付 [`0xc3bb…9d51`](https://sepolia.basescan.org/tx/0xc3bb14d1ca79e22395ab1844cd65a4f0117afab03c2f0d311755d53657419d51)

## 合约与部署地址

| 合约 | 链 | 作用 | 地址 |
|---|---|---|---|
| `QueueVault` | Base Sepolia | ERC4626 + FIFO 队列；锁价排队、立即销毁份额；`settleQueue` 任何人可调用 | [`0x25cE…dF39`](https://sepolia.basescan.org/address/0x25cE0b414e4a1d749232E9e4a844cf84A4c6dF39) |
| `MockPool` | Base Sepolia | 精简版 Aave：多存款人、线性计息、**流动性先到先得** | [`0xE8d6…39e7`](https://sepolia.basescan.org/address/0xE8d67702EA8674b573c845a7B70B99c4762239e7) |
| `MockUSDC` | Base Sepolia | 6 位小数测试币 | [`0xB75C…5dd7`](https://sepolia.basescan.org/address/0xB75Ce76da0A6649C45D1474880Aea5eb8eD45dd7) |
| `QueueSettler` | Base Sepolia | 回调落点，`onlyServiceProvider` + `onlyCallbackSender` 双重鉴权 | [`0x2E18…6941`](https://sepolia.basescan.org/address/0x2E183a028179c8Ea4DC881478DCb326D244d6941) |
| `QueueReactive` | Lasna | 订阅、镜像、阈值判断、预算与熔断 | [`0x25cE…dF39`](https://lasna.reactscan.net/address/0x25cE0b414e4a1d749232E9e4a844cf84A4c6dF39) |

> QueueVault 和 QueueReactive 地址相同，是因为部署钱包在两条链上的 nonce 恰好一致；它们是两条链上的两个不同合约。

## 关键设计

| 设计 | 为什么 |
|---|---|
| 锁价排队 + 申请时立即销毁份额 | 负债金额确定，Reactive 能精确算出缺口；排队前后 PPS 不下降，留下的人不吃亏 |
| 虚拟份额（offset = 6）+ 种子存款，舍入一律有利于金库 | 防通胀攻击和 deposit/redeem 循环套利 |
| head/tail FIFO，队首可部分兑付；一次取回全部缺口再分批兑付 | 公平、gas 有上限（1 次取回 + 10 笔兑付约 36 万 gas） |
| `instantCash` 先扣队列负债 | 抢回来的钱不会被插队的即时提款拿走 |
| `settleQueue` 不设权限 | Reactive 是快通道；Reactive 停了任何人都能手动兜底 |
| 池子取回 `try/catch`，坏接收者转 claimable | 结算永不 revert，队列不会卡死 |

## 测试

```bash
cd queue-vault && forge install && forge test   # 42 个测试，约 10 秒
```

| 套件 | 覆盖 |
|---|---|
| 单元（26） | 计息、先到先得、舍入、通胀攻击、插队防护、部分兑付、幂等 |
| 集成（15） | 用真实 emit 的事件喂给 `react()`：全链路、预算耗尽、熔断、鉴权、最坏 gas |
| 不变量 I1–I12 | 11 种动作随机交错，256 轮 × 100 步：偿付能力、FIFO、不多付、PPS 不降、settle 永不 revert |

## 快速开始

```bash
git clone --recursive https://github.com/debugzhao/secondline.git
cd secondline/queue-vault
cp .env.example .env      # 只填测试钱包私钥，.env 已 gitignore
bash bin/deploy.sh        # 部署到 Base Sepolia + Lasna
bash bin/loop.sh          # 排队 → 还款 → Reactive 抢回 → 打印三段交易和延迟
bash bin/status.sh        # 查看队列、池子、Reactive 预算
```

本地不想花测试币：`bash bin/devnet.sh` 一条命令起 anvil + 模拟中继。实验脚本、看板部署、环境变量和常见问题见 [`queue-vault/README.md`](queue-vault/README.md)。

## 仓库结构

| 路径 | 内容 |
|---|---|
| [`queue-vault/`](queue-vault/) | 主项目：`src/` 合约、`test/` 测试、`bin/` 部署运维脚本、`bench/` 实验（TypeScript + viem） |
| [`queue-vault/web/`](queue-vault/web/) | 实时看板（Vite + React + viem），git submodule → [debugzhao/queuevault-scan](https://github.com/debugzhao/queuevault-scan) |
| [`ppt/`](ppt/) | 路演 PPT（单 HTML 文件） |
| [`docs/`](docs/) | 产品与技术方案、Reactive 速查表 |
| [`starter/`](starter/) | ETHPanda × Reactive Builder Camp 的「事件 → react() → 回调」最小模板 |

## 局限（诚实说明）

- MockPool 是测试网模拟，只保留“流动性先到先得”这一特性，没有清算和坏账；路线图是换成 Aave / Morpho 的真实市场。
- 抢流动性实验里对手延迟 T 是人为设定的，只证明相对时间窗口，不代表真实市场胜率。
- 同一区块内抢跑的 MEV 机器人比任何跨链自动化都快，不在比较范围内；尚未与自建 WebSocket 机器人做对照。
- 攻击者可以在 Base 上用便宜的 gas 刷事件消耗 lREACT（非对称成本），目前靠门槛、回调预算和熔断缓解。
- “旧版 7 秒出块”一行是推算（实测延迟 + 2 × 6 秒），不是实测。

## 许可证

本仓库的合约、脚本、测试、实验代码和文档采用 [MIT](LICENSE) 许可证。

有两部分不在 MIT 范围内：

- [`ppt/`](ppt/) 下的演示文稿基于 [guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) 模板制作，该模板是 AGPL-3.0，所以演示文稿沿用 AGPL-3.0。
- Git 子模块（`forge-std`、`reactive-lib-omni`、`openzeppelin-contracts`、`queuevault-scan`）沿用各自的许可证。

## 致谢

[Reactive Network](https://reactive.network) · [ETHPanda Reactive Builder Camp](https://web3career.build/zh/programs/reactive-builder-camp) · [Reactive Omni Buildathon（DoraHacks）](https://dorahacks.io/hackathon/reactive-omni-buildathon/detail)

> 本仓库在 AI 辅助下编写，经人工审阅与链上实测。全程只使用测试网和测试钱包。
